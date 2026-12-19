---
title: "ExchangeConversation"
second_title: "Aspose.Email for Java API 参考"
description: "表示单个会话。"
type: docs
weight: 199
url: /zh/java/com.aspose.email/exchangeconversation/
---

**Inheritance:**
java.lang.Object
```
public final class ExchangeConversation
```

表示单个会话。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategories()](#getCategories--) | 获取当前文件夹中会话项的类别列表。 |
| [getClass()](#getClass--) |  |
| [getConversationId()](#getConversationId--) | 获取会话标识符。 |
| [getConversationTopic()](#getConversationTopic--) | 获取会话主题。 |
| [getFlagStatus()](#getFlagStatus--) | 获取当前文件夹中会话项的聚合标志状态。 |
| [getGlobalCategories()](#getGlobalCategories--) | 获取邮箱中所有会话项的类别列表。 |
| [getGlobalFlagStatus()](#getGlobalFlagStatus--) | 获取邮箱中所有会话项的聚合标志状态。 |
| [getGlobalHasAttachments()](#getGlobalHasAttachments--) | 获取一个值，指示邮箱中是否至少有一个会话项有附件。 |
| [getGlobalImportance()](#getGlobalImportance--) | 获取邮箱中所有会话项的聚合重要性。 |
| [getGlobalItemClasses()](#getGlobalItemClasses--) | 获取一个项目类列表，表示邮箱中会话项的所有项目类。 |
| [getGlobalItemIds()](#getGlobalItemIds--) | 获取邮箱中所有会话项的项目标识符集合。 |
| [getGlobalLastDeliveryTime()](#getGlobalLastDeliveryTime--) | 获取在邮箱所有文件夹中此会话最后收到的消息的投递时间。 |
| [getGlobalMessageCount()](#getGlobalMessageCount--) | 获取邮箱中会话项的总数。 |
| [getGlobalSize()](#getGlobalSize--) | 获取会话的大小，该大小是根据邮箱中所有会话项的大小计算得出的。 |
| [getGlobalUniqueRecipients()](#getGlobalUniqueRecipients--) | 获取在邮箱所有文件夹中此会话已接收消息的所有人员列表。 |
| [getGlobalUniqueSenders()](#getGlobalUniqueSenders--) | 获取邮箱中会话项的所有发送者列表。 |
| [getGlobalUniqueUnreadSenders()](#getGlobalUniqueUnreadSenders--) | 获取在邮箱所有文件夹中此会话中当前未读消息的所有发送者列表。 |
| [getGlobalUnreadCount()](#getGlobalUnreadCount--) | 获取邮箱中所有未读会话项的计数。 |
| [getImportance()](#getImportance--) | 获取当前文件夹中所有会话项的聚合重要性。 |
| [getItemClasses()](#getItemClasses--) | 获取一个项目类列表，表示当前文件夹中会话项的所有项目类 |
| [getItemIds()](#getItemIds--) | 获取当前文件夹中所有会话项的项目标识符集合。 |
| [getLastDeliveryTime()](#getLastDeliveryTime--) | 获取当前文件夹中此会话最后收到的消息的投递时间。 |
| [getMessageCount()](#getMessageCount--) | 获取当前文件夹中会话项的总数。 |
| [getSize()](#getSize--) | 获取会话的大小，该大小是根据当前文件夹中所有会话项的大小计算得出的。 |
| [getUniqueRecipients()](#getUniqueRecipients--) | 获取在当前文件夹中此会话已接收消息的所有人员的列表。 |
| [getUniqueSenders()](#getUniqueSenders--) | 获取当前文件夹中会话项的所有发送者的列表。 |
| [getUniqueUnreadSenders()](#getUniqueUnreadSenders--) | 获取在当前文件夹中此会话中当前未读的所有发送消息的人员列表。 |
| [getUnreadCount()](#getUnreadCount--) | 获取当前文件夹中所有未读会话项的计数。 |
| [hasAttachments()](#hasAttachments--) | 获取一个值，指示当前文件夹中是否至少有一个会话项带有附件。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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


获取当前文件夹中会话项的类别列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getConversationId() {#getConversationId--}
```
public final String getConversationId()
```


获取会话标识符。

**Returns:**
java.lang.String
### getConversationTopic() {#getConversationTopic--}
```
public final String getConversationTopic()
```


获取会话主题。

**Returns:**
java.lang.String
### getFlagStatus() {#getFlagStatus--}
```
public final int getFlagStatus()
```


获取当前文件夹中会话项的聚合标志状态。

**Returns:**
int
### getGlobalCategories() {#getGlobalCategories--}
```
public final System.Collections.Specialized.StringCollection getGlobalCategories()
```


获取邮箱中所有会话项的类别列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getGlobalFlagStatus() {#getGlobalFlagStatus--}
```
public final int getGlobalFlagStatus()
```


获取邮箱中所有会话项的聚合标志状态。

**Returns:**
int
### getGlobalHasAttachments() {#getGlobalHasAttachments--}
```
public final boolean getGlobalHasAttachments()
```


获取一个值，指示邮箱中是否至少有一个会话项有附件。

**Returns:**
boolean
### getGlobalImportance() {#getGlobalImportance--}
```
public final int getGlobalImportance()
```


获取邮箱中所有会话项的聚合重要性。

**Returns:**
int
### getGlobalItemClasses() {#getGlobalItemClasses--}
```
public final System.Collections.Specialized.StringCollection getGlobalItemClasses()
```


获取一个项目类列表，表示邮箱中会话项的所有项目类。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getGlobalItemIds() {#getGlobalItemIds--}
```
public final System.Collections.Specialized.StringCollection getGlobalItemIds()
```


获取邮箱中所有会话项的项目标识符集合。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getGlobalLastDeliveryTime() {#getGlobalLastDeliveryTime--}
```
public final Date getGlobalLastDeliveryTime()
```


获取在邮箱所有文件夹中此会话最后收到的消息的投递时间。

**Returns:**
java.util.Date
### getGlobalMessageCount() {#getGlobalMessageCount--}
```
public final int getGlobalMessageCount()
```


获取邮箱中会话项的总数。

**Returns:**
int
### getGlobalSize() {#getGlobalSize--}
```
public final int getGlobalSize()
```


获取会话的大小，该大小是根据邮箱中所有会话项的大小计算得出的。

**Returns:**
int
### getGlobalUniqueRecipients() {#getGlobalUniqueRecipients--}
```
public final System.Collections.Specialized.StringCollection getGlobalUniqueRecipients()
```


获取在邮箱所有文件夹中此会话已接收消息的所有人员列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getGlobalUniqueSenders() {#getGlobalUniqueSenders--}
```
public final System.Collections.Specialized.StringCollection getGlobalUniqueSenders()
```


获取邮箱中会话项的所有发送者列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getGlobalUniqueUnreadSenders() {#getGlobalUniqueUnreadSenders--}
```
public final System.Collections.Specialized.StringCollection getGlobalUniqueUnreadSenders()
```


获取在邮箱所有文件夹中此会话中当前未读消息的所有发送者列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getGlobalUnreadCount() {#getGlobalUnreadCount--}
```
public final int getGlobalUnreadCount()
```


获取邮箱中所有未读会话项的计数。

**Returns:**
int
### getImportance() {#getImportance--}
```
public final int getImportance()
```


获取当前文件夹中所有会话项的聚合重要性。

**Returns:**
int
### getItemClasses() {#getItemClasses--}
```
public final System.Collections.Specialized.StringCollection getItemClasses()
```


获取一个项目类列表，表示当前文件夹中会话项的所有项目类

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getItemIds() {#getItemIds--}
```
public final System.Collections.Specialized.StringCollection getItemIds()
```


获取当前文件夹中所有会话项的项目标识符集合。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getLastDeliveryTime() {#getLastDeliveryTime--}
```
public final Date getLastDeliveryTime()
```


获取当前文件夹中此会话最后收到的消息的投递时间。

**Returns:**
java.util.Date
### getMessageCount() {#getMessageCount--}
```
public final int getMessageCount()
```


获取当前文件夹中会话项的总数。

**Returns:**
int
### getSize() {#getSize--}
```
public final int getSize()
```


获取会话的大小，该大小是根据当前文件夹中所有会话项的大小计算得出的。

**Returns:**
int
### getUniqueRecipients() {#getUniqueRecipients--}
```
public final System.Collections.Specialized.StringCollection getUniqueRecipients()
```


获取在当前文件夹中此会话已接收消息的所有人员的列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getUniqueSenders() {#getUniqueSenders--}
```
public final System.Collections.Specialized.StringCollection getUniqueSenders()
```


获取当前文件夹中会话项的所有发送者的列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getUniqueUnreadSenders() {#getUniqueUnreadSenders--}
```
public final System.Collections.Specialized.StringCollection getUniqueUnreadSenders()
```


获取在当前文件夹中此会话中当前未读的所有发送消息的人员列表。

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getUnreadCount() {#getUnreadCount--}
```
public final int getUnreadCount()
```


获取当前文件夹中所有未读会话项的计数。

**Returns:**
int
### hasAttachments() {#hasAttachments--}
```
public final boolean hasAttachments()
```


获取一个值，指示当前文件夹中是否至少有一个会话项带有附件。

**Returns:**
boolean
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

