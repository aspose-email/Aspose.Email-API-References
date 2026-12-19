---
title: "SortConditions"
second_title: "Aspose.Email for Java API Reference"
description: "Предоставляет условия поиска для расширения SORT."
type: docs
weight: 684
url: /ru/java/com.aspose.email/sortconditions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseSearchConditions](../../com.aspose.email/basesearchconditions)
```
public final class SortConditions extends BaseSearchConditions
```

Предоставляет условия поиска для расширения SORT. Совместим с расширением SORT IMAP, описанным по адресу https://tools.ietf.org/html/rfc5256
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SortConditions()](#SortConditions--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCharset()](#getCharset--) | Получает или задает набор символов. |
| [getClass()](#getClass--) |  |
| [getReverseBy()](#getReverseBy--) | Получает или задает критерий обратной сортировки. При последующем указании другого критерия сортировки, эффект будет применён к этому критерию, но в обратном (по убыванию) порядке. |
| [getSince()](#getSince--) | Получает или задает дату сообщения, с которой критерии поиска соответствуют. |
| [getSortBy()](#getSortBy--) | Получает или задает критерий сортировки |
| [getText()](#getText--) | Получает или задает текст темы. |
| [getUseUId()](#getUseUId--) | Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCharset(String value)](#setCharset-java.lang.String-) | Получает или задает набор символов. |
| [setReverseBy(int value)](#setReverseBy-int-) | Получает или задает критерий обратной сортировки. При последующем указании другого критерия сортировки, эффект будет применён к этому критерию, но в обратном (по убыванию) порядке. |
| [setSince(Date value)](#setSince-java.util.Date-) | Получает или задает дату сообщения, с которой критерии поиска соответствуют. |
| [setSortBy(int value)](#setSortBy-int-) | Получает или задает критерий сортировки |
| [setText(String value)](#setText-java.lang.String-) | Получает или задает текст темы. |
| [setUseUId(boolean value)](#setUseUId-boolean-) | Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SortConditions() {#SortConditions--}
```
public SortConditions()
```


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
### getCharset() {#getCharset--}
```
public final String getCharset()
```


Получает или задает набор символов. Указывает набор символов строк, которые появляются в критериях поиска.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getReverseBy() {#getReverseBy--}
```
public final int getReverseBy()
```


Получает или задает критерий обратной сортировки. При последующем указании другого критерия сортировки, эффект будет применён к этому критерию, но в обратном (по убыванию) порядке. Примечание: REVERSE меняет порядок только одного критерия и не влияет на неявный критерий сортировки по "номер последовательности", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не эквивалентна обратному упорядочиванию сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE против REVERSE SUBJECT REVERSE DATE. Как правило, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering") выполнить обратную сортировку результатов на клиенте, а не отправлять новый запрос SORT.

**Returns:**
int
### getSince() {#getSince--}
```
public final Date getSince()
```


Получает или задает дату сообщения, с которой критерии поиска соответствуют.

**Returns:**
java.util.Date
### getSortBy() {#getSortBy--}
```
public final int getSortBy()
```


Получает или задает критерий сортировки

**Returns:**
int
### getText() {#getText--}
```
public final String getText()
```


Получает или задает текст темы.

**Returns:**
java.lang.String
### getUseUId() {#getUseUId--}
```
public final boolean getUseUId()
```


Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений.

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




### setCharset(String value) {#setCharset-java.lang.String-}
```
public final void setCharset(String value)
```


Получает или задает набор символов. Указывает набор символов строк, которые появляются в критериях поиска.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setReverseBy(int value) {#setReverseBy-int-}
```
public final void setReverseBy(int value)
```


Получает или задает критерий обратной сортировки. При последующем указании другого критерия сортировки, эффект будет применён к этому критерию, но в обратном (по убыванию) порядке. Примечание: REVERSE меняет порядок только одного критерия и не влияет на неявный критерий сортировки по "номер последовательности", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не эквивалентна обратному упорядочиванию сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE против REVERSE SUBJECT REVERSE DATE. Как правило, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering") выполнить обратную сортировку результатов на клиенте, а не отправлять новый запрос SORT.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSince(Date value) {#setSince-java.util.Date-}
```
public final void setSince(Date value)
```


Получает или задает дату сообщения, с которой критерии поиска соответствуют.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setSortBy(int value) {#setSortBy-int-}
```
public final void setSortBy(int value)
```


Получает или задает критерий сортировки

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


Получает или задает текст темы.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseUId(boolean value) {#setUseUId-boolean-}
```
public final void setUseUId(boolean value)
```


Получает или задает значение, указывающее, возвращает ли метод поиска номера последовательностей или UID сообщений.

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

