---
title: "委托 AutodiscoverRedirectionUrlValidationCallback"
second_title: "Aspose.Email 的 .NET API 参考"
description: "定义由 AutodiscoverService 使用的委托，以询问是否可以使用 redirectionUrl"
type: docs
weight: 1660
url: /zh/net/aspose.email.clients.exchange/autodiscoverredirectionurlvalidationcallback/
---
## AutodiscoverRedirectionUrlValidationCallback delegate

定义 AutodiscoverService 使用的委托，用于询问是否可以使用 redirectionUrl。

```csharp
public delegate bool AutodiscoverRedirectionUrlValidationCallback(string redirectionUrl);
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| redirectionUrl | 字符串 | Autodiscover 想要使用的重定向 URL。 |

### 返回值

如果允许 Autodiscover 使用此 URL，委托返回 true。

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


