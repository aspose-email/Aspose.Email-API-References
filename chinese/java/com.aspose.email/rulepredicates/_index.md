---
title: "RulePredicates"
second_title: "Aspose.Email for Java API 参考"
description: "表示规则谓词"
type: docs
weight: 646
url: /zh/java/com.aspose.email/rulepredicates/
---

**Inheritance:**
java.lang.Object
```
public final class RulePredicates
```

表示规则谓词
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [RulePredicates()](#RulePredicates--) | 初始化一个新的 [RulePredicates](../../com.aspose.email/rulepredicates) 类实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [containsBodyStrings()](#containsBodyStrings--) | 获取或设置出现在传入消息正文中的字符串，以便条件或例外适用。 |
| [containsBodyStrings(System.Collections.Specialized.StringCollection value)](#containsBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置出现在传入消息正文中的字符串，以便条件或例外适用。 |
| [containsHeaderStrings()](#containsHeaderStrings--) | 获取或设置出现在传入消息头部中的字符串，以便条件或例外适用。 |
| [containsHeaderStrings(System.Collections.Specialized.StringCollection value)](#containsHeaderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置出现在传入消息头部中的字符串，以便条件或例外适用。 |
| [containsRecipientStrings()](#containsRecipientStrings--) | 获取或设置出现在传入消息的 ToRecipients 或 CcRecipients 属性中的字符串，以便条件或例外适用。 |
| [containsRecipientStrings(System.Collections.Specialized.StringCollection value)](#containsRecipientStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置出现在传入消息的 ToRecipients 或 CcRecipients 属性中的字符串，以便条件或例外适用。 |
| [containsSenderStrings()](#containsSenderStrings--) | 获取或设置出现在传入消息的 From 属性中的字符串，以便条件或例外适用 |
| [containsSenderStrings(System.Collections.Specialized.StringCollection value)](#containsSenderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置出现在传入消息的 From 属性中的字符串，以便条件或例外适用 |
| [containsSubjectOrBodyStrings()](#containsSubjectOrBodyStrings--) | 获取或设置出现在传入消息的正文或主题中的字符串，以便条件或例外适用。 |
| [containsSubjectOrBodyStrings(System.Collections.Specialized.StringCollection value)](#containsSubjectOrBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置出现在传入消息的正文或主题中的字符串，以便条件或例外适用。 |
| [containsSubjectStrings()](#containsSubjectStrings--) | 获取或设置出现在传入邮件主题中的字符串，以便条件或异常适用。 |
| [containsSubjectStrings(System.Collections.Specialized.StringCollection value)](#containsSubjectStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置出现在传入邮件主题中的字符串，以便条件或异常适用。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategories()](#getCategories--) | 获取或设置传入邮件的类别标签，以便条件或异常适用。 |
| [getClass()](#getClass--) |  |
| [getFlaggedForAction()](#getFlaggedForAction--) | 获取或设置传入邮件上出现的操作值标志，以便条件或异常适用。 |
| [getFromAddresses()](#getFromAddresses--) | 获取或设置传入邮件发送者的电子邮件地址，以便条件或异常适用。 |
| [getFromConnectedAccounts()](#getFromConnectedAccounts--) | 获取或设置传入邮件必须来自的电子邮件账户名称，以便条件或异常适用。 |
| [getImportance()](#getImportance--) | 获取或设置传入邮件标记的重要性，以便条件或异常适用。 |
| [getItemClasses()](#getItemClasses--) | 获取或设置传入邮件必须标记的项目类，以便条件或异常适用。 |
| [getMessageClassifications()](#getMessageClassifications--) | 获取或设置传入邮件必须标记的消息分类，以便条件或异常适用。 |
| [getRulePredicateFlags()](#getRulePredicateFlags--) | 获取或设置规则谓词标志 |
| [getSensitivity()](#getSensitivity--) | 获取或设置传入邮件必须标记的敏感度，以便条件或异常适用。 |
| [getSentToAddresses()](#getSentToAddresses--) | 获取或设置传入邮件必须发送到的电子邮件地址，以便条件或异常适用。 |
| [getWithinDateRange()](#getWithinDateRange--) | 获取或设置传入邮件必须在其内收到的日期范围，以便条件或异常适用。 |
| [getWithinSizeRange()](#getWithinSizeRange--) | 获取或设置传入邮件必须具备的最小和最大大小，以便条件或异常适用。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCategories(System.Collections.Specialized.StringCollection value)](#setCategories-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置传入邮件的类别标签，以便条件或异常适用。 |
| [setFlaggedForAction(int value)](#setFlaggedForAction-int-) | 获取或设置传入邮件上出现的操作值标志，以便条件或异常适用。 |
| [setFromAddresses(MailAddressCollection value)](#setFromAddresses-com.aspose.email.MailAddressCollection-) | 获取或设置传入邮件发送者的电子邮件地址，以便条件或异常适用。 |
| [setFromConnectedAccounts(System.Collections.Specialized.StringCollection value)](#setFromConnectedAccounts-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置传入邮件必须来自的电子邮件账户名称，以便条件或异常适用。 |
| [setImportance(int value)](#setImportance-int-) | 获取或设置传入邮件标记的重要性，以便条件或异常适用。 |
| [setItemClasses(System.Collections.Specialized.StringCollection value)](#setItemClasses-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置传入邮件必须标记的项目类，以便条件或异常适用。 |
| [setMessageClassifications(System.Collections.Specialized.StringCollection value)](#setMessageClassifications-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取或设置传入邮件必须标记的消息分类，以便条件或异常适用。 |
| [setRulePredicateFlags(int value)](#setRulePredicateFlags-int-) | 获取或设置规则谓词标志 |
| [setSensitivity(int value)](#setSensitivity-int-) | 获取或设置传入邮件必须标记的敏感度，以便条件或异常适用。 |
| [setSentToAddresses(MailAddressCollection value)](#setSentToAddresses-com.aspose.email.MailAddressCollection-) | 获取或设置传入邮件必须发送到的电子邮件地址，以便条件或异常适用。 |
| [setWithinDateRange(DateRange value)](#setWithinDateRange-com.aspose.email.DateRange-) | 获取或设置传入邮件必须在其内收到的日期范围，以便条件或异常适用。 |
| [setWithinSizeRange(SizeRange value)](#setWithinSizeRange-com.aspose.email.SizeRange-) | 获取或设置传入邮件必须具备的最小和最大大小，以便条件或异常适用。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### RulePredicates() {#RulePredicates--}
```
public RulePredicates()
```


初始化一个新的 [RulePredicates](../../com.aspose.email/rulepredicates) 类实例

### containsBodyStrings() {#containsBodyStrings--}
```
public final System.Collections.Specialized.StringCollection containsBodyStrings()
```


获取或设置出现在传入消息正文中的字符串，以便条件或例外适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsBodyStrings(System.Collections.Specialized.StringCollection value) {#containsBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsBodyStrings(System.Collections.Specialized.StringCollection value)
```


获取或设置出现在传入消息正文中的字符串，以便条件或例外适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsHeaderStrings() {#containsHeaderStrings--}
```
public final System.Collections.Specialized.StringCollection containsHeaderStrings()
```


获取或设置出现在传入消息头部中的字符串，以便条件或例外适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsHeaderStrings(System.Collections.Specialized.StringCollection value) {#containsHeaderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsHeaderStrings(System.Collections.Specialized.StringCollection value)
```


获取或设置出现在传入消息头部中的字符串，以便条件或例外适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsRecipientStrings() {#containsRecipientStrings--}
```
public final System.Collections.Specialized.StringCollection containsRecipientStrings()
```


获取或设置出现在传入消息的 ToRecipients 或 CcRecipients 属性中的字符串，以便条件或例外适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsRecipientStrings(System.Collections.Specialized.StringCollection value) {#containsRecipientStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsRecipientStrings(System.Collections.Specialized.StringCollection value)
```


获取或设置出现在传入消息的 ToRecipients 或 CcRecipients 属性中的字符串，以便条件或例外适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsSenderStrings() {#containsSenderStrings--}
```
public final System.Collections.Specialized.StringCollection containsSenderStrings()
```


获取或设置出现在传入消息的 From 属性中的字符串，以便条件或例外适用

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsSenderStrings(System.Collections.Specialized.StringCollection value) {#containsSenderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsSenderStrings(System.Collections.Specialized.StringCollection value)
```


获取或设置出现在传入消息的 From 属性中的字符串，以便条件或例外适用

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsSubjectOrBodyStrings() {#containsSubjectOrBodyStrings--}
```
public final System.Collections.Specialized.StringCollection containsSubjectOrBodyStrings()
```


获取或设置出现在传入消息的正文或主题中的字符串，以便条件或例外适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsSubjectOrBodyStrings(System.Collections.Specialized.StringCollection value) {#containsSubjectOrBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsSubjectOrBodyStrings(System.Collections.Specialized.StringCollection value)
```


获取或设置出现在传入消息的正文或主题中的字符串，以便条件或例外适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsSubjectStrings() {#containsSubjectStrings--}
```
public final System.Collections.Specialized.StringCollection containsSubjectStrings()
```


获取或设置出现在传入邮件主题中的字符串，以便条件或异常适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsSubjectStrings(System.Collections.Specialized.StringCollection value) {#containsSubjectStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsSubjectStrings(System.Collections.Specialized.StringCollection value)
```


获取或设置出现在传入邮件主题中的字符串，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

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
### getCategories() {#getCategories--}
```
public final System.Collections.Specialized.StringCollection getCategories()
```


获取或设置传入邮件的类别标签，以便条件或异常适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFlaggedForAction() {#getFlaggedForAction--}
```
public final int getFlaggedForAction()
```


获取或设置传入邮件上出现的操作值标志，以便条件或异常适用。

**Returns:**
int
### getFromAddresses() {#getFromAddresses--}
```
public final MailAddressCollection getFromAddresses()
```


获取或设置传入邮件发送者的电子邮件地址，以便条件或异常适用。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getFromConnectedAccounts() {#getFromConnectedAccounts--}
```
public final System.Collections.Specialized.StringCollection getFromConnectedAccounts()
```


获取或设置传入邮件必须来自的电子邮件账户名称，以便条件或异常适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getImportance() {#getImportance--}
```
public final int getImportance()
```


获取或设置传入邮件标记的重要性，以便条件或异常适用。

**Returns:**
int
### getItemClasses() {#getItemClasses--}
```
public final System.Collections.Specialized.StringCollection getItemClasses()
```


获取或设置传入邮件必须标记的项目类，以便条件或异常适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getMessageClassifications() {#getMessageClassifications--}
```
public final System.Collections.Specialized.StringCollection getMessageClassifications()
```


获取或设置传入邮件必须标记的消息分类，以便条件或异常适用。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getRulePredicateFlags() {#getRulePredicateFlags--}
```
public final int getRulePredicateFlags()
```


获取或设置规则谓词标志

**Returns:**
int
### getSensitivity() {#getSensitivity--}
```
public final int getSensitivity()
```


获取或设置传入邮件必须标记的敏感度，以便条件或异常适用。

**Returns:**
int
### getSentToAddresses() {#getSentToAddresses--}
```
public final MailAddressCollection getSentToAddresses()
```


获取或设置传入邮件必须发送到的电子邮件地址，以便条件或异常适用。

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getWithinDateRange() {#getWithinDateRange--}
```
public final DateRange getWithinDateRange()
```


获取或设置传入邮件必须在其内收到的日期范围，以便条件或异常适用。

**Returns:**
[DateRange](../../com.aspose.email/daterange)
### getWithinSizeRange() {#getWithinSizeRange--}
```
public final SizeRange getWithinSizeRange()
```


获取或设置传入邮件必须具备的最小和最大大小，以便条件或异常适用。

**Returns:**
[SizeRange](../../com.aspose.email/sizerange)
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




### setCategories(System.Collections.Specialized.StringCollection value) {#setCategories-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setCategories(System.Collections.Specialized.StringCollection value)
```


获取或设置传入邮件的类别标签，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setFlaggedForAction(int value) {#setFlaggedForAction-int-}
```
public final void setFlaggedForAction(int value)
```


获取或设置传入邮件上出现的操作值标志，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setFromAddresses(MailAddressCollection value) {#setFromAddresses-com.aspose.email.MailAddressCollection-}
```
public final void setFromAddresses(MailAddressCollection value)
```


获取或设置传入邮件发送者的电子邮件地址，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setFromConnectedAccounts(System.Collections.Specialized.StringCollection value) {#setFromConnectedAccounts-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setFromConnectedAccounts(System.Collections.Specialized.StringCollection value)
```


获取或设置传入邮件必须来自的电子邮件账户名称，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setImportance(int value) {#setImportance-int-}
```
public final void setImportance(int value)
```


获取或设置传入邮件标记的重要性，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setItemClasses(System.Collections.Specialized.StringCollection value) {#setItemClasses-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setItemClasses(System.Collections.Specialized.StringCollection value)
```


获取或设置传入邮件必须标记的项目类，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setMessageClassifications(System.Collections.Specialized.StringCollection value) {#setMessageClassifications-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setMessageClassifications(System.Collections.Specialized.StringCollection value)
```


获取或设置传入邮件必须标记的消息分类，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setRulePredicateFlags(int value) {#setRulePredicateFlags-int-}
```
public final void setRulePredicateFlags(int value)
```


获取或设置规则谓词标志

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSensitivity(int value) {#setSensitivity-int-}
```
public final void setSensitivity(int value)
```


获取或设置传入邮件必须标记的敏感度，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSentToAddresses(MailAddressCollection value) {#setSentToAddresses-com.aspose.email.MailAddressCollection-}
```
public final void setSentToAddresses(MailAddressCollection value)
```


获取或设置传入邮件必须发送到的电子邮件地址，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setWithinDateRange(DateRange value) {#setWithinDateRange-com.aspose.email.DateRange-}
```
public final void setWithinDateRange(DateRange value)
```


获取或设置传入邮件必须在其内收到的日期范围，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [DateRange](../../com.aspose.email/daterange) |  |

### setWithinSizeRange(SizeRange value) {#setWithinSizeRange-com.aspose.email.SizeRange-}
```
public final void setWithinSizeRange(SizeRange value)
```


获取或设置传入邮件必须具备的最小和最大大小，以便条件或异常适用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [SizeRange](../../com.aspose.email/sizerange) |  |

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

