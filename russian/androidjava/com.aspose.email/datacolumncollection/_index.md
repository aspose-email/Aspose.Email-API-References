---
title: "DataColumnCollection"
second_title: "Aspose.Email for Android via Java API Reference"
description: "Класс DataColumnCollection."
type: docs
weight: 95
url: /ru/androidjava/com.aspose.email/datacolumncollection/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.ICollection
```
public class DataColumnCollection implements System.Collections.ICollection<DataColumn>
```

Класс DataColumnCollection.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [DataColumnCollection(DataTable dataTable)](#DataColumnCollection-com.aspose.email.DataTable-) | Конструктор для DataColumnCollection. |
## Методы

| Метод | Описание |
| --- | --- |
| [add(DataColumn dataColumn)](#add-com.aspose.email.DataColumn-) | добавить. |
| [add(String columnName)](#add-java.lang.String-) | добавить. |
| [contains(String name)](#contains-java.lang.String-) | содержит. |
| [copyTo(System.Array arg0, int arg1)](#copyTo-com.aspose.ms.System.Array-int-) | \{@inheritDoc\} |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getColumnName(int ordinal)](#getColumnName-int-) | getColumnName. |
| [getSyncRoot()](#getSyncRoot--) | Получает корень синхронизации |
| [hashCode()](#hashCode--) |  |
| [isSynchronized()](#isSynchronized--) | Определяет, синхронизировано ли |
| [iterator()](#iterator--) | Получает итератор |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [size()](#size--) | Получает размер |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### DataColumnCollection(DataTable dataTable) {#DataColumnCollection-com.aspose.email.DataTable-}
```
public DataColumnCollection(DataTable dataTable)
```


Конструктор для DataColumnCollection.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dataTable | [DataTable](../../com.aspose.email/datatable) | объект [DataTable](../../com.aspose.email/datatable). |

### add(DataColumn dataColumn) {#add-com.aspose.email.DataColumn-}
```
public void add(DataColumn dataColumn)
```


добавить.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dataColumn | [DataColumn](../../com.aspose.email/datacolumn) | объект [DataColumn](../../com.aspose.email/datacolumn). |

### add(String columnName) {#add-java.lang.String-}
```
public void add(String columnName)
```


добавить.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| columnName | java.lang.String | Объект java.lang.String. |

### contains(String name) {#contains-java.lang.String-}
```
public boolean contains(String name)
```


содержит.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| name | java.lang.String | Объект java.lang.String. |

**Returns:**
boolean - логическое значение.
### copyTo(System.Array arg0, int arg1) {#copyTo-com.aspose.ms.System.Array-int-}
```
public void copyTo(System.Array arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Array |  |
| arg1 | int |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColumnName(int ordinal) {#getColumnName-int-}
```
public String getColumnName(int ordinal)
```


getColumnName.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ordinal | int | целое число int. |

**Returns:**
java.lang.String - объект java.lang.String.
### getSyncRoot() {#getSyncRoot--}
```
public Object getSyncRoot()
```


Получает корень синхронизации

**Returns:**
java.lang.Object - объект.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isSynchronized() {#isSynchronized--}
```
public boolean isSynchronized()
```


Определяет, синхронизировано ли

**Returns:**
boolean - логическое значение.
### iterator() {#iterator--}
```
public System.Collections.IEnumerator<DataColumn> iterator()
```


Получает итератор

**Returns:**
com.aspose.ms.System.Collections.IEnumerator<com.aspose.email.DataColumn> - итератор.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### size() {#size--}
```
public int size()
```


Получает размер

**Returns:**
int - целое число.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

