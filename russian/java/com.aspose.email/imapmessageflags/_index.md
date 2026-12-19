---
title: "ImapMessageFlags"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет флаги, связанные с сообщением."
type: docs
weight: 332
url: /ru/java/com.aspose.email/imapmessageflags/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IEquatable
```
public class ImapMessageFlags implements System.IEquatable<ImapMessageFlags>
```

Представляет флаги, связанные с сообщением.
## Методы

| Метод | Описание |
| --- | --- |
| [bitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)](#bitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Реализует оператор &. |
| [bitwiseOr(ImapMessageFlags a, ImapMessageFlags b)](#bitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [bitwiseOr(ImapMessageFlags a, String b)](#bitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-) | Implements the operator | . |
| [bitwiseOr(String a, ImapMessageFlags b)](#bitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [equals(ImapMessageFlags other)](#equals-com.aspose.email.ImapMessageFlags-) | Определяет, равен ли указанный объект текущему объекту. |
| [equals(Object obj)](#equals-java.lang.Object-) | Определяет, равен ли указанный Object этому экземпляру. |
| [getAnswered()](#getAnswered--) | Сообщение было отвечено. |
| [getClass()](#getClass--) |  |
| [getDeleted()](#getDeleted--) | Сообщение помечено как \"удалённое\" для удаления позже командой EXPUNGE. |
| [getDraft()](#getDraft--) | Сообщение помечено как черновик. |
| [getEmpty()](#getEmpty--) | Флаги не установлены |
| [getFlagged()](#getFlagged--) | Сообщение помечено флагом для срочного/особого внимания. |
| [getRecent()](#getRecent--) | Сообщение \"недавно\" поступило в этот почтовый ящик. |
| [hasFlag(ImapMessageFlags what)](#hasFlag-com.aspose.email.ImapMessageFlags-) | Возвращает true, если \"who\" содержит \"flag\" |
| [hashCode()](#hashCode--) | Возвращает хеш-код для этого экземпляра. |
| [isEmpty()](#isEmpty--) | Определяет, пустой ли этот экземпляр. |
| [isRead()](#isRead--) | Сообщение было прочитано. |
| [keyword(String flag)](#keyword-java.lang.String-) | Сообщение помечено пользовательским флагом. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_BitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)](#op-BitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Реализует оператор &. |
| [op_BitwiseOr(ImapMessageFlags a, ImapMessageFlags b)](#op-BitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [op_BitwiseOr(ImapMessageFlags a, String b)](#op-BitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-) | Implements the operator | . |
| [op_BitwiseOr(String a, ImapMessageFlags b)](#op-BitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-) | Implements the operator | . |
| [op_Equality(ImapMessageFlags a, ImapMessageFlags b)](#op-Equality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Реализует оператор ==. |
| [op_Inequality(ImapMessageFlags a, ImapMessageFlags b)](#op-Inequality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-) | Реализует оператор !=. |
| [split()](#split--) | Разделить на массив. |
| [toString()](#toString--) | Возвращает строку, представляющую этот экземпляр. |
| [to_ImapMessageFlags(String type)](#to-ImapMessageFlags-java.lang.String-) | Выполняет неявное преобразование из long в [ImapMessageFlags](../../com.aspose.email/imapmessageflags). |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### bitwiseAnd(ImapMessageFlags a, ImapMessageFlags b) {#bitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags bitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)
```


Реализует оператор &.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### bitwiseOr(ImapMessageFlags a, ImapMessageFlags b) {#bitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags bitwiseOr(ImapMessageFlags a, ImapMessageFlags b)
```


Реализует оператор |.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### bitwiseOr(ImapMessageFlags a, String b) {#bitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-}
```
public static ImapMessageFlags bitwiseOr(ImapMessageFlags a, String b)
```


Реализует оператор |.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | java.lang.String | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### bitwiseOr(String a, ImapMessageFlags b) {#bitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags bitwiseOr(String a, ImapMessageFlags b)
```


Реализует оператор |.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | java.lang.String | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### equals(ImapMessageFlags other) {#equals-com.aspose.email.ImapMessageFlags-}
```
public boolean equals(ImapMessageFlags other)
```


Определяет, равен ли указанный объект текущему объекту.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| other | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Объект для сравнения с текущим объектом. |

**Returns:**
boolean — true, если указанный объект равен текущему объекту; иначе — false.
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Определяет, равен ли указанный Object этому экземпляру.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект для сравнения с этим экземпляром. |

**Returns:**
boolean -  true  если указанный объект равен этому экземпляру; иначе,  false .
### getAnswered() {#getAnswered--}
```
public static ImapMessageFlags getAnswered()
```


Сообщение было отвечено.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDeleted() {#getDeleted--}
```
public static ImapMessageFlags getDeleted()
```


Сообщение помечено как \"удалённое\" для удаления позже командой EXPUNGE.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getDraft() {#getDraft--}
```
public static ImapMessageFlags getDraft()
```


Сообщение помечено как черновик.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getEmpty() {#getEmpty--}
```
public static ImapMessageFlags getEmpty()
```


Флаги не установлены

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getFlagged() {#getFlagged--}
```
public static ImapMessageFlags getFlagged()
```


Сообщение помечено флагом для срочного/особого внимания.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### getRecent() {#getRecent--}
```
public static ImapMessageFlags getRecent()
```


Сообщение \"недавно\" поступило в этот почтовый ящик.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### hasFlag(ImapMessageFlags what) {#hasFlag-com.aspose.email.ImapMessageFlags-}
```
public final boolean hasFlag(ImapMessageFlags what)
```


Возвращает true, если \"who\" содержит \"flag\"

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| what | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Флаги сообщений Imap |

**Returns:**
логический -
### hashCode() {#hashCode--}
```
public int hashCode()
```


Возвращает хеш-код для этого экземпляра.

**Returns:**
int - Хеш-код для этого экземпляра, подходящий для использования в алгоритмах хеширования и структурах данных, таких как хеш-таблица.
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


Определяет, пустой ли этот экземпляр.

**Returns:**
boolean -  true  если этот экземпляр пуст; иначе,  false .
### isRead() {#isRead--}
```
public static ImapMessageFlags isRead()
```


Сообщение было прочитано.

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### keyword(String flag) {#keyword-java.lang.String-}
```
public static ImapMessageFlags keyword(String flag)
```


Сообщение помечено пользовательским флагом.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| флаг | java.lang.String |  |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags)
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_BitwiseAnd(ImapMessageFlags a, ImapMessageFlags b) {#op-BitwiseAnd-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags op_BitwiseAnd(ImapMessageFlags a, ImapMessageFlags b)
```


Реализует оператор &.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_BitwiseOr(ImapMessageFlags a, ImapMessageFlags b) {#op-BitwiseOr-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags op_BitwiseOr(ImapMessageFlags a, ImapMessageFlags b)
```


Реализует оператор |.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_BitwiseOr(ImapMessageFlags a, String b) {#op-BitwiseOr-com.aspose.email.ImapMessageFlags-java.lang.String-}
```
public static ImapMessageFlags op_BitwiseOr(ImapMessageFlags a, String b)
```


Реализует оператор |.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | java.lang.String | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_BitwiseOr(String a, ImapMessageFlags b) {#op-BitwiseOr-java.lang.String-com.aspose.email.ImapMessageFlags-}
```
public static ImapMessageFlags op_BitwiseOr(String a, ImapMessageFlags b)
```


Реализует оператор |.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | java.lang.String | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the operator.
### op_Equality(ImapMessageFlags a, ImapMessageFlags b) {#op-Equality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static boolean op_Equality(ImapMessageFlags a, ImapMessageFlags b)
```


Реализует оператор ==.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
boolean - Результат оператора.
### op_Inequality(ImapMessageFlags a, ImapMessageFlags b) {#op-Inequality-com.aspose.email.ImapMessageFlags-com.aspose.email.ImapMessageFlags-}
```
public static boolean op_Inequality(ImapMessageFlags a, ImapMessageFlags b)
```


Реализует оператор !=.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| a | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Первый набор флагов IMAP‑сообщения. |
| b | [ImapMessageFlags](../../com.aspose.email/imapmessageflags) | Второй набор флагов сообщений imap. |

**Returns:**
boolean - Результат оператора.
### split() {#split--}
```
public final ImapMessageFlags[] split()
```


Разделить на массив.

**Returns:**
com.aspose.email.ImapMessageFlags[]
### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую этот экземпляр.

**Returns:**
java.lang.String - Строка, представляющая этот экземпляр.
### to_ImapMessageFlags(String type) {#to-ImapMessageFlags-java.lang.String-}
```
public static ImapMessageFlags to_ImapMessageFlags(String type)
```


Выполняет неявное преобразование из long в [ImapMessageFlags](../../com.aspose.email/imapmessageflags).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| тип | java.lang.String | Значение типа. |

**Returns:**
[ImapMessageFlags](../../com.aspose.email/imapmessageflags) - The result of the conversion.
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

