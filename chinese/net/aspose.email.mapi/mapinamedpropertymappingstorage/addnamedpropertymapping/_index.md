---
title: "MapiNamedPropertyMappingStorage.AddNamedPropertyMapping"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiNamedPropertyMappingStorage 方法。将属性注册为具有数值 ID 的已命名属性。"
type: docs
weight: 40
url: /zh/net/aspose.email.mapi/mapinamedpropertymappingstorage/addnamedpropertymapping/
---
## AddNamedPropertyMapping(MapiProperty, long, Guid) {#addnamedpropertymapping}

将属性注册为具有数值 ID 的命名属性。

```csharp
public void AddNamedPropertyMapping(MapiProperty property, long nameId, Guid guid)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 属性 | MapiProperty | 属性；其标记必须位于已命名属性范围内。 |
| nameId | Int64 | 命名属性的数值 ID (LID)。 |
| guid | Guid | 属性集的 GUID。 |

## 备注

*property* should have a valid id for named property, [`GetNextAvailablePropertyId`](../getnextavailablepropertyid/) can be used to generate one. Otherwise an exception will be thrown.

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [MapiNamedPropertyMappingStorage](../)
* namespace [Aspose.Email.Mapi](../../mapinamedpropertymappingstorage/)
* assembly [Aspose.Email](../../../)

---

## AddNamedPropertyMapping(MapiProperty, string, Guid) {#addnamedpropertymapping_1}

将属性注册为具有字符串名称的命名属性。

```csharp
public void AddNamedPropertyMapping(MapiProperty property, string nameId, Guid guid)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 属性 | MapiProperty | 属性；其标记必须位于已命名属性范围内。 |
| nameId | 字符串 | 命名属性的名称。 |
| guid | Guid | 属性集的 GUID。 |

## 备注

*property* should have a valid id for named property, [`GetNextAvailablePropertyId`](../getnextavailablepropertyid/) can be used to generate one. Otherwise an exception will be thrown.

### 另请参见

* class [MapiProperty](../../mapiproperty/)
* class [MapiNamedPropertyMappingStorage](../)
* namespace [Aspose.Email.Mapi](../../mapinamedpropertymappingstorage/)
* assembly [Aspose.Email](../../../)


