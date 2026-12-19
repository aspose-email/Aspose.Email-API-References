---
title: "ImapQueryBuilder"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет построитель поискового выражения, используемого протоколом IMAP."
type: docs
weight: 343
url: /ru/java/com.aspose.email/imapquerybuilder/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQueryBuilder](../../com.aspose.email/mailquerybuilder)
```
public final class ImapQueryBuilder extends MailQueryBuilder
```

Представляет построитель поискового выражения, используемого протоколом IMAP.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ImapQueryBuilder(Charset defaultEncoding)](#ImapQueryBuilder-java.nio.charset.Charset-) | Инициализирует новый экземпляр класса [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder). |
| [ImapQueryBuilder()](#ImapQueryBuilder--) | Инициализирует новый экземпляр класса [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder). |
## Методы

| Метод | Описание |
| --- | --- |
| [customSearch(String fieldValue)](#customSearch-java.lang.String-) | Ищет сообщения согласно расширенному синтаксису поиска сервера. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBcc()](#getBcc--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [getBody()](#getBody--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [getCc()](#getCc--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [getClass()](#getClass--) |  |
| [getDefaultEncoding()](#getDefaultEncoding--) | Получает кодировку по умолчанию (charset) для построителя запросов |
| [getESearchParameters()](#getESearchParameters--) | Получает или задает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. |
| [getFrom()](#getFrom--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [getInternalDate()](#getInternalDate--) | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [getMessageSize()](#getMessageSize--) | Получает сообщения с указанным размером. |
| [getModSeq()](#getModSeq--) | Последовательность модификации |
| [getQuery()](#getQuery--) | Получает запрос. |
| [getSentDate()](#getSentDate--) | Получает поле, позволяющее находить сообщения по дате отправки. |
| [getSubject()](#getSubject--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [getText()](#getText--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [getTo()](#getTo--) | Получает поле, позволяющее находить сообщения, содержащую указанную строку в поле TO структуры конверта. |
| [getUniqueId()](#getUniqueId--) | Уникальный идентификатор |
| [hasFlags(ImapMessageFlags flags)](#hasFlags-com.aspose.email.ImapMessageFlags-) | Ищет сообщения с указанными флагами. |
| [hasHeader(String fieldName, String fieldValue)](#hasHeader-java.lang.String-java.lang.String-) | Ищет сообщения, у которых есть заголовок с указанным именем поля и который содержит указанную строку в тексте заголовка (то, что находится после двоеточия). |
| [hasNoFlags(ImapMessageFlags flags)](#hasNoFlags-com.aspose.email.ImapMessageFlags-) | Ищет сообщения с неуказанными флагами. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [or(MailQuery query1, MailQuery query2)](#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-) | Поиск сообщений, соответствующих любому из поисковых ключей. |
| [setESearchParameters(ESearchOptions value)](#setESearchParameters-com.aspose.email.ESearchOptions-) | Получает или задает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ImapQueryBuilder(Charset defaultEncoding) {#ImapQueryBuilder-java.nio.charset.Charset-}
```
public ImapQueryBuilder(Charset defaultEncoding)
```


Инициализирует новый экземпляр класса [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| defaultEncoding | java.nio.charset.Charset | Содержит кодировку по умолчанию (charset) для построителя запросов. |

### ImapQueryBuilder() {#ImapQueryBuilder--}
```
public ImapQueryBuilder()
```


Инициализирует новый экземпляр класса [ImapQueryBuilder](../../com.aspose.email/imapquerybuilder).

### customSearch(String fieldValue) {#customSearch-java.lang.String-}
```
public final MailQuery customSearch(String fieldValue)
```


Ищет сообщения согласно расширенному синтаксису поиска сервера.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldValue | java.lang.String | Значение поля. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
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
### getBcc() {#getBcc--}
```
public final StringComparisonField getBcc()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска BCC.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getBody() {#getBody--}
```
public final StringComparisonField getBody()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска тела.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getCc() {#getCc--}
```
public final StringComparisonField getCc()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска cc.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultEncoding() {#getDefaultEncoding--}
```
public final Charset getDefaultEncoding()
```


Получает кодировку по умолчанию (charset) для построителя запросов

**Returns:**
java.nio.charset.Charset
### getESearchParameters() {#getESearchParameters--}
```
public final ESearchOptions getESearchParameters()
```


Получает или задает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Returns:**
[ESearchOptions](../../com.aspose.email/esearchoptions)
### getFrom() {#getFrom--}
```
public final StringComparisonField getFrom()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска отправителя.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getInternalDate() {#getInternalDate--}
```
public final DateComparisonField getInternalDate()
```


Получает поле, позволяющее находить сообщения по внутренней дате.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска внутренней даты.

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getMessageSize() {#getMessageSize--}
```
public final IntComparisonField getMessageSize()
```


Получает сообщения с указанным размером.

Значение: [IntComparisonField](../../com.aspose.email/intcomparisonfield), представляющий размер сообщения.

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getModSeq() {#getModSeq--}
```
public final ModificationSequenceField getModSeq()
```


Последовательность модификации

**Returns:**
[ModificationSequenceField](../../com.aspose.email/modificationsequencefield)
### getQuery() {#getQuery--}
```
public MailQuery getQuery()
```


Получает запрос.

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query.
### getSentDate() {#getSentDate--}
```
public final DateComparisonField getSentDate()
```


Получает поле, позволяющее находить сообщения по дате отправки.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска даты отправки.

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getSubject() {#getSubject--}
```
public final StringComparisonField getSubject()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска темы.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getText() {#getText--}
```
public final StringComparisonField getText()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поля поиска заголовка текста или тела.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getTo() {#getTo--}
```
public final StringComparisonField getTo()
```


Получает поле, позволяющее находить сообщения, содержащую указанную строку в поле TO структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска TO.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getUniqueId() {#getUniqueId--}
```
public final SequenceSetField getUniqueId()
```


Уникальный идентификатор

**Returns:**
[SequenceSetField](../../com.aspose.email/sequencesetfield)
### hasFlags(ImapMessageFlags flags) {#hasFlags-com.aspose.email.ImapMessageFlags-}
```
public final MailQuery hasFlags(ImapMessageFlags flags)
```


Ищет сообщения с указанными флагами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| flags | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Флаги. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasHeader(String fieldName, String fieldValue) {#hasHeader-java.lang.String-java.lang.String-}
```
public final MailQuery hasHeader(String fieldName, String fieldValue)
```


Ищет сообщения, у которых есть заголовок с указанным именем поля и который содержит указанную строку в тексте заголовка (то, что следует после двоеточия). Если строка для поиска имеет нулевую длину, это соответствует всем сообщениям, у которых есть строка заголовка с указанным именем поля, независимо от содержимого.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName | java.lang.String | Имя поля. |
| fieldValue | java.lang.String | Значение поля. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasNoFlags(ImapMessageFlags flags) {#hasNoFlags-com.aspose.email.ImapMessageFlags-}
```
public final MailQuery hasNoFlags(ImapMessageFlags flags)
```


Ищет сообщения с неуказанными флагами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| flags | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Флаги. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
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




### or(MailQuery query1, MailQuery query2) {#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-}
```
public MailQuery or(MailQuery query1, MailQuery query2)
```


Поиск сообщений, соответствующих любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query1 | [MailQuery](../../com.aspose.email/mailquery) | Запрос1. |
| query2 | [MailQuery](../../com.aspose.email/mailquery) | Запрос2. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criterion).
### setESearchParameters(ESearchOptions value) {#setESearchParameters-com.aspose.email.ESearchOptions-}
```
public final void setESearchParameters(ESearchOptions value)
```


Получает или задает параметры ESEARCH. Этот метод работает только если сервер поддерживает расширение ESEARCH. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [ESearchOptions](../../com.aspose.email/esearchoptions) |  |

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

