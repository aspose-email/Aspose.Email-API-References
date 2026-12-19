---
title: "ExchangeAdvancedSyntaxMailQuery"
second_title: "Aspose.Email for Java API 参考"
description: "表示用于匹配邮箱中多个消息属性的搜索条件。"
type: docs
weight: 187
url: /zh/java/com.aspose.email/exchangeadvancedsyntaxmailquery/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailQuery](../../com.aspose.email/mailquery)
```
public class ExchangeAdvancedSyntaxMailQuery extends MailQuery
```

表示用于匹配邮箱中多个邮件属性的搜索条件。实现了由 EWS 使用的高级查询语法 (AQS) 搜索。AQS 的描述位于 https://docs.microsoft.com/exchange/client-developer/exchange-web-services/how-to-perform-an-aqs-search-by-using-ews-in-exchange。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ExchangeAdvancedSyntaxMailQuery(String advancedSyntaxQueryString)](#ExchangeAdvancedSyntaxMailQuery-java.lang.String-) | 初始化 [ExchangeAdvancedSyntaxMailQuery](../../com.aspose.email/exchangeadvancedsyntaxmailquery) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(MailQuery other)](#equals-com.aspose.email.MailQuery-) | 指示当前对象是否等于同类型的另一个对象。 |
| [equals(Object obj)](#equals-java.lang.Object-) | 确定指定的 Object 是否等于此实例。 |
| [getClass()](#getClass--) |  |
| [getOrderByString()](#getOrderByString--) | 排序查询字符串。 |
| [getSchema()](#getSchema--) | 此方法已保留，不应使用。 |
| [hashCode()](#hashCode--) | 返回此实例的哈希码。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [readXml(System.Xml.XmlReader reader)](#readXml-com.aspose.ms.System.Xml.XmlReader-) | 从其 XML 表示生成对象。 |
| [toString()](#toString--) | 返回表示此实例的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
| [writeXml(System.Xml.XmlWriter writer)](#writeXml-com.aspose.ms.System.Xml.XmlWriter-) | 将对象转换为其 XML 表示。 |
### ExchangeAdvancedSyntaxMailQuery(String advancedSyntaxQueryString) {#ExchangeAdvancedSyntaxMailQuery-java.lang.String-}
```
public ExchangeAdvancedSyntaxMailQuery(String advancedSyntaxQueryString)
```


初始化 [ExchangeAdvancedSyntaxMailQuery](../../com.aspose.email/exchangeadvancedsyntaxmailquery) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| advancedSyntaxQueryString | java.lang.String | 高级语法查询字符串。 |

### equals(MailQuery other) {#equals-com.aspose.email.MailQuery-}
```
public final boolean equals(MailQuery other)
```


指示当前对象是否等于同类型的另一个对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| other | [MailQuery](../../com.aspose.email/mailquery) | 用于与此对象比较的对象。 |

**Returns:**
boolean - 如果当前对象等于 other 参数则为 true；否则为 false。
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


确定指定的 Object 是否等于此实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | java.lang.Object | 用于与此实例比较的对象。 |

**Returns:**
boolean - 如果指定的对象等于此实例则为 true；否则为 false。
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


排序查询字符串。

**Returns:**
java.lang.String
### getSchema() {#getSchema--}
```
public final System.Xml.XmlSchema getSchema()
```


此方法已保留，不应使用。当实现 IXmlSerializable 接口时，应从此方法返回 null（Visual Basic 中为 Nothing），如果需要指定自定义模式，则应在类上应用 XmlSchemaProviderAttribute。

**Returns:**
com.aspose.ms.System.Xml.XmlSchema - 描述对象的 XML 表示的 XmlSchema，该对象由 M:System.Xml.Serialization.IXmlSerializable.WriteXml(System.Xml.XmlWriter) 方法生成，并由 M:System.Xml.Serialization.IXmlSerializable.ReadXml(System.Xml.XmlReader) 方法消费。
### hashCode() {#hashCode--}
```
public int hashCode()
```


返回此实例的哈希码。

**Returns:**
int - 适用于哈希算法和哈希表等数据结构的此实例的哈希码。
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


从其 XML 表示生成对象。未为 ExchangeAdvancedMailQuery 类实现。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| reader | com.aspose.ms.System.Xml.XmlReader | 用于反序列化对象的 XmlReader 流。 |

### toString() {#toString--}
```
public String toString()
```


返回表示此实例的字符串。

**Returns:**
java.lang.String - 表示此实例的查询字符串。
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### writeXml(System.Xml.XmlWriter writer) {#writeXml-com.aspose.ms.System.Xml.XmlWriter-}
```
public void writeXml(System.Xml.XmlWriter writer)
```


将对象转换为其 XML 表示。未为 ExchangeAdvancedMailQuery 类实现。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| writer | com.aspose.ms.System.Xml.XmlWriter | 对象序列化到的 XmlWriter 流。 |

