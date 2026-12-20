---
title: "BackupSettings"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 40
url: /zh/python-net/aspose.email.clients.imap/backupsettings/
---

## BackupSettings class

类包含备份操作的选项

BackupSettings 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| BackupSettings() | 初始化 [BackupSettings](/email/python-net/aspose.email.clients.imap/backupsettings/) 类的新实例 |
| BackupSettings(options) | 初始化 BackupSettings 类的新实例 |
| BackupSettings(execute_recursively, restore_connection, number_of_attempts, timeout_between_attempts) | 初始化 BackupSettings 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| default | 获取默认带有设置的 [BackupSettings](/email/python-net/aspose.email.clients.imap/backupsettings/) 类 |
| execute_recursively | 获取或设置定义是否应递归执行备份的值 |
| restore_connection | 获取或设置值，以定义在服务器强制关闭连接的情况下是否需要恢复连接<br/>            此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| number_of_attempts_to_rrepeat | 获取或设置值，以定义重复失败操作的尝试次数<br/>            如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试该操作。<br/>            例如，如果 FETCH 操作返回错误<br/>            AE_1_1_0243 FETCH 219 (BODY) <br/>            AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available<br/>            客户端会再次执行它。 |
| timeout_between_attempts | 获取或设置值，以定义再次执行操作之间的超时时间（毫秒）<br/>            此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

