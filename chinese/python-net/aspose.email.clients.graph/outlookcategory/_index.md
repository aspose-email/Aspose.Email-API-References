---
title: "OutlookCategory"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 190
url: /zh/python-net/aspose.email.clients.graph/outlookcategory/
---

## OutlookCategory class

表示用户可以用来对 Outlook 项目（如邮件和事件）进行分组的类别。<br/>            用户在主列表中定义类别，并且可以将一个或多个此类用户定义的类别应用于项目。<br/>            https://docs.microsoft.com/en-us/graph/api/resources/outlookcategory?view=graph-rest-1.0

OutlookCategory 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| OutlookCategory() | 初始化 [OutlookCategory](/email/python-net/aspose.email.clients.graph/outlookcategory/) 类的新实例。 |
| OutlookCategory(display_name, preset) | 初始化 OutlookCategory 类的新实例 |
| OutlookCategory(item_id, display_name, preset) | 初始化 OutlookCategory 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| id | 类别标识符 |
| display_name | 唯一名称，用于标识用户邮箱中的类别。 <br/>            创建类别后，名称无法更改。 |
| 颜色 | 预设颜色常量的字符串表示，用于描述类别，并映射到 25 种预定义颜色之一。<br/>            颜色的可能取值为预设常量，如 None、preset0 和 preset1。<br/>            每个预设常量进一步映射到一种颜色；实际颜色取决于显示该类别的 Outlook 客户端。 |
| 预设 | 用于描述类别的预设颜色常量，并映射到 25 种预定义颜色之一。<br/>            每个预设常量进一步映射到一种颜色；实际颜色取决于显示该类别的 Outlook 客户端。 |

### 另请参阅

* namespace [aspose.email.clients.graph](/email/python-net/aspose.email.clients.graph/)
* assembly [Aspose.Email](/email/python-net/)

