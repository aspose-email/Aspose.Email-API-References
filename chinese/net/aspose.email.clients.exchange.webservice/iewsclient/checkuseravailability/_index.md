---
title: "IEWSClient.CheckUserAvailability"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。检查用户在指定时间窗口内的可用性"
type: docs
weight: 420
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/
---
## CheckUserAvailability(string, DateRange) {#checkuseravailability}

检查用户在指定时间窗口内的可用性。

```csharp
public ExchangeUserAvailability CheckUserAvailability(string user, DateRange timeWindow)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 用户 | 字符串 | 一个用户的 SMTP 地址。 |
| timeWindow | DateRange | 查询用户可用性的时间跨度。 |

### 返回值

[`ExchangeUserAvailability`](../../exchangeuseravailability/) containing user availability information.

### 另请参见

* class [ExchangeUserAvailability](../../exchangeuseravailability/)
* class [DateRange](../../daterange/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## CheckUserAvailability(StringCollection, DateRange) {#checkuseravailability_1}

检查用户在指定时间窗口内的可用性。

```csharp
public ExchangeUserAvailabilityCollection CheckUserAvailability(StringCollection users, 
    DateRange timeWindow)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 用户 | StringCollection | 多个用户的 SMTP 地址。 |
| timeWindow | DateRange | 查询用户可用性的时间跨度。 |

### 返回值

[`ExchangeUserAvailabilityCollection`](../../exchangeuseravailabilitycollection/) containing the users availability informaiton.

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *timeWindow* 或 *users* 为 `null`。 |

### 另请参见

* class [ExchangeUserAvailabilityCollection](../../exchangeuseravailabilitycollection/)
* class [DateRange](../../daterange/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


