---
title: "ImapFolderInfo"
second_title: "Aspose.Email for Java API 参考"
description: "表示一个 IMAP 文件夹。"
type: docs
weight: 325
url: /zh/java/com.aspose.email/imapfolderinfo/
---

**Inheritance:**
java.lang.Object
```
public final class ImapFolderInfo
```

表示一个 IMAP 文件夹。
## 字段

| 字段 | 描述 |
| --- | --- |
| [IN_BOX](#IN-BOX) | 获取收件箱名称。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFolderType()](#getFolderType--) | 获取文件夹用途信息（如果它被用作特殊文件夹）。 |
| [getHighestModSequence()](#getHighestModSequence--) | 获取邮箱中所有邮件的值。 |
| [getMarked()](#getMarked--) | 获取一个值，指示此文件夹是否被标记。 |
| [getName()](#getName--) | 获取文件夹的名称。 |
| [getNewMessageCount()](#getNewMessageCount--) | 获取新邮件的数量。 |
| [getNoInferiors()](#getNoInferiors--) | 获取一个值，指示此文件夹是否可以有子级。 |
| [getNoModSeq()](#getNoModSeq--) | 获取一个值，指示邮箱是否支持 mod-sequences。 |
| [getNonExistent()](#getNonExistent--) | 获取一个值，指示文件夹名称是否指向已存在的文件夹。 |
| [getReadOnly()](#getReadOnly--) | 获取一个值，指示该文件夹是否为只读。 |
| [getRecentMessageCount()](#getRecentMessageCount--) | 获取最近到达的消息数量。 |
| [getRemote()](#getRemote--) | 获取一个值，指示该文件夹是远程邮箱。 |
| [getSelectable()](#getSelectable--) | 获取一个值，指示是否可以选择此文件夹。 |
| [getSubscribed()](#getSubscribed--) | 获取一个值，指示文件夹名称是否已订阅。 |
| [getTotalMessageCount()](#getTotalMessageCount--) | 获取文件夹中的消息数量。 |
| [getUIDNext()](#getUIDNext--) | 获取邮箱的有效性 ID。 |
| [getUidNotSticky()](#getUidNotSticky--) | 获取一个值，指示邮件存储是否不支持持久化 UID。此属性仅在服务器支持 UIDPLUS 扩展时有效。 |
| [getValidityId()](#getValidityId--) | 获取邮箱的有效性 ID。 |
| [hasChildren()](#hasChildren--) | 获取一个值，指示文件夹是否包含子文件夹。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | 返回表示当前对象的字符串。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### IN_BOX {#IN-BOX}
```
public static final String IN_BOX
```


获取收件箱名称。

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFolderType() {#getFolderType--}
```
public final int getFolderType()
```


获取文件夹用途信息（如果它被用作特殊文件夹）。此选项仅在服务器支持 IMAP LIST: Special-Use Mailboxes (rfc6154) 时可用。更多信息请参见: http://tools.ietf.org/html/rfc6154

**Returns:**
int
### getHighestModSequence() {#getHighestModSequence--}
```
public final long getHighestModSequence()
```


获取邮箱中所有消息的值。更多信息请参见: https://tools.ietf.org/html/rfc7162

**Returns:**
long
### getMarked() {#getMarked--}
```
public final boolean getMarked()
```


获取一个值，指示此文件夹是否被标记。

**Returns:**
boolean
### getName() {#getName--}
```
public final String getName()
```


获取文件夹的名称。

**Returns:**
java.lang.String
### getNewMessageCount() {#getNewMessageCount--}
```
public final int getNewMessageCount()
```


获取新邮件的数量。

**Returns:**
int
### getNoInferiors() {#getNoInferiors--}
```
public final boolean getNoInferiors()
```


获取一个值，指示此文件夹是否可以有子级。如果为 True，则当前没有子级，并且将来也无法创建子级。

**Returns:**
boolean
### getNoModSeq() {#getNoModSeq--}
```
public final boolean getNoModSeq()
```


获取一个值，指示邮箱是否支持 mod-sequences。此属性仅在服务器支持 CONDSTORE 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4551\#section-3.1.2

**Returns:**
boolean
### getNonExistent() {#getNonExistent--}
```
public final boolean getNonExistent()
```


获取一个值，指示文件夹名称是否指向已存在的文件夹。更多信息请参见: http://tools.ietf.org/html/rfc5258

**Returns:**
boolean
### getReadOnly() {#getReadOnly--}
```
public final boolean getReadOnly()
```


获取一个值，指示该文件夹是否为只读。

**Returns:**
boolean
### getRecentMessageCount() {#getRecentMessageCount--}
```
public final int getRecentMessageCount()
```


获取最近到达的消息数量。

**Returns:**
int
### getRemote() {#getRemote--}
```
public final boolean getRemote()
```


获取一个值，指示该文件夹是远程邮箱。此选项仅在服务器支持 IMAP4 LIST Command Extensions (rfc5258) 时可用。更多信息请参见: http://tools.ietf.org/html/rfc5258

**Returns:**
boolean
### getSelectable() {#getSelectable--}
```
public final boolean getSelectable()
```


获取一个值，指示是否可以选择此文件夹。

**Returns:**
boolean
### getSubscribed() {#getSubscribed--}
```
public final boolean getSubscribed()
```


获取一个值，指示文件夹名称是否已订阅。更多信息请参见: http://tools.ietf.org/html/rfc5258

**Returns:**
boolean
### getTotalMessageCount() {#getTotalMessageCount--}
```
public final int getTotalMessageCount()
```


获取文件夹中的消息数量。

**Returns:**
int
### getUIDNext() {#getUIDNext--}
```
public final long getUIDNext()
```


获取邮箱的有效性 ID。

**Returns:**
long
### getUidNotSticky() {#getUidNotSticky--}
```
public final boolean getUidNotSticky()
```


获取一个值，指示邮件存储是否不支持持久化 UID。此属性仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:**
boolean
### getValidityId() {#getValidityId--}
```
public final long getValidityId()
```


获取邮箱的有效性 ID。

**Returns:**
long
### hasChildren() {#hasChildren--}
```
public final boolean hasChildren()
```


获取一个值，指示文件夹是否包含子文件夹。此选项仅在服务器支持 IMAP4 LIST Command Extensions (rfc5258) 时可用。更多信息请参见: http://tools.ietf.org/html/rfc5258 如果值为 true，则表示该文件夹拥有对当前已认证用户可访问的子文件夹，否则为 false。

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


返回表示当前对象的字符串。

**Returns:**
java.lang.String - 表示当前对象的字符串。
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

