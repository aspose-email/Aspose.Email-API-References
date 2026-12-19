---
title: "HttpProxy"
second_title: "Aspose.Email for Java API Reference"
description: "Клиент HTTP‑прокси."
type: docs
weight: 316
url: /ru/java/com.aspose.email/httpproxy/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.Proxy](../../com.aspose.email/proxy)

**All Implemented Interfaces:**
com.aspose.ms.System.Net.IWebProxy
```
public class HttpProxy extends Proxy implements System.Net.IWebProxy
```

Клиент HTTP‑прокси.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [HttpProxy(String address, int port)](#HttpProxy-java.lang.String-int-) | Инициализирует новый экземпляр класса [HttpProxy](../../com.aspose.email/httpproxy) для подключения к прокси‑серверу без аутентификации. |
| [HttpProxy(String address, int port, String username, String password)](#HttpProxy-java.lang.String-int-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [HttpProxy](../../com.aspose.email/httpproxy) для подключения к прокси‑серверу с указанным именем пользователя и паролем. |
## Методы

| Метод | Описание |
| --- | --- |
| [dispose()](#dispose--) | Уничтожает этот экземпляр и запрашивает закрытие базового TCP‑соединения. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | Имя домена или IP‑адрес прокси‑сервера |
| [getClass()](#getClass--) |  |
| [getCredentials()](#getCredentials--) | Учётные данные для отправки на прокси‑сервер для аутентификации. |
| [getPassword()](#getPassword--) | Пароль для аутентификации прокси |
| [getPort()](#getPort--) | Номер порта прокси‑сервера |
| [getProxy(System.Uri destination)](#getProxy-com.aspose.ms.System.Uri-) |  |
| [getProxy(URI destination)](#getProxy-java.net.URI-) | Возвращает URI прокси. |
| [getStream(String address, int port)](#getStream-java.lang.String-int-) | Возвращает настроенный сетевой поток для передачи данных к требуемому хосту через прокси‑сервер. |
| [getSupportedAuthenticationMethods()](#getSupportedAuthenticationMethods--) | Поддерживаемые методы аутентификации для подключения к HTTP‑прокси. |
| [getUsername()](#getUsername--) | Имя пользователя для аутентификации прокси |
| [hashCode()](#hashCode--) |  |
| [isBypassed(System.Uri host)](#isBypassed-com.aspose.ms.System.Uri-) |  |
| [isBypassed(URI host)](#isBypassed-java.net.URI-) | Указывает, что прокси не должен использоваться для указанного хоста. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | Имя домена или IP‑адрес прокси‑сервера |
| [setCredentials(System.Net.ICredentials value)](#setCredentials-com.aspose.ms.System.Net.ICredentials-) | Учётные данные для отправки на прокси‑сервер для аутентификации. |
| [setPassword(String value)](#setPassword-java.lang.String-) | Пароль для аутентификации прокси |
| [setPort(int value)](#setPort-int-) | Номер порта прокси‑сервера |
| [setSupportedAuthenticationMethods(byte value)](#setSupportedAuthenticationMethods-byte-) | Поддерживаемые методы аутентификации для подключения к HTTP‑прокси. |
| [setUpStream(System.IO.Stream stream, String address, int port)](#setUpStream-com.aspose.ms.System.IO.Stream-java.lang.String-int-) | Настраивает прокси‑сервер для передачи данных целевому хосту. |
| [setUsername(String value)](#setUsername-java.lang.String-) | Имя пользователя для аутентификации прокси |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### HttpProxy(String address, int port) {#HttpProxy-java.lang.String-int-}
```
public HttpProxy(String address, int port)
```


Инициализирует новый экземпляр класса [HttpProxy](../../com.aspose.email/httpproxy) для подключения к прокси‑серверу без аутентификации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| адрес | java.lang.String | Имя домена или IP‑адрес прокси |
| порт | int | Номер порта прокси |

### HttpProxy(String address, int port, String username, String password) {#HttpProxy-java.lang.String-int-java.lang.String-java.lang.String-}
```
public HttpProxy(String address, int port, String username, String password)
```


Инициализирует новый экземпляр класса [HttpProxy](../../com.aspose.email/httpproxy) для подключения к прокси‑серверу с указанным именем пользователя и паролем.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| адрес | java.lang.String | Имя домена или IP‑адрес прокси |
| порт | int | Номер порта прокси |
| username | java.lang.String | Имя пользователя для аутентификации |
| пароль | java.lang.String | Пароль для аутентификации |

### dispose() {#dispose--}
```
public void dispose()
```


Уничтожает этот экземпляр и запрашивает закрытие базового TCP‑соединения.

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
### getAddress() {#getAddress--}
```
public final String getAddress()
```


Имя домена или IP‑адрес прокси‑сервера

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCredentials() {#getCredentials--}
```
public final System.Net.ICredentials getCredentials()
```


Учётные данные для отправки на прокси‑сервер для аутентификации.

**Returns:**
com.aspose.ms.System.Net.ICredentials
### getPassword() {#getPassword--}
```
public final String getPassword()
```


Пароль для аутентификации прокси

**Returns:**
java.lang.String
### getPort() {#getPort--}
```
public final int getPort()
```


Номер порта прокси‑сервера

**Returns:**
int
### getProxy(System.Uri destination) {#getProxy-com.aspose.ms.System.Uri-}
```
public System.Uri getProxy(System.Uri destination)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| назначение | com.aspose.ms.System.Uri |  |

**Returns:**
com.aspose.ms.System.Uri
### getProxy(URI destination) {#getProxy-java.net.URI-}
```
public URI getProxy(URI destination)
```


Возвращает URI прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| назначение | java.net.URI | Объект System.Uri, указывающий запрашиваемый интернет‑ресурс. |

**Returns:**
java.net.URI — экземпляр System.Uri, содержащий URI прокси, используемого для обращения к назначению.
### getStream(String address, int port) {#getStream-java.lang.String-int-}
```
public System.IO.Stream getStream(String address, int port)
```


Возвращает настроенный сетевой поток для передачи данных к требуемому хосту через прокси‑сервер.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| адрес | java.lang.String | Имя домена хоста, к которому мы хотим подключиться |
| порт | int | Номер порта хоста, к которому мы хотим подключиться |

**Returns:**
com.aspose.ms.System.IO.Stream — Возвращает настроенный сетевой поток для подключения к требуемому хосту через прокси‑сервер.
### getSupportedAuthenticationMethods() {#getSupportedAuthenticationMethods--}
```
public final byte getSupportedAuthenticationMethods()
```


Поддерживаемые методы аутентификации для подключения к HTTP‑прокси.

**Returns:**
байт
### getUsername() {#getUsername--}
```
public final String getUsername()
```


Имя пользователя для аутентификации прокси

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isBypassed(System.Uri host) {#isBypassed-com.aspose.ms.System.Uri-}
```
public boolean isBypassed(System.Uri host)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | com.aspose.ms.System.Uri |  |

**Returns:**
boolean
### isBypassed(URI host) {#isBypassed-java.net.URI-}
```
public boolean isBypassed(URI host)
```


Указывает, что прокси не должен использоваться для указанного хоста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| хост | java.net.URI | System.Uri хоста, для которого проверяется использование прокси. |

**Returns:**
boolean — true, если прокси‑сервер не должен использоваться для хоста; иначе false.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Имя домена или IP‑адрес прокси‑сервера

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCredentials(System.Net.ICredentials value) {#setCredentials-com.aspose.ms.System.Net.ICredentials-}
```
public final void setCredentials(System.Net.ICredentials value)
```


Учётные данные для отправки на прокси‑сервер для аутентификации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Net.ICredentials |  |

### setPassword(String value) {#setPassword-java.lang.String-}
```
public final void setPassword(String value)
```


Пароль для аутентификации прокси

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPort(int value) {#setPort-int-}
```
public final void setPort(int value)
```


Номер порта прокси‑сервера

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSupportedAuthenticationMethods(byte value) {#setSupportedAuthenticationMethods-byte-}
```
public final void setSupportedAuthenticationMethods(byte value)
```


Поддерживаемые методы аутентификации для подключения к HTTP‑прокси.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | байт |  |

### setUpStream(System.IO.Stream stream, String address, int port) {#setUpStream-com.aspose.ms.System.IO.Stream-java.lang.String-int-}
```
public void setUpStream(System.IO.Stream stream, String address, int port)
```


Настраивает прокси‑сервер для передачи данных целевому хосту.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| stream | com.aspose.ms.System.IO.Stream | Поток, подключённый к прокси‑серверу. |
| адрес | java.lang.String | Сетевой адрес целевого хоста, к которому мы хотим подключиться |
| порт | int | Номер порта целевого хоста, к которому мы хотим подключиться |

### setUsername(String value) {#setUsername-java.lang.String-}
```
public final void setUsername(String value)
```


Имя пользователя для аутентификации прокси

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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

