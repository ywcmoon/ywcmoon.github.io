---
title: "视频学习防刷课机制设计与实现（ThinkPHP6）"
date: 2026-12-12
draft: false
tags: ["ThinkPHP", "Redis", "风控", "反作弊"]
categories: ["教程"]
summary: "用服务端判定、签名防篡改、时间物理校验和互动校验四层防护，防止拖拽进度条或脚本刷心跳伪造学习时长。"
---

> 目标：防止学员通过拖拽进度条、脚本刷心跳等方式伪造学习时长。
> 技术栈：ThinkPHP 6 + MySQL + Redis + 前端 JS 心跳上报。

---

## 一、整体思路

单靠前端记录进度不可信，核心原则是**由服务端最终判定是否学完**。四层防护分工如下：

| 方案 | 所在位置 | 作用 |
| --- | --- | --- |
| 方案 1：服务端判定 | 后端 | 是否学完由后端根据进度与累计时长计算，不采信前端结论 |
| 方案 2：签名防篡改 | 前端 + 后端 | 参数被改动后签名对不上，直接拦截 |
| 方案 3：时间物理校验 | 后端 | 声称的学习时长不能超过真实世界流逝的时间 |
| 方案 4：互动校验 | 后端 → 前端 | 检测异常时返回标记，要求验证码或弹出警告 |

---

## 二、数据库表设计

只保留一张记录表，用 `uid + task_id` 唯一索引保证每人每课一条：

```sql
CREATE TABLE `student_task_record` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `uid` int(11) NOT NULL COMMENT '用户ID',
  `task_id` int(11) NOT NULL COMMENT '课件/任务ID',
  `total_time` int(11) DEFAULT '0' COMMENT '累计观看有效时长(秒)',
  `last_position` int(11) DEFAULT '0' COMMENT '最后播放进度(秒)',
  `lr_status` tinyint(1) DEFAULT '0' COMMENT '状态：0未完成，1已完成',
  `start_time` int(11) DEFAULT '0' COMMENT '第一次开始观看的物理时间',
  `last_report_time` int(11) DEFAULT '0' COMMENT '最后一次上报的物理时间',
  `is_abnormal` tinyint(1) DEFAULT '0' COMMENT '风控标记：0正常，1疑似刷课',
  PRIMARY KEY (`id`),
  UNIQUE KEY `idx_uid_task` (`uid`,`task_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

---

## 三、前端：心跳上报

前端需要先拉取一个 token（用于生成签名），然后每 30 秒上报一次，携带签名与真实进度。

```js
let watchTime = 0; // 本次增量
let videoTotal = player.getDuration(); // 视频总时长
let signToken = ''; // 页面加载时从后端获取的本次学习的动态token

// 每 30 秒触发一次上报
function reportHeartbeat(isEnded = false) {
    if (watchTime <= 0 && !isEnded) return;

    let currentPosition = isEnded ? videoTotal : player.getPosition();
    let timestamp = Math.floor(Date.now() / 1000);

    // 方案2：前端签名防篡改（sign = md5(token + task_id + add_time + position + timestamp)）
    let sign = md5(`${signToken}_${taskId}_${watchTime}_${currentPosition}_${timestamp}`);

    let postData = {
        task_id: taskId,
        add_time: watchTime,
        current_position: currentPosition,
        timestamp: timestamp,
        sign: sign,
        is_end: isEnded ? 1 : 0 // 告诉后端视频播完了
    };

    axios.post('/api/study/report_time', postData).then(res => {
        watchTime = 0; // 上报成功清零
        if (isEnded && res.data.status === 100) {
            // 真正的学完了，弹出提示
        } else if (res.data.status === 401) {
            // 触发风控（如进度跳跃过大），弹出验证码或警告
        }
    });
}

// 配合你的 onComplete
player.onComplete(function() {
    stopTimer();
    reportHeartbeat(true); // 强发最后一次
});
```

---

## 四、后端：上报接口实现

后端收到请求后，依次执行签名校验、频率校验、物理时间校验、进度跳跃校验，最后结算。

