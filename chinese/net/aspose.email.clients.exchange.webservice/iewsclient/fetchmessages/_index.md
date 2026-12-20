---
title: "IEWSClient.FetchMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。获取指定的消息"
type: docs
weight: 820
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/
---
## FetchMessages(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) {#fetchmessages_2}

获取指定的消息

```csharp
public MailMessageCollection FetchMessages(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | IEnumerable`1 | 一个包含待检索消息 URI 的 StringCollection |
| extendedProperties | IEnumerable`1 | 扩展属性的枚举 |

### 返回值

包含已获取消息的 [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* 为 `null` |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable&lt;string&gt;) {#fetchmessages_1}

获取指定的消息

```csharp
public MailMessageCollection FetchMessages(IEnumerable<string> uris)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | IEnumerable`1 | 一个包含待检索消息 URI 的 StringCollection |

### 返回值

包含已获取消息的 [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *uris* 为 `null` |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(IEnumerable&lt;ExchangeMessageInfo&gt;) {#fetchmessages}

获取指定的消息

```csharp
public MailMessageCollection FetchMessages(IEnumerable<ExchangeMessageInfo> messageInfos)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfos | IEnumerable`1 | 要检索的消息的 IEnumerable&lt;ExchangeMessageInfo&gt; "/> |

### 返回值

包含已获取消息的 [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageInfos* 为 `null` |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* class [ExchangeMessageInfo](../../../aspose.email.clients.exchange/exchangemessageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMessages(StringCollection) {#fetchmessages_3}

获取指定的消息

```csharp
public MailMessageCollection FetchMessages(StringCollection messageUris)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUris | StringCollection | 一个包含待检索消息 URI 的 StringCollection |

### 返回值

包含已获取消息的 [`MailMessageCollection`](../../../aspose.email/mailmessagecollection/)

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *messageUris* 为 `null` |

### 另请参见

* class [MailMessageCollection](../../../aspose.email/mailmessagecollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


