---
title: "类 RestoreSettingsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.RestoreSettingsAsync 类。ImapClient.Restore 异步方法的设置"
type: docs
weight: 15480
url: /zh/net/aspose.email.clients.imap/restoresettingsasync/
---
## RestoreSettingsAsync class

ImapClient.Restore 异步方法的设置。

```csharp
public class RestoreSettingsAsync : RestoreSettings
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [RestoreSettingsAsync](restoresettingsasync/)() | 初始化 RestoreSettingsAsync 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [BeforeItemCallback](../../aspose.email.clients.imap/restoresettings/beforeitemcallback/) { get; set; } | 在处理下一个项目（消息或文件夹）时调用的回调函数。 |
| [Callback](../../aspose.email.clients.imap/restoresettingsasync/callback/) { get; set; } | 引用在相应的异步操作完成时要调用的方法。 |
| [Connection](../../aspose.email.clients.imap/restoresettings/connection/) { get; set; } | 连接到服务器。 |
| [Folders](../../aspose.email.clients.imap/restoresettings/folders/) { get; set; } | 要恢复的文件夹。 |
| [NumberOfAttemptsToRrepeat](../../aspose.email.clients.imap/restoresettings/numberofattemptstorrepeat/) { get; set; } | 获取或设置定义在备份操作中某些 IMAP 命令返回失败结果时重复失败操作的尝试次数的值。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端会再次尝试执行该操作。 |
| [Options](../../aspose.email.clients.imap/restoresettings/options/) { get; set; } | 恢复选项。 |
| [Recursive](../../aspose.email.clients.imap/restoresettings/recursive/) { get; set; } | 指示应同时恢复嵌套文件夹 |
| [RemoveNonexistentFolders](../../aspose.email.clients.imap/restoresettings/removenonexistentfolders/) { get; set; } | 指示应删除在个人存储中没有对应文件夹的邮件文件夹 |
| [RemoveNonexistentItems](../../aspose.email.clients.imap/restoresettings/removenonexistentitems/) { get; set; } | 指示应删除在个人存储中没有对应项的邮件项 |
| [RestoreConnection](../../aspose.email.clients.imap/restoresettings/restoreconnection/) { get; set; } | 获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [State](../../aspose.email.clients.imap/restoresettingsasync/state/) { get; set; } | 状态。 |
| [TimeoutBetweenAttempts](../../aspose.email.clients.imap/restoresettings/timeoutbetweenattempts/) { get; set; } | 获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |

### 另请参见

* class [RestoreSettings](../restoresettings/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


