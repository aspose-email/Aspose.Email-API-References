---
title: "AmpTimeago"
second_title: "Aspose.Email for Java API Reference"
description: "Предоставляет нечёткие метки времени, форматируя даты как X time ago"
type: docs
weight: 27
url: /ru/java/com.aspose.email/amptimeago/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AmpComponent](../../com.aspose.email/ampcomponent)
```
public class AmpTimeago extends AmpComponent
```

Предоставляет неточные метки времени, форматируя даты как "X времени назад"
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AmpTimeago(Date dateTime)](#AmpTimeago-java.util.Date-) | Создайте экземпляр AmpTimeago. |
| [AmpTimeago(Date dateTime, int width, int height)](#AmpTimeago-java.util.Date-int-int-) | Создайте экземпляр AmpTimeago. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAttributes()](#getAttributes--) | AMP предоставляет набор общих атрибутов, которые расширяются для многих компонентов AMP. |
| [getClass()](#getClass--) |  |
| [getCutoff()](#getCutoff--) | Отобразить исходную дату, если временной интервал превышает порог (секунды). |
| [getDateTime()](#getDateTime--) | Дата и время. |
| [getFallback()](#getFallback--) | Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [getLocale()](#getLocale--) | По умолчанию локаль установлена на en; однако вы можете указать другие локали. |
| [getPlaceholder()](#getPlaceholder--) | Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. |
| [getRequiredScript()](#getRequiredScript--) | Требуемый скрипт, который должен быть добавлен в раздел head. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCutoff(int value)](#setCutoff-int-) | Отобразить исходную дату, если временной интервал превышает порог (секунды). |
| [setDateTime(Date value)](#setDateTime-java.util.Date-) | Дата и время. |
| [setFallback(String value)](#setFallback-java.lang.String-) | Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [setLocale(String value)](#setLocale-java.lang.String-) | По умолчанию локаль установлена на en; однако вы можете указать другие локали. |
| [setPlaceholder(AmpComponent value)](#setPlaceholder-com.aspose.email.AmpComponent-) | Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. |
| [toAmpHtml()](#toAmpHtml--) | Представляет amp html-версию компонента. |
| [toHtml()](#toHtml--) | Представляет html-версию компонента. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AmpTimeago(Date dateTime) {#AmpTimeago-java.util.Date-}
```
public AmpTimeago(Date dateTime)
```


Создайте экземпляр AmpTimeago.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dateTime | java.util.Date |  |

### AmpTimeago(Date dateTime, int width, int height) {#AmpTimeago-java.util.Date-int-int-}
```
public AmpTimeago(Date dateTime, int width, int height)
```


Создайте экземпляр AmpTimeago.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| dateTime | java.util.Date |  |
| width | int |  |
| height | int |  |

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
### getAttributes() {#getAttributes--}
```
public final AmpAttributes getAttributes()
```


AMP предоставляет набор общих атрибутов, которые расширяются для многих компонентов AMP.

**Returns:**
[AmpAttributes](../../com.aspose.email/ampattributes)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCutoff() {#getCutoff--}
```
public final int getCutoff()
```


Отобразить исходную дату, если временной интервал превышает порог (секунды).

**Returns:**
int
### getDateTime() {#getDateTime--}
```
public final Date getDateTime()
```


Дата и время.

**Returns:**
java.util.Date
### getFallback() {#getFallback--}
```
public final String getFallback()
```


Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент.

**Returns:**
java.lang.String
### getLocale() {#getLocale--}
```
public final String getLocale()
```


По умолчанию локаль установлена на en; однако вы можете указать другие локали. Смотрите полный список поддерживаемых локалей https://amp.dev/documentation/components/amp-timeago/?format=email

**Returns:**
java.lang.String
### getPlaceholder() {#getPlaceholder--}
```
public final AmpComponent getPlaceholder()
```


Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. Если указано, элемент placeholder должен быть непосредственным дочерним элементом AMP.

**Returns:**
[AmpComponent](../../com.aspose.email/ampcomponent)
### getRequiredScript() {#getRequiredScript--}
```
public String getRequiredScript()
```


Требуемый скрипт, который должен быть добавлен в раздел head.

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




### setCutoff(int value) {#setCutoff-int-}
```
public final void setCutoff(int value)
```


Отобразить исходную дату, если временной интервал превышает порог (секунды).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setDateTime(Date value) {#setDateTime-java.util.Date-}
```
public final void setDateTime(Date value)
```


Дата и время.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.util.Date |  |

### setFallback(String value) {#setFallback-java.lang.String-}
```
public final void setFallback(String value)
```


Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLocale(String value) {#setLocale-java.lang.String-}
```
public final void setLocale(String value)
```


По умолчанию локаль установлена на en; однако вы можете указать другие локали. Смотрите полный список поддерживаемых локалей https://amp.dev/documentation/components/amp-timeago/?format=email

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPlaceholder(AmpComponent value) {#setPlaceholder-com.aspose.email.AmpComponent-}
```
public final void setPlaceholder(AmpComponent value)
```


Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. Если указано, элемент placeholder должен быть непосредственным дочерним элементом AMP.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [AmpComponent](../../com.aspose.email/ampcomponent) |  |

### toAmpHtml() {#toAmpHtml--}
```
public String toAmpHtml()
```


Представляет amp html-версию компонента.

**Returns:**
java.lang.String -
### toHtml() {#toHtml--}
```
public String toHtml()
```


Представляет html-версию компонента.

**Returns:**
java.lang.String -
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

