---
title: "GraphCalendarInfo"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет информацию о календаре."
type: docs
weight: 284
url: /ru/java/com.aspose.email/graphcalendarinfo/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseRestObject](../../com.aspose.email/baserestobject)
```
public class GraphCalendarInfo extends BaseRestObject
```

Представляет информацию о календаре.
## Методы

| Метод | Описание |
| --- | --- |
| [canEdit()](#canEdit--) | true, если пользователь может записывать в календарь, иначе false. |
| [canEdit(boolean value)](#canEdit-boolean-) | true, если пользователь может записывать в календарь, иначе false. |
| [canShare()](#canShare--) | true, если у пользователя есть разрешение делиться календарем, иначе false. |
| [canShare(boolean value)](#canShare-boolean-) | true, если у пользователя есть разрешение делиться календарем, иначе false. |
| [canViewPrivateItems()](#canViewPrivateItems--) | true, если пользователь может читать элементы календаря, помеченные как приватные, иначе false. |
| [canViewPrivateItems(boolean value)](#canViewPrivateItems-boolean-) | true, если пользователь может читать элементы календаря, помеченные как приватные, иначе false. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getColor()](#getColor--) | Указывает цветовую тему для различения календаря от других календарей в пользовательском интерфейсе. |
| [getDefaultOnlineMeetingProvider()](#getDefaultOnlineMeetingProvider--) | Поставщик онлайн‑встреч по умолчанию для встреч, отправляемых из этого календаря. |
| [getItemId()](#getItemId--) | Получает строковое представление идентификатора записи. |
| [getName()](#getName--) | Получает или задает имя календаря. |
| [getOwner()](#getOwner--) | Если задано, это представляет пользователя, создавшего или добавившего календарь. |
| [getProperties()](#getProperties--) | Получает свойства mapi. |
| [hashCode()](#hashCode--) |  |
| [isDefaultCalendar()](#isDefaultCalendar--) | true, если это календарь по умолчанию, в котором новые события создаются по умолчанию, иначе false. |
| [isRemovable()](#isRemovable--) | Указывает, может ли этот пользовательский календарь быть удалён из почтового ящика пользователя. |
| [isTallyingResponses()](#isTallyingResponses--) | Указывает, поддерживает ли этот пользовательский календарь отслеживание ответов на встречи. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setColor(int value)](#setColor-int-) | Указывает цветовую тему для различения календаря от других календарей в пользовательском интерфейсе. |
| [setDefaultCalendar(boolean value)](#setDefaultCalendar-boolean-) | true, если это календарь по умолчанию, в котором новые события создаются по умолчанию, иначе false. |
| [setDefaultOnlineMeetingProvider(int value)](#setDefaultOnlineMeetingProvider-int-) | Поставщик онлайн‑встреч по умолчанию для встреч, отправляемых из этого календаря. |
| [setName(String value)](#setName-java.lang.String-) | Получает или задает имя календаря. |
| [setOwner(MailAddress value)](#setOwner-com.aspose.email.MailAddress-) | Если задано, это представляет пользователя, создавшего или добавившего календарь. |
| [setRemovable(boolean value)](#setRemovable-boolean-) | Указывает, может ли этот пользовательский календарь быть удалён из почтового ящика пользователя. |
| [setTallyingResponses(boolean value)](#setTallyingResponses-boolean-) | Указывает, поддерживает ли этот пользовательский календарь отслеживание ответов на встречи. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### canEdit() {#canEdit--}
```
public final boolean canEdit()
```


true, если пользователь может записывать в календарь, иначе false.

**Returns:**
boolean
### canEdit(boolean value) {#canEdit-boolean-}
```
public final void canEdit(boolean value)
```


true, если пользователь может записывать в календарь, иначе false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### canShare() {#canShare--}
```
public final boolean canShare()
```


true, если у пользователя есть разрешение делиться календарем, иначе false. Делиться им может только пользователь, создавший календарь.

**Returns:**
boolean
### canShare(boolean value) {#canShare-boolean-}
```
public final void canShare(boolean value)
```


true, если у пользователя есть разрешение делиться календарем, иначе false. Делиться им может только пользователь, создавший календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### canViewPrivateItems() {#canViewPrivateItems--}
```
public final boolean canViewPrivateItems()
```


true, если пользователь может читать элементы календаря, помеченные как приватные, иначе false.

**Returns:**
boolean
### canViewPrivateItems(boolean value) {#canViewPrivateItems-boolean-}
```
public final void canViewPrivateItems(boolean value)
```


true, если пользователь может читать элементы календаря, помеченные как приватные, иначе false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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
### getColor() {#getColor--}
```
public final int getColor()
```


Указывает цветовую тему для различения календаря от других календарей в пользовательском интерфейсе. Возможные значения свойства: auto, lightBlue, lightGreen, lightOrange, lightGray, lightYellow, lightTeal, lightPink, lightBrown, lightRed, maxColor.

**Returns:**
int
### getDefaultOnlineMeetingProvider() {#getDefaultOnlineMeetingProvider--}
```
public final int getDefaultOnlineMeetingProvider()
```


Стандартный провайдер онлайн‑встреч для встреч, отправляемых из этого календаря. Возможные значения: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness.

**Returns:**
int
### getItemId() {#getItemId--}
```
public String getItemId()
```


Получает строковое представление идентификатора записи.

Значение: строка идентификатора записи.

**Returns:**
java.lang.String
### getName() {#getName--}
```
public String getName()
```


Получает или задает имя календаря.

**Returns:**
java.lang.String
### getOwner() {#getOwner--}
```
public final MailAddress getOwner()
```


Если задано, это представляет пользователя, создавшего или добавившего календарь. Для календаря, созданного или добавленного пользователем, свойство owner устанавливается в значение пользователя. Для календаря, которым поделились с пользователем, свойство owner устанавливается в значение лица, поделившегося этим календарем.

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


Получает свойства mapi.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefaultCalendar() {#isDefaultCalendar--}
```
public final boolean isDefaultCalendar()
```


true, если это календарь по умолчанию, в котором новые события создаются по умолчанию, иначе false.

**Returns:**
boolean
### isRemovable() {#isRemovable--}
```
public final boolean isRemovable()
```


Указывает, может ли этот пользовательский календарь быть удалён из почтового ящика пользователя.

**Returns:**
boolean
### isTallyingResponses() {#isTallyingResponses--}
```
public final boolean isTallyingResponses()
```


Указывает, поддерживает ли этот пользовательский календарь отслеживание ответов на встречи. Отслеживание ответов поддерживается только для приглашений, отправленных из основных календарей пользователей.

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




### setColor(int value) {#setColor-int-}
```
public final void setColor(int value)
```


Указывает цветовую тему для различения календаря от других календарей в пользовательском интерфейсе. Возможные значения свойства: auto, lightBlue, lightGreen, lightOrange, lightGray, lightYellow, lightTeal, lightPink, lightBrown, lightRed, maxColor.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setDefaultCalendar(boolean value) {#setDefaultCalendar-boolean-}
```
public final void setDefaultCalendar(boolean value)
```


true, если это календарь по умолчанию, в котором новые события создаются по умолчанию, иначе false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setDefaultOnlineMeetingProvider(int value) {#setDefaultOnlineMeetingProvider-int-}
```
public final void setDefaultOnlineMeetingProvider(int value)
```


Стандартный провайдер онлайн‑встреч для встреч, отправляемых из этого календаря. Возможные значения: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setName(String value) {#setName-java.lang.String-}
```
public void setName(String value)
```


Получает или задает имя календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setOwner(MailAddress value) {#setOwner-com.aspose.email.MailAddress-}
```
public final void setOwner(MailAddress value)
```


Если задано, это представляет пользователя, создавшего или добавившего календарь. Для календаря, созданного или добавленного пользователем, свойство owner устанавливается в значение пользователя. Для календаря, которым поделились с пользователем, свойство owner устанавливается в значение лица, поделившегося этим календарем.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setRemovable(boolean value) {#setRemovable-boolean-}
```
public final void setRemovable(boolean value)
```


Указывает, может ли этот пользовательский календарь быть удалён из почтового ящика пользователя.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setTallyingResponses(boolean value) {#setTallyingResponses-boolean-}
```
public final void setTallyingResponses(boolean value)
```


Указывает, поддерживает ли этот пользовательский календарь отслеживание ответов на встречи. Отслеживание ответов поддерживается только для приглашений, отправленных из основных календарей пользователей.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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

