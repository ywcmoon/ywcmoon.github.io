---
title: "WebSocket 版视频防刷课方案（伪代码）"
date: 2026-12-12
draft: false
tags: ["WebSocket", "Redis", "风控", "反作弊"]
categories: ["教程"]
summary: "用长连接把计时、随机挑战、进度校验和断线结算串成闭环，覆盖鉴权到结课的完整防刷流程。"
---

> 目标：覆盖「鉴权 → 计时 → 心跳 → 随机挑战 → 进度校验 → 异常踢出 → 断线结算」的完整闭环。
> 技术栈：Workerman / Swoole 常驻内存 Worker + Redis + MySQL，前端原生 JS。
> 说明：与 HTTP 心跳方案相比，WebSocket 版把计时和结课判定都搬到长连接上，服务端不再依赖前端上报时长。

---

## 一、整体设计

与传统心跳方案最大的区别是：**计时器跑在服务端**。前端只负责播放、同步进度和应答挑战，时长由后端每秒自增，前端传什么都不能直接影响结果。

| 环节 | 做法 | 防作弊意图 |
| --- | --- | --- |
| 鉴权 | 连接时校验 token | 未登录不能建立学习会话 |
| 防多开 | Redis 记录 `uid → conn_id` | 同一账号只能有一个在线连接 |
| 计时 | 服务端 `Timer` 每秒 `incr` | 不采信前端上报的时长 |
| 随机挑战 | 15–45 秒随机下发 nonce | 挂机脚本无法预判和批量伪造 |
| 进度校验 | 定时同步 + 单次增量上限 | 识别拖拽进度条 |
| 结课判定 | 服务端累计时长 ≥ 95% | 前端无法自行宣布完成 |
| 断线结算 | `onClose` 落库并清理 | 异常断开也不丢时长 |

---

## 二、数据结构约定

### 2.1 Redis（实时状态）

| Key | 含义 |
| --- | --- |
| `ws:conn:{conn_id}` | 当前连接绑定的用户 ID |
| `ws:uid:{uid}` | 当前连接 ID，用于防多开 |
| `ws:time:{uid}:{task_id}` | 实时累加的学习时长（秒） |
| `ws:pos:{uid}:{task_id}` | 实时播放进度（秒） |
| `ws:challenge:{conn_id}` | 当前下发的挑战随机码 |

### 2.2 MySQL（最终落库）

`student_task_record` 表保存最终结果：`uid`、`task_id`、`total_time`、`last_position`、`lr_status`、`update_time`。

---

## 三、后端核心实现

常驻内存模式（Workerman / Swoole），每个步骤都标注了防作弊意图。

