---
title: "EmlSaveOptions.CheckBodyContentEncoding"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство EmlSaveOptions. Получает или задает значение, указывающее, проверяется ли кодировка HTML‑тела перед сохранением. По умолчанию — false"
type: docs
weight: 30
url: /ru/net/aspose.email/emlsaveoptions/checkbodycontentencoding/
---
## EmlSaveOptions.CheckBodyContentEncoding property

Получает или задает значение, указывающее, проверяется ли кодировка тела HTML перед сохранением. По умолчанию `false`.

```csharp
public bool CheckBodyContentEncoding { get; set; }
```

## Замечания

Когда `true` и тело HTML объявляет кодировку, отличную от [`BodyEncoding`](../../mailmessage/bodyencoding/), оба [`BodyEncoding`](../../mailmessage/bodyencoding/) и [`PreferredTextEncoding`](../../mailmessage/preferredtextencoding/) устанавливаются в UTF-8.

### См. также

* class [EmlSaveOptions](../)
* namespace [Aspose.Email](../../emlsaveoptions/)
* assembly [Aspose.Email](../../../)


