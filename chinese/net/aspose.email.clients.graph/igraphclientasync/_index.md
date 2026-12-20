---
title: "接口 IGraphClientAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Graph.IGraphClientAsync 接口。表示用于 GraphClient 的异步操作接口"
type: docs
weight: 14690
url: /zh/net/aspose.email.clients.graph/igraphclientasync/
---
## IGraphClientAsync interface

表示具有异步操作的 GraphClient 接口。

```csharp
public interface IGraphClientAsync : IGraphClient
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [CopyFolderAsync](../../aspose.email.clients.graph/igraphclientasync/copyfolderasync/)(string, string, CancellationToken) | 异步复制邮件文件夹及其内容到另一个邮件文件夹。 |
| [CopyMessageAsync](../../aspose.email.clients.graph/igraphclientasync/copymessageasync/)(string, string, CancellationToken) | 异步将邮件复制到新的父文件夹。 |
| [CopyNotebookAsync](../../aspose.email.clients.graph/igraphclientasync/copynotebookasync/)(string, string, string, CancellationToken) | 异步复制笔记本。 |
| [CreateAttachmentAsync](../../aspose.email.clients.graph/igraphclientasync/createattachmentasync/)(string, MapiAttachment, CancellationToken) | 异步在指定的父项中创建附件。 |
| [CreateCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/createcalendaritemasync/)(string, MapiCalendar, CancellationToken) | 异步在指定的日历中创建 MapiCalendar。 |
| [CreateCategoryAsync](../../aspose.email.clients.graph/igraphclientasync/createcategoryasync/)(string, CategoryPreset, CancellationToken) | 异步创建新的 Outlook 类别。 |
| [CreateContactAsync](../../aspose.email.clients.graph/igraphclientasync/createcontactasync/)(string, MapiContact, CancellationToken) | 异步在指定的文件夹中创建联系人。 |
| [CreateFolderAsync](../../aspose.email.clients.graph/igraphclientasync/createfolderasync/#createfolderasync_1)(string, CancellationToken) | 异步创建一个新文件夹。 |
| [CreateFolderAsync](../../aspose.email.clients.graph/igraphclientasync/createfolderasync/#createfolderasync)(string, string, CancellationToken) | 异步在父文件夹下创建一个新文件夹。 |
| [CreateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/createmessageasync/#createmessageasync)(string, MailMessage, CancellationToken) | 异步在指定文件夹中创建邮件。 |
| [CreateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/createmessageasync/#createmessageasync_1)(string, MapiMessage, CancellationToken) | 异步在指定文件夹中创建消息。 |
| [CreateNotebookAsync](../../aspose.email.clients.graph/igraphclientasync/createnotebookasync/)(Notebook, CancellationToken) | 异步创建笔记本。 |
| [CreateOrUpdateOverrideAsync](../../aspose.email.clients.graph/igraphclientasync/createorupdateoverrideasync/#createorupdateoverrideasync)(ClassificationOverride, CancellationToken) | 异步创建或更新分类覆盖。 |
| [CreateOrUpdateOverrideAsync](../../aspose.email.clients.graph/igraphclientasync/createorupdateoverrideasync/#createorupdateoverrideasync_1)(MailAddress, ClassificationType, CancellationToken) | 异步为发送者创建或更新分类覆盖。 |
| [CreateRuleAsync](../../aspose.email.clients.graph/igraphclientasync/createruleasync/)(InboxRule, CancellationToken) | 异步创建收件箱规则。 |
| [CreateTaskAsync](../../aspose.email.clients.graph/igraphclientasync/createtaskasync/)(MapiTask, string, CancellationToken) | 异步在指定任务列表中创建任务。 |
| [CreateTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/createtasklistasync/)(TaskListInfo, CancellationToken) | 异步创建任务列表。 |
| [DeleteAsync](../../aspose.email.clients.graph/igraphclientasync/deleteasync/)(string, CancellationToken) | 异步按 ID 删除对象。 |
| [DeleteAttachmentAsync](../../aspose.email.clients.graph/igraphclientasync/deleteattachmentasync/)(string, CancellationToken) | 异步按 ID 删除附件。 |
| [DeleteTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/deletetasklistasync/)(string, CancellationToken) | 异步按 ID 删除任务列表。 |
| [FetchAttachmentAsync](../../aspose.email.clients.graph/igraphclientasync/fetchattachmentasync/)(string, CancellationToken) | 异步按 ID 获取附件。 |
| [FetchCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/fetchcalendaritemasync/)(string, CancellationToken) | 异步获取指定 ID 的 MapiCalendar。 |
| [FetchCategoryAsync](../../aspose.email.clients.graph/igraphclientasync/fetchcategoryasync/)(string, CancellationToken) | 异步按 ID 获取 Outlook 类别。 |
| [FetchContactAsync](../../aspose.email.clients.graph/igraphclientasync/fetchcontactasync/)(string, CancellationToken) | 异步获取指定 ID 的 MapiContact。 |
| [FetchMessageAsync](../../aspose.email.clients.graph/igraphclientasync/fetchmessageasync/)(string, CancellationToken) | 异步按 ID 获取消息。 |
| [FetchNotebookAsync](../../aspose.email.clients.graph/igraphclientasync/fetchnotebookasync/)(string, CancellationToken) | 异步按 ID 获取笔记本。 |
| [FetchRuleAsync](../../aspose.email.clients.graph/igraphclientasync/fetchruleasync/)(string, CancellationToken) | 异步按 ID 获取收件箱规则。 |
| [FetchTaskAsync](../../aspose.email.clients.graph/igraphclientasync/fetchtaskasync/)(string, CancellationToken) | 异步按 ID 获取任务。 |
| [GetContactFolderAsync](../../aspose.email.clients.graph/igraphclientasync/getcontactfolderasync/)(CancellationToken) | 获取主联系人文件夹。此方法要求主联系人文件夹中至少存在一个联系人，否则将返回 null。https://learn.microsoft.com/en-us/answers/questions/854621/how-to-get-folder-id-of-default-contacts-folder-wh |
| [GetFolderAsync](../../aspose.email.clients.graph/igraphclientasync/getfolderasync/)(string, CancellationToken) | 异步按 ID 获取文件夹。 |
| [GetOneNoteOperationStatusAsync](../../aspose.email.clients.graph/igraphclientasync/getonenoteoperationstatusasync/)(string, CancellationToken) | 异步获取 OneNote 操作的状态。 |
| [GetTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/gettasklistasync/)(string, CancellationToken) | 异步按 ID 获取任务列表。 |
| [ListAttachmentsAsync](../../aspose.email.clients.graph/igraphclientasync/listattachmentsasync/)(string, ODataQueryBuilder, CancellationToken) | 异步列出指定项目的附件。 |
| [ListCalendarItemsAsync](../../aspose.email.clients.graph/igraphclientasync/listcalendaritemsasync/)(string, ODataQueryBuilder, CancellationToken) | 异步列出日历中的 MapiCalendar 项目。 |
| [ListCalendarsAsync](../../aspose.email.clients.graph/igraphclientasync/listcalendarsasync/)(ODataQueryBuilder, CancellationToken) | 异步列出 CalendarInfo 项目。 |
| [ListCategoriesAsync](../../aspose.email.clients.graph/igraphclientasync/listcategoriesasync/)(ODataQueryBuilder, CancellationToken) | 异步列出 Outlook 类别。 |
| [ListContactFoldersAsync](../../aspose.email.clients.graph/igraphclientasync/listcontactfoldersasync/)(ODataQueryBuilder, CancellationToken) | 异步获取根联系人文件夹下的子文件夹集合。 |
| [ListContactsAsync](../../aspose.email.clients.graph/igraphclientasync/listcontactsasync/)(string, ODataQueryBuilder, CancellationToken) | 异步列出父文件夹中的 MapiContact。 |
| [ListFoldersAsync](../../aspose.email.clients.graph/igraphclientasync/listfoldersasync/#listfoldersasync)(ODataQueryBuilder, CancellationToken) | 异步列出根文件夹中的文件夹。 |
| [ListFoldersAsync](../../aspose.email.clients.graph/igraphclientasync/listfoldersasync/#listfoldersasync_1)(string, ODataQueryBuilder, CancellationToken) | 异步列出父文件夹中的文件夹。 |
| [ListMessagesAsync](../../aspose.email.clients.graph/igraphclientasync/listmessagesasync/#listmessagesasync_1)(string, ODataQueryBuilder, CancellationToken) | 异步列出父文件夹中的 MessageInfo。 |
| [ListMessagesAsync](../../aspose.email.clients.graph/igraphclientasync/listmessagesasync/#listmessagesasync)(string, PageInfo, MailQuery, CancellationToken) | 异步在父文件夹中分页并查询列出 MessageInfo。 |
| [ListNotebooksAsync](../../aspose.email.clients.graph/igraphclientasync/listnotebooksasync/)(ODataQueryBuilder, CancellationToken) | 异步列出笔记本。 |
| [ListOverridesAsync](../../aspose.email.clients.graph/igraphclientasync/listoverridesasync/)(ODataQueryBuilder, CancellationToken) | 异步列出分类覆盖。 |
| [ListRecentNotebooksAsync](../../aspose.email.clients.graph/igraphclientasync/listrecentnotebooksasync/)(bool, ODataQueryBuilder, CancellationToken) | 异步列出最近的笔记本。 |
| [ListRulesAsync](../../aspose.email.clients.graph/igraphclientasync/listrulesasync/)(ODataQueryBuilder, CancellationToken) | 异步列出收件箱规则。 |
| [ListTaskListsAsync](../../aspose.email.clients.graph/igraphclientasync/listtasklistsasync/)(ODataQueryBuilder, CancellationToken) | 异步列出任务列表。 |
| [ListTasksAsync](../../aspose.email.clients.graph/igraphclientasync/listtasksasync/)(string, ODataQueryBuilder, CancellationToken) | 异步列出指定任务列表中的任务。 |
| [MoveFolderAsync](../../aspose.email.clients.graph/igraphclientasync/movefolderasync/)(string, string, CancellationToken) | 异步将邮件文件夹及其内容移动到另一个邮件文件夹。 |
| [MoveMessageAsync](../../aspose.email.clients.graph/igraphclientasync/movemessageasync/)(string, string, CancellationToken) | 异步将邮件移动到新的父文件夹。 |
| [SendAsMimeAsync](../../aspose.email.clients.graph/igraphclientasync/sendasmimeasync/)(MapiMessage, CancellationToken) | 异步将 [`MapiMessage`](../../aspose.email.mapi/mapimessage/) 作为 MIME 发送。 |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync)(MailMessage, CancellationToken) | 异步发送 [`MailMessage`](../../aspose.email/mailmessage/)。 |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync_2)(MapiMessage, CancellationToken) | 异步发送 [`MapiMessage`](../../aspose.email.mapi/mapimessage/)。 |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync_3)(string, CancellationToken) | 异步按 ID 发送草稿邮件。 |
| [SendAsync](../../aspose.email.clients.graph/igraphclientasync/sendasync/#sendasync_1)(MapiMessage, bool, CancellationToken) | 异步发送 [`MapiMessage`](../../aspose.email.mapi/mapimessage/)，并可选择保存到已发送项。 |
| [SetReadAsync](../../aspose.email.clients.graph/igraphclientasync/setreadasync/)(string, CancellationToken) | 异步按 ID 将邮件标记为已读。 |
| [UpdateCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/updatecalendaritemasync/#updatecalendaritemasync_1)(MapiCalendar, CancellationToken) | 异步在指定的日历中创建 MapiCalendar。 |
| [UpdateCalendarItemAsync](../../aspose.email.clients.graph/igraphclientasync/updatecalendaritemasync/#updatecalendaritemasync)(MapiCalendar, UpdateSettings, CancellationToken) | 异步更新 MapiCalendar。 |
| [UpdateCategoryAsync](../../aspose.email.clients.graph/igraphclientasync/updatecategoryasync/)(OutlookCategory, CancellationToken) | 异步更新 Outlook 类别。 |
| [UpdateContactAsync](../../aspose.email.clients.graph/igraphclientasync/updatecontactasync/)(MapiContact, CancellationToken) | 异步更新联系人。 |
| [UpdateFolderAsync](../../aspose.email.clients.graph/igraphclientasync/updatefolderasync/)(FolderInfo, CancellationToken) | 异步更新文件夹。 |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync_1)(MailMessage, CancellationToken) | 异步更新邮件消息。 |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync_3)(MapiMessage, CancellationToken) | 异步更新消息。 |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync)(MailMessage, UpdateSettings, CancellationToken) | 异步使用可选更新设置更新邮件消息。 |
| [UpdateMessageAsync](../../aspose.email.clients.graph/igraphclientasync/updatemessageasync/#updatemessageasync_2)(MapiMessage, UpdateSettings, CancellationToken) | 异步使用可选更新设置更新消息。 |
| [UpdateOverrideAsync](../../aspose.email.clients.graph/igraphclientasync/updateoverrideasync/)(ClassificationOverride, CancellationToken) | 异步更新分类覆盖。 |
| [UpdateRuleAsync](../../aspose.email.clients.graph/igraphclientasync/updateruleasync/)(InboxRule, CancellationToken) | 异步更新收件箱规则。 |
| [UpdateTaskAsync](../../aspose.email.clients.graph/igraphclientasync/updatetaskasync/#updatetaskasync_1)(MapiTask, CancellationToken) | 异步更新任务。 |
| [UpdateTaskAsync](../../aspose.email.clients.graph/igraphclientasync/updatetaskasync/#updatetaskasync)(MapiTask, UpdateSettings, CancellationToken) | 异步使用可选更新设置更新任务。 |
| [UpdateTaskListAsync](../../aspose.email.clients.graph/igraphclientasync/updatetasklistasync/)(TaskListInfo, CancellationToken) | 异步更新任务列表。 |

### 另请参见

* interface [IGraphClient](../igraphclient/)
* namespace [Aspose.Email.Clients.Graph](../../aspose.email.clients.graph/)
* assembly [Aspose.Email](../../)


