---
title: "类 MapiNamedPropertyMappingStorage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiNamedPropertyMappingStorage 类。消息的命名属性与其存储标签之间的映射。"
type: docs
weight: 17480
url: /zh/net/aspose.email.mapi/mapinamedpropertymappingstorage/
---
## MapiNamedPropertyMappingStorage class

消息的命名属性与其存储标签之间的映射。

```csharp
public sealed class MapiNamedPropertyMappingStorage : MapiPropertyContainer
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiNamedPropertyMappingStorage](mapinamedpropertymappingstorage/)() | 初始化 `MapiNamedPropertyMappingStorage` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | 获取对象的 ANSI 字符串的代码页。 |
| [Content](../../aspose.email.mapi/mapinamedpropertymappingstorage/content/) { get; } | 获取存储的内容。 |
| [Name](../../aspose.email.mapi/mapinamedpropertymappingstorage/name/) { get; } | 获取存储的名称。 |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | 获取对象的所有属性。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddNamedPropertyMapping](../../aspose.email.mapi/mapinamedpropertymappingstorage/addnamedpropertymapping/#addnamedpropertymapping)(MapiProperty, long, Guid) | 将属性注册为具有数值 ID 的命名属性。 |
| [AddNamedPropertyMapping](../../aspose.email.mapi/mapinamedpropertymappingstorage/addnamedpropertymapping/#addnamedpropertymapping_1)(MapiProperty, string, Guid) | 将属性注册为具有字符串名称的命名属性。 |
| [GetNextAvailablePropertyId](../../aspose.email.mapi/mapinamedpropertymappingstorage/getnextavailablepropertyid/)(MapiPropertyType) | 在命名属性范围内获取一个空闲标签，用于指定类型的新属性。 |
| virtual [GetProperty](../../aspose.email.mapi/mapipropertycontainer/getproperty/)(PropertyDescriptor) | 通过描述符获取 MAPI 属性。 |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | 获取属性的布尔值。 |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | 获取属性的字节值。 |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | 获取属性的值，作为日期和时间。 |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | 获取属性的值，作为 32 位整数。 |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | 获取属性的值，作为 64 位整数。 |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | 获取属性的值，作为 16 位整数。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | 确定对象的字符串属性是否以 Unicode 存储。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | 添加属性，或替换具有相同标签的属性。 |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(PropertyDescriptor, object) | 设置 MAPI 属性的值，如有需要则创建该属性。 |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | 获取属性的字节值。 |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | 如果属性存在，获取属性的值，作为日期和时间。 |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | 如果属性存在，获取属性的值，作为 32 位整数。 |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | 如果属性存在，获取属性的值，作为 64 位整数。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | 获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | 获取属性的值，作为字符串，使用指定代码页解码 ANSI 字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | 如果属性存在，获取属性的值，作为字符串。 |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | 如果属性存在，获取属性的值，作为字符串，并使用指定的代码页解码 ANSI 字符串。 |

## 备注

由[`NamedPropertyMapping`](../mapimessageitembase/namedpropertymapping/)返回。要手动添加命名属性，请使用[`GetNextAvailablePropertyId`](./getnextavailablepropertyid/)获取一个空闲 ID，将属性设置在该标签下，并使用[`AddNamedPropertyMapping`](./addnamedpropertymapping/)进行注册。通过[`PidLidPropertyDescriptor`](../pidlidpropertydescriptor/)或[`PidNamePropertyDescriptor`](../pidnamepropertydescriptor/)设置属性会为您完成所有这些操作。

### 另请参见

* class [MapiPropertyContainer](../mapipropertycontainer/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


