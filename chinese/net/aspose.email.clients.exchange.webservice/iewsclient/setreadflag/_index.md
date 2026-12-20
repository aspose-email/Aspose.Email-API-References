---
title: "IEWSClient.SetReadFlag"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。设置读取标志"
type: docs
weight: 1420
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/setreadflag/
---
## SetReadFlag(string) {#setreadflag}

设置已读标记。

```csharp
public void SetReadFlag(string messageUri)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息的 URI。 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SetReadFlag(string, bool) {#setreadflag_1}

将指定的消息标记为已读。

```csharp
public void SetReadFlag(string messageUri, bool isRead)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | 字符串 | 消息 URI。 |
| isRead | 布尔 | 指示消息是否已读取的值 |

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageUri* 为 `null` 或 `empty`。 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


