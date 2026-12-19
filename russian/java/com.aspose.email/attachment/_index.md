---
title: "Attachment"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет вложение электронной почты."
type: docs
weight: 66
url: /ru/java/com.aspose.email/attachment/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AttachmentBase](../../com.aspose.email/attachmentbase)

**All Implemented Interfaces:**
[com.aspose.email.IPreferredTextEncodingProvider](../../com.aspose.email/ipreferredtextencodingprovider), [com.aspose.email.IAttachment](../../com.aspose.email/iattachment)
```
public class Attachment extends AttachmentBase implements IPreferredTextEncodingProvider, IAttachment
```

Представляет вложение электронной почты.

--------------------

> The following example shows how to add and remove an Attachment from MailMessage.
> 
> [Java]
> 
> ```
> // Create an instance of MailMessage class
>  MailMessage eml = new MailMessage();
>  eml.setFrom(MailAddress.to_MailAddress("sender@sender.com"));
>  eml.setTo(MailAddressCollection.to_MailAddressCollection("receiver@gmail.com"));
> 
>  // Load an attachment
>  Attachment attachment = new Attachment("1.txt");
>  eml.getAttachments().addItem(attachment);
> 
>  // Remove attachment from your MailMessage
>  eml.getAttachments().removeItem(attachment);
> ```

