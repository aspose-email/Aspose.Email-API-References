---
title: "Перечисление Gender"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.Gender. Указывает пол человека"
type: docs
weight: 18410
url: /ru/net/aspose.email.personalinfo/gender/
---
## Gender enumeration

Указывает пол человека.

```csharp
public enum Gender
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Unspecified | `0` | Пол не определён. Пол контакта не указан или неизвестен. |
| Female | `1` | Женский пол. Используется для указания, что контакт идентифицирует себя как женщина. |
| Male | `2` | Мужской пол. Используется для указания того, что контакт идентифицирует себя как мужской. |

## Замечания

Используйте свойство [`Gender`](../contact/gender/) для указания или получения информации о поле контакта. Это свойство в основном используется для персонализации контактов и индексации.

## Примеры

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";
contact.Gender = Gender.Male;
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


