---
title: "Перечисление MhtFormatOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.MhtFormatOptions. Определяет параметры для сохранения сообщения в MHTML. Значения могут быть объединены."
type: docs
weight: 18070
url: /ru/net/aspose.email/mhtformatoptions/
---
## MhtFormatOptions enumeration

Определяет параметры сохранения сообщения в MHTML. Значения могут быть объединены.

```csharp
[Flags]
public enum MhtFormatOptions
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Нет параметров. |
| WriteHeader | `1` | Запишите заголовки сообщения над телом. |
| WriteOutlineAttachments | `2` | Записать список вложений в заголовки. |
| WriteCompleteEmailAddress | `4` | Запишите полные электронные адреса, а не только отображаемые имена, во всех заголовках. |
| NoEncodeCharacters | `8` | Не применять кодировку передачи к символам тела сообщения. |
| HideExtraPrintHeader | `10` | Скрыть заголовок страницы. |
| WriteCompleteToEmailAddress | `20` | Запишите полный электронный адрес, а не только отображаемое имя, в заголовке `To`. |
| WriteCompleteFromEmailAddress | `40` | Укажите полный адрес электронной почты, а не только отображаемое имя, в заголовке `From`. |
| WriteCompleteCcEmailAddress | `80` | Укажите полный адрес электронной почты, а не только отображаемое имя, в заголовке `Cc`. |
| WriteCompleteBccEmailAddress | `100` | Укажите полный адрес электронной почты, а не только отображаемое имя, в заголовке `Bcc`. |
| RenderCalendarEvent | `200` | Запишите детали календарного события, которое содержит сообщение. |
| SkipByteOrderMarkInBody | `400` | Не записывать маркер порядка байтов (BOM) в начале тела сообщения. |
| RenderVCardInfo | `800` | Запишите детали vCard, которое содержит сообщение. |
| DisplayAsOutlook | `1000` | Запишите заголовок `From` так, как его отображает Outlook. |
| RenderTaskFields | `2000` | Запишите поля задачи. |

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


