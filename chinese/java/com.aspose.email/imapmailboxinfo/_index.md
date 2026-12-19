---
title: "ImapMailboxInfo"
second_title: "Aspose.Email for Java API 参考"
description: "包含一组特殊用途的邮箱"
type: docs
weight: 331
url: /zh/java/com.aspose.email/imapmailboxinfo/
---

**Inheritance:**
java.lang.Object
```
public class ImapMailboxInfo
```

包含一组特殊用途的邮箱
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAllMessages()](#getAllMessages--) | 获取的邮箱呈现用户消息存储中的所有邮件。 |
| [getArchivedMessages()](#getArchivedMessages--) | 获取的邮箱用于归档邮件。 |
| [getClass()](#getClass--) |  |
| [getDraftMessages()](#getDraftMessages--) | 获取的邮箱通常用于保存草稿邮件，即正在撰写但尚未发送的邮件。 |
| [getFlaggedMessages()](#getFlaggedMessages--) | 获取的邮箱呈现所有以某种方式标记为\"重要\"的邮件。 |
| [getImportant()](#getImportant--) | 获取邮箱用于保存已标记为重要的消息。 |
| [getInbox()](#getInbox--) | 获取邮箱用于保存接收的消息。 |
| [getJunkMessages()](#getJunkMessages--) | 获取邮箱用于保存被视为垃圾邮件的消息。 |
| [getSentMessages()](#getSentMessages--) | 获取邮箱用于保存已发送消息的副本。 |
| [getTrash()](#getTrash--) | 获取邮箱用于保存已删除或标记为删除的消息。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toArray()](#toArray--) | 获取已存在的常用文件夹数组。 |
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
### getAllMessages() {#getAllMessages--}
```
public final ImapFolderInfo getAllMessages()
```


获取邮箱展示用户消息存储中的所有消息。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getArchivedMessages() {#getArchivedMessages--}
```
public final ImapFolderInfo getArchivedMessages()
```


获取邮箱用于归档消息。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDraftMessages() {#getDraftMessages--}
```
public final ImapFolderInfo getDraftMessages()
```


获取邮箱用于保存草稿消息，通常是正在撰写但尚未发送的消息。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getFlaggedMessages() {#getFlaggedMessages--}
```
public final ImapFolderInfo getFlaggedMessages()
```


获取邮箱展示所有以某种方式标记为“重要”的消息。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getImportant() {#getImportant--}
```
public final ImapFolderInfo getImportant()
```


获取邮箱用于保存已标记为重要的消息。请注意，如果服务器不支持 rfc8457 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getInbox() {#getInbox--}
```
public final ImapFolderInfo getInbox()
```


获取邮箱用于保存接收的消息。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getJunkMessages() {#getJunkMessages--}
```
public final ImapFolderInfo getJunkMessages()
```


获取邮箱用于保存被视为垃圾邮件的消息。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getSentMessages() {#getSentMessages--}
```
public final ImapFolderInfo getSentMessages()
```


获取邮箱用于保存已发送消息的副本。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
### getTrash() {#getTrash--}
```
public final ImapFolderInfo getTrash()
```


获取邮箱用于保存已删除或标记为删除的消息。请注意，如果服务器不支持 rfc6154 或文件夹尚未创建，此值可能为 null。

**Returns:**
[ImapFolderInfo](../../com.aspose.email/imapfolderinfo)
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




### toArray() {#toArray--}
```
public final ImapFolderInfo[] toArray()
```


获取已存在的常用文件夹数组。如果常用文件夹为 null，则不会包含在数组中。

**Returns:**
com.aspose.email.ImapFolderInfo[] - [ImapFolderInfo](../../com.aspose.email/imapfolderinfo) 对象数组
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

