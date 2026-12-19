---
title: "InboxRule"
second_title: "Aspose.Email for Java API 参考"
description: "表示收件箱规则"
type: docs
weight: 351
url: /zh/java/com.aspose.email/inboxrule/
---

**Inheritance:**
java.lang.Object
```
public final class InboxRule
```

表示收件箱规则
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [InboxRule()](#InboxRule--) | 初始化 [InboxRule](../../com.aspose.email/inboxrule) 类的新实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [createRuleDeleteContaining(String[] filter)](#createRuleDeleteContaining-java.lang.String---) | 创建收件箱规则，删除正文或主题中包含指定字符串的邮件 |
| [createRuleDeleteFrom(MailAddress from)](#createRuleDeleteFrom-com.aspose.email.MailAddress-) | 创建收件箱规则，删除来自指定发件人的邮件 |
| [createRuleMoveContaining(String[] filter, String destinationFolderId)](#createRuleMoveContaining-java.lang.String---java.lang.String-) | 创建收件箱规则，将正文或主题中包含指定字符串的邮件移动到指定文件夹 |
| [createRuleMoveFrom(MailAddress from, String destinationFolderId)](#createRuleMoveFrom-com.aspose.email.MailAddress-java.lang.String-) | 创建收件箱规则，将来自指定发件人的邮件移动到指定文件夹 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getActions()](#getActions--) | 获取或设置条件满足时对邮件执行的操作。 |
| [getClass()](#getClass--) |  |
| [getConditions()](#getConditions--) | 获取或设置条件，当满足时将触发该规则的操作。 |
| [getDisplayName()](#getDisplayName--) | 获取或设置规则的显示名称。 |
| [getExceptions()](#getExceptions--) | 获取或设置表示收件箱规则所有可用例外条件的例外项。 |
| [getPriority()](#getPriority--) | 获取或设置指示规则执行顺序的值。 |
| [getRuleId()](#getRuleId--) | 获取或设置规则标识符。 |
| [hashCode()](#hashCode--) |  |
| [isEnabled()](#isEnabled--) | 获取或设置指示规则是否已启用的值。 |
| [isInError()](#isInError--) | 获取指示规则是否处于错误状态的值。 |
| [isNotSupported()](#isNotSupported--) | 获取指示规则是否无法通过托管代码 API 修改的值。 |
| [isReadOnly()](#isReadOnly--) | 获取或设置指示规则是否为只读的值。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setActions(RuleActions value)](#setActions-com.aspose.email.RuleActions-) | 获取或设置条件满足时对邮件执行的操作。 |
| [setConditions(RulePredicates value)](#setConditions-com.aspose.email.RulePredicates-) | 获取或设置条件，当满足时将触发该规则的操作。 |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | 获取或设置规则的显示名称。 |
| [setEnabled(boolean value)](#setEnabled-boolean-) | 获取或设置指示规则是否已启用的值。 |
| [setExceptions(RulePredicates value)](#setExceptions-com.aspose.email.RulePredicates-) | 获取或设置表示收件箱规则所有可用例外条件的例外项。 |
| [setPriority(int value)](#setPriority-int-) | 获取或设置指示规则执行顺序的值。 |
| [setReadOnly(Boolean value)](#setReadOnly-java.lang.Boolean-) | 获取或设置指示规则是否为只读的值。 |
| [setRuleId(String value)](#setRuleId-java.lang.String-) | 获取或设置规则标识符。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### InboxRule() {#InboxRule--}
```
public InboxRule()
```


初始化 [InboxRule](../../com.aspose.email/inboxrule) 类的新实例

### createRuleDeleteContaining(String[] filter) {#createRuleDeleteContaining-java.lang.String---}
```
public static InboxRule createRuleDeleteContaining(String[] filter)
```


创建收件箱规则，删除正文或主题中包含指定字符串的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filter | java.lang.String[] | 要搜索的字符串 |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### createRuleDeleteFrom(MailAddress from) {#createRuleDeleteFrom-com.aspose.email.MailAddress-}
```
public static InboxRule createRuleDeleteFrom(MailAddress from)
```


创建收件箱规则，删除来自指定发件人的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| from | [MailAddress](../../com.aspose.email/mailaddress) | 发件人的 [EmailAddress](../../com.aspose.email/emailaddress) |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### createRuleMoveContaining(String[] filter, String destinationFolderId) {#createRuleMoveContaining-java.lang.String---java.lang.String-}
```
public static InboxRule createRuleMoveContaining(String[] filter, String destinationFolderId)
```


创建收件箱规则，将正文或主题中包含指定字符串的邮件移动到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filter | java.lang.String[] | 要搜索的字符串 |
| destinationFolderId | java.lang.String | 邮件将被移动到的文件夹的 ID |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### createRuleMoveFrom(MailAddress from, String destinationFolderId) {#createRuleMoveFrom-com.aspose.email.MailAddress-java.lang.String-}
```
public static InboxRule createRuleMoveFrom(MailAddress from, String destinationFolderId)
```


创建收件箱规则，将来自指定发件人的邮件移动到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| from | [MailAddress](../../com.aspose.email/mailaddress) | 发件人的 [EmailAddress](../../com.aspose.email/emailaddress) |
| destinationFolderId | java.lang.String | 邮件将被移动到的文件夹的 ID |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - A created [InboxRule](../../com.aspose.email/inboxrule)
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getActions() {#getActions--}
```
public final RuleActions getActions()
```


获取或设置条件满足时对邮件执行的操作。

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


获取或设置条件，当满足时将触发该规则的操作。

**Returns:**
[RulePredicates](../../com.aspose.email/rulepredicates)
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


获取或设置规则的显示名称。

**Returns:**
java.lang.String
### getExceptions() {#getExceptions--}
```
public final RulePredicates getExceptions()
```


获取或设置表示收件箱规则所有可用例外条件的例外项。

**Returns:**
[RulePredicates](../../com.aspose.email/rulepredicates)
### getPriority() {#getPriority--}
```
public final int getPriority()
```


获取或设置指示规则执行顺序的值。

**Returns:**
int
### getRuleId() {#getRuleId--}
```
public final String getRuleId()
```


获取或设置规则标识符。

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


获取或设置指示规则是否已启用的值。

**Returns:**
boolean
### isInError() {#isInError--}
```
public final boolean isInError()
```


获取指示规则是否处于错误状态的值。

**Returns:**
boolean
### isNotSupported() {#isNotSupported--}
```
public final boolean isNotSupported()
```


获取指示规则是否无法通过托管代码 API 修改的值。

**Returns:**
boolean
### isReadOnly() {#isReadOnly--}
```
public final Boolean isReadOnly()
```


获取或设置指示规则是否为只读的值。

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


获取或设置条件满足时对邮件执行的操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [RuleActions](../../com.aspose.email/ruleactions) |  |

### setConditions(RulePredicates value) {#setConditions-com.aspose.email.RulePredicates-}
```
public final void setConditions(RulePredicates value)
```


获取或设置条件，当满足时将触发该规则的操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [RulePredicates](../../com.aspose.email/rulepredicates) |  |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


获取或设置规则的显示名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setEnabled(boolean value) {#setEnabled-boolean-}
```
public final void setEnabled(boolean value)
```


获取或设置指示规则是否已启用的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setExceptions(RulePredicates value) {#setExceptions-com.aspose.email.RulePredicates-}
```
public final void setExceptions(RulePredicates value)
```


获取或设置表示收件箱规则所有可用例外条件的例外项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [RulePredicates](../../com.aspose.email/rulepredicates) |  |

### setPriority(int value) {#setPriority-int-}
```
public final void setPriority(int value)
```


获取或设置指示规则执行顺序的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setReadOnly(Boolean value) {#setReadOnly-java.lang.Boolean-}
```
public final void setReadOnly(Boolean value)
```


获取或设置指示规则是否为只读的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.Boolean |  |

### setRuleId(String value) {#setRuleId-java.lang.String-}
```
public final void setRuleId(String value)
```


获取或设置规则标识符。

**Parameters:**
| 参数 | 类型 | 描述 |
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
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

