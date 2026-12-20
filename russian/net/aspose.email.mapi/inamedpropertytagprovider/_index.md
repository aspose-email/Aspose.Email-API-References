---
title: "Интерфейс INamedPropertyTagProvider"
second_title: "Aspose.Email для .NET справка по API"
description: "Интерфейс Aspose.Email.Mapi.INamedPropertyTagProvider. Предоставляет теги свойств для именованных свойств, чтобы именованное свойство могло быть сохранено в коллекции свойств"
type: docs
weight: 16740
url: /ru/net/aspose.email.mapi/inamedpropertytagprovider/
---
## INamedPropertyTagProvider interface

Предоставляет теги свойств для именованных свойств, чтобы именованное свойство могло быть сохранено в коллекции свойств.

```csharp
public interface INamedPropertyTagProvider
```

## Методы

| Имя | Описание |
| --- | --- |
| [GenerateNamedPropertyTag](../../aspose.email.mapi/inamedpropertytagprovider/generatenamedpropertytag/#generatenamedpropertytag_2)(long) | Создаёт тег для нового именованного свойства указанного типа. |
| [GenerateNamedPropertyTag](../../aspose.email.mapi/inamedpropertytagprovider/generatenamedpropertytag/#generatenamedpropertytag)(MapiPropertyType) | Создаёт тег для нового именованного свойства указанного типа. |
| [GenerateNamedPropertyTag](../../aspose.email.mapi/inamedpropertytagprovider/generatenamedpropertytag/#generatenamedpropertytag_1)(PropertyDataType) | Создаёт тег для нового именованного свойства указанного типа. |
| [GetTagFromNamedProperty](../../aspose.email.mapi/inamedpropertytagprovider/gettagfromnamedproperty/#gettagfromnamedproperty)(long) | Получает тег, под которым хранится именованное свойство с числовым идентификатором. |
| [GetTagFromNamedProperty](../../aspose.email.mapi/inamedpropertytagprovider/gettagfromnamedproperty/#gettagfromnamedproperty_1)(string) | Получает тег, под которым хранится именованное свойство со строковым именем. |

## Замечания

Именованное свойство идентифицируется GUID набора свойств и именем или числовым идентификатором; внутри сообщения оно хранится под тегом из диапазона `0x8000`–`0xFFFE`, назначаемым сообщением. [`MapiPropertyCollection`](../mapipropertycollection/) реализует этот интерфейс.

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


