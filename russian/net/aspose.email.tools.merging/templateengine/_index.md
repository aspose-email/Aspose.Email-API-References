---
title: "Класс TemplateEngine"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Tools.Merging.TemplateEngine. Этот класс использует указанный шаблон для создания сообщений EMail"
type: docs
weight: 19760
url: /ru/net/aspose.email.tools.merging/templateengine/
---
## TemplateEngine class

Этот класс использует указанный шаблон для создания электронных сообщений.

```csharp
public sealed class TemplateEngine
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TemplateEngine](templateengine/#constructor)(MailMessage) | Инициализирует новый экземпляр класса `TemplateEngine`. |
| [TemplateEngine](templateengine/#constructor_1)(string) | Инициализирует новый экземпляр класса `TemplateEngine`. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetTemplateFields](../../aspose.email.tools.merging/templateengine/gettemplatefields/)() | Получить список имён полей шаблона. |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate)(DataRowCollection) | Создаёт экземпляр шаблона с DataRowCollection в качестве источника данных. |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_2)(DataTable) | Создаёт экземпляр шаблона с DataTable в качестве источника данных. |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_4)(IDataReader) | Создаёт экземпляр шаблона с IDataReader в качестве источника данных. |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_1)(DataRowCollection, IColumnMappingCollection) | Создаёт экземпляр шаблона с DataRowCollection в качестве источника данных. |
| [Instantiate](../../aspose.email.tools.merging/templateengine/instantiate/#instantiate_3)(DataTable, IColumnMappingCollection) | Создаёт экземпляр шаблона с DataTable в качестве источника данных. |
| [IsRoutineRegistered](../../aspose.email.tools.merging/templateengine/isroutineregistered/)(string) | Определяет, зарегистрировано ли имя процедуры шаблона в движке шаблонов. |
| [Merge](../../aspose.email.tools.merging/templateengine/merge/#merge_1)(DataRow) | Объединить исходный DataRow с шаблоном. |
| [Merge](../../aspose.email.tools.merging/templateengine/merge/#merge)(MailMessage) | Объединить исходный MailMessage с шаблоном |
| [RegisterRoutine](../../aspose.email.tools.merging/templateengine/registerroutine/)(string, TemplateRoutine) | Регистрирует процедуру шаблона в движке шаблонов. |
| [Reset](../../aspose.email.tools.merging/templateengine/reset/)() | Сбрасывает этот экземпляр. |
| [UnregisterRoutine](../../aspose.email.tools.merging/templateengine/unregisterroutine/)(string) | Отменяет регистрацию шаблонной процедуры в шаблонном движке по имени. |

### См. также

* namespace [Aspose.Email.Tools.Merging](../../aspose.email.tools.merging/)
* assembly [Aspose.Email](../../)


