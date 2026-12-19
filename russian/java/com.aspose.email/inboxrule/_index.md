---
title: "InboxRule"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет правило входящих сообщений."
type: docs
weight: 351
url: /ru/java/com.aspose.email/inboxrule/
---

**Inheritance:**
java.lang.Object
```
public final class InboxRule
```

Представляет правило входящих сообщений.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [InboxRule()](#InboxRule--) | Инициализирует новый экземпляр класса [InboxRule](../../com.aspose.email/inboxrule) |
## Методы

| Метод | Описание |
| --- | --- |
| [createRuleDeleteContaining(String[] filter)](#createRuleDeleteContaining-java.lang.String---) | Создаёт правило входящих, которое удаляет сообщения, содержащие указанные строки в теле или в теме |
| [createRuleDeleteFrom(MailAddress from)](#createRuleDeleteFrom-com.aspose.email.MailAddress-) | Создает правило входящих, которое удаляет сообщения от указанных отправителей |
| [createRuleMoveContaining(String[] filter, String destinationFolderId)](#createRuleMoveContaining-java.lang.String---java.lang.String-) | Создает правило входящих, которое перемещает сообщения, содержащие указанные строки в теле или теме, в указанный каталог |
| [createRuleMoveFrom(MailAddress from, String destinationFolderId)](#createRuleMoveFrom-com.aspose.email.MailAddress-java.lang.String-) | Создает правило входящих, которое перемещает сообщения от указанных отправителей в указанный каталог |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActions()](#getActions--) | Получает или задает действия, которые будут выполнены над сообщением, когда условия выполнены. |
| [getClass()](#getClass--) |  |
| [getConditions()](#getConditions--) | Получает или задает условия, которые при выполнении активируют действия правила для данного правила. |
| [getDisplayName()](#getDisplayName--) | Получает или задает отображаемое имя правила. |
| [getExceptions()](#getExceptions--) | Получает или задает исключения, представляющие все доступные условия исключений правила входящих. |
| [getPriority()](#getPriority--) | Получает или задает значение, указывающее порядок выполнения правила. |
| [getRuleId()](#getRuleId--) | Получает или задает идентификатор правила. |
| [hashCode()](#hashCode--) |  |
| [isEnabled()](#isEnabled--) | Получает или задает значение, указывающее, включено ли правило. |
| [isInError()](#isInError--) | Получает значение, указывающее, находится ли правило в состоянии ошибки. |
| [isNotSupported()](#isNotSupported--) | Получает значение, указывающее, нельзя ли изменить правило с помощью управляемых API. |
| [isReadOnly()](#isReadOnly--) | Получает или задает значение, указывающее, является ли правило только для чтения. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setActions(RuleActions value)](#setActions-com.aspose.email.RuleActions-) | Получает или задает действия, которые будут выполнены над сообщением, когда условия выполнены. |
| [setConditions(RulePredicates value)](#setConditions-com.aspose.email.RulePredicates-) | Получает или задает условия, которые при выполнении активируют действия правила для данного правила. |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Получает или задает отображаемое имя правила. |
| [setEnabled(boolean value)](#setEnabled-boolean-) | Получает или задает значение, указывающее, включено ли правило. |
| [setExceptions(RulePredicates value)](#setExceptions-com.aspose.email.RulePredicates-) | Получает или задает исключения, представляющие все доступные условия исключений правила входящих. |
| [setPriority(int value)](#setPriority-int-) | Получает или задает значение, указывающее порядок выполнения правила. |
| [setReadOnly(Boolean value)](#setReadOnly-java.lang.Boolean-) | Получает или задает значение, указывающее, является ли правило только для чтения. |
| [setRuleId(String value)](#setRuleId-java.lang.String-) | Получает или задает идентификатор правила. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### InboxRule() {#InboxRule--}
```
public InboxRule()
```


Инициализирует новый экземпляр класса [InboxRule](../../com.aspose.email/inboxrule)

### createRuleDeleteContaining(String[] filter) {#createRuleDeleteContaining-java.lang.String---}
```
public static InboxRule createRuleDeleteContaining(String[] filter)
```


Создаёт правило входящих, которое удаляет сообщения, содержащие указанные строки в теле или в теме

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | java.lang.String[] | Строки для поиска |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### createRuleDeleteFrom(MailAddress from) {#createRuleDeleteFrom-com.aspose.email.MailAddress-}
```
public static InboxRule createRuleDeleteFrom(MailAddress from)
```


Создает правило входящих, которое удаляет сообщения от указанных отправителей

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | [MailAddress](../../com.aspose.email/mailaddress) | Адрес [EmailAddress](../../com.aspose.email/emailaddress) отправителя |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### createRuleMoveContaining(String[] filter, String destinationFolderId) {#createRuleMoveContaining-java.lang.String---java.lang.String-}
```
public static InboxRule createRuleMoveContaining(String[] filter, String destinationFolderId)
```


Создает правило входящих, которое перемещает сообщения, содержащие указанные строки в теле или теме, в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | java.lang.String[] | Строки для поиска |
| destinationFolderId | java.lang.String | Идентификатор папки, в которую будут перемещаться сообщения |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### createRuleMoveFrom(MailAddress from, String destinationFolderId) {#createRuleMoveFrom-com.aspose.email.MailAddress-java.lang.String-}
```
public static InboxRule createRuleMoveFrom(MailAddress from, String destinationFolderId)
```


Создает правило входящих, которое перемещает сообщения от указанных отправителей в указанный каталог

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| from | [MailAddress](../../com.aspose.email/mailaddress) | Адрес [EmailAddress](../../com.aspose.email/emailaddress) отправителя |
| destinationFolderId | java.lang.String | Идентификатор папки, в которую будут перемещаться сообщения |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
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
### getActions() {#getActions--}
```
public final RuleActions getActions()
```


Получает или задает действия, которые будут выполнены над сообщением, когда условия выполнены.

**Returns:**
[RuleActions](../../com.aspose.email/ruleactions)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConditions() {#getConditions--}
```
public final RulePredicates getConditions()
```


Получает или задает условия, которые при выполнении активируют действия правила для данного правила.

**Returns:**
[RulePredicates](../../com.aspose.email/rulepredicates)
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Получает или задает отображаемое имя правила.

**Returns:**
java.lang.String
### getExceptions() {#getExceptions--}
```
public final RulePredicates getExceptions()
```


Получает или задает исключения, представляющие все доступные условия исключений правила входящих.

**Returns:**
[RulePredicates](../../com.aspose.email/rulepredicates)
### getPriority() {#getPriority--}
```
public final int getPriority()
```


Получает или задает значение, указывающее порядок выполнения правила.

**Returns:**
int
### getRuleId() {#getRuleId--}
```
public final String getRuleId()
```


Получает или задает идентификатор правила.

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isEnabled() {#isEnabled--}
```
public final boolean isEnabled()
```


Получает или задает значение, указывающее, включено ли правило.

**Returns:**
boolean
### isInError() {#isInError--}
```
public final boolean isInError()
```


Получает значение, указывающее, находится ли правило в состоянии ошибки.

**Returns:**
boolean
### isNotSupported() {#isNotSupported--}
```
public final boolean isNotSupported()
```


Получает значение, указывающее, нельзя ли изменить правило с помощью управляемых API.

**Returns:**
boolean
### isReadOnly() {#isReadOnly--}
```
public final Boolean isReadOnly()
```


Получает или задает значение, указывающее, является ли правило только для чтения.

**Returns:**
java.lang.Boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setActions(RuleActions value) {#setActions-com.aspose.email.RuleActions-}
```
public final void setActions(RuleActions value)
```


Получает или задает действия, которые будут выполнены над сообщением, когда условия выполнены.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [RuleActions](../../com.aspose.email/ruleactions) |  |

### setConditions(RulePredicates value) {#setConditions-com.aspose.email.RulePredicates-}
```
public final void setConditions(RulePredicates value)
```


Получает или задает условия, которые при выполнении активируют действия правила для данного правила.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [RulePredicates](../../com.aspose.email/rulepredicates) |  |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


Получает или задает отображаемое имя правила.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public final void setEnabled(boolean value)
```


Получает или задает значение, указывающее, включено ли правило.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### setExceptions(RulePredicates value) {#setExceptions-com.aspose.email.RulePredicates-}
```
public final void setExceptions(RulePredicates value)
```


Получает или задает исключения, представляющие все доступные условия исключений правила входящих.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [RulePredicates](../../com.aspose.email/rulepredicates) |  |

### setPriority(int value) {#setPriority-int-}
```
public final void setPriority(int value)
```


Получает или задает значение, указывающее порядок выполнения правила.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setReadOnly(Boolean value) {#setReadOnly-java.lang.Boolean-}
```
public final void setReadOnly(Boolean value)
```


Получает или задает значение, указывающее, является ли правило только для чтения.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.Boolean |  |

### setRuleId(String value) {#setRuleId-java.lang.String-}
```
public final void setRuleId(String value)
```


Получает или задает идентификатор правила.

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

