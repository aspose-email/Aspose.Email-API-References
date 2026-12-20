---
title: "MapiNamedPropertyMappingStorage.AddNamedPropertyMapping"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiNamedPropertyMappingStorage. Регистрирует свойство как именованное свойство с числовым идентификатором"
type: docs
weight: 40
url: /ru/net/aspose.email.mapi/mapinamedpropertymappingstorage/addnamedpropertymapping/
---
## AddNamedPropertyMapping(MapiProperty, long, Guid) {#addnamedpropertymapping}

Регистрирует свойство как именованное со числовым идентификатором.

```csharp
public void AddNamedPropertyMapping(MapiProperty property, long nameId, Guid guid)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| свойство | MapiProperty | Свойство; его тег должен находиться в диапазоне именованных свойств. |
| nameId | Int64 | Числовой идентификатор (LID) именованного свойства. |
| guid | Guid | GUID набора свойств. |

## Замечания

*property* should have a valid id for named property, [`GetNextAvailablePropertyId`](../getnextavailablepropertyid/) can be used to generate one. Otherwise an exception will be thrown.

### См. также

* class [MapiProperty](../../mapiproperty/)
* class [MapiNamedPropertyMappingStorage](../)
* namespace [Aspose.Email.Mapi](../../mapinamedpropertymappingstorage/)
* assembly [Aspose.Email](../../../)

---

## AddNamedPropertyMapping(MapiProperty, string, Guid) {#addnamedpropertymapping_1}

Регистрирует свойство как именованное со строковым именем.

```csharp
public void AddNamedPropertyMapping(MapiProperty property, string nameId, Guid guid)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| свойство | MapiProperty | Свойство; его тег должен находиться в диапазоне именованных свойств. |
| nameId | String | Имя именованного свойства. |
| guid | Guid | GUID набора свойств. |

## Замечания

*property* should have a valid id for named property, [`GetNextAvailablePropertyId`](../getnextavailablepropertyid/) can be used to generate one. Otherwise an exception will be thrown.

### См. также

* class [MapiProperty](../../mapiproperty/)
* class [MapiNamedPropertyMappingStorage](../)
* namespace [Aspose.Email.Mapi](../../mapinamedpropertymappingstorage/)
* assembly [Aspose.Email](../../../)