```php
// 假设使用 Workerman/Swoole 的常驻内存模式
class StudyWebSocketServer
{
    // 定时器句柄池
    public $timers = [];
    // 挑战定时器句柄池
    public $challengeTimers = [];
    // 全局播放状态 (内存缓存)
    public $playStatus = [];

    // 1. 建立连接与鉴权
    public function onConnect($conn, $request)
    {
        $token = $request->get['token'] ?? '';
        $taskId = $request->get['task_id'] ?? 0;

        $user = verifyToken($token);
        if (!$user) {
            $conn->close("鉴权失败"); return;
        }

        // [防多开] 检查 Redis 中该用户是否已在线
        $existConn = Redis::get("ws:uid:{$user['id']}");
        if ($existConn) {
            $conn->send(json_encode(['action' => 'kick', 'msg' => '您的账号在其他设备登录']));
            $conn->close(); return;
        }

        // 绑定关系
        $conn->uid = $user['id'];
        $conn->taskId = $taskId;
        Redis::set("ws:conn:{$conn->id}", $user['id']);
        Redis::set("ws:uid:{$user['id']}", $conn->id, 86400);

        // 从数据库/Redis 恢复上次学习状态
        $this->playStatus[$conn->id] = [
            'is_playing' => false,
            'duration' => 0 // 视频总长度，从数据库查
        ];

        $conn->send(json_encode(['action' => 'connected', 'msg' => '鉴权成功']));
    }

    // 2. 接收前端消息
    public function onMessage($conn, $rawMsg)
    {
        $msg = json_decode($rawMsg, true);

        switch ($msg['action']) {
            case 'play':
                $this->startTimer($conn);
                break;
            case 'pause':
                $this->stopTimer($conn);
                break;
            case 'sync': // 前端定时同步进度
                $this->syncPosition($conn, $msg['position'], $msg['duration']);
                break;
            case 'challenge_reply': // 应对随机挑战
                $this->verifyChallenge($conn, $msg['nonce'], $msg['reply_hash']);
                break;
            case 'complete': // 前端声称看完了
                $this->handleComplete($conn);
                break;
        }
    }

    // --- 核心逻辑：开始计时与随机挑战 ---
    private function startTimer($conn)
    {
        if ($this->playStatus[$conn->id]['is_playing']) return;
        $this->playStatus[$conn->id]['is_playing'] = true;

        // [服务端强制计时] 不依赖前端传时长，后端每秒加1
        $this->timers[$conn->id] = Timer::add(1, function() use ($conn) {
            $key = "ws:time:{$conn->uid}:{$conn->taskId}";
            Redis::incr($key); // 实时时长累加
        });

        // [随机挑战下发] 每 15-45 秒随机弹窗验证
        $this->scheduleChallenge($conn);
    }

    private function scheduleChallenge($conn)
    {
        $randomDelay = mt_rand(15, 45); // 单位：秒
        $this->challengeTimers[$conn->id] = Timer::add($randomDelay, function() use ($conn) {
            if (!$this->playStatus[$conn->id]['is_playing']) return;

            // 生成一次性挑战暗号
            $nonce = uniqid("chal_");
            Redis::setex("ws:challenge:{$conn->id}", 5, $nonce); // 5秒内必须回答，防重放

            $conn->send(json_encode(['action' => 'challenge', 'nonce' => $nonce]));

            // 递归，继续下一次随机挑战
            $this->scheduleChallenge($conn);
        }, [], false);
    }

    private function verifyChallenge($conn, $nonce, $replyHash)
    {
        $serverNonce = Redis::get("ws:challenge:{$conn->id}");
        // [防作弊] 如果超时或者暗号对不上，直接暂停计时
        if (!$serverNonce || $serverNonce !== $nonce) {
            $this->stopTimer($conn);
            $conn->send(json_encode(['action' => 'kick', 'msg' => '验证超时/重放攻击']));
            return;
        }

        // 校验前端计算的 Hash (必须结合当前真实进度，防止挂机)
        $currentPos = Redis::get("ws:pos:{$conn->uid}:{$conn->taskId}");
        $expectedHash = md5($nonce . $currentPos . "my_super_secret_salt");

        if ($replyHash === $expectedHash) {
            Redis::del("ws:challenge:{$conn->id}"); // 用后即焚
        } else {
            // 验证失败，判定为挂机脚本
            $this->stopTimer($conn);
            $conn->send(json_encode(['action' => 'kick', 'msg' => '检测到异常播放行为']));
            $conn->close();
        }
    }

    // --- 进度同步与物理校验 ---
    private function syncPosition($conn, $newPos, $videoDuration)
    {
        $oldPosKey = "ws:pos:{$conn->uid}:{$conn->taskId}";
        $oldPos = Redis::get($oldPosKey) ?: 0;

        // [防拖拽跳跃] 假设前端每 30 秒同步一次，1.5 倍速上限
        if ($newPos - $oldPos > 50) {
            $this->stopTimer($conn);
            $conn->send(json_encode(['action' => 'kick', 'msg' => '请勿拖动进度条']));
            return;
        }

        Redis::set($oldPosKey, $newPos);
        $this->playStatus[$conn->id]['duration'] = $videoDuration;
    }

    // --- 结局判定与落库 ---
    private function handleComplete($conn)
    {
        $this->stopTimer($conn);

        $totalTime = Redis::get("ws:time:{$conn->uid}:{$conn->taskId}") ?: 0;
        $duration = $this->playStatus[$conn->id]['duration'];

        // [服务端自主判定] 时长达到视频总长的 95% 才算学完
        if ($totalTime >= ($duration * 0.95)) {
            Db::name('student_task_record')->where(['uid' => $conn->uid, 'task_id' => $conn->taskId])->update([
                'lr_status' => 1, // 标记完成
                'total_time' => $totalTime,
                'update_time' => time()
            ]);
            $conn->send(json_encode(['action' => 'study_done', 'msg' => '恭喜完成学习']));
        } else {
            $conn->send(json_encode(['action' => 'error', 'msg' => '学习时长不足，无法结课']));
        }
    }

    // 3. 暂停与断开处理
    private function stopTimer($conn)
    {
        if (isset($this->timers[$conn->id])) {
            Timer::del($this->timers[$conn->id]);
            unset($this->timers[$conn->id]);
        }
        if (isset($this->challengeTimers[$conn->id])) {
            Timer::del($this->challengeTimers[$conn->id]);
            unset($this->challengeTimers[$conn->id]);
        }
        $this->playStatus[$conn->id]['is_playing'] = false;
    }

    public function onClose($conn)
    {
        $this->stopTimer($conn);

        // [断线结算] 无论怎么断开的，都把 Redis 的实时数据落库
        $totalTime = Redis::get("ws:time:{$conn->uid}:{$conn->taskId}") ?: 0;
        $lastPos = Redis::get("ws:pos:{$conn->uid}:{$conn->taskId}") ?: 0;

        Db::name('student_task_record')->where(['uid' => $conn->uid, 'task_id' => $conn->taskId])->update([
            'total_time' => $totalTime,
            'last_position' => $lastPos,
            'update_time' => time()
        ]);

        // 清理 Redis
        Redis::del("ws:uid:{$conn->uid}");
        Redis::del("ws:conn:{$conn->id}");
        unset($this->playStatus[$conn->id]);
    }
}
```

