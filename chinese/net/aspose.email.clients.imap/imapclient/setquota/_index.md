---
title: "ImapClient.SetQuota"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。设置配额信息"
type: docs
weight: 1140
url: /zh/net/aspose.email.clients.imap/imapclient/setquota/
---
## SetQuota(IConnection, string, string, int) {#setquota}

设置配额信息

```csharp
public ImapQuota[] SetQuota(IConnection connection, string quotaRootName, string resourceName, 
    int resourceLimit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | 字符串 | 资源名称 |
| resourceLimit | Int32 | 资源限制 |

### 返回值

配额信息

### 另请参见

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuota(string, string, int) {#setquota_1}

设置配额信息

```csharp
public ImapQuota[] SetQuota(string quotaRootName, string resourceName, int resourceLimit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | 字符串 | 资源名称 |
| resourceLimit | Int32 | 资源限制 |

### 返回值

配额信息

### 另请参见

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


