---
title: "MapiContact.SetBodyContent"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Устанавливает содержимое тела."
type: docs
weight: 180
url: /ru/net/aspose.email.mapi/mapicontact/setbodycontent/
---
## MapiContact.SetBodyContent method

Устанавливает содержимое тела.

```csharp
public override void SetBodyContent(string content, BodyContentType contentType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Текст тела. |
| contentType | BodyContentType | Формат *content*. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *content* равен `null` или пустой. |

## Замечания

Предназначено для установки содержимого тела сообщения в форматах RTF, HTML или обычного текста. При установке значения также обновляются свойства PR_RTF_COMPRESSED, PR_RTF_DECOMPRESSES, PR_BODY. Обратите внимание, после установки значения в формате HTML свойство BodyRtf возвращает значение, закодированное в RTF.

### См. также

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


