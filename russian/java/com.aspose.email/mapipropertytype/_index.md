---
title: "MapiPropertyType"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет тип данных свойства MapiProperty."
type: docs
weight: 483
url: /ru/java/com.aspose.email/mapipropertytype/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class MapiPropertyType extends System.Enum
```

Представляет тип данных свойства MapiProperty.
## Поля

| Поле | Описание |
| --- | --- |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [None](#None) | Значения не заданы. |
| [PT_ACTIONS](#PT-ACTIONS) | PT\_ACTIONS |
| [PT_BINARY](#PT-BINARY) | Значение структуры SBinary, массив байтов с указанием количества. |
| [PT_BOOLEAN](#PT-BOOLEAN) | 16‑битовое логическое значение, где ноль соответствует FALSE, а ненулевое — TRUE. |
| [PT_CLSID](#PT-CLSID) | Значение структуры CLSID. |
| [PT_DOUBLE](#PT-DOUBLE) | 64‑битное число с плавающей запятой. |
| [PT_ERROR](#PT-ERROR) | Значение SCODE; 32‑битное беззнаковое целое. |
| [PT_FLOAT](#PT-FLOAT) | 32‑битное число с плавающей запятой. |
| [PT_LONG](#PT-LONG) | Знаковое или беззнаковое 32‑битное целое. |
| [PT_LONGLONG](#PT-LONGLONG) | Знаковое или беззнаковое 64‑битное целое. |
| [PT_MV_APPTIME](#PT-MV-APPTIME) | Поле счётчика, за которым следует указанное количество значений PtypFloatingTime. |
| [PT_MV_BINARY](#PT-MV-BINARY) | Поле счётчика, за которым следует указанное количество значений PT\_BINARY. |
| [PT_MV_BOOLEAN](#PT-MV-BOOLEAN) | Поле счётчика, за которым следует указанное количество значений PT\_BOOLEAN. |
| [PT_MV_CLSID](#PT-MV-CLSID) | Поле счётчика, за которым следует указанное количество значений PT\_CLSID. |
| [PT_MV_CURRENCY](#PT-MV-CURRENCY) | Поле счётчика, за которым следует указанное количество значений PT\_CURRENCY. |
| [PT_MV_DOUBLE](#PT-MV-DOUBLE) | Поле счётчика, за которым следует указанное количество значений PT\_DOUBLE. |
| [PT_MV_FLOAT](#PT-MV-FLOAT) | Поле счётчика, за которым следует указанное количество значений PT\_FLOAT. |
| [PT_MV_LONG](#PT-MV-LONG) | Поле счётчика, за которым следует указанное количество значений PT\_LONG. |
| [PT_MV_LONGLONG](#PT-MV-LONGLONG) | Поле счётчика, за которым следует указанное количество значений PT\_LONGLONG. |
| [PT_MV_SHORT](#PT-MV-SHORT) | Поле счётчика, за которым следует указанное количество значений PT\_SHORT. |
| [PT_MV_STRING8](#PT-MV-STRING8) | Поле счётчика, за которым следует указанное количество значений PT\_STRING8. |
| [PT_MV_SYSTIME](#PT-MV-SYSTIME) | Поле счётчика, за которым следует указанное количество значений PT\_SYSTIME. |
| [PT_MV_UNICODE](#PT-MV-UNICODE) | Поле счётчика, за которым следует указанное количество значений PT\_UNICODE. |
| [PT_MV_xxx](#PT-MV-xxx) | PT\_MV\_xxx |
| [PT_NULL](#PT-NULL) | Указывает отсутствие значения свойства. |
| [PT_OBJECT](#PT-OBJECT) | Указатель на объект, реализующий интерфейс IUnknown. |
| [PT_SHORT](#PT-SHORT) | Знаковое 16‑битное целое число. |
| [PT_SRESTRICTION](#PT-SRESTRICTION) | PT\_SRESTRICTION |
| [PT_STRING8](#PT-STRING8) | Нуль‑терминированная 8‑битная строка символов. |
| [PT_SVREID](#PT-SVREID) | Переменного размера, 16‑битный (2‑байтовый) счётчик, за которым следует структура. |
| [PT_SYSTIME](#PT-SYSTIME) | 64‑битное целочисленное значение даты и времени в виде структуры FILETIME. |
| [PT_UNICODE](#PT-UNICODE) | PT\_UNICODE |
| [PT_UNSPECIFIED](#PT-UNSPECIFIED) | Указывает, что тип свойства неизвестен. |
## Методы

| Метод | Описание |
| --- | --- |
| [Clone()](#Clone--) |  |
| [CloneTo(T arg0)](#CloneTo-T-) |  |
| [CloneTo(System.Enum arg0)](#CloneTo-com.aspose.ms.System.Enum-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [format(System.Type arg0, Object arg1, String arg2)](#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-) |  |
| [format(Class<?> arg0, long arg1, String arg2)](#format-java.lang.Class----long-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getName(System.Type arg0, Object arg1)](#getName-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [getName(Class<?> arg0, long arg1)](#getName-java.lang.Class----long-) |  |
| [getNames(System.Type arg0)](#getNames-com.aspose.ms.System.Type-) |  |
| [getNames(Class<?> arg0)](#getNames-java.lang.Class----) |  |
| [getUnderlyingType(System.Type arg0)](#getUnderlyingType-com.aspose.ms.System.Type-) |  |
| [getUnderlyingType(Class<?> arg0)](#getUnderlyingType-java.lang.Class----) |  |
| [getValue(Class<?> arg0, String arg1)](#getValue-java.lang.Class----java.lang.String-) |  |
| [getValues(System.Type arg0)](#getValues-com.aspose.ms.System.Type-) |  |
| [get_Caption()](#get-Caption--) |  |
| [get_Value()](#get-Value--) |  |
| [hashCode()](#hashCode--) |  |
| [isDefined(System.Type arg0, Object arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [isDefined(System.Type arg0, String arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.String-) |  |
| [isDefined(System.Type arg0, long arg1)](#isDefined-com.aspose.ms.System.Type-long-) |  |
| [isDefined(Class<?> arg0, long arg1)](#isDefined-java.lang.Class----long-) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [parse(System.Type arg0, String arg1)](#parse-com.aspose.ms.System.Type-java.lang.String-) |  |
| [parse(System.Type arg0, String arg1, Boolean arg2)](#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-) |  |
| [parse(Class<?> arg0, String arg1)](#parse-java.lang.Class----java.lang.String-) |  |
| [parse(Class<?> arg0, String arg1, Boolean arg2)](#parse-java.lang.Class----java.lang.String-java.lang.Boolean-) |  |
| [register(System.Enum.AbstractEnum arg0)](#register-com.aspose.ms.System.Enum.AbstractEnum-) |  |
| [toObject(System.Type arg0, Object arg1)](#toObject-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [toString()](#toString--) |  |
| [toString(Class<?> arg0, long arg1)](#toString-java.lang.Class----long-) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### None {#None}
```
public static final int None
```


Значения не заданы.

### PT_ACTIONS {#PT-ACTIONS}
```
public static final int PT_ACTIONS
```


PT\_ACTIONS

### PT_BINARY {#PT-BINARY}
```
public static final int PT_BINARY
```


Значение структуры SBinary, массив байтов с указанием количества.

### PT_BOOLEAN {#PT-BOOLEAN}
```
public static final int PT_BOOLEAN
```


16‑битное логическое значение, где ноль соответствует FALSE, а ненулевое — TRUE. Этот тип свойства совпадает с типом OLE VT\_BOOL.

### PT_CLSID {#PT-CLSID}
```
public static final int PT_CLSID
```


Значение структуры CLSID. Этот тип свойства совпадает с типом OLE VT\_CLSID.

### PT_DOUBLE {#PT-DOUBLE}
```
public static final int PT_DOUBLE
```


64‑битное число с плавающей запятой.

### PT_ERROR {#PT-ERROR}
```
public static final int PT_ERROR
```


Значение SCODE; 32‑битное беззнаковое целое. Этот тип свойства такой же, как тип OLE VT\_ERROR.

### PT_FLOAT {#PT-FLOAT}
```
public static final int PT_FLOAT
```


32‑битное число с плавающей запятой.

### PT_LONG {#PT-LONG}
```
public static final int PT_LONG
```


Знаковое или беззнаковое 32‑битное целое. Этот тип свойства такой же, как PT\_I4 и тип OLE VT\_I4.

### PT_LONGLONG {#PT-LONGLONG}
```
public static final int PT_LONGLONG
```


Знаковое или беззнаковое 64‑битное целое. Этот тип свойства такой же, как PT\_I8 и тип OLE VT\_I8.

### PT_MV_APPTIME {#PT-MV-APPTIME}
```
public static final int PT_MV_APPTIME
```


Поле счётчика, за которым следует указанное количество значений PtypFloatingTime.

### PT_MV_BINARY {#PT-MV-BINARY}
```
public static final int PT_MV_BINARY
```


Поле счётчика, за которым следует указанное количество значений PT\_BINARY.

### PT_MV_BOOLEAN {#PT-MV-BOOLEAN}
```
public static final int PT_MV_BOOLEAN
```


Поле счётчика, за которым следует указанное количество значений PT\_BOOLEAN.

### PT_MV_CLSID {#PT-MV-CLSID}
```
public static final int PT_MV_CLSID
```


Поле счётчика, за которым следует указанное количество значений PT\_CLSID.

### PT_MV_CURRENCY {#PT-MV-CURRENCY}
```
public static final int PT_MV_CURRENCY
```


Поле счётчика, за которым следует указанное количество значений PT\_CURRENCY.

### PT_MV_DOUBLE {#PT-MV-DOUBLE}
```
public static final int PT_MV_DOUBLE
```


Поле счётчика, за которым следует указанное количество значений PT\_DOUBLE.

### PT_MV_FLOAT {#PT-MV-FLOAT}
```
public static final int PT_MV_FLOAT
```


Поле счётчика, за которым следует указанное количество значений PT\_FLOAT.

### PT_MV_LONG {#PT-MV-LONG}
```
public static final int PT_MV_LONG
```


Поле счётчика, за которым следует указанное количество значений PT\_LONG.

### PT_MV_LONGLONG {#PT-MV-LONGLONG}
```
public static final int PT_MV_LONGLONG
```


Поле счётчика, за которым следует указанное количество значений PT\_LONGLONG.

### PT_MV_SHORT {#PT-MV-SHORT}
```
public static final int PT_MV_SHORT
```


Поле счётчика, за которым следует указанное количество значений PT\_SHORT.

### PT_MV_STRING8 {#PT-MV-STRING8}
```
public static final int PT_MV_STRING8
```


Поле счётчика, за которым следует указанное количество значений PT\_STRING8.

### PT_MV_SYSTIME {#PT-MV-SYSTIME}
```
public static final int PT_MV_SYSTIME
```


Поле счётчика, за которым следует указанное количество значений PT\_SYSTIME.

### PT_MV_UNICODE {#PT-MV-UNICODE}
```
public static final int PT_MV_UNICODE
```


Поле счётчика, за которым следует указанное количество значений PT\_UNICODE.

### PT_MV_xxx {#PT-MV-xxx}
```
public static final int PT_MV_xxx
```


PT\_MV\_xxx

### PT_NULL {#PT-NULL}
```
public static final int PT_NULL
```


Указывает отсутствие значения свойства.

### PT_OBJECT {#PT-OBJECT}
```
public static final int PT_OBJECT
```


Указатель на объект, реализующий интерфейс IUnknown. Этот тип свойства похож на несколько типов OLE, таких как VT\_UNKNOWN.

### PT_SHORT {#PT-SHORT}
```
public static final int PT_SHORT
```


Знаковое 16‑битное целое. Этот тип свойства такой же, как PT\_SHORT и тип OLE VT\_I2.

### PT_SRESTRICTION {#PT-SRESTRICTION}
```
public static final int PT_SRESTRICTION
```


PT\_SRESTRICTION

### PT_STRING8 {#PT-STRING8}
```
public static final int PT_STRING8
```


Нуль‑терминированная 8‑битная строка символов. Этот тип свойства такой же, как тип OLE VT\_LPSTR.

### PT_SVREID {#PT-SVREID}
```
public static final int PT_SVREID
```


Переменного размера, 16‑битный (2‑байтовый) счётчик, за которым следует структура.

### PT_SYSTIME {#PT-SYSTIME}
```
public static final int PT_SYSTIME
```


64‑битное целочисленное значение даты и времени в виде структуры FILETIME. Этот тип свойства такой же, как тип OLE VT\_FILETIME.

### PT_UNICODE {#PT-UNICODE}
```
public static final int PT_UNICODE
```


PT\_UNICODE

### PT_UNSPECIFIED {#PT-UNSPECIFIED}
```
public static final int PT_UNSPECIFIED
```


Указывает, что тип свойства неизвестен.

### Clone() {#Clone--}
```
public System.Enum Clone()
```




**Returns:**
com.aspose.ms.System.Enum
### CloneTo(T arg0) {#CloneTo-T-}
```
public abstract void CloneTo(T arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | T |  |

### CloneTo(System.Enum arg0) {#CloneTo-com.aspose.ms.System.Enum-}
```
public void CloneTo(System.Enum arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum |  |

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
### format(System.Type arg0, Object arg1, String arg2) {#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-}
```
public static String format(System.Type arg0, Object arg1, String arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### format(Class<?> arg0, long arg1, String arg2) {#format-java.lang.Class----long-java.lang.String-}
```
public static String format(Class<?> arg0, long arg1, String arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName(System.Type arg0, Object arg1) {#getName-com.aspose.ms.System.Type-java.lang.Object-}
```
public static String getName(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.String
### getName(Class<?> arg0, long arg1) {#getName-java.lang.Class----long-}
```
public static String getName(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### getNames(System.Type arg0) {#getNames-com.aspose.ms.System.Type-}
```
public static String[] getNames(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
java.lang.String[]
### getNames(Class<?> arg0) {#getNames-java.lang.Class----}
```
public static Collection<String> getNames(Class<?> arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.util.Collection<java.lang.String>
### getUnderlyingType(System.Type arg0) {#getUnderlyingType-com.aspose.ms.System.Type-}
```
public static System.Type getUnderlyingType(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Type
### getUnderlyingType(Class<?> arg0) {#getUnderlyingType-java.lang.Class----}
```
public static Class<? extends Number> getUnderlyingType(Class<?> arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.lang.Class<? extends java.lang.Number>
### getValue(Class<?> arg0, String arg1) {#getValue-java.lang.Class----java.lang.String-}
```
public static long getValue(Class<?> arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### getValues(System.Type arg0) {#getValues-com.aspose.ms.System.Type-}
```
public static System.Array getValues(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Array
### get_Caption() {#get-Caption--}
```
public String get_Caption()
```




**Returns:**
java.lang.String
### get_Value() {#get-Value--}
```
public long get_Value()
```




**Returns:**
long
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefined(System.Type arg0, Object arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.Object-}
```
public static boolean isDefined(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
boolean
### isDefined(System.Type arg0, String arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.String-}
```
public static boolean isDefined(System.Type arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
boolean
### isDefined(System.Type arg0, long arg1) {#isDefined-com.aspose.ms.System.Type-long-}
```
public static boolean isDefined(System.Type arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | long |  |

**Returns:**
boolean
### isDefined(Class<?> arg0, long arg1) {#isDefined-java.lang.Class----long-}
```
public static boolean isDefined(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### parse(System.Type arg0, String arg1) {#parse-com.aspose.ms.System.Type-java.lang.String-}
```
public static long parse(System.Type arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(System.Type arg0, String arg1, Boolean arg2) {#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-}
```
public static long parse(System.Type arg0, String arg1, Boolean arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1) {#parse-java.lang.Class----java.lang.String-}
```
public static long parse(Class<?> arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1, Boolean arg2) {#parse-java.lang.Class----java.lang.String-java.lang.Boolean-}
```
public static long parse(Class<?> arg0, String arg1, Boolean arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### register(System.Enum.AbstractEnum arg0) {#register-com.aspose.ms.System.Enum.AbstractEnum-}
```
public static void register(System.Enum.AbstractEnum arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum.AbstractEnum |  |

### toObject(System.Type arg0, Object arg1) {#toObject-com.aspose.ms.System.Type-java.lang.Object-}
```
public static Object toObject(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(Class<?> arg0, long arg1) {#toString-java.lang.Class----long-}
```
public static String toString(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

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

