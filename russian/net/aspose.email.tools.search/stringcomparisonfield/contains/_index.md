---
title: "StringComparisonField.Contains"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод StringComparisonField. Указывает, что поле в сообщении должно содержать указанное значение"
type: docs
weight: 10
url: /ru/net/aspose.email.tools.search/stringcomparisonfield/contains/
---
## Contains(string) {#contains}

Указывает, что поле в сообщении должно содержать указанное значение.

```csharp
public MailQuery Contains(string value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | String | Значение. |

### Возвращаемое значение

[`MailQuery`](../../mailquery/) that represents search query (one searching criterion).

### См. также

* class [MailQuery](../../mailquery/)
* class [StringComparisonField](../)
* namespace [Aspose.Email.Tools.Search](../../stringcomparisonfield/)
* assembly [Aspose.Email](../../../)

---

## Contains(string, bool) {#contains_1}

Указывает, что поле в сообщении должно содержать указанное значение.

```csharp
public MailQuery Contains(string value, bool ignoreCase)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | String | Значение. |
| ignoreCase | Boolean | true, чтобы игнорировать регистр при сравнении; иначе — false. |

### Возвращаемое значение

[`MailQuery`](../../mailquery/) that represents search query (one searching criterion).

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | value;Значение поля не должно быть null или пустым |

### См. также

* class [MailQuery](../../mailquery/)
* class [StringComparisonField](../)
* namespace [Aspose.Email.Tools.Search](../../stringcomparisonfield/)
* assembly [Aspose.Email](../../../)


