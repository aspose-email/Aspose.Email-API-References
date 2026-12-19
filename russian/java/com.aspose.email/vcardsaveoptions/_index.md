---
title: "VCardSaveOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет параметры сохранения vCard"
type: docs
weight: 749
url: /ru/java/com.aspose.email/vcardsaveoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.ContactSaveOptions](../../com.aspose.email/contactsaveoptions)
```
public final class VCardSaveOptions extends ContactSaveOptions
```

Представляет параметры сохранения vCard
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [VCardSaveOptions()](#VCardSaveOptions--) | Инициализирует новый экземпляр класса [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions). |
| [VCardSaveOptions(int version, boolean useExtensions)](#VCardSaveOptions-int-boolean-) | Инициализирует новый экземпляр класса [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions). |
| [VCardSaveOptions(int version)](#VCardSaveOptions-int-) | Инициализирует новый экземпляр класса [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDefault()](#getDefault--) | Получает значение по умолчанию [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions) |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | Получает или задает кодировку, которая будет использоваться для сохранения контакта. |
| [getSaveFormat()](#getSaveFormat--) | Получает формат сохранения |
| [getUseExtensions()](#getUseExtensions--) | Получает или задает значение, указывающее, могут ли использоваться расширенные типы |
| [getVersion()](#getVersion--) | Получает или задает версию vCard. Это свойство имеет смысл, если ContactSaveFormat установлен в VCard. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | Получает или задает кодировку, которая будет использоваться для сохранения контакта. |
| [setUseExtensions(boolean value)](#setUseExtensions-boolean-) | Получает или задает значение, указывающее, могут ли использоваться расширенные типы |
| [setVersion(int value)](#setVersion-int-) | Получает или задает версию vCard. Это свойство имеет смысл, если ContactSaveFormat установлен в VCard. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### VCardSaveOptions() {#VCardSaveOptions--}
```
public VCardSaveOptions()
```


Инициализирует новый экземпляр класса [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions).

### VCardSaveOptions(int version, boolean useExtensions) {#VCardSaveOptions-int-boolean-}
```
public VCardSaveOptions(int version, boolean useExtensions)
```


Инициализирует новый экземпляр класса [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| версия | int | версия vCard |
| useExtensions | boolean | указывает, можно ли использовать расширенные типы. |

### VCardSaveOptions(int version) {#VCardSaveOptions-int-}
```
public VCardSaveOptions(int version)
```


Инициализирует новый экземпляр класса [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| версия | int | версия vCard |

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
### getDefault() {#getDefault--}
```
public static VCardSaveOptions getDefault()
```


Получает значение по умолчанию [VCardSaveOptions](../../com.aspose.email/vcardsaveoptions)

**Returns:**
[VCardSaveOptions](../../com.aspose.email/vcardsaveoptions)
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


Получает или задает кодировку, которая будет использоваться для сохранения контакта.

**Returns:**
java.nio.charset.Charset
### getSaveFormat() {#getSaveFormat--}
```
public final int getSaveFormat()
```


Получает формат сохранения

**Returns:**
int
### getUseExtensions() {#getUseExtensions--}
```
public final boolean getUseExtensions()
```


Получает или задает значение, указывающее, могут ли использоваться расширенные типы

**Returns:**
boolean
### getVersion() {#getVersion--}
```
public final int getVersion()
```


Получает или задает версию vCard. Это свойство имеет смысл, если ContactSaveFormat установлен в VCard.

**Returns:**
int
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




### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


Получает или задает кодировку, которая будет использоваться для сохранения контакта.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setUseExtensions(boolean value) {#setUseExtensions-boolean-}
```
public final void setUseExtensions(boolean value)
```


Получает или задает значение, указывающее, могут ли использоваться расширенные типы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setVersion(int value) {#setVersion-int-}
```
public final void setVersion(int value)
```


Получает или задает версию vCard. Это свойство имеет смысл, если ContactSaveFormat установлен в VCard.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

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

