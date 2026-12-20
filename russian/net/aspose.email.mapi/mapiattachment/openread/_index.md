---
title: "MapiAttachment.OpenRead"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiAttachment. Открывает содержимое вложения для чтения"
type: docs
weight: 180
url: /ru/net/aspose.email.mapi/mapiattachment/openread/
---
## MapiAttachment.OpenRead method

Открывает содержимое вложения для чтения.

```csharp
public Stream OpenRead()
```

### Возвращаемое значение

Независимый, только для чтения, перемещаемый поток над содержимым вложения.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Если у вложения нет двоичного содержимого. |

## Замечания

Для вложений, добавленных из потока, содержимое читается из источника по требованию и не копируется в память. Каждый вызов возвращает независимый читатель, поэтому несколько читателей могут использоваться одновременно.

### См. также

* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)


