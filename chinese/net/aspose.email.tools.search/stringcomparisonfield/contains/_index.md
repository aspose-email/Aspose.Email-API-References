---
title: "StringComparisonField.Contains"
second_title: "Aspose.Email 的 .NET API 参考"
description: "StringComparisonField 方法。指示消息中的字段必须包含指定的值"
type: docs
weight: 10
url: /zh/net/aspose.email.tools.search/stringcomparisonfield/contains/
---
## Contains(string) {#contains}

指示消息中的字段必须包含指定的值。

```csharp
public MailQuery Contains(string value)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | 字符串 | 该值。 |

### 返回值

[`MailQuery`](../../mailquery/) that represents search query (one searching criterion).

### 另请参见

* class [MailQuery](../../mailquery/)
* class [StringComparisonField](../)
* namespace [Aspose.Email.Tools.Search](../../stringcomparisonfield/)
* assembly [Aspose.Email](../../../)

---

## Contains(string, bool) {#contains_1}

指示消息中的字段必须包含指定的值。

```csharp
public MailQuery Contains(string value, bool ignoreCase)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | 字符串 | 该值。 |
| ignoreCase | 布尔 | true 表示在比较期间忽略大小写；否则为 false。 |

### 返回值

[`MailQuery`](../../mailquery/) that represents search query (one searching criterion).

### 异常

| 异常 | 条件 |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | value;字段值不应为 null 或空 |

### 另请参见

* class [MailQuery](../../mailquery/)
* class [StringComparisonField](../)
* namespace [Aspose.Email.Tools.Search](../../stringcomparisonfield/)
* assembly [Aspose.Email](../../../)


