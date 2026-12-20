---
title: "Notebook"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 170
url: /zh/python-net/aspose.email.clients.graph/notebook/
---

## Notebook class

https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0<br/>            OneNote 笔记本。

Notebook 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| Notebook() | 初始化 Notebook 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| created_by | 创建该项的用户、设备和应用程序的标识。<br/>            只读。 |
| created_date_time | 笔记本创建的日期和时间。<br/>            时间戳使用 ISO 8601 格式表示日期和时间信息，始终为 UTC 时间。<br/>            例如，2014 年 1 月 1 日午夜 UTC 表示为：'2014-01-01T00:00:00Z'。 <br/>            只读。 |
| is_created_date_time_specified | 指示是否已指定 CreatedDateTime 属性。 |
| id | 笔记本的唯一标识符。 <br/>            只读。 |
| is_default | 指示此笔记本是否为用户的默认笔记本。 <br/>            只读。 |
| is_default_specified | 指示是否已指定 IsDefault 属性。 |
| is_shared | 指示笔记本是否已共享。<br/>            如果为 true，则笔记本的内容可以被所有者之外的其他人查看。<br/>            只读。 |
| is_shared_specified | 指示是否已指定 IsShared 属性。 |
| last_modified_by | 创建该项的用户、设备和应用程序的标识。<br/>            只读。 |
| last_modified_date_time | 笔记本上次修改的日期和时间。<br/>            时间戳使用 ISO 8601 格式表示日期和时间信息，始终为 UTC 时间。<br/>            例如，2014 年 1 月 1 日午夜 UTC 表示为：'2014-01-01T00:00:00Z'。<br/>            只读。 |
| is_last_modified_date_time_specified | 指示是否已指定 LastModifiedDateTime 属性。 |
| links | 用于打开笔记本的链接。<br/>            oneNoteClientURL 链接在已安装 OneNote 本机客户端时打开笔记本。<br/>            oneNoteWebURL 链接在网页上的 OneNote 中打开笔记本。 |
| display_name | 笔记本的名称。 |
| section_groups_url | sectionGroups 导航属性的 URL，返回笔记本中的所有节组。<br/>            只读。 |
| sections_url | sections 导航属性的 URL，返回笔记本中的所有节。<br/>            只读。 |
| self | 可获取笔记本详细信息的端点。<br/>            只读。 |
| user_role | 可能的取值有：Owner、Contributor、Reader、None。<br/>            Owner 表示对笔记本的所有者级别访问权限。<br/>            Contributor 表示对笔记本的读写访问权限。<br/>            Reader 表示对笔记本的只读访问权限。<br/>            只读。 |

### 另请参阅

* namespace [aspose.email.clients.graph](/email/python-net/aspose.email.clients.graph/)
* assembly [Aspose.Email](/email/python-net/)

