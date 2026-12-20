---
title: "ImapClient.SetQuotaAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。设置配额信息"
type: docs
weight: 1150
url: /zh/net/aspose.email.clients.imap/imapclient/setquotaasync/
---
## SetQuotaAsync(IConnection, string, string, int) {#setquotaasync}

设置配额信息

```csharp
public Task<ImapQuota[]> SetQuotaAsync(IConnection connection, string quotaRootName, 
    string resourceName, int resourceLimit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | 字符串 | 资源名称 |
| resourceLimit | Int32 | 资源限制 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(string, string, int) {#setquotaasync_2}

设置配额信息

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, int resourceLimit)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | 字符串 | 资源名称 |
| resourceLimit | Int32 | 资源限制 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(IConnection, string, string, int, CancellationToken) {#setquotaasync_1}

设置配额信息

```csharp
public Task<ImapQuota[]> SetQuotaAsync(IConnection connection, string quotaRootName, 
    string resourceName, int resourceLimit, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | 字符串 | 资源名称 |
| resourceLimit | Int32 | 资源限制 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapQuota](../../imapquota/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## SetQuotaAsync(string, string, int, CancellationToken) {#setquotaasync_3}

设置配额信息

```csharp
public Task<ImapQuota[]> SetQuotaAsync(string quotaRootName, string resourceName, 
    int resourceLimit, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| quotaRootName | 字符串 | 配额根名称 |
| resourceName | 字符串 | 资源名称 |
| resourceLimit | Int32 | 资源限制 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapQuota](../../imapquota/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


