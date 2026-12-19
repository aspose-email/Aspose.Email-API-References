---
title: "MailMessage"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет электронное письмо."
type: docs
weight: 386
url: /ru/java/com.aspose.email/mailmessage/
---

**Inheritance:**
java.lang.Object, com.aspose.email.IPreferredTextEncodingProviderInternal

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable, [com.aspose.email.IPreferredTextEncodingProvider](../../com.aspose.email/ipreferredtextencodingprovider), [com.aspose.email.IMessage](../../com.aspose.email/imessage), com.aspose.ms.System.Collections.Generic.IGenericEnumerable
```
public class MailMessage extends IPreferredTextEncodingProviderInternal implements System.IDisposable, Closeable, IPreferredTextEncodingProvider, IMessage, System.Collections.Generic.IGenericEnumerable<MailMessage>
```

Представляет электронное сообщение. Позволяет получать доступ к свойствам сообщения, например, теме, телу, отправителю и адресам получателей и т.д. Также его можно отправлять и доставлять с помощью поддерживаемых почтовых протоколов.

--------------------

> The following example shows how to create a new Email Message and save with SaveOptions.
> 
> [Java]
> 
> ```
> MailMessage message = new MailMessage();
>  // Set subject of the message, Html body and sender information
>  message.setSubject("New message created by Aspose.Email for .NET");
>  message.setHtmlBody("<b>This line is in bold.</b> <br/> <br/>" +
>      "<font color=blue>This line is in blue color</font>");
>  message.setFrom(new MailAddress("from@domain.com", "Sender Name", false));
> 
>  // Add TO recipients and Add CC recipients
>  message.getTo().addMailAddress(new MailAddress("to1@domain.com", "Recipient 1", false));
>  message.getTo().addMailAddress(new MailAddress("to2@domain.com", "Recipient 2", false));
>  message.getCC().addMailAddress(new MailAddress("cc1@domain.com", "Recipient 3", false));
>  message.getCC().addMailAddress(new MailAddress("cc2@domain.com", "Recipient 4", false));
> 
>  // Save message to EML, EMLX, MSG and MHTML formats
>  message.save("CreateNewMailMessage_out.eml", SaveOptions.getDefaultEml());
>  message.save("CreateNewMailMessage_out.emlx",
>  SaveOptions.createSaveOptions(MailMessageSaveType.getEmlxFormat()));
>  message.save("CreateNewMailMessage_out.msg", SaveOptions.getDefaultMsgUnicode());
>  message.save("CreateNewMailMessage_out.mhtml", SaveOptions.getDefaultMhtml());
> ```
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MailMessage(String from, String to)](#MailMessage-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage). |
| [MailMessage()](#MailMessage--) | Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage). |
| [MailMessage(String from, String to, String subject, String body)](#MailMessage-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage). |
| [MailMessage(MailAddress from, MailAddress to)](#MailMessage-com.aspose.email.MailAddress-com.aspose.email.MailAddress-) | Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage). |
## Методы

| Метод | Описание |
| --- | --- |
| [addAlternateView(AlternateView view)](#addAlternateView-com.aspose.email.AlternateView-) | Добавить альтернативный просмотр к сообщению |
| [addAttachment(Attachment attachment)](#addAttachment-com.aspose.email.Attachment-) | Добавить вложение к сообщению |
| [attachDetachedSignature(SmimeKey key)](#attachDetachedSignature-com.aspose.email.SmimeKey-) | Создаёт подписанное сообщение. |
| [attachSignature(byte[] certificateRawData, String certificatePassword)](#attachSignature-byte---java.lang.String-) | Создаёт подписанное сообщение. |
| [attachSignature(byte[] certificateRawData, String certificatePassword, boolean detached)](#attachSignature-byte---java.lang.String-boolean-) | Создаёт подписанное сообщение. |
| [attachSignature(SmimeKey key)](#attachSignature-com.aspose.email.SmimeKey-) | Создаёт подписанное сообщение. |
| [attachSignature(SmimeKey key, boolean detached)](#attachSignature-com.aspose.email.SmimeKey-boolean-) | Создаёт подписанное сообщение. |
| [checkBounced()](#checkBounced--) | Проверяет, может ли это сообщение рассматриваться как сообщение‑отскок. |
| [checkSignature()](#checkSignature--) | Проверка подписи существующего MailMessage. |
| [checkSignature(InputStream stream)](#checkSignature-java.io.InputStream-) | Проверяет подпись указанного сообщения в формате eml. |
| [checkSignature(String fileName)](#checkSignature-java.lang.String-) | Проверяет подпись указанного файла eml. |
| [checkSignatureCert()](#checkSignatureCert--) | Проверка подписи существующего MailMessage. |
| [close()](#close--) |  |
| [createReadReceipt(String from, String bodyText)](#createReadReceipt-java.lang.String-java.lang.String-) | Создаёт уведомление о прочтении. |
| [dKIMSign(PrivateKey rsa, DKIMSignatureInfo signatureInfo)](#dKIMSign-java.security.PrivateKey-com.aspose.email.DKIMSignatureInfo-) | Подписывает это сообщение с использованием подписи DKIM (DomainKeys Identified Mail). |
| [decrypt()](#decrypt--) | Расшифровывает это сообщение |
| [decrypt(byte[] certificateRawData, String certificatePassword)](#decrypt-byte---java.lang.String-) | Расшифровывает это сообщение |
| [decrypt(SmimeKey key)](#decrypt-com.aspose.email.SmimeKey-) | Расшифровывает это сообщение |
| [deepClone()](#deepClone--) | Клонирует этот экземпляр |
| [dispose()](#dispose--) | Освобождает все ресурсы, используемые MailMessage |
| [encrypt(byte[] certificateRawData, String certificatePassword)](#encrypt-byte---java.lang.String-) | Шифрует это сообщение. |
| [encrypt(SmimeKey key)](#encrypt-com.aspose.email.SmimeKey-) | Шифрует это сообщение. |
| [equals(Object obj)](#equals-java.lang.Object-) | Определяет, равен ли указанный Object текущему Object. |
| [getAlternateViewContent(String mediaType)](#getAlternateViewContent-java.lang.String-) | Получает содержимое в виде строки из указанного AlternateView. |
| [getAlternateViews()](#getAlternateViews--) | Получает коллекцию альтернативных представлений сообщения |
| [getAttachments()](#getAttachments--) | Получает коллекцию вложений сообщения |
| [getBcc()](#getBcc--) | Получает или задаёт коллекцию адресов, содержащую получателей BCC сообщения |
| [getBody()](#getBody--) | Получает или задаёт текстовое представление тела сообщения. |
| [getBodyEncoding()](#getBodyEncoding--) | Получает или задаёт кодировку тела |
| [getBodyType()](#getBodyType--) | Получает тип тела. |
| [getCC()](#getCC--) | Получает или задаёт коллекцию адресов, содержащую получателей CC |
| [getCc()](#getCc--) | Получает получателей CC |
| [getClass()](#getClass--) |  |
| [getDate()](#getDate--) | Получает или задаёт дату сообщения. Указывает дату и время, когда создатель сообщения указал, что сообщение завершено и готово к входу в систему доставки почты. |
| [getDeliveryNotificationOptions()](#getDeliveryNotificationOptions--) | Получает или задаёт уведомления о доставке |
| [getEpilogue()](#getEpilogue--) | Получает или задаёт текст эпилога. |
| [getFrom()](#getFrom--) | Получает или задает адрес отправителя |
| [getHeaders()](#getHeaders--) | Получает коллекцию заголовков сообщения |
| [getHtmlBody()](#getHtmlBody--) | Получает или задает HTML‑тело |
| [getHtmlBodyText(boolean showUrl)](#getHtmlBodyText-boolean-) | Получает HTML‑тело сообщения в виде обычного текста. |
| [getHtmlBodyText(HyperlinkRenderingCallback hyperlinkRenderingCallback)](#getHtmlBodyText-com.aspose.email.HyperlinkRenderingCallback-) | Получает htmlbody сообщения в виде обычного текста. |
| [getItemId()](#getItemId--) | Представляет идентификационную информацию о сообщении в почтовом ящике. |
| [getLinkedResources()](#getLinkedResources--) | Получает коллекцию связанных ресурсов сообщения |
| [getLocalDate()](#getLocalDate--) | Получает локальную дату сообщения |
| [getMessageId()](#getMessageId--) | Получает или задает идентификатор сообщения |
| [getOriginalIsTnef()](#getOriginalIsTnef--) | Получает значение, указывающее, находится ли оригинальное сообщение EML в формате TNEF. |
| [getPreamble()](#getPreamble--) | Получает или задает текст преамбулы. |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | Получает или задает предпочтительную кодировку для всех текстовых свойств |
| [getPriority()](#getPriority--) | Получает или задает приоритет сообщения |
| [getReadReceiptTo()](#getReadReceiptTo--) | Получает или задает адрес уведомления о прочтении. |
| [getReplyToList()](#getReplyToList--) | Получает или задает список адресов для ответа в почтовом сообщении |
| [getReversePath()](#getReversePath--) | Получает или задает адрес ReversePath |
| [getSender()](#getSender--) | Получает или задает адрес отправителя |
| [getSensitivity()](#getSensitivity--) | Получает или задает чувствительность сообщения |
| [getSubject()](#getSubject--) | Получает или задает строку темы |
| [getSubjectEncoding()](#getSubjectEncoding--) | Получает или задает кодировку темы |
| [getTimeZoneOffset()](#getTimeZoneOffset--) | Получает или задает смещение координированного всемирного времени (UTC) для дат сообщений. |
| [getTo()](#getTo--) | Получает или задает коллекцию адресов, содержащую получателей сообщения |
| [getXMailer()](#getXMailer--) | Получает или задает X-Mailer — программное обеспечение, создавшее электронное сообщение |
| [hashCode()](#hashCode--) | Возвращает хеш‑код объекта |
| [importMessage(InputStream stream)](#importMessage-java.io.InputStream-) | Импортирует сообщение из потока |
| [isBodyHtml()](#isBodyHtml--) | Получает или задает значение, указывающее, находится ли тело сообщения в формате HTML |
| [isBodyHtml(boolean value)](#isBodyHtml-boolean-) | Получает или задает значение, указывающее, находится ли тело сообщения в формате HTML |
| [isDraft()](#isDraft--) | Получает или задает значение, указывающее, было ли сообщение отправлено. |
| [isDraft(boolean value)](#isDraft-boolean-) | Получает или задает значение, указывающее, было ли сообщение отправлено. |
| [isEncrypted()](#isEncrypted--) | Получает значение, указывающее, зашифровано ли сообщение. |
| [isLocalDate()](#isLocalDate--) | Определяет, является ли дата локальной датой |
| [isReadOnly()](#isReadOnly--) | Получает значение, указывающее, является ли сообщение только для чтения |
| [isSigned()](#isSigned--) | Получает значение, указывающее, подписано ли сообщение. |
| [iterator()](#iterator--) | Возвращает перечислитель, который проходит по коллекции. |
| [load(InputStream stream)](#load-java.io.InputStream-) | Загрузить сообщение из потока |
| [load(InputStream stream, LoadOptions options)](#load-java.io.InputStream-com.aspose.email.LoadOptions-) | Загрузить сообщение из потока с дополнительными параметрами. |
| [load(String fileName)](#load-java.lang.String-) | Загрузить сообщение из файла |
| [load(String fileName, LoadOptions options)](#load-java.lang.String-com.aspose.email.LoadOptions-) | Загрузить сообщение из файла с дополнительными параметрами. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [recomposeTnefContent()](#recomposeTnefContent--) | Создаёт содержимое TNEF. |
| [removeSignature()](#removeSignature--) | Удалить подпись |
|  | [resetBoundaryTemplate(String boundaryTemplate)](#resetBoundaryTemplate-java.lang.String-) | Устанавливает шаблон границы для сообщения. |
Устанавливает номер границы в 0.
Значение по умолчанию — null. |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | Сохранить сообщение как поток |
| [save(OutputStream stream, SaveOptions options)](#save-java.io.OutputStream-com.aspose.email.SaveOptions-) | Сохранить сообщение как поток с дополнительными параметрами. |
| [save(String fileName)](#save-java.lang.String-) | Сохранить сообщение как файл |
| [save(String fileName, SaveOptions options)](#save-java.lang.String-com.aspose.email.SaveOptions-) | Сохранить сообщение как файл с дополнительными параметрами. |
| [setBcc(MailAddressCollection value)](#setBcc-com.aspose.email.MailAddressCollection-) | Получает или задаёт коллекцию адресов, содержащую получателей BCC сообщения |
| [setBody(String value)](#setBody-java.lang.String-) | Получает или задаёт текстовое представление тела сообщения. |
| [setBodyEncoding(Charset value)](#setBodyEncoding-java.nio.charset.Charset-) | Получает или задаёт кодировку тела |
| [setCC(MailAddressCollection value)](#setCC-com.aspose.email.MailAddressCollection-) | Получает или задаёт коллекцию адресов, содержащую получателей CC |
| [setDate(Date value)](#setDate-java.util.Date-) | Получает или задает дату сообщения |
| [setDeliveryNotificationOptions(int value)](#setDeliveryNotificationOptions-int-) | Получает или задаёт уведомления о доставке |
| [setEpilogue(String value)](#setEpilogue-java.lang.String-) | Получает или задаёт текст эпилога. |
| [setFrom(IMailAddress value)](#setFrom-com.aspose.email.IMailAddress-) | Устанавливает адрес отправителя |
| [setFrom(MailAddress value)](#setFrom-com.aspose.email.MailAddress-) | Получает или задает адрес отправителя |
| [setHtmlBody(String value)](#setHtmlBody-java.lang.String-) | Получает или задает HTML‑тело |
| [setHtmlBody(String value, boolean detectEncoding)](#setHtmlBody-java.lang.String-boolean-) | Устанавливает HTML‑тело. |
| [setMessageId(String value)](#setMessageId-java.lang.String-) | Получает или задает идентификатор сообщения |
| [setPreamble(String value)](#setPreamble-java.lang.String-) | Получает или задает текст преамбулы. |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | Получает или задает предпочтительную кодировку для всех текстовых свойств |
| [setPriority(MailPriority value)](#setPriority-com.aspose.email.MailPriority-) | Получает или задает приоритет сообщения |
| [setReadReceiptTo(MailAddressCollection value)](#setReadReceiptTo-com.aspose.email.MailAddressCollection-) | Получает или задает адрес уведомления о прочтении. |
| [setReplyToList(MailAddressCollection value)](#setReplyToList-com.aspose.email.MailAddressCollection-) | Получает или задает список адресов для ответа в почтовом сообщении |
| [setReversePath(MailAddress value)](#setReversePath-com.aspose.email.MailAddress-) | Получает или задает адрес ReversePath |
| [setSender(MailAddress value)](#setSender-com.aspose.email.MailAddress-) | Получает или задает адрес отправителя |
| [setSensitivity(MailSensitivity value)](#setSensitivity-com.aspose.email.MailSensitivity-) | Получает или задает чувствительность сообщения |
| [setSubject(String value)](#setSubject-java.lang.String-) | Получает или задает строку темы |
| [setSubjectEncoding(Charset value)](#setSubjectEncoding-java.nio.charset.Charset-) | Получает или задает кодировку темы |
| [setTimeZoneOffset(double value)](#setTimeZoneOffset-double-) | Получает или задает смещение координированного всемирного времени (UTC) для дат сообщений. |
| [setTo(MailAddressCollection value)](#setTo-com.aspose.email.MailAddressCollection-) | Получает или задает коллекцию адресов, содержащую получателей сообщения |
| [setXMailer(String value)](#setXMailer-java.lang.String-) | Получает или задает X-Mailer — программное обеспечение, создавшее электронное сообщение |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [validateMessage(InputStream stream)](#validateMessage-java.io.InputStream-) | Проверить сообщение eml на соответствие спецификации MIME. |
| [validateMessage(String fileName)](#validateMessage-java.lang.String-) | Проверить сообщение eml на соответствие спецификации MIME. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MailMessage(String from, String to) {#MailMessage-java.lang.String-java.lang.String-}
```
public MailMessage(String from, String to)
```


Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Адрес отправителя |
| к | java.lang.String | Адрес получателя |

### MailMessage() {#MailMessage--}
```
public MailMessage()
```


Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage).

### MailMessage(String from, String to, String subject, String body) {#MailMessage-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public MailMessage(String from, String to, String subject, String body)
```


Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Адрес отправителя |
| к | java.lang.String | Адрес получателя |
| тема | java.lang.String | Тема сообщения |
| тело | java.lang.String | Текст сообщения |

### MailMessage(MailAddress from, MailAddress to) {#MailMessage-com.aspose.email.MailAddress-com.aspose.email.MailAddress-}
```
public MailMessage(MailAddress from, MailAddress to)
```


Инициализирует новый экземпляр класса [MailMessage](../../com.aspose.email/mailmessage).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | [MailAddress](../../com.aspose.email/mailaddress) | Адрес отправителя |
| to | [MailAddress](../../com.aspose.email/mailaddress) | Адрес получателя |

### addAlternateView(AlternateView view) {#addAlternateView-com.aspose.email.AlternateView-}
```
public void addAlternateView(AlternateView view)
```


Добавить альтернативный просмотр к сообщению

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| view | [AlternateView](../../com.aspose.email/alternateview) | Альтернативный вид для добавления |

### addAttachment(Attachment attachment) {#addAttachment-com.aspose.email.Attachment-}
```
public void addAttachment(Attachment attachment)
```


Добавить вложение к сообщению

--------------------

> The following example shows how to add Attachments to MailMessage.
> 
> [Java]
> 
> ```
> // Create an instance of MailMessage class
>  MailMessage eml = new MailMessage();
>  eml.setFrom(MailAddress.to_MailAddress("sender@from.com"));
>  eml.setTo(MailAddressCollection.to_MailAddressCollection("receiver@to.com"));
>  eml.setSubject("This is message");
>  eml.setBody("This is body");
> 
>  // Load an attachment
>  Attachment attachment = new Attachment("1.txt");
> 
>  // Add Multiple Attachment in instance of MailMessage class and Save message to disk
>  eml.getAttachments().addItem(attachment);
> 
>  eml.addAttachment(new Attachment("1.jpg"));
>  eml.addAttachment(new Attachment("1.doc"));
>  eml.addAttachment(new Attachment("1.rar"));
>  eml.addAttachment(new Attachment("1.pdf"));
>  eml.save("AddAttachments.eml");
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| attachment | [Attachment](../../com.aspose.email/attachment) | Вложение для добавления |

### attachDetachedSignature(SmimeKey key) {#attachDetachedSignature-com.aspose.email.SmimeKey-}
```
public MailMessage attachDetachedSignature(SmimeKey key)
```


Создаёт подписанное сообщение. Создаёт копию указанного MailMessage только для чтения и добавляет к ней цифровую подпись.

--------------------

> The following example shows how to attach a Certificate with AttachSignature Method.
> 
> [Java]
> 
> ```
> ```
> 
>  MailMessage msg = new MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE",
>      "body:Test Body of signed message by AE");
>  MailMessage signed = msg.attachDetachedSignature(key);
>  // load PFX file
>  SmimeKey key = SmimeKey.loadPFX(pfxPath, "key".toCharArray());
>  // load SmimeKey from private key string
>  SmimeKey key = SmimeKey.loadPrivateKey(keyPath);
>  // create SmimeKey from private key and X509 certificates
>  SmimeKey key = new SmimeKey(privateKey, x509Certificate1, x509Certificate2);
>  
> ```
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| key | [SmimeKey](../../com.aspose.email/smimekey) | SmimeKey с закрытым ключом. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The signed MailMessage.
### attachSignature(byte[] certificateRawData, String certificatePassword) {#attachSignature-byte---java.lang.String-}
```
public MailMessage attachSignature(byte[] certificateRawData, String certificatePassword)
```


Создаёт подписанное сообщение. Создаёт копию указанного MailMessage только для чтения и добавляет к ней цифровую подпись.

--------------------

> The following example shows how to attach a Certificate with AttachSignature Method.
> 
> [Java]
> 
> ```
> MailMessage msg = new MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE",
>      "body:Test Body of signed message by AE");
>  MailMessage signed = msg.attachSignature(certData, true);
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| certificateRawData | byte[] | X.509 сертификат. |
| certificatePassword | java.lang.String | Пароль, необходимый для доступа к данным X.509 сертификата |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The signed MailMessage.
### attachSignature(byte[] certificateRawData, String certificatePassword, boolean detached) {#attachSignature-byte---java.lang.String-boolean-}
```
public MailMessage attachSignature(byte[] certificateRawData, String certificatePassword, boolean detached)
```


Создаёт подписанное сообщение. Создаёт копию указанного MailMessage только для чтения и добавляет к ней цифровую подпись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| certificateRawData | byte[] | X.509 сертификат. |
| certificatePassword | java.lang.String | Пароль, необходимый для доступа к данным X.509 сертификата |
| detached | boolean | .Если detached равно true, подпись является detached.Если detached равно false (по умолчанию), подпись не является detached. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The signed MailMessage.
### attachSignature(SmimeKey key) {#attachSignature-com.aspose.email.SmimeKey-}
```
public MailMessage attachSignature(SmimeKey key)
```


Создаёт подписанное сообщение. Создаёт копию указанного MailMessage только для чтения и добавляет к ней цифровую подпись.

--------------------

> The following example shows how to attach a Certificate with AttachSignature Method.
> 
> [Java]
> 
> ```
> ```
> 
>  MailMessage msg = new MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE",
>      "body:Test Body of signed message by AE");
>  MailMessage signed = msg.attachSignature(key);
>  // load PFX file
>  SmimeKey key = SmimeKey.loadPFX(pfxPath, "key".toCharArray());
>  // load SmimeKey from private key string
>  SmimeKey key = SmimeKey.loadPrivateKey(keyPath);
>  // create SmimeKey from private key and X509 certificates
>  SmimeKey key = new SmimeKey(privateKey, x509Certificate1, x509Certificate2);
>  
> ```
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| key | [SmimeKey](../../com.aspose.email/smimekey) | SmimeKey с закрытым ключом. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The signed MailMessage.
### attachSignature(SmimeKey key, boolean detached) {#attachSignature-com.aspose.email.SmimeKey-boolean-}
```
public MailMessage attachSignature(SmimeKey key, boolean detached)
```


Создаёт подписанное сообщение. Создаёт копию указанного MailMessage только для чтения и добавляет к ней цифровую подпись.

--------------------

> The following example shows how to attach a Certificate with AttachSignature Method.
> 
> [Java]
> 
> ```
> ```
> 
>  MailMessage msg = new MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE",
>      "body:Test Body of signed message by AE");
>  // create signed mail with detached signature
>  MailMessage signedDetached = msg.attachSignature(key, true);
>  // create signed mail with attached signature
>  MailMessage signedAttached = msg.attachSignature(key, false);
>  // load PFX file
>  SmimeKey key = SmimeKey.loadPFX(pfxPath, "key".toCharArray());
>  // load SmimeKey from private key string
>  SmimeKey key = SmimeKey.loadPrivateKey(keyPath);
>  // create SmimeKey from private key and X509 certificates
>  SmimeKey key = new SmimeKey(privateKey, x509Certificate1, x509Certificate2);
>  
> ```
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| key | [SmimeKey](../../com.aspose.email/smimekey) | SmimeKey с закрытым ключом. |
| detached | boolean | .Если detached равно true, подпись является detached. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The signed MailMessage.
### checkBounced() {#checkBounced--}
```
public BounceResult checkBounced()
```


Проверяет, может ли это сообщение рассматриваться как сообщение‑отскок.

**Returns:**
[BounceResult](../../com.aspose.email/bounceresult) - Result of checking[BounceResult](../../com.aspose.email/bounceresult).
### checkSignature() {#checkSignature--}
```
public String[] checkSignature()
```


Проверка подписи существующего MailMessage.

**Returns:**
java.lang.String[] - сертификаты подписантов X.509
### checkSignature(InputStream stream) {#checkSignature-java.io.InputStream-}
```
public static boolean checkSignature(InputStream stream)
```


Проверяет подпись указанного сообщения в формате eml.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток, содержащий сообщение в формате eml. |

**Returns:**
boolean -  True  если подпись действительна; иначе,  false .
### checkSignature(String fileName) {#checkSignature-java.lang.String-}
```
public static boolean checkSignature(String fileName)
```


Проверяет подпись указанного файла eml.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла (eml). |

**Returns:**
boolean -  True  если подпись действительна; иначе,  false .
### checkSignatureCert() {#checkSignatureCert--}
```
public List<X509Certificate> checkSignatureCert()
```


Проверка подписи существующего MailMessage.

**Returns:**
java.util.List<java.security.cert.X509Certificate> - сертификаты подписантов X.509
### close() {#close--}
```
public void close()
```




### createReadReceipt(String from, String bodyText) {#createReadReceipt-java.lang.String-java.lang.String-}
```
public final MailMessage createReadReceipt(String from, String bodyText)
```


Создаёт уведомление о прочтении.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | java.lang.String | Строка, представляющая адрес отправителя. |
| bodyText | java.lang.String | Текст тела сообщения. Текст тела сообщения по умолчанию будет применён, если этот параметр равен null или пустой. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - A newly created [MailMessage](../../com.aspose.email/mailmessage) that represents the read receipt.
### dKIMSign(PrivateKey rsa, DKIMSignatureInfo signatureInfo) {#dKIMSign-java.security.PrivateKey-com.aspose.email.DKIMSignatureInfo-}
```
public MailMessage dKIMSign(PrivateKey rsa, DKIMSignatureInfo signatureInfo)
```


Подписывает это сообщение с использованием подписи DKIM (DomainKeys Identified Mail).

--------------------

> The following example shows how to sign Emails with DKIM.
> 
> [Java]
> 
> ```
> String privateKeyFile = "key2.pem";
> 
>  RSACryptoServiceProvider rsa = PemReader.getPrivateKey(privateKeyFile);
>  DKIMSignatureInfo signInfo = new DKIMSignatureInfo("test", "some_email.com");
>  signInfo.getHeaders().addItem("From");
> 
>  signInfo.getHeaders().addItem("Subject");
> 
>  MailMessage mailMessage = new MailMessage("useremail@gmail.com", "test@gmail.com")
>  mailMessage.setSubject("Signed DKIM message text body");
>  mailMessage.setBody("This is a text body signed DKIM message");
> 
>  MailMessage signedMsg = mailMessage.dKIMSign(rsa, signInfo);
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rsa | java.security.PrivateKey | Класс RSA, содержащий закрытый ключ, используемый для подписи. |
| signatureInfo | [DKIMSignatureInfo](../../com.aspose.email/dkimsignatureinfo) | Информация о подписи DKIM. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - 
### decrypt() {#decrypt--}
```
public MailMessage decrypt()
```


Расшифровывает это сообщение

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Decrypted E-mail message
### decrypt(byte[] certificateRawData, String certificatePassword) {#decrypt-byte---java.lang.String-}
```
public MailMessage decrypt(byte[] certificateRawData, String certificatePassword)
```


Расшифровывает это сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| certificateRawData | byte[] | X509 сертификат для расшифровки сообщения |
| certificatePassword | java.lang.String | Пароль, необходимый для доступа к данным X.509 сертификата |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - E-mail message
### decrypt(SmimeKey key) {#decrypt-com.aspose.email.SmimeKey-}
```
public MailMessage decrypt(SmimeKey key)
```


Расшифровывает это сообщение

--------------------

> The following example shows how to encrypt messages.
> 
> [Java]
> 
> ```
> ```
> 
>  // Create a message
>  MailMessage eml = new MailMessage();
>  eml.setFrom(MailAddress.to_MailAddress("atneostthaecrcount@gmail.com"));
>  eml.setTo(MailAddressCollection.to_MailAddressCollection("atneostthaecrcount@gmail.com"));
>  eml.setSubject("Test subject");
>  eml.setBody("Test Body");
> 
>  // load PFX file
>  SmimeKey key = SmimeKey.loadPFX(pfxPath, "key".toCharArray());
>  // load SmimeKey from private key string
>  SmimeKey key = SmimeKey.loadPrivateKey(keyPath);
>  // create SmimeKey from private key and X509 certificates
>  SmimeKey key = new SmimeKey(privateKey, x509Certificate1, x509Certificate2);
> 
>  // Decrypt the message
>  MailMessage eml = eml.decrypt(key);
>  System.out.println(encryptedEml.isEncrypted() ? "It's encrypted" : "It's NOT encrypted");
>  
> ```
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| key | [SmimeKey](../../com.aspose.email/smimekey) | SmimeKey с закрытым ключом |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Decrypted E-mail message
### deepClone() {#deepClone--}
```
public MailMessage deepClone()
```


Клонирует этот экземпляр

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - MailMessage that is a copy of the current instance
### dispose() {#dispose--}
```
public final void dispose()
```


Освобождает все ресурсы, используемые MailMessage

### encrypt(byte[] certificateRawData, String certificatePassword) {#encrypt-byte---java.lang.String-}
```
public MailMessage encrypt(byte[] certificateRawData, String certificatePassword)
```


Шифрует это сообщение.

--------------------

> The following example shows how to encrypt messages.
> 
> [Java]
> 
> ```
> ```
> 
>  // Create a message
>  MailMessage eml = new MailMessage();
>  eml.setFrom(MailAddress.to_MailAddress("atneostthaecrcount@gmail.com"));
>  eml.setTo(MailAddressCollection.to_MailAddressCollection("atneostthaecrcount@gmail.com"));
>  eml.setSubject("Test subject");
>  eml.setBody("Test Body");
> 
>  // Encrypt the message
>  MailMessage encryptedEml = eml.encrypt(certData, certPass);
>  System.out.println(encryptedEml.isEncrypted() ? "It's encrypted" : "It's NOT encrypted");
>  
> ```
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| certificateRawData | byte[] | X509 сертификат для шифрования сообщения. |
| certificatePassword | java.lang.String | Пароль для X509 сертификата. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Encrypted email message.
### encrypt(SmimeKey key) {#encrypt-com.aspose.email.SmimeKey-}
```
public MailMessage encrypt(SmimeKey key)
```


Шифрует это сообщение.

--------------------

> The following example shows how to encrypt messages.
> 
> [Java]
> 
> ```
> ```
> 
>  // Create a message
>  MailMessage eml = new MailMessage();
>  eml.setFrom(MailAddress.to_MailAddress("atneostthaecrcount@gmail.com"));
>  eml.setTo(MailAddressCollection.to_MailAddressCollection("atneostthaecrcount@gmail.com"));
>  eml.setSubject("Test subject");
>  eml.setBody("Test Body");
> 
>  // load PFX file
>  SmimeKey key = SmimeKey.loadPFX(pfxPath, "key".toCharArray());
>  // load SmimeKey from certificate string
>  SmimeKey key = SmimeKey.loadCertificate(crtPath);
>  // create SmimeKey from private key and X509 certificates
>  SmimeKey key = new SmimeKey(privateKey, x509Certificate1, x509Certificate2);
> 
>  // Encrypt the message
>  MailMessage encryptedEml = eml.encrypt(key);
>  System.out.println(encryptedEml.isEncrypted() ? "It's encrypted" : "It's NOT encrypted");
>  
> ```
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| key | [SmimeKey](../../com.aspose.email/smimekey) | SmimeKey с публичным сертификатом. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Encrypted email message.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Определяет, равен ли указанный Object текущему Object.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект Object для сравнения с текущим Object. |

**Returns:**
boolean - Возвращает логическое значение, указывающее, равен ли переданный объект obj этому.
### getAlternateViewContent(String mediaType) {#getAlternateViewContent-java.lang.String-}
```
public final String getAlternateViewContent(String mediaType)
```


Получает содержимое в виде строки из указанного AlternateView.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mediaType | java.lang.String | MediaType необходимого AlternateView. |

**Returns:**
java.lang.String -
### getAlternateViews() {#getAlternateViews--}
```
public AlternateViewCollection getAlternateViews()
```


Получает коллекцию альтернативных представлений сообщения

**Returns:**
[AlternateViewCollection](../../com.aspose.email/alternateviewcollection)
### getAttachments() {#getAttachments--}
```
public AttachmentCollection getAttachments()
```


Получает коллекцию вложений сообщения

**Returns:**
[AttachmentCollection](../../com.aspose.email/attachmentcollection)
### getBcc() {#getBcc--}
```
public MailAddressCollection getBcc()
```


Получает или задаёт коллекцию адресов, содержащую получателей BCC сообщения

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getBody() {#getBody--}
```
public String getBody()
```


Получает или задает простое текстовое представление тела сообщения. Если в сообщении присутствует часть text/plain, свойство возвращает её текстовые данные. В противном случае свойство возвращает текстовое содержимое свойства HtmlBody без HTML-разметки.

**Returns:**
java.lang.String
### getBodyEncoding() {#getBodyEncoding--}
```
public Charset getBodyEncoding()
```


Получает или задаёт кодировку тела

**Returns:**
java.nio.charset.Charset
### getBodyType() {#getBodyType--}
```
public final int getBodyType()
```


Получает тип тела.

**Returns:**
int
### getCC() {#getCC--}
```
public MailAddressCollection getCC()
```


Получает или задаёт коллекцию адресов, содержащую получателей CC

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getCc() {#getCc--}
```
public final System.Collections.Generic.IGenericCollection<MailAddress> getCc()
```


Получает получателей CC

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericCollection<com.aspose.email.MailAddress>
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDate() {#getDate--}
```
public Date getDate()
```


Получает или задаёт дату сообщения. Указывает дату и время, когда создатель сообщения указал, что сообщение завершено и готово к входу в систему доставки почты.

**Returns:**
java.util.Date
### getDeliveryNotificationOptions() {#getDeliveryNotificationOptions--}
```
public int getDeliveryNotificationOptions()
```


Получает или задаёт уведомления о доставке

**Returns:**
int
### getEpilogue() {#getEpilogue--}
```
public final String getEpilogue()
```


Получает или задает текст эпилога. Он находится после последней границы.

Значение: строковое значение, представляющее эпилог.

**Returns:**
java.lang.String
### getFrom() {#getFrom--}
```
public MailAddress getFrom()
```


Получает или задает адрес отправителя

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getHeaders() {#getHeaders--}
```
public HeaderCollection getHeaders()
```


Получает коллекцию заголовков сообщения

**Returns:**
[HeaderCollection](../../com.aspose.email/headercollection)
### getHtmlBody() {#getHtmlBody--}
```
public String getHtmlBody()
```


Получает или задает HTML‑тело

**Returns:**
java.lang.String
### getHtmlBodyText(boolean showUrl) {#getHtmlBodyText-boolean-}
```
public String getHtmlBodyText(boolean showUrl)
```


Получает html‑тело сообщения в виде простого текста. Этот метод разбирает свойство HtmlBody и возвращает простое текстовое содержимое, игнорируя HTML‑разметку.

В следующем примере показано, как получить HTML‑тело электронного сообщения\ufffds в виде простого текста.

--------------------

> The following example shows how to detect File Formats of Email Message.
> 
> [Java]
> 
> ```
> MailMessage eml = MailMessage.load("HtmlWithUrlSample.eml");
>  String bodyWithUrl = eml.getHtmlBodyText(true);// body will contain URL
>  String bodyWithoutUrl = eml.getHtmlBodyText(false);// body will not contain URL
> 
>  System.out.println("Body with URL: " + bodyWithUrl);
>  System.out.println("Body without URL: " + bodyWithoutUrl);
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| showUrl | boolean | Определяет необходимость отображения URL в тексте. |

**Returns:**
java.lang.String
### getHtmlBodyText(HyperlinkRenderingCallback hyperlinkRenderingCallback) {#getHtmlBodyText-com.aspose.email.HyperlinkRenderingCallback-}
```
public String getHtmlBodyText(HyperlinkRenderingCallback hyperlinkRenderingCallback)
```


Получает htmlbody сообщения в виде обычного текста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| hyperlinkRenderingCallback | [HyperlinkRenderingCallback](../../com.aspose.email/hyperlinkrenderingcallback) | Ссылка на пользовательский метод обработки отображения гиперссылки. |

**Returns:**
java.lang.String — результирующая строка пользовательской обработки отображения гиперссылки.
### getItemId() {#getItemId--}
```
public MailboxInfo getItemId()
```


Представляет идентификационную информацию о сообщении в почтовом ящике.

**Returns:**
[MailboxInfo](../../com.aspose.email/mailboxinfo)
### getLinkedResources() {#getLinkedResources--}
```
public LinkedResourceCollection getLinkedResources()
```


Получает коллекцию связанных ресурсов сообщения

**Returns:**
[LinkedResourceCollection](../../com.aspose.email/linkedresourcecollection)
### getLocalDate() {#getLocalDate--}
```
public Date getLocalDate()
```


Получает локальную дату сообщения

**Returns:**
java.util.Date — локальная дата сообщения
### getMessageId() {#getMessageId--}
```
public String getMessageId()
```


Получает или задает идентификатор сообщения

**Returns:**
java.lang.String
### getOriginalIsTnef() {#getOriginalIsTnef--}
```
public boolean getOriginalIsTnef()
```


Получает значение, указывающее, находится ли оригинальное сообщение EML в формате TNEF.

**Returns:**
boolean
### getPreamble() {#getPreamble--}
```
public final String getPreamble()
```


Получает или задает текст преамбулы. Он находится перед первой границей и обычно содержит пояснительную заметку для читателей, не поддерживающих MIME.

Значение: строковое значение, представляющее преамбулу.

**Returns:**
java.lang.String
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


Получает или задает предпочтительную кодировку для всех текстовых свойств

**Returns:**
java.nio.charset.Charset
### getPriority() {#getPriority--}
```
public MailPriority getPriority()
```


Получает или задает приоритет сообщения

**Returns:**
[MailPriority](../../com.aspose.email/mailpriority)
### getReadReceiptTo() {#getReadReceiptTo--}
```
public final MailAddressCollection getReadReceiptTo()
```


Получает или задает адрес уведомления о прочтении.

Значение: [MailAddressCollection](../../com.aspose.email/mailaddresscollection), который представляет

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getReplyToList() {#getReplyToList--}
```
public MailAddressCollection getReplyToList()
```


Получает или задает список адресов для ответа в почтовом сообщении

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getReversePath() {#getReversePath--}
```
public MailAddress getReversePath()
```


Получает или задает адрес ReversePath

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSender() {#getSender--}
```
public MailAddress getSender()
```


Получает или задает адрес отправителя

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getSensitivity() {#getSensitivity--}
```
public MailSensitivity getSensitivity()
```


Получает или задает чувствительность сообщения

**Returns:**
[MailSensitivity](../../com.aspose.email/mailsensitivity)
### getSubject() {#getSubject--}
```
public String getSubject()
```


Получает или задает строку темы

**Returns:**
java.lang.String
### getSubjectEncoding() {#getSubjectEncoding--}
```
public Charset getSubjectEncoding()
```


Получает или задает кодировку темы

**Returns:**
java.nio.charset.Charset
### getTimeZoneOffset() {#getTimeZoneOffset--}
```
public final double getTimeZoneOffset()
```


Получает или задает смещение от координированного всемирного времени (UTC) для дат сообщений. Это свойство определяет разницу часового пояса между локальным временем и UTC.

**Returns:**
double — количество миллисекунд.
### getTo() {#getTo--}
```
public MailAddressCollection getTo()
```


Получает или задает коллекцию адресов, содержащую получателей сообщения

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getXMailer() {#getXMailer--}
```
public String getXMailer()
```


Получает или задает X-Mailer — программное обеспечение, создавшее электронное сообщение

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает хеш‑код объекта

**Returns:**
int -
### importMessage(InputStream stream) {#importMessage-java.io.InputStream-}
```
public void importMessage(InputStream stream)
```


Импортирует сообщение из потока

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | System.IO.Stream |

### isBodyHtml() {#isBodyHtml--}
```
public boolean isBodyHtml()
```


Получает или задает значение, указывающее, находится ли тело сообщения в формате HTML

**Returns:**
boolean
### isBodyHtml(boolean value) {#isBodyHtml-boolean-}
```
public void isBodyHtml(boolean value)
```


Получает или задает значение, указывающее, находится ли тело сообщения в формате HTML

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### isDraft() {#isDraft--}
```
public boolean isDraft()
```


Получает или задает значение, указывающее, было ли сообщение отправлено.

**Returns:**
boolean
### isDraft(boolean value) {#isDraft-boolean-}
```
public void isDraft(boolean value)
```


Получает или задает значение, указывающее, было ли сообщение отправлено.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### isEncrypted() {#isEncrypted--}
```
public boolean isEncrypted()
```


Получает значение, указывающее, зашифровано ли сообщение.

**Returns:**
boolean
### isLocalDate() {#isLocalDate--}
```
public boolean isLocalDate()
```


Определяет, является ли дата локальной датой

**Returns:**
boolean — true, если дата является локальной датой
### isReadOnly() {#isReadOnly--}
```
public boolean isReadOnly()
```


Получает значение, указывающее, является ли сообщение только для чтения

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Получает значение, указывающее, подписано ли сообщение.

**Returns:**
boolean
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<MailMessage> iterator()
```


Возвращает перечислитель, который проходит по коллекции.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.MailMessage> — объект IEnumerator, который можно использовать для перебора элементов коллекции.
### load(InputStream stream) {#load-java.io.InputStream-}
```
public static MailMessage load(InputStream stream)
```


Загрузить сообщение из потока

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток, представляющий сообщение в формате eml или msg |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - E-mail message
### load(InputStream stream, LoadOptions options) {#load-java.io.InputStream-com.aspose.email.LoadOptions-}
```
public static MailMessage load(InputStream stream, LoadOptions options)
```


Загрузить сообщение из потока с дополнительными параметрами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Исходный поток java.io.InputStream. |
| options | [LoadOptions](../../com.aspose.email/loadoptions) | Дополнительные параметры [LoadOptions](../../com.aspose.email/loadoptions). |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Mail message[MailMessage](../../com.aspose.email/mailmessage).
### load(String fileName) {#load-java.lang.String-}
```
public static MailMessage load(String fileName)
```


Загрузить сообщение из файла

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла сообщения. Файл сообщения должен быть в формате eml или msg. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - E-mail message
### load(String fileName, LoadOptions options) {#load-java.lang.String-com.aspose.email.LoadOptions-}
```
public static MailMessage load(String fileName, LoadOptions options)
```


Загрузить сообщение из файла с дополнительными параметрами.

--------------------

> The following example shows how to load a Message with Load Options.
> 
> [Java]
> 
> ```
> // Load Eml, html, mhtml, msg and dat file
>  MailMessage.load("Message.eml", new EmlLoadOptions());
>  MailMessage.load("description.html", new HtmlLoadOptions());
>  MailMessage.load("Message.mhtml", new MhtmlLoadOptions());
>  MailMessage.load("Message.msg", new MsgLoadOptions());
> 
>  // loading with custom options
>  EmlLoadOptions emlLoadOptions = new EmlLoadOptions();
>  emlLoadOptions.setPreferredTextEncoding(Charset.forName("utf-8"));
>  emlLoadOptions.setPreserveTnefAttachments(true);
> 
>  MailMessage.load("description.html", emlLoadOptions);
> 
>  HtmlLoadOptions htmlLoadOptions = new HtmlLoadOptions();
>  htmlLoadOptions.setPreferredTextEncoding(Charset.forName("utf-8"));
>  htmlLoadOptions.shouldAddPlainTextView(true);
>  htmlLoadOptions.setPathToResources(htmlImagesFolder);
> 
>  MailMessage.load("description.html", htmlLoadOptions);
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Строка пути к исходному файлу. |
| options | [LoadOptions](../../com.aspose.email/loadoptions) | Дополнительные параметры [LoadOptions](../../com.aspose.email/loadoptions). |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Mail message [MailMessage](../../com.aspose.email/mailmessage).
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### recomposeTnefContent() {#recomposeTnefContent--}
```
public final void recomposeTnefContent()
```


Создаёт содержимое TNEF. Обратите внимание, что вложение tnef создаётся, если сообщение изначально содержало TNEF и было загружено без флага FileCompatibilityMode.PreserveTnefAttachments. То есть этот метод не создаёт tnef‑сообщение из обычного.

### removeSignature() {#removeSignature--}
```
public MailMessage removeSignature()
```


Удалить подпись

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - E-mail message
### resetBoundaryTemplate(String boundaryTemplate) {#resetBoundaryTemplate-java.lang.String-}
```
public static void resetBoundaryTemplate(String boundaryTemplate)
```


Устанавливает шаблон границы для сообщения.
Устанавливает номер границы в 0.
Значение по умолчанию — null.

Символ подстановки '\{\#\}' используется в качестве заполнителя номера границы.
Символ подстановки '\{guid\}' используется в качестве заполнителя GUID границы.

пример: boundary--\{\#\}-\{guid\}

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| boundaryTemplate | java.lang.String |  |

### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public void save(OutputStream stream)
```


Сохранить сообщение как поток

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток, в который сохраняется сообщение |

### save(OutputStream stream, SaveOptions options) {#save-java.io.OutputStream-com.aspose.email.SaveOptions-}
```
public void save(OutputStream stream, SaveOptions options)
```


Сохранить сообщение как поток с дополнительными параметрами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Поток, в который сохраняется сообщение. |
| options | [SaveOptions](../../com.aspose.email/saveoptions) | Дополнительные параметры сохранения [SaveOptions](../../com.aspose.email/saveoptions). |

### save(String fileName) {#save-java.lang.String-}
```
public void save(String fileName)
```


Сохранить сообщение как файл

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла для сохранения сообщения. |

### save(String fileName, SaveOptions options) {#save-java.lang.String-com.aspose.email.SaveOptions-}
```
public void save(String fileName, SaveOptions options)
```


Сохранить сообщение как файл с дополнительными параметрами.

--------------------

> The following example shows how to save an email message as HTML with embedded images.
> 
> [Java]
> 
> ```
> String fileName = "EmailWithAttachEmbedded.eml";
>  MailMessage eml = MailMessage.load(fileName);
> 
>  HtmlSaveOptions options = new HtmlSaveOptions();
>  options.setResourceRenderingMode(ResourceRenderingMode.EmbedIntoHtml);
>  eml.save(fileName + ".html", options);
> ```

--------------------

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Поток, в который сохраняется сообщение. |
| options | [SaveOptions](../../com.aspose.email/saveoptions) | Дополнительные параметры сохранения [SaveOptions](../../com.aspose.email/saveoptions). |

### setBcc(MailAddressCollection value) {#setBcc-com.aspose.email.MailAddressCollection-}
```
public void setBcc(MailAddressCollection value)
```


Получает или задаёт коллекцию адресов, содержащую получателей BCC сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setBody(String value) {#setBody-java.lang.String-}
```
public void setBody(String value)
```


Получает или задает простое текстовое представление тела сообщения. Если в сообщении присутствует часть text/plain, свойство возвращает её текстовые данные. В противном случае свойство возвращает текстовое содержимое свойства HtmlBody без HTML-разметки.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setBodyEncoding(Charset value) {#setBodyEncoding-java.nio.charset.Charset-}
```
public void setBodyEncoding(Charset value)
```


Получает или задаёт кодировку тела

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setCC(MailAddressCollection value) {#setCC-com.aspose.email.MailAddressCollection-}
```
public void setCC(MailAddressCollection value)
```


Получает или задаёт коллекцию адресов, содержащую получателей CC

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setDate(Date value) {#setDate-java.util.Date-}
```
public void setDate(Date value)
```


Получает или задает дату сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setDeliveryNotificationOptions(int value) {#setDeliveryNotificationOptions-int-}
```
public void setDeliveryNotificationOptions(int value)
```


Получает или задаёт уведомления о доставке

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setEpilogue(String value) {#setEpilogue-java.lang.String-}
```
public final void setEpilogue(String value)
```


Получает или задает текст эпилога. Он находится после последней границы.

Значение: строковое значение, представляющее эпилог.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setFrom(IMailAddress value) {#setFrom-com.aspose.email.IMailAddress-}
```
public final void setFrom(IMailAddress value)
```


Устанавливает адрес отправителя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [IMailAddress](../../com.aspose.email/imailaddress) | Адрес отправителя |

### setFrom(MailAddress value) {#setFrom-com.aspose.email.MailAddress-}
```
public void setFrom(MailAddress value)
```


Получает или задает адрес отправителя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setHtmlBody(String value) {#setHtmlBody-java.lang.String-}
```
public void setHtmlBody(String value)
```


Получает или задает HTML‑тело

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setHtmlBody(String value, boolean detectEncoding) {#setHtmlBody-java.lang.String-boolean-}
```
public void setHtmlBody(String value, boolean detectEncoding)
```


Устанавливает HTML‑тело.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Текст содержимого HtmlBody. |
| detectEncoding | boolean | Определять кодировку тела, если кодировка не указана для MailMessage. |

### setMessageId(String value) {#setMessageId-java.lang.String-}
```
public void setMessageId(String value)
```


Получает или задает идентификатор сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreamble(String value) {#setPreamble-java.lang.String-}
```
public final void setPreamble(String value)
```


Получает или задает текст преамбулы. Он находится перед первой границей и обычно содержит пояснительную заметку для читателей, не поддерживающих MIME.

Значение: строковое значение, представляющее преамбулу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


Получает или задает предпочтительную кодировку для всех текстовых свойств

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setPriority(MailPriority value) {#setPriority-com.aspose.email.MailPriority-}
```
public void setPriority(MailPriority value)
```


Получает или задает приоритет сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailPriority](../../com.aspose.email/mailpriority) |  |

### setReadReceiptTo(MailAddressCollection value) {#setReadReceiptTo-com.aspose.email.MailAddressCollection-}
```
public final void setReadReceiptTo(MailAddressCollection value)
```


Получает или задает адрес уведомления о прочтении.

Значение: [MailAddressCollection](../../com.aspose.email/mailaddresscollection), который представляет

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setReplyToList(MailAddressCollection value) {#setReplyToList-com.aspose.email.MailAddressCollection-}
```
public void setReplyToList(MailAddressCollection value)
```


Получает или задает список адресов для ответа в почтовом сообщении

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setReversePath(MailAddress value) {#setReversePath-com.aspose.email.MailAddress-}
```
public void setReversePath(MailAddress value)
```


Получает или задает адрес ReversePath

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setSender(MailAddress value) {#setSender-com.aspose.email.MailAddress-}
```
public void setSender(MailAddress value)
```


Получает или задает адрес отправителя

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setSensitivity(MailSensitivity value) {#setSensitivity-com.aspose.email.MailSensitivity-}
```
public void setSensitivity(MailSensitivity value)
```


Получает или задает чувствительность сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailSensitivity](../../com.aspose.email/mailsensitivity) |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public void setSubject(String value)
```


Получает или задает строку темы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSubjectEncoding(Charset value) {#setSubjectEncoding-java.nio.charset.Charset-}
```
public void setSubjectEncoding(Charset value)
```


Получает или задает кодировку темы

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setTimeZoneOffset(double value) {#setTimeZoneOffset-double-}
```
public final void setTimeZoneOffset(double value)
```


Получает или задает смещение от координированного всемирного времени (UTC) для дат сообщений. Это свойство определяет разницу часового пояса между локальным временем и UTC.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | double | Количество миллисекунд. |

### setTo(MailAddressCollection value) {#setTo-com.aspose.email.MailAddressCollection-}
```
public void setTo(MailAddressCollection value)
```


Получает или задает коллекцию адресов, содержащую получателей сообщения

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setXMailer(String value) {#setXMailer-java.lang.String-}
```
public void setXMailer(String value)
```


Получает или задает X-Mailer — программное обеспечение, создавшее электронное сообщение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую текущий объект.

**Returns:**
java.lang.String - Строка, представляющая текущий объект.
### validateMessage(InputStream stream) {#validateMessage-java.io.InputStream-}
```
public static EmlValidationErrorCollection validateMessage(InputStream stream)
```


Проверить сообщение eml на соответствие спецификации MIME.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Поток, содержащий сообщение в формате eml. |

**Returns:**
[EmlValidationErrorCollection](../../com.aspose.email/emlvalidationerrorcollection) - A [EmlValidationErrorCollection](../../com.aspose.email/emlvalidationerrorcollection) containing the found validation error messages.
### validateMessage(String fileName) {#validateMessage-java.lang.String-}
```
public static EmlValidationErrorCollection validateMessage(String fileName)
```


Проверить сообщение eml на соответствие спецификации MIME.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла (eml). |

**Returns:**
[EmlValidationErrorCollection](../../com.aspose.email/emlvalidationerrorcollection) - A [EmlValidationErrorCollection](../../com.aspose.email/emlvalidationerrorcollection) containing the found validation error messages.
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

