---
title: "Класс MapiPropertyCollection"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiPropertyCollection. MAPI-свойства вложения сообщения или получателя, индексированные по тегу"
type: docs
weight: 17530
url: /ru/net/aspose.email.mapi/mapipropertycollection/
---
## MapiPropertyCollection class

Свойства MAPI сообщения, вложения или получателя, индексированные по тегу.

```csharp
public class MapiPropertyCollection : IDictionary<long, MapiProperty>, INamedPropertyTagProvider
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiPropertyCollection](mapipropertycollection/)() | Инициализирует новый экземпляр класса `MapiPropertyCollection`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.email.mapi/mapipropertycollection/count/) { get; } | Возвращает количество свойств в коллекции. |
| [IsReadOnly](../../aspose.email.mapi/mapipropertycollection/isreadonly/) { get; } | Возвращает значение, указывающее, является ли коллекция только для чтения. |
| [Item](../../aspose.email.mapi/mapipropertycollection/item/) { get; set; } | Получает или задает значение, связанное с указанным ключом. (2 индексатора) |
| [Keys](../../aspose.email.mapi/mapipropertycollection/keys/) { get; } | Возвращает теги свойств в коллекции. |
| [Values](../../aspose.email.mapi/mapipropertycollection/values/) { get; } | Возвращает свойства в коллекции. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.email.mapi/mapipropertycollection/add/#add_2)(KeyValuePair&lt;long, MapiProperty&gt;) | Добавляет свойство под тегом. |
| virtual [Add](../../aspose.email.mapi/mapipropertycollection/add/#add)(MapiProperty) | Добавляет свойство под собственным тегом. |
| virtual [Add](../../aspose.email.mapi/mapipropertycollection/add/#add_1)(long, MapiProperty) | Добавляет свойство под указанным тегом. |
| [Clear](../../aspose.email.mapi/mapipropertycollection/clear/)() | Удаляет все свойства из коллекции. |
| [Contains](../../aspose.email.mapi/mapipropertycollection/contains/)(KeyValuePair&lt;long, MapiProperty&gt;) | Определяет, содержит ли коллекция пару тег-свойство. |
| [ContainsKey](../../aspose.email.mapi/mapipropertycollection/containskey/)(long) | Определяет, содержит ли коллекция свойство с указанным тегом. |
| [CopyTo](../../aspose.email.mapi/mapipropertycollection/copyto/)(KeyValuePair&lt;long, MapiProperty&gt;[], int) | Копирует пары тегов и свойств в массив. |
| [GetEnumerator](../../aspose.email.mapi/mapipropertycollection/getenumerator/)() | Возвращает перечислитель по парам тегов и свойств. |
| virtual [GetProperty](../../aspose.email.mapi/mapipropertycollection/getproperty/)(PropertyDescriptor) | Получает свойство по его дескриптору. |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove_2)(KeyValuePair&lt;long, MapiProperty&gt;) | Удаляет пару тега и свойства. |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove_1)(long) | Удаляет свойство с указанным тегом. |
| [Remove](../../aspose.email.mapi/mapipropertycollection/remove/#remove)(PropertyDescriptor) | Удаляет свойство с указанным дескриптором. |
| [TryGetValue](../../aspose.email.mapi/mapipropertycollection/trygetvalue/)(long, out MapiProperty) | Получает свойство с указанным тегом, если оно существует. |

## Замечания

Возвращается методом [`Properties`](../mapipropertycontainer/properties/). Для типизированного доступа методы [`MapiPropertyContainer`](../mapipropertycontainer/), такие как [`GetPropertyString`](../mapipropertycontainer/getpropertystring/), обычно более удобны.

### См. также

* class [MapiProperty](../mapiproperty/)
* interface [INamedPropertyTagProvider](../inamedpropertytagprovider/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


