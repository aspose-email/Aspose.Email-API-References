---
title: "PemReader"
second_title: "Aspose.Email for Java API Reference"
description: "Читатель формата PEM."
type: docs
weight: 584
url: /ru/java/com.aspose.email/pemreader/
---

**Inheritance:**
java.lang.Object
```
public class PemReader
```

Читатель формата PEM.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [PemReader()](#PemReader--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getPrivateKey(InputStream pem)](#getPrivateKey-java.io.InputStream-) | Читает закрытый ключ из потока |
| [getPrivateKey(String pemFile)](#getPrivateKey-java.lang.String-) | Читает закрытый ключ из PEM-файла |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### PemReader() {#PemReader--}
```
public PemReader()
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getPrivateKey(InputStream pem) {#getPrivateKey-java.io.InputStream-}
```
public static PrivateKey getPrivateKey(InputStream pem)
```


Читает закрытый ключ из потока

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pem | java.io.InputStream | Поток для чтения |

**Returns:**
java.security.PrivateKey — сертификат, который был прочитан
### getPrivateKey(String pemFile) {#getPrivateKey-java.lang.String-}
```
public static PrivateKey getPrivateKey(String pemFile)
```


Читает закрытый ключ из PEM-файла

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| pemFile | java.lang.String | путь к файлу для чтения |

**Returns:**
java.security.PrivateKey — сертификат, который был прочитан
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

