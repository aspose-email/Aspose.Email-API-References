---
title: "SpamAnalyzer"
second_title: "Aspose.Email for Java API Reference"
description: "Класс, позволяющий приложениям обнаруживать спам‑сообщения с помощью самобучающегося байесовского фильтра."
type: docs
weight: 686
url: /ru/java/com.aspose.email/spamanalyzer/
---

**Inheritance:**
java.lang.Object
```
public class SpamAnalyzer
```

Класс, позволяющий приложениям обнаруживать спам‑сообщения с помощью самобучающегося байесовского фильтра.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SpamAnalyzer()](#SpamAnalyzer--) | Создайте новый экземпляр класса [SpamAnalyzer](../../com.aspose.email/spamanalyzer). |
| [SpamAnalyzer(InputStream stream)](#SpamAnalyzer-java.io.InputStream-) | Создайте новый экземпляр класса [SpamAnalyzer](../../com.aspose.email/spamanalyzer). |
| [SpamAnalyzer(String filePath)](#SpamAnalyzer-java.lang.String-) | Создайте новый экземпляр класса [SpamAnalyzer](../../com.aspose.email/spamanalyzer). |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [loadDatabase(InputStream stream)](#loadDatabase-java.io.InputStream-) | Загружает базу данных Байесовского фильтра из потока. |
| [loadDatabase(String filePath)](#loadDatabase-java.lang.String-) | Загружает базу данных Байесовского фильтра из файла. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [reset()](#reset--) | Очищает всю статистику (Байесовская база данных). |
| [saveDatabase(OutputStream stream)](#saveDatabase-java.io.OutputStream-) | Сохраняет Байесовскую базу данных в поток. |
| [saveDatabase(String filePath)](#saveDatabase-java.lang.String-) | Сохраняет Байесовскую базу данных в файл. |
| [test(MailMessage message)](#test-com.aspose.email.MailMessage-) | Анализирует сообщение и возвращает вероятность того, что сообщение является спамом. |
| [toString()](#toString--) |  |
| [trainFilter(MailMessage message, boolean isSpam)](#trainFilter-com.aspose.email.MailMessage-boolean-) | Обучается на указанном сообщении как на спаме или не‑спаме. |
| [trainFilter(MailMessage[] ham, MailMessage[] spam)](#trainFilter-com.aspose.email.MailMessage---com.aspose.email.MailMessage---) | Обучается на указанных сообщениях как на спаме или не‑спаме. |
| [trainFilter(String text, boolean isSpam)](#trainFilter-java.lang.String-boolean-) | Обучается на указанной строке как на спаме или не‑спаме. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SpamAnalyzer() {#SpamAnalyzer--}
```
public SpamAnalyzer()
```


Создайте новый экземпляр класса [SpamAnalyzer](../../com.aspose.email/spamanalyzer).

### SpamAnalyzer(InputStream stream) {#SpamAnalyzer-java.io.InputStream-}
```
public SpamAnalyzer(InputStream stream)
```


Создайте новый экземпляр класса [SpamAnalyzer](../../com.aspose.email/spamanalyzer).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Входной поток, содержащий Байесовскую базу данных. |

### SpamAnalyzer(String filePath) {#SpamAnalyzer-java.lang.String-}
```
public SpamAnalyzer(String filePath)
```


Создайте новый экземпляр класса [SpamAnalyzer](../../com.aspose.email/spamanalyzer).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Полный или относительный путь к файлу, содержащему Байесовскую базу данных. |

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
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### loadDatabase(InputStream stream) {#loadDatabase-java.io.InputStream-}
```
public final void loadDatabase(InputStream stream)
```


Загружает базу данных Байесовского фильтра из потока.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.InputStream | Входной поток, содержащий Байесовскую базу данных. |

### loadDatabase(String filePath) {#loadDatabase-java.lang.String-}
```
public final void loadDatabase(String filePath)
```


Загружает базу данных Байесовского фильтра из файла.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Полный или относительный путь к файлу, содержащему Байесовскую базу данных. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### reset() {#reset--}
```
public final void reset()
```


Очищает всю статистику (Байесовская база данных).

### saveDatabase(OutputStream stream) {#saveDatabase-java.io.OutputStream-}
```
public final void saveDatabase(OutputStream stream)
```


Сохраняет Байесовскую базу данных в поток.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | java.io.OutputStream | Выходной поток, содержащий Байесовскую базу данных. |

### saveDatabase(String filePath) {#saveDatabase-java.lang.String-}
```
public final void saveDatabase(String filePath)
```


Сохраняет Байесовскую базу данных в файл.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | java.lang.String | Полный или относительный путь к файлу, содержащему Байесовскую базу данных. |

### test(MailMessage message) {#test-com.aspose.email.MailMessage-}
```
public final double test(MailMessage message)
```


Анализирует сообщение и возвращает вероятность того, что сообщение является спамом.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | MailMessage для тестирования вероятности того, что сообщение является спамом. |

**Returns:**
double - Значение типа double в диапазоне 0‑1, где 0 соответствует «определённо не спам» (0 % вероятности спама), а 1 соответствует «определённо спам» (100 % вероятности спама).
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### trainFilter(MailMessage message, boolean isSpam) {#trainFilter-com.aspose.email.MailMessage-boolean-}
```
public final void trainFilter(MailMessage message, boolean isSpam)
```


Обучается на указанном сообщении как на спаме или не‑спаме.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | Ссылка на объект MailMessage, представляющий сообщение для обучения Байесовского фильтра. |
| isSpam | boolean | True, если сообщение является спамом; false, если это легитимное сообщение. |

### trainFilter(MailMessage[] ham, MailMessage[] spam) {#trainFilter-com.aspose.email.MailMessage---com.aspose.email.MailMessage---}
```
public final void trainFilter(MailMessage[] ham, MailMessage[] spam)
```


Обучается на указанных сообщениях как на спаме или не‑спаме.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| ham | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Массив объектов MailMessage, которые являются не‑спамом для обучения Байесовского фильтра. |
| spam | [MailMessage\[\]](../../com.aspose.email/mailmessage) | Массив объектов MailMessage, которые являются спамом для обучения Байесовского фильтра. |

### trainFilter(String text, boolean isSpam) {#trainFilter-java.lang.String-boolean-}
```
public final void trainFilter(String text, boolean isSpam)
```


Обучается на указанной строке как на спаме или не‑спаме.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | java.lang.String | Строковое значение для обучения байесовского фильтра. |
| isSpam | boolean | Истина, если указанный текст является спамом; ложь, если это легитимный текст. |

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

