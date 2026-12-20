---
title: "IEWSClient.MarkAllItems"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IEWSClient 方法。标记指定文件夹中的所有项目。"
type: docs
weight: 1240
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/markallitems/
---
## MarkAllItems(bool, params string[]) {#markallitems_2}

标记指定文件夹中的所有项目。

```csharp
public void MarkAllItems(bool read, params string[] folderIds)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| read | 布尔 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| folderIds | String[] | 用于处理的文件夹 uri 列表。 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAllItems(bool, bool, params string[]) {#markallitems_1}

标记指定文件夹中的所有项目。

```csharp
public void MarkAllItems(bool read, bool suppressReadReceipts, params string[] folderIds)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| read | 布尔 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| suppressReadReceipts | 布尔 | True 表示抑制发送消息的已读回执；否则为 false。 |
| folderIds | String[] | 用于处理的文件夹 uri 列表。 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAllItems(bool, bool, IEnumerable&lt;string&gt;) {#markallitems}

标记指定文件夹中的所有项目。

```csharp
public void MarkAllItems(bool read, bool suppressReadReceipts, IEnumerable<string> folderIds)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| read | 布尔 | 设置指定文件夹中消息的已读/未读状态。True 表示将文件夹中的消息标记为已读。False 表示将消息标记为未读。 |
| suppressReadReceipts | 布尔 | True 表示抑制发送消息的已读回执；否则为 false。 |
| folderIds | IEnumerable`1 | 用于处理的文件夹 uri 列表。 |

### 另请参见

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


