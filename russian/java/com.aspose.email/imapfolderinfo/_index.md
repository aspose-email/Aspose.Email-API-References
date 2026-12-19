---
title: "ImapFolderInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет папку IMAP."
type: docs
weight: 325
url: /ru/java/com.aspose.email/imapfolderinfo/
---

**Inheritance:**
java.lang.Object
```
public final class ImapFolderInfo
```

Представляет папку IMAP.
## Поля

| Поле | Описание |
| --- | --- |
| [IN_BOX](#IN-BOX) | Получает имя входящих. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFolderType()](#getFolderType--) | Получает информацию о назначении папки в случае, если она используется как специальная папка. |
| [getHighestModSequence()](#getHighestModSequence--) | Получает значение всех сообщений в почтовом ящике. |
| [getMarked()](#getMarked--) | Получает значение, указывающее, помечена ли эта папка. |
| [getName()](#getName--) | Получает имя папки. |
| [getNewMessageCount()](#getNewMessageCount--) | Получает количество новых сообщений. |
| [getNoInferiors()](#getNoInferiors--) | Получает значение, указывающее, может ли эта папка иметь дочерние уровни. |
| [getNoModSeq()](#getNoModSeq--) | Получает значение, указывающее, поддерживает ли почтовый ящик мод‑последовательности. |
| [getNonExistent()](#getNonExistent--) | Получает значение, указывающее, относится ли имя папки к существующей папке. |
| [getReadOnly()](#getReadOnly--) | Получает значение, указывающее, является ли папка только для чтения. |
| [getRecentMessageCount()](#getRecentMessageCount--) | Получает количество сообщений, которые недавно поступили. |
| [getRemote()](#getRemote--) | Получает значение, указывающее, что папка является удалённым почтовым ящиком. |
| [getSelectable()](#getSelectable--) | Получает значение, указывающее, возможно ли выбрать эту папку. |
| [getSubscribed()](#getSubscribed--) | Получает значение, указывающее, что имя папки подписано. |
| [getTotalMessageCount()](#getTotalMessageCount--) | Получает количество сообщений в папке. |
| [getUIDNext()](#getUIDNext--) | Получает идентификатор валидности почтового ящика. |
| [getUidNotSticky()](#getUidNotSticky--) | Получает значение, указывающее, поддерживает ли хранилище почты постоянные UID. Это свойство работает только если сервер поддерживает расширение UIDPLUS. |
| [getValidityId()](#getValidityId--) | Получает идентификатор валидности почтового ящика. |
| [hasChildren()](#hasChildren--) | Получает значение, указывающее, содержит ли папка подпапки. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### IN_BOX {#IN-BOX}
```
public static final String IN_BOX
```


Получает имя входящих.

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
### getFolderType() {#getFolderType--}
```
public final int getFolderType()
```


Получает информацию о назначении папки в случае, если она используется как специальная папка. Эта опция доступна только в случае, если сервер поддерживает IMAP LIST: Special-Use Mailboxes (rfc6154) См. подробнее: http://tools.ietf.org/html/rfc6154

**Returns:**
int
### getHighestModSequence() {#getHighestModSequence--}
```
public final long getHighestModSequence()
```


Получает значение всех сообщений в почтовом ящике. См. подробнее: https://tools.ietf.org/html/rfc7162

**Returns:**
long
### getMarked() {#getMarked--}
```
public final boolean getMarked()
```


Получает значение, указывающее, помечена ли эта папка.

**Returns:**
boolean
### getName() {#getName--}
```
public final String getName()
```


Получает имя папки.

**Returns:**
java.lang.String
### getNewMessageCount() {#getNewMessageCount--}
```
public final int getNewMessageCount()
```


Получает количество новых сообщений.

**Returns:**
int
### getNoInferiors() {#getNoInferiors--}
```
public final boolean getNoInferiors()
```


Получает значение, указывающее, может ли эта папка иметь дочерние уровни. Если оно True, то сейчас дочерних уровней нет и в будущем их нельзя будет создать.

**Returns:**
boolean
### getNoModSeq() {#getNoModSeq--}
```
public final boolean getNoModSeq()
```


Получает значение, указывающее, поддерживает ли почтовый ящик мод‑последовательности. Это свойство работает только если сервер поддерживает расширение CONDSTORE. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4551\#section-3.1.2

**Returns:**
boolean
### getNonExistent() {#getNonExistent--}
```
public final boolean getNonExistent()
```


Получает значение, указывающее, относится ли имя папки к существующей папке. См. подробнее: http://tools.ietf.org/html/rfc5258

**Returns:**
boolean
### getReadOnly() {#getReadOnly--}
```
public final boolean getReadOnly()
```


Получает значение, указывающее, является ли папка только для чтения.

**Returns:**
boolean
### getRecentMessageCount() {#getRecentMessageCount--}
```
public final int getRecentMessageCount()
```


Получает количество сообщений, которые недавно поступили.

**Returns:**
int
### getRemote() {#getRemote--}
```
public final boolean getRemote()
```


Получает значение, указывающее, что папка является удалённым почтовым ящиком. Эта опция доступна только в случае, если сервер поддерживает расширения команды IMAP4 LIST (rfc5258). См. подробнее: http://tools.ietf.org/html/rfc5258

**Returns:**
boolean
### getSelectable() {#getSelectable--}
```
public final boolean getSelectable()
```


Получает значение, указывающее, возможно ли выбрать эту папку.

**Returns:**
boolean
### getSubscribed() {#getSubscribed--}
```
public final boolean getSubscribed()
```


Получает значение, указывающее, что имя папки подписано. См. подробнее: http://tools.ietf.org/html/rfc5258

**Returns:**
boolean
### getTotalMessageCount() {#getTotalMessageCount--}
```
public final int getTotalMessageCount()
```


Получает количество сообщений в папке.

**Returns:**
int
### getUIDNext() {#getUIDNext--}
```
public final long getUIDNext()
```


Получает идентификатор валидности почтового ящика.

**Returns:**
long
### getUidNotSticky() {#getUidNotSticky--}
```
public final boolean getUidNotSticky()
```


Получает значение, указывающее, поддерживает ли хранилище почты постоянные UID. Это свойство работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:**
boolean
### getValidityId() {#getValidityId--}
```
public final long getValidityId()
```


Получает идентификатор валидности почтового ящика.

**Returns:**
long
### hasChildren() {#hasChildren--}
```
public final boolean hasChildren()
```


Получает значение, указывающее, содержит ли папка подпапки. Эта опция доступна только в случае, если сервер поддерживает расширения команды IMAP4 LIST (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258. Если значение равно true, это означает, что у папки есть дочерние подпапки, доступные текущему аутентифицированному пользователю, иначе false.

**Returns:**
boolean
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


Возвращает строку, представляющую текущий объект.

**Returns:**
java.lang.String - Строка, представляющая текущий объект.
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