---

## 四、前端核心实现

前端只做三件事：连接服务、同步进度、应答挑战。

```javascript
class StudyPlayerClient {
    constructor(token, taskId) {
        this.taskId = taskId;
        this.ws = new WebSocket(`wss://api.yourdomain.com/ws?token=${token}&task_id=${taskId}`);
        this.currentPosition = 0;
        this.secretSalt = "my_super_secret_salt"; // 前后端约定的盐值
        this.initEvents();
    }

    initEvents() {
        // 1. 连接成功
        this.ws.onopen = () => console.log("WebSocket 已连接");

        // 2. 接收后端消息
        this.ws.onmessage = (event) => {
            let msg = JSON.parse(event.data);

            switch (msg.action) {
                case 'challenge': // 收到老师（后端）的随堂测试
                    this.handleChallenge(msg.nonce);
                    break;
                case 'kick': // 被踢下线/判定作弊
                    alert(msg.msg);
                    this.player.pause();
                    this.ws.close();
                    break;
                case 'study_done':
                    alert("恭喜完成学习！");
                    break;
            }
        };

        // 3. 断线重连逻辑 (极重要)
        this.ws.onclose = () => {
            console.log("连接断开，尝试重连...");
            setTimeout(() => this.reconnect(), 3000);
        };
    }

    // --- 播放器事件绑定 ---
    player.on('play', () => {
        this.ws.send(JSON.stringify({ action: 'play' }));
        this.startSyncInterval();
    });

    player.on('pause', () => {
        this.ws.send(JSON.stringify({ action: 'pause' }));
        clearInterval(this.syncTimer);
    });

    player.onComplete(() => {
        // 不再依赖前端传时长，只告诉后端我播完了
        this.ws.send(JSON.stringify({ action: 'complete' }));
    });

    // --- 核心：应对挑战 ---
    handleChallenge(nonce) {
        // 后端要求 5 秒内回复。我们取出当前真实的进度
        let currentPos = Math.floor(player.getPosition());

        // 计算 Hash (模拟后端的 md5)
        // 必须带上前端自己内存里的 secretSalt
        let replyHash = md5(nonce + currentPos + this.secretSalt);

        this.ws.send(JSON.stringify({
            action: 'challenge_reply',
            nonce: nonce,
            reply_hash: replyHash
        }));
    }

    // --- 定时同步进度 ---
    startSyncInterval() {
        this.syncTimer = setInterval(() => {
            if (player.getState() === 'playing') {
                this.ws.send(JSON.stringify({
                    action: 'sync',
                    position: Math.floor(player.getPosition()),
                    duration: Math.floor(player.getDuration())
                }));
            }
        }, 15000); // 每 15 秒同步一次真实进度
    }
}
```

---

## 五、关键设计要点

- **服务端强制计时**：时长由 `Timer` 每秒 `incr` 到 Redis，前端上报的数值不参与计算，从根上堵住「伪造时长」。
- **随机挑战**：间隔 15–45 秒随机，`nonce` 存在 Redis 且 5 秒过期、用后即焚，挂机脚本无法预判下一次触发时间。
- **进度物理校验**：单次同步增量超过 50 秒即判定拖拽进度条，直接停止计时并提示。
- **防多开**：`ws:uid:{uid}` 被占用时，新连接顶掉旧连接，避免多端刷时长。
- **断线结算**：`onClose` 无条件把 Redis 实时数据写回 MySQL 并清理 Key，异常断开也不丢已学时长。
