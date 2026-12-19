---
title: "SocksProxy"
second_title: "Aspose.Email for Java API Reference"
description: "Клиент SOCKS‑прокси."
type: docs
weight: 682
url: /ru/java/com.aspose.email/socksproxy/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.Proxy](../../com.aspose.email/proxy)
```
public class SocksProxy extends Proxy
```

Клиент SOCKS‑прокси. Поддерживаемые версии протокола — SOCKS4 и SOCKS5.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [SocksProxy(String address, int port)](#SocksProxy-java.lang.String-int-) | Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS4 без аутентификации. |
| [SocksProxy(String address, int port, byte version)](#SocksProxy-java.lang.String-int-byte-) | Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS4 или SOCKS5 без аутентификации. |
| [SocksProxy(String address, int port, String userID)](#SocksProxy-java.lang.String-int-java.lang.String-) | Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS4 без аутентификации. |
| [SocksProxy(String address, int port, String username, String password)](#SocksProxy-java.lang.String-int-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS5 с указанными именем пользователя и паролем. |
## Методы

| Метод | Описание |
| --- | --- |
| [dispose()](#dispose--) | Уничтожает этот экземпляр и запрашивает закрытие базового TCP‑соединения. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAddress()](#getAddress--) | Имя домена или IP‑адрес прокси‑сервера |
| [getClass()](#getClass--) |  |
| [getPassword()](#getPassword--) | Пароль для аутентификации прокси |
| [getPort()](#getPort--) | Номер порта прокси‑сервера |
| [getStream(String address, int port)](#getStream-java.lang.String-int-) | Возвращает настроенный сетевой поток для передачи данных к требуемому хосту через прокси‑сервер. |
| [getSupportedAuthenticationMethods()](#getSupportedAuthenticationMethods--) | Поддерживаемые методы аутентификации для подключения к SOCKS‑серверу |
| [getUsername()](#getUsername--) | Имя пользователя для аутентификации прокси |
| [getVersion()](#getVersion--) | Требуемая версия сервера SOCKS. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | Имя домена или IP‑адрес прокси‑сервера |
| [setPassword(String value)](#setPassword-java.lang.String-) | Пароль для аутентификации прокси |
| [setPort(int value)](#setPort-int-) | Номер порта прокси‑сервера |
| [setSupportedAuthenticationMethods(byte value)](#setSupportedAuthenticationMethods-byte-) | Поддерживаемые методы аутентификации для подключения к SOCKS‑серверу |
| [setUpStream(System.IO.Stream stream, String address, int port)](#setUpStream-com.aspose.ms.System.IO.Stream-java.lang.String-int-) | Настраивает прокси‑сервер для передачи данных целевому хосту. |
| [setUsername(String value)](#setUsername-java.lang.String-) | Имя пользователя для аутентификации прокси |
| [setVersion(byte value)](#setVersion-byte-) | Требуемая версия сервера SOCKS. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SocksProxy(String address, int port) {#SocksProxy-java.lang.String-int-}
```
public SocksProxy(String address, int port)
```


Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS4 без аутентификации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| адрес | java.lang.String | Имя домена или IP‑адрес прокси |
| порт | int | Номер порта прокси |

### SocksProxy(String address, int port, byte version) {#SocksProxy-java.lang.String-int-byte-}
```
public SocksProxy(String address, int port, byte version)
```


Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS4 или SOCKS5 без аутентификации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| адрес | java.lang.String | Имя домена или IP‑адрес прокси |
| порт | int | Номер порта прокси |
| версия | байт | Требуемая версия сервера SOCKS. |

### SocksProxy(String address, int port, String userID) {#SocksProxy-java.lang.String-int-java.lang.String-}
```
public SocksProxy(String address, int port, String userID)
```


Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS4 без аутентификации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| адрес | java.lang.String | Имя домена или IP‑адрес прокси |
| порт | int | Номер порта прокси |
| userID | java.lang.String | UserID для протокола идентификации Socks4 (RFC 1413) |

### SocksProxy(String address, int port, String username, String password) {#SocksProxy-java.lang.String-int-java.lang.String-java.lang.String-}
```
public SocksProxy(String address, int port, String username, String password)
```


Инициализирует новый экземпляр класса [SocksProxy](../../com.aspose.email/socksproxy) для подключения к серверу SOCKS5 с указанными именем пользователя и паролем.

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


Поддерживаемые методы аутентификации для подключения к SOCKS‑серверу

**Returns:**
байт
### getUsername() {#getUsername--}
```
public final String getUsername()
```


Имя пользователя для аутентификации прокси

**Returns:**
java.lang.String
### getVersion() {#getVersion--}
```
public final byte getVersion()
```


Требуемая версия сервера SOCKS.

**Returns:**
байт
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




### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Имя домена или IP‑адрес прокси‑сервера

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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


Поддерживаемые методы аутентификации для подключения к SOCKS‑серверу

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

### setVersion(byte value) {#setVersion-byte-}
```
public final void setVersion(byte value)
```


Требуемая версия сервера SOCKS.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | байт |  |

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

