---
title: "TemplateEngine"
second_title: "Aspose.Email for Java API Reference"
description: "Этот класс использует указанный шаблон для создания сообщений E-Mail."
type: docs
weight: 705
url: /ru/java/com.aspose.email/templateengine/
---

**Inheritance:**
java.lang.Object
```
public final class TemplateEngine
```

Этот класс использует указанный шаблон для создания сообщений E-Mail.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [TemplateEngine(String fileName)](#TemplateEngine-java.lang.String-) | Инициализирует новый экземпляр класса [TemplateEngine](../../com.aspose.email/templateengine). |
| [TemplateEngine(MailMessage templateMessage)](#TemplateEngine-com.aspose.email.MailMessage-) | Инициализирует новый экземпляр класса [TemplateEngine](../../com.aspose.email/templateengine). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getTemplateFields()](#getTemplateFields--) | Получить список имён полей шаблона. |
| [hashCode()](#hashCode--) |  |
| [instantiate(DataRowCollection rows)](#instantiate-com.aspose.email.DataRowCollection-) | Создаёт экземпляр шаблона, используя DataRowCollection в качестве источника данных. |
| [instantiate(DataRowCollection rows, DataColumnMappingCollection mappings)](#instantiate-com.aspose.email.DataRowCollection-com.aspose.email.DataColumnMappingCollection-) | Создаёт экземпляр шаблона, используя DataRowCollection в качестве источника данных. |
| [instantiate(DataTable table)](#instantiate-com.aspose.email.DataTable-) | Создаёт экземпляр шаблона, используя DataTable в качестве источника данных. |
| [instantiate(DataTable table, DataColumnMappingCollection mappings)](#instantiate-com.aspose.email.DataTable-com.aspose.email.DataColumnMappingCollection-) | Создаёт экземпляр шаблона, используя DataTable в качестве источника данных. |
| [instantiate(IDataReader reader)](#instantiate-com.aspose.email.IDataReader-) | Создаёт экземпляр шаблона, используя IDataReader в качестве источника данных. |
| [isRoutineRegistered(String name)](#isRoutineRegistered-java.lang.String-) | Определяет, зарегистрировано ли имя процедуры шаблона в движке шаблонов. |
| [merge(DataRow row)](#merge-com.aspose.email.DataRow-) | Объединить исходный DataRow с шаблоном. |
| [merge(MailMessage source)](#merge-com.aspose.email.MailMessage-) | Объединить исходный MailMessage с шаблоном |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [registerRoutine(String name, TemplateRoutine routine)](#registerRoutine-java.lang.String-com.aspose.email.TemplateRoutine-) | Регистрирует процедуру шаблона в движке шаблонов. |
| [reset()](#reset--) | Сбрасывает этот экземпляр. |
| [toString()](#toString--) |  |
| [unregisterRoutine(String name)](#unregisterRoutine-java.lang.String-) | Отменить регистрацию процедуры шаблона из движка шаблонов по имени. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TemplateEngine(String fileName) {#TemplateEngine-java.lang.String-}
```
public TemplateEngine(String fileName)
```


Инициализирует новый экземпляр класса [TemplateEngine](../../com.aspose.email/templateengine).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | java.lang.String | Имя файла. |

### TemplateEngine(MailMessage templateMessage) {#TemplateEngine-com.aspose.email.MailMessage-}
```
public TemplateEngine(MailMessage templateMessage)
```


Инициализирует новый экземпляр класса [TemplateEngine](../../com.aspose.email/templateengine).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| templateMessage | [MailMessage](../../com.aspose.email/mailmessage) | Сообщение шаблона. |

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
### getTemplateFields() {#getTemplateFields--}
```
public final System.Collections.Generic.IGenericEnumerable<String> getTemplateFields()
```


Получить список имён полей шаблона.

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Список имён полей шаблона.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### instantiate(DataRowCollection rows) {#instantiate-com.aspose.email.DataRowCollection-}
```
public final MailMessageCollection instantiate(DataRowCollection rows)
```


Создаёт экземпляр шаблона, используя DataRowCollection в качестве источника данных.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rows | [DataRowCollection](../../com.aspose.email/datarowcollection) | Коллекция DataRowCollection, содержащая исходные данные для создания шаблона. |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A MailMessageCollection that generated by the template and the datasource.
### instantiate(DataRowCollection rows, DataColumnMappingCollection mappings) {#instantiate-com.aspose.email.DataRowCollection-com.aspose.email.DataColumnMappingCollection-}
```
public final MailMessageCollection instantiate(DataRowCollection rows, DataColumnMappingCollection mappings)
```


Создаёт экземпляр шаблона, используя DataRowCollection в качестве источника данных.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| rows | [DataRowCollection](../../com.aspose.email/datarowcollection) | Коллекция DataRowCollection, содержащая исходные данные для создания шаблона. |
| mappings | [DataColumnMappingCollection](../../com.aspose.email/datacolumnmappingcollection) | Коллекция IColumnMappingCollection, представляющая сопоставление между исходным столбцом в источнике данных и целевым полем в шаблоне. |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A MailMessageCollection that generated by the template and the datasource.
### instantiate(DataTable table) {#instantiate-com.aspose.email.DataTable-}
```
public final MailMessageCollection instantiate(DataTable table)
```


Создаёт экземпляр шаблона, используя DataTable в качестве источника данных.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| table | [DataTable](../../com.aspose.email/datatable) | Таблица DataTable, содержащая исходные данные для создания шаблона. |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A MailMessageCollection that generated by the template and the datasource.
### instantiate(DataTable table, DataColumnMappingCollection mappings) {#instantiate-com.aspose.email.DataTable-com.aspose.email.DataColumnMappingCollection-}
```
public final MailMessageCollection instantiate(DataTable table, DataColumnMappingCollection mappings)
```


Создаёт экземпляр шаблона, используя DataTable в качестве источника данных.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| table | [DataTable](../../com.aspose.email/datatable) | Таблица DataTable, содержащая исходные данные для создания шаблона. |
| mappings | [DataColumnMappingCollection](../../com.aspose.email/datacolumnmappingcollection) | Коллекция IColumnMappingCollection, представляющая сопоставление между исходным столбцом в DataTable и целевым полем в шаблоне. |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A MailMessageCollection that generated by the template and the datasource.
### instantiate(IDataReader reader) {#instantiate-com.aspose.email.IDataReader-}
```
public final MailMessageCollection instantiate(IDataReader reader)
```


Создаёт экземпляр шаблона, используя IDataReader в качестве источника данных.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| reader | [IDataReader](../../com.aspose.email/idatareader) | IDataReader, который будет предоставлять исходные данные для создания шаблона. |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A MailMessageCollection that generated by the template and the datasource.
### isRoutineRegistered(String name) {#isRoutineRegistered-java.lang.String-}
```
public final boolean isRoutineRegistered(String name)
```


Определяет, зарегистрировано ли имя процедуры шаблона в движке шаблонов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя, используемое для регистрации процедуры шаблона. |

**Returns:**
boolean - Возвращает True, если имя зарегистрировано в движке шаблонов, иначе возвращает False.
### merge(DataRow row) {#merge-com.aspose.email.DataRow-}
```
public final MailMessage merge(DataRow row)
```


Объединить исходный DataRow с шаблоном.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| row | [DataRow](../../com.aspose.email/datarow) | Исходный DataRow. |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The MailMessage merged with template.
### merge(MailMessage source) {#merge-com.aspose.email.MailMessage-}
```
public final MailMessage merge(MailMessage source)
```


Объединить исходный MailMessage с шаблоном

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| source | [MailMessage](../../com.aspose.email/mailmessage) | Исходный MailMessage |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - The MailMessage merged with template
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### registerRoutine(String name, TemplateRoutine routine) {#registerRoutine-java.lang.String-com.aspose.email.TemplateRoutine-}
```
public final void registerRoutine(String name, TemplateRoutine routine)
```


Регистрирует процедуру шаблона в движке шаблонов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя функции. |
| routine | [TemplateRoutine](../../com.aspose.email/templateroutine) | Делегат, обрабатывающий данные |

### reset() {#reset--}
```
public final void reset()
```


Сбрасывает этот экземпляр.

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### unregisterRoutine(String name) {#unregisterRoutine-java.lang.String-}
```
public final void unregisterRoutine(String name)
```


Отменить регистрацию процедуры шаблона из движка шаблонов по имени.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | java.lang.String | Имя, используемое для отмены регистрации процедуры шаблона. |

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

