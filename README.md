# 杯测反馈的匿名身份与授权回访

推广站的活动签到、意见收集及联系代转由不同工作台负责。演练资料提供各端已经核对的输入与实际回执。本地资料端只供演练使用，记录中的联系代号均为合成。

## 运行资料端

使用 Python 3.11 和标准库。在项目根目录可以运行以下命令。

```sh
python3 -m exchange list
python3 -m exchange read attendance
python3 -m unittest discover -s tests -v
```

运行 `python3 -m exchange serve` 后，可访问 `127.0.0.1:8765` 的 `GET /sources` 和 `GET /sources/attendance`，返回内容与直接读取一致。

## 来源数据

- `attendance` 是签到方声明。账号只在来源范围内区分，各端核对过的人员号以 `person` 表示。 `known` 是签到方掌握这条事实的 UTC 时间。更正指向同活动内的来源与账号。
- `ticket_events` 中 `ticket` 是活动内签到端记账的凭据号。换发请求不代表已经换发。 `feedback` 中意见标识归意见台管理，`revision` 是同意见的稿版号，意见记录没有签到账号。 `author_receipts` 是面向作者的回执来源记录，`generation` 以活动和意见独立解释。
- `consents` 关联意见作者回执、活动、用途和代转入口，`relay_route` 由代转端建立，演练中是不可从代号推出联系信息的引用。
- `relay_events` 以请求号标识一次处理。`queued` 为反馈台队列，`handed-to-relay` 是代转方确认接收请求，`delivered` 仅来自代转方的交付回执。 `occurred` 是实际动作时刻，`received` 是反馈台得到通知的时刻，两者可不同。各端时刻均用 UTC。
