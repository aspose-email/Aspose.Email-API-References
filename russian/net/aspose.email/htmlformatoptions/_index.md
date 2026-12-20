---
title: "Перечисление HtmlFormatOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.HtmlFormatOptions. Определяет параметры сохранения сообщения в HTML. Значения могут быть комбинированы."
type: docs
weight: 16400
url: /ru/net/aspose.email/htmlformatoptions/
---
## HtmlFormatOptions enumeration

Определяет параметры сохранения сообщения в HTML. Значения могут быть объединены.

```csharp
[Flags]
public enum HtmlFormatOptions
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Нет параметров. |
| WriteHeader | `1` | Запишите заголовки сообщения над телом. |
| WriteCompleteEmailAddress | `2` | Запишите полные электронные адреса, а не только отображаемые имена, во всех заголовках. |
| WriteCompleteToEmailAddress | `4` | Запишите полный электронный адрес, а не только отображаемое имя, в заголовке `To`. |
| WriteCompleteFromEmailAddress | `8` | Укажите полный адрес электронной почты, а не только отображаемое имя, в заголовке `From`. |
| WriteCompleteCcEmailAddress | `10` | Укажите полный адрес электронной почты, а не только отображаемое имя, в заголовке `Cc`. |
| WriteCompleteBccEmailAddress | `20` | Укажите полный адрес электронной почты, а не только отображаемое имя, в заголовке `Bcc`. |
| DisplayAsOutlook | `40` | Запишите заголовок `From` так, как его отображает Outlook. |
| RenderCalendarEvent | `80` | Запишите детали календарного события, которое содержит сообщение. |
| RenderVCardInfo | `100` | Запишите детали vCard, которое содержит сообщение. |
| RenderTaskFields | `200` | Запишите поля задачи. |
| PrintFormat | `400` | Отформатируйте вывод для печати. |

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


