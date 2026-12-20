---
title: "类 AutodiscoverResponseCollectionTResponse"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.AutodiscoverResponseCollection1TResponse 类。表示对 Autodiscover 服务调用的响应集合"
type: docs
weight: 1680
url: /zh/net/aspose.email.clients.exchange/autodiscoverresponsecollection-1/
---
## AutodiscoverResponseCollection&lt;TResponse&gt; class

表示对 Autodiscover 服务调用的响应集合。

```csharp
public abstract class AutodiscoverResponseCollection<TResponse> : AutodiscoverResponse, 
    IEnumerable<TResponse>
    where TResponse : AutodiscoverResponse
```

| 参数 | 描述 |
| --- | --- |
| TResponse | 集合中响应的类型。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.email.clients.exchange/autodiscoverresponsecollection-1/count/) { get; } | 获取集合中响应的数量。 |
| [ErrorCode](../../aspose.email.clients.exchange/autodiscoverresponse/errorcode/) { get; } | 获取服务返回的错误代码。 |
| [ErrorMessage](../../aspose.email.clients.exchange/autodiscoverresponse/errormessage/) { get; } | 获取服务返回的错误消息。 |
| [Item](../../aspose.email.clients.exchange/autodiscoverresponsecollection-1/item/) { get; } | 获取指定索引处的响应。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetEnumerator](../../aspose.email.clients.exchange/autodiscoverresponsecollection-1/getenumerator/)() | 获取一个枚举器，用于遍历集合中的元素。 |

### 另请参见

* class [AutodiscoverResponse](../autodiscoverresponse/)
* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