--------------------
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [Attachment(String fileName)](#Attachment-java.lang.String-) | Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment). |
| [Attachment(String fileName, String mediaType)](#Attachment-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment). |
| [Attachment(String fileName, ContentType contentType)](#Attachment-java.lang.String-com.aspose.email.ContentType-) | Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment). |
| [Attachment(InputStream contentStream, String name)](#Attachment-java.io.InputStream-java.lang.String-) | Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment). |
| [Attachment(InputStream contentStream, String name, String mediaType)](#Attachment-java.io.InputStream-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment). |
| [Attachment(InputStream contentStream, ContentType contentType)](#Attachment-java.io.InputStream-com.aspose.email.ContentType-) | Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment). |
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [createAttachmentFromString(String content, ContentType contentType)](#createAttachmentFromString-java.lang.String-com.aspose.email.ContentType-) | Создает вложение из строки. |
| [createAttachmentFromString(String content, String name)](#createAttachmentFromString-java.lang.String-java.lang.String-) | Создает вложение из строки. |
| [createAttachmentFromString(String content, String name, Charset contentEncoding, String mediaType)](#createAttachmentFromString-java.lang.String-java.lang.String-java.nio.charset.Charset-java.lang.String-) | Создает вложение из строки. |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getContentDisposition()](#getContentDisposition--) | Получает заголовок Content-Disposition |
| [getContentId()](#getContentId--) | Получает или задаёт content id. |
| [getContentStream()](#getContentStream--) | Получает или задаёт поток содержимого. |
| [getContentType()](#getContentType--) | Получает или задаёт тип содержимого. |
| [getHeaders()](#getHeaders--) | Получает коллекцию заголовков вложения. |
| [getName()](#getName--) | Получает или задает имя вложения |
| [getNameEncoding()](#getNameEncoding--) | Получает или задает кодировку имени вложения. |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | Получает или задает предпочтительную текстовую кодировку. |
| [getTransferEncoding()](#getTransferEncoding--) | Получает или задаёт кодировку передачи. |
| [hashCode()](#hashCode--) |  |
| [isEmbeddedMessage()](#isEmbeddedMessage--) | Получает значение, указывающее, является ли вложение встроенным сообщением. |
| [isTnef()](#isTnef--) | Получает значение, указывающее, является ли вложение сообщением в формате TNEF. |
| [isUri()](#isUri--) | Получает значение, указывающее, является ли вложение URI‑вложением. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Сохраняет указанный поток. |
| [save(String fileName)](#save-java.lang.String-) | Сохраняет указанное имя файла. |
| [setContentId(String value)](#setContentId-java.lang.String-) | Получает или задаёт content id. |
| [setContentStream(InputStream value)](#setContentStream-java.io.InputStream-) | Получает или задаёт поток содержимого. |
| [setContentType(ContentType value)](#setContentType-com.aspose.email.ContentType-) | Получает или задаёт тип содержимого. |
| [setName(String value)](#setName-java.lang.String-) | Получает или задает имя вложения |
| [setNameEncoding(Charset value)](#setNameEncoding-java.nio.charset.Charset-) | Получает или задает кодировку имени вложения. |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | Получает или задает предпочтительную текстовую кодировку. |
| [setTransferEncoding(int value)](#setTransferEncoding-int-) | Получает или задаёт кодировку передачи. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Attachment(String fileName) {#Attachment-java.lang.String-}
```
public Attachment(String fileName)
```


Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |

### Attachment(String fileName, String mediaType) {#Attachment-java.lang.String-java.lang.String-}
```
public Attachment(String fileName, String mediaType)
```


Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |
| mediaType | java.lang.String | Тип имени медиа‑типа. |

### Attachment(String fileName, ContentType contentType) {#Attachment-java.lang.String-com.aspose.email.ContentType-}
```
public Attachment(String fileName, ContentType contentType)
```


Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |
| contentType | [ContentType](../../com.aspose.email/contenttype) | Тип содержимого ([AttachmentBase.getContentType](../../com.aspose.email/attachmentbase\#getContentType)/[AttachmentBase.setContentType(ContentType)](../../com.aspose.email/attachmentbase\#setContentType-ContentType-)). |

### Attachment(InputStream contentStream, String name) {#Attachment-java.io.InputStream-java.lang.String-}
```
public Attachment(InputStream contentStream, String name)
```


Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contentStream | java.io.InputStream | Поток содержимого вложения. |
| имя | java.lang.String | Имя вложения. |

### Attachment(InputStream contentStream, String name, String mediaType) {#Attachment-java.io.InputStream-java.lang.String-java.lang.String-}
```
public Attachment(InputStream contentStream, String name, String mediaType)
```


Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contentStream | java.io.InputStream | Поток содержимого вложения. |
| имя | java.lang.String | Имя вложения. |
| mediaType | java.lang.String | Имя медиа‑типа. |

### Attachment(InputStream contentStream, ContentType contentType) {#Attachment-java.io.InputStream-com.aspose.email.ContentType-}
```
public Attachment(InputStream contentStream, ContentType contentType)
```


Инициализирует новый экземпляр класса [Attachment](../../com.aspose.email/attachment).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contentStream | java.io.InputStream | Поток содержимого вложения. |
| contentType | [ContentType](../../com.aspose.email/contenttype) | Тип содержимого ([AttachmentBase.getContentType](../../com.aspose.email/attachmentbase\#getContentType)/[AttachmentBase.setContentType(ContentType)](../../com.aspose.email/attachmentbase\#setContentType-ContentType-)). |

### close() {#close--}
```
public void close()
```




### createAttachmentFromString(String content, ContentType contentType) {#createAttachmentFromString-java.lang.String-com.aspose.email.ContentType-}
```
public static Attachment createAttachmentFromString(String content, ContentType contentType)
```


Создает вложение из строки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| content | java.lang.String | Строка, представляющая содержимое вложения. |
| contentType | [ContentType](../../com.aspose.email/contenttype) | Тип содержимого ([AttachmentBase.getContentType](../../com.aspose.email/attachmentbase\#getContentType)/[AttachmentBase.setContentType(ContentType)](../../com.aspose.email/attachmentbase\#setContentType-ContentType-)). |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - Returns created attachment
### createAttachmentFromString(String content, String name) {#createAttachmentFromString-java.lang.String-java.lang.String-}
```
public static Attachment createAttachmentFromString(String content, String name)
```


Создает вложение из строки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| content | java.lang.String | Строка, представляющая содержимое вложения. |
| имя | java.lang.String | Имя вложения. |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - Returns created attachment
### createAttachmentFromString(String content, String name, Charset contentEncoding, String mediaType) {#createAttachmentFromString-java.lang.String-java.lang.String-java.nio.charset.Charset-java.lang.String-}
```
public static Attachment createAttachmentFromString(String content, String name, Charset contentEncoding, String mediaType)
```


Создает вложение из строки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| content | java.lang.String | Строка, представляющая содержимое вложения. |
| имя | java.lang.String | Имя вложения. |
| contentEncoding | java.nio.charset.Charset | Кодировка содержимого. |
| mediaType | java.lang.String | Имя медиа‑типа |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - Returns created attachment
### dispose() {#dispose--}
```
public final void dispose()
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
### getContentDisposition() {#getContentDisposition--}
```
public final ContentDisposition getContentDisposition()
```


Получает заголовок Content-Disposition

**Returns:**
[ContentDisposition](../../com.aspose.email/contentdisposition)
### getContentId() {#getContentId--}
```
public final String getContentId()
```


Получает или задаёт content id.

Значение: Идентификатор содержимого.

**Returns:**
java.lang.String
### getContentStream() {#getContentStream--}
```
public final InputStream getContentStream()
```


Получает или задаёт поток содержимого.

Значение: Поток содержимого.

**Returns:**
java.io.InputStream
### getContentType() {#getContentType--}
```
public final ContentType getContentType()
```


Получает или задаёт тип содержимого.

Значение: Тип содержимого.

**Returns:**
[ContentType](../../com.aspose.email/contenttype)
### getHeaders() {#getHeaders--}
```
public HeaderCollection getHeaders()
```


Получает коллекцию заголовков вложения.

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection)
### getName() {#getName--}
```
public final String getName()
```


Получает или задает имя вложения

**Returns:**
java.lang.String
### getNameEncoding() {#getNameEncoding--}
```
public final Charset getNameEncoding()
```


Получает или задает кодировку имени вложения.

**Returns:**
java.nio.charset.Charset
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


Получает или задает предпочтительную текстовую кодировку.

**Returns:**
java.nio.charset.Charset
### getTransferEncoding() {#getTransferEncoding--}
```
public final int getTransferEncoding()
```


Получает или задаёт кодировку передачи.

Значение: Кодировка передачи.

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isEmbeddedMessage() {#isEmbeddedMessage--}
```
public final boolean isEmbeddedMessage()
```


Получает значение, указывающее, является ли вложение встроенным сообщением.

**Returns:**
boolean
### isTnef() {#isTnef--}
```
public final boolean isTnef()
```


Получает значение, указывающее, является ли вложение сообщением в формате TNEF.

**Returns:**
boolean
### isUri() {#isUri--}
```
public final boolean isUri()
```


Получает значение, указывающее, является ли вложение URI‑вложением.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Сохраняет указанный поток.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток. |

### save(String fileName) {#save-java.lang.String-}
```
public void save(String fileName)
```


Сохраняет указанное имя файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |

### setContentId(String value) {#setContentId-java.lang.String-}
```
public final void setContentId(String value)
```


Получает или задаёт content id.

Значение: Идентификатор содержимого.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setContentStream(InputStream value) {#setContentStream-java.io.InputStream-}
```
public final void setContentStream(InputStream value)
```


Получает или задаёт поток содержимого.

Значение: Поток содержимого.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.io.InputStream |  |

### setContentType(ContentType value) {#setContentType-com.aspose.email.ContentType-}
```
public final void setContentType(ContentType value)
```


Получает или задаёт тип содержимого.

Значение: Тип содержимого.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ContentType](../../com.aspose.email/contenttype) |  |

### setName(String value) {#setName-java.lang.String-}
```
public final void setName(String value)
```


Получает или задает имя вложения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setNameEncoding(Charset value) {#setNameEncoding-java.nio.charset.Charset-}
```
public final void setNameEncoding(Charset value)
```


Получает или задает кодировку имени вложения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


Получает или задает предпочтительную текстовую кодировку.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setTransferEncoding(int value) {#setTransferEncoding-int-}
```
public final void setTransferEncoding(int value)
```


Получает или задаёт кодировку передачи.

Значение: Кодировка передачи.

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

