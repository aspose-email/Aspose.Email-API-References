---
title: "FileAsMapping"
second_title: "Aspose.Email for Java API Reference"
description: "Указывает, как генерировать и пересчитывать значение свойства dispidFileAs, когда изменяются другие свойства имени контакта."
type: docs
weight: 246
url: /ru/java/com.aspose.email/fileasmapping/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class FileAsMapping extends System.Enum
```

Указывает, как генерировать и пересчитывать значение свойства dispidFileAs, когда изменяются другие свойства имени контакта. Соответствует версии MS-OXPROPS 16.2 от 31.07.2014.
## Поля

| Поле | Описание |
| --- | --- |
| [AccordingToLocale](#AccordingToLocale) | Указывает, что при отображении контакта приложение должно выбирать соответствующие значения по умолчанию (в соответствии с языковой локалью) для dispidFileUnderId и обновлять dispidFileUnder, чтобы соответствовать выбранному значению. |
| [BestMatch](#BestMatch) | Указывает, что при отображении контакта приложение должно попытаться использовать текущее значение dispidFileUnder и другие свойства контакта, чтобы найти «наилучшее соответствие» для dispidFileUnderId одному из предыдущих значений в этой таблице. |
| [DisplayName](#DisplayName) | DisplayName |
| [Empty](#Empty) | Пустое значение. |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [FirstMiddleLastGen](#FirstMiddleLastGen) | GivenName MiddleName Surname Generation |
| [FirstName](#FirstName) | Имя |
| [LastFirstMiddle](#LastFirstMiddle) | Фамилия, Имя Отчество |
| [LastFirstMiddle2](#LastFirstMiddle2) | ФамилияИмя Отчество |
| [LastFirstMiddle3](#LastFirstMiddle3) | Фамилия Имя Отчество |
| [LastFirstMiddleGen](#LastFirstMiddleGen) | Фамилия Имя Отчество Поколение |
| [LastFirstMiddleGen2](#LastFirstMiddleGen2) | ФамилияИмя Отчество Поколение |
| [LastFirstMiddleOrg](#LastFirstMiddleOrg) | Фамилия, Имя Отчество\r\nНазваниеКомпании |
| [LastFirstMiddleOrg2](#LastFirstMiddleOrg2) | ФамилияИмя Отчество\r\nНазваниеКомпании |
| [LastFirstMiddleOrg3](#LastFirstMiddleOrg3) | Фамилия Имя PidTagMiddleName\r\nНазваниеКомпании |
| [LastName](#LastName) | Фамилия |
| [None](#None) | Указывает, что FileUnder предоставлен пользователем и не должен изменяться, когда меняется другое свойство имени контакта. |
| [OrgLastFirstMiddle](#OrgLastFirstMiddle) | НазваниеКомпании\r\nФамилия, Имя Отчество |
| [OrgLastFirstMiddle2](#OrgLastFirstMiddle2) | НазваниеКомпании\r\nФамилияИмя Отчество |
| [OrgLastFirstMiddle3](#OrgLastFirstMiddle3) | НазваниеКомпании\r\nФамилия Имя Отчество |
| [Organization](#Organization) | НазваниеКомпании |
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
### AccordingToLocale {#AccordingToLocale}
```
public static final long AccordingToLocale
```


Указывает, что при отображении контакта приложение должно выбирать соответствующие значения по умолчанию (в соответствии с языковой локалью) для dispidFileUnderId и обновлять dispidFileUnder, чтобы соответствовать выбранному значению.

### BestMatch {#BestMatch}
```
public static final long BestMatch
```


Указывает, что при отображении контакта приложение должно попытаться использовать текущее значение dispidFileUnder и другие свойства контакта, чтобы найти «наилучшее соответствие» для dispidFileUnderId одному из предыдущих значений в этой таблице.

### DisplayName {#DisplayName}
```
public static final long DisplayName
```


DisplayName

### Empty {#Empty}
```
public static final long Empty
```


Пустое значение.

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### FirstMiddleLastGen {#FirstMiddleLastGen}
```
public static final long FirstMiddleLastGen
```


GivenName MiddleName Surname Generation

### FirstName {#FirstName}
```
public static final long FirstName
```


Имя

### LastFirstMiddle {#LastFirstMiddle}
```
public static final long LastFirstMiddle
```


Фамилия, Имя Отчество

### LastFirstMiddle2 {#LastFirstMiddle2}
```
public static final long LastFirstMiddle2
```


ФамилияИмя Отчество

### LastFirstMiddle3 {#LastFirstMiddle3}
```
public static final long LastFirstMiddle3
```


Фамилия Имя Отчество

### LastFirstMiddleGen {#LastFirstMiddleGen}
```
public static final long LastFirstMiddleGen
```


Фамилия Имя Отчество Поколение

### LastFirstMiddleGen2 {#LastFirstMiddleGen2}
```
public static final long LastFirstMiddleGen2
```


ФамилияИмя Отчество Поколение

### LastFirstMiddleOrg {#LastFirstMiddleOrg}
```
public static final long LastFirstMiddleOrg
```


Фамилия, Имя Отчество\r\nНазваниеКомпании

### LastFirstMiddleOrg2 {#LastFirstMiddleOrg2}
```
public static final long LastFirstMiddleOrg2
```


ФамилияИмя Отчество\r\nНазваниеКомпании

### LastFirstMiddleOrg3 {#LastFirstMiddleOrg3}
```
public static final long LastFirstMiddleOrg3
```


Фамилия Имя PidTagMiddleName\r\nНазваниеКомпании

### LastName {#LastName}
```
public static final long LastName
```


Фамилия

### None {#None}
```
public static final long None
```


Указывает, что FileUnder предоставлен пользователем и не должен изменяться, когда меняется другое свойство имени контакта. Т. д. значение FileUnder не формируется из других свойств.

### OrgLastFirstMiddle {#OrgLastFirstMiddle}
```
public static final long OrgLastFirstMiddle
```


НазваниеКомпании\r\nФамилия, Имя Отчество

### OrgLastFirstMiddle2 {#OrgLastFirstMiddle2}
```
public static final long OrgLastFirstMiddle2
```


НазваниеКомпании\r\nФамилияИмя Отчество

### OrgLastFirstMiddle3 {#OrgLastFirstMiddle3}
```
public static final long OrgLastFirstMiddle3
```


НазваниеКомпании\r\nФамилия Имя Отчество

### Organization {#Organization}
```
public static final long Organization
```


НазваниеКомпании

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

