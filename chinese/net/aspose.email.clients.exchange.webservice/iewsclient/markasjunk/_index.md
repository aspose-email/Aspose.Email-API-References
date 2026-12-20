---
title: "IEWSClient.MarkAsJunk"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。"
type: docs
weight: 1270
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/markasjunk/
---
## MarkAsJunk(bool, params string[]) {#markasjunk_3}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

```csharp
public string[] MarkAsJunk(bool isJunk, params string[] messageUriEn)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | 布尔 | 指示邮件是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| messageUriEn | String[] | 消息 URI 数组 |

### 返回值

返回已移动到垃圾邮件文件夹的消息 ID 数组。

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, bool, params string[]) {#markasjunk_1}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

```csharp
public string[] MarkAsJunk(bool isJunk, bool moveItem, params string[] messageUriEn)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | 布尔 | 指示邮件是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 布尔 | 指示邮件是否已移动到垃圾邮件文件夹。 |
| messageUriEn | String[] | 消息 URI 数组 |

### 返回值

返回已移动到垃圾邮件文件夹的消息 ID 数组。

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, IEnumerable&lt;string&gt;) {#markasjunk_2}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

```csharp
public string[] MarkAsJunk(bool isJunk, IEnumerable<string> messageUriEn)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | 布尔 | 指示邮件是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| messageUriEn | IEnumerable`1 | 消息 URI 的枚举 |

### 返回值

返回被标记为垃圾邮件的消息项 ID。

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, bool, IEnumerable&lt;string&gt;) {#markasjunk}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

```csharp
public string[] MarkAsJunk(bool isJunk, bool moveItem, IEnumerable<string> messageUriEn)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | 布尔 | 指示邮件是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 布尔 | 指示邮件是否已移动到垃圾邮件文件夹。 |
| messageUriEn | IEnumerable`1 | 消息 URI 的枚举 |

### 返回值

返回已移动到垃圾邮件文件夹的消息 ID 数组。

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, bool, IEnumerable&lt;string&gt;, out string[], out string[], out string[]) {#markasjunk_4}

MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

```csharp
public void MarkAsJunk(bool isJunk, bool moveItem, IEnumerable<string> messageUriEn, 
    out string[] movedMessageIds, out string[] failedMessageIds, out string[] errorMessages)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | 布尔 | 指示邮件是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | 布尔 | 指示邮件是否已移动到垃圾邮件文件夹。 |
| messageUriEn | IEnumerable`1 | 消息 URI 的枚举 |
| movedMessageIds | String[]& | 返回已移动到垃圾邮件文件夹的消息 ID 数组。 |
| failedMessageIds | String[]& | 返回未移动到垃圾邮件文件夹的消息 ID 数组。 |
| errorMessages | String[]& | 失败操作的错误信息 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


