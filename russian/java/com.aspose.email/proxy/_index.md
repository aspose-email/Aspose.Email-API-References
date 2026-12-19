---
title: "Proxy"
second_title: "Aspose.Email for Java API Reference"
description: "Базовый клиент‑прокси."
type: docs
weight: 611
url: /ru/java/com.aspose.email/proxy/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public abstract class Proxy implements System.IDisposable
```

Базовый клиент‑прокси.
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
| [getUsername()](#getUsername--) | Имя пользователя для аутентификации прокси |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAddress(String value)](#setAddress-java.lang.String-) | Имя домена или IP‑адрес прокси‑сервера |
| [setPassword(String value)](#setPassword-java.lang.String-) | Пароль для аутентификации прокси |
| [setPort(int value)](#setPort-int-) | Номер порта прокси‑сервера |
| [setUsername(String value)](#setUsername-java.lang.String-) | Имя пользователя для аутентификации прокси |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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

