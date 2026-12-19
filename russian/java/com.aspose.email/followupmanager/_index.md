---
title: "FollowUpManager"
second_title: "Aspose.Email for Java API Reference"
description: "Обеспечивает возможность задавать и обрабатывать флаги и категории последующего действия Outlook."
type: docs
weight: 260
url: /ru/java/com.aspose.email/followupmanager/
---

**Inheritance:**
java.lang.Object
```
public class FollowUpManager
```

Обеспечивает возможность устанавливать и обрабатывать флаги и категории последующего действия Outlook. Поддерживает функции добавления и удаления флага в [MapiMessage](../../com.aspose.email/mapimessage), а также помечать его как завершённый.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [FollowUpManager()](#FollowUpManager--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [addCategory(MapiMessageItemBase message, String categoryName)](#addCategory-com.aspose.email.MapiMessageItemBase-java.lang.String-) | Добавляет категорию к сообщению. |
| [addVotingButton(MapiMessageItemBase message, String displayName)](#addVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-) | Добавляет кнопку голосования. |
| [clearCategories(MapiMessageItemBase message)](#clearCategories-com.aspose.email.MapiMessageItemBase-) | Очищает категории. |
| [clearFlag(MapiMessageItemBase message)](#clearFlag-com.aspose.email.MapiMessageItemBase-) | Очищает флаг последующего действия и напоминание. |
| [clearVotingButtons(MapiMessageItemBase message)](#clearVotingButtons-com.aspose.email.MapiMessageItemBase-) | Удаляет кнопки голосования. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategories(MapiMessageItemBase message)](#getCategories-com.aspose.email.MapiMessageItemBase-) | Получить доступные категории сообщений. |
| [getClass()](#getClass--) |  |
| [getOptions(MapiMessageItemBase message)](#getOptions-com.aspose.email.MapiMessageItemBase-) | Получает параметры последующего действия сообщения. |
| [getReactions(MapiMessageItemBase message)](#getReactions-com.aspose.email.MapiMessageItemBase-) | Получить доступные реакции на сообщение. |
| [getVotingButtons(MapiMessageItemBase message)](#getVotingButtons-com.aspose.email.MapiMessageItemBase-) | Получить доступные кнопки голосования сообщения. |
| [getVotingButtonsArray(MapiMessageItemBase message)](#getVotingButtonsArray-com.aspose.email.MapiMessageItemBase-) | Получить доступные кнопки голосования сообщения. |
| [hashCode()](#hashCode--) |  |
| [markAsCompleted(MapiMessageItemBase message)](#markAsCompleted-com.aspose.email.MapiMessageItemBase-) | Помечает помеченное сообщение как завершённое. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeCategory(MapiMessageItemBase message, String categoryName)](#removeCategory-com.aspose.email.MapiMessageItemBase-java.lang.String-) | Удаляет категорию. |
| [removeVotingButton(MapiMessageItemBase message, String displayName)](#removeVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-) | Удаляет кнопку голосования. |
| [setFlag(MapiMessageItemBase message, String flagRequest)](#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-) | Устанавливает флаг последующего действия для сообщения. |
| [setFlag(MapiMessageItemBase message, String flagRequest, Date startDate, Date dueDate)](#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-java.util.Date-) | Устанавливает флаг последующего действия для сообщения. |
| [setFlagForRecipients(MapiMessageItemBase message, String flagRequest)](#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-) | Устанавливает флаг для черновика сообщения, чтобы напомнить получателям о последующем действии. |
| [setFlagForRecipients(MapiMessageItemBase message, String flagRequest, Date reminderTime)](#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-) | Устанавливает флаг для черновика сообщения, чтобы напомнить получателям о последующем действии. |
| [setOptions(MapiMessageItemBase message, FollowUpOptions options)](#setOptions-com.aspose.email.MapiMessageItemBase-com.aspose.email.FollowUpOptions-) | Устанавливает дополнительные параметры последующего действия для сообщения. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FollowUpManager() {#FollowUpManager--}
```
public FollowUpManager()
```


### addCategory(MapiMessageItemBase message, String categoryName) {#addCategory-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void addCategory(MapiMessageItemBase message, String categoryName)
```


Добавляет категорию к сообщению.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Объект [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будет добавлена категория. |
| categoryName | java.lang.String | Имя категории. |

### addVotingButton(MapiMessageItemBase message, String displayName) {#addVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void addVotingButton(MapiMessageItemBase message, String displayName)
```


Добавляет кнопку голосования.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Объект [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором добавлена кнопка голосования. |
| displayName | java.lang.String | Отображаемое имя кнопки. |

### clearCategories(MapiMessageItemBase message) {#clearCategories-com.aspose.email.MapiMessageItemBase-}
```
public static void clearCategories(MapiMessageItemBase message)
```


Очищает категории.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Объект [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будут очищены категории. |

### clearFlag(MapiMessageItemBase message) {#clearFlag-com.aspose.email.MapiMessageItemBase-}
```
public static void clearFlag(MapiMessageItemBase message)
```


Очищает флаг последующего действия и напоминание.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором установлен флаг. |

### clearVotingButtons(MapiMessageItemBase message) {#clearVotingButtons-com.aspose.email.MapiMessageItemBase-}
```
public static void clearVotingButtons(MapiMessageItemBase message)
```


Удаляет кнопки голосования.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Объект [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будут очищены категории. |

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
### getCategories(MapiMessageItemBase message) {#getCategories-com.aspose.email.MapiMessageItemBase-}
```
public static System.Collections.IList getCategories(MapiMessageItemBase message)
```


Получить доступные категории сообщений.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в который добавляются категории. |

**Returns:**
com.aspose.ms.System.Collections.IList - список добавленных категорий.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getOptions(MapiMessageItemBase message) {#getOptions-com.aspose.email.MapiMessageItemBase-}
```
public static FollowUpOptions getOptions(MapiMessageItemBase message)
```


Получает параметры последующего действия сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором установлены параметры. |

**Returns:**
[FollowUpOptions](../../com.aspose.email/followupoptions) - The [FollowUpOptions](../../com.aspose.email/followupoptions) that represents options for using follow-up flags, reminders, category and voting buttons.
### getReactions(MapiMessageItemBase message) {#getReactions-com.aspose.email.MapiMessageItemBase-}
```
public static System.Collections.Generic.IGenericList<UserReaction> getReactions(MapiMessageItemBase message)
```


Получить доступные реакции на сообщение.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в который добавляются категории. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.UserReaction> - список добавленных реакций
### getVotingButtons(MapiMessageItemBase message) {#getVotingButtons-com.aspose.email.MapiMessageItemBase-}
```
public static System.Collections.IList getVotingButtons(MapiMessageItemBase message)
```


Получить доступные кнопки голосования сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в который добавляются кнопки. |

**Returns:**
com.aspose.ms.System.Collections.IList - список добавленных кнопок голосования.
### getVotingButtonsArray(MapiMessageItemBase message) {#getVotingButtonsArray-com.aspose.email.MapiMessageItemBase-}
```
public static String[] getVotingButtonsArray(MapiMessageItemBase message)
```


Получить доступные кнопки голосования сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент MapiMessageItemBase, в который добавляются кнопки. |

**Returns:**
java.lang.String[] - список добавленных кнопок голосования.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### markAsCompleted(MapiMessageItemBase message) {#markAsCompleted-com.aspose.email.MapiMessageItemBase-}
```
public static void markAsCompleted(MapiMessageItemBase message)
```


Помечает помеченное сообщение как завершённое.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором установлен флаг. |

### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeCategory(MapiMessageItemBase message, String categoryName) {#removeCategory-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void removeCategory(MapiMessageItemBase message, String categoryName)
```


Удаляет категорию.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Сообщение. |
| categoryName | java.lang.String | Имя категории. |

### removeVotingButton(MapiMessageItemBase message, String displayName) {#removeVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void removeVotingButton(MapiMessageItemBase message, String displayName)
```


Удаляет кнопку голосования.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), из которого удаляется кнопка голосования. |
| displayName | java.lang.String | Отображаемое имя кнопки. |

### setFlag(MapiMessageItemBase message, String flagRequest) {#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void setFlag(MapiMessageItemBase message, String flagRequest)
```


Устанавливает флаг последующего действия для сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будет установлен флаг. |
| flagRequest | java.lang.String | Строка, указывающая запрошенное действие для сообщения электронной почты. |

### setFlag(MapiMessageItemBase message, String flagRequest, Date startDate, Date dueDate) {#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-java.util.Date-}
```
public static void setFlag(MapiMessageItemBase message, String flagRequest, Date startDate, Date dueDate)
```


Устанавливает флаг последующего действия для сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будет установлен флаг. |
| flagRequest | java.lang.String | Строка, указывающая запрошенное действие для сообщения электронной почты. |
| startDate | java.util.Date | Дата начала. |
| dueDate | java.util.Date | Дата выполнения. |

### setFlagForRecipients(MapiMessageItemBase message, String flagRequest) {#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void setFlagForRecipients(MapiMessageItemBase message, String flagRequest)
```


Устанавливает флаг для черновика сообщения, чтобы напомнить получателям о последующем действии.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будет установлен флаг. |
| flagRequest | java.lang.String | Строка, указывающая запрошенное действие для получателей сообщения электронной почты. |

### setFlagForRecipients(MapiMessageItemBase message, String flagRequest, Date reminderTime) {#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-}
```
public static void setFlagForRecipients(MapiMessageItemBase message, String flagRequest, Date reminderTime)
```


Устанавливает флаг для черновика сообщения, чтобы напомнить получателям о последующем действии.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будет установлен флаг. |
| flagRequest | java.lang.String | Строка, указывающая запрошенное действие для получателей сообщения электронной почты. |
| reminderTime | java.util.Date | Дата, указывающая дату и время, когда должно сработать напоминание. |

### setOptions(MapiMessageItemBase message, FollowUpOptions options) {#setOptions-com.aspose.email.MapiMessageItemBase-com.aspose.email.FollowUpOptions-}
```
public static void setOptions(MapiMessageItemBase message, FollowUpOptions options)
```


Устанавливает дополнительные параметры последующего действия для сообщения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | Элемент [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase), в котором будет установлен флаг. |
| options | [FollowUpOptions](../../com.aspose.email/followupoptions) | Объект [FollowUpOptions](../../com.aspose.email/followupoptions), представляющий параметры использования флагов последующего действия и напоминаний. |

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

