---
title: "ExchangeAdvancedSyntaxMailQuery"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет критерии поиска, которые используются для сопоставления нескольких свойств сообщения в почтовом ящике."
type: docs
weight: 187
url: /ru/java/com.aspose.email/exchangeadvancedsyntaxmailquery/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQuery](../../com.aspose.email/mailquery)
```
public class ExchangeAdvancedSyntaxMailQuery extends MailQuery
```

Представляет критерии поиска, которые используются для сопоставления нескольких свойств сообщений в почтовом ящике. Реализует поиск по расширенному синтаксису запросов (Advanced Query Syntax (AQS)) , используемый EWS. AQS описан по адресу https://docs.microsoft.com/exchange/client-developer/exchange-web-services/how-to-perform-an-aqs-search-by-using-ews-in-exchange.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ExchangeAdvancedSyntaxMailQuery(String advancedSyntaxQueryString)](#ExchangeAdvancedSyntaxMailQuery-java.lang.String-) | Инициализирует новый экземпляр класса [ExchangeAdvancedSyntaxMailQuery](../../com.aspose.email/exchangeadvancedsyntaxmailquery). |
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
| [readXml(System.Xml.XmlReader reader)](#readXml-com.aspose.ms.System.Xml.XmlReader-) | Создаёт объект из его XML-представления. |
| [toString()](#toString--) | Возвращает строку, представляющую этот экземпляр. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
| [writeXml(System.Xml.XmlWriter writer)](#writeXml-com.aspose.ms.System.Xml.XmlWriter-) | Преобразует объект в его XML-представление. |
### ExchangeAdvancedSyntaxMailQuery(String advancedSyntaxQueryString) {#ExchangeAdvancedSyntaxMailQuery-java.lang.String-}
```
public ExchangeAdvancedSyntaxMailQuery(String advancedSyntaxQueryString)
```


Инициализирует новый экземпляр класса [ExchangeAdvancedSyntaxMailQuery](../../com.aspose.email/exchangeadvancedsyntaxmailquery).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| advancedSyntaxQueryString | java.lang.String | Строка запроса расширенного синтаксиса. |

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




### readXml(System.Xml.XmlReader reader) {#readXml-com.aspose.ms.System.Xml.XmlReader-}
```
public void readXml(System.Xml.XmlReader reader)
```


Создаёт объект из его XML-представления. Не реализовано для класса ExchangeAdvancedMailQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| reader | com.aspose.ms.System.Xml.XmlReader | Поток XmlReader, из которого десериализуется объект. |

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

### writeXml(System.Xml.XmlWriter writer) {#writeXml-com.aspose.ms.System.Xml.XmlWriter-}
```
public void writeXml(System.Xml.XmlWriter writer)
```


Преобразует объект в его XML-представление. Не реализовано для класса ExchangeAdvancedMailQuery.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| writer | com.aspose.ms.System.Xml.XmlWriter | Поток XmlWriter, в который сериализуется объект. |

