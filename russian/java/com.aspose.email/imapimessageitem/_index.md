---
title: "IMapiMessageItem"
second_title: "Aspose.Email for Java API Reference"
description: "Базовый интерфейс для всех элементов сообщений в Outlook."
type: docs
weight: 785
url: /ru/java/com.aspose.email/imapimessageitem/
---
```
public interface IMapiMessageItem
```

Базовый интерфейс для всех элементов сообщений в Outlook
## Методы

| Метод | Описание |
| --- | --- |
| [getBody()](#getBody--) | Получает тело сообщения |
| [getMessageClass()](#getMessageClass--) | Получает класс сообщения |
| [getSubject()](#getSubject--) | Получает тему сообщения |
| [getSupportedType()](#getSupportedType--) | Получает поддерживаемый тип элемента. |
| [setBody(String value)](#setBody-java.lang.String-) | Получает тело сообщения |
| [setSubject(String value)](#setSubject-java.lang.String-) | Получает тему сообщения |
### getBody() {#getBody--}
```
public abstract String getBody()
```


Получает тело сообщения

**Returns:**
java.lang.String
### getMessageClass() {#getMessageClass--}
```
public abstract String getMessageClass()
```


Получает класс сообщения

**Returns:**
java.lang.String
### getSubject() {#getSubject--}
```
public abstract String getSubject()
```


Получает тему сообщения

**Returns:**
java.lang.String
### getSupportedType() {#getSupportedType--}
```
public abstract int getSupportedType()
```


Получает поддерживаемый тип элемента.

Значение: [MapiItemType](../../com.aspose.email/mapiitemtype).

**Returns:**
int
### setBody(String value) {#setBody-java.lang.String-}
```
public abstract void setBody(String value)
```


Получает тело сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public abstract void setSubject(String value)
```


Получает тему сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

