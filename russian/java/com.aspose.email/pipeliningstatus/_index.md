---
title: "PipeliningStatus"
second_title: "Aspose.Email for Java API Reference"
description: "Определяет статус конвейеризации для почтового клиента."
type: docs
weight: 596
url: /ru/java/com.aspose.email/pipeliningstatus/
---

**Inheritance:**
java.lang.Object
```
public class PipeliningStatus
```

Определяет статус конвейеризации для почтового клиента.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getClientMode()](#getClientMode--) | Получает или задает значение, определяющее, как почтовый клиент поддерживает конвейеризацию |
| [getPipeliningEnabled()](#getPipeliningEnabled--) | Получает значение, определяющее, включен ли режим конвейеризации. |
| [getSupportedByServer()](#getSupportedByServer--) | Получает значение, указывающее, поддерживается ли режим конвейеризации сервером. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setClientMode(int value)](#setClientMode-int-) | Получает или задает значение, определяющее, как почтовый клиент поддерживает конвейеризацию |
| [toString()](#toString--) | Возвращает строку, представляющую текущий объект. |
| [to_Boolean()](#to-Boolean--) | Преобразует объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) в логическое значение |
| [to_Boolean(PipeliningStatus status)](#to-Boolean-com.aspose.email.PipeliningStatus-) | Преобразует объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) в логическое значение |
| [to_PipeliningMode(PipeliningStatus status)](#to-PipeliningMode-com.aspose.email.PipeliningStatus-) | Преобразует объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |
| [to_PipeliningStatus(boolean mode)](#to-PipeliningStatus-boolean-) | Преобразует логическое значение в объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |
| [to_PipeliningStatus(int mode)](#to-PipeliningStatus-int-) | Преобразует значение [PipeliningMode](../../com.aspose.email/pipeliningmode) в объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getClientMode() {#getClientMode--}
```
public final int getClientMode()
```


Получает или задает значение, определяющее, как почтовый клиент поддерживает конвейеризацию

**Returns:**
int
### getPipeliningEnabled() {#getPipeliningEnabled--}
```
public final boolean getPipeliningEnabled()
```


Получает значение, определяющее, включен ли режим конвейеризации.

**Returns:**
boolean
### getSupportedByServer() {#getSupportedByServer--}
```
public final boolean getSupportedByServer()
```


Получает значение, указывающее, поддерживается ли режим конвейеризации сервером.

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




### setClientMode(int value) {#setClientMode-int-}
```
public final void setClientMode(int value)
```


Получает или задает значение, определяющее, как почтовый клиент поддерживает конвейеризацию

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую текущий объект.

**Returns:**
java.lang.String - Строка, представляющая текущий объект.
### to_Boolean() {#to-Boolean--}
```
public boolean to_Boolean()
```


Преобразует объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) в логическое значение

**Returns:**
boolean — Возвращает true, если используется конвейеризация, иначе возвращает false.
### to_Boolean(PipeliningStatus status) {#to-Boolean-com.aspose.email.PipeliningStatus-}
```
public static boolean to_Boolean(PipeliningStatus status)
```


Преобразует объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) в логическое значение

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| status | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) | Объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus) для преобразования |

**Returns:**
boolean — Возвращает true, если используется конвейеризация, иначе возвращает false.
### to_PipeliningMode(PipeliningStatus status) {#to-PipeliningMode-com.aspose.email.PipeliningStatus-}
```
public static int to_PipeliningMode(PipeliningStatus status)
```


Преобразует объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| status | [PipeliningStatus](../../com.aspose.email/pipeliningstatus) | Значение PipeliningStatus |

**Returns:**
int — Значение PipeliningMode
### to_PipeliningStatus(boolean mode) {#to-PipeliningStatus-boolean-}
```
public static PipeliningStatus to_PipeliningStatus(boolean mode)
```


Преобразует логическое значение в объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| режим | boolean | true, если необходимо использовать конвейеризацию, иначе false |

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus) - Returns [PipeliningStatus](../../com.aspose.email/pipeliningstatus) object
### to_PipeliningStatus(int mode) {#to-PipeliningStatus-int-}
```
public static PipeliningStatus to_PipeliningStatus(int mode)
```


Преобразует значение [PipeliningMode](../../com.aspose.email/pipeliningmode) в объект [PipeliningStatus](../../com.aspose.email/pipeliningstatus)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| mode | int | Значение [PipeliningMode](../../com.aspose.email/pipeliningmode) для преобразования |

**Returns:**
[PipeliningStatus](../../com.aspose.email/pipeliningstatus) - Returns [PipeliningStatus](../../com.aspose.email/pipeliningstatus) object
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

