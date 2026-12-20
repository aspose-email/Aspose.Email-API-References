---
title: "MessageObjectProperty.MessageObjectProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор MessageObjectProperty. Инициализирует новый экземпляр класса MessageObjectProperty"
type: docs
weight: 10
url: /ru/net/aspose.email.mapi.msg/messageobjectproperty/messageobjectproperty/
---
## MessageObjectProperty(long, MapiPropertyFlags, object) {#constructor_1}

Инициализирует новый экземпляр класса [`MessageObjectProperty`](../).

```csharp
public MessageObjectProperty(long propertyTag, MapiPropertyFlags flags, object value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| propertyTag | Int64 | Тег свойства. |
| флаги | MapiPropertyFlags | Флаги, которые необходимо установить. |
| value | Object | Значение свойства. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *value* равно null. |
| InvalidEnumArgumentException | Если *propertyTag* содержит недопустимое определение типа.\" |

### См. также

* enum [MapiPropertyFlags](../../mapipropertyflags/)
* class [MessageObjectProperty](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobjectproperty/)
* assembly [Aspose.Email](../../../)

---

## MessageObjectProperty(int, MapiType, MapiPropertyFlags, object) {#constructor}

Инициализирует новый экземпляр класса [`MessageObjectProperty`](../).

```csharp
public MessageObjectProperty(int id, MapiType type, MapiPropertyFlags flags, object value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| id | Int32 | Идентификатор. |
| type | MapiType | Тип свойства. |
| флаги | MapiPropertyFlags | Флаги, которые необходимо установить. |
| value | Object | Значение свойства. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *value* равно null. |
| InvalidEnumArgumentException | Если *type* недопустим.\" |

### См. также

* enum [MapiType](../../mapitype/)
* enum [MapiPropertyFlags](../../mapipropertyflags/)
* class [MessageObjectProperty](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobjectproperty/)
* assembly [Aspose.Email](../../../)


