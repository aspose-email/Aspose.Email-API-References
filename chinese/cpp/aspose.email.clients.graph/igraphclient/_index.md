---
title: "Aspose::Email::Clients::Graph::IGraphClient 类"
linktitle: "IGraphClient"
articleTitle: "IGraphClient"
second_title: "Aspose.Email for C++"
description: "表示 Graph REST 客户端的接口。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.graph/igraphclient/
---

## IGraphClient class

表示 Graph REST 客户端的接口。

## 方法

| 名称 | 描述 |
| --- | --- |
| [CopyFolder](./copyfolder/) | 将邮件文件夹及其内容复制到另一个邮件文件夹。 |
| [CopyMessage](./copymessage/) | 将邮件复制到另一个邮件文件夹。 |
| [CopyNotebook](./copynotebook/) | 将笔记本复制到目标 Documents 库的 Notebooks 文件夹。如果该文件夹不存在，则会创建它。对于 Copy 操作，您需要遵循异步调用模式：首先调用 Copy 操作，然后轮询操作端点以获取结果。权限：调用此 API 需要以下权限之一。委托（工作或学校账户）Notes.Create、Notes.ReadWrite、Notes.ReadWrite.All 委托（个人 Microsoft 账户）Notes.Create、Notes.ReadWrite 应用程序 Notes.ReadWrite.All |
| [CreateAttachment](./createattachment/) | 为指定项创建新附件 |
| [CreateCalendarItem](./createcalendaritem/) | 在指定日历中创建 MapiCalendar |
| [CreateCategory](./createcategory/) | 在用户的类别主列表中创建 OutlookCategory 对象。 |
| [CreateContact](./createcontact/) | 在指定文件夹中创建联系人 |
| [CreateFolder (2 overloads)](./createfolder/) | 创建新文件夹。 |
| [CreateMessage (2 overloads)](./createmessage/) | 在指定文件夹中创建邮件 |
| [CreateNotebook](./createnotebook/) | 创建新的 OneNote 笔记本。权限 调用此 API 需要以下权限之一。委派（工作或学校账户） Notes.Create, Notes.ReadWrite, Notes.ReadWrite.All 委派（个人 Microsoft 账户） Notes.Create, Notes.ReadWrite 应用程序 Notes.ReadWrite.All |
| [CreateOrUpdateOverride (2 overloads)](./createorupdateoverride/) | 为通过 SMTP 地址标识的发件人创建覆盖规则。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意： |
| [CreateRule](./createrule/) | 通过指定一组条件和操作来创建邮件规则。如果用户收件箱中的来信满足指定条件，Outlook 将执行这些操作。权限：调用此 API 需要以下权限之一。要了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.ReadWrite 委派（个人 Microsoft 账户） MailboxSettings.ReadWrite 应用程序 MailboxSettings.ReadWrite |
| [CreateTask](./createtask/) | 在指定文件夹中创建任务 |
| [CreateTaskList](./createtasklist/) | 创建新的任务列表。 |
| [Delete](./delete/) | 删除对象。 |
| [DeleteAttachment](./deleteattachment/) | 删除附件 |
| [DeleteTaskList](./deletetasklist/) | 删除任务列表。 |
| [FetchAttachment](./fetchattachment/) | 获取指定 ID 的附件 |
| [FetchCalendarItem](./fetchcalendaritem/) | 获取指定 ID 的 MapiCalendar |
| [FetchCategory](./fetchcategory/) | 获取指定 outlookCategory 对象的属性和关系。 |
| [FetchContact](./fetchcontact/) | 获取指定 ID 的 MapiContact |
| [FetchMessage](./fetchmessage/) | 获取指定 ID 的邮件 |
| [FetchNotebook](./fetchnotebook/) | 检索笔记本对象的属性和关系。权限 调用此 API 需要以下权限之一。委派（工作或学校账户） Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All 委派（个人 Microsoft 账户） Notes.Create, Notes.Read, Notes.ReadWrite 应用程序 Notes.Read.All, Notes.ReadWrite.All |
| [FetchRule](./fetchrule/) | 获取邮件规则对象的属性和关系。权限 调用此 API 需要以下权限之一。要了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.Read 委派（个人 Microsoft 账户） MailboxSettings.Read 应用程序 MailboxSettings.Read |
| [FetchTask](./fetchtask/) | 获取指定 ID 的 MapiTask |
| [get_EndPoint](./get_endpoint/) | 获取 Microsoft Graph REST API 端点。如果未指定，默认值为 "https://graph.microsoft.com"。 |
| [get_MultipleServicesTokenProvider](./get_multipleservicestokenprovider/) | 获取一个用于检索 OAuth 访问令牌的对象。 |
| [get_Proxy](./get_proxy/) | 获取用于代理访问 Exchange 服务器的数据。 |
| [get_Resource](./get_resource/) | 获取资源类型。 |
| [get_ResourceId](./get_resourceid/) | 获取资源 ID。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| [get_TenantId](./get_tenantid/) | 获取租户标识符 |
| [get_Timeout](./get_timeout/) | 获取操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| [get_TokenProvider](./get_tokenprovider/) | 获取一个用于检索 OAuth 访问令牌的对象。 |
| [GetContactFolder](./getcontactfolder/) | 获取主联系人文件夹。此方法要求主联系人文件夹中至少存在一个联系人，否则将返回 null。 https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh |
| [GetFolder](./getfolder/) | 通过 ID 获取文件夹。 |
| [GetOneNoteOperationStatus](./getonenoteoperationstatus/) | 获取长期运行的 OneNote 操作的状态。这适用于在响应中返回 Operation-Location 标头的操作，例如 CopyNotebook、CopyToNotebook、CopyToSectionGroup 和 CopyToSection。您可以轮询 Operation-Location 端点，直至 status 属性返回 completed（已完成）或 failed（已失败）。如果状态为 completed，resourceLocation 属性包含资源端点 URI。如果状态为 failed，error 和 @api.diagnostics 属性提供错误信息。 |
| [GetTaskList](./gettasklist/) | 通过 ID 获取任务列表。 |
| [ListAttachments](./listattachments/) | 列出父邮件的附件。 |
| [ListCalendarItems](./listcalendaritems/) | 列出日历中的 MapiCalendar。 |
| [ListCalendars](./listcalendars/) | 列出 CalendarInfo 项目。 |
| [ListCategories](./listcategories/) | 获取为用户定义的所有类别。 |
| [ListContactFolders](./listcontactfolders/) | 获取根联系人文件夹下的子文件夹集合。 |
| [ListContacts](./listcontacts/) | 列出父文件夹中的 MapiContact。 |
| [ListFolders (2 overloads)](./listfolders/) | 列出父文件夹中在普通邮件客户端（如收件箱）中显示的文件夹。 |
| [ListMessages (2 overloads)](./listmessages/) | 列出父文件夹中的 MessageInfo。 |
| [ListNotebooks](./listnotebooks/) | 检索笔记本对象的列表。权限 调用此 API 需要以下权限之一。委派（工作或学校账户） Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All 委派（个人 Microsoft 账户） Notes.Create, Notes.Read, Notes.ReadWrite 应用 程序 Notes.Read.All, Notes.ReadWrite.All |
| [ListOverrides](./listoverrides/) | 获取用户设置的覆盖规则，以始终以特定方式对来自某些发件人的邮件进行分类。每个覆盖规则对应发件人的 SMTP 地址。最初，用户没有任何覆盖规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） Mail.Read 委派（个人 Microsoft 账户） Mail.Read 应用 程序 Mail.Read |
| [ListRules](./listrules/) | 获取用户收件箱中定义的所有 messageRule 对象。权限 调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.Read 委派（个人 Microsoft 账户） MailboxSettings.Read 应用 程序 MailboxSettings.Read |
| [ListTaskLists](./listtasklists/) | 列出 TaskList 项目。 |
| [ListTasks](./listtasks/) | 列出父 TaskList 中的 MapiTask。 |
| [MoveFolder](./movefolder/) | 将邮件文件夹及其内容移动到另一个邮件文件夹。 |
| [MoveMessage](./movemessage/) | 将邮件移动到另一个邮件文件夹。 |
| [Send (4 overloads)](./send/) | 发送电子邮件消息 |
| [SendAsMime](./sendasmime/) | 使用 MIME 格式发送电子邮件消息 |
| [set_EndPoint](./set_endpoint/) | 设置 Microsoft Graph REST API 端点。如果未指定，默认值为 "https://graph.microsoft.com"。 |
| [set_MultipleServicesTokenProvider](./set_multipleservicestokenprovider/) | 设置一个用于检索 OAuth 访问令牌的对象。 |
| [set_Proxy](./set_proxy/) | 设置用于代理访问 Exchange 服务器的数据。 |
| [set_Resource](./set_resource/) | 设置资源类型。 |
| [set_ResourceId](./set_resourceid/) | 设置资源 ID。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| [set_TenantId](./set_tenantid/) | 设置租户标识符 |
| [set_Timeout](./set_timeout/) | 设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| [set_TokenProvider](./set_tokenprovider/) | 设置一个用于检索 OAuth 访问令牌的对象。 |
| [SetRead](./setread/) | 将邮件标记为已读 |
| [UpdateCalendarItem (2 overloads)](./updatecalendaritem/) | 更新 MapiCalendar |
| [UpdateCategory](./updatecategory/) | 更新指定类别的预设颜色常量 |
| [UpdateContact](./updatecontact/) | 更新联系人 |
| [UpdateFolder](./updatefolder/) | 更新文件夹。 |
| [UpdateMessage (4 overloads)](./updatemessage/) | 更新邮件 |
| [UpdateOverride](./updateoverride/) | 按指定方式更改覆盖规则的 classifyAs 字段。此方法不能更改 ClassificationOverride 实例中的其他字段。如果已存在某发件人的覆盖规则且其显示名称发生更改，可使用 CreateOrUpdateOverride 强制更新现有覆盖规则中的 name 字段。如果已存在某发件人的覆盖规则且其 SMTP 地址发生更改，唯一的\"update\"方式是删除现有覆盖规则并使用新 SMTP 地址创建新规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） Mail.ReadWrite 委派（个人 Microsoft 账户） Mail.ReadWrite 应用 程序 Mail.ReadWrite |
| [UpdateRule](./updaterule/) | 更改 messageRule 对象的可写属性并保存更改。权限 调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户） MailboxSettings.ReadWrite 委派（个人 Microsoft 账户） MailboxSettings.ReadWrite 应用 程序 MailboxSettings.ReadWrite |
| [UpdateTask (2 overloads)](./updatetask/) | 更新任务 |
| [UpdateTaskList](./updatetasklist/) | 更新 TaskList。 |

