---
title: "ExchangeQueryBuilder"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет построитель поискового выражения на основе поисковых фильтров, используемых протоколом Exchange."
type: docs
weight: 227
url: /ru/java/com.aspose.email/exchangequerybuilder/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQueryBuilder](../../com.aspose.email/mailquerybuilder)
```
public final class ExchangeQueryBuilder extends MailQueryBuilder
```

Представляет построитель поискового выражения на основе поисковых фильтров, используемых протоколом Exchange.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ExchangeQueryBuilder()](#ExchangeQueryBuilder--) | Инициализирует новый экземпляр класса [ExchangeQueryBuilder](../../com.aspose.email/exchangequerybuilder). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAppointment()](#getAppointment--) | Получает объект со свойствами встречи для создания запроса |
| [getBcc()](#getBcc--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [getBody()](#getBody--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [getCc()](#getCc--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [getClass()](#getClass--) |  |
| [getContact()](#getContact--) | Получает объект со свойствами контакта для создания запроса |
| [getContentClass()](#getContentClass--) | Получает элементы с указанным классом содержимого. |
| [getDefaultEncoding()](#getDefaultEncoding--) | Получает кодировку по умолчанию (charset) для построителя запросов |
| [getExtendedProperties()](#getExtendedProperties--) |  |
| [getFrom()](#getFrom--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [getInternalDate()](#getInternalDate--) | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [getItemSize()](#getItemSize--) | Получает поле, позволяющее находить элементы с указанным размером. |
| [getMessageId()](#getMessageId--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле MessageId структуры конверта. |
| [getQuery()](#getQuery--) | Получает запрос. |
| [getSentDate()](#getSentDate--) | Получает поле, позволяющее находить сообщения по дате отправки. |
| [getSubject()](#getSubject--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [getTaskStatus()](#getTaskStatus--) | Получает поле, позволяющее находить задачи, содержащие указанный статус. |
| [getText()](#getText--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [getTo()](#getTo--) | Получает поле, позволяющее находить сообщения, содержащую указанную строку в поле TO структуры конверта. |
| [hasFlags(int flags)](#hasFlags-int-) | Ищет сообщения с указанными флагами. |
| [hasNoFlags(int flags)](#hasNoFlags-int-) | Ищет сообщения с неуказанными флагами. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [or(MailQuery query1, MailQuery query2)](#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-) | Поиск сообщений, соответствующих любому из поисковых ключей. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExchangeQueryBuilder() {#ExchangeQueryBuilder--}
```
public ExchangeQueryBuilder()
```


Инициализирует новый экземпляр класса [ExchangeQueryBuilder](../../com.aspose.email/exchangequerybuilder).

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
### getAppointment() {#getAppointment--}
```
public final AppointmentQueryBuilder getAppointment()
```


Получает объект со свойствами встречи для создания запроса

**Returns:**
[AppointmentQueryBuilder](../../com.aspose.email/appointmentquerybuilder)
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
### getContact() {#getContact--}
```
public final ContactQueryBuilder getContact()
```


Получает объект со свойствами контакта для создания запроса

**Returns:**
[ContactQueryBuilder](../../com.aspose.email/contactquerybuilder)
### getContentClass() {#getContentClass--}
```
public final StringComparisonField getContentClass()
```


Получает элементы с указанным классом содержимого.

Значение: [StringComparisonField](../../com.aspose.email/stringcomparisonfield), представляющий класс содержимого.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getDefaultEncoding() {#getDefaultEncoding--}
```
public final Charset getDefaultEncoding()
```


Получает кодировку по умолчанию (charset) для построителя запросов

**Returns:**
java.nio.charset.Charset
### getExtendedProperties() {#getExtendedProperties--}
```
public final ExtendedPropertiesComparisonField getExtendedProperties()
```


Значение: Получает словарь с парами дескрипторов свойств и полем сравнения для поиска по расширенным свойствам.

**Returns:**
[ExtendedPropertiesComparisonField](../../com.aspose.email/extendedpropertiescomparisonfield)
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
### getItemSize() {#getItemSize--}
```
public final IntComparisonField getItemSize()
```


Получает поле, позволяющее находить элементы с указанным размером.

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getMessageId() {#getMessageId--}
```
public final StringComparisonField getMessageId()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле MessageId структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield), представляющий поле поиска MessageId.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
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
### getTaskStatus() {#getTaskStatus--}
```
public final EnumComparisonField getTaskStatus()
```


Получает поле, позволяющее находить задачи, содержащие указанный статус. Совместимость сервера: Exchange 2010 и выше

**Returns:**
[EnumComparisonField](../../com.aspose.email/enumcomparisonfield)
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
### hasFlags(int flags) {#hasFlags-int-}
```
public final MailQuery hasFlags(int flags)
```


Ищет сообщения с указанными флагами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаги | int | Флаги. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasNoFlags(int flags) {#hasNoFlags-int-}
```
public final MailQuery hasNoFlags(int flags)
```


Ищет сообщения с неуказанными флагами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаги | int | Флаги. |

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

