---
title: "ExchangeFolderType"
second_title: "Aspose.Email for Java API Reference"
description: "Перечисляет особые типы папок."
type: docs
weight: 216
url: /ru/java/com.aspose.email/exchangefoldertype/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class ExchangeFolderType extends System.Enum
```

Перечисляет особые типы папок. Эти значения также содержатся в свойстве PidTagContainerClass.
## Поля

| Поле | Описание |
| --- | --- |
| [Appointment](#Appointment) | Это значение представляет тип папки 'appointment' ("IPF.Appointment"). |
| [Contact](#Contact) | Это значение представляет тип папки 'contacts' ("IPF.Contact"). |
| [DocumentLibraries](#DocumentLibraries) | Это значение представляет тип папки 'documents' ("IPF.ShortcutFolder"). |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [ImContactsList](#ImContactsList) | Это значение представляет тип папки для контактов мгновенных сообщений ("IPF.Contact.MOC.ImContactList"). |
| [Imap](#Imap) | Это значение представляет тип папки 'imap' ("IPF.IMAP"). |
| [Journal](#Journal) | Это значение представляет тип папки 'Journal' ("IPF.Journal"). |
| [Note](#Note) | Это значение представляет тип папки сообщения электронной почты ("IPF.Note"). |
| [QuickContacts](#QuickContacts) | Это значение представляет тип папки для избранных контактов ("IPF.Contact.MOC.QuickContacts"). |
| [RSSFeeds](#RSSFeeds) | Это значение представляет тип папки RSS сообщения ("IPF.Note.OutlookHomepage"). |
| [StickyNote](#StickyNote) | Это значение представляет тип папки 'notes' ("IPF.StickyNote"). |
| [Task](#Task) | Это значение представляет тип папки 'Task' ("IPF.Task"). |
| [Undefined](#Undefined) | Тип папки не установлен. |
| [Unknown](#Unknown) | Тип папки неизвестен. |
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
### Appointment {#Appointment}
```
public static final int Appointment
```


Это значение представляет тип папки 'appointment' ("IPF.Appointment"). Значение используется со следующими известными папками: Calendar - Содержит объекты Calendar, такие как встречи.

### Contact {#Contact}
```
public static final int Contact
```


Это значение представляет тип папки 'contacts' ("IPF.Contact"). Значение используется со следующими известными папками: Contacts - Содержит объекты Contact. Suggested Contacts - Содержит объекты Contact, которые создаются, когда получатель отсутствует в адресной книге. Contacts Search - Папка поиска, отображающая список контактов, соответствующих критериям поиска.

### DocumentLibraries {#DocumentLibraries}
```
public static final int DocumentLibraries
```


Это значение представляет тип папки 'documents' ("IPF.ShortcutFolder"). Значение используется со следующими известными папками: Document Libraries - Содержит документы для загрузки в общее место.

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### ImContactsList {#ImContactsList}
```
public static final int ImContactsList
```


Это значение представляет тип папки для контактов мгновенных сообщений ("IPF.Contact.MOC.ImContactList"). Значение используется со следующими известными папками: IM Contacts List - Содержит объекты Personal Distribution List избранных контактов и контактов мгновенных сообщений.

### Imap {#Imap}
```
public static final int Imap
```


Это значение представляет тип папки 'imap' ("IPF.IMAP"). Используется для миграции из профиля IMAP в Exchange.

### Journal {#Journal}
```
public static final int Journal
```


Это значение представляет тип папки 'Journal' ("IPF.Journal"). Значение используется со следующими известными папками: Journal - Содержит объекты Journal.

### Note {#Note}
```
public static final int Note
```


Это значение представляет тип папки сообщения электронной почты ("IPF.Note"). Значение используется со следующими известными папками: Deleted Items - Стандартное место для объектов, которые были удалены. Outbox - Объекты исходящих сообщений электронной почты помещаются в эту папку, когда объект Message отправляется. Sent Items - Стандартное место, куда помещаются копии сообщений электронной почты после их отправки. Inbox - Стандартное место для входящих (полученных) сообщений электронной почты. Drafts - Стандартное место для созданных сообщений электронной почты, которые сохранены, но не отправлены. Junk E-mail - Стандартное место для сообщений электронной почты, определённых как нежелательная почта правилом Junk E-mail. Sync Issues - Содержит папки, в которых находятся сообщения, указывающие на определённые проблемы, возникшие при синхронизации между клиентом и сервером. Это родительская папка для папок Conflicts, Local Failures и Server Failures. Conflicts - Содержит объекты Message, указывающие на конфликты синхронизации между клиентом и сервером. Local Failures - Содержит сообщения, указывающие на сбои синхронизации на стороне клиента. Server Failures - Содержит сообщения, указывающие на сбои синхронизации на стороне сервера. Tracked Mail Processing - Папка поиска, содержащая помеченные объекты. Spooler Queue - Содержит объекты электронной почты, которые были отправлены или получены.

### QuickContacts {#QuickContacts}
```
public static final int QuickContacts
```


Это значение представляет тип папки для избранных контактов ("IPF.Contact.MOC.QuickContacts"). Значение используется со следующими известными папками: Quick Contacts - Содержит объекты Contact для избранных контактов пользователя и контактов мгновенных сообщений.

### RSSFeeds {#RSSFeeds}
```
public static final int RSSFeeds
```


Это значение представляет тип папки RSS Message ("IPF.Note.OutlookHomepage"). Значение используется со следующими известными папками: RSS Feeds - Содержит сообщения лент Really Simple Syndication (RSS).

### StickyNote {#StickyNote}
```
public static final int StickyNote
```


Это значение представляет тип папки 'notes' ("IPF.StickyNote"). Значение используется со следующими известными папками: Notes - Содержит объекты заметок.

### Task {#Task}
```
public static final int Task
```


Это значение представляет тип папки 'Task' ("IPF.Task"). Значение используется со следующими известными папками: To-Do - Папка поиска, используемая для отслеживания объектов Task. Tasks - Содержит объекты Task.

### Undefined {#Undefined}
```
public static final int Undefined
```


Тип папки не установлен. Значение используется со следующими известными папками: Root - Верхний уровень иерархии хранилища сообщений, который содержит все остальные объекты Folder в этом хранилище сообщений. Finder - Содержит папки поиска по умолчанию. FreeBusy Data - Содержит данные о занятости владельца почтового ящика. Top of Personal Folders - Верхняя папка иерархии межличностных сообщений, которая содержит пользовательские папки данных, включая большинство специальных папок, таких как папка Inbox. Common Views - Содержит данные для представлений по умолчанию, которые являются стандартными для хранилища сообщений и могут использоваться любым пользователем клиента, получающего доступ к хранилищу сообщений. Personal Views - Содержит данные для представлений, определённых конкретным пользователем. Deferred Action - Содержит любые сообщения Deferred Action Message (DAM) или Deferred Error Message (DEM), возникающие в результате выполнения правил на стороне клиента.

### Unknown {#Unknown}
```
public static final int Unknown
```


Тип папки неизвестен.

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

