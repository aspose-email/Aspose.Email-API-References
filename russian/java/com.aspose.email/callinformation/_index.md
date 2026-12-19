---
title: "CallInformation"
second_title: "Aspose.Email for Java API Reference"
description: "Информация о телефонном звонке"
type: docs
weight: 101
url: /ru/java/com.aspose.email/callinformation/
---

**Inheritance:**
java.lang.Object
```
public class CallInformation
```

Информация о телефонном звонке
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCallState()](#getCallState--) | Статусы телефонных звонков. |
| [getClass()](#getClass--) |  |
| [getFailureCause()](#getFailureCause--) | Причина сбоя соединения |
| [getSIPResponse()](#getSIPResponse--) | Ответ SIP |
| [getSIPResponseCode()](#getSIPResponseCode--) | Код ответа SIP Этот список подробно описывает все коды ответов SIP, определённые в RFC IETF и зарегистрированные в IANA по состоянию на 18 апреля 2013 г. |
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
### getCallState() {#getCallState--}
```
public final int getCallState()
```


Статусы телефонных звонков.

**Returns:**
int
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFailureCause() {#getFailureCause--}
```
public final int getFailureCause()
```


Причина сбоя соединения

**Returns:**
int
### getSIPResponse() {#getSIPResponse--}
```
public final String getSIPResponse()
```


Ответ SIP

**Returns:**
java.lang.String
### getSIPResponseCode() {#getSIPResponseCode--}
```
public final int getSIPResponseCode()
```


Код ответа SIP Этот список подробно описывает все коды ответов SIP, определённые в RFC IETF и зарегистрированные в IANA по состоянию на 18 апреля 2013 г. Он также включает коды ответов SIP, определённые в устаревших RFC SIP (в частности, RFC 2543), которые поэтому не зарегистрированы в IANA; они явно отмечены как таковые. 1xx\\u2014Provisional Responses 2xx\\u2014Successful Responses 3xx\\u2014Redirection Responses 4xx\\u2014Client Failure Responses 5xx\\u2014Server Failure Responses 6xx\\u2014Global Failure Responses

**Returns:**
int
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

