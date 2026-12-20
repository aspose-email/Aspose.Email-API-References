---
title: "PersonalStorage.ExtractProperty"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Считывает одно свойство элемента без загрузки всего элемента"
type: docs
weight: 220
url: /ru/net/aspose.email.storage.pst/personalstorage/extractproperty/
---
## PersonalStorage.ExtractProperty method

Читает одно свойство элемента без загрузки всего элемента.

```csharp
public MapiProperty ExtractProperty(byte[] entryId, long tag)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | Byte[] | Идентификатор записи элемента. |
| тег | Int64 | Тег свойства. |

### Возвращаемое значение

Свойство, или `null`, если элемент его не имеет.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *entryId* равен `null`. |

## Замечания

Если свойство не найдено, возвращается null.

### См. также

* class [MapiProperty](../../../aspose.email.mapi/mapiproperty/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


