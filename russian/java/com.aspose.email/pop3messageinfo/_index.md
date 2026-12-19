---
title: "Pop3MessageInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Pop3MessageInfo представляет информацию о электронном письме, полученную с сервера POP3."
type: docs
weight: 602
url: /ru/java/com.aspose.email/pop3messageinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MessageInfoBase](../../com.aspose.email/messageinfobase)
```
public final class Pop3MessageInfo extends MessageInfoBase
```

Pop3MessageInfo представляет информацию о электронном письме, полученную с сервера POP3.
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | Выполняет задачи, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBcc()](#getBcc--) | Получает скрытую копию (Bcc) сообщения электронной почты. |
| [getCC()](#getCC--) | Получает копию (Cc) сообщения электронной почты. |
| [getClass()](#getClass--) |  |
| [getDate()](#getDate--) | Дата создания указывает дату и время, когда создатель сообщения указал, что сообщение завершено и готово к передаче в систему доставки почты. |
| [getFrom()](#getFrom--) | Получает список авторов этого сообщения. |
| [getHeaders()](#getHeaders--) | Получает заголовки сообщения электронной почты. |
| [getListUnsubscribe()](#getListUnsubscribe--) | Поле List-Unsubscribe описывает команду (по возможности используя почту) для непосредственной отписки пользователя (удаления его из списка). |
| [getMessageId()](#getMessageId--) | Возвращает идентификатор сообщения. |
| [getProperties()](#getProperties--) | Возвращает свойства MAPI. |
| [getReplyTo()](#getReplyTo--) | Возвращает список адресов, которые должны получать ответы на это сообщение. |
| [getSender()](#getSender--) | Возвращает отправителя этого сообщения. |
| [getSequenceNumber()](#getSequenceNumber--) | Получает номер последовательности сообщения E-Mail. |
| [getSize()](#getSize--) | Возвращает размер сообщения E-Mail. |
| [getSubject()](#getSubject--) | Возвращает тему сообщения E-Mail. |
| [getTo()](#getTo--) | Возвращает получателей сообщения E-Mail. |
| [getUniqueId()](#getUniqueId--) | Получает уникальный идентификатор сообщения электронной почты. |
| [hashCode()](#hashCode--) |  |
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
### getDate() {#getDate--}
```
public Date getDate()
```


Дата создания указывает дату и время, когда создатель сообщения обозначил, что сообщение завершено и готово к входу в систему доставки почты. Например, это может быть момент, когда пользователь нажимает кнопку \"send\" или \"submit\" в приложении. В любом случае, она специально не предназначена для передачи времени фактической транспортировки сообщения, а отражает время, когда человек или иной создатель поместил сообщение в окончательную форму, готовую к транспортировке. (Например, пользователь портативного компьютера, не подключённый к сети, может поставить сообщение в очередь для доставки. Дата создания предназначена содержать дату и время, когда пользователь поставил сообщение в очередь, а не время, когда пользователь подключился к сети для отправки сообщения.)

**Returns:**
java.util.Date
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
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


Возвращает свойства MAPI.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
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


Получает номер последовательности сообщения E-Mail.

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


Получает уникальный идентификатор сообщения электронной почты.

Значение: уникальный идентификатор.

**Returns:**
java.lang.String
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

