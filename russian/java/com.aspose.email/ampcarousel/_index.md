---
title: "AmpCarousel"
second_title: "Aspose.Email for Java API Reference"
description: "Компонент позволяет отображать несколько похожих блоков контента вдоль горизонтальной оси."
type: docs
weight: 21
url: /ru/java/com.aspose.email/ampcarousel/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.AmpComponent](../../com.aspose.email/ampcomponent)
```
public class AmpCarousel extends AmpComponent
```

Компонент позволяет отображать несколько похожих блоков контента вдоль горизонтальной оси.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [AmpCarousel(int width, int height)](#AmpCarousel-int-int-) | Создать экземпляр формы AmpCarousel. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAttributes()](#getAttributes--) | AMP предоставляет набор общих атрибутов, которые расширяются для многих компонентов AMP. |
| [getClass()](#getClass--) |  |
| [getFallback()](#getFallback--) | Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [getImages()](#getImages--) | Набор изображений для отображения. |
| [getPlaceholder()](#getPlaceholder--) | Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. |
| [getRequiredScript()](#getRequiredScript--) | Требуемый скрипт, который должен быть добавлен в раздел head. |
| [getType()](#getType--) | Указывает тип отображения элементов карусели. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFallback(String value)](#setFallback-java.lang.String-) | Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент. |
| [setPlaceholder(AmpComponent value)](#setPlaceholder-com.aspose.email.AmpComponent-) | Элемент, отмеченный атрибутом placeholder, выступает в качестве заполняющего места для родительского элемента AMP. |
| [setType(int value)](#setType-int-) | Указывает тип отображения элементов карусели. |
| [toAmpHtml()](#toAmpHtml--) | Представляет amp html-версию компонента. |
| [toHtml()](#toHtml--) | Представляет html-версию компонента. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AmpCarousel(int width, int height) {#AmpCarousel-int-int-}
```
public AmpCarousel(int width, int height)
```


Создать экземпляр формы AmpCarousel.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| width | int | ширина AmpCarousel |
| height | int | высота AmpCarousel |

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
### getFallback() {#getFallback--}
```
public final String getFallback()
```


Запасной вариант (fallback) — это соглашение, позволяющее элементу сообщать читателю, что браузер не поддерживает данный элемент.

**Returns:**
java.lang.String
### getImages() {#getImages--}
```
public final List<AmpImage> getImages()
```


Набор изображений для отображения.

**Returns:**
java.util.List<com.aspose.email.AmpImage>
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
### getType() {#getType--}
```
public final int getType()
```


Указывает тип отображения элементов карусели.

**Returns:**
int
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

### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Указывает тип отображения элементов карусели.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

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

