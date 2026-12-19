---
title: "ResourceHtmlRenderingEventArgs"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет дополнительные параметры для события ResourceHtmlRendering."
type: docs
weight: 636
url: /ru/java/com.aspose.email/resourcehtmlrenderingeventargs/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.EventArgs
```
public class ResourceHtmlRenderingEventArgs extends System.EventArgs
```

Представляет дополнительные параметры для события ResourceHtmlRendering.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ResourceHtmlRenderingEventArgs()](#ResourceHtmlRenderingEventArgs--) |  |
## Поля

| Поле | Описание |
| --- | --- |
| [Empty](#Empty) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCaption()](#getCaption--) | Подпись для ресурса. |
| [getClass()](#getClass--) |  |
| [getException()](#getException--) | Исключение при рендеринге. |
| [getPathToResourceFile()](#getPathToResourceFile--) | Путь к файлу ресурса. |
| [getResourceStream()](#getResourceStream--) | Поток с ресурсом. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCaption(String value)](#setCaption-java.lang.String-) | Подпись для ресурса. |
| [setException(Exception value)](#setException-java.lang.Exception-) | Исключение при рендеринге. |
| [setPathToResourceFile(String value)](#setPathToResourceFile-java.lang.String-) | Путь к файлу ресурса. |
| [setResourceStream(InputStream value)](#setResourceStream-java.io.InputStream-) | Поток с ресурсом. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ResourceHtmlRenderingEventArgs() {#ResourceHtmlRenderingEventArgs--}
```
public ResourceHtmlRenderingEventArgs()
```


### Empty {#Empty}
```
public static final System.EventArgs Empty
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
### getCaption() {#getCaption--}
```
public final String getCaption()
```


Подпись для ресурса.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getException() {#getException--}
```
public final Exception getException()
```


Исключение при рендеринге.

**Returns:**
java.lang.Exception
### getPathToResourceFile() {#getPathToResourceFile--}
```
public final String getPathToResourceFile()
```


Путь к файлу ресурса.

**Returns:**
java.lang.String
### getResourceStream() {#getResourceStream--}
```
public final InputStream getResourceStream()
```


Поток с ресурсом. Если ResourceRenderingMode имеет значение EmbedIntoHtml, то этот поток будет встроен в выходной html; для других типов ResourceRenderingMode это свойство не оказывает влияния.

**Returns:**
java.io.InputStream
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




### setCaption(String value) {#setCaption-java.lang.String-}
```
public final void setCaption(String value)
```


Подпись для ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setException(Exception value) {#setException-java.lang.Exception-}
```
public final void setException(Exception value)
```


Исключение при рендеринге.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.Exception |  |

### setPathToResourceFile(String value) {#setPathToResourceFile-java.lang.String-}
```
public final void setPathToResourceFile(String value)
```


Путь к файлу ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setResourceStream(InputStream value) {#setResourceStream-java.io.InputStream-}
```
public final void setResourceStream(InputStream value)
```


Поток с ресурсом. Если ResourceRenderingMode имеет значение EmbedIntoHtml, то этот поток будет встроен в выходной html; для других типов ResourceRenderingMode это свойство не оказывает влияния.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.io.InputStream |  |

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

