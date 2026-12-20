---
title: "类 JmapSessionInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Jmap.JmapSessionInfo 类。JMAP 会话资源。一次性通过 GET（无正文）从已知 URL 获取并缓存，描述服务器功能、账户以及用于每个后续请求的 URL 模板。"
type: docs
weight: 15670
url: /zh/net/aspose.email.clients.jmap/jmapsessioninfo/
---
## JmapSessionInfo class

JMAP 会话资源。一次性（GET，无正文）从已知 URL 获取并缓存；描述服务器功能、账户以及后续每个请求使用的 URL 模板。

```csharp
public sealed class JmapSessionInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [JmapSessionInfo](jmapsessioninfo/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Accounts](../../aspose.email.clients.jmap/jmapsessioninfo/accounts/) { get; } | 账户 ID 到账户信息的映射。 |
| [ApiUrl](../../aspose.email.clients.jmap/jmapsessioninfo/apiurl/) { get; } | 用于 POST JMAP 方法调用请求的端点。 |
| [Capabilities](../../aspose.email.clients.jmap/jmapsessioninfo/capabilities/) { get; } | 以功能 URN 为键，例如 "urn:ietf:params:jmap:core" → 功能设置。 |
| [DownloadUrl](../../aspose.email.clients.jmap/jmapsessioninfo/downloadurl/) { get; } | 用于下载 Blob 的 URL 模板，包含 {accountId},{blobId},{type},{name} 占位符。 |
| [EventSourceUrl](../../aspose.email.clients.jmap/jmapsessioninfo/eventsourceurl/) { get; } | 用于推送 EventSource 流的 URL 模板；客户端存储但不打开实时流。 |
| [PrimaryAccounts](../../aspose.email.clients.jmap/jmapsessioninfo/primaryaccounts/) { get; } | 功能 URN → 默认用于该功能的账户 ID。 |
| [State](../../aspose.email.clients.jmap/jmapsessioninfo/state/) { get; } | 不透明字符串；每当 Session 对象中的任何内容更改时都会变化。 |
| [UploadUrl](../../aspose.email.clients.jmap/jmapsessioninfo/uploadurl/) { get; } | 包含 {accountId} 占位符的 URL 模板；用于 Blob 上传的 POST 目标。 |
| [Username](../../aspose.email.clients.jmap/jmapsessioninfo/username/) { get; } | 已认证用户的用户名。 |

### 另请参见

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


