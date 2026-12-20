---
title: "接口 INamedPropertyTagProvider"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Mapi.INamedPropertyTagProvider 接口。提供已命名属性的属性标签，以便可以将已命名属性存储在属性集合中"
type: docs
weight: 16740
url: /zh/net/aspose.email.mapi/inamedpropertytagprovider/
---
## INamedPropertyTagProvider interface

提供已命名属性的属性标签，以便将已命名属性存储在属性集合中。

```csharp
public interface INamedPropertyTagProvider
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [GenerateNamedPropertyTag](../../aspose.email.mapi/inamedpropertytagprovider/generatenamedpropertytag/#generatenamedpropertytag_2)(long) | 为指定类型的新已命名属性生成标签。 |
| [GenerateNamedPropertyTag](../../aspose.email.mapi/inamedpropertytagprovider/generatenamedpropertytag/#generatenamedpropertytag)(MapiPropertyType) | 为指定类型的新已命名属性生成标签。 |
| [GenerateNamedPropertyTag](../../aspose.email.mapi/inamedpropertytagprovider/generatenamedpropertytag/#generatenamedpropertytag_1)(PropertyDataType) | 为指定类型的新已命名属性生成标签。 |
| [GetTagFromNamedProperty](../../aspose.email.mapi/inamedpropertytagprovider/gettagfromnamedproperty/#gettagfromnamedproperty)(long) | 获取使用数值 ID 的已命名属性存储的标签。 |
| [GetTagFromNamedProperty](../../aspose.email.mapi/inamedpropertytagprovider/gettagfromnamedproperty/#gettagfromnamedproperty_1)(string) | 获取使用字符串名称的已命名属性存储的标签。 |

## 备注

已命名属性通过属性集 GUID 和名称或数值 ID 进行标识；在消息内部，它存储在由消息分配的范围 `0x8000`–`0xFFFE` 的标签下。[`MapiPropertyCollection`](../mapipropertycollection/) 实现了此接口。

### 另请参见

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


