---
title: "ImapMessageInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет объект сообщения Imap."
type: docs
weight: 333
url: /ru/java/com.aspose.email/imapmessageinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MessageInfoBase](../../com.aspose.email/messageinfobase)
```
public final class ImapMessageInfo extends MessageInfoBase
```

Представляет объект сообщения Imap.
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [containsKeyword(String flag)](#containsKeyword-java.lang.String-) | Получает значение, указывающее, содержит ли свойство Flags флаг Keyword. |
| [dispose()](#dispose--) | Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAnswered()](#getAnswered--) | Получает значение, указывающее, содержит ли свойство Flags флаг Answered. |
| [getBcc()](#getBcc--) | Получает скрытую копию (Bcc) сообщения электронной почты. |
| [getCC()](#getCC--) | Получает копию (Cc) сообщения электронной почты. |
| [getClass()](#getClass--) |  |
| [getConversationId()](#getConversationId--) | Получает значение, указывающее идентификатор беседы. |
| [getDate()](#getDate--) | Дата создания указывает дату и время, когда создатель сообщения указал, что сообщение завершено и готово к передаче в систему доставки почты. |
| [getDeleted()](#getDeleted--) | Получает значение, указывающее, содержит ли свойство Flags флаг Deleted. |
| [getDraft()](#getDraft--) | Получает значение, указывающее, содержит ли свойство Flags флаг Draft. |
| [getExtraParameters()](#getExtraParameters--) | Получает дополнительные параметры сообщения. |
| [getFlagged()](#getFlagged--) | Получает значение, указывающее, содержит ли свойство Flags флаг Flagged. |
| [getFlags()](#getFlags--) | Получает флаги сообщения. |
| [getFrom()](#getFrom--) | Получает список авторов этого сообщения. |
| [getHeaders()](#getHeaders--) | Получает заголовки сообщения электронной почты. |
| [getInternalDate()](#getInternalDate--) | Внутренняя дата и время сообщения на сервере. |
| [getListUnsubscribe()](#getListUnsubscribe--) | Поле List-Unsubscribe описывает команду (по возможности используя почту) для непосредственной отписки пользователя (удаления его из списка). |
| [getMessageId()](#getMessageId--) | Возвращает идентификатор сообщения. |
| [getModificationSequence()](#getModificationSequence--) | Получает последовательность модификаций этого сообщения. |
| [getParentFolder()](#getParentFolder--) | Получает родительскую папку сообщения |
| [getProperties()](#getProperties--) | Возвращает свойства MAPI. |
| [getRecent()](#getRecent--) | Получает значение, указывающее, содержит ли свойство Flags флаг Recent. |
| [getReplyTo()](#getReplyTo--) | Возвращает список адресов, которые должны получать ответы на это сообщение. |
| [getSender()](#getSender--) | Возвращает отправителя этого сообщения. |
| [getSequenceNumber()](#getSequenceNumber--) | Получает номер последовательности сообщения. |
| [getSize()](#getSize--) | Возвращает размер сообщения E-Mail. |
| [getSubject()](#getSubject--) | Возвращает тему сообщения E-Mail. |
| [getTo()](#getTo--) | Возвращает получателей сообщения E-Mail. |
| [getUniqueId()](#getUniqueId--) | Получает уникальный идентификатор сообщения. |
| [hashCode()](#hashCode--) |  |
| [isRead()](#isRead--) | Получает значение, указывающее, содержит ли свойство Flags флаг Read. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### containsKeyword(String flag) {#containsKeyword-java.lang.String-}
```
public final boolean containsKeyword(String flag)
```


Получает значение, указывающее, содержит ли свойство Flags флаг Keyword.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаг | java.lang.String | Флаг Keyword. |

**Returns:**
boolean
### dispose() {#dispose--}
```
public void dispose()
```


Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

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
### getAnswered() {#getAnswered--}
```
public final boolean getAnswered()
```


Получает значение, указывающее, содержит ли свойство Flags флаг Answered.

Значение: Флаг answered.

**Returns:**
boolean
### getBcc() {#getBcc--}
```
public MailAddressCollection getBcc()
```


Получает скрытую копию (Bcc) сообщения электронной почты.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getCC() {#getCC--}
```
public MailAddressCollection getCC()
```


Получает копию (Cc) сообщения электронной почты.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConversationId() {#getConversationId--}
```
public final String getConversationId()
```


Получает значение, указывающее идентификатор беседы.

**Returns:**
java.lang.String
### getDate() {#getDate--}
```
public Date getDate()
```


Дата создания указывает дату и время, когда создатель сообщения обозначил, что сообщение завершено и готово к входу в систему доставки почты. Например, это может быть момент, когда пользователь нажимает кнопку \"send\" или \"submit\" в приложении. В любом случае, она специально не предназначена для передачи времени фактической транспортировки сообщения, а отражает время, когда человек или иной создатель поместил сообщение в окончательную форму, готовую к транспортировке. (Например, пользователь портативного компьютера, не подключённый к сети, может поставить сообщение в очередь для доставки. Дата создания предназначена содержать дату и время, когда пользователь поставил сообщение в очередь, а не время, когда пользователь подключился к сети для отправки сообщения.)

**Returns:**
java.util.Date
### getDeleted() {#getDeleted--}
```
public final boolean getDeleted()
```


Получает значение, указывающее, содержит ли свойство Flags флаг Deleted.

Значение: Флаг deleted.

**Returns:**
boolean
### getDraft() {#getDraft--}
```
public final boolean getDraft()
```


Получает значение, указывающее, содержит ли свойство Flags флаг Draft.

Значение: Флаг draft.

**Returns:**
boolean
### getExtraParameters() {#getExtraParameters--}
```
public final System.Collections.Generic.IGenericDictionary<String,String> getExtraParameters()
```


Получает дополнительные параметры сообщения.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary<java.lang.String,java.lang.String>
### getFlagged() {#getFlagged--}
```
public final boolean getFlagged()
```


Получает значение, указывающее, содержит ли свойство Flags флаг Flagged.

Значение: Флаг flagged.

**Returns:**
boolean
### getFlags() {#getFlags--}
```
public final ImapMessageFlags getFlags()
```


Получает флаги сообщения.

Значение: флаги сообщения.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getFrom() {#getFrom--}
```
public final MailAddress getFrom()
```


Получает список авторов этого сообщения.

Значение: Список авторов этого сообщения.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getHeaders() {#getHeaders--}
```
public final HeaderCollection getHeaders()
```


Получает заголовки сообщения электронной почты.

Значение: Заголовки.

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection)
### getInternalDate() {#getInternalDate--}
```
public final Date getInternalDate()
```


Внутренняя дата и время сообщения на сервере. Это не дата и время из заголовка [RFC-2822], а дата и время, отражающие момент получения сообщения. - В случае сообщений, доставленных через [SMTP], ДОЛЖНО быть датой и временем окончательной доставки сообщения, как определено в [SMTP]. - В случае сообщений, доставленных командой IMAP4rev1 COPY, ДОЛЖНО быть внутренней датой и временем исходного сообщения. - В случае сообщений, доставленных командой IMAP4rev1 APPEND, ДОЛЖНО быть датой и временем, указанными в описании команды APPEND. - Во всех остальных случаях определяется реализацией.

**Returns:**
java.util.Date
### getListUnsubscribe() {#getListUnsubscribe--}
```
public final String getListUnsubscribe()
```


Поле List-Unsubscribe описывает команду (по возможности используя почту) для непосредственной отписки пользователя (удаления его из списка). Для получения более подробной информации см. https://tools.ietf.org/html/rfc2369

**Returns:**
java.lang.String
### getMessageId() {#getMessageId--}
```
public final String getMessageId()
```


Возвращает идентификатор сообщения.

Значение: Строка идентификатора сообщения.

**Returns:**
java.lang.String
### getModificationSequence() {#getModificationSequence--}
```
public final long getModificationSequence()
```


Получает последовательность модификаций этого сообщения. Подробнее: https://tools.ietf.org/html/rfc7162

**Returns:**
long
### getParentFolder() {#getParentFolder--}
```
public final String getParentFolder()
```


Получает родительскую папку сообщения

**Returns:**
java.lang.String
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


Возвращает свойства MAPI.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getRecent() {#getRecent--}
```
public final boolean getRecent()
```


Получает значение, указывающее, содержит ли свойство Flags флаг Recent.

Значение: Флаг recent.

**Returns:**
boolean
### getReplyTo() {#getReplyTo--}
```
public final MailAddressCollection getReplyTo()
```


Возвращает список адресов, которые должны получать ответы на это сообщение.

Значение: Список адресов.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


Возвращает отправителя этого сообщения.

Значение: Отправитель этого сообщения.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSequenceNumber() {#getSequenceNumber--}
```
public final int getSequenceNumber()
```


Получает номер последовательности сообщения.

Значение: номер последовательности.

**Returns:**
int
### getSize() {#getSize--}
```
public final long getSize()
```


Возвращает размер сообщения E-Mail.

Значение: Размер сообщения E-Mail.

**Returns:**
long
### getSubject() {#getSubject--}
```
public final String getSubject()
```


Возвращает тему сообщения E-Mail.

**Returns:**
java.lang.String
### getTo() {#getTo--}
```
public MailAddressCollection getTo()
```


Возвращает получателей сообщения E-Mail.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getUniqueId() {#getUniqueId--}
```
public final String getUniqueId()
```


Получает уникальный идентификатор сообщения.

Значение: Строка уникального идентификатора.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isRead() {#isRead--}
```
public final boolean isRead()
```


Получает значение, указывающее, содержит ли свойство Flags флаг Read.

Значение: Флаг read.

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

