---
title: "类 ImapPageInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ImapPageInfo 类。包含使用分页方法检索的页面信息"
type: docs
weight: 15260
url: /zh/net/aspose.email.clients.imap/imappageinfo/
---
## ImapPageInfo class

在使用分页方法时，包含检索页面的信息。

```csharp
public class ImapPageInfo : PageInfo
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [AbsoluteOffset](../../aspose.email.clients/pageinfo/absoluteoffset/) { get; set; } | 获取添加到页面起始索引的额外偏移量。 |
| [Items](../../aspose.email.clients.imap/imappageinfo/items/) { get; } | 获取 ImapMessageInfo 对象的集合 |
| [ItemsPerPage](../../aspose.email.clients/pageinfo/itemsperpage/) { get; set; } | 页面中的项目数量。 |
| [LastPage](../../aspose.email.clients/pageinfo/lastpage/) { get; set; } | 指示当前页面是否为视图中的最后一页。 |
| override [NextPage](../../aspose.email.clients.imap/imappageinfo/nextpage/) { get; } | 下一页的信息；如果当前页面是最后一页，则为 null。 |
| [PageOffset](../../aspose.email.clients/pageinfo/pageoffset/) { get; set; } | 获取页面的偏移量。 |
| [TotalCount](../../aspose.email.clients/pageinfo/totalcount/) { get; set; } | 获取视图中项目的总计数 |

### 另请参见

* class [PageInfo](../../aspose.email.clients/pageinfo/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


