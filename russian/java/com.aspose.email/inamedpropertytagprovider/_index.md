---
title: "INamedPropertyTagProvider"
second_title: "Aspose.Email for Java API Reference"
description: "Интерфейс поставщика именованных тегов свойства MAPI."
type: docs
weight: 790
url: /ru/java/com.aspose.email/inamedpropertytagprovider/
---
```
public interface INamedPropertyTagProvider
```

Интерфейс поставщика именованных тегов свойства MAPI.
## Методы

| Метод | Описание |
| --- | --- |
| [generateNamedPropertyTag(long dataType)](#generateNamedPropertyTag-long-) | Генерирует именованный тег свойства |
| [getTagFromNamedProperty(String name)](#getTagFromNamedProperty-java.lang.String-) | Получает тег из именованного свойства. |
| [getTagFromNamedProperty(long LId)](#getTagFromNamedProperty-long-) | Получает тег из именованного свойства. |
### generateNamedPropertyTag(long dataType) {#generateNamedPropertyTag-long-}
```
public abstract long generateNamedPropertyTag(long dataType)
```


Генерирует именованный тег свойства

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dataType | long | Тип данных именованного свойства |

**Returns:**
long - возвращает тег для именованного свойства текущего поставщика тегов
### getTagFromNamedProperty(String name) {#getTagFromNamedProperty-java.lang.String-}
```
public abstract long getTagFromNamedProperty(String name)
```


Получает тег из именованного свойства.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя свойства |

**Returns:**
long - Значение тега свойства.
### getTagFromNamedProperty(long LId) {#getTagFromNamedProperty-long-}
```
public abstract long getTagFromNamedProperty(long LId)
```


Получает тег из именованного свойства.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| LId | long | Идентификатор свойства. |

**Returns:**
long - Значение тега свойства.
