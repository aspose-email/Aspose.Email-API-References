---
title: "MapiPropertyContainer.SetProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiPropertyContainer. Добавляет свойство или заменяет свойство с тем же тегом"
type: docs
weight: 120
url: /ru/net/aspose.email.mapi/mapipropertycontainer/setproperty/
---
## SetProperty(MapiProperty) {#setproperty}

Добавляет свойство или заменяет свойство с тем же тегом.

```csharp
public virtual void SetProperty(MapiProperty value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | MapiProperty | Устанавливаемое свойство. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *value* равно null. |
| ArgumentException | Если данные свойства равны null. |
| InvalidOperationException | Если тип данных не поддерживается. |

### См. также

* class [MapiProperty](../../mapiproperty/)
* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)

---

## SetProperty(PropertyDescriptor, object) {#setproperty_1}

Устанавливает значение свойства MAPI, создавая свойство при необходимости.

```csharp
public virtual void SetProperty(PropertyDescriptor pd, object value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pd | PropertyDescriptor | Дескриптор свойства, например из [`KnownPropertyList`](../../knownpropertylist/). |
| value | Object | Значение, имеющее тип .NET, соответствующий типу данных свойства. |

### См. также

* class [PropertyDescriptor](../../propertydescriptor/)
* class [MapiPropertyContainer](../)
* namespace [Aspose.Email.Mapi](../../mapipropertycontainer/)
* assembly [Aspose.Email](../../../)


