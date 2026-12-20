---
title: "ExchangeClient.MoveMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "ExchangeClient 方法。移动消息。"
type: docs
weight: 330
url: /zh/net/aspose.email.clients.exchange.dav/exchangeclient/movemessage/
---
## MoveMessage(ExchangeMessageInfo, string) {#movemessage}

移动该消息。

```csharp
public void MoveMessage(ExchangeMessageInfo msgInfo, string destinationFolderUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msgInfo | ExchangeMessageInfo | 表示从 Exchange Store 获取的电子邮件消息信息。 |
| destinationFolderUri | 字符串 | 目标文件夹的 URI。 |

### 另请参见

* class [ExchangeMessageInfo](../../../aspose.email.clients.exchange/exchangemessageinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessage(ExchangeMessageInfo, string, bool) {#movemessage_1}

移动该消息。

```csharp
public void MoveMessage(ExchangeMessageInfo msgInfo, string destinationFolderUri, bool overwrite)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msgInfo | ExchangeMessageInfo | 表示从 Exchange Store 获取的电子邮件消息信息。 |
| destinationFolderUri | 字符串 | 目标文件夹的 URI。 |
| overwrite | 布尔 | 指定在处理 MOVE 操作时服务器是否应覆盖已有的消息。 |

### 另请参见

* class [ExchangeMessageInfo](../../../aspose.email.clients.exchange/exchangemessageinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessage(string, string) {#movemessage_3}

移动该消息。

```csharp
public void MoveMessage(string destinationFolderUri, string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destinationFolderUri | 字符串 | 目标文件夹的 URI。 |
| messageUri | 字符串 | 表示电子邮件消息的 URI。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## MoveMessage(string, bool, string) {#movemessage_2}

移动该消息。

```csharp
public void MoveMessage(string destinationFolderUri, bool overwrite, string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| destinationFolderUri | 字符串 | 目标文件夹的 URI。 |
| overwrite | 布尔 | 指定在处理 MOVE 操作时服务器是否应覆盖已有的消息。 |
| messageUri | 字符串 | 表示电子邮件消息的 URI。 |

### 另请参见

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


