---
title: "FindMessageTrackingReportOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет параметры операции FindMessageTrackingReport."
type: docs
weight: 254
url: /ru/java/com.aspose.email/findmessagetrackingreportoptions/
---

**Inheritance:**
java.lang.Object
```
public final class FindMessageTrackingReportOptions
```

Представляет параметры операции FindMessageTrackingReport.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FindMessageTrackingReportOptions(String scope, String domain)](#FindMessageTrackingReportOptions-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [FindMessageTrackingReportOptions](../../com.aspose.email/findmessagetrackingreportoptions) |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDiagnosticsLevel()](#getDiagnosticsLevel--) | Получает или задает уровень диагностики, определяющий, насколько подробным должен быть отчет трассировки. |
| [getDomain()](#getDomain--) | Получает или задает домен для поиска. |
| [getEndDateTime()](#getEndDateTime--) | Получает или задает период времени поиска, указывающий, что сообщение было отправлено до этого значения. |
| [getFederatedDeliveryMailbox()](#getFederatedDeliveryMailbox--) | Получает или задает почтовый ящик, в который было отправлено кросс‑премисное сообщение. |
| [getMessageId()](#getMessageId--) | Получает или задает идентификацию сообщения для поиска. |
| [getRecipient()](#getRecipient--) | Получает или задает адреса электронной почты получателей сообщения. |
| [getScope()](#getScope--) | Получает или задает область поиска (непустая строка). |
| [getSender()](#getSender--) | Получает или задает адрес электронной почты отправителя сообщения. |
| [getStartDateTime()](#getStartDateTime--) | Получает или задает период времени поиска, указывающий, что сообщение было отправлено после этого значения. |
| [getSubject()](#getSubject--) | Получает или задает фильтр темы для поиска. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDiagnosticsLevel(String value)](#setDiagnosticsLevel-java.lang.String-) | Получает или задает уровень диагностики, определяющий, насколько подробным должен быть отчет трассировки. |
| [setDomain(String value)](#setDomain-java.lang.String-) | Получает или задает домен для поиска. |
| [setEndDateTime(Date value)](#setEndDateTime-java.util.Date-) | Получает или задает период времени поиска, указывающий, что сообщение было отправлено до этого значения. |
| [setFederatedDeliveryMailbox(MailAddress value)](#setFederatedDeliveryMailbox-com.aspose.email.MailAddress-) | Получает или задает почтовый ящик, в который было отправлено кросс‑премисное сообщение. |
| [setMessageId(String value)](#setMessageId-java.lang.String-) | Получает или задает идентификацию сообщения для поиска. |
| [setRecipient(MailAddress value)](#setRecipient-com.aspose.email.MailAddress-) | Получает или задает адреса электронной почты получателей сообщения. |
| [setScope(String value)](#setScope-java.lang.String-) | Получает или задает область поиска (непустая строка). |
| [setSender(MailAddress value)](#setSender-com.aspose.email.MailAddress-) | Получает или задает адрес электронной почты отправителя сообщения. |
| [setStartDateTime(Date value)](#setStartDateTime-java.util.Date-) | Получает или задает период времени поиска, указывающий, что сообщение было отправлено после этого значения. |
| [setSubject(String value)](#setSubject-java.lang.String-) | Получает или задает фильтр темы для поиска. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FindMessageTrackingReportOptions(String scope, String domain) {#FindMessageTrackingReportOptions-java.lang.String-java.lang.String-}
```
public FindMessageTrackingReportOptions(String scope, String domain)
```


Инициализирует новый экземпляр класса [FindMessageTrackingReportOptions](../../com.aspose.email/findmessagetrackingreportoptions)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| область | java.lang.String | Указывает, где выполнять поиск. |
| домен | java.lang.String | Указан домен для поиска. |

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
### getDiagnosticsLevel() {#getDiagnosticsLevel--}
```
public final String getDiagnosticsLevel()
```


Получает или задает уровень диагностики, определяющий, насколько подробным должен быть отчет трассировки.

**Returns:**
java.lang.String
### getDomain() {#getDomain--}
```
public final String getDomain()
```


Получает или задает домен для поиска.

**Returns:**
java.lang.String
### getEndDateTime() {#getEndDateTime--}
```
public final Date getEndDateTime()
```


Получает или задает период времени поиска, указывающий, что сообщение было отправлено до этого значения.

**Returns:**
java.util.Date
### getFederatedDeliveryMailbox() {#getFederatedDeliveryMailbox--}
```
public final MailAddress getFederatedDeliveryMailbox()
```


Получает или задает почтовый ящик, в который было отправлено кросс‑премисное сообщение.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getMessageId() {#getMessageId--}
```
public final String getMessageId()
```


Получает или задает идентификацию сообщения для поиска.

**Returns:**
java.lang.String
### getRecipient() {#getRecipient--}
```
public final MailAddress getRecipient()
```


Получает или задает адреса электронной почты получателей сообщения.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getScope() {#getScope--}
```
public final String getScope()
```


Получает или задает область поиска (непустая строка).

**Returns:**
java.lang.String
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


Получает или задает адрес электронной почты отправителя сообщения.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getStartDateTime() {#getStartDateTime--}
```
public final Date getStartDateTime()
```


Получает или задает период времени поиска, указывающий, что сообщение было отправлено после этого значения.

**Returns:**
java.util.Date
### getSubject() {#getSubject--}
```
public final String getSubject()
```


Получает или задает фильтр темы для поиска.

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




### setDiagnosticsLevel(String value) {#setDiagnosticsLevel-java.lang.String-}
```
public final void setDiagnosticsLevel(String value)
```


Получает или задает уровень диагностики, определяющий, насколько подробным должен быть отчет трассировки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDomain(String value) {#setDomain-java.lang.String-}
```
public final void setDomain(String value)
```


Получает или задает домен для поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setEndDateTime(Date value) {#setEndDateTime-java.util.Date-}
```
public final void setEndDateTime(Date value)
```


Получает или задает период времени поиска, указывающий, что сообщение было отправлено до этого значения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setFederatedDeliveryMailbox(MailAddress value) {#setFederatedDeliveryMailbox-com.aspose.email.MailAddress-}
```
public final void setFederatedDeliveryMailbox(MailAddress value)
```


Получает или задает почтовый ящик, в который было отправлено кросс‑премисное сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setMessageId(String value) {#setMessageId-java.lang.String-}
```
public final void setMessageId(String value)
```


Получает или задает идентификацию сообщения для поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setRecipient(MailAddress value) {#setRecipient-com.aspose.email.MailAddress-}
```
public final void setRecipient(MailAddress value)
```


Получает или задает адреса электронной почты получателей сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setScope(String value) {#setScope-java.lang.String-}
```
public final void setScope(String value)
```


Получает или задает область поиска (непустая строка).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSender(MailAddress value) {#setSender-com.aspose.email.MailAddress-}
```
public final void setSender(MailAddress value)
```


Получает или задает адрес электронной почты отправителя сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setStartDateTime(Date value) {#setStartDateTime-java.util.Date-}
```
public final void setStartDateTime(Date value)
```


Получает или задает период времени поиска, указывающий, что сообщение было отправлено после этого значения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public final void setSubject(String value)
```


Получает или задает фильтр темы для поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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

