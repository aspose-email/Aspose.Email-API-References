---
title: "PersonalStorageQueryBuilder"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет построитель поискового выражения, используемого pst."
type: docs
weight: 587
url: /ru/java/com.aspose.email/personalstoragequerybuilder/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQueryBuilder](../../com.aspose.email/mailquerybuilder)
```
public final class PersonalStorageQueryBuilder extends MailQueryBuilder
```

Представляет построитель поискового выражения, используемого pst.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PersonalStorageQueryBuilder()](#PersonalStorageQueryBuilder--) | Инициализирует новый экземпляр класса [PersonalStorageQueryBuilder](../../com.aspose.email/personalstoragequerybuilder). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [findConversationThread(MessageInfo relatedMessage)](#findConversationThread-com.aspose.email.MessageInfo-) | Находит ветку разговора. |
| [getBcc()](#getBcc--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [getBody()](#getBody--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [getCc()](#getCc--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [getClass()](#getClass--) |  |
| [getContainerClass()](#getContainerClass--) | Получает папки с указанным классом сообщения. |
| [getContentsCount()](#getContentsCount--) | Ищет папки с указанным количеством содержимого. |
| [getDefaultEncoding()](#getDefaultEncoding--) | Получает кодировку по умолчанию (charset) для построителя запросов |
| [getFolderName()](#getFolderName--) | Ищет папки с указанным отображаемым именем. |
| [getFrom()](#getFrom--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [getImportance()](#getImportance--) | Ищет сообщения с указанной важностью. |
| [getInternalDate()](#getInternalDate--) | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [getMessageClass()](#getMessageClass--) | Получает сообщения с указанным классом сообщения. |
| [getMessageId()](#getMessageId--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле MessageId структуры конверта. |
| [getMessageSize()](#getMessageSize--) | Ищет сообщения с указанным размером. |
| [getOnlyFoldersCreatedByUser()](#getOnlyFoldersCreatedByUser--) | Получает папки, созданные пользователем, т.е. |
| [getQuery()](#getQuery--) | Получает запрос. |
| [getSentDate()](#getSentDate--) | Получает поле, позволяющее находить сообщения по дате отправки. |
| [getSubject()](#getSubject--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [getText()](#getText--) | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [getTo()](#getTo--) | Получает поле, позволяющее находить сообщения, содержащую указанную строку в поле TO структуры конверта. |
| [getUnreadContentsCount()](#getUnreadContentsCount--) | Ищет папки с указанным количеством непрочитанного содержимого. |
| [hasFlags(long flags)](#hasFlags-long-) | Ищет сообщения с указанными флагами. |
| [hasNoFlags(long flags)](#hasNoFlags-long-) | Ищет сообщения с неуказанными флагами. |
| [hasNoSubfolders()](#hasNoSubfolders--) | Ищет папки, которые не содержат подпапок. |
| [hasSubfolders()](#hasSubfolders--) | Ищет папки, которые содержат подпапки. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [or(MailQuery query1, MailQuery query2)](#or-com.aspose.email.MailQuery-com.aspose.email.MailQuery-) | Поиск сообщений, соответствующих любому из поисковых ключей. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PersonalStorageQueryBuilder() {#PersonalStorageQueryBuilder--}
```
public PersonalStorageQueryBuilder()
```


Инициализирует новый экземпляр класса [PersonalStorageQueryBuilder](../../com.aspose.email/personalstoragequerybuilder).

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
### findConversationThread(MessageInfo relatedMessage) {#findConversationThread-com.aspose.email.MessageInfo-}
```
public final MailQuery findConversationThread(MessageInfo relatedMessage)
```


Находит ветку разговора.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| relatedMessage | [MessageInfo](../../com.aspose.email/messageinfo) | Связанное сообщение. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - 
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
### getContainerClass() {#getContainerClass--}
```
public final StringComparisonField getContainerClass()
```


Получает папки с указанным классом сообщения.

Значение: [StringComparisonField](../../com.aspose.email/stringcomparisonfield), представляющий класс контейнера.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getContentsCount() {#getContentsCount--}
```
public final IntComparisonField getContentsCount()
```


Ищет папки с указанным количеством содержимого.

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getDefaultEncoding() {#getDefaultEncoding--}
```
public final Charset getDefaultEncoding()
```


Получает кодировку по умолчанию (charset) для построителя запросов

**Returns:**
java.nio.charset.Charset
### getFolderName() {#getFolderName--}
```
public final StringComparisonField getFolderName()
```


Ищет папки с указанным отображаемым именем.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getFrom() {#getFrom--}
```
public final StringComparisonField getFrom()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска отправителя.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getImportance() {#getImportance--}
```
public final IntComparisonField getImportance()
```


Ищет сообщения с указанной важностью.

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getInternalDate() {#getInternalDate--}
```
public final DateComparisonField getInternalDate()
```


Получает поле, позволяющее находить сообщения по внутренней дате.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield) который представляет поле поиска внутренней даты.

**Returns:**
[DateComparisonField](../../com.aspose.email/datecomparisonfield)
### getMessageClass() {#getMessageClass--}
```
public final StringComparisonField getMessageClass()
```


Получает сообщения с указанным классом сообщения.

Значение: [StringComparisonField](../../com.aspose.email/stringcomparisonfield), представляющий класс сообщения.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getMessageId() {#getMessageId--}
```
public final StringComparisonField getMessageId()
```


Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле MessageId структуры конверта.

Значение: [DateComparisonField](../../com.aspose.email/datecomparisonfield), представляющий поле поиска MessageId.

**Returns:**
[StringComparisonField](../../com.aspose.email/stringcomparisonfield)
### getMessageSize() {#getMessageSize--}
```
public final IntComparisonField getMessageSize()
```


Ищет сообщения с указанным размером.

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### getOnlyFoldersCreatedByUser() {#getOnlyFoldersCreatedByUser--}
```
public final BoolComparisonField getOnlyFoldersCreatedByUser()
```


Получает папки, созданные пользователем, т.е. исключая все стандартные папки IPM.

Значение: [BoolComparisonField](../../com.aspose.email/boolcomparisonfield), представляющий поле поиска.

**Returns:**
[BoolComparisonField](../../com.aspose.email/boolcomparisonfield)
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
### getUnreadContentsCount() {#getUnreadContentsCount--}
```
public final IntComparisonField getUnreadContentsCount()
```


Ищет папки с указанным количеством непрочитанного содержимого.

**Returns:**
[IntComparisonField](../../com.aspose.email/intcomparisonfield)
### hasFlags(long flags) {#hasFlags-long-}
```
public final MailQuery hasFlags(long flags)
```


Ищет сообщения с указанными флагами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаги | long | Флаги. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasNoFlags(long flags) {#hasNoFlags-long-}
```
public final MailQuery hasNoFlags(long flags)
```


Ищет сообщения с неуказанными флагами.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаги | long | Флаги. |

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasNoSubfolders() {#hasNoSubfolders--}
```
public final MailQuery hasNoSubfolders()
```


Ищет папки, которые не содержат подпапок.

**Returns:**
[MailQuery](../../com.aspose.email/mailquery) - [MailQuery](../../com.aspose.email/mailquery) that represents search query (one searching criteria).
### hasSubfolders() {#hasSubfolders--}
```
public final MailQuery hasSubfolders()
```


Ищет папки, которые содержат подпапки.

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

