---
title: "FollowUpManager"
second_title: "Aspose.Email for Java API 参考"
description: "提供设置和处理 Outlook 跟进标记及类别的功能。"
type: docs
weight: 260
url: /zh/java/com.aspose.email/followupmanager/
---

**Inheritance:**
java.lang.Object
```
public class FollowUpManager
```

提供设置和处理 Outlook 跟进标记和类别的功能。支持在 [MapiMessage](../../com.aspose.email/mapimessage) 中添加和删除标记的功能，并且可以将其标记为已完成。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FollowUpManager()](#FollowUpManager--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [addCategory(MapiMessageItemBase message, String categoryName)](#addCategory-com.aspose.email.MapiMessageItemBase-java.lang.String-) | 为消息添加类别。 |
| [addVotingButton(MapiMessageItemBase message, String displayName)](#addVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-) | 添加投票按钮。 |
| [clearCategories(MapiMessageItemBase message)](#clearCategories-com.aspose.email.MapiMessageItemBase-) | 清除类别。 |
| [clearFlag(MapiMessageItemBase message)](#clearFlag-com.aspose.email.MapiMessageItemBase-) | 清除跟进标记和提醒。 |
| [clearVotingButtons(MapiMessageItemBase message)](#clearVotingButtons-com.aspose.email.MapiMessageItemBase-) | 删除投票按钮。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategories(MapiMessageItemBase message)](#getCategories-com.aspose.email.MapiMessageItemBase-) | 获取可用的消息类别。 |
| [getClass()](#getClass--) |  |
| [getOptions(MapiMessageItemBase message)](#getOptions-com.aspose.email.MapiMessageItemBase-) | 获取消息的跟进选项。 |
| [getReactions(MapiMessageItemBase message)](#getReactions-com.aspose.email.MapiMessageItemBase-) | 获取可用的消息回应。 |
| [getVotingButtons(MapiMessageItemBase message)](#getVotingButtons-com.aspose.email.MapiMessageItemBase-) | 获取可用的消息投票按钮。 |
| [getVotingButtonsArray(MapiMessageItemBase message)](#getVotingButtonsArray-com.aspose.email.MapiMessageItemBase-) | 获取可用的消息投票按钮。 |
| [hashCode()](#hashCode--) |  |
| [markAsCompleted(MapiMessageItemBase message)](#markAsCompleted-com.aspose.email.MapiMessageItemBase-) | 将已标记的消息标记为已完成。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeCategory(MapiMessageItemBase message, String categoryName)](#removeCategory-com.aspose.email.MapiMessageItemBase-java.lang.String-) | 移除类别。 |
| [removeVotingButton(MapiMessageItemBase message, String displayName)](#removeVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-) | 移除投票按钮。 |
| [setFlag(MapiMessageItemBase message, String flagRequest)](#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-) | 为消息设置跟进标记。 |
| [setFlag(MapiMessageItemBase message, String flagRequest, Date startDate, Date dueDate)](#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-java.util.Date-) | 为消息设置跟进标记。 |
| [setFlagForRecipients(MapiMessageItemBase message, String flagRequest)](#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-) | 为草稿消息设置标记，以提醒收件人进行跟进。 |
| [setFlagForRecipients(MapiMessageItemBase message, String flagRequest, Date reminderTime)](#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-) | 为草稿消息设置标记，以提醒收件人进行跟进。 |
| [setOptions(MapiMessageItemBase message, FollowUpOptions options)](#setOptions-com.aspose.email.MapiMessageItemBase-com.aspose.email.FollowUpOptions-) | 为消息设置附加的跟进选项。 |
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


为消息添加类别。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中将添加类别。 |
| categoryName | java.lang.String | 类别名称。 |

### addVotingButton(MapiMessageItemBase message, String displayName) {#addVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void addVotingButton(MapiMessageItemBase message, String displayName)
```


添加投票按钮。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中添加投票按钮。 |
| displayName | java.lang.String | 按钮的显示名称。 |

### clearCategories(MapiMessageItemBase message) {#clearCategories-com.aspose.email.MapiMessageItemBase-}
```
public static void clearCategories(MapiMessageItemBase message)
```


清除类别。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中将清除类别。 |

### clearFlag(MapiMessageItemBase message) {#clearFlag-com.aspose.email.MapiMessageItemBase-}
```
public static void clearFlag(MapiMessageItemBase message)
```


清除跟进标记和提醒。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中设置标记。 |

### clearVotingButtons(MapiMessageItemBase message) {#clearVotingButtons-com.aspose.email.MapiMessageItemBase-}
```
public static void clearVotingButtons(MapiMessageItemBase message)
```


删除投票按钮。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中将清除类别。 |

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
### getCategories(MapiMessageItemBase message) {#getCategories-com.aspose.email.MapiMessageItemBase-}
```
public static System.Collections.IList getCategories(MapiMessageItemBase message)
```


获取可用的消息类别。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中添加类别。 |

**Returns:**
com.aspose.ms.System.Collections.IList - 已添加类别的列表。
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


获取消息的跟进选项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在设置选项的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |

**Returns:**
[FollowUpOptions](../../com.aspose.email/followupoptions) - The [FollowUpOptions](../../com.aspose.email/followupoptions) that represents options for using follow-up flags, reminders, category and voting buttons.
### getReactions(MapiMessageItemBase message) {#getReactions-com.aspose.email.MapiMessageItemBase-}
```
public static System.Collections.Generic.IGenericList<UserReaction> getReactions(MapiMessageItemBase message)
```


获取可用的消息回应。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中添加类别。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.UserReaction> - 已添加的反应列表
### getVotingButtons(MapiMessageItemBase message) {#getVotingButtons-com.aspose.email.MapiMessageItemBase-}
```
public static System.Collections.IList getVotingButtons(MapiMessageItemBase message)
```


获取可用的消息投票按钮。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在添加按钮的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |

**Returns:**
com.aspose.ms.System.Collections.IList - 已添加的投票按钮列表
### getVotingButtonsArray(MapiMessageItemBase message) {#getVotingButtonsArray-com.aspose.email.MapiMessageItemBase-}
```
public static String[] getVotingButtonsArray(MapiMessageItemBase message)
```


获取可用的消息投票按钮。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在添加按钮的 MapiMessageItemBase 中。 |

**Returns:**
java.lang.String[] - 已添加的投票按钮列表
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


将已标记的消息标记为已完成。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 该 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中设置标记。 |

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


移除类别。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 消息。 |
| categoryName | java.lang.String | 类别的名称。 |

### removeVotingButton(MapiMessageItemBase message, String displayName) {#removeVotingButton-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void removeVotingButton(MapiMessageItemBase message, String displayName)
```


移除投票按钮。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在移除投票按钮的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |
| displayName | java.lang.String | 按钮的显示名称。 |

### setFlag(MapiMessageItemBase message, String flagRequest) {#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void setFlag(MapiMessageItemBase message, String flagRequest)
```


为消息设置跟进标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在将设置标记的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |
| flagRequest | java.lang.String | 指示电子邮件消息请求操作的字符串。 |

### setFlag(MapiMessageItemBase message, String flagRequest, Date startDate, Date dueDate) {#setFlag-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-java.util.Date-}
```
public static void setFlag(MapiMessageItemBase message, String flagRequest, Date startDate, Date dueDate)
```


为消息设置跟进标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在将设置标记的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |
| flagRequest | java.lang.String | 指示电子邮件消息请求操作的字符串。 |
| startDate | java.util.Date | 开始日期。 |
| dueDate | java.util.Date | 截止日期。 |

### setFlagForRecipients(MapiMessageItemBase message, String flagRequest) {#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-}
```
public static void setFlagForRecipients(MapiMessageItemBase message, String flagRequest)
```


为草稿消息设置标记，以提醒收件人进行跟进。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在将设置标记的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |
| flagRequest | java.lang.String | 指示电子邮件消息收件人请求操作的字符串。 |

### setFlagForRecipients(MapiMessageItemBase message, String flagRequest, Date reminderTime) {#setFlagForRecipients-com.aspose.email.MapiMessageItemBase-java.lang.String-java.util.Date-}
```
public static void setFlagForRecipients(MapiMessageItemBase message, String flagRequest, Date reminderTime)
```


为草稿消息设置标记，以提醒收件人进行跟进。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在将设置标记的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |
| flagRequest | java.lang.String | 指示电子邮件消息收件人请求操作的字符串。 |
| reminderTime | java.util.Date | 指示提醒应发生的日期和时间的日期。 |

### setOptions(MapiMessageItemBase message, FollowUpOptions options) {#setOptions-com.aspose.email.MapiMessageItemBase-com.aspose.email.FollowUpOptions-}
```
public static void setOptions(MapiMessageItemBase message, FollowUpOptions options)
```


为消息设置附加的跟进选项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 在将设置标记的 [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) 中。 |
| options | [FollowUpOptions](../../com.aspose.email/followupoptions) | 表示使用后续标记和提醒选项的 [FollowUpOptions](../../com.aspose.email/followupoptions)。 |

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

