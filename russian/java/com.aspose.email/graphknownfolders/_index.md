---
title: "GraphKnownFolders"
second_title: "Aspose.Email for Java API Reference"
description: "Известные папки"
type: docs
weight: 291
url: /ru/java/com.aspose.email/graphknownfolders/
---

**Inheritance:**
java.lang.Object
```
public class GraphKnownFolders
```

Известные папки
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [GraphKnownFolders()](#GraphKnownFolders--) |  |
## Поля

| Поле | Описание |
| --- | --- |
| [Archive](#Archive) | Папка архива, в которую отправляются сообщения при использовании функции One\_Click Archive в поддерживаемых клиентах Outlook. |
| [Calendars](#Calendars) | Папка контактов по умолчанию. |
| [Clutter](#Clutter) | Папка «Clutter», в которую перемещаются сообщения низкого приоритета при использовании функции Clutter. |
| [Conflicts](#Conflicts) | Папка, содержащая конфликтующие элементы в почтовом ящике. |
| [ContactFolders](#ContactFolders) | Корень папок почты |
| [Contacts](#Contacts) | Папка контактов по умолчанию. |
| [ConversationHistory](#ConversationHistory) | Папка, в которой Skype сохраняет беседы мгновенных сообщений (если Skype настроен на это). |
| [DeletedItems](#DeletedItems) | Папка, в которую перемещаются элементы при их удалении. |
| [Drafts](#Drafts) | Папка, содержащая несохранённые (неотправленные) сообщения. |
| [Inbox](#Inbox) | Папка входящих. |
| [Junkemail](#Junkemail) | Папка нежелательной почты. |
| [LocalFailures](#LocalFailures) | Папка, содержащая элементы, которые существуют в локальном клиенте, но не могут быть загружены на сервер. |
| [MailFolders](#MailFolders) | Корень папок почты |
| [MsgFolderRoot](#MsgFolderRoot) | Папка \"Top of Information Store\". |
| [Outbox](#Outbox) | Папка исходящих. |
| [RecoverableItemsDeletions](#RecoverableItemsDeletions) | Папка, содержащая мягко удалённые элементы: удалённые либо из папки Удалённые элементы, либо с помощью сочетания shift+delete в Outlook. |
| [Scheduled](#Scheduled) | Папка, содержащая сообщения, запланированные к повторному появлению во входящих с помощью функции Планирование в Outlook для iOS. |
| [SearchFolders](#SearchFolders) | Родительская папка для всех поисковых папок, определённых в почтовом ящике пользователя. |
| [SentItems](#SentItems) | Папка отправленных элементов. |
| [ServerFailures](#ServerFailures) | Папка, содержащая элементы, которые существуют на сервере, но не могут быть синхронизированы с локальным клиентом. |
| [SyncIssues](#SyncIssues) | Папка, содержащая журналы синхронизации, созданные Outlook. |
| [TodoTasks](#TodoTasks) | Папка контактов по умолчанию. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphKnownFolders() {#GraphKnownFolders--}
```
public GraphKnownFolders()
```


### Archive {#Archive}
```
public static final String Archive
```


Папка архива, в которую отправляются сообщения при использовании функции One\_Click Archive в поддерживаемых клиентах Outlook. Примечание: это не то же самое, что функция Archive Mailbox в Exchange online.

### Calendars {#Calendars}
```
public static final String Calendars
```


Папка контактов по умолчанию.

### Clutter {#Clutter}
```
public static final String Clutter
```


Папка «Clutter», в которую перемещаются сообщения низкого приоритета при использовании функции Clutter.

### Conflicts {#Conflicts}
```
public static final String Conflicts
```


Папка, содержащая конфликтующие элементы в почтовом ящике.

### ContactFolders {#ContactFolders}
```
public static final String ContactFolders
```


Корень папок почты

### Contacts {#Contacts}
```
public static final String Contacts
```


Папка контактов по умолчанию.

### ConversationHistory {#ConversationHistory}
```
public static final String ConversationHistory
```


Папка, в которой Skype сохраняет беседы мгновенных сообщений (если Skype настроен на это).

### DeletedItems {#DeletedItems}
```
public static final String DeletedItems
```


Папка, в которую перемещаются элементы при их удалении.

### Drafts {#Drafts}
```
public static final String Drafts
```


Папка, содержащая несохранённые (неотправленные) сообщения.

### Inbox {#Inbox}
```
public static final String Inbox
```


Папка входящих.

### Junkemail {#Junkemail}
```
public static final String Junkemail
```


Папка нежелательной почты.

### LocalFailures {#LocalFailures}
```
public static final String LocalFailures
```


Папка, содержащая элементы, которые существуют в локальном клиенте, но не могут быть загружены на сервер.

### MailFolders {#MailFolders}
```
public static final String MailFolders
```


Корень папок почты

### MsgFolderRoot {#MsgFolderRoot}
```
public static final String MsgFolderRoot
```


Папка \"Top of Information Store\". Эта папка является родительской для папок, отображаемых в обычных почтовых клиентах, таких как входящие.

### Outbox {#Outbox}
```
public static final String Outbox
```


Папка исходящих.

### RecoverableItemsDeletions {#RecoverableItemsDeletions}
```
public static final String RecoverableItemsDeletions
```


Папка, содержащая мягко удалённые элементы: удалённые либо из папки Удалённые элементы, либо с помощью сочетания shift+delete в Outlook. Эта папка не видна в любом клиенте Outlook, но конечные пользователи могут взаимодействовать с ней через функцию Восстановить удалённые элементы с сервера в Outlook или Outlook в вебе.

### Scheduled {#Scheduled}
```
public static final String Scheduled
```


Папка, содержащая сообщения, запланированные к повторному появлению во входящих с помощью функции Планирование в Outlook для iOS.

### SearchFolders {#SearchFolders}
```
public static final String SearchFolders
```


Родительская папка для всех поисковых папок, определённых в почтовом ящике пользователя.

### SentItems {#SentItems}
```
public static final String SentItems
```


Папка отправленных элементов.

### ServerFailures {#ServerFailures}
```
public static final String ServerFailures
```


Папка, содержащая элементы, которые существуют на сервере, но не могут быть синхронизированы с локальным клиентом.

### SyncIssues {#SyncIssues}
```
public static final String SyncIssues
```


Папка, содержащая журналы синхронизации, созданные Outlook.

### TodoTasks {#TodoTasks}
```
public static final String TodoTasks
```


Папка контактов по умолчанию.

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

