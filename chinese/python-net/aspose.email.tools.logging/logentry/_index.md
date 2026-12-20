---
title: "LogEntry"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 100
url: /zh/python-net/aspose.email.tools.logging/logentry/
---

## LogEntry class

表示日志消息。包含所有日志消息所需的通用属性。

LogEntry 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| LogEntry() | 初始化一个新的 [LogEntry](/email/python-net/aspose.email.tools.logging/logentry/) 类的实例。 |
| LogEntry(message) | 初始化 LogEntry 类的新实例 |
| LogEntry(message, time) | 初始化 LogEntry 类的新实例 |
| LogEntry(message, severity) | 初始化 LogEntry 类的新实例 |
| LogEntry(binary_data_message) | 初始化 LogEntry 类的新实例 |
| LogEntry(binary_data_message, message_encoding) | 初始化 LogEntry 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| 消息 | 要记录的消息正文。值来自消息对象的 ToString() 方法。 |
| binary_data_message | 要记录的二进制消息正文。 |
| message_encoding | 二进制消息正文的编码 |
| category | 用于将日志条目路由到一个或多个接收器的类别名称。 |
| event_id | 事件编号或标识符。 |
| severity | 日志条目严重性作为 [severity](/email/python-net/aspose.email.tools.logging/logentry/) 枚举。(Unspecified, Information, Warning or Error)。 |
| title | 日志条目消息的附加描述。 |
| time_stamp | 日志条目消息的日期和时间。 |
| machine_name | 计算机的名称。 |
| app_domain_name | 我们运行所在的 AppDomain。 |
| thread_name | .NET 线程的名称。 |
| error_messages | 获取错误消息 |
| sequence_id | 日志事件的唯一标识符，自动生成<br/>            并且单调递增。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| clone() |  |
| add_error_message(message) |  |

### 另请参阅

* namespace [aspose.email.tools.logging](/email/python-net/aspose.email.tools.logging/)
* assembly [Aspose.Email](/email/python-net/)

