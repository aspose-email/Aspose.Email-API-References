---
title: "MsgLoadOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Позволяет указывать дополнительные параметры при загрузке MailMessage из формата Msg."
type: docs
weight: 550
url: /ru/java/com.aspose.email/msgloadoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.LoadOptions](../../com.aspose.email/loadoptions)
```
public class MsgLoadOptions extends LoadOptions
```

Позволяет указывать дополнительные параметры при загрузке MailMessage из формата Msg.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MsgLoadOptions()](#MsgLoadOptions--) | Инициализирует новый экземпляр этого класса, который может использоваться для загрузки MailMessage из формата Msg. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDecodeSignedContent()](#getDecodeSignedContent--) | Получает или задает значение, указывающее, будет ли декодировано подписанное сообщение. |
| [getKeepOriginalEmailAddresses()](#getKeepOriginalEmailAddresses--) | Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты. |
| [getLeaveOpen()](#getLeaveOpen--) | Получает или задает значение, указывающее, оставлять ли базовый поток открытым после загрузки. |
| [getMessageFormat()](#getMessageFormat--) | Представляет формат почтового сообщения. Он может быть в формате eml, msg или mhtml. |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | Получает или задает предпочтительную кодировку для сообщения. |
| [getPreserveEmbeddedMessageFormat()](#getPreserveEmbeddedMessageFormat--) | Получает или задает значение, указывающее, необходимо ли сохранять формат вложенного сообщения при загрузке. |
| [getPreserveRtfContent()](#getPreserveRtfContent--) | Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage. |
| [getPreserveTnefAttachments()](#getPreserveTnefAttachments--) | Контролирует поведение загрузки вложений TNEF. |
| [getRemoveSignature()](#getRemoveSignature--) | Получает или задает значение, указывающее, будет ли подпись удалена при загрузке. |
| [getTimeout()](#getTimeout--) | Ограничивает время в миллисекундах форматирования сообщения при конвертации. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDecodeSignedContent(boolean value)](#setDecodeSignedContent-boolean-) | Получает или задает значение, указывающее, будет ли декодировано подписанное сообщение. |
| [setKeepOriginalEmailAddresses(boolean value)](#setKeepOriginalEmailAddresses-boolean-) | Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты. |
| [setLeaveOpen(boolean value)](#setLeaveOpen-boolean-) | Получает или задает значение, указывающее, оставлять ли базовый поток открытым после загрузки. |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | Получает или задает предпочтительную кодировку для сообщения. |
| [setPreserveEmbeddedMessageFormat(boolean value)](#setPreserveEmbeddedMessageFormat-boolean-) | Получает или задает значение, указывающее, необходимо ли сохранять формат вложенного сообщения при загрузке. |
| [setPreserveRtfContent(boolean value)](#setPreserveRtfContent-boolean-) | Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage. |
| [setPreserveTnefAttachments(boolean value)](#setPreserveTnefAttachments-boolean-) | Контролирует поведение загрузки вложений TNEF. |
| [setRemoveSignature(boolean value)](#setRemoveSignature-boolean-) | Получает или задает значение, указывающее, будет ли подпись удалена при загрузке. |
| [setTimeout(int value)](#setTimeout-int-) | Ограничивает время в миллисекундах форматирования сообщения при конвертации. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MsgLoadOptions() {#MsgLoadOptions--}
```
public MsgLoadOptions()
```


Инициализирует новый экземпляр этого класса, который может использоваться для загрузки MailMessage из формата Msg.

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
### getDecodeSignedContent() {#getDecodeSignedContent--}
```
public final boolean getDecodeSignedContent()
```


Получает или задает значение, указывающее, будет ли декодировано подписанное сообщение.

Значение:  true  если подписанное сообщение будет декодировано; иначе  false .

**Returns:**
boolean
### getKeepOriginalEmailAddresses() {#getKeepOriginalEmailAddresses--}
```
public final boolean getKeepOriginalEmailAddresses()
```


Получает или задает значение, указывающее, нужно ли сохранять оригинальный адрес электронной почты.

**Returns:**
boolean
### getLeaveOpen() {#getLeaveOpen--}
```
public final boolean getLeaveOpen()
```


Получает или задает значение, указывающее, оставлять ли базовый поток открытым после загрузки. Значение по умолчанию — false.

**Returns:**
boolean
### getMessageFormat() {#getMessageFormat--}
```
public final MessageFormat getMessageFormat()
```


Представляет формат почтового сообщения. Он может быть в формате eml, msg или mhtml. Значение по умолчанию — Eml.

**Returns:**
[MessageFormat](../../com.aspose.email/messageformat)
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


Получает или задает предпочтительную кодировку для сообщения. Принудительно задает предпочтительную кодировку для темы сообщения и тела. Значение по умолчанию — null.

**Returns:**
java.nio.charset.Charset
### getPreserveEmbeddedMessageFormat() {#getPreserveEmbeddedMessageFormat--}
```
public final boolean getPreserveEmbeddedMessageFormat()
```


Получает или задает значение, указывающее, необходимо ли сохранять формат вложенного сообщения при загрузке. По умолчанию значение — false.

--------------------

Как правило, вложенные сообщения имеют тот же формат (EML или MSG), что и исходное сообщение. По умолчанию при преобразовании из EML в MSG и наоборот вложенные сообщения также преобразуются в целевой формат. Установка свойства в true сохраняет оригинальный формат вложенных сообщений.

**Returns:**
boolean
### getPreserveRtfContent() {#getPreserveRtfContent--}
```
public final boolean getPreserveRtfContent()
```


Получает или задает значение, указывающее, нужно ли сохранять тело RTF в MailMessage.

**Returns:**
boolean
### getPreserveTnefAttachments() {#getPreserveTnefAttachments--}
```
public final boolean getPreserveTnefAttachments()
```


Контролирует поведение загрузки вложений TNEF. По умолчанию значение равно false.

--------------------

Если сообщение содержит вложение TNEF (winmail.dat), то это свойство определяет, будут ли файлы из TNEF декодированы и извлечены. Вложение winmail.dat остаётся без изменений, если значение свойства равно true.

**Returns:**
boolean
### getRemoveSignature() {#getRemoveSignature--}
```
public final boolean getRemoveSignature()
```


Получает или задает значение, указывающее, будет ли подпись удалена при загрузке.

Значение:  true  если будет удалена; иначе,  false .

**Returns:**
boolean
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


Ограничивает время в миллисекундах форматирования сообщения при конвертации. Значение по умолчанию — 3 сек.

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




### setDecodeSignedContent(boolean value) {#setDecodeSignedContent-boolean-}
```
public final void setDecodeSignedContent(boolean value)
```


Получает или задает значение, указывающее, будет ли декодировано подписанное сообщение.

Значение:  true  если подписанное сообщение будет декодировано; иначе  false .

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

### setLeaveOpen(boolean value) {#setLeaveOpen-boolean-}
```
public final void setLeaveOpen(boolean value)
```


Получает или задает значение, указывающее, оставлять ли базовый поток открытым после загрузки. Значение по умолчанию — false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


Получает или задает предпочтительную кодировку для сообщения. Принудительно задает предпочтительную кодировку для темы сообщения и тела. Значение по умолчанию — null.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setPreserveEmbeddedMessageFormat(boolean value) {#setPreserveEmbeddedMessageFormat-boolean-}
```
public final void setPreserveEmbeddedMessageFormat(boolean value)
```


Получает или задает значение, указывающее, необходимо ли сохранять формат вложенного сообщения при загрузке. По умолчанию значение — false.

--------------------

Как правило, вложенные сообщения имеют тот же формат (EML или MSG), что и исходное сообщение. По умолчанию при преобразовании из EML в MSG и наоборот вложенные сообщения также преобразуются в целевой формат. Установка свойства в true сохраняет оригинальный формат вложенных сообщений.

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

### setPreserveTnefAttachments(boolean value) {#setPreserveTnefAttachments-boolean-}
```
public final void setPreserveTnefAttachments(boolean value)
```


Контролирует поведение загрузки вложений TNEF. По умолчанию значение равно false.

--------------------

Если сообщение содержит вложение TNEF (winmail.dat), то это свойство определяет, будут ли файлы из TNEF декодированы и извлечены. Вложение winmail.dat остаётся без изменений, если значение свойства равно true.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setRemoveSignature(boolean value) {#setRemoveSignature-boolean-}
```
public final void setRemoveSignature(boolean value)
```


Получает или задает значение, указывающее, будет ли подпись удалена при загрузке.

Значение:  true  если будет удалена; иначе,  false .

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

