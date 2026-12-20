---
title: "类 MapiPropertyCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.MapiPropertyCollection 类。按标签键入的消息附件或收件人的 MAPI 属性"
type: docs
weight: 17530
url: /zh/net/aspose.email.mapi/mapipropertycollection/
---
## MapiPropertyCollection class

消息、附件或收件人的 MAPI 属性，按标签键入。

```csharp
public class MapiPropertyCollection : IDictionary<long, MapiProperty>, INamedPropertyTagProvider
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiPropertyCollection](mapipropertycollection/)() | 初始化 `MapiPropertyCollection` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Count](../../aspose.email.mapi/mapipropertycollection/count/) { get; } | 获取集合中属性的数量。 |
| [IsReadOnly](../../aspose.email.mapi/mapipropertycollection/isreadonly/) { get; } | 获取指示集合是否只读的值。 |
| [Item](../../aspose.email.mapi/mapipropertycollection/item/) { get; set; } | 获取或设置与指定键关联的值。（2 个索引器） |
| [Keys](../../aspose.email.mapi/mapipropertycollection/keys/) { get; } | 获取集合中属性的标签。 |
| [Values](../../aspose.email.mapi/mapipropertycollection/values/) { get; } | 获取集合中的属性。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Add](../../aspose.email.mapi/mapipropertycollection/add/#add_2)(KeyValuePair&lt;long, MapiProperty&gt;) | 在标签下添加属性。 |
| virtual [Add](../../aspose.email.mapi/mapipropertycollection/add/#add)(MapiProperty) | 在其自身的标签下添加属性。 |
| virtual [Add](../../aspose.email.mapi/mapipropertycollection/add/#add_1)(long, MapiProperty) | 在指定的标签下添加属性。 |
| [Clear](../../aspose.email.mapi/mapipropertycollection/clear/)() | 从集合中移除所有属性。 |
| [Contains](../../aspose.email.mapi/mapipropertycollection/contains/)(KeyValuePair&lt;long, MapiProperty&gt;) | 确定集合是否包含该标签和属性对。 |
| [ContainsKey](../../aspose.email.mapi/mapipropertycollection/containskey/)(long) | 确定集合是否包含具有该标签的属性。 |
| [CopyTo](../../aspose.email.mapi/mapipropertycollection/copyto/)(KeyValuePair&lt;long, MapiProperty&gt;[], int) | 将标签和属性对复制到数组中。 |
| [GetEnumerator](../../aspose.email.mapi/mapipropertycollection/getenumerator/)() | 返回遍历标签和属性对的枚举器。 |
| virtual [GetProperty](../../aspose.email.mapi/mapipropertycollection/getproperty/)(PropertyDescriptor) | 通过其描述符获取属性。 |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove_2)(KeyValuePair&lt;long, MapiProperty&gt;) | 移除标签和属性对。 |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove_1)(long) | 移除具有指定标签的属性。 |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove)(PropertyDescriptor) | 移除具有指定描述符的属性。 |
| [TryGetValue](../../aspose.email.mapi/mapipropertycollection/trygetvalue/)(long, out MapiProperty) | 获取具有指定标签的属性（如果存在）。 |

## 备注

由[`Properties`](../mapipropertycontainer/properties/)返回。对于类型化访问，通常更方便使用[`MapiPropertyContainer`](../mapipropertycontainer/)的方法，例如[`GetPropertyString`](../mapipropertycontainer/getpropertystring/)。

### 另请参见

* class [MapiProperty](../mapiproperty/)
* interface [INamedPropertyTagProvider](../inamedpropertytagprovider/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


