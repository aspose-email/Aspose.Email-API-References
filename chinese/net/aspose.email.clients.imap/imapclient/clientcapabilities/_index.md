---
title: "ImapClient.ClientCapabilities"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ImapClient 方法。通知服务器客户端支持哪些扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。查看更多 https//tools.ietf.org/html/rfc5161"
type: docs
weight: 450
url: /zh/net/aspose.email.clients.imap/imapclient/clientcapabilities/
---
## ClientCapabilities(params string[]) {#clientcapabilities_1}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public string[] ClientCapabilities(params string[] capabilityNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| capabilityNames | String[] | 客户端支持的功能数组 |

### 返回值

返回服务器支持的功能数组。

### 另请参见

* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)

---

## ClientCapabilities(IConnection, params string[]) {#clientcapabilities}

通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

```csharp
public string[] ClientCapabilities(IConnection connection, params string[] capabilityNames)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| capabilityNames | String[] | 客户端支持的功能数组 |

### 返回值

返回服务器支持的功能数组。

### 另请参见

* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


