---
title: "ImapMailboxInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Содержит набор почтовых ящиков специального назначения"
type: docs
weight: 331
url: /ru/java/com.aspose.email/imapmailboxinfo/
---

**Inheritance:**
java.lang.Object
```
public class ImapMailboxInfo
```

Содержит набор почтовых ящиков специального назначения
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllMessages()](#getAllMessages--) | Получает почтовый ящик, содержащий все сообщения в хранилище пользователя. |
| [getArchivedMessages()](#getArchivedMessages--) | Получает почтовый ящик, используемый для архивирования сообщений. |
| [getClass()](#getClass--) |  |
| [getDraftMessages()](#getDraftMessages--) | Получает почтовый ящик, используемый для хранения черновиков сообщений, обычно сообщений, которые находятся в процессе составления и ещё не отправлены. |
| [getFlaggedMessages()](#getFlaggedMessages--) | Получает почтовый ящик, содержащий все сообщения, отмеченные как «важные». |
| [getImportant()](#getImportant--) | Получает почтовый ящик, используемый для хранения сообщений, отмеченных как важные. |
| [getInbox()](#getInbox--) | Получает почтовый ящик, используемый для хранения входящих сообщений. |
| [getJunkMessages()](#getJunkMessages--) | Получает почтовый ящик, где хранятся сообщения, считающиеся спамом. |
| [getSentMessages()](#getSentMessages--) | Получает почтовый ящик, используемый для хранения копий отправленных сообщений. |
| [getTrash()](#getTrash--) | Получает почтовый ящик, используемый для хранения сообщений, которые были удалены или помечены к удалению. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toArray()](#toArray--) | Получает массив существующих известных папок. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAllMessages() {#getAllMessages--}
```
public final ImapFolderInfo getAllMessages()
```


Получает почтовый ящик, содержащий все сообщения в хранилище сообщений пользователя. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getArchivedMessages() {#getArchivedMessages--}
```
public final ImapFolderInfo getArchivedMessages()
```


Получаемый почтовый ящик используется для архивирования сообщений. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDraftMessages() {#getDraftMessages--}
```
public final ImapFolderInfo getDraftMessages()
```


Получаемый почтовый ящик обычно используется для хранения черновиков сообщений, то есть сообщений, которые находятся в процессе составления, но еще не отправлены. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getFlaggedMessages() {#getFlaggedMessages--}
```
public final ImapFolderInfo getFlaggedMessages()
```


Получаемый почтовый ящик содержит все сообщения, отмеченные как «важные». Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getImportant() {#getImportant--}
```
public final ImapFolderInfo getImportant()
```


Получаемый почтовый ящик используется для хранения сообщений, отмеченных как важные. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc8457 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getInbox() {#getInbox--}
```
public final ImapFolderInfo getInbox()
```


Получает почтовый ящик, используемый для хранения входящих сообщений.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getJunkMessages() {#getJunkMessages--}
```
public final ImapFolderInfo getJunkMessages()
```


Получаемый почтовый ящик — это место, где хранятся сообщения, признанные спамом. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getSentMessages() {#getSentMessages--}
```
public final ImapFolderInfo getSentMessages()
```


Получаемый почтовый ящик используется для хранения копий отправленных сообщений. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getTrash() {#getTrash--}
```
public final ImapFolderInfo getTrash()
```


Получаемый почтовый ящик используется для хранения удалённых сообщений или сообщений, помеченных для удаления. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана.

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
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




### toArray() {#toArray--}
```
public final ImapFolderInfo[] toArray()
```


Получает массив существующих известных папок. Если известная папка имеет значение null, она не будет включена в массив.

**Returns:**
com.aspose.email.ImapFolderInfo[] — массив объектов [ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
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

