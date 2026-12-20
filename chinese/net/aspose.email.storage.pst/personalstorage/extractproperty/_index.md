---
title: "PersonalStorage.ExtractProperty"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。读取项目的单个属性，而无需加载整个项目。"
type: docs
weight: 220
url: /zh/net/aspose.email.storage.pst/personalstorage/extractproperty/
---
## PersonalStorage.ExtractProperty method

在不加载整个项目的情况下读取项目的一个属性。

```csharp
public MapiProperty ExtractProperty(byte[] entryId, long tag)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| entryId | Byte[] | 项目的条目 ID。 |
| tag | Int64 | 属性的标签。 |

### 返回值

属性，如果项目没有该属性，则为 `null`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *entryId* 为 `null`。 |

## 备注

如果未找到属性，则返回 null。

### 另请参见

* class [MapiProperty](../../../aspose.email.mapi/mapiproperty/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


