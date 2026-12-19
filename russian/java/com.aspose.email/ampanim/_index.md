---
title: "AmpAnim"
second_title: "Aspose.Email for Java API Reference"
description: "Анимированное изображение, управляемое во время выполнения, обычно GIF."
type: docs
weight: 19
url: /ru/java/com.aspose.email/ampanim/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AmpComponent](../../com.aspose.email/ampcomponent), [com.aspose.email.AmpImage](../../com.aspose.email/ampimage)
```
public class AmpAnim extends AmpImage
```

Анимированное изображение, управляемое во время выполнения, обычно GIF.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AmpAnim(int width, int height)](#AmpAnim-int-int-) | Создаёт экземпляр AmpAnim. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAlt()](#getAlt--) | Строка альтернативного текста, аналогичная атрибуту alt в элементе img. |
| [getAttributes()](#getAttributes--) | AMP предоставляет набор общих атрибутов, которые расширяются для многих компонентов AMP. |
| [getAttribution()](#getAttribution--) | Строка, указывающая атрибуцию изображения. |
| [getClass()](#getClass--) |  |
| [getFallback()](#getFallback--) | Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [getPlaceholder()](#getPlaceholder--) | Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. |
| [getRequiredScript()](#getRequiredScript--) | Требуемый скрипт, который должен быть добавлен в раздел head. |
| [getSrc()](#getSrc--) | Аналогично атрибуту src в теге img. |
| [hashCode()](#hashCode--) |  |
| [isValid()](#isValid--) | Указывает, является ли это изображение действительным для AmpImage. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAlt(String value)](#setAlt-java.lang.String-) | Строка альтернативного текста, аналогичная атрибуту alt в элементе img. |
| [setAttribution(String value)](#setAttribution-java.lang.String-) | Строка, указывающая атрибуцию изображения. |
| [setFallback(String value)](#setFallback-java.lang.String-) | Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [setPlaceholder(AmpComponent value)](#setPlaceholder-com.aspose.email.AmpComponent-) | Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. |
| [setSrc(String value)](#setSrc-java.lang.String-) | Аналогично атрибуту src в теге img. |
| [toAmpHtml()](#toAmpHtml--) | Представляет amp html-версию компонента. |
| [toHtml()](#toHtml--) | Представляет html-версию компонента. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AmpAnim(int width, int height) {#AmpAnim-int-int-}
```
public AmpAnim(int width, int height)
```


Создаёт экземпляр AmpAnim.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| width | int | ширина AmpAnim |
| height | int | высота AmpAnim |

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
### getAlt() {#getAlt--}
```
public final String getAlt()
```


Строка альтернативного текста, аналогичная атрибуту alt в элементе img.

**Returns:**
java.lang.String
### getAttributes() {#getAttributes--}
```
public final AmpAttributes getAttributes()
```


AMP предоставляет набор общих атрибутов, которые расширяются для многих компонентов AMP.

**Returns:**
[AmpAttributes](../../com.aspose.email/ampattributes)
### getAttribution() {#getAttribution--}
```
public final String getAttribution()
```


Строка, указывающая атрибуцию изображения.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFallback() {#getFallback--}
```
public final String getFallback()
```


Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент.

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
### getSrc() {#getSrc--}
```
public final String getSrc()
```


Аналогично атрибуту src в теге img. Значение должно быть URL, указывающим на общедоступный кэшируемый файл изображения.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isValid() {#isValid--}
```
public final boolean isValid()
```


Указывает, является ли это изображение действительным для AmpImage.

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAlt(String value) {#setAlt-java.lang.String-}
```
public final void setAlt(String value)
```


Строка альтернативного текста, аналогичная атрибуту alt в элементе img.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setAttribution(String value) {#setAttribution-java.lang.String-}
```
public final void setAttribution(String value)
```


Строка, указывающая атрибуцию изображения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setFallback(String value) {#setFallback-java.lang.String-}
```
public final void setFallback(String value)
```


Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент.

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

### setSrc(String value) {#setSrc-java.lang.String-}
```
public final void setSrc(String value)
```


Аналогично атрибуту src в теге img. Значение должно быть URL, указывающим на общедоступный кэшируемый файл изображения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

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

