---
title: "AppendMessagesFromMessageObjectResult"
second_title: "Aspose.Email for Java API Reference"
description: "Содержит результат операции с сообщениями"
type: docs
weight: 29
url: /ru/java/com.aspose.email/appendmessagesfrommessageobjectresult/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AppendMessagesResult](../../com.aspose.email/appendmessagesresult)
```
public class AppendMessagesFromMessageObjectResult extends AppendMessagesResult
```

Содержит результат операции с сообщениями
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AppendMessagesFromMessageObjectResult()](#AppendMessagesFromMessageObjectResult--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFailed()](#getFailed--) | Получает почтовые сообщения, обработанные с ошибками |
| [getNotHandled()](#getNotHandled--) | Получает почтовые сообщения, которые не были обработаны |
| [getSucceeded()](#getSucceeded--) | Получает почтовые сообщения, успешно обработанные |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AppendMessagesFromMessageObjectResult() {#AppendMessagesFromMessageObjectResult--}
```
public AppendMessagesFromMessageObjectResult()
```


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
### getFailed() {#getFailed--}
```
public final Map<MailMessage,RuntimeException> getFailed()
```


Получает почтовые сообщения, обработанные с ошибками

**Returns:**
java.util.Map<com.aspose.email.MailMessage,java.lang.RuntimeException>
### getNotHandled() {#getNotHandled--}
```
public final List<MailMessage> getNotHandled()
```


Получает почтовые сообщения, которые не были обработаны

**Returns:**
java.util.List<com.aspose.email.MailMessage>
### getSucceeded() {#getSucceeded--}
```
public final Map<MailMessage,String> getSucceeded()
```


Получает почтовые сообщения, успешно обработанные

**Returns:**
java.util.Map<com.aspose.email.MailMessage,java.lang.String>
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

