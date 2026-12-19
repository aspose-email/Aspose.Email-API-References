---
title: "ExchangeClientBase"
second_title: "Aspose.Email for Java API Reference"
description: "Предоставляет абстрактный базовый класс для доступа к серверу MS Exchange."
type: docs
weight: 198
url: /ru/java/com.aspose.email/exchangeclientbase/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.IExchangeClientBase](../../com.aspose.email/iexchangeclientbase)
```
public abstract class ExchangeClientBase implements IExchangeClientBase
```

Предоставляет абстрактный базовый класс для доступа к серверу MS Exchange.
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [dispose()](#dispose--) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCredentials()](#getCredentials--) | Получает или задает учетные данные |
| [getLogFileName()](#getLogFileName--) | Получает или задает имя файла журнала. |
| [getMailboxUri()](#getMailboxUri--) | Получает или задает URI почтового ящика |
| [getProxy()](#getProxy--) | Получает или задает прокси. |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [resetLogSettings()](#resetLogSettings--) | Сбрасывает настройки журналирования к значениям по умолчанию. |
| [setCommonLogFileName(String value)](#setCommonLogFileName-java.lang.String-) | Устанавливает имя файла журнала для всех сеансов. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Получает или задает учетные данные |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | Получает или задает имя файла журнала. |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | Получает или задает URI почтового ящика |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | Получает или задает прокси. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### close() {#close--}
```
public void close()
```




### dispose() {#dispose--}
```
public void dispose()
```


Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов.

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
### getCredentials() {#getCredentials--}
```
public System.Net.ICredentials getCredentials()
```


Получает или задает учетные данные

Значение: ICredentials

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getLogFileName() {#getLogFileName--}
```
public final String getLogFileName()
```


Получает или задает имя файла журнала.

**Returns:**
java.lang.String
### getMailboxUri() {#getMailboxUri--}
```
public String getMailboxUri()
```


Получает или задает URI почтового ящика

Значение: Uri почтового ящика

**Returns:**
java.lang.String
### getProxy() {#getProxy--}
```
public System.Net.WebProxy getProxy()
```


Получает или задает прокси.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getTimeout() {#getTimeout--}
```
public int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

Значение: Тайм-аут в миллисекундах

**Returns:**
int
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public final boolean getUseDateInLogFileName()
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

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




### resetLogSettings() {#resetLogSettings--}
```
public final void resetLogSettings()
```


Сбрасывает настройки журналирования к значениям по умолчанию.

### setCommonLogFileName(String value) {#setCommonLogFileName-java.lang.String-}
```
public static void setCommonLogFileName(String value)
```


Устанавливает имя файла журнала для всех сеансов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String | Имя файла журнала. |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public void setCredentials(System.Net.ICredentials value)
```


Получает или задает учетные данные

Значение: ICredentials

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public final void setLogFileName(String value)
```


Получает или задает имя файла журнала.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMailboxUri(String value) {#setMailboxUri-java.lang.String-}
```
public void setMailboxUri(String value)
```


Получает или задает URI почтового ящика

Значение: Uri почтового ящика

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public void setProxy(System.Net.WebProxy value)
```


Получает или задает прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

Значение: Тайм-аут в миллисекундах

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public final void setUseDateInLogFileName(boolean value)
```


Получает или задает значение, указывающее, следует ли использовать дату в имени файла журнала.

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

