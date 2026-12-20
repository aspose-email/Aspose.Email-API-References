---
title: "IEWSClient.AppendMessage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。将邮件上传到指定文件夹"
type: docs
weight: 370
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/appendmessage/
---
## AppendMessage(MapiMessage) {#appendmessage_1}

将邮件消息上传到指定的文件夹

```csharp
public string AppendMessage(MapiMessage mapiMessage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiMessage | MapiMessage | 要上传的消息 |

### 返回值

已创建消息的 uri

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MapiMessage, bool) {#appendmessage_2}

将邮件消息上传到指定的文件夹

```csharp
public string AppendMessage(MapiMessage mapiMessage, bool markAsSent)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiMessage | MapiMessage | 要上传的消息 |
| markAsSent | 布尔 | 一个指示该消息应作为已发送邮件还是草稿追加的值。 |

### 返回值

已创建消息的 uri

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MapiMessage, bool) {#appendmessage_4}

将邮件消息上传到指定的文件夹

```csharp
public string AppendMessage(string folderUri, MapiMessage mapiMessage, bool markAsSent)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于上传消息的文件夹 URI。 |
| mapiMessage | MapiMessage | 要上传的消息 |
| markAsSent | 布尔 | 一个指示该消息应作为已发送邮件还是草稿追加的值。 |

### 返回值

已创建消息的 uri

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | 未指定文件夹 |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *mapiMessage* 为 `null` |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(MailMessage) {#appendmessage}

将邮件上传到收件箱文件夹

```csharp
public string AppendMessage(MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要上传的消息 |

### 返回值

已创建消息的 uri

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessage(string, MailMessage) {#appendmessage_3}

将邮件消息上传到指定的文件夹

```csharp
public string AppendMessage(string folderUri, MailMessage message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于上传消息的文件夹 URI。 |
| message | MailMessage | 要上传的消息 |

### 返回值

已创建消息的 uri

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


