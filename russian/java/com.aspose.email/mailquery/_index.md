---
title: "MailQuery"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет критерии поиска, которые используются для сопоставления нескольких свойств сообщения в почтовом ящике."
type: docs
weight: 390
url: /ru/java/com.aspose.email/mailquery/
---

**Inheritance:**
java.lang.Object
```
public class MailQuery
```

Представляет критерии поиска, которые используются для сопоставления нескольких свойств сообщения в почтовом ящике.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MailQuery(String queryString)](#MailQuery-java.lang.String-) | Инициализирует новый экземпляр класса [MailQuery](../../com.aspose.email/mailquery). |
| [MailQuery(String queryString, String orderByString)](#MailQuery-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [MailQuery](../../com.aspose.email/mailquery). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(MailQuery other)](#equals-com.aspose.email.MailQuery-) | Указывает, равен ли текущий объект другому объекту того же типа. |
| [equals(Object obj)](#equals-java.lang.Object-) | Определяет, равен ли указанный Object, этому экземпляру. |
| [getClass()](#getClass--) |  |
| [getOrderByString()](#getOrderByString--) | Строка запроса сортировки. |
| [getSchema()](#getSchema--) | Этот метод зарезервирован и не должен использоваться. |
| [hashCode()](#hashCode--) | Возвращает хеш-код для этого экземпляра. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | Возвращает строку, представляющую этот экземпляр. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MailQuery(String queryString) {#MailQuery-java.lang.String-}
```
public MailQuery(String queryString)
```


Инициализирует новый экземпляр класса [MailQuery](../../com.aspose.email/mailquery).

--------------------

> ```
> MailQuery mailQuery = new MailQuery("(('From' Contains 'test@test.com' | 'Seen' = 'True') & 'SentDate' >= '12-May-2010')");
> ```

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
|  | queryString | java.lang.String | Строка запроса. |

--------------------

Строка запроса должна иметь следующий вид.

Пример простого выражения:

'<Field name>' <Comparison operator> '<Field value>',

где <Field Name> — имя поля сообщения, через которое производится фильтрация, <Comparison operator> — операторы сравнения, как следует из названия, позволяют сравнивать поле сообщения и указанное значение, <Field value> — значение, с которым сравнивается поле сообщения.

Количество простых выражений может образовывать составное, например: (<Simple expression 1> & <Simple expression 2>) | <Simple expression 3>,

где '&' — логический оператор И, '|' — логический оператор ИЛИ

В настоящее время в качестве имени поля (<Field name>) допускаются следующие значения:

'To' — представляет поле TO сообщения, 'Text' — представляет строку в заголовке или теле сообщения, 'Bcc' — представляет поле BCC сообщения, 'Body' — представляет строку в теле сообщения, 'Cc' — представляет поле CC сообщения, 'From' — представляет поле From сообщения, 'Subject' — представляет строку в теме сообщения, 'InternalDate' — представляет внутреннюю дату сообщения, 'SentDate' — представляет дату отправки сообщения

Дополнительно для протокола IMAP допускаются следующие имена полей:

'Answered' — представляет флаг /Answered сообщения, 'Seen' — представляет флаг /Seen сообщения, 'Flagged' — представляет флаг /Flagged сообщения, 'Draft' — представляет флаг /Draft сообщения, 'Deleted' — представляет флаг Deleted/ сообщения, 'Recent' — представляет флаг Deleted/ сообщения, 'MessageSize' — представляет размер (в байтах) сообщения

Дополнительно для Exchange допускаются следующие имена полей:

'IsRead' — указывает, было ли сообщение прочитано, 'HasAttachment' — указывает, есть ли у сообщения вложения, 'IsSubmitted' — указывает, было ли сообщение отправлено в исходящие, 'ContentClass' — представляет класс содержимого элемента

Дополнительно для файлов pst/ost допускаются следующие имена полей:

'MessageClass' — представляет класс сообщения, 'ContainerClass' — представляет класс контейнера папки, 'Importance' — представляет важность сообщения, 'MessageSize' — представляет размер (в байтах) сообщения, 'FolderName' — представляет имя папки, 'ContentsCount' — представляет общее количество элементов в папке, 'UnreadContentsCount' — представляет количество непрочитанных элементов в папке. 'Subfolders' — указывает, есть ли у папки подпапки, 'Read' — сообщение помечено как прочитанное, 'HasAttachment' — у сообщения есть хотя бы одно вложение, 'Unsent' — сообщение всё ещё находится в процессе составления, 'Unmodified' — сообщение не было изменено с момента первого сохранения (если не отправлено) или доставки (если отправлено), 'FromMe' — пользователь, получающий сообщение, также является пользователем, отправившим сообщение, 'Resend' — сообщение содержит запрос на повторную отправку с отчетом о недоставке, 'NotifyRead' — пользователь, отправивший сообщение, запросил уведомление, когда получатель впервые прочитает его, 'NotifyUnread' — пользователь, отправивший сообщение, запросил уведомление, когда получатель удалит его до чтения или объект Message истечёт, 'EverRead' — сообщение было прочитано хотя бы один раз

Значение поля (<Field value>) может принимать следующие значения: для текстовых полей — любую строку, для полей типа дата — строку в формате 'd-MMM-yyy', например '10-Feb-2009', для флагов (полей булевого типа) — либо 'True', либо 'False' |

### MailQuery(String queryString, String orderByString) {#MailQuery-java.lang.String-java.lang.String-}
```
public MailQuery(String queryString, String orderByString)
```


Инициализирует новый экземпляр класса [MailQuery](../../com.aspose.email/mailquery).

--------------------

> ```
> MailQuery mailQuery = new MailQuery("", "(('From' OrderBy 'ASC') & ('SentDate' OrderBy 'DESC'))");
> ```

--------------------

Строка сортировки запроса должна иметь следующий вид.

Пример простого выражения:

'<Field name>' OrderBy ['ASC'|'DESC'],

где <Field Name> — имя поля сообщения, по которому производится сортировка, ['ASC'|'DESC'] — операторы сортировки, позволяющие сортировать по возрастанию или убыванию,

Количество простых выражений может образовывать составное, например: (<Simple expression 1> & <Simple expression 2>),

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| queryString | java.lang.String |  |
| orderByString | java.lang.String |  |

### equals(MailQuery other) {#equals-com.aspose.email.MailQuery-}
```
public final boolean equals(MailQuery other)
```


Указывает, равен ли текущий объект другому объекту того же типа.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [MailQuery](../../com.aspose.email/mailquery) | Объект для сравнения с данным объектом. |

**Returns:**
boolean — true, если текущий объект равен параметру other; иначе false.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Определяет, равен ли указанный Object, этому экземпляру.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект для сравнения с этим экземпляром. |

**Returns:**
boolean -  true  если указанный объект равен этому экземпляру; иначе,  false .
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getOrderByString() {#getOrderByString--}
```
public final String getOrderByString()
```


Строка запроса сортировки.

**Returns:**
java.lang.String
### getSchema() {#getSchema--}
```
public final System.Xml.XmlSchema getSchema()
```


Этот метод зарезервирован и не должен использоваться. При реализации интерфейса IXmlSerializable вы должны возвращать null (Nothing в Visual Basic) из этого метода, а вместо этого, если требуется указать пользовательскую схему, примените атрибут XmlSchemaProviderAttribute к классу.

**Returns:**
com.aspose.ms.System.Xml.XmlSchema — XmlSchema, описывающая XML-представление объекта, которое создаётся методом M:System.Xml.Serialization.IXmlSerializable.WriteXml(System.Xml.XmlWriter) и потребляется методом M:System.Xml.Serialization.IXmlSerializable.ReadXml(System.Xml.XmlReader).
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает хеш-код для этого экземпляра.

**Returns:**
int - Хеш-код для этого экземпляра, подходящий для использования в алгоритмах хеширования и структурах данных, таких как хеш-таблица.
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


Возвращает строку, представляющую этот экземпляр.

**Returns:**
java.lang.String — строка запроса, представляющая этот экземпляр.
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

