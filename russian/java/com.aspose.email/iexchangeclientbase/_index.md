---
title: "IExchangeClientBase"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет интерфейс базовых клиентов Exchange."
type: docs
weight: 778
url: /ru/java/com.aspose.email/iexchangeclientbase/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public interface IExchangeClientBase extends System.IDisposable, Closeable
```

Представляет интерфейс базовых клиентов Exchange.
## Методы

| Метод | Описание |
| --- | --- |
| [close()](#close--) |  |
| [getCredentials()](#getCredentials--) | Получает или задает учетные данные. |
| [getProxy()](#getProxy--) | Получает или задает прокси. |
| [getTimeout()](#getTimeout--) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Получает или задает учетные данные. |
| [setProxy(System.Net.WebProxy value)](#setProxy-com.aspose.ms.System.Net.WebProxy-) | Получает или задает прокси. |
| [setTimeout(int value)](#setTimeout-int-) | Получает или задает количество миллисекунд ожидания до истечения времени операции. |
### close() {#close--}
```
public abstract void close()
```




### getCredentials() {#getCredentials--}
```
public abstract System.Net.ICredentials getCredentials()
```


Получает или задает учетные данные.

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getProxy() {#getProxy--}
```
public abstract System.Net.WebProxy getProxy()
```


Получает или задает прокси.

**Returns:**
com.aspose.ms.System.Net.WebProxy
### getTimeout() {#getTimeout--}
```
public abstract int getTimeout()
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Returns:**
int
### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public abstract void setCredentials(System.Net.ICredentials value)
```


Получает или задает учетные данные.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setProxy(System.Net.WebProxy value) {#setProxy-com.aspose.ms.System.Net.WebProxy-}
```
public abstract void setProxy(System.Net.WebProxy value)
```


Получает или задает прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.WebProxy |  |

### setTimeout(int value) {#setTimeout-int-}
```
public abstract void setTimeout(int value)
```


Получает или задает количество миллисекунд ожидания до истечения времени операции. Значение по умолчанию — 100 000 миллисекунд (100 секунд).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

