---
title: "IEWSClient.FetchMapiMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。获取指定的消息"
type: docs
weight: 780
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/
---
## FetchMapiMessages(IEnumerable&lt;string&gt;) {#fetchmapimessages}

获取指定的消息

```csharp
public MapiMessage[] FetchMapiMessages(IEnumerable<string> uris)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | IEnumerable`1 | 一个 IEnumerable&lt;string&gt; "/>，其中包含要检索的消息 uri |

### 返回值

一个包含已获取消息的[`MapiMessage`](../../../aspose.email.mapi/mapimessage/)数组

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## FetchMapiMessages(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) {#fetchmapimessages_1}

获取指定的消息

```csharp
public MapiMessage[] FetchMapiMessages(IEnumerable<string> uris, 
    IEnumerable<PropertyDescriptor> extendedProperties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | IEnumerable`1 | 一个包含待检索消息 URI 的 StringCollection |
| extendedProperties | IEnumerable`1 | 扩展属性的枚举 |

### 返回值

一个包含已获取消息的[`MapiMessage`](../../../aspose.email.mapi/mapimessage/)数组

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


