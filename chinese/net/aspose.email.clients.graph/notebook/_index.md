---
title: "类 Notebook"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.Notebook 类。https//docs.microsoft.com/enus/graph/api/resources/notebookviewgraphrest1.0 一个 OneNote 笔记本"
type: docs
weight: 14750
url: /zh/net/aspose.email.clients.graph/notebook/
---
## Notebook class

https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0 一个 OneNote 笔记本。

```csharp
public class Notebook
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [Notebook](notebook/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CreatedBy](../../aspose.email.clients.graph/notebook/createdby/) { get; } | 创建该项的用户、设备和应用程序的标识。只读。 |
| [CreatedDateTime](../../aspose.email.clients.graph/notebook/createddatetime/) { get; } | 笔记本创建的日期和时间。时间戳使用 ISO 8601 格式表示日期和时间信息，始终为 UTC 时间。例如，2014 年 1 月 1 日午夜 UTC 表示为：'2014-01-01T00:00:00Z'。只读。 |
| [DisplayName](../../aspose.email.clients.graph/notebook/displayname/) { get; set; } | 笔记本的名称。 |
| [Id](../../aspose.email.clients.graph/notebook/id/) { get; } | 笔记本的唯一标识符。只读。 |
| [IsCreatedDateTimeSpecified](../../aspose.email.clients.graph/notebook/iscreateddatetimespecified/) { get; set; } | 指示是否已指定 CreatedDateTime 属性。 |
| [IsDefault](../../aspose.email.clients.graph/notebook/isdefault/) { get; } | 指示此笔记本是否为用户的默认笔记本。只读。 |
| [IsDefaultSpecified](../../aspose.email.clients.graph/notebook/isdefaultspecified/) { get; set; } | 指示是否已指定 IsDefault 属性。 |
| [IsLastModifiedDateTimeSpecified](../../aspose.email.clients.graph/notebook/islastmodifieddatetimespecified/) { get; set; } | 指示是否已指定 LastModifiedDateTime 属性。 |
| [IsShared](../../aspose.email.clients.graph/notebook/isshared/) { get; } | 指示笔记本是否已共享。如果为 true，则笔记本内容可被所有者之外的其他人查看。只读。 |
| [IsSharedSpecified](../../aspose.email.clients.graph/notebook/issharedspecified/) { get; set; } | 指示是否已指定 IsShared 属性。 |
| [LastModifiedBy](../../aspose.email.clients.graph/notebook/lastmodifiedby/) { get; } | 创建该项的用户、设备和应用程序的标识。只读。 |
| [LastModifiedDateTime](../../aspose.email.clients.graph/notebook/lastmodifieddatetime/) { get; } | 笔记本上次修改的日期和时间。时间戳使用 ISO 8601 格式表示日期和时间信息，始终为 UTC 时间。例如，2014 年 1 月 1 日午夜 UTC 表示为：'2014-01-01T00:00:00Z'。只读。 |
| [Links](../../aspose.email.clients.graph/notebook/links/) { get; set; } | 用于打开笔记本的链接。oneNoteClientURL 链接在已安装 OneNote 本机客户端时打开笔记本。oneNoteWebURL 链接在网页上的 OneNote 中打开笔记本。 |
| [SectionGroupsUrl](../../aspose.email.clients.graph/notebook/sectiongroupsurl/) { get; } | 用于 sectionGroups 导航属性的 URL，返回笔记本中的所有章节组。只读。 |
| [SectionsUrl](../../aspose.email.clients.graph/notebook/sectionsurl/) { get; } | 用于 sections 导航属性的 URL，返回笔记本中的所有章节。只读。 |
| [Self](../../aspose.email.clients.graph/notebook/self/) { get; } | 可获取笔记本详细信息的端点。只读。 |
| [UserRole](../../aspose.email.clients.graph/notebook/userrole/) { get; } | 可能的值有：Owner、Contributor、Reader、None。Owner 表示对笔记本的所有者级别访问。Contributor 表示对笔记本的读/写访问。Reader 表示对笔记本的只读访问。只读。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


