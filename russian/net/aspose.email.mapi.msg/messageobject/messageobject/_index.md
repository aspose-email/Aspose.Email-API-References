---
title: "MessageObject.MessageObject"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор MessageObject. Инициализирует новый экземпляр класса MessageObject."
type: docs
weight: 10
url: /ru/net/aspose.email.mapi.msg/messageobject/messageobject/
---
## MessageObject(Stream, MessageObjectLoadFormat) {#constructor}

Инициализирует новый экземпляр класса [`MessageObject`](../).

```csharp
public MessageObject(Stream stream, MessageObjectLoadFormat loadFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, из которого инициализируется этот объект. |
| loadFormat | MessageObjectLoadFormat | Формат источника, в котором хранится объект сообщения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если переданный поток равен null. |
| ArgumentOutOfRangeException | Если указанный *loadFormat* не поддерживается. |

### См. также

* enum [MessageObjectLoadFormat](../../messageobjectloadformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)

---

## MessageObject(string, MessageObjectLoadFormat) {#constructor_1}

Инициализирует новый экземпляр класса [`MessageObject`](../).

```csharp
public MessageObject(string fileName, MessageObjectLoadFormat loadFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла, из которого читать. |
| loadFormat | MessageObjectLoadFormat | Формат источника, в котором хранится объект сообщения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Если указанный *loadFormat* не поддерживается. |

## Замечания

Кроме того, тот же набор исключений может быть выброшен, как и при вызове FileMode).

### См. также

* enum [MessageObjectLoadFormat](../../messageobjectloadformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)


