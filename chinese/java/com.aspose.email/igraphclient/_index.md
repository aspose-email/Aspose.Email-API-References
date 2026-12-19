---
title: "IGraphClient"
second_title: "Aspose.Email for Java API 参考"
description: "表示 Exchange REST 客户端的接口。"
type: docs
weight: 781
url: /zh/java/com.aspose.email/igraphclient/
---

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable
```
public interface IGraphClient extends System.IDisposable
```

表示 Exchange REST 客户端的接口。
## 方法

| 方法 | 描述 |
| --- | --- |
| [copyFolder(String newParentId, String itemId)](#copyFolder-java.lang.String-java.lang.String-) | 复制一个 mailfolder 及其内容到另一个 mailfolder。 |
| [copyMessage(String newParentId, String itemId)](#copyMessage-java.lang.String-java.lang.String-) | 复制一条 Message 到另一个 mailfolder。 |
| [copyNotebook(String itemId, String groupId, String renameAs)](#copyNotebook-java.lang.String-java.lang.String-java.lang.String-) | 将笔记本复制到目标 Documents 库中的 Notebooks 文件夹。 |
| [createAttachment(String parentId, MapiAttachment attachment)](#createAttachment-java.lang.String-com.aspose.email.MapiAttachment-) | 为指定项目创建新附件 |
| [createCalendar(String name)](#createCalendar-java.lang.String-) | 创建新日历。 |
| [createCalendarItem(String calId, MapiCalendar mapiCalendar)](#createCalendarItem-java.lang.String-com.aspose.email.MapiCalendar-) | 在指定的日历中创建 MapiCalendar |
| [createCategory(String displayName, int preset)](#createCategory-java.lang.String-int-) | 在用户的主类别列表中创建一个 [OutlookCategory](../../com.aspose.email/outlookcategory) 对象。 |
| [createContact(String folderId, MapiContact contact)](#createContact-java.lang.String-com.aspose.email.MapiContact-) | 在指定文件夹中创建联系人 |
| [createFolder(String folderName)](#createFolder-java.lang.String-) | 创建新文件夹。 |
| [createFolder(String parentFolderId, String folderName)](#createFolder-java.lang.String-java.lang.String-) | 创建新文件夹。 |
| [createMessage(String folderId, MailMessage message)](#createMessage-java.lang.String-com.aspose.email.MailMessage-) | 在指定文件夹中创建消息 |
| [createMessage(String folderId, MapiMessage message)](#createMessage-java.lang.String-com.aspose.email.MapiMessage-) | 在指定文件夹中创建消息 |
| [createNotebook(GraphNotebook notebook)](#createNotebook-com.aspose.email.GraphNotebook-) | 创建一个新的 OneNote 笔记本。 |
| [createOrUpdateOverride(ClassificationOverride classificationOverride)](#createOrUpdateOverride-com.aspose.email.ClassificationOverride-) | 为通过 SMTP 地址标识的发件人创建覆盖。 |
| [createOrUpdateOverride(MailAddress sender, int classifyAs)](#createOrUpdateOverride-com.aspose.email.MailAddress-int-) | 为通过 SMTP 地址标识的发件人创建覆盖。 |
| [createRule(InboxRule rule)](#createRule-com.aspose.email.InboxRule-) | 通过指定一组条件和操作来创建消息规则。 |
| [createTask(MapiTask task, String taskListUri)](#createTask-com.aspose.email.MapiTask-java.lang.String-) | 在指定文件夹中创建任务 |
| [createTaskList(GraphTaskListInfo taskList)](#createTaskList-com.aspose.email.GraphTaskListInfo-) | 创建新 TaskList。 |
| [delete(String id)](#delete-java.lang.String-) | 删除对象。 |
| [deleteAttachment(String id)](#deleteAttachment-java.lang.String-) | 删除附件 |
| [deleteTaskList(String id)](#deleteTaskList-java.lang.String-) | 删除 TaskList。 |
| [fetchAttachment(String id)](#fetchAttachment-java.lang.String-) | 获取指定 id 的附件 |
| [fetchCalendarItem(String id)](#fetchCalendarItem-java.lang.String-) | 获取指定 id 的 MapiCalendar |
| [fetchCategory(String itemId)](#fetchCategory-java.lang.String-) | 获取指定 outlookCategory 对象的属性和关系。 |
| [fetchContact(String id)](#fetchContact-java.lang.String-) | 获取指定 ID 的 MapiContact |
| [fetchMessage(String id)](#fetchMessage-java.lang.String-) | 获取指定 ID 的消息 |
| [fetchNotebook(String itemId)](#fetchNotebook-java.lang.String-) | 检索 notebook 对象的属性和关系。 |
| [fetchRule(String itemId)](#fetchRule-java.lang.String-) | 获取 message rule 对象的属性和关系。 |
| [fetchTask(String id)](#fetchTask-java.lang.String-) | 获取指定 ID 的 MapiTask |
| [getEndpoint()](#getEndpoint--) | 获取或设置 Endpoint URL。 |
| [getFolder(String id)](#getFolder-java.lang.String-) | 通过 ID 获取文件夹。 |
| [getMultipleServicesTokenProvider()](#getMultipleServicesTokenProvider--) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [getOneNoteOperationStatus(String operationId)](#getOneNoteOperationStatus-java.lang.String-) | 获取长期运行的 OneNote 操作的状态。 |
| [getResource()](#getResource--) | 获取或设置资源类型。 |
| [getResourceId()](#getResourceId--) | 获取或设置资源标识。 |
| [getTaskList(String id)](#getTaskList-java.lang.String-) | 通过 ID 获取 TaskList。 |
| [getTenantId()](#getTenantId--) | 获取或设置租户标识符 |
| [getTimeout()](#getTimeout--) | 获取或设置在操作超时前等待的毫秒数. |
| [getTokenProvider()](#getTokenProvider--) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [listAttachments(String id)](#listAttachments-java.lang.String-) | 列出父消息中的附件。 |
| [listCalendarItems(String id)](#listCalendarItems-java.lang.String-) | 从日历中列出 MapiCalendar。 |
| [listCalendars()](#listCalendars--) | 列出 CalendarInfo 项目。 |
| [listCategories()](#listCategories--) | 获取为用户定义的所有类别。 |
| [listCategoriesInternal()](#listCategoriesInternal--) |  |
| [listContactFolders()](#listContactFolders--) | 获取根联系人文件夹下的子文件夹集合。 |
| [listContacts(String id)](#listContacts-java.lang.String-) | 从父文件夹列出 MapiContact。 |
| [listFolders()](#listFolders--) | 从根文件夹列出文件夹。 |
| [listFolders(String id)](#listFolders-java.lang.String-) | 从父文件夹列出在普通邮件客户端（如收件箱）中显示的文件夹。 |
| [listMessages(String id)](#listMessages-java.lang.String-) | 从父文件夹列出 GraphMessageInfo。 |
| [listMessages(String id, PageInfo page, MailQuery query)](#listMessages-java.lang.String-com.aspose.email.PageInfo-com.aspose.email.MailQuery-) | 从父文件夹列出 GraphMessageInfo。 |
| [listNotebooks()](#listNotebooks--) | 检索 notebook 对象列表。 |
| [listOverrides()](#listOverrides--) | 获取用户设置的覆盖规则，以始终以特定方式对来自特定发件人的消息进行分类。 |
| [listOverridesInternal()](#listOverridesInternal--) |  |
| [listRules()](#listRules--) | 获取为用户收件箱定义的所有 messageRule 对象。 |
| [listRulesInternal()](#listRulesInternal--) |  |
| [listTaskLists()](#listTaskLists--) | 列出 TaskList 项目。 |
| [listTasks(String id)](#listTasks-java.lang.String-) | 从父 TaskList 列出 MapiTask。 |
| [moveFolder(String newParentId, String itemId)](#moveFolder-java.lang.String-java.lang.String-) | 将邮件文件夹及其内容移动到另一个邮件文件夹。 |
| [moveMessage(String newParentId, String itemId)](#moveMessage-java.lang.String-java.lang.String-) | 将消息移动到另一个邮件文件夹。 |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | 使用 MIME 格式发送电子邮件 |
| [send(MapiMessage message)](#send-com.aspose.email.MapiMessage-) | 发送电子邮件 |
| [send(MapiMessage message, boolean saveToSentItems)](#send-com.aspose.email.MapiMessage-boolean-) | 发送电子邮件 |
| [send(String itemId)](#send-java.lang.String-) | 在草稿文件夹中发送消息。 |
| [sendAsMime(MapiMessage message)](#sendAsMime-com.aspose.email.MapiMessage-) | 使用 MIME 格式发送电子邮件 |
| [setEndpoint(String value)](#setEndpoint-java.lang.String-) | 获取或设置 Endpoint URL。 |
| [setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)](#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [setRead(String itemId)](#setRead-java.lang.String-) | 将消息标记为已读。 |
| [setResource(int value)](#setResource-int-) | 获取或设置资源类型。 |
| [setResourceId(String value)](#setResourceId-java.lang.String-) | 获取或设置资源标识。 |
| [setTenantId(String value)](#setTenantId-java.lang.String-) | 获取或设置租户标识符 |
| [setTimeout(int value)](#setTimeout-int-) | 获取或设置在操作超时前等待的毫秒数. |
| [setTokenProvider(ITokenProvider value)](#setTokenProvider-com.aspose.email.ITokenProvider-) | 获取或设置一个对象，用于检索 OAuth 访问令牌。 |
| [updateCalendarItem(MapiCalendar mapiCalendar)](#updateCalendarItem-com.aspose.email.MapiCalendar-) | 更新 MapiCalendar |
| [updateCalendarItem(MapiCalendar mapiCalendar, UpdateSettings updateSettings)](#updateCalendarItem-com.aspose.email.MapiCalendar-com.aspose.email.UpdateSettings-) | 更新约会 |
| [updateCategory(OutlookCategory category)](#updateCategory-com.aspose.email.OutlookCategory-) | 更新指定类别的预设颜色常量 |
| [updateContact(MapiContact contact)](#updateContact-com.aspose.email.MapiContact-) | 更新联系人 |
| [updateFolder(GraphFolderInfo folderInfo)](#updateFolder-com.aspose.email.GraphFolderInfo-) | 更新文件夹。 |
| [updateMessage(MailMessage message)](#updateMessage-com.aspose.email.MailMessage-) | 更新消息 |
| [updateMessage(MailMessage message, UpdateSettings updateSettings)](#updateMessage-com.aspose.email.MailMessage-com.aspose.email.UpdateSettings-) | 更新消息 |
| [updateMessage(MapiMessage message)](#updateMessage-com.aspose.email.MapiMessage-) | 更新消息 |
| [updateMessage(MapiMessage message, UpdateSettings updateSettings)](#updateMessage-com.aspose.email.MapiMessage-com.aspose.email.UpdateSettings-) | 更新消息 |
| [updateOverride(ClassificationOverride classificationOverride)](#updateOverride-com.aspose.email.ClassificationOverride-) | 按指定方式更改覆盖的 classifyAs 字段。 |
| [updateRule(InboxRule rule)](#updateRule-com.aspose.email.InboxRule-) | 更改 messageRule 对象的可写属性并保存更改。 |
| [updateTask(MapiTask task)](#updateTask-com.aspose.email.MapiTask-) | 更新任务 |
| [updateTask(MapiTask task, UpdateSettings updateSettings)](#updateTask-com.aspose.email.MapiTask-com.aspose.email.UpdateSettings-) | 更新任务 |
| [updateTaskList(GraphTaskListInfo taskList)](#updateTaskList-com.aspose.email.GraphTaskListInfo-) | 更新 TaskList。 |
### copyFolder(String newParentId, String itemId) {#copyFolder-java.lang.String-java.lang.String-}
```
public abstract GraphFolderInfo copyFolder(String newParentId, String itemId)
```


复制一个 mailfolder 及其内容到另一个 mailfolder。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newParentId | java.lang.String | 新父文件夹 ID |
| itemId | java.lang.String | 要复制的项目 ID |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Copied folder
### copyMessage(String newParentId, String itemId) {#copyMessage-java.lang.String-java.lang.String-}
```
public abstract MapiMessage copyMessage(String newParentId, String itemId)
```


复制一条 Message 到另一个 mailfolder。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newParentId | java.lang.String | 新父文件夹 ID |
| itemId | java.lang.String | 要复制的项目 ID |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Copied message
### copyNotebook(String itemId, String groupId, String renameAs) {#copyNotebook-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract String copyNotebook(String itemId, String groupId, String renameAs)
```


将笔记本复制到目标 Documents 库中的 Notebooks 文件夹。如果文件夹不存在，则会创建该文件夹。对于 Copy 操作，您需要遵循异步调用模式：首先调用 Copy 操作，然后轮询 operation endpoint 以获取结果。权限 调用此 API 需要以下权限之一。委派（工作或学校账户） Notes.Create、Notes.ReadWrite、Notes.ReadWrite.All 委派（个人 Microsoft 账户） Notes.Create、Notes.ReadWrite 应用程序 Notes.ReadWrite.All

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 要复制的项目 ID |
| groupId | java.lang.String | 要复制到的组的 ID。仅在复制到 Office 365 组时使用。 |
| renameAs | java.lang.String | 复制的名称。默认使用现有项目的名称。 |

**Returns:**
java.lang.String - 如果成功，此方法返回一个 Operation-Location 字符串。您可以使用此值获取操作的状态。
### createAttachment(String parentId, MapiAttachment attachment) {#createAttachment-java.lang.String-com.aspose.email.MapiAttachment-}
```
public abstract MapiAttachment createAttachment(String parentId, MapiAttachment attachment)
```


为指定项目创建新附件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentId | java.lang.String | 项目 ID |
| attachment | [MapiAttachment](../../com.aspose.email/mapiattachment) | 要创建的附件 |

**Returns:**
[MapiAttachment](../../com.aspose.email/mapiattachment) - Returns created attachment
### createCalendar(String name) {#createCalendar-java.lang.String-}
```
public abstract GraphCalendarInfo createCalendar(String name)
```


创建新日历。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 新日历名称 |

**Returns:**
[GraphCalendarInfo](../../com.aspose.email/graphcalendarinfo) - Returns CalendarInfo [GraphCalendarInfo](../../com.aspose.email/graphcalendarinfo)
### createCalendarItem(String calId, MapiCalendar mapiCalendar) {#createCalendarItem-java.lang.String-com.aspose.email.MapiCalendar-}
```
public abstract MapiCalendar createCalendarItem(String calId, MapiCalendar mapiCalendar)
```


在指定的日历中创建 MapiCalendar

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calId | java.lang.String | 日历 ID |
| mapiCalendar | [MapiCalendar](../../com.aspose.email/mapicalendar) | 要创建的 MapiCalendar |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Created MapiCalendar
### createCategory(String displayName, int preset) {#createCategory-java.lang.String-int-}
```
public abstract OutlookCategory createCategory(String displayName, int preset)
```


在用户的主类别列表中创建一个 [OutlookCategory](../../com.aspose.email/outlookcategory) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| displayName | java.lang.String | 唯一名称，用于标识用户邮箱中的类别。 |
| 预设 | int | 预设颜色常量，用于描述类别，并映射到 25 种预定义颜色之一 |

**Returns:**
[OutlookCategory](../../com.aspose.email/outlookcategory) - Category by which a user can group Outlook items such as messages and events
### createContact(String folderId, MapiContact contact) {#createContact-java.lang.String-com.aspose.email.MapiContact-}
```
public abstract MapiContact createContact(String folderId, MapiContact contact)
```


在指定文件夹中创建联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | java.lang.String | 父文件夹 ID |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | 要创建的 MapiContact |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - Created contact
### createFolder(String folderName) {#createFolder-java.lang.String-}
```
public abstract GraphFolderInfo createFolder(String folderName)
```


创建新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderName | java.lang.String | 文件夹名称 |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns created folder
### createFolder(String parentFolderId, String folderName) {#createFolder-java.lang.String-java.lang.String-}
```
public abstract GraphFolderInfo createFolder(String parentFolderId, String folderName)
```


创建新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderId | java.lang.String | 父文件夹 ID |
| folderName | java.lang.String | 文件夹名称 |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns folder for specified id
### createMessage(String folderId, MailMessage message) {#createMessage-java.lang.String-com.aspose.email.MailMessage-}
```
public abstract MailMessage createMessage(String folderId, MailMessage message)
```


在指定文件夹中创建消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | java.lang.String | 父文件夹 ID |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要创建的 Mime 消息 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Created message
### createMessage(String folderId, MapiMessage message) {#createMessage-java.lang.String-com.aspose.email.MapiMessage-}
```
public abstract MapiMessage createMessage(String folderId, MapiMessage message)
```


在指定文件夹中创建消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | java.lang.String | 父文件夹 ID |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | 要创建的 Mapi 消息 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Created message
### createNotebook(GraphNotebook notebook) {#createNotebook-com.aspose.email.GraphNotebook-}
```
public abstract GraphNotebook createNotebook(GraphNotebook notebook)
```


创建一个新的 OneNote 笔记本。权限 调用此 API 需要以下权限之一。委派（工作或学校账户） Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All 委派（个人 Microsoft 账户） Notes.Create, Notes.ReadWrite 应用程序 Notes.ReadWrite.All

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| notebook | [GraphNotebook](../../com.aspose.email/graphnotebook) | 要创建的笔记本 |

**Returns:**
[GraphNotebook](../../com.aspose.email/graphnotebook) - Created notebook
### createOrUpdateOverride(ClassificationOverride classificationOverride) {#createOrUpdateOverride-com.aspose.email.ClassificationOverride-}
```
public abstract ClassificationOverride createOrUpdateOverride(ClassificationOverride classificationOverride)
```


为通过 SMTP 地址标识的发件人创建覆盖规则。来自该 SMTP 地址的后续邮件将始终按照覆盖规则中指定的方式进行分类。注意：- 如果已存在具有相同 SMTP 地址的覆盖规则，则该覆盖规则的 classifyAs 和 name 字段将使用提供的值进行更新。- 对于邮箱，支持的覆盖规则最大数量为 1000，基于唯一的发件人 SMTP 地址。权限：委派（工作或学校账户） Mail.ReadWrite 委派（个人 Microsoft 账户） Mail.ReadWrite 应用程序 Mail.ReadWrite

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| classificationOverride | [ClassificationOverride](../../com.aspose.email/classificationoverride) |  |

**Returns:**
[ClassificationOverride](../../com.aspose.email/classificationoverride) - 
### createOrUpdateOverride(MailAddress sender, int classifyAs) {#createOrUpdateOverride-com.aspose.email.MailAddress-int-}
```
public abstract ClassificationOverride createOrUpdateOverride(MailAddress sender, int classifyAs)
```


为通过 SMTP 地址标识的发件人创建覆盖规则。来自该 SMTP 地址的后续邮件将始终按照覆盖规则中指定的方式进行分类。注意：- 如果已存在具有相同 SMTP 地址的覆盖规则，则该覆盖规则的 classifyAs 和 name 字段将使用提供的值进行更新。- 对于邮箱，支持的覆盖规则最大数量为 1000，基于唯一的发件人 SMTP 地址。权限：委派（工作或学校账户） Mail.ReadWrite 委派（个人 Microsoft 账户） Mail.ReadWrite 应用程序 Mail.ReadWrite

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sender | [MailAddress](../../com.aspose.email/mailaddress) | 为其创建覆盖规则的发件人的电子邮件地址信息。 |
| classifyAs | int | 指定特定发件人收到的邮件应始终被分类为何种方式的值。 |

**Returns:**
[ClassificationOverride](../../com.aspose.email/classificationoverride) - 
### createRule(InboxRule rule) {#createRule-com.aspose.email.InboxRule-}
```
public abstract InboxRule createRule(InboxRule rule)
```


通过指定一组条件和操作来创建邮件规则。如果用户收件箱中的来信符合指定条件，Outlook 将执行这些操作。权限：调用此 API 需要以下权限之一。要了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.ReadWrite 委派（个人 Microsoft 账户） MailboxSettings.ReadWrite 应用程序 MailboxSettings.ReadWrite

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | 要在收件箱中创建的规则 |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - Created rule
### createTask(MapiTask task, String taskListUri) {#createTask-com.aspose.email.MapiTask-java.lang.String-}
```
public abstract MapiTask createTask(MapiTask task, String taskListUri)
```


在指定文件夹中创建任务

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | 要创建的 MapiTask |
| taskListUri | java.lang.String | 父任务列表 URI |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Created MapiTask
### createTaskList(GraphTaskListInfo taskList) {#createTaskList-com.aspose.email.GraphTaskListInfo-}
```
public abstract GraphTaskListInfo createTaskList(GraphTaskListInfo taskList)
```


创建新 TaskList。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskList | [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) | 新任务列表 [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) |

**Returns:**
[GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) - Returns created TaskListInfo
### delete(String id) {#delete-java.lang.String-}
```
public abstract void delete(String id)
```


删除对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 要删除的对象 ID |

### deleteAttachment(String id) {#deleteAttachment-java.lang.String-}
```
public abstract void deleteAttachment(String id)
```


删除附件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 要删除的附件 ID |

### deleteTaskList(String id) {#deleteTaskList-java.lang.String-}
```
public abstract void deleteTaskList(String id)
```


删除 TaskList。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 要删除的任务列表 ID |

### fetchAttachment(String id) {#fetchAttachment-java.lang.String-}
```
public abstract MapiAttachment fetchAttachment(String id)
```


获取指定 id 的附件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 附件 ID |

**Returns:**
[MapiAttachment](../../com.aspose.email/mapiattachment) - Returns attachment
### fetchCalendarItem(String id) {#fetchCalendarItem-java.lang.String-}
```
public abstract MapiCalendar fetchCalendarItem(String id)
```


获取指定 id 的 MapiCalendar

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | MapiCalendar ID |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Returns MapiCalendar
### fetchCategory(String itemId) {#fetchCategory-java.lang.String-}
```
public abstract OutlookCategory fetchCategory(String itemId)
```


获取指定 outlookCategory 对象的属性和关系。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 要获取的项目 ID |

**Returns:**
[OutlookCategory](../../com.aspose.email/outlookcategory) - Category specified by id
### fetchContact(String id) {#fetchContact-java.lang.String-}
```
public abstract MapiContact fetchContact(String id)
```


获取指定 ID 的 MapiContact

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 联系人 ID |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - Returns MapiContact
### fetchMessage(String id) {#fetchMessage-java.lang.String-}
```
public abstract MapiMessage fetchMessage(String id)
```


获取指定 ID 的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 要获取的消息 ID |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Mapi message
### fetchNotebook(String itemId) {#fetchNotebook-java.lang.String-}
```
public abstract GraphNotebook fetchNotebook(String itemId)
```


检索笔记本对象的属性和关系。权限 调用此 API 需要以下权限之一。委托（工作或学校账户） Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All 委托（个人 Microsoft 账户） Notes.Create, Notes.Read, Notes.ReadWrite 应用程序 Notes.Read.All, Notes.ReadWrite.All

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 项目 ID |

**Returns:**
[GraphNotebook](../../com.aspose.email/graphnotebook) - Notebook object
### fetchRule(String itemId) {#fetchRule-java.lang.String-}
```
public abstract InboxRule fetchRule(String itemId)
```


获取消息规则对象的属性和关系。权限 调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅权限。委托（工作或学校账户） MailboxSettings.Read 委托（个人 Microsoft 账户） MailboxSettings.Read 应用程序 MailboxSettings.Read

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 项目 ID |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - Inbox rule
### fetchTask(String id) {#fetchTask-java.lang.String-}
```
public abstract MapiTask fetchTask(String id)
```


获取指定 ID 的 MapiTask

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | MapiTask ID |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Returns MapiTask
### getEndpoint() {#getEndpoint--}
```
public abstract String getEndpoint()
```


获取或设置 Endpoint URL。

**Returns:**
java.lang.String
### getFolder(String id) {#getFolder-java.lang.String-}
```
public abstract GraphFolderInfo getFolder(String id)
```


通过 ID 获取文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 文件夹 ID |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns folder for specified id
### getMultipleServicesTokenProvider() {#getMultipleServicesTokenProvider--}
```
public abstract IMultipleServicesTokenProvider getMultipleServicesTokenProvider()
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Returns:**
[IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider)
### getOneNoteOperationStatus(String operationId) {#getOneNoteOperationStatus-java.lang.String-}
```
public abstract GraphOnenoteOperation getOneNoteOperationStatus(String operationId)
```


获取长期运行的 OneNote 操作的状态。此适用于在响应中返回 Operation-Location 标头的操作，例如 CopyNotebook、CopyToNotebook、CopyToSectionGroup 和 CopyToSection。您可以轮询 Operation-Location 端点，直到 status 属性返回 completed 或 failed。如果状态为 completed，resourceLocation 属性包含资源端点 URI。如果状态为 failed，error 和 @api.diagnostics 属性提供错误信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| operationId | java.lang.String | 操作 ID |

**Returns:**
[GraphOnenoteOperation](../../com.aspose.email/graphonenoteoperation) - 
### getResource() {#getResource--}
```
public abstract int getResource()
```


获取或设置资源类型。

**Returns:**
int
### getResourceId() {#getResourceId--}
```
public abstract String getResourceId()
```


获取或设置资源标识。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。

**Returns:**
java.lang.String
### getTaskList(String id) {#getTaskList-java.lang.String-}
```
public abstract GraphTaskListInfo getTaskList(String id)
```


通过 ID 获取 TaskList。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | TaskList ID |

**Returns:**
[GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) - Returns TaskListInfo for specified id
### getTenantId() {#getTenantId--}
```
public abstract String getTenantId()
```


获取或设置租户标识符

**Returns:**
java.lang.String
### getTimeout() {#getTimeout--}
```
public abstract int getTimeout()
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Returns:**
int
### getTokenProvider() {#getTokenProvider--}
```
public abstract ITokenProvider getTokenProvider()
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Returns:**
[ITokenProvider](../../com.aspose.email/itokenprovider)
### listAttachments(String id) {#listAttachments-java.lang.String-}
```
public abstract MapiAttachmentCollection listAttachments(String id)
```


列出父消息中的附件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 父级消息 ID |

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection) - Returns list of attachments of a message
### listCalendarItems(String id) {#listCalendarItems-java.lang.String-}
```
public abstract MapiCalendarCollection listCalendarItems(String id)
```


从日历中列出 MapiCalendar。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 日历 ID |

**Returns:**
[MapiCalendarCollection](../../com.aspose.email/mapicalendarcollection) - Returns list of MapiCalendar
### listCalendars() {#listCalendars--}
```
public abstract GraphCalendarInfoCollection listCalendars()
```


列出 CalendarInfo 项目。

**Returns:**
[GraphCalendarInfoCollection](../../com.aspose.email/graphcalendarinfocollection) - Returns list of CalendarInfo [GraphCalendarInfo](../../com.aspose.email/graphcalendarinfo)
### listCategories() {#listCategories--}
```
public abstract List<OutlookCategory> listCategories()
```


获取为用户定义的所有类别。

**Returns:**
java.util.List<com.aspose.email.OutlookCategory> - 返回用户的类别列表
### listCategoriesInternal() {#listCategoriesInternal--}
```
public abstract System.Collections.Generic.List<OutlookCategory> listCategoriesInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.email.OutlookCategory>
### listContactFolders() {#listContactFolders--}
```
public abstract GraphFolderInfoCollection listContactFolders()
```


获取根联系人文件夹下的子文件夹集合。

**Returns:**
[GraphFolderInfoCollection](../../com.aspose.email/graphfolderinfocollection) - RReturns list of subfolders of the root contact folder
### listContacts(String id) {#listContacts-java.lang.String-}
```
public abstract MapiContactCollection listContacts(String id)
```


从父文件夹列出 MapiContact。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 父文件夹 ID |

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - Returns list of MapiContact of the folder
### listFolders() {#listFolders--}
```
public abstract GraphFolderInfoCollection listFolders()
```


从根文件夹列出文件夹。

**Returns:**
[GraphFolderInfoCollection](../../com.aspose.email/graphfolderinfocollection) - Returns list of subfolders of the root folder
### listFolders(String id) {#listFolders-java.lang.String-}
```
public abstract GraphFolderInfoCollection listFolders(String id)
```


从父文件夹列出在普通邮件客户端（如收件箱）中显示的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 父文件夹 ID |

**Returns:**
[GraphFolderInfoCollection](../../com.aspose.email/graphfolderinfocollection) - Returns list of subfolders of the root folder
### listMessages(String id) {#listMessages-java.lang.String-}
```
public abstract GraphMessageInfoCollection listMessages(String id)
```


从父文件夹列出 GraphMessageInfo。[GraphKnownFolders](../../com.aspose.email/graphknownfolders) 标识可用作文件夹 ID 的常用文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 父文件夹 ID |

**Returns:**
[GraphMessageInfoCollection](../../com.aspose.email/graphmessageinfocollection) - Returns list of GraphMessageInfo of the folder
### listMessages(String id, PageInfo page, MailQuery query) {#listMessages-java.lang.String-com.aspose.email.PageInfo-com.aspose.email.MailQuery-}
```
public abstract GraphMessagePageInfo listMessages(String id, PageInfo page, MailQuery query)
```


从父文件夹列出 GraphMessageInfo。[GraphKnownFolders](../../com.aspose.email/graphknownfolders) 标识可用作文件夹 ID 的常用文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 父文件夹 ID |
| page | [PageInfo](../../com.aspose.email/pageinfo) | 页面信息 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示搜索查询。 |

**Returns:**
[GraphMessagePageInfo](../../com.aspose.email/graphmessagepageinfo) - Returns list of GraphMessageInfo of the folder
### listNotebooks() {#listNotebooks--}
```
public abstract GraphNotebookCollection listNotebooks()
```


检索笔记本对象列表。权限 调用此 API 需要以下权限之一。委托（工作或学校账户） Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All 委托（个人 Microsoft 账户） Notes.Create, Notes.Read, Notes.ReadWrite 应用程序 Notes.Read.All, Notes.ReadWrite.All

**Returns:**
[GraphNotebookCollection](../../com.aspose.email/graphnotebookcollection) - List of notebooks
### listOverrides() {#listOverrides--}
```
public abstract List<ClassificationOverride> listOverrides()
```


获取用户设置的覆盖规则，以始终以特定方式对来自特定发件人的消息进行分类。每个覆盖规则对应发件人的 SMTP 地址。最初，用户没有任何覆盖规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅权限。委托（工作或学校账户） Mail.Read 委托（个人 Microsoft 账户） Mail.Read 应用程序 Mail.Read

**Returns:**
java.util.List<com.aspose.email.ClassificationOverride> -
### listOverridesInternal() {#listOverridesInternal--}
```
public abstract System.Collections.Generic.List<ClassificationOverride> listOverridesInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.email.ClassificationOverride>
### listRules() {#listRules--}
```
public abstract List<InboxRule> listRules()
```


获取用户收件箱中定义的所有 messageRule 对象。权限 调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅权限。委托（工作或学校账户） MailboxSettings.Read 委托（个人 Microsoft 账户） MailboxSettings.Read 应用程序 MailboxSettings.Read

**Returns:**
java.util.List<com.aspose.email.InboxRule> - 收件箱规则列表
### listRulesInternal() {#listRulesInternal--}
```
public abstract System.Collections.Generic.List<InboxRule> listRulesInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.email.InboxRule>
### listTaskLists() {#listTaskLists--}
```
public abstract GraphTaskListInfoCollection listTaskLists()
```


列出 TaskList 项目。

**Returns:**
[GraphTaskListInfoCollection](../../com.aspose.email/graphtasklistinfocollection) - Returns list of TaskList [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo)
### listTasks(String id) {#listTasks-java.lang.String-}
```
public abstract MapiTaskCollection listTasks(String id)
```


从父 TaskList 列出 MapiTask。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | java.lang.String | 父级 TaskList ID |

**Returns:**
[MapiTaskCollection](../../com.aspose.email/mapitaskcollection) - Returns list of MapiTask of the TaskList
### moveFolder(String newParentId, String itemId) {#moveFolder-java.lang.String-java.lang.String-}
```
public abstract GraphFolderInfo moveFolder(String newParentId, String itemId)
```


将邮件文件夹及其内容移动到另一个邮件文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newParentId | java.lang.String | 新父文件夹 ID |
| itemId | java.lang.String | 要移动的项目 ID |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Moved folder
### moveMessage(String newParentId, String itemId) {#moveMessage-java.lang.String-java.lang.String-}
```
public abstract MapiMessage moveMessage(String newParentId, String itemId)
```


将消息移动到另一个邮件文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newParentId | java.lang.String | 新父文件夹 ID |
| itemId | java.lang.String | 要移动的项目 ID |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Moved folder
### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public abstract void send(MailMessage message)
```


使用 MIME 格式发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要发送的 MIME 消息 |

### send(MapiMessage message) {#send-com.aspose.email.MapiMessage-}
```
public abstract void send(MapiMessage message)
```


发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | 要发送的 MAPI 消息 |

### send(MapiMessage message, boolean saveToSentItems) {#send-com.aspose.email.MapiMessage-boolean-}
```
public abstract void send(MapiMessage message, boolean saveToSentItems)
```


发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | 要发送的 MAPI 消息 |
| saveToSentItems | boolean | 指示是否将消息保存到已发送邮件中。 |

### send(String itemId) {#send-java.lang.String-}
```
public abstract void send(String itemId)
```


在草稿文件夹中发送消息。草稿消息可以是新建草稿、回复草稿、全部回复草稿或转发草稿。然后该消息会被保存到已发送邮件文件夹中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 草稿消息的项目 ID |

### sendAsMime(MapiMessage message) {#sendAsMime-com.aspose.email.MapiMessage-}
```
public abstract void sendAsMime(MapiMessage message)
```


使用 MIME 格式发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | 要发送的 MAPI 消息 |

### setEndpoint(String value) {#setEndpoint-java.lang.String-}
```
public abstract void setEndpoint(String value)
```


获取或设置 Endpoint URL。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value) {#setMultipleServicesTokenProvider-com.aspose.email.IMultipleServicesTokenProvider-}
```
public abstract void setMultipleServicesTokenProvider(IMultipleServicesTokenProvider value)
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [IMultipleServicesTokenProvider](../../com.aspose.email/imultipleservicestokenprovider) |  |

### setRead(String itemId) {#setRead-java.lang.String-}
```
public abstract void setRead(String itemId)
```


将消息标记为已读。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemId | java.lang.String | 要标记为已读的项目 ID |

### setResource(int value) {#setResource-int-}
```
public abstract void setResource(int value)
```


获取或设置资源类型。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setResourceId(String value) {#setResourceId-java.lang.String-}
```
public abstract void setResourceId(String value)
```


获取或设置资源标识。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setTenantId(String value) {#setTenantId-java.lang.String-}
```
public abstract void setTenantId(String value)
```


获取或设置租户标识符

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setTimeout(int value) {#setTimeout-int-}
```
public abstract void setTimeout(int value)
```


获取或设置在操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTokenProvider(ITokenProvider value) {#setTokenProvider-com.aspose.email.ITokenProvider-}
```
public abstract void setTokenProvider(ITokenProvider value)
```


获取或设置一个对象，用于检索 OAuth 访问令牌。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [ITokenProvider](../../com.aspose.email/itokenprovider) |  |

### updateCalendarItem(MapiCalendar mapiCalendar) {#updateCalendarItem-com.aspose.email.MapiCalendar-}
```
public abstract MapiCalendar updateCalendarItem(MapiCalendar mapiCalendar)
```


更新 MapiCalendar

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiCalendar | [MapiCalendar](../../com.aspose.email/mapicalendar) | 要更新的 MapiCalendar |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Updated MapiCalendar
### updateCalendarItem(MapiCalendar mapiCalendar, UpdateSettings updateSettings) {#updateCalendarItem-com.aspose.email.MapiCalendar-com.aspose.email.UpdateSettings-}
```
public abstract MapiCalendar updateCalendarItem(MapiCalendar mapiCalendar, UpdateSettings updateSettings)
```


更新约会

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiCalendar | [MapiCalendar](../../com.aspose.email/mapicalendar) | 要更新的 MapiCalendar |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | 更新设置 |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Updated MapiCalendar
### updateCategory(OutlookCategory category) {#updateCategory-com.aspose.email.OutlookCategory-}
```
public abstract OutlookCategory updateCategory(OutlookCategory category)
```


更新指定类别的预设颜色常量

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| category | [OutlookCategory](../../com.aspose.email/outlookcategory) | 要更新的类别 |

**Returns:**
[OutlookCategory](../../com.aspose.email/outlookcategory) - Category by which a user can group Outlook items such as messages and events
### updateContact(MapiContact contact) {#updateContact-com.aspose.email.MapiContact-}
```
public abstract MapiContact updateContact(MapiContact contact)
```


更新联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | 要更新的 MapiContact |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - Updated contact
### updateFolder(GraphFolderInfo folderInfo) {#updateFolder-com.aspose.email.GraphFolderInfo-}
```
public abstract GraphFolderInfo updateFolder(GraphFolderInfo folderInfo)
```


更新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderInfo | [GraphFolderInfo](../../com.aspose.email/graphfolderinfo) | 要更新的文件夹 |

**Returns:**
[GraphFolderInfo](../../com.aspose.email/graphfolderinfo) - Returns updated folder
### updateMessage(MailMessage message) {#updateMessage-com.aspose.email.MailMessage-}
```
public abstract MailMessage updateMessage(MailMessage message)
```


更新消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要更新的 MailMessage |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Updated message
### updateMessage(MailMessage message, UpdateSettings updateSettings) {#updateMessage-com.aspose.email.MailMessage-com.aspose.email.UpdateSettings-}
```
public abstract MailMessage updateMessage(MailMessage message, UpdateSettings updateSettings)
```


更新消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要更新的 MailMessage |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | 更新设置 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Updated message
### updateMessage(MapiMessage message) {#updateMessage-com.aspose.email.MapiMessage-}
```
public abstract MapiMessage updateMessage(MapiMessage message)
```


更新消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | 要更新的 Mapi 消息 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Updated message
### updateMessage(MapiMessage message, UpdateSettings updateSettings) {#updateMessage-com.aspose.email.MapiMessage-com.aspose.email.UpdateSettings-}
```
public abstract MapiMessage updateMessage(MapiMessage message, UpdateSettings updateSettings)
```


更新消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MapiMessage](../../com.aspose.email/mapimessage) | 要更新的 Mapi 消息 |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | 更新设置 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Updated message
### updateOverride(ClassificationOverride classificationOverride) {#updateOverride-com.aspose.email.ClassificationOverride-}
```
public abstract ClassificationOverride updateOverride(ClassificationOverride classificationOverride)
```


按指定方式更改覆盖项的 classifyAs 字段。此方法不能用于更改 ClassificationOverride 实例中的其他字段。如果已为发件人存在覆盖项且发件人更改了其显示名称，您可以使用 CreateOrUpdateOverride 强制更新现有覆盖项中的 name 字段。如果已为发件人存在覆盖项且发件人更改了其 SMTP 地址，则只能通过删除现有覆盖项并使用新 SMTP 地址创建新覆盖项来“更新”该发件人的覆盖项。权限：调用此 API 需要以下权限之一。要了解更多信息，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）Mail.ReadWrite 委派（个人 Microsoft 账户）Mail.ReadWrite 应用程序 Mail.ReadWrite

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| classificationOverride | [ClassificationOverride](../../com.aspose.email/classificationoverride) | 要更新的分类覆盖项 |

**Returns:**
[ClassificationOverride](../../com.aspose.email/classificationoverride) - 
### updateRule(InboxRule rule) {#updateRule-com.aspose.email.InboxRule-}
```
public abstract InboxRule updateRule(InboxRule rule)
```


更改 messageRule 对象的可写属性并保存更改。权限：调用此 API 需要以下权限之一。要了解更多信息，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）MailboxSettings.ReadWrite 委派（个人 Microsoft 账户）MailboxSettings.ReadWrite 应用程序 MailboxSettings.ReadWrite

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | 要更新的规则 |

**Returns:**
[InboxRule](../../com.aspose.email/inboxrule) - Updated rule
### updateTask(MapiTask task) {#updateTask-com.aspose.email.MapiTask-}
```
public abstract MapiTask updateTask(MapiTask task)
```


更新任务

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | 要更新的 MapiTask |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Updated MapiTask
### updateTask(MapiTask task, UpdateSettings updateSettings) {#updateTask-com.aspose.email.MapiTask-com.aspose.email.UpdateSettings-}
```
public abstract MapiTask updateTask(MapiTask task, UpdateSettings updateSettings)
```


更新任务

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | 要更新的 MapiTask |
| updateSettings | [UpdateSettings](../../com.aspose.email/updatesettings) | 更新设置 |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - Updated MapiTask
### updateTaskList(GraphTaskListInfo taskList) {#updateTaskList-com.aspose.email.GraphTaskListInfo-}
```
public abstract GraphTaskListInfo updateTaskList(GraphTaskListInfo taskList)
```


更新 TaskList。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskList | [GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) | 要更新的 TaskListInfo |

**Returns:**
[GraphTaskListInfo](../../com.aspose.email/graphtasklistinfo) - Returns updated TaskListInfo
