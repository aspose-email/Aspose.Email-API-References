---
title: "ExtendedCalendar"
second_title: "Aspose.Email for Java API Reference"
description: "Набор расширенных метаданных, таких как цвета для отдельного календаря."
type: docs
weight: 238
url: /ru/java/com.aspose.email/extendedcalendar/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.BaseDataObject](../../com.aspose.email/basedataobject), [com.aspose.email.Calendar](../../com.aspose.email/calendar)
```
public class ExtendedCalendar extends Calendar
```

Набор расширенных метаданных, таких как цвета, для одного календаря.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [ExtendedCalendar()](#ExtendedCalendar--) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar(String summary)](#ExtendedCalendar-java.lang.String-) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar(String id, String summary)](#ExtendedCalendar-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar(String summary, String description, String location, String timeZone)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar(String id, String summary, String description, String location, String timeZone)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar(String id, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-) | Инициализирует новый экземпляр класса ExtendedCalendar. |
| [ExtendedCalendar(String id, String eTag, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)](#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-) | Инициализирует новый экземпляр класса ExtendedCalendar. |
## Поля

| Поле | Описание |
| --- | --- |
| [CALENDAR_KIND](#CALENDAR-KIND) | Тип ресурса 'calendar\#calendar'. |
| [EXTENDED_CALENDAR_KIND](#EXTENDED-CALENDAR-KIND) | Тип ресурса 'calendar\#calendarListEntry'. |
| [LIST_KIND](#LIST-KIND) | Тип списка ресурсов 'calendar\#calendarList'. |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAccessRole()](#getAccessRole--) | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. |
| [getBackgroundColor()](#getBackgroundColor--) | Основной цвет календаря в формате '\#0088aa'. |
| [getClass()](#getClass--) |  |
| [getColorId()](#getColorId--) | Цвет календаря. |
| [getConferenceProperties()](#getConferenceProperties--) | Получает свойства конференций для этого календаря. |
| [getDefaultReminders()](#getDefaultReminders--) | Стандартные напоминания, которые аутентифицированный пользователь имеет для этого календаря. |
| [getDescription()](#getDescription--) | Описание календаря. |
| [getETag()](#getETag--) | ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. |
| [getForegroundColor()](#getForegroundColor--) | Цвет переднего плана календаря в формате '\#ffffff'. |
| [getHidden()](#getHidden--) | Скрыт ли календарь из списка. |
| [getId()](#getId--) | Идентификатор ресурса. |
| [getKind()](#getKind--) | Тип ресурса |
| [getLocation()](#getLocation--) | Географическое расположение календаря в виде свободного текста. |
| [getNotificationSettings()](#getNotificationSettings--) | Уведомления, которые получает аутентифицированный пользователь для этого календаря. |
| [getPrimary()](#getPrimary--) | Является ли календарь основным календарем аутентифицированного пользователя. |
| [getSelected()](#getSelected--) | Отображается ли содержимое календаря в пользовательском интерфейсе календаря. |
| [getSummary()](#getSummary--) | Заголовок календаря. |
| [getSummaryOverride()](#getSummaryOverride--) | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| [getTimeZone()](#getTimeZone--) | Часовой пояс календаря. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setBackgroundColor(String value)](#setBackgroundColor-java.lang.String-) | Основной цвет календаря в формате '\#0088aa'. |
| [setColorId(String value)](#setColorId-java.lang.String-) | Цвет календаря. |
| [setDefaultReminders(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)](#setDefaultReminders-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----) | Стандартные напоминания, которые аутентифицированный пользователь имеет для этого календаря. |
| [setDescription(String value)](#setDescription-java.lang.String-) | Описание календаря. |
| [setETag(String value)](#setETag-java.lang.String-) | ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. |
| [setForegroundColor(String value)](#setForegroundColor-java.lang.String-) | Цвет переднего плана календаря в формате '\#ffffff'. |
| [setHidden(boolean value)](#setHidden-boolean-) | Скрыт ли календарь из списка. |
| [setId(String value)](#setId-java.lang.String-) | Идентификатор ресурса. |
| [setLocation(String value)](#setLocation-java.lang.String-) | Географическое расположение календаря в виде свободного текста. |
| [setNotificationSettings(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)](#setNotificationSettings-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----) | Уведомления, которые получает аутентифицированный пользователь для этого календаря. |
| [setPrimary(boolean value)](#setPrimary-boolean-) | Является ли календарь основным календарем аутентифицированного пользователя. |
| [setSelected(boolean value)](#setSelected-boolean-) | Отображается ли содержимое календаря в пользовательском интерфейсе календаря. |
| [setSummary(String value)](#setSummary-java.lang.String-) | Заголовок календаря. |
| [setSummaryOverride(String value)](#setSummaryOverride-java.lang.String-) | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| [setTimeZone(String value)](#setTimeZone-java.lang.String-) | Часовой пояс календаря. |
| [toString()](#toString--) | Возвращает строку, представляющую экземпляр объекта. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ExtendedCalendar() {#ExtendedCalendar--}
```
public ExtendedCalendar()
```


Инициализирует новый экземпляр класса ExtendedCalendar.

### ExtendedCalendar(String summary) {#ExtendedCalendar-java.lang.String-}
```
public ExtendedCalendar(String summary)
```


Инициализирует новый экземпляр класса ExtendedCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| summary | java.lang.String | Заголовок календаря. |

### ExtendedCalendar(String id, String summary) {#ExtendedCalendar-java.lang.String-java.lang.String-}
```
public ExtendedCalendar(String id, String summary)
```


Инициализирует новый экземпляр класса ExtendedCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор ресурса. |
| summary | java.lang.String | Заголовок календаря. |

### ExtendedCalendar(String summary, String description, String location, String timeZone) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public ExtendedCalendar(String summary, String description, String location, String timeZone)
```


Инициализирует новый экземпляр класса ExtendedCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| summary | java.lang.String | Заголовок календаря. |
| описание | java.lang.String | Описание календаря. |
| location | java.lang.String | Географическое расположение календаря в виде свободного текста. |
| timeZone | java.lang.String | Часовой пояс календаря. |

### ExtendedCalendar(String id, String summary, String description, String location, String timeZone) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public ExtendedCalendar(String id, String summary, String description, String location, String timeZone)
```


Инициализирует новый экземпляр класса ExtendedCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор ресурса. |
| summary | java.lang.String | Заголовок календаря. |
| описание | java.lang.String | Описание календаря. |
| location | java.lang.String | Географическое расположение календаря в виде свободного текста. |
| timeZone | java.lang.String | Часовой пояс календаря. |

### ExtendedCalendar(String id, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-}
```
public ExtendedCalendar(String id, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)
```


Инициализирует новый экземпляр класса ExtendedCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор ресурса. |
| summary | java.lang.String | Заголовок календаря. |
| описание | java.lang.String | Описание календаря. |
| location | java.lang.String | Географическое расположение календаря в виде свободного текста. |
| timeZone | java.lang.String | Часовой пояс календаря. |
| summaryOverride | java.lang.String | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| colorId | java.lang.String | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе 'calendar' определения цветов (см. конечную точку 'colors'). |
| backgroundColor | java.lang.String | Основной цвет календаря в формате '\#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| foregroundColor | java.lang.String | Цвет переднего плана календаря в формате '\#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| hidden | boolean | Скрыт ли календарь из списка. По умолчанию — False. |
| selected | boolean | Отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| accessRole | int | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| defaultReminders | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] | Стандартные напоминания, которые аутентифицированный пользователь имеет для этого календаря. |
| основной | boolean | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |

### ExtendedCalendar(String id, String eTag, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary) {#ExtendedCalendar-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-java.lang.String-boolean-boolean-int-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----boolean-}
```
public ExtendedCalendar(String id, String eTag, String summary, String description, String location, String timeZone, String summaryOverride, String colorId, String backgroundColor, String foregroundColor, boolean hidden, boolean selected, int accessRole, System.Collections.Generic.KeyValuePair<Integer,Integer>[] defaultReminders, boolean primary)
```


Инициализирует новый экземпляр класса ExtendedCalendar.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| id | java.lang.String | Идентификатор ресурса. |
| eTag | java.lang.String | Тег сущности |
| summary | java.lang.String | Заголовок календаря. |
| описание | java.lang.String | Описание календаря. |
| location | java.lang.String | Географическое расположение календаря в виде свободного текста. |
| timeZone | java.lang.String | Часовой пояс календаря. |
| summaryOverride | java.lang.String | Сводка, которую аутентифицированный пользователь установил для этого календаря. |
| colorId | java.lang.String | Цвет календаря. Это идентификатор, ссылающийся на запись в разделе 'calendar' определения цветов (см. конечную точку 'colors'). |
| backgroundColor | java.lang.String | Основной цвет календаря в формате '\#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе. |
| foregroundColor | java.lang.String | Цвет переднего плана календаря в формате '\#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе. |
| hidden | boolean | Скрыт ли календарь из списка. По умолчанию — False. |
| selected | boolean | Отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False. |
| accessRole | int | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения: |
| defaultReminders | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] | Стандартные напоминания, которые аутентифицированный пользователь имеет для этого календаря. |
| основной | boolean | Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False. |

### CALENDAR_KIND {#CALENDAR-KIND}
```
public static final String CALENDAR_KIND
```


Тип ресурса 'calendar\#calendar'.

### EXTENDED_CALENDAR_KIND {#EXTENDED-CALENDAR-KIND}
```
public static final String EXTENDED_CALENDAR_KIND
```


Тип ресурса 'calendar\#calendarListEntry'.

### LIST_KIND {#LIST-KIND}
```
public static final String LIST_KIND
```


Тип списка ресурсов 'calendar\#calendarList'.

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
### getAccessRole() {#getAccessRole--}
```
public int getAccessRole()
```


Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. Только для чтения. Возможные значения:

**Returns:**
int
### getBackgroundColor() {#getBackgroundColor--}
```
public String getBackgroundColor()
```


Основной цвет календаря в формате '\#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getColorId() {#getColorId--}
```
public String getColorId()
```


Цвет календаря. Это идентификатор, ссылающийся на запись в разделе 'calendar' определения цветов (см. конечную точку 'colors').

**Returns:**
java.lang.String
### getConferenceProperties() {#getConferenceProperties--}
```
public ConferenceProperties getConferenceProperties()
```


Получает свойства конференций для этого календаря.

**Returns:**
[ConferenceProperties](../../com.aspose.email/conferenceproperties)
### getDefaultReminders() {#getDefaultReminders--}
```
public System.Collections.Generic.KeyValuePair<Integer,Integer>[] getDefaultReminders()
```


Стандартные напоминания, которые аутентифицированный пользователь имеет для этого календаря.

**Returns:**
com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[]
### getDescription() {#getDescription--}
```
public String getDescription()
```


Описание календаря.

**Returns:**
java.lang.String
### getETag() {#getETag--}
```
public String getETag()
```


ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. Это делает кэши более эффективными и экономит пропускную способность, поскольку веб‑серверу не нужно отправлять полный ответ, если содержимое не изменилось. ETag также могут использоваться для оптимистичного контроля конкурентности, как способ предотвратить перезапись друг друга при одновременных обновлениях ресурса.

**Returns:**
java.lang.String
### getForegroundColor() {#getForegroundColor--}
```
public String getForegroundColor()
```


Цвет переднего плана календаря в формате '\#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе.

**Returns:**
java.lang.String
### getHidden() {#getHidden--}
```
public boolean getHidden()
```


Скрыт ли календарь из списка. По умолчанию — False.

**Returns:**
boolean
### getId() {#getId--}
```
public String getId()
```


Идентификатор ресурса.

**Returns:**
java.lang.String
### getKind() {#getKind--}
```
public String getKind()
```


Тип ресурса

**Returns:**
java.lang.String
### getLocation() {#getLocation--}
```
public String getLocation()
```


Географическое расположение календаря в виде свободного текста.

**Returns:**
java.lang.String
### getNotificationSettings() {#getNotificationSettings--}
```
public System.Collections.Generic.KeyValuePair<Integer,Integer>[] getNotificationSettings()
```


Уведомления, которые получает аутентифицированный пользователь для этого календаря.

**Returns:**
com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[]
### getPrimary() {#getPrimary--}
```
public boolean getPrimary()
```


Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False.

**Returns:**
boolean
### getSelected() {#getSelected--}
```
public boolean getSelected()
```


Отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False.

**Returns:**
boolean
### getSummary() {#getSummary--}
```
public String getSummary()
```


Заголовок календаря.

**Returns:**
java.lang.String
### getSummaryOverride() {#getSummaryOverride--}
```
public String getSummaryOverride()
```


Сводка, которую аутентифицированный пользователь установил для этого календаря.

**Returns:**
java.lang.String
### getTimeZone() {#getTimeZone--}
```
public String getTimeZone()
```


Часовой пояс календаря.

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




### setBackgroundColor(String value) {#setBackgroundColor-java.lang.String-}
```
public void setBackgroundColor(String value)
```


Основной цвет календаря в формате '\#0088aa'. Это свойство заменяет свойство colorId, основанное на индексе.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setColorId(String value) {#setColorId-java.lang.String-}
```
public void setColorId(String value)
```


Цвет календаря. Это идентификатор, ссылающийся на запись в разделе 'calendar' определения цветов (см. конечную точку 'colors').

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDefaultReminders(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value) {#setDefaultReminders-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----}
```
public void setDefaultReminders(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)
```


Стандартные напоминания, которые аутентифицированный пользователь имеет для этого календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] |  |

### setDescription(String value) {#setDescription-java.lang.String-}
```
public void setDescription(String value)
```


Описание календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setETag(String value) {#setETag-java.lang.String-}
```
public void setETag(String value)
```


ETag или тег сущности — один из нескольких механизмов, которые HTTP предоставляет для проверки валидности веб‑кэша и который позволяет клиенту выполнять условные запросы. Это делает кэши более эффективными и экономит пропускную способность, поскольку веб‑серверу не нужно отправлять полный ответ, если содержимое не изменилось. ETag также могут использоваться для оптимистичного контроля конкурентности, как способ предотвратить перезапись друг друга при одновременных обновлениях ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setForegroundColor(String value) {#setForegroundColor-java.lang.String-}
```
public void setForegroundColor(String value)
```


Цвет переднего плана календаря в формате '\#ffffff'. Это свойство заменяет свойство colorId, основанное на индексе.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setHidden(boolean value) {#setHidden-boolean-}
```
public void setHidden(boolean value)
```


Скрыт ли календарь из списка. По умолчанию — False.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setId(String value) {#setId-java.lang.String-}
```
public void setId(String value)
```


Идентификатор ресурса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setLocation(String value) {#setLocation-java.lang.String-}
```
public void setLocation(String value)
```


Географическое расположение календаря в виде свободного текста.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setNotificationSettings(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value) {#setNotificationSettings-com.aspose.ms.System.Collections.Generic.KeyValuePair-java.lang.Integer-java.lang.Integer----}
```
public void setNotificationSettings(System.Collections.Generic.KeyValuePair<Integer,Integer>[] value)
```


Уведомления, которые получает аутентифицированный пользователь для этого календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.Integer,java.lang.Integer>[] |  |

### setPrimary(boolean value) {#setPrimary-boolean-}
```
public void setPrimary(boolean value)
```


Указывает, является ли календарь основным календарем аутентифицированного пользователя. Только для чтения. По умолчанию — False.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setSelected(boolean value) {#setSelected-boolean-}
```
public void setSelected(boolean value)
```


Отображается ли содержимое календаря в пользовательском интерфейсе календаря. По умолчанию — False.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setSummary(String value) {#setSummary-java.lang.String-}
```
public void setSummary(String value)
```


Заголовок календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setSummaryOverride(String value) {#setSummaryOverride-java.lang.String-}
```
public void setSummaryOverride(String value)
```


Сводка, которую аутентифицированный пользователь установил для этого календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeZone(String value) {#setTimeZone-java.lang.String-}
```
public void setTimeZone(String value)
```


Часовой пояс календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### toString() {#toString--}
```
public String toString()
```


Возвращает строку, представляющую экземпляр объекта.

**Returns:**
java.lang.String — возвращает строку, представляющую экземпляр объекта.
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

