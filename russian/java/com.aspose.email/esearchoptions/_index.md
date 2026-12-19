---
title: "ESearchOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Параметры результата ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH."
type: docs
weight: 164
url: /ru/java/com.aspose.email/esearchoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.QueryField](../../com.aspose.email/queryfield)
```
public class ESearchOptions extends QueryField
```

Параметры результата ESEARCH Этот метод работает только если сервер поддерживает расширение ESEARCH. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315
## Методы

| Метод | Описание |
| --- | --- |
| [createQuery()](#createQuery--) | Создаёт ключ поиска. |
| [createQuery(MailQueryBuilder owner)](#createQuery-com.aspose.email.MailQueryBuilder-) | Создаёт ключ поиска. |
| [equals(Object obj)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMax()](#getMax--) | Вернуть сообщение с наибольшим номером |
| [getMin()](#getMin--) | Вернуть сообщение с наименьшим номером |
| [getNotDefined()](#getNotDefined--) | Не определено |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Addition(ESearchOptions val1, ESearchOptions val2)](#op-Addition-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | Операция сложения определена |
| [op_Equality(ESearchOptions val1, ESearchOptions val2)](#op-Equality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | Операция Equel определена |
| [op_Inequality(ESearchOptions val1, ESearchOptions val2)](#op-Inequality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | Операция Not equel определена |
| [op_Subtraction(ESearchOptions val1, ESearchOptions val2)](#op-Subtraction-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-) | Операция вычитания определена |
| [toString()](#toString--) | Строковое представление объекта |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### createQuery() {#createQuery--}
```
public final MailQuery createQuery()
```


Создаёт ключ поиска.

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
### createQuery(MailQueryBuilder owner) {#createQuery-com.aspose.email.MailQueryBuilder-}
```
public final MailQuery createQuery(MailQueryBuilder owner)
```


Создаёт ключ поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| owner | [MailQueryBuilder](../../com.aspose.email/mailquerybuilder) | владелец |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object |  |

**Returns:**
логический -
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getMax() {#getMax--}
```
public static ESearchOptions getMax()
```


Вернуть сообщение с наибольшим номером

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### getMin() {#getMin--}
```
public static ESearchOptions getMin()
```


Вернуть сообщение с наименьшим номером

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### getNotDefined() {#getNotDefined--}
```
public static ESearchOptions getNotDefined()
```


Не определено

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Addition(ESearchOptions val1, ESearchOptions val2) {#op-Addition-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static ESearchOptions op_Addition(ESearchOptions val1, ESearchOptions val2)
```


Операция сложения определена

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### op_Equality(ESearchOptions val1, ESearchOptions val2) {#op-Equality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static boolean op_Equality(ESearchOptions val1, ESearchOptions val2)
```


Операция Equel определена

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
логический -
### op_Inequality(ESearchOptions val1, ESearchOptions val2) {#op-Inequality-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static boolean op_Inequality(ESearchOptions val1, ESearchOptions val2)
```


Операция Not equel определена

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
логический -
### op_Subtraction(ESearchOptions val1, ESearchOptions val2) {#op-Subtraction-com.aspose.email.ESearchOptions-com.aspose.email.ESearchOptions-}
```
public static ESearchOptions op_Subtraction(ESearchOptions val1, ESearchOptions val2)
```


Операция вычитания определена

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| val1 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |
| val2 | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### toString() {#toString--}
```
public String toString()
```


Строковое представление объекта

**Returns:**
java.lang.String - строковое представление объекта
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

