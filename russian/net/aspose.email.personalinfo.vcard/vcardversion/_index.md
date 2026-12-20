---
title: "Перечисление VCardVersion"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.VCard.VCardVersion. Перечисляет версии формата vCard."
type: docs
weight: 18850
url: /ru/net/aspose.email.personalinfo.vcard/vcardversion/
---
## VCardVersion enumeration

Перечисляет версии формата vCard.

```csharp
public enum VCardVersion
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| V21 | `0` | Версия vCard 2.1, версия по умолчанию и наиболее широко поддерживаемая. |
| V30 | `1` | Версия vCard 3.0, как определено в RFC 2426. |
| V40 | `2` | Версия vCard 4.0, как определено в RFC 6350. |

## Замечания

Версия определяет, какие свойства может содержать файл vCard и как они записываются. Передайте её в [`VCardSaveOptions`](../vcardsaveoptions/vcardsaveoptions/), чтобы выбрать версию, в которой сохраняется контакт; при загрузке версия определяется из самого файла.

Версия 2.1 является наиболее широко поддерживаемой, тогда как 4.0, определённая в RFC 6350, самая функциональная.

## Примеры

[C#]

```csharp
contact.Save("john-doe.vcf", new VCardSaveOptions(VCardVersion.V30));
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


