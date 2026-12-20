---
title: "MapiMessageItemBase.SetBodyContent"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessageItemBase. Устанавливает тело элемента в указанном формате"
type: docs
weight: 240
url: /ru/net/aspose.email.mapi/mapimessageitembase/setbodycontent/
---
## SetBodyContent(string, BodyContentType) {#setbodycontent}

Устанавливает тело элемента в указанном формате.

```csharp
public virtual void SetBodyContent(string content, BodyContentType contentType)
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

Текстовое тело, тело RTF и свойство сжатого RTF обновляются. После установки HTML‑контента, [`BodyRtf`](../bodyrtf/) возвращает этот HTML, инкапсулированный в RTF.

### См. также

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)

---

## SetBodyContent(string, BodyContentType, bool) {#setbodycontent_1}

Устанавливает тело элемента в указанном формате, при необходимости сжимая его.

```csharp
public virtual void SetBodyContent(string content, BodyContentType contentType, bool compression)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Текст тела. |
| contentType | BodyContentType | Формат *content*. |
| compression | Boolean | `true` для хранения тела RTF в сжатом виде. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *content* равен `null` или пустой. |

## Замечания

Текстовое тело, тело RTF и свойство сжатого RTF обновляются. После установки HTML‑контента, [`BodyRtf`](../bodyrtf/) возвращает этот HTML, инкапсулированный в RTF.

### См. также

* enum [BodyContentType](../../bodycontenttype/)
* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)


