---
title: "MapiMessageItemBase.SetBodyRtf"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiMessageItemBase метод. Устанавливает тело элемента в формате RTF, при необходимости сжимая его"
type: docs
weight: 250
url: /ru/net/aspose.email.mapi/mapimessageitembase/setbodyrtf/
---
## MapiMessageItemBase.SetBodyRtf method

Устанавливает тело элемента в формате RTF, при необходимости сжимая его.

```csharp
public void SetBodyRtf(string content, bool compression)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Тело в формате RTF. |
| compression | Boolean | `true` для хранения тела RTF в сжатом виде. |

## Замечания

Установка значения обновляет также неформатированный текст тела и сжатое свойство RTF. Значение должно быть в формате RTF; чтобы установить тело в формате HTML или простого текста, используйте [`SetBodyContent`](../setbodycontent/). Установка `null` или пустой строки очищает оба тела.

### См. также

* class [MapiMessageItemBase](../)
* namespace [Aspose.Email.Mapi](../../mapimessageitembase/)
* assembly [Aspose.Email](../../../)


