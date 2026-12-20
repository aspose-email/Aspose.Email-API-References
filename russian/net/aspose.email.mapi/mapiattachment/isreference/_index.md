---
title: "MapiAttachment.IsReference"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство MapiAttachment. Возвращает значение, указывающее, хранится ли вложение как ссылка, а не встраивается в письмо"
type: docs
weight: 90
url: /ru/net/aspose.email.mapi/mapiattachment/isreference/
---
## MapiAttachment.IsReference property

Получает значение, указывающее, хранится ли вложение как ссылка, а не встраивается в письмо.

```csharp
public bool IsReference { get; }
```

### Property Value

`true`, если вложение хранится как ссылка; иначе `false`.

## Замечания

Это свойство определяет, ссылается ли вложение на путь к файлу или веб‑ссылку на основе свойства MAPI `PidTagAttachMethod`. Следующие значения указывают на вложение, основанное на ссылке:

* `0x00000002` - `afByReference`: The attachment is identified by a fully qualified file path, accessible to recipients with shared access to the file server.
* `0x00000004` - `afByReferenceOnly`: The attachment is identified solely by its fully qualified file path.
* `0x00000007` - `afByWebReference`: The attachment is identified by a web link, with the `PidNameAttachmentProviderType` specifying the web service API handling the attachment.

Если вложение не соответствует этим критериям, это свойство возвращает `false`.

### См. также

* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)


