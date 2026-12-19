---
title: "MessageTrackingReport"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет информацию, включаемую в отчёт."
type: docs
weight: 532
url: /ru/java/com.aspose.email/messagetrackingreport/
---

**Inheritance:**
java.lang.Object
```
public final class MessageTrackingReport
```

Представляет информацию, включаемую в отчёт.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOriginalRecipients()](#getOriginalRecipients--) | Получает адреса электронной почты получателей сообщения. |
| [getRecipientTrackingEvents()](#getRecipientTrackingEvents--) | Получает тип событий для отчета. |
| [getSender()](#getSender--) | Получает адрес электронной почты отправителя сообщения. |
| [getSubject()](#getSubject--) | Получает тему сообщения. |
| [getSubmitTime()](#getSubmitTime--) | Получает время, когда сообщение было отправлено на сервер. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getOriginalRecipients() {#getOriginalRecipients--}
```
public final MailAddressCollection getOriginalRecipients()
```


Получает адреса электронной почты получателей сообщения.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getRecipientTrackingEvents() {#getRecipientTrackingEvents--}
```
public final RecipientTrackingEvent[] getRecipientTrackingEvents()
```


Получает тип событий для отчета.

**Returns:**
com.aspose.email.RecipientTrackingEvent[]
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


Получает адрес электронной почты отправителя сообщения.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSubject() {#getSubject--}
```
public final String getSubject()
```


Получает тему сообщения.

**Returns:**
java.lang.String
### getSubmitTime() {#getSubmitTime--}
```
public final Date getSubmitTime()
```


Получает время, когда сообщение было отправлено на сервер.

**Returns:**
java.util.Date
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

