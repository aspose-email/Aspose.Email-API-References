---
title: "接口 IGraphClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.IGraphClient 接口。表示 Graph REST 客户端的接口。"
type: docs
weight: 14680
url: /zh/net/aspose.email.clients.graph/igraphclient/
---
## IGraphClient interface

表示 Graph REST 客户端的接口。

```csharp
public interface IGraphClient : IDisposable
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [EndPoint](../../aspose.email.clients.graph/igraphclient/endpoint/) { get; set; } | 获取或设置 Microsoft Graph REST API 端点。如果未指定，默认值为 "https://graph.microsoft.com"。 |
| [MultipleServicesTokenProvider](../../aspose.email.clients.graph/igraphclient/multipleservicestokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |
| [Proxy](../../aspose.email.clients.graph/igraphclient/proxy/) { get; set; } | 获取或设置用于代理访问 Exchange 服务器的数据。 |
| [Resource](../../aspose.email.clients.graph/igraphclient/resource/) { get; set; } | 获取或设置资源类型。 |
| [ResourceId](../../aspose.email.clients.graph/igraphclient/resourceid/) { get; set; } | 获取或设置资源 ID。例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| [RetryPolicy](../../aspose.email.clients.graph/igraphclient/retrypolicy/) { get; set; } | 获取或设置用于 Microsoft Graph 429 和 503 响应的重试策略。 |
| [TenantId](../../aspose.email.clients.graph/igraphclient/tenantid/) { get; set; } | 获取或设置租户标识符 |
| [Timeout](../../aspose.email.clients.graph/igraphclient/timeout/) { get; set; } | 获取或设置操作超时前等待的毫秒数。默认值为 100,000 毫秒（100 秒）。 |
| [TokenProvider](../../aspose.email.clients.graph/igraphclient/tokenprovider/) { get; set; } | 获取或设置用于检索 OAuth 访问令牌的对象。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [CopyFolder](../../aspose.email.clients.graph/igraphclient/copyfolder/)(string, string) | 将邮件文件夹及其内容复制到另一个邮件文件夹。 |
| [CopyMessage](../../aspose.email.clients.graph/igraphclient/copymessage/)(string, string) | 将邮件复制到另一个邮件文件夹。 |
| [CopyNotebook](../../aspose.email.clients.graph/igraphclient/copynotebook/)(string, string, string) | 将笔记本复制到目标文档库的 Notebooks 文件夹。如果该文件夹不存在，则会创建。对于复制操作，您需要遵循异步调用模式：首先调用 Copy 操作，然后轮询操作端点以获取结果。权限 调用此 API 需要以下权限之一。委托（工作或学校账户） Notes.Create、Notes.ReadWrite、Notes.ReadWrite.All 委托（个人 Microsoft 账户） Notes.Create、Notes.ReadWrite 应用程序 Notes.ReadWrite.All |
| [CreateAttachment](../../aspose.email.clients.graph/igraphclient/createattachment/)(string, MapiAttachment) | 为指定项目创建新附件 |
| [CreateCalendarItem](../../aspose.email.clients.graph/igraphclient/createcalendaritem/)(string, MapiCalendar) | 在指定日历中创建 MapiCalendar |
| [CreateCategory](../../aspose.email.clients.graph/igraphclient/createcategory/)(string, CategoryPreset) | 在用户的主类别列表中创建一个 [`OutlookCategory`](../outlookcategory/) 对象。 |
| [CreateContact](../../aspose.email.clients.graph/igraphclient/createcontact/)(string, MapiContact) | 在指定文件夹中创建联系人 |
| [CreateFolder](../../aspose.email.clients.graph/igraphclient/createfolder/#createfolder)(string) | 创建新文件夹。 |
| [CreateFolder](../../aspose.email.clients.graph/igraphclient/createfolder/#createfolder_1)(string, string) | 创建新文件夹。 |
| [CreateMessage](../../aspose.email.clients.graph/igraphclient/createmessage/#createmessage)(string, MailMessage) | 在指定文件夹中创建邮件 |
| [CreateMessage](../../aspose.email.clients.graph/igraphclient/createmessage/#createmessage_1)(string, MapiMessage) | 在指定文件夹中创建邮件 |
| [CreateNotebook](../../aspose.email.clients.graph/igraphclient/createnotebook/)(Notebook) | 创建新的 OneNote 笔记本。权限 调用此 API 需要以下权限之一。委托（工作或学校账户） Notes.Create、Notes.ReadWrite、Notes.ReadWrite.All 委托（个人 Microsoft 账户） Notes.Create、Notes.ReadWrite 应用程序 Notes.ReadWrite.All |
| [CreateOrUpdateOverride](../../aspose.email.clients.graph/igraphclient/createorupdateoverride/#createorupdateoverride)(ClassificationOverride) | 为通过 SMTP 地址标识的发件人创建覆盖。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：- 如果已存在具有相同 SMTP 地址的覆盖，则该覆盖的 classifyAs 和 name 字段将使用提供的值进行更新。- 对于邮箱支持的覆盖最大数量为 1000，基于唯一的发件人 SMTP 地址。权限：Delegated（工作或学校账户）Mail.ReadWrite，Delegated（个人 Microsoft 账户）Mail.ReadWrite，Application Mail.ReadWrite |
| [CreateOrUpdateOverride](../../aspose.email.clients.graph/igraphclient/createorupdateoverride/#createorupdateoverride_1)(MailAddress, ClassificationType) | 为通过 SMTP 地址标识的发件人创建覆盖。来自该 SMTP 地址的后续邮件将始终按照覆盖中指定的方式进行分类。注意：- 如果已存在具有相同 SMTP 地址的覆盖，则该覆盖的 classifyAs 和 name 字段将使用提供的值进行更新。- 对于邮箱支持的覆盖最大数量为 1000，基于唯一的发件人 SMTP 地址。权限：Delegated（工作或学校账户）Mail.ReadWrite，Delegated（个人 Microsoft 账户）Mail.ReadWrite，Application Mail.ReadWrite |
| [CreateRule](../../aspose.email.clients.graph/igraphclient/createrule/)(InboxRule) | 通过指定一组条件和操作来创建邮件规则。如果用户收件箱中的传入邮件满足指定条件，Outlook 将执行这些操作。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。Delegated（工作或学校账户）MailboxSettings.ReadWrite，Delegated（个人 Microsoft 账户）MailboxSettings.ReadWrite，Application MailboxSettings.ReadWrite |
| [CreateTask](../../aspose.email.clients.graph/igraphclient/createtask/)(MapiTask, string) | 在指定文件夹中创建任务 |
| [CreateTaskList](../../aspose.email.clients.graph/igraphclient/createtasklist/)(TaskListInfo) | 创建新的 TaskList。 |
| [Delete](../../aspose.email.clients.graph/igraphclient/delete/)(string) | 删除对象。 |
| [DeleteAttachment](../../aspose.email.clients.graph/igraphclient/deleteattachment/)(string) | 删除附件 |
| [DeleteTaskList](../../aspose.email.clients.graph/igraphclient/deletetasklist/)(string) | 删除 TaskList。 |
| [FetchAttachment](../../aspose.email.clients.graph/igraphclient/fetchattachment/)(string) | 获取指定 ID 的附件 |
| [FetchCalendarItem](../../aspose.email.clients.graph/igraphclient/fetchcalendaritem/)(string) | 获取指定 ID 的 MapiCalendar |
| [FetchCategory](../../aspose.email.clients.graph/igraphclient/fetchcategory/)(string) | 获取指定 outlookCategory 对象的属性和关系。 |
| [FetchContact](../../aspose.email.clients.graph/igraphclient/fetchcontact/)(string) | 获取指定 ID 的 MapiContact |
| [FetchMessage](../../aspose.email.clients.graph/igraphclient/fetchmessage/)(string) | 获取指定 ID 的消息 |
| [FetchNotebook](../../aspose.email.clients.graph/igraphclient/fetchnotebook/)(string) | 检索笔记本对象的属性和关系。权限：调用此 API 需要以下权限之一。Delegated（工作或学校账户）Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All，Delegated（个人 Microsoft 账户）Notes.Create, Notes.Read, Notes.ReadWrite，Application Notes.Read.All, Notes.ReadWrite.All |
| [FetchRule](../../aspose.email.clients.graph/igraphclient/fetchrule/)(string) | 获取消息规则对象的属性和关系。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。Delegated（工作或学校账户）MailboxSettings.Read，Delegated（个人 Microsoft 账户）MailboxSettings.Read，Application MailboxSettings.Read |
| [FetchTask](../../aspose.email.clients.graph/igraphclient/fetchtask/)(string) | 获取指定 ID 的 MapiTask |
| [GetContactFolder](../../aspose.email.clients.graph/igraphclient/getcontactfolder/)() | 获取主联系人文件夹。此方法要求主联系人文件夹中至少存在一个联系人，否则将返回 null。https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh |
| [GetFolder](../../aspose.email.clients.graph/igraphclient/getfolder/)(string) | 通过 ID 获取文件夹。 |
| [GetOneNoteOperationStatus](../../aspose.email.clients.graph/igraphclient/getonenoteoperationstatus/)(string) | 获取长期运行的 OneNote 操作的状态。这适用于在响应中返回 Operation-Location 标头的操作，例如 CopyNotebook、CopyToNotebook、CopyToSectionGroup 和 CopyToSection。您可以轮询 Operation-Location 端点，直到 status 属性返回 completed 或 failed。如果状态为 completed，resourceLocation 属性包含资源端点 URI。如果状态为 failed，error 和 @api.diagnostics 属性提供错误信息。 |
| [GetTaskList](../../aspose.email.clients.graph/igraphclient/gettasklist/)(string) | 通过 ID 获取 TaskList。 |
| [ListAttachments](../../aspose.email.clients.graph/igraphclient/listattachments/)(string, ODataQueryBuilder) | 列出父消息的附件。 |
| [ListCalendarItems](../../aspose.email.clients.graph/igraphclient/listcalendaritems/)(string, ODataQueryBuilder) | 列出日历中的 MapiCalendar。 |
| [ListCalendars](../../aspose.email.clients.graph/igraphclient/listcalendars/)(ODataQueryBuilder) | 列出 CalendarInfo 项目。 |
| [ListCategories](../../aspose.email.clients.graph/igraphclient/listcategories/)(ODataQueryBuilder) | 获取为用户定义的所有类别。 |
| [ListContactFolders](../../aspose.email.clients.graph/igraphclient/listcontactfolders/)(ODataQueryBuilder) | 获取根联系人文件夹下的子文件夹集合。 |
| [ListContacts](../../aspose.email.clients.graph/igraphclient/listcontacts/)(string, ODataQueryBuilder) | 列出父文件夹中的 MapiContact。 |
| [ListFolders](../../aspose.email.clients.graph/igraphclient/listfolders/#listfolders)(ODataQueryBuilder) | 列出父文件夹中的文件夹，这些文件夹在普通邮件客户端中显示，例如收件箱。 |
| [ListFolders](../../aspose.email.clients.graph/igraphclient/listfolders/#listfolders_1)(string, ODataQueryBuilder) | 列出父文件夹中的文件夹，这些文件夹在普通邮件客户端中显示，例如收件箱。 |
| [ListMessages](../../aspose.email.clients.graph/igraphclient/listmessages/#listmessages_1)(string, ODataQueryBuilder) | 列出父文件夹中的 MessageInfo。 |
| [ListMessages](../../aspose.email.clients.graph/igraphclient/listmessages/#listmessages)(string, PageInfo, MailQuery) | 列出父文件夹中的 MessageInfo。 |
| [ListNotebooks](../../aspose.email.clients.graph/igraphclient/listnotebooks/)(ODataQueryBuilder) | 检索笔记本对象的列表。权限：调用此 API 需要以下权限之一。委派（工作或学校账户）Notes.Create, Notes.Read, Notes.ReadWrite, Notes.Read.All, Notes.ReadWrite.All 委派（个人 Microsoft 账户）Notes.Create, Notes.Read, Notes.ReadWrite 应用程序 Notes.Read.All, Notes.ReadWrite.All |
| [ListOverrides](../../aspose.email.clients.graph/igraphclient/listoverrides/)(ODataQueryBuilder) | 获取用户设置的覆盖规则，以始终以特定方式对来自某些发件人的邮件进行分类。每个覆盖规则对应发件人的 SMTP 地址。最初，用户没有任何覆盖规则。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）Mail.Read 委派（个人 Microsoft 账户）Mail.Read 应用程序 Mail.Read |
| [ListRules](../../aspose.email.clients.graph/igraphclient/listrules/)(ODataQueryBuilder) | 获取为用户收件箱定义的所有 messageRule 对象。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）MailboxSettings.Read 委派（个人 Microsoft 账户）MailboxSettings.Read 应用程序 MailboxSettings.Read |
| [ListTaskLists](../../aspose.email.clients.graph/igraphclient/listtasklists/)(ODataQueryBuilder) | 列出 TaskList 项目。 |
| [ListTasks](../../aspose.email.clients.graph/igraphclient/listtasks/)(string, ODataQueryBuilder) | 列出父 TaskList 中的 MapiTask。 |
| [MoveFolder](../../aspose.email.clients.graph/igraphclient/movefolder/)(string, string) | 将邮件文件夹及其内容移动到另一个邮件文件夹。 |
| [MoveMessage](../../aspose.email.clients.graph/igraphclient/movemessage/)(string, string) | 将邮件移动到另一个邮件文件夹。 |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send)(MailMessage) | 发送电子邮件消息 |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send_1)(MapiMessage) | 发送电子邮件消息 |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send_3)(string) | 在草稿文件夹中发送消息。草稿消息可以是新建草稿、回复草稿、全部回复草稿或转发草稿。该消息随后会保存在已发送邮件文件夹中。 |
| [Send](../../aspose.email.clients.graph/igraphclient/send/#send_2)(MapiMessage, bool) | 发送电子邮件消息 |
| [SendAsMime](../../aspose.email.clients.graph/igraphclient/sendasmime/)(MapiMessage) | 使用 MIME 格式发送电子邮件消息 |
| [SetRead](../../aspose.email.clients.graph/igraphclient/setread/)(string) | 将消息标记为已读 |
| [UpdateCalendarItem](../../aspose.email.clients.graph/igraphclient/updatecalendaritem/#updatecalendaritem)(MapiCalendar) | 更新 MapiCalendar |
| [UpdateCalendarItem](../../aspose.email.clients.graph/igraphclient/updatecalendaritem/#updatecalendaritem_1)(MapiCalendar, UpdateSettings) | 更新约会 |
| [UpdateCategory](../../aspose.email.clients.graph/igraphclient/updatecategory/)(OutlookCategory) | 更新指定类别的预设颜色常量 |
| [UpdateContact](../../aspose.email.clients.graph/igraphclient/updatecontact/)(MapiContact) | 更新联系人 |
| [UpdateFolder](../../aspose.email.clients.graph/igraphclient/updatefolder/)(FolderInfo) | 更新文件夹。 |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage)(MailMessage) | 更新消息 |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage_2)(MapiMessage) | 更新消息 |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage_1)(MailMessage, UpdateSettings) | 更新消息 |
| [UpdateMessage](../../aspose.email.clients.graph/igraphclient/updatemessage/#updatemessage_3)(MapiMessage, UpdateSettings) | 更新消息 |
| [UpdateOverride](../../aspose.email.clients.graph/igraphclient/updateoverride/)(ClassificationOverride) | 按指定方式更改覆盖规则的 classifyAs 字段。此方法不能更改 ClassificationOverride 实例中的其他字段。如果已存在某发件人的覆盖规则且该发件人更改了其显示名称，您可以使用 CreateOrUpdateOverride 强制更新现有覆盖规则中的 name 字段。如果已存在某发件人的覆盖规则且该发件人更改了其 SMTP 地址，删除现有覆盖规则并使用新 SMTP 地址创建新规则是唯一的“更新”该发件人覆盖规则的方法。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）Mail.ReadWrite 委派（个人 Microsoft 账户）Mail.ReadWrite 应用程序 Mail.ReadWrite |
| [UpdateRule](../../aspose.email.clients.graph/igraphclient/updaterule/)(InboxRule) | 更改 messageRule 对象的可写属性并保存更改。权限：调用此 API 需要以下权限之一。了解更多，包括如何选择权限，请参阅 Permissions。委派（工作或学校账户）MailboxSettings.ReadWrite 委派（个人 Microsoft 账户）MailboxSettings.ReadWrite 应用程序 MailboxSettings.ReadWrite |
| [UpdateTask](../../aspose.email.clients.graph/igraphclient/updatetask/#updatetask)(MapiTask) | 更新任务 |
| [UpdateTask](../../aspose.email.clients.graph/igraphclient/updatetask/#updatetask_1)(MapiTask, UpdateSettings) | 更新任务 |
| [UpdateTaskList](../../aspose.email.clients.graph/igraphclient/updatetasklist/)(TaskListInfo) | 更新 TaskList。 |

### 另请参见

* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


