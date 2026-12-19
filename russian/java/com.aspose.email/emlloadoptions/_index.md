---
title: "EmlLoadOptions"
second_title: "Aspose.Email for Java API Reference"
description: "Позволяет указать дополнительные параметры при загрузке MailMessage из формата Eml."
type: docs
weight: 172
url: /ru/java/com.aspose.email/emlloadoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.LoadOptions](../../com.aspose.email/loadoptions)
```
public class EmlLoadOptions extends LoadOptions
```

Позволяет указать дополнительные параметры при загрузке MailMessage из формата Eml.

--------------------

> The following example shows how to convert EML to MSG.
> 
> [Java]
> 
> ```
> // Initialize EmlLoadOptions
>  EmlLoadOptions emlLoadOptions = new EmlLoadOptions();
>  emlLoadOptions.setPreserveTnefAttachments(true);
>  emlLoadOptions.setPreserveEmbeddedMessageFormat(true);
> 
>  // Initialize MailMessage with EmlLoadOptions
>  try (MailMessage message = MailMessage.load("TestEml.eml", emlLoadOptions)) {
>  // Convert EML to MSG
>  message.save("output.msg", SaveOptions.getDefaultMsg());
>  }
> ```

--------------------
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [EmlLoadOptions()](#EmlLoadOptions--) | Инициализирует новый экземпляр этого класса, который может использоваться для загрузки MailMessage из формата Eml. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMessageFormat()](#getMessageFormat--) | Представляет формат почтового сообщения. Он может быть в формате eml, msg или mhtml. |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | Получает или задает предпочтительную кодировку для сообщения. |
| [getPreserveEmbeddedMessageFormat()](#getPreserveEmbeddedMessageFormat--) | Получает или задает значение, указывающее, необходимо ли сохранять формат вложенного сообщения при загрузке. |
| [getPreserveTnefAttachments()](#getPreserveTnefAttachments--) | Управляет поведением загрузки вложений TNEF. |
| [getRemoveSignature()](#getRemoveSignature--) | Получает или задает значение, указывающее, будет ли подпись удалена при загрузке. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | Получает или задает предпочтительную кодировку для сообщения. |
| [setPreserveEmbeddedMessageFormat(boolean value)](#setPreserveEmbeddedMessageFormat-boolean-) | Получает или задает значение, указывающее, необходимо ли сохранять формат вложенного сообщения при загрузке. |
| [setPreserveTnefAttachments(boolean value)](#setPreserveTnefAttachments-boolean-) | Управляет поведением загрузки вложений TNEF. |
| [setRemoveSignature(boolean value)](#setRemoveSignature-boolean-) | Получает или задает значение, указывающее, будет ли подпись удалена при загрузке. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EmlLoadOptions() {#EmlLoadOptions--}
```
public EmlLoadOptions()
```


Инициализирует новый экземпляр этого класса, который может использоваться для загрузки MailMessage из формата Eml.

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
### getPreserveTnefAttachments() {#getPreserveTnefAttachments--}
```
public final boolean getPreserveTnefAttachments()
```


Управляет поведением загрузки вложений TNEF. По умолчанию значение равно false.

--------------------

Если сообщение содержит вложение TNEF (winmail.dat) и имеет MIME‑тип application/ms-tnef, то это свойство определяет, будут ли файлы из TNEF декодированы и извлечены. Вложение winmail.dat остаётся без изменений, если значение свойства равно true.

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

### setPreserveTnefAttachments(boolean value) {#setPreserveTnefAttachments-boolean-}
```
public final void setPreserveTnefAttachments(boolean value)
```


Управляет поведением загрузки вложений TNEF. По умолчанию значение равно false.

--------------------

Если сообщение содержит вложение TNEF (winmail.dat) и имеет MIME‑тип application/ms-tnef, то это свойство определяет, будут ли файлы из TNEF декодированы и извлечены. Вложение winmail.dat остаётся без изменений, если значение свойства равно true.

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

