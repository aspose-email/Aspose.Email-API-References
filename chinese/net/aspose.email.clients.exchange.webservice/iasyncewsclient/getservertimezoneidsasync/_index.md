---
title: "IAsyncEwsClient.GetServerTimeZoneIdsAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IAsyncEwsClient 方法。GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区标识信息"
type: docs
weight: 380
url: /zh/net/aspose.email.clients.exchange.webservice/iasyncewsclient/getservertimezoneidsasync/
---
## IAsyncEwsClient.GetServerTimeZoneIdsAsync method

GetServerTimeZoneIds 返回在 Exchange 服务器上可用的时区 ID 信息。

```csharp
public Task<string[]> GetServerTimeZoneIdsAsync(IEnumerable<string> timeZoneIds, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeZoneIds | IEnumerable`1 | 用于检查服务器上时区是否存在的时区标识符。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

返回 Exchange 服务器上可用的时区 ID 数组。

### 另请参见

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


