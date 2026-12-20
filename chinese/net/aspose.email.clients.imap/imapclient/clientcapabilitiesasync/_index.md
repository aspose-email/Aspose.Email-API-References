---
title: "ImapClient.ClientCapabilitiesAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。通知服务器客户端支持哪些扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。查看更多 https//tools.ietf.org/html/rfc5161"
type: docs
weight: 460
url: /zh/net/aspose.email.clients.imap/imapclient/clientcapabilitiesasync/
---
## ClientCapabilitiesAsync(params string[]) {#clientcapabilitiesasync_2}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(params string[] capabilityNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| capabilityNames | String[] | 客户端支持的功能数组 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilitiesAsync(IConnection, params string[]) {#clientcapabilitiesasync}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(IConnection connection, 
    params string[] capabilityNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| capabilityNames | String[] | 客户端支持的功能数组 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilitiesAsync(CancellationToken, params string[]) {#clientcapabilitiesasync_3}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(CancellationToken token, 
    params string[] capabilityNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |
| capabilityNames | String[] | 客户端支持的功能数组 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilitiesAsync(IConnection, CancellationToken, params string[]) {#clientcapabilitiesasync_1}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public Task<string[]> ClientCapabilitiesAsync(IConnection connection, CancellationToken token, 
    params string[] capabilityNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| 令牌 | CancellationToken | 传播应取消操作的通知。 |
| capabilityNames | String[] | 客户端支持的功能数组 |

### 返回值

任务对象，带有此操作的委托

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


