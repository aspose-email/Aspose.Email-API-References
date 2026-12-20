---
title: "Класс VCardSecurity"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardSecurity класс. Представляет свойства безопасности vCard, публичный ключ контакта и степень распространения vCard."
type: docs
weight: 18750
url: /ru/net/aspose.email.personalinfo.vcard/vcardsecurity/
---
## VCardSecurity class

Представляет свойства безопасности VCard: открытый ключ контакта и степень распространения VCard.

```csharp
public sealed class VCardSecurity
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardSecurity](vcardsecurity/)() | Инициализирует новый экземпляр класса `VCardSecurity` без установленного ключа. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AccessClass](../../aspose.email.personalinfo.vcard/vcardsecurity/accessclass/) { get; set; } | Получает или задаёт степень распространения vCard. |
| [Encoding](../../aspose.email.personalinfo.vcard/vcardsecurity/encoding/) { get; set; } | Получает или задаёт кодировку, в которой хранится ключ. |
| [Key](../../aspose.email.personalinfo.vcard/vcardsecurity/key/) { get; set; } | Получает или задаёт публичный ключ или сертификат аутентификации контакта. |
| [MediaType](../../aspose.email.personalinfo.vcard/vcardsecurity/mediatype/) { get; set; } | Получает или задаёт тип медиа публичного ключа. |
| [Type](../../aspose.email.personalinfo.vcard/vcardsecurity/type/) { get; set; } | Получает или задаёт тип публичного ключа. |

## Методы

| Имя | Описание |
| --- | --- |
| [SaveToPEM](../../aspose.email.personalinfo.vcard/vcardsecurity/savetopem/#savetopem)(Stream) | Сохраняет ключ в поток в формате PEM. |
| [SaveToPEM](../../aspose.email.personalinfo.vcard/vcardsecurity/savetopem/#savetopem_1)(string) | Сохраняет ключ в файл в формате PEM. |

## Замечания

Эта группа доступна через [`Security`](../vcardcontact/security/). Она собирает свойства vCard KEY и CLASS. Используйте [`SaveToPEM`](./savetopem/) для записи ключа в виде сертификатного файла.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");

if (contact.Security.Key != null)
{
    contact.Security.SaveToPEM("john-doe.pem");
}
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


