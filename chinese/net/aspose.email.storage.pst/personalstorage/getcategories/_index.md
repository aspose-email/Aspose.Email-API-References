---
title: "PersonalStorage.GetCategories"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。获取 PST 中使用的类别，每个类别包含名称和颜色"
type: docs
weight: 280
url: /zh/net/aspose.email.storage.pst/personalstorage/getcategories/
---
## PersonalStorage.GetCategories method

获取 PST 中使用的类别，每个类别包含名称和颜色。

```csharp
public List<PstItemCategory> GetCategories()
```

### 返回值

这些类别。如果未找到类别，列表为空。

## 示例

此示例列出 PST 的类别及其颜色。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    foreach (var category in pst.GetCategories())
    {
        Console.WriteLine($"{category.Name}: {category.Color}");
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    For Each category As PstItemCategory In pst.GetCategories()
        Console.WriteLine($"{category.Name}: {category.Color}")
    Next
End Using
```

### 另请参见

* class [PstItemCategory](../../pstitemcategory/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


