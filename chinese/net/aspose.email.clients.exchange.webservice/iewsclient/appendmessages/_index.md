---
title: "IEWSClient.AppendMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。将邮件上传到指定文件夹"
type: docs
weight: 380
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/appendmessages/
---
## AppendMessages(params MailMessage[]) {#appendmessages}

将邮件消息上传到指定的文件夹

```csharp
public string[] AppendMessages(params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | MailMessage[] | 要上传的消息 |

### 返回值

已创建消息的 URI 列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(IEnumerable&lt;MailMessage&gt;) {#appendmessages_1}

将邮件消息上传到指定的文件夹

```csharp
public string[] AppendMessages(IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | IEnumerable`1 | 要上传的消息 |

### 返回值

已创建消息的 URI 列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(string, params MailMessage[]) {#appendmessages_2}

将邮件消息上传到指定的文件夹

```csharp
public string[] AppendMessages(string folderUri, params MailMessage[] messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于上传消息的文件夹 URI。 |
| 消息 | MailMessage[] | 要上传的消息 |

### 返回值

已创建消息的 URI 列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(string, IEnumerable&lt;MailMessage&gt;) {#appendmessages_3}

将邮件上传到指定文件夹

```csharp
public string[] AppendMessages(string folderUri, IEnumerable<MailMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于上传消息的文件夹 URI。 |
| 消息 | IEnumerable`1 | 要上传的消息 |

### 返回值

已创建消息的 URI 列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## AppendMessages(string, IEnumerable&lt;MapiMessage&gt;) {#appendmessages_4}

将 MAPI 消息上传到指定文件夹

```csharp
public string[] AppendMessages(string folderUri, IEnumerable<MapiMessage> messages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | 字符串 | 用于上传消息的文件夹 URI。 |
| 消息 | IEnumerable`1 | 要上传的消息 |

### 返回值

已创建消息的 URI 列表

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


