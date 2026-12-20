---
title: "MapiAttachment.SetProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiAttachment. Добавляет свойство во вложение или заменяет свойство с тем же тегом"
type: docs
weight: 240
url: /ru/net/aspose.email.mapi/mapiattachment/setproperty/
---
## SetProperty(MapiProperty) {#setproperty}

Добавляет свойство к вложению или заменяет свойство с тем же тегом.

```csharp
public override void SetProperty(MapiProperty value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | MapiProperty | Устанавливаемое свойство. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *value* равно `null`. |
| ArgumentException | Данные свойства равны `null`. |
| InvalidOperationException | Тип данных свойства не поддерживается. |

### См. также

* class [MapiProperty](../../mapiproperty/)
* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)

---

## SetProperty(PropertyDescriptor, object) {#setproperty_1}

Устанавливает значение свойства MAPI вложения.

```csharp
public override void SetProperty(PropertyDescriptor pd, object value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pd | PropertyDescriptor | Дескриптор свойства, например из [`KnownPropertyList`](../../knownpropertylist/). |
| value | Object | Значение, имеющее тип .NET, соответствующий типу данных свойства. |

### См. также

* class [PropertyDescriptor](../../propertydescriptor/)
* class [MapiAttachment](../)
* namespace [Aspose.Email.Mapi](../../mapiattachment/)
* assembly [Aspose.Email](../../../)


