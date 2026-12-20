---
title: "MapiMessage.AddCustomProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Добавляет пользовательское именованное свойство со строковым именем"
type: docs
weight: 330
url: /ru/net/aspose.email.mapi/mapimessage/addcustomproperty/
---
## AddCustomProperty(MapiProperty, string) {#addcustomproperty}

Добавляет пользовательское именованное свойство со строковым именем.

```csharp
public void AddCustomProperty(MapiProperty property, string stringNameId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| свойство | MapiProperty | Свойство, его тип и значение. |
| stringNameId | String | Имя свойства. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *property* равно `null`. |
| ArgumentException | Данные свойства равны `null`. |
| NotSupportedException | Тип данных свойства не поддерживается. |

### См. также

* class [MapiProperty](../../mapiproperty/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## AddCustomProperty(MapiPropertyType, byte[], string) {#addcustomproperty_1}

Добавляет пользовательское именованное свойство со строковым именем.

```csharp
public void AddCustomProperty(MapiPropertyType type, byte[] data, string stringNameId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | MapiPropertyType | Тип данных свойства. |
| данные | Byte[] | Значение свойства в виде байтов. |
| stringNameId | String | Имя свойства. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *data* равно `null`. |
| NotSupportedException | *type* не поддерживается. |

### См. также

* enum [MapiPropertyType](../../mapipropertytype/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


