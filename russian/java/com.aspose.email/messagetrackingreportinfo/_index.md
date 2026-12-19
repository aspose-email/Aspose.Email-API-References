---
title: "MessageTrackingReportInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет информацию о сообщении, найденном с помощью FindMessageTrackingReport."
type: docs
weight: 533
url: /ru/java/com.aspose.email/messagetrackingreportinfo/
---

**Inheritance:**
java.lang.Object
```
public final class MessageTrackingReportInfo
```

Представляет информацию о сообщении, найденном с помощью FindMessageTrackingReport.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMessageTrackingReportId()](#getMessageTrackingReportId--) | Получает значение, указывающее сообщение по его message-id, организацию, в которой сообщение было найдено, сервер, на котором сообщение было отправлено, и внутренний идентификатор, уникально определяющий сообщение. |
| [getPreviousHopServer()](#getPreviousHopServer--) | Получает имя предыдущего сервера, если доступно, который отправил сообщение. |
| [getRecipients()](#getRecipients--) | Получает адреса электронной почты получателей сообщения, которое было найдено. |
| [getSender()](#getSender--) | Получает адрес электронной почты отправителя сообщения, которое было найдено. |
| [getSubject()](#getSubject--) | Получает тему сообщения, которое было найдено. |
| [getSubmittedTime()](#getSubmittedTime--) | Получает время, когда сообщение поступило на сервер. |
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
### getMessageTrackingReportId() {#getMessageTrackingReportId--}
```
public final String getMessageTrackingReportId()
```


Получает значение, указывающее сообщение по его message-id, организацию, в которой сообщение было найдено, сервер, на котором сообщение было отправлено, и внутренний идентификатор, уникально определяющий сообщение.

**Returns:**
java.lang.String
### getPreviousHopServer() {#getPreviousHopServer--}
```
public final String getPreviousHopServer()
```


Получает имя предыдущего сервера, если доступно, который отправил сообщение.

**Returns:**
java.lang.String
### getRecipients() {#getRecipients--}
```
public final MailAddressCollection getRecipients()
```


Получает адреса электронной почты получателей сообщения, которое было найдено.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


Получает адрес электронной почты отправителя сообщения, которое было найдено.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSubject() {#getSubject--}
```
public final String getSubject()
```


Получает тему сообщения, которое было найдено.

**Returns:**
java.lang.String
### getSubmittedTime() {#getSubmittedTime--}
```
public final Date getSubmittedTime()
```


Получает время, когда сообщение поступило на сервер.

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

