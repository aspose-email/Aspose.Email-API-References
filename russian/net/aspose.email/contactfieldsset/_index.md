---
title: "Перечисление ContactFieldsSet"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.ContactFieldsSet. Определяет группы полей контакта, записываемые при сохранении контакта в MHTML. Значения могут комбинироваться"
type: docs
weight: 16100
url: /ru/net/aspose.email/contactfieldsset/
---
## ContactFieldsSet enumeration

Определяет группы полей контакта, записываемые при сохранении контакта в MHTML. Значения могут быть объединены.

```csharp
[Flags]
public enum ContactFieldsSet
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Нет полей; записываются только заметки контакта. |
| NameInfo | `1` | Поля имени. |
| PersonalInfo | `2` | Поля личной информации. |
| ProfessionalInfo | `4` | Поля профессиональной информации. |
| PhysicalAddresses | `8` | Почтовые адреса. |
| Telephones | `10` | Телефонные номера. |
| ElectronicAddresses | `20` | Адреса электронной почты и номера факсов. |
| Events | `40` | Даты, такие как день рождения. |
| OtherFields | `80` | Другие поля. |
| AllExisting | `100` | Все поля, имеющие значение. |

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


