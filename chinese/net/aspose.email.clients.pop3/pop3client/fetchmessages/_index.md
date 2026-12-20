---
title: "Pop3Client.FetchMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Pop3Client 方法。获取邮件"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.pop3/pop3client/fetchmessages/
---
## FetchMessages(IEnumerable&lt;int&gt;) {#fetchmessages_2}

获取消息

```csharp
public IList<MailMessage> FetchMessages(IEnumerable<int> sequenceNumbers)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sequenceNumbers | IEnumerable`1 | 邮件的序列号 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) 对象列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable&lt;string&gt;) {#fetchmessages_3}

获取消息

```csharp
public IList<MailMessage> FetchMessages(IEnumerable<string> uids)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uids | IEnumerable`1 | 邮件的序列号 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) 对象列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IConnection, IEnumerable&lt;int&gt;) {#fetchmessages}

获取消息

```csharp
public IList<MailMessage> FetchMessages(IConnection connection, IEnumerable<int> sequenceNumbers)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| sequenceNumbers | IEnumerable`1 | 邮件的序列号 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) 对象列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IConnection, IEnumerable&lt;string&gt;) {#fetchmessages_1}

获取消息

```csharp
public IList<MailMessage> FetchMessages(IConnection connection, IEnumerable<string> uids)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 连接 | IConnection | 与服务器的连接 |
| uids | IEnumerable`1 | 邮件的序列号 |

### 返回值

[`MailMessage`](../../../aspose.email/mailmessage/) 对象列表

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


