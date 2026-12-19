---
title: "ImapStatusCode"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет ответы статуса."
type: docs
weight: 349
url: /ru/java/com.aspose.email/imapstatuscode/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class ImapStatusCode extends System.Enum
```

Представляет ответы статуса.
## Поля

| Поле | Описание |
| --- | --- |
| [Alert](#Alert) | Человекочитаемый текст содержит специальное предупреждение, которое ДОЛЖНО быть представлено пользователю таким образом, чтобы привлечь его внимание к сообщению. |
| [Bad](#Bad) | Ответ BAD указывает на сообщение об ошибке от сервера. |
| [BadCharset](#BadCharset) | Опционально следует список кодировок в скобках. |
| [Bye](#Bye) | Ответ BYE всегда без тега и указывает, что сервер собирается закрыть соединение. |
| [Capability](#Capability) | Следует список возможностей. |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [No](#No) | Ответ NO указывает на сообщение об операционной ошибке от сервера. |
| [NotDefined](#NotDefined) | Не определено |
| [Ok](#Ok) | Ответ OK указывает на информационное сообщение от сервера. |
| [Parse](#Parse) | Человекочитаемый текст представляет ошибку при разборе заголовка [RFC-2822] или заголовков [MIME-IMB] сообщения в почтовом ящике. |
| [PermanentFlags](#PermanentFlags) | Следует список флагов в скобках, указывающий, какие из известных флагов клиент может изменить постоянно. |
| [Preauth](#Preauth) | Ответ PREAUTH всегда без тега и является одним из трёх возможных приветствий при запуске соединения. |
| [ReadOnly](#ReadOnly) | Почтовый ящик выбран только для чтения. |
| [ReadWrite](#ReadWrite) | Почтовый ящик выбран для чтения и записи. |
| [TryCreate](#TryCreate) | Попытка APPEND или COPY не удалась, потому что целевой почтовый ящик не существует. |
| [UIDNext](#UIDNext) | Указывает следующее значение уникального идентификатора. |
| [UIDValidity](#UIDValidity) | Указывает значение валидности уникального идентификатора. |
| [Unseen](#Unseen) | Указывает номер первого сообщения без установленного флага \\Seen. |
| [Unsolicited](#Unsolicited) | Ответы статуса без тега. |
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
### Alert {#Alert}
```
public static final int Alert
```


Человекочитаемый текст содержит специальное предупреждение, которое ДОЛЖНО быть представлено пользователю таким образом, чтобы привлечь его внимание к сообщению.

### Bad {#Bad}
```
public static final int Bad
```


Ответ BAD указывает на сообщение об ошибке от сервера. Когда он помечен тегом, он сообщает об ошибке уровня протокола в команде клиента; тег указывает команду, вызвавшую ошибку. Нетегированный вариант указывает на ошибку уровня протокола, для которой невозможно определить связанную команду; он также может указывать на внутренний сбой сервера. Человекочитаемый текст описывает состояние.

### BadCharset {#BadCharset}
```
public static final int BadCharset
```


Опционально следует список кодировок в скобках. Поиск SEARCH завершился неудачей, потому что указанная кодировка не поддерживается этой реализацией.

### Bye {#Bye}
```
public static final int Bye
```


Ответ BYE всегда без тега и указывает, что сервер собирается закрыть соединение. Человекочитаемый текст МОЖЕТ быть отображён пользователю в статусном отчёте клиентом. Разница между BYE, который возникает как часть обычной последовательности LOGOUT (первый случай), и BYE, который возникает из‑за сбоя (остальные три случая), заключается в том, что в случае сбоя соединение закрывается немедленно.

### Capability {#Capability}
```
public static final int Capability
```


Следует список возможностей.

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### No {#No}
```
public static final int No
```


Ответ NO указывает на сообщение об операционной ошибке от сервера. Когда он помечен тегом, он указывает на неуспешное завершение связанной команды. Нетегированный вариант указывает на предупреждение; команда всё ещё может завершиться успешно. Человекочитаемый текст описывает состояние.

### NotDefined {#NotDefined}
```
public static final int NotDefined
```


Не определено

### Ok {#Ok}
```
public static final int Ok
```


Ответ OK указывает на информационное сообщение от сервера. Когда он помечен тегом, он указывает на успешное завершение связанной команды. Человекочитаемый текст МОЖЕТ быть представлен пользователю как информационное сообщение. Нетегированный вариант указывает только на информационное сообщение; характер информации МОЖЕТ быть указан кодом ответа.

### Parse {#Parse}
```
public static final int Parse
```


Человекочитаемый текст представляет ошибку при разборе заголовка [RFC-2822] или заголовков [MIME-IMB] сообщения в почтовом ящике.

### PermanentFlags {#PermanentFlags}
```
public static final int PermanentFlags
```


Следует список флагов в скобках, указывающий, какие из известных флагов клиент может изменить постоянно.

### Preauth {#Preauth}
```
public static final int Preauth
```


Ответ PREAUTH всегда без тегов и является одним из трех возможных приветствий при запуске соединения. Он указывает, что соединение уже аутентифицировано внешними средствами, поэтому команда LOGIN не требуется.

### ReadOnly {#ReadOnly}
```
public static final int ReadOnly
```


Почтовый ящик выбран только для чтения.

### ReadWrite {#ReadWrite}
```
public static final int ReadWrite
```


Почтовый ящик выбран для чтения и записи.

### TryCreate {#TryCreate}
```
public static final int TryCreate
```


Попытка APPEND или COPY не удалась, потому что целевой почтовый ящик не существует.

### UIDNext {#UIDNext}
```
public static final int UIDNext
```


Указывает следующее значение уникального идентификатора.

### UIDValidity {#UIDValidity}
```
public static final int UIDValidity
```


Указывает значение валидности уникального идентификатора.

### Unseen {#Unseen}
```
public static final int Unseen
```


Указывает номер первого сообщения без установленного флага \\Seen.

### Unsolicited {#Unsolicited}
```
public static final int Unsolicited
```


Ответы статуса без тега.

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

