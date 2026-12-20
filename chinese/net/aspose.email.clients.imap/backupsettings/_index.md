---
title: "类 BackupSettings"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.BackupSettings 类。类包含备份操作的选项"
type: docs
weight: 15010
url: /zh/net/aspose.email.clients.imap/backupsettings/
---
## BackupSettings class

类包含备份操作的选项。

```csharp
public class BackupSettings
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [BackupSettings](backupsettings/#constructor)() | 初始化 `BackupSettings` 类的新实例 |
| [BackupSettings](backupsettings/#constructor_1)(BackupOptions) | 初始化 `BackupSettings` 类的新实例 |
| [BackupSettings](backupsettings/#constructor_2)(bool, bool, int, int) | 初始化 `BackupSettings` 类的新实例 |

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Default](../../aspose.email.clients.imap/backupsettings/default/) { get; } | 获取默认设置的 `BackupSettings` 类 |
| [ExecuteRecursively](../../aspose.email.clients.imap/backupsettings/executerecursively/) { get; set; } | 获取或设置定义是否递归执行备份的值 |
| [NumberOfAttemptsToRrepeat](../../aspose.email.clients.imap/backupsettings/numberofattemptstorrepeat/) { get; set; } | 获取或设置定义在备份操作中某些 IMAP 命令返回失败结果时重复失败操作的尝试次数的值。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端会再次尝试执行该操作。 |
| [RestoreConnection](../../aspose.email.clients.imap/backupsettings/restoreconnection/) { get; set; } | 获取或设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [TimeoutBetweenAttempts](../../aspose.email.clients.imap/backupsettings/timeoutbetweenattempts/) { get; set; } | 获取或设置定义在再次尝试执行操作之间的超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [implicit operator](../../aspose.email.clients.imap/backupsettings/op_implicit/) | 将可枚举选项转换为类 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


