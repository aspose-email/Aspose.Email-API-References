---
title: "GraphKnownFolders"
second_title: "Aspose.Email for Java API 参考"
description: "已知文件夹"
type: docs
weight: 291
url: /zh/java/com.aspose.email/graphknownfolders/
---

**Inheritance:**
java.lang.Object
```
public class GraphKnownFolders
```

已知文件夹
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [GraphKnownFolders()](#GraphKnownFolders--) |  |
## 字段

| 字段 | 描述 |
| --- | --- |
| [Archive](#Archive) | 使用支持该功能的 Outlook 客户端的 One\_Click Archive 功能时，消息发送到的存档文件夹。 |
| [Calendars](#Calendars) | 默认联系人文件夹。 |
| [Clutter](#Clutter) | 使用 Clutter 功能时，低优先级消息会被移动到的杂乱文件夹。 |
| [Conflicts](#Conflicts) | 邮箱中包含冲突项的文件夹。 |
| [ContactFolders](#ContactFolders) | 邮件文件夹根目录 |
| [Contacts](#Contacts) | 默认联系人文件夹。 |
| [ConversationHistory](#ConversationHistory) | Skype 保存即时消息对话的文件夹（如果已配置 Skype 进行此操作）。 |
| [DeletedItems](#DeletedItems) | 项目被删除后移动到的文件夹。 |
| [Drafts](#Drafts) | 包含未发送邮件的文件夹。 |
| [Inbox](#Inbox) | 收件箱文件夹。 |
| [Junkemail](#Junkemail) | 垃圾邮件文件夹。 |
| [LocalFailures](#LocalFailures) | 包含本地客户端上存在但无法上传到服务器的项目的文件夹。 |
| [MailFolders](#MailFolders) | 邮件文件夹根目录 |
| [MsgFolderRoot](#MsgFolderRoot) | “信息存储顶部”文件夹。 |
| [Outbox](#Outbox) | 发件箱文件夹。 |
| [RecoverableItemsDeletions](#RecoverableItemsDeletions) | 包含软删除项目的文件夹：这些项目要么从已删除邮件文件夹中删除，要么在 Outlook 中按 Shift+Delete 删除。 |
| [Scheduled](#Scheduled) | 包含使用 Outlook iOS 版的计划功能安排重新出现在收件箱中的邮件的文件夹。 |
| [SearchFolders](#SearchFolders) | 用户邮箱中定义的所有搜索文件夹的父文件夹。 |
| [SentItems](#SentItems) | 已发送邮件文件夹。 |
| [ServerFailures](#ServerFailures) | 包含服务器上存在但无法同步到本地客户端的项目的文件夹。 |
| [SyncIssues](#SyncIssues) | 包含 Outlook 创建的同步日志的文件夹。 |
| [TodoTasks](#TodoTasks) | 默认联系人文件夹。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### GraphKnownFolders() {#GraphKnownFolders--}
```
public GraphKnownFolders()
```


### Archive {#Archive}
```
public static final String Archive
```


使用支持的 Outlook 客户端的 One\_Click Archive 功能时，邮件发送到的归档文件夹。注意：这与 Exchange Online 的归档邮箱功能不同。

### Calendars {#Calendars}
```
public static final String Calendars
```


默认联系人文件夹。

### Clutter {#Clutter}
```
public static final String Clutter
```


使用 Clutter 功能时，低优先级消息会被移动到的杂乱文件夹。

### Conflicts {#Conflicts}
```
public static final String Conflicts
```


邮箱中包含冲突项的文件夹。

### ContactFolders {#ContactFolders}
```
public static final String ContactFolders
```


邮件文件夹根目录

### Contacts {#Contacts}
```
public static final String Contacts
```


默认联系人文件夹。

### ConversationHistory {#ConversationHistory}
```
public static final String ConversationHistory
```


Skype 保存即时消息对话的文件夹（如果已配置 Skype 进行此操作）。

### DeletedItems {#DeletedItems}
```
public static final String DeletedItems
```


项目被删除后移动到的文件夹。

### Drafts {#Drafts}
```
public static final String Drafts
```


包含未发送邮件的文件夹。

### Inbox {#Inbox}
```
public static final String Inbox
```


收件箱文件夹。

### Junkemail {#Junkemail}
```
public static final String Junkemail
```


垃圾邮件文件夹。

### LocalFailures {#LocalFailures}
```
public static final String LocalFailures
```


包含本地客户端上存在但无法上传到服务器的项目的文件夹。

### MailFolders {#MailFolders}
```
public static final String MailFolders
```


邮件文件夹根目录

### MsgFolderRoot {#MsgFolderRoot}
```
public static final String MsgFolderRoot
```


“信息存储顶部”文件夹。此文件夹是普通邮件客户端（如收件箱）中显示的文件夹的父文件夹。

### Outbox {#Outbox}
```
public static final String Outbox
```


发件箱文件夹。

### RecoverableItemsDeletions {#RecoverableItemsDeletions}
```
public static final String RecoverableItemsDeletions
```


包含软删除项目的文件夹：这些项目要么从已删除邮件文件夹中删除，要么在 Outlook 中按 Shift+Delete 删除。此文件夹在任何 Outlook 邮件客户端中不可见，但最终用户可以通过 Outlook 或 Outlook Web 的“从服务器恢复已删除项目”功能与其交互。

### Scheduled {#Scheduled}
```
public static final String Scheduled
```


包含使用 Outlook iOS 版的计划功能安排重新出现在收件箱中的邮件的文件夹。

### SearchFolders {#SearchFolders}
```
public static final String SearchFolders
```


用户邮箱中定义的所有搜索文件夹的父文件夹。

### SentItems {#SentItems}
```
public static final String SentItems
```


已发送邮件文件夹。

### ServerFailures {#ServerFailures}
```
public static final String ServerFailures
```


包含服务器上存在但无法同步到本地客户端的项目的文件夹。

### SyncIssues {#SyncIssues}
```
public static final String SyncIssues
```


包含 Outlook 创建的同步日志的文件夹。

### TodoTasks {#TodoTasks}
```
public static final String TodoTasks
```


默认联系人文件夹。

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

