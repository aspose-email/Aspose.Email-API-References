---
title: "RestoreSettingsAsync"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 350
url: /zh/python-net/aspose.email.clients.imap/restoresettingsasync/
---

## RestoreSettingsAsync class

ImapClient.Restore 异步方法的设置。

RestoreSettingsAsync 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| RestoreSettingsAsync() | 初始化 RestoreSettingsAsync 类的新实例。 |
## 属性
| 名称 | 描述 |
| :- | :- |
| connection | 连接到服务器。 |
| options | 恢复选项。 |
| folders | 要恢复的文件夹。 |
| restore_connection | 获取或设置值，以定义在服务器强制关闭连接的情况下是否需要恢复连接<br/>            此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| number_of_attempts_to_rrepeat | 获取或设置值，以定义重复失败操作的尝试次数<br/>            如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试该操作。<br/>            例如，如果 FETCH 操作返回错误<br/>            AE_1_1_0243 FETCH 219 (BODY) <br/>            AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available<br/>            客户端会再次执行它。 |
| timeout_between_attempts | 获取或设置值，以定义再次执行操作之间的超时时间（毫秒）<br/>            此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| remove_nonexistent_folders | 指示应删除在个人存储中没有对应文件夹的邮件文件夹 |
| remove_nonexistent_items | 指示应删除在个人存储中没有对应项的邮件项目 |
| recursive | 指示应同时恢复嵌套文件夹 |
| state | 状态。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