```php
public function reportTime()
{
    $uid = $this->userinfo['user_id'];
    $taskId = input('post.task_id');
    $addTime = (int) input('post.add_time');
    $position = (int) input('post.current_position');
    $timestamp = (int) input('post.timestamp');
    $sign = input('post.sign');
    $isEnd = (int) input('post.is_end');

    // ========= 1. 方案2：签名校验（防参数篡改） =========
    // 假设 getStudyToken 是获取 Redis 里该用户本节课的密钥
    $token = Cache::store('redis')->get("study_token:{$uid}:{$taskId}");
    $realSign = md5("{$token}_{$taskId}_{$addTime}_{$position}_{$timestamp}");
    if ($sign !== $realSign || (time() - $timestamp > 60)) {
        return json(['status' => 400, 'msg' => '参数异常']);
    }

    // ========= 2. 限流防刷（防高频发包） =========
    $lockKey = "heartbeat_lock:{$uid}:{$taskId}";
    if (Cache::store('redis')->has($lockKey)) {
        return json(['status' => 200, 'msg' => '请求过于频繁']);
    }
    Cache::store('redis')->set($lockKey, 1, 15); // 15秒内只能报一次

    // ========= 3. 获取主记录 =========
    $record = Db::name('student_task_record')->where(['uid' => $uid, 'task_id' => $taskId])->find();
    $now = time();

    if (!$record) {
        // 首次学习，初始化记录
        $record = [
            'uid' => $uid, 'task_id' => $taskId,
            'total_time' => 0, 'last_position' => 0,
            'lr_status' => 0, 'start_time' => $now, 'last_report_time' => $now
        ];
        $recordId = Db::name('student_task_record')->insertGetId($record);
    } else {
        $recordId = $record['id'];
        if ($record['lr_status'] == 1) {
            return json(['status' => 100, 'msg' => '已完成，无需上报']); // 已经学完了，直接放行
        }
    }

    // ========= 4. 方案3：时间物理校验（防1秒看完） =========
    // 用户在上次上报后，真实世界流逝了多久？
    $timePassed = $now - $record['last_report_time'];
    // 如果他说学了 30 秒，但真实世界只流逝了 5 秒（抛开网络延迟），直接判定作弊
    if ($addTime > ($timePassed + 3)) {
        Db::name('student_task_record')->where('id', $recordId)->update(['is_abnormal' => 1]);
        return json(['status' => 400, 'msg' => '学习速度异常']);
    }

    // ========= 5. 方案1 & 4：进度跳跃与互动校验 =========
    $lastPos = $record['last_position'];
    // 如果允许1.5倍速，30秒真实时间最多增加 45 秒进度
    if ($position - $lastPos > ($addTime * 1.5 + 5)) {
        // 进度跳跃过大（说明拖拽了进度条或开了脚本），不计入有效时长
        return json(['status' => 401, 'msg' => '请勿拖动进度条', 'need_captcha' => 1]);
    }

    // 累计有效时长
    $newTotalTime = $record['total_time'] + $addTime;

    // ========= 6. 方案1：服务端自主判定是否学完 =========
    // 从课件表获取该视频的真实总时长
    $videoDuration = Db::name('courseware')->where('id', $taskId)->value('duration');
    $lrStatus = $record['lr_status'];

    if ($lrStatus != 1) {
        // 条件 A：视频进度到达 95%
        // 条件 B：累计有效时长到达 90%
        // 条件 C：前端发了结束信号
        if ($isEnd == 1 && $position >= ($videoDuration * 0.95) && $newTotalTime >= ($videoDuration * 0.9)) {
            // 满足所有条件，服务端判定学完，给予学分！
            $lrStatus = 1;
        }
    }

    // ========= 7. 更新唯一记录 =========
    Db::name('student_task_record')->where('id', $recordId)->update([
        'total_time' => $newTotalTime,
        'last_position' => $position,
        'lr_status' => $lrStatus,
        'last_report_time' => $now,
        'is_abnormal' => 0 // 重置异常标记
    ]);

    // (可选) 记录流水日志：insert student_study_log
    Db::name('student_study_log')->insert([
        'record_id' => $recordId, 'add_time' => $addTime, 'position' => $position, 'create_time' => $now
    ]);

    return json(['status' => 100, 'msg' => '上报成功', 'lr_status' => $lrStatus]);
}
```

---

## 五、两个关键问题

### 5.1 Token 的原理与形成

**怎么形成的？**

- 生成时机：学生点击某个视频、前端向后端请求播放地址时（如调用 `getPlayInfo` 接口）。
- 生成过程：后端在服务器端生成一个完全随机的字符串，比如 `uuid = a1b2c3d4e5f6`；把它存入 Redis，Key 为 `study_token:用户ID:视频ID`，有效期 2 小时（足够看完一个视频）；再把这个 uuid 返回给前端。

**原理是什么？**

前端发心跳时，把业务参数（`task_id`、`add_time`、`position`、`timestamp`）和这个 uuid 拼在一起做一次 MD5：

```
sign = md5("a1b2c3d4e5f6" + "123" + "30" + "45" + "170000000")
```

然后把参数连同 `sign` 一起发给后端；后端从 Redis 查出该用户的 uuid，用同样的公式算一遍 MD5，与前端传来的 `sign` 比对。

因为攻击者不知道 uuid 是什么，只要他改了 `add_time`（比如改成 3600）或伪造了 `position`，算出来的 `sign` 就和后端对不上，直接被拦截——这就是防篡改。

### 5.2 心跳人数过多是否会影响服务器

会有影响，但可以通过下面几种方式削峰：

- **方案 A：拉长心跳间隔**（最便宜）。把 30 秒改成 60 或 90 秒，QPS 直接减半；用户的进度少存几秒，业务上可以容忍。
- **方案 B：Redis 缓冲削峰**（必须做）。心跳数据不要直接写 MySQL，收到后只写 Redis（如 `HINCRBY` 累加时长）；Redis 的并发能力是 MySQL 的几十倍，能轻松抗住。再用定时任务（Crontab）或消息队列（如 RabbitMQ）每隔 5 分钟把 Redis 数据批量写入 MySQL，即「削峰填谷」。
- **方案 C：采样上报**。前端不必每次都上报，本地用 JS 累计；当用户切到后台，或播放到关键节点（25%、50%、75%）时，再统一上报一次。
