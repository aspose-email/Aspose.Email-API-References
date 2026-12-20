---
title: "BackupSettings.NumberOfAttemptsToRrepeat"
second_title: "Aspose.Email 的 .NET API 参考"
description: "BackupSettings 属性。获取或设置定义重复失败操作的尝试次数的值。如果备份操作中的某个 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 BODY AE_1_1_0243 NOUNAVAILABLE FETCH 服务暂时不可用，客户端会再次尝试执行它"
type: docs
weight: 40
url: /zh/net/aspose.email.clients.imap/backupsettings/numberofattemptstorrepeat/
---
## BackupSettings.NumberOfAttemptsToRrepeat property

获取或设置定义在备份操作中某些 IMAP 命令返回失败结果时重复失败操作的尝试次数的值。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available，客户端会再次尝试执行该操作。

```csharp
public int NumberOfAttemptsToRrepeat { get; set; }
```

### 另请参见

* class [BackupSettings](../)
* namespace [Aspose.Email.Clients.Imap](../../backupsettings/)
* assembly [Aspose.Email](../../../)


