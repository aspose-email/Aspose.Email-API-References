---
title: "MailConversionOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Укажите дополнительные параметры при преобразовании из MapiMessage в MailMessage."
type: docs
weight: 384
url: /ru/java/com.aspose.email/mailconversionoptions/
---

**Inheritance:**
java.lang.Object
```
public class MailConversionOptions
```

Укажите дополнительные параметры при преобразовании из MapiMessage в MailMessage.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MailConversionOptions()](#MailConversionOptions--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getConvertAsTnef()](#getConvertAsTnef--) | Установите значение true, чтобы импортировать информацию MapiMessage в объект MailMessage с MapiMessage в качестве вложения TNEF. |
| [getKeepOriginalEmailAddresses()](#getKeepOriginalEmailAddresses--) | Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты. |
| [getPreserveEmbeddedMessageFormat()](#getPreserveEmbeddedMessageFormat--) | Получает или задает значение, указывающее, необходимо ли сохранять формат MSG вложенного сообщения при преобразовании в MailMessage. |
| [getPreserveRtfContent()](#getPreserveRtfContent--) | Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage. |
| [getTimeout()](#getTimeout--) | Ограничивает время в миллисекундах форматирования сообщения при конвертации. |
| [getTimeoutReachedHandler()](#getTimeoutReachedHandler--) | Вызывается, если истекло время ожидания при сохранении в MailMessage. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setConvertAsTnef(boolean value)](#setConvertAsTnef-boolean-) | Установите значение true, чтобы импортировать информацию MapiMessage в объект MailMessage с MapiMessage в качестве вложения TNEF. |
| [setKeepOriginalEmailAddresses(boolean value)](#setKeepOriginalEmailAddresses-boolean-) | Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты. |
| [setPreserveEmbeddedMessageFormat(boolean value)](#setPreserveEmbeddedMessageFormat-boolean-) | Получает или задает значение, указывающее, необходимо ли сохранять формат MSG вложенного сообщения при преобразовании в MailMessage. |
| [setPreserveRtfContent(boolean value)](#setPreserveRtfContent-boolean-) | Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage. |
| [setTimeout(int value)](#setTimeout-int-) | Ограничивает время в миллисекундах форматирования сообщения при конвертации. |
| [setTimeoutReachedHandler(TimeoutReachedHandler value)](#setTimeoutReachedHandler-com.aspose.email.TimeoutReachedHandler-) | Вызывается, если истекло время ожидания при сохранении в MailMessage. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MailConversionOptions() {#MailConversionOptions--}
```
public MailConversionOptions()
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
### getConvertAsTnef() {#getConvertAsTnef--}
```
public final boolean getConvertAsTnef()
```


Установите значение true, чтобы импортировать информацию MapiMessage в объект MailMessage с MapiMessage в качестве вложения TNEF.

**Returns:**
boolean
### getKeepOriginalEmailAddresses() {#getKeepOriginalEmailAddresses--}
```
public final boolean getKeepOriginalEmailAddresses()
```


Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты.

**Returns:**
boolean
### getPreserveEmbeddedMessageFormat() {#getPreserveEmbeddedMessageFormat--}
```
public final boolean getPreserveEmbeddedMessageFormat()
```


Получает или задает значение, указывающее, необходимо ли сохранять формат MSG вложенного сообщения при преобразовании в MailMessage. По умолчанию значение равно false.

--------------------

Как правило, вложенные сообщения имеют тот же формат (EML или MSG), что и исходное сообщение. По умолчанию при преобразовании из MSG в EML и наоборот вложенные сообщения также преобразуются в целевой формат. Установка свойства в значение true сохраняет оригинальный формат вложенных сообщений.

**Returns:**
boolean
### getPreserveRtfContent() {#getPreserveRtfContent--}
```
public final boolean getPreserveRtfContent()
```


Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage.

**Returns:**
boolean
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Ограничивает время в миллисекундах форматирования сообщения при конвертации. Значение по умолчанию — 3 сек.

**Returns:**
int
### getTimeoutReachedHandler() {#getTimeoutReachedHandler--}
```
public final TimeoutReachedHandler getTimeoutReachedHandler()
```


Вызывается, если истекло время ожидания при сохранении в MailMessage.

**Returns:**
[TimeoutReachedHandler](../../com.aspose.email/timeoutreachedhandler)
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




### setConvertAsTnef(boolean value) {#setConvertAsTnef-boolean-}
```
public final void setConvertAsTnef(boolean value)
```


Установите значение true, чтобы импортировать информацию MapiMessage в объект MailMessage с MapiMessage в качестве вложения TNEF.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setKeepOriginalEmailAddresses(boolean value) {#setKeepOriginalEmailAddresses-boolean-}
```
public final void setKeepOriginalEmailAddresses(boolean value)
```


Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setPreserveEmbeddedMessageFormat(boolean value) {#setPreserveEmbeddedMessageFormat-boolean-}
```
public final void setPreserveEmbeddedMessageFormat(boolean value)
```


Получает или задает значение, указывающее, необходимо ли сохранять формат MSG вложенного сообщения при преобразовании в MailMessage. По умолчанию значение равно false.

--------------------

Как правило, вложенные сообщения имеют тот же формат (EML или MSG), что и исходное сообщение. По умолчанию при преобразовании из MSG в EML и наоборот вложенные сообщения также преобразуются в целевой формат. Установка свойства в значение true сохраняет оригинальный формат вложенных сообщений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setPreserveRtfContent(boolean value) {#setPreserveRtfContent-boolean-}
```
public final void setPreserveRtfContent(boolean value)
```


Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


Ограничивает время в миллисекундах форматирования сообщения при конвертации. Значение по умолчанию — 3 сек.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setTimeoutReachedHandler(TimeoutReachedHandler value) {#setTimeoutReachedHandler-com.aspose.email.TimeoutReachedHandler-}
```
public final void setTimeoutReachedHandler(TimeoutReachedHandler value)
```


Вызывается, если истекло время ожидания при сохранении в MailMessage.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [TimeoutReachedHandler](../../com.aspose.email/timeoutreachedhandler) |  |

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

