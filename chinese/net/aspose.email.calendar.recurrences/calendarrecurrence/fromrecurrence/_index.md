---
title: "CalendarRecurrence.FromRecurrence"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CalendarRecurrence 方法。从 Microsoft Exchange Web Services 使用的 XML 重复模式创建一个重复实例。"
type: docs
weight: 30
url: /zh/net/aspose.email.calendar.recurrences/calendarrecurrence/fromrecurrence/
---
## FromRecurrence(string) {#fromrecurrence}

从 Microsoft Exchange Web Services 使用的 XML 重复模式创建一个重复。

```csharp
public static CalendarRecurrence FromRecurrence(string xmlString)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| xmlString | 字符串 | 模式的 XML 文本。 |

### 返回值

XML 描述的 [`CalendarRecurrence`](../)。

### 异常

| 异常 | 条件 |
| --- | --- |
| XmlException | *xmlString* 不是格式良好的 XML。 |

### 另请参见

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)

---

## FromRecurrence(XmlElement) {#fromrecurrence_1}

从包含 Microsoft Exchange Web Services 使用的 XML 重复模式的 XmlElement 创建一个重复。

```csharp
public static CalendarRecurrence FromRecurrence(XmlElement xmlElement)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| xmlElement | XmlElement | 保存模式的元素。 |

### 返回值

元素描述的 [`CalendarRecurrence`](../)。

## 备注

当模式已经是已解析的更大 XML 文档的一部分时，请使用此重载。

### 另请参见

* class [CalendarRecurrence](../)
* namespace [Aspose.Email.Calendar.Recurrences](../../calendarrecurrence/)
* assembly [Aspose.Email](../../../)


