---
title: "PersonalStorage.GetCategories"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Получает категории, используемые в PST, каждую с её именем и цветом"
type: docs
weight: 280
url: /ru/net/aspose.email.storage.pst/personalstorage/getcategories/
---
## PersonalStorage.GetCategories method

Получает категории, используемые в PST, каждая с её именем и цветом.

```csharp
public List<PstItemCategory> GetCategories()
```

### Возвращаемое значение

Категории. Список пуст, если категории не найдены.

## Примеры

В этом примере перечислены категории PST с их цветами.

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

### См. также

* class [PstItemCategory](../../pstitemcategory/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


