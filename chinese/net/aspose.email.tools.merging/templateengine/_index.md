---
title: "类 TemplateEngine"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Tools.Merging.TemplateEngine 类。此类使用指定的模板来构建电子邮件消息"
type: docs
weight: 19760
url: /zh/net/aspose.email.tools.merging/templateengine/
---
## TemplateEngine class

此类使用指定的模板构建电子邮件。

```csharp
public sealed class TemplateEngine
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TemplateEngine](templateengine/#constructor)(MailMessage) | 初始化 `TemplateEngine` 类的新实例。 |
| [TemplateEngine](templateengine/#constructor_1)(string) | 初始化 `TemplateEngine` 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetTemplateFields](../../aspose.email.tools.merging/templateengine/gettemplatefields/)() | 获取模板字段名称列表。 |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate)(DataRowCollection) | 使用 DataRowCollection 作为数据源实例化模板。 |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_2)(DataTable) | 使用 DataTable 作为数据源实例化模板。 |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_4)(IDataReader) | 使用 IDataReader 作为数据源实例化模板。 |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_1)(DataRowCollection, IColumnMappingCollection) | 使用 DataRowCollection 作为数据源实例化模板。 |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_3)(DataTable, IColumnMappingCollection) | 使用 DataTable 作为数据源实例化模板。 |
| [IsRoutineRegistered](../../aspose.email.tools.merging/templateengine/isroutineregistered/)(string) | 确定模板例程的名称是否已在模板引擎中注册。 |
| [Merge](../../aspose.email.tools.merging/templateengine/merge/#merge_1)(DataRow) | 将源 DataRow 与模板合并。 |
| [Merge](../../aspose.email.tools.merging/templateengine/merge/#merge)(MailMessage) | 将源 MailMessage 与模板合并 |
| [RegisterRoutine](../../aspose.email.tools.merging/templateengine/registerroutine/)(string, TemplateRoutine) | 将模板例程注册到模板引擎。 |
| [Reset](../../aspose.email.tools.merging/templateengine/reset/)() | 重置此实例。 |
| [UnregisterRoutine](../../aspose.email.tools.merging/templateengine/unregisterroutine/)(string) | 按名称从模板引擎中注销模板例程。 |

### 另请参见

* namespace [Aspose.Email.Tools.Merging](../../aspose.email.tools.merging/)
* assembly [Aspose.Email](../../)


