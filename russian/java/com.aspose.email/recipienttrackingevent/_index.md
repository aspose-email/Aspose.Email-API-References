---
title: "RecipientTrackingEvent"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет детали конкретного события в отчете отслеживания."
type: docs
weight: 618
url: /ru/java/com.aspose.email/recipienttrackingevent/
---

**Inheritance:**
java.lang.Object
```
public final class RecipientTrackingEvent
```

Представляет детали конкретного события в отчете отслеживания.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBccRecipient()](#getBccRecipient--) | Возвращает значение, указывающее, был ли получатель указан как получатель скрытой копии (BCC). |
| [getClass()](#getClass--) |  |
| [getDate()](#getDate--) | Возвращает время, когда произошло событие. |
| [getDeliveryStatus()](#getDeliveryStatus--) | Возвращает статус сообщения. |
| [getEventData()](#getEventData--) | Возвращает данные, связанные с шагом обработки события. |
| [getEventDescription()](#getEventDescription--) | Возвращает шаг обработки события |
| [getHiddenRecipient()](#getHiddenRecipient--) | Возвращает значение, указывающее, был ли получатель добавлен политикой организации, которую следует скрывать от непривилегированных пользователей |
| [getInternalIdentifier()](#getInternalIdentifier--) | Возвращает целочисленное значение события. |
| [getRecipient()](#getRecipient--) | Возвращает получателя, для которого произошло событие. |
| [getServer()](#getServer--) | Возвращает физический сервер, где произошло событие. |
| [getUniquePathId()](#getUniquePathId--) | Возвращает строку, различающуюся для каждого пути. |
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
### getBccRecipient() {#getBccRecipient--}
```
public final boolean getBccRecipient()
```


Возвращает значение, указывающее, был ли получатель указан как получатель скрытой копии (BCC).

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDate() {#getDate--}
```
public final Date getDate()
```


Возвращает время, когда произошло событие.

**Returns:**
java.util.Date
### getDeliveryStatus() {#getDeliveryStatus--}
```
public final String getDeliveryStatus()
```


Возвращает статус сообщения.

**Returns:**
java.lang.String
### getEventData() {#getEventData--}
```
public final System.Collections.Specialized.StringCollection getEventData()
```


Возвращает данные, связанные с шагом обработки события.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getEventDescription() {#getEventDescription--}
```
public final String getEventDescription()
```


Возвращает шаг обработки события

**Returns:**
java.lang.String
### getHiddenRecipient() {#getHiddenRecipient--}
```
public final boolean getHiddenRecipient()
```


Возвращает значение, указывающее, был ли получатель добавлен политикой организации, которую следует скрывать от непривилегированных пользователей

**Returns:**
boolean
### getInternalIdentifier() {#getInternalIdentifier--}
```
public final int getInternalIdentifier()
```


Возвращает целочисленное значение события.

**Returns:**
int
### getRecipient() {#getRecipient--}
```
public final MailAddress getRecipient()
```


Возвращает получателя, для которого произошло событие.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getServer() {#getServer--}
```
public final String getServer()
```


Возвращает физический сервер, где произошло событие.

**Returns:**
java.lang.String
### getUniquePathId() {#getUniquePathId--}
```
public final String getUniquePathId()
```


Возвращает строку, различающуюся для каждого пути.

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

