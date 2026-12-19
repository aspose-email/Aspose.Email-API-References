---
title: "MailgunClient"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет клиент Mailgun"
type: docs
weight: 399
url: /ru/java/com.aspose.email/mailgunclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.IDeliveryServiceClient](../../com.aspose.email/ideliveryserviceclient)
```
public class MailgunClient implements IDeliveryServiceClient
```

Представляет клиент Mailgun
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MailgunClient(String domainName, String apiKey)](#MailgunClient-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [MailgunClient](../../com.aspose.email/mailgunclient) |
| [MailgunClient(String domainName, String apiKey, int mailGunRegion)](#MailgunClient-java.lang.String-java.lang.String-int-) | Инициализирует новый экземпляр класса [MailgunClient](../../com.aspose.email/mailgunclient) |
## Методы

| Метод | Описание |
| --- | --- |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | Отправляет письмо синхронно |
| [send(MailMessage message, List<String> tags, CancellationToken token)](#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-) | Отправляет письмо синхронно |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MailgunClient(String domainName, String apiKey) {#MailgunClient-java.lang.String-java.lang.String-}
```
public MailgunClient(String domainName, String apiKey)
```


Инициализирует новый экземпляр класса [MailgunClient](../../com.aspose.email/mailgunclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| domainName | java.lang.String |  |
| apiKey | java.lang.String |  |

### MailgunClient(String domainName, String apiKey, int mailGunRegion) {#MailgunClient-java.lang.String-java.lang.String-int-}
```
public MailgunClient(String domainName, String apiKey, int mailGunRegion)
```


Инициализирует новый экземпляр класса [MailgunClient](../../com.aspose.email/mailgunclient)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| domainName | java.lang.String |  |
| apiKey | java.lang.String |  |
| mailGunRegion | int |  |

### dispose() {#dispose--}
```
public void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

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




### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public final DeliveryServiceResponse send(MailMessage message)
```


Отправляет письмо синхронно

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage, представляющий электронное сообщение. |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
### send(MailMessage message, List<String> tags, CancellationToken token) {#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-}
```
public final DeliveryServiceResponse send(MailMessage message, List<String> tags, CancellationToken token)
```


Отправляет письмо синхронно

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage, представляющий электронное сообщение. |
| tags | java.util.List<java.lang.String> |  |
| token | com.aspose.email.CancellationToken |  |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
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

