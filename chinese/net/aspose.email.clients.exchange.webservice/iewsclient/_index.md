---
title: "接口 IEWSClient"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.WebService.IEWSClient 接口。表示 Exchange 客户端的接口。"
type: docs
weight: 2560
url: /zh/net/aspose.email.clients.exchange.webservice/iewsclient/
---
## IEWSClient interface

表示 Exchange 客户端的接口。

```csharp
public interface IEWSClient : IExchangeClientBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CalendarFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/calendarfoldereventfilter/) { get; set; } | 指定日历文件夹的事件类型。 |
| [ContactsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/contactsfoldereventfilter/) { get; set; } | 指定联系人文件夹的事件类型。 |
| [CurrentCalendarFolderUri](../../aspose.email.clients.exchange.webservice/iewsclient/currentcalendarfolderuri/) { get; set; } | 获取或设置当前日历文件夹的 URI |
| [DeletedItemsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/deleteditemsfoldereventfilter/) { get; set; } | 指定已删除项文件夹的事件类型 |
| [DraftsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/draftsfoldereventfilter/) { get; set; } | 指定草稿文件夹的事件类型 |
| [EnableDecompression](../../aspose.email.clients.exchange.webservice/iewsclient/enabledecompression/) { get; set; } | 获取或设置指示是否启用解压缩的值 |
| [Headers](../../aspose.email.clients.exchange.webservice/iewsclient/headers/) { get; } | 获取在 EWS 请求中添加到 WebHeaderCollection 的名称-值对数组。 |
| [InboxFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/inboxfoldereventfilter/) { get; set; } | 指定收件箱文件夹的事件类型 |
| [JournalFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/journalfoldereventfilter/) { get; set; } | 指定日志文件夹的事件类型 |
| [MailboxInfo](../../aspose.email.clients.exchange.webservice/iewsclient/mailboxinfo/) { get; } | 获取邮箱信息。 |
| [NotesFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/notesfoldereventfilter/) { get; set; } | 指定笔记文件夹的事件类型 |
| [NotificationsCheckInterval](../../aspose.email.clients.exchange.webservice/iewsclient/notificationscheckinterval/) { get; set; } | 定义通知检查的间隔 |
| [NotificationTimeout](../../aspose.email.clients.exchange.webservice/iewsclient/notificationtimeout/) { get; set; } | 定义服务器通知的超时时间 |
| [OutboxFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/outboxfoldereventfilter/) { get; set; } | 指定发件箱文件夹的事件类型 |
| [ReconnectCount](../../aspose.email.clients.exchange.webservice/iewsclient/reconnectcount/) { get; set; } | 获取或设置连接中断时的重新连接尝试次数。 |
| [ReturnClientRequestId](../../aspose.email.clients.exchange.webservice/iewsclient/returnclientrequestid/) { get; set; } | 获取或设置标志，以指示客户端是否需要服务器返回请求 ID。 |
| [RootFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/rootfoldereventfilter/) { get; set; } | 指定根文件夹的事件类型 |
| [SentItemsFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/sentitemsfoldereventfilter/) { get; set; } | 指定已发送项文件夹的事件类型 |
| [ServerVersion](../../aspose.email.clients.exchange.webservice/iewsclient/serverversion/) { get; } | 获取有关当前 MS Exchange 版本的信息。 |
| [TasksFolderEventFilter](../../aspose.email.clients.exchange.webservice/iewsclient/tasksfoldereventfilter/) { get; set; } | 指定任务文件夹的事件类型 |
| [TimezoneId](../../aspose.email.clients.exchange.webservice/iewsclient/timezoneid/) { get; set; } | 获取或设置时区 ID |
| [UseSlashAsFolderSeparator](../../aspose.email.clients.exchange.webservice/iewsclient/useslashasfolderseparator/) { get; set; } | 获取或设置决定是否使用斜杠 '/' 作为文件夹分隔符的值。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddHeader](../../aspose.email.clients.exchange.webservice/iewsclient/addheader/)(string, string) | 向 EWS 请求中的 WebHeaderCollection 添加名称和值。 |
| [AddToDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/addtodistributionlist/)(ExchangeDistributionList, MailAddressCollection) | 将成员追加到通讯组列表。 |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage)(MailMessage) | 将邮件上传到收件箱文件夹 |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_1)(MapiMessage) | 将邮件消息上传到指定的文件夹 |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_2)(MapiMessage, bool) | 将邮件消息上传到指定的文件夹 |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_3)(string, MailMessage) | 将邮件消息上传到指定的文件夹 |
| [AppendMessage](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessage/#appendmessage_4)(string, MapiMessage, bool) | 将邮件消息上传到指定的文件夹 |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_1)(IEnumerable&lt;MailMessage&gt;) | 将邮件消息上传到指定的文件夹 |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages)(params MailMessage[]) | 将邮件消息上传到指定的文件夹 |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_3)(string, IEnumerable&lt;MailMessage&gt;) | 将邮件上传到指定文件夹 |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_4)(string, IEnumerable&lt;MapiMessage&gt;) | 将 MAPI 消息上传到指定文件夹 |
| [AppendMessages](../../aspose.email.clients.exchange.webservice/iewsclient/appendmessages/#appendmessages_2)(string, params MailMessage[]) | 将邮件消息上传到指定的文件夹 |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem)(string, Appointment) | 该 ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem_1)(string, ExchangeTask) | 该 ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem_2)(string, MapiMessageItemBase) | 该 ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [ArchiveItem](../../aspose.email.clients.exchange.webservice/iewsclient/archiveitem/#archiveitem_3)(string, string) | 该 ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [Backup](../../aspose.email.clients.exchange.webservice/iewsclient/backup/#backup)(ExchangeFolderInfoCollection, Stream, BackupOptions) | 备份指定文件夹的内容 |
| [Backup](../../aspose.email.clients.exchange.webservice/iewsclient/backup/#backup_1)(ExchangeFolderInfoCollection, string, BackupOptions) | 备份指定文件夹的内容 |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment)(Appointment) | 取消约会。 |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_2)(MapiCalendar) | 取消约会。 |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_4)(string) | 取消组织者日历上的现有会议。 |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_1)(Appointment, string) | 取消约会。 |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_3)(MapiCalendar, string) | 取消约会。 |
| [CancelAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/cancelappointment/#cancelappointment_5)(string, string) | 取消组织者日历上的现有会议。 |
| [CheckUserAvailability](../../aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/#checkuseravailability)(string, DateRange) | 检查用户在指定时间窗口内的可用性。 |
| [CheckUserAvailability](../../aspose.email.clients.exchange.webservice/iewsclient/checkuseravailability/#checkuseravailability_1)(StringCollection, DateRange) | 检查用户在指定时间窗口内的可用性。 |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess_1)(ExchangeDelegateUser, string) | 关闭对指定用户的指定邮箱的访问。 |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess_2)(ExchangeDelegateUserCollection, string) | 关闭对指定用户的指定邮箱的访问。 |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess)(ExchangeFolderUserInfo, string) | 关闭对指定用户的指定邮箱的访问。 |
| [CloseAccess](../../aspose.email.clients.exchange.webservice/iewsclient/closeaccess/#closeaccess_3)(string, string) | 关闭对指定用户的指定邮箱的访问。 |
| [CopyConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/#copyconversationitems)(string, string) | 将会话项目复制到指定的目标文件夹。 |
| [CopyConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/#copyconversationitems_1)(string, string, string) | 将位于指定文件夹中的会话项目复制到指定的目标文件夹。 |
| [CopyItem](../../aspose.email.clients.exchange.webservice/iewsclient/copyitem/)(string, string) | 将项目复制到指定文件夹。 |
| [CreateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/createappointment/#createappointment)(Appointment) | 创建约会。 |
| [CreateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/createappointment/#createappointment_1)(Appointment, string) | 创建约会。 |
| [CreateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/createappointment/#createappointment_2)(MapiCalendar, string, bool) | 创建约会。 |
| [CreateCalendarSharingInvitationMessage](../../aspose.email.clients.exchange.webservice/iewsclient/createcalendarsharinginvitationmessage/)(string) | 创建日历共享邀请消息。 |
| [CreateContact](../../aspose.email.clients.exchange.webservice/iewsclient/createcontact/#createcontact)(Contact) | 在 Exchange 存储中创建联系人项。 |
| [CreateContact](../../aspose.email.clients.exchange.webservice/iewsclient/createcontact/#createcontact_1)(string, Contact) | 在指定文件夹中创建联系人项。 |
| [CreateDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/createdistributionlist/)(ExchangeDistributionList, MailAddressCollection) | 创建私有分发列表。 |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder)(string) | 在根文件夹中创建新文件夹。 |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_1)(string, ExchangeFolderType) | 在根文件夹中创建新文件夹。 |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_2)(string, string) | 在指定的父文件夹中创建具有指定名称的新文件夹。 |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_3)(string, string, ExchangeFolderPermissionCollection) | 创建新文件夹。 |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_5)(string, string, ExchangeFolderType) | 创建新文件夹。 |
| [CreateFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createfolder/#createfolder_4)(string, string, ExchangeFolderPermissionCollection, string) | 创建新文件夹。 |
| [CreateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/createinboxrule/#createinboxrule)(InboxRule) | 创建指定的收件箱规则。 |
| [CreateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/createinboxrule/#createinboxrule_1)(InboxRule, string) | 创建指定的收件箱规则。 |
| [CreateItem](../../aspose.email.clients.exchange.webservice/iewsclient/createitem/#createitem)(MapiMessageItemBase) | 在默认项目文件夹中创建给定的项目。 |
| [CreateItem](../../aspose.email.clients.exchange.webservice/iewsclient/createitem/#createitem_1)(string, MapiMessageItemBase) | 在指定文件夹中创建给定的项目。 |
| [CreateItems](../../aspose.email.clients.exchange.webservice/iewsclient/createitems/)(ExchangeStreamedItem[], string) | 在指定文件夹中创建指定的项目。 |
| [CreatePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/#createpublicfolder)(string, ExchangeFolderPermissionCollection) | 在根公共文件夹中创建指定的公共文件夹。 |
| [CreatePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/#createpublicfolder_1)(string, ExchangeFolderPermissionCollection, ExchangeFolderType) | 在根公共文件夹中创建指定的公共文件夹。 |
| [CreatePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/createpublicfolder/#createpublicfolder_2)(string, string, ExchangeFolderPermissionCollection) | 在根公共文件夹中创建指定的公共文件夹。 |
| [CreateTask](../../aspose.email.clients.exchange.webservice/iewsclient/createtask/#createtask)(ExchangeTask) | 在默认任务文件夹中创建给定的任务。 |
| [CreateTask](../../aspose.email.clients.exchange.webservice/iewsclient/createtask/#createtask_1)(string, ExchangeTask) | 在指定文件夹中创建给定的任务。 |
| [CreateUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/createuserconfiguration/)(UserConfiguration) | 创建指定的用户配置。 |
| [DelegateAccess](../../aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/#delegateaccess)(ExchangeDelegateUser, string) | 将对指定邮箱的访问委派给指定用户。 |
| [DelegateAccess](../../aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/#delegateaccess_1)(ExchangeDelegateUserCollection, string) | 将对邮箱的访问委派给指定用户。 |
| [DelegateAccess](../../aspose.email.clients.exchange.webservice/iewsclient/delegateaccess/#delegateaccess_2)(string, ExchangeDelegateFolderPermissionLevel, string) | 将对主要邮箱的访问委派给指定的用户。 |
| [DeleteConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/#deleteconversationitems)(string) | 删除指定会话的所有项目 |
| [DeleteConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/#deleteconversationitems_1)(string, string) | 删除位于指定文件夹中的会话项目 |
| [DeleteDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/deletedistributionlist/)(ExchangeDistributionList, bool) | 删除通讯组列表。 |
| [DeleteFolder](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolder/#deletefolder)(string) | 删除文件夹 |
| [DeleteFolder](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolder/#deletefolder_1)(string, bool) | 删除文件夹 |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders)(ExchangeFolderInfoCollection) | 删除指定的文件夹 |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders_2)(StringCollection) | 删除指定的文件夹 |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders_1)(ExchangeFolderInfoCollection, bool) | 删除指定的文件夹 |
| [DeleteFolders](../../aspose.email.clients.exchange.webservice/iewsclient/deletefolders/#deletefolders_3)(StringCollection, bool) | 删除文件夹 |
| [DeleteFromDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/deletefromdistributionlist/)(ExchangeDistributionList, MailAddressCollection) | 删除通讯组列表中的成员。 |
| [DeleteInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/deleteinboxrule/#deleteinboxrule)(string) | 删除指定的收件箱规则 |
| [DeleteInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/deleteinboxrule/#deleteinboxrule_1)(string, string) | 删除指定的收件箱规则 |
| [DeleteItem](../../aspose.email.clients.exchange.webservice/iewsclient/deleteitem/)(string, DeletionOptions) | 删除指定的项目 |
| [DeleteItems](../../aspose.email.clients.exchange.webservice/iewsclient/deleteitems/)(IEnumerable&lt;string&gt;, DeletionOptions) | 删除指定的项目 |
| [DeleteUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/deleteuserconfiguration/)(UserConfigurationName) | 删除指定的用户配置 |
| [DisconnectPhoneCall](../../aspose.email.clients.exchange.webservice/iewsclient/disconnectphonecall/)(string) | 断开由 ID 指定的电话呼叫。 |
| [EmptyFolder](../../aspose.email.clients.exchange.webservice/iewsclient/emptyfolder/#emptyfolder)(string) | 清空指定的文件夹。子文件夹不会被删除；已删除的项目将移动到 DeletedItems 文件夹。 |
| [EmptyFolder](../../aspose.email.clients.exchange.webservice/iewsclient/emptyfolder/#emptyfolder_1)(string, EmptyFolderOptions) | 清空指定的文件夹 |
| [ExpandDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/expanddistributionlist/)(MailAddress) | 展开公共通讯组列表成员。 |
| [ExportItems](../../aspose.email.clients.exchange.webservice/iewsclient/exportitems/)(params string[]) | 从邮箱导出指定的项目 |
| [FetchAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/#fetchappointment)(string) | 从服务器获取指定的约会。 |
| [FetchAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/fetchappointment/#fetchappointment_1)(string, string) | 从服务器获取指定的约会。 |
| [FetchAttachment](../../aspose.email.clients.exchange.webservice/iewsclient/fetchattachment/)(string) | 获取附件 |
| [FetchConversationMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchconversationmessages/)(string) | 获取指定的会话消息 |
| [FetchDistributionList](../../aspose.email.clients.exchange.webservice/iewsclient/fetchdistributionlist/)(ExchangeDistributionList) | 获取私有通讯组列表成员。 |
| [FetchItem](../../aspose.email.clients.exchange.webservice/iewsclient/fetchitem/#fetchitem)(string) | 检索项目为 [`MapiMessage`](../../aspose.email.mapi/mapimessage/)。 |
| [FetchItem](../../aspose.email.clients.exchange.webservice/iewsclient/fetchitem/#fetchitem_1)(string, IEnumerable&lt;PropertyDescriptor&gt;) | 检索项目为 [`MapiMessage`](../../aspose.email.mapi/mapimessage/)。 |
| [FetchItems](../../aspose.email.clients.exchange.webservice/iewsclient/fetchitems/)(EwsFetchItems) | 检索项目。 |
| [FetchMapiCalendar](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapicalendar/#fetchmapicalendar)(IEnumerable&lt;string&gt;) | 获取 [`MapiCalendar`](../../aspose.email.mapi/mapicalendar/) 对象数组。 |
| [FetchMapiCalendar](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapicalendar/#fetchmapicalendar_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | 获取 [`MapiCalendar`](../../aspose.email.mapi/mapicalendar/) 对象数组。 |
| [FetchMapiMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/#fetchmapimessages)(IEnumerable&lt;string&gt;) | 获取指定的消息 |
| [FetchMapiMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapimessages/#fetchmapimessages_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | 获取指定的消息 |
| [FetchMapiNotes](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapinotes/#fetchmapinotes)(IEnumerable&lt;string&gt;) | 获取 [`MapiNote`](../../aspose.email.mapi/mapinote/) 对象数组。 |
| [FetchMapiNotes](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapinotes/#fetchmapinotes_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | 获取 [`MapiNote`](../../aspose.email.mapi/mapinote/) 对象数组。 |
| [FetchMapiTasks](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapitasks/#fetchmapitasks)(IEnumerable&lt;string&gt;) | 获取 [`MapiTask`](../../aspose.email.mapi/mapitask/) 对象数组。 |
| [FetchMapiTasks](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmapitasks/#fetchmapitasks_1)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | 获取 [`MapiTask`](../../aspose.email.mapi/mapitask/) 对象数组。 |
| [FetchMessage](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/#fetchmessage)(string) | 获取该消息。 |
| [FetchMessage](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessage/#fetchmessage_1)(string, IEnumerable&lt;PropertyDescriptor&gt;) | 从服务器获取消息 |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages)(IEnumerable&lt;ExchangeMessageInfo&gt;) | 获取指定的消息 |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages_1)(IEnumerable&lt;string&gt;) | 获取指定的消息 |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages_3)(StringCollection) | 获取指定的消息 |
| [FetchMessages](../../aspose.email.clients.exchange.webservice/iewsclient/fetchmessages/#fetchmessages_2)(IEnumerable&lt;string&gt;, IEnumerable&lt;PropertyDescriptor&gt;) | 获取指定的消息 |
| [FetchTask](../../aspose.email.clients.exchange.webservice/iewsclient/fetchtask/)(string) | 获取指定的任务。 |
| [FindConversations](../../aspose.email.clients.exchange.webservice/iewsclient/findconversations/)(string) | 在指定文件夹中查找会话 |
| [FindMessageTrackingReport](../../aspose.email.clients.exchange.webservice/iewsclient/findmessagetrackingreport/)(FindMessageTrackingReportOptions) | 查找符合指定条件的消息。 |
| [FindPeople](../../aspose.email.clients.exchange.webservice/iewsclient/findpeople/#findpeople_1)(string, int) | 查找位于服务器全局地址列表 (GAL) 中的联系人。 |
| [FindPeople](../../aspose.email.clients.exchange.webservice/iewsclient/findpeople/#findpeople)(string, MailQuery, int) | 查找位于服务器上指定用户个人邮箱中的联系人。 |
| [FolderExists](../../aspose.email.clients.exchange.webservice/iewsclient/folderexists/#folderexists)(string, string) | 检查指定的文件夹是否存在。 |
| [FolderExists](../../aspose.email.clients.exchange.webservice/iewsclient/folderexists/#folderexists_1)(string, string, out ExchangeFolderInfo) | 检查指定的文件夹是否存在。 |
| [Forward](../../aspose.email.clients.exchange.webservice/iewsclient/forward/)(MailMessage, ExchangeMessageInfo) | 转发一条消息。 |
| [GetCallInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getcallinfo/)(string) | 根据呼叫 ID 检索电话呼叫信息 |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact)(ObjectIdentifier) | 根据指定标识符检索联系人信息。 |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact_2)(string) | 根据指定标识符检索联系人信息。 |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact_1)(ObjectIdentifier, ExchangeListContactsOptions) | 根据指定标识符检索联系人信息。 |
| [GetContact](../../aspose.email.clients.exchange.webservice/iewsclient/getcontact/#getcontact_3)(string, ExchangeListContactsOptions) | 根据指定标识符检索联系人信息。 |
| [GetContacts](../../aspose.email.clients.exchange.webservice/iewsclient/getcontacts/#getcontacts)(string) | 列出服务器上指定文件夹中的联系人 |
| [GetContacts](../../aspose.email.clients.exchange.webservice/iewsclient/getcontacts/#getcontacts_1)(string, ExchangeListContactsOptions) | 列出服务器上指定文件夹中的联系人 |
| [GetExchangeType](../../aspose.email.clients.exchange.webservice/iewsclient/getexchangetype/)() | 获取有关当前 MS Exchange 版本的信息。 |
| [GetFolderInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getfolderinfo/)(string) | 获取文件夹信息 |
| [GetFolderPermissions](../../aspose.email.clients.exchange.webservice/iewsclient/getfolderpermissions/)(string) | 获取文件夹权限。 |
| [GetInboxRules](../../aspose.email.clients.exchange.webservice/iewsclient/getinboxrules/#getinboxrules)() | 获取收件箱规则 |
| [GetInboxRules](../../aspose.email.clients.exchange.webservice/iewsclient/getinboxrules/#getinboxrules_1)(string) | 获取收件箱规则 |
| [GetMailboxes](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxes/)() | 列出具有 SMTP 地址的邮箱。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。 |
| [GetMailboxInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxinfo/#getmailboxinfo)() | 获取邮箱信息。 |
| [GetMailboxInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxinfo/#getmailboxinfo_1)(string) | 获取邮箱信息 |
| [GetMailboxSize](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxsize/)() | 获取邮箱大小。请注意，此操作会递归地对所有子文件夹执行，可能需要一些时间 |
| [GetMailboxSizeEx](../../aspose.email.clients.exchange.webservice/iewsclient/getmailboxsizeex/)(string) | 获取邮箱大小 请注意，此操作会递归地对所有子文件夹执行，可能需要一些时间 |
| [GetMailTips](../../aspose.email.clients.exchange.webservice/iewsclient/getmailtips/)(GetMailTipsOptions) | 获取邮件提示 |
| [GetMessageTrackingReport](../../aspose.email.clients.exchange.webservice/iewsclient/getmessagetrackingreport/)(GetMessageTrackingReportOptions) | 获取消息跟踪报告 |
| [GetServerTimeZoneIds](../../aspose.email.clients.exchange.webservice/iewsclient/getservertimezoneids/#getservertimezoneids)() | GetServerTimeZoneIds 返回在 Exchange 服务器上可用的时区 ID 信息。 |
| [GetServerTimeZoneIds](../../aspose.email.clients.exchange.webservice/iewsclient/getservertimezoneids/#getservertimezoneids_1)(IEnumerable&lt;string&gt;) | GetServerTimeZoneIds 返回在 Exchange 服务器上可用的时区 ID 信息。 |
| [GetServerTimeZoneIds](../../aspose.email.clients.exchange.webservice/iewsclient/getservertimezoneids/#getservertimezoneids_2)(params string[]) | GetServerTimeZoneIds 返回在 Exchange 服务器上可用的时区 ID 信息。 |
| [GetUMConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/getumconfiguration/)() | 检索统一消息配置 |
| [GetUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/getuserconfiguration/)(UserConfigurationName) | 获取指定的用户配置 |
| [GetVersionInfo](../../aspose.email.clients.exchange.webservice/iewsclient/getversioninfo/)() | 返回 Exchange 服务器版本信息 |
| [ImpersonateUser](../../aspose.email.clients.exchange.webservice/iewsclient/impersonateuser/)(ItemChoice, string) | 模拟该用户。 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments)() | 检索默认日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_3)(bool) | 检索默认日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_1)(MailQuery) | 检索默认日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_4)(string) | 检索指定日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_2)(MailQuery, bool) | 检索默认日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_7)(string, bool) | 检索指定日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_5)(string, MailQuery) | 检索指定日历文件夹的约会列表 |
| [ListAppointments](../../aspose.email.clients.exchange.webservice/iewsclient/listappointments/#listappointments_6)(string, MailQuery, bool) | 检索指定日历文件夹的约会列表 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_2)(int) | 检索日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_3)(int, int) | 检索日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage)(MailQuery, int) | 检索日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_6)(string, int) | 检索指定日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_1)(MailQuery, int, int) | 检索日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_7)(string, int, int) | 检索指定日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_4)(string, MailQuery, int) | 检索指定日历文件夹的约会页面 |
| [ListAppointmentsByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listappointmentsbypage/#listappointmentsbypage_5)(string, MailQuery, int, int) | 检索指定日历文件夹的约会页面 |
| [ListContacts](../../aspose.email.clients.exchange.webservice/iewsclient/listcontacts/#listcontacts)(string) | 列出服务器上指定文件夹中的联系人 |
| [ListContacts](../../aspose.email.clients.exchange.webservice/iewsclient/listcontacts/#listcontacts_1)(string, IEnumerable&lt;PropertyDescriptor&gt;) | 列出服务器上指定文件夹中的联系人 |
| [ListDelegates](../../aspose.email.clients.exchange.webservice/iewsclient/listdelegates/)(string) | 列出在指定邮箱上被授予访问权限的用户。 |
| [ListDistributionLists](../../aspose.email.clients.exchange.webservice/iewsclient/listdistributionlists/)() | 列出私有分发列表。 |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems)(string) | 检索指定文件夹中项目 URI 的列表。 |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_1)(string, MailQuery) | 检索指定文件夹中项目 URI 的列表。 |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_3)(string, string) | 检索指定文件夹中项目 URI 的列表。 |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_2)(string, MailQuery, bool) | 检索指定文件夹中项目 URI 的列表。 |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_4)(string, string, MailQuery) | 检索指定文件夹中项目 URI 的列表。 |
| [ListItems](../../aspose.email.clients.exchange.webservice/iewsclient/listitems/#listitems_5)(string, string, MailQuery, bool) | 检索指定文件夹中项目 URI 的列表。 |
| [ListMailboxes](../../aspose.email.clients.exchange.webservice/iewsclient/listmailboxes/#listmailboxes)() | 列出邮箱。 |
| [ListMailboxes](../../aspose.email.clients.exchange.webservice/iewsclient/listmailboxes/#listmailboxes_1)(string) | 请注意，此重写方法适用于 Exchange Server 2013 及更高版本。列出邮箱。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages)() | 列出收件箱文件夹中的邮件。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_1)(IEnumerable&lt;string&gt;) | 列出指定文件夹中的邮件。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_2)(string) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_7)(string, bool) | 列出指定文件夹中的消息 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_3)(string, ExchangeListMessagesOptions) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_8)(string, int) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_5)(string, MailQuery) | 列出指定文件夹中的邮件。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_4)(string, ExchangeListMessagesOptions, IEnumerable&lt;PropertyDescriptor&gt;) | 列出指定文件夹中的消息 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_9)(string, int, ExchangeListMessagesOptions) | 列出消息。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_10)(string, int, MailQuery) | 列出指定文件夹中的邮件。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_6)(string, MailQuery, bool) | 列出指定文件夹中的邮件。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_13)(string, string, bool) | 列出指定文件夹中的消息 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_12)(string, string, MailQuery) | 列出指定文件夹中的邮件。 |
| [ListMessages](../../aspose.email.clients.exchange.webservice/iewsclient/listmessages/#listmessages_11)(string, int, MailQuery, bool) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_4)(string, int) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage)(string, PageInfo) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_5)(string, int, int) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_2)(string, MailQuery, int) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_1)(string, PageInfo, ExchangeListMessagesOptions) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_6)(string, int, int, ExchangeListMessagesOptions) | 列出指定文件夹中的邮件。 |
| [ListMessagesByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesbypage/#listmessagesbypage_3)(string, MailQuery, int, int) | 列出指定文件夹中的邮件。 |
| [ListMessagesFromPublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesfrompublicfolder/#listmessagesfrompublicfolder)(ExchangeFolderInfo) | 获取公共文件夹中的邮件集合。 |
| [ListMessagesFromPublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/listmessagesfrompublicfolder/#listmessagesfrompublicfolder_1)(string) | 获取公共文件夹中的邮件集合。 |
| [ListPublicFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listpublicfolders/)() | 获取根公共文件夹中的公共文件夹集合 |
| [ListSubFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/#listsubfolders)(ExchangeFolderInfo) | 获取父项的子公共文件夹集合 |
| [ListSubFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/#listsubfolders_1)(string) | 获取父项的子文件夹集合 |
| [ListSubFolders](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfolders/#listsubfolders_2)(string, string) | 获取父项的子文件夹集合 |
| [ListSubFoldersByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/#listsubfoldersbypage_1)(string, int) | 在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。在分页周期中首次调用。 |
| [ListSubFoldersByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/#listsubfoldersbypage)(string, PageInfo) | 在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。 |
| [ListSubFoldersByPage](../../aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/#listsubfoldersbypage_2)(string, int, int) | 在给定的父文件夹中使用分页搜索指定文件夹。方法支持分页。 |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks)() | 检索默认文件夹的 Exchange 任务列表。 |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_1)(string) | 检索 Exchange 任务列表。 |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_3)(string, int) | 检索 Exchange 任务列表。 |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_2)(string, MailQuery) | 检索 Exchange 任务列表。 |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_4)(string, int, MailQuery) | 检索 Exchange 任务列表。 |
| [ListTasks](../../aspose.email.clients.exchange.webservice/iewsclient/listtasks/#listtasks_5)(string, int, MailQuery, bool) | 检索 Exchange 任务列表。 |
| [LoadContactPhoto](../../aspose.email.clients.exchange.webservice/iewsclient/loadcontactphoto/)(ContactPhoto) | 加载联系人照片的二进制数据。 |
| [MailDisablePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/maildisablepublicfolder/)(string) | 禁用公共文件夹的邮件功能。 |
| [MailEnablePublicFolder](../../aspose.email.clients.exchange.webservice/iewsclient/mailenablepublicfolder/)(string) | 启用公共文件夹的邮件功能。 |
| [MarkAllItems](../../aspose.email.clients.exchange.webservice/iewsclient/markallitems/#markallitems_2)(bool, params string[]) | 标记指定文件夹中的所有项目。 |
| [MarkAllItems](../../aspose.email.clients.exchange.webservice/iewsclient/markallitems/#markallitems)(bool, bool, IEnumerable&lt;string&gt;) | 标记指定文件夹中的所有项目。 |
| [MarkAllItems](../../aspose.email.clients.exchange.webservice/iewsclient/markallitems/#markallitems_1)(bool, bool, params string[]) | 标记指定文件夹中的所有项目。 |
| [MarkAllItemsAsRead](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasread/#markallitemsasread)() | 将收件箱文件夹中的所有项目标记为已读且不发送回执。 |
| [MarkAllItemsAsRead](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasread/#markallitemsasread_1)(IEnumerable&lt;string&gt;) | 将指定文件夹中的所有项目标记为已读且不发送回执。 |
| [MarkAllItemsAsRead](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasread/#markallitemsasread_2)(params string[]) | 将指定文件夹中的所有项目标记为已读且不发送回执。 |
| [MarkAllItemsAsUnread](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasunread/#markallitemsasunread)() | 将收件箱文件夹中的所有项目标记为未读。 |
| [MarkAllItemsAsUnread](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasunread/#markallitemsasunread_1)(IEnumerable&lt;string&gt;) | 将指定文件夹中的所有项目标记为未读。 |
| [MarkAllItemsAsUnread](../../aspose.email.clients.exchange.webservice/iewsclient/markallitemsasunread/#markallitemsasunread_2)(params string[]) | 将指定文件夹中的所有项目标记为未读。 |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_2)(bool, IEnumerable&lt;string&gt;) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_3)(bool, params string[]) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk)(bool, bool, IEnumerable&lt;string&gt;) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_1)(bool, bool, params string[]) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [MarkAsJunk](../../aspose.email.clients.exchange.webservice/iewsclient/markasjunk/#markasjunk_4)(bool, bool, IEnumerable&lt;string&gt;, out string[], out string[], out string[]) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [MoveConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/moveconversationitems/#moveconversationitems)(string, string) | 将会话项目移动到指定的目标文件夹。 |
| [MoveConversationItems](../../aspose.email.clients.exchange.webservice/iewsclient/moveconversationitems/#moveconversationitems_1)(string, string, string) | 将位于指定文件夹中的会话项目移动到指定的目标文件夹。 |
| [MoveItem](../../aspose.email.clients.exchange.webservice/iewsclient/moveitem/)(string, string) | 将项目移动到指定文件夹。 |
| [PlayOnPhone](../../aspose.email.clients.exchange.webservice/iewsclient/playonphone/)(string, string) | PlayOnPhone 操作启动外拨电话并在电话中播放消息。 |
| [RemoveHeader](../../aspose.email.clients.exchange.webservice/iewsclient/removeheader/)(string) | 在 EWS 请求中从 WebHeaderCollection 中移除 WebHeader。 |
| [Reply](../../aspose.email.clients.exchange.webservice/iewsclient/reply/)(MailMessage, ExchangeMessageInfo) | 回复发件人的消息。 |
| [ReplyAll](../../aspose.email.clients.exchange.webservice/iewsclient/replyall/)(MailMessage, ExchangeMessageInfo) | 回复发件人以及消息的所有收件人。 |
| [ResetImpersonation](../../aspose.email.clients.exchange.webservice/iewsclient/resetimpersonation/)() | 使模拟重置。 |
| [ResetSubscription](../../aspose.email.clients.exchange.webservice/iewsclient/resetsubscription/)() | 重置所有订阅 |
| [ResolveContact](../../aspose.email.clients.exchange.webservice/iewsclient/resolvecontact/)(string) | 解析模糊的邮箱名称。 |
| [ResolveContacts](../../aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/#resolvecontacts)(string) | 解析模糊的邮箱显示名称。注意：返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。 |
| [ResolveContacts](../../aspose.email.clients.exchange.webservice/iewsclient/resolvecontacts/#resolvecontacts_1)(string, ExchangeListContactsOptions) | 解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。 |
| [Restore](../../aspose.email.clients.exchange.webservice/iewsclient/restore/)(PersonalStorage, RestoreSettings) | 从给定的个人存储中恢复指定的 Exchange 文件夹。 |
| [SaveMessage](../../aspose.email.clients.exchange.webservice/iewsclient/savemessage/#savemessage)(string, Stream) | 保存该消息。 |
| [SaveMessage](../../aspose.email.clients.exchange.webservice/iewsclient/savemessage/#savemessage_1)(string, string) | 保存该消息。 |
| [Send](../../aspose.email.clients.exchange.webservice/iewsclient/send/#send)(MailMessage) | 发送指定的消息。 |
| [Send](../../aspose.email.clients.exchange.webservice/iewsclient/send/#send_1)(MailMessage, FollowUpOptions) | 发送消息。 |
| [Send](../../aspose.email.clients.exchange.webservice/iewsclient/send/#send_2)(string, string, string, string) | 发送指定的消息 |
| [SetConversationReadState](../../aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/#setconversationreadstate)(string, bool) | 将会话项的已读状态设置为指定值 |
| [SetConversationReadState](../../aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/#setconversationreadstate_1)(string, string, bool) | 将位于指定文件夹中的会话项的已读状态设置为指定值 |
| [SetReadFlag](../../aspose.email.clients.exchange.webservice/iewsclient/setreadflag/#setreadflag)(string) | 设置已读标记。 |
| [SetReadFlag](../../aspose.email.clients.exchange.webservice/iewsclient/setreadflag/#setreadflag_1)(string, bool) | 将指定的消息标记为已读。 |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_1)(string) | 检索指定文件夹中项目和子文件夹的更改。 |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder)(SyncState) | 检索指定文件夹中项目的更改。 |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_3)(string, string) | 检索指定文件夹中项目的更改。 |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_2)(string, SyncFolderType) | 检索指定文件夹中项目和子文件夹的更改。 |
| [SyncFolder](../../aspose.email.clients.exchange.webservice/iewsclient/syncfolder/#syncfolder_4)(string, string, IEnumerable&lt;string&gt;) | 检索指定文件夹中项目的更改。 |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment)(Appointment) | 更新约会。 |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment_2)(MapiCalendar) | 更新约会。 |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment_1)(Appointment, string) | 更新约会。 |
| [UpdateAppointment](../../aspose.email.clients.exchange.webservice/iewsclient/updateappointment/#updateappointment_3)(MapiCalendar, string) | 更新约会。 |
| [UpdateContact](../../aspose.email.clients.exchange.webservice/iewsclient/updatecontact/#updatecontact_1)(Contact) | 更新 Exchange 存储中的联系人项。 |
| [UpdateContact](../../aspose.email.clients.exchange.webservice/iewsclient/updatecontact/#updatecontact)(MapiContact) | 更新 Exchange 存储中的联系人项。 |
| [UpdateDelegate](../../aspose.email.clients.exchange.webservice/iewsclient/updatedelegate/)(ExchangeDelegateUser, string) | 更新被授予对指定邮箱访问权限的委托用户设置。 |
| [UpdateDelegates](../../aspose.email.clients.exchange.webservice/iewsclient/updatedelegates/)(ExchangeDelegateUserCollection, string) | 更新被授予对指定邮箱访问权限的委托用户设置。 |
| [UpdateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/updateinboxrule/#updateinboxrule)(InboxRule) | 更新指定的收件箱规则 |
| [UpdateInboxRule](../../aspose.email.clients.exchange.webservice/iewsclient/updateinboxrule/#updateinboxrule_1)(InboxRule, string) | 更新指定的收件箱规则 |
| [UpdateItems](../../aspose.email.clients.exchange.webservice/iewsclient/updateitems/)(ExchangeStreamedItem[], string) | 将指定的项目更新到邮箱中 |
| [UpdateNote](../../aspose.email.clients.exchange.webservice/iewsclient/updatenote/#updatenote)(MapiNote) | 更新指定的备注。 |
| [UpdateNote](../../aspose.email.clients.exchange.webservice/iewsclient/updatenote/#updatenote_1)(string, MapiNote) | 更新指定的备注。 |
| [UpdateNote](../../aspose.email.clients.exchange.webservice/iewsclient/updatenote/#updatenote_2)(string, MapiNote, IEnumerable&lt;PropertyDescriptor&gt;) | 更新指定的备注。 |
| [UpdateSubscription](../../aspose.email.clients.exchange.webservice/iewsclient/updatesubscription/)() | 更新订阅 |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_3)(ExchangeTask) | 更新指定的任务。 |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask)(MapiTask) | 更新指定的任务。 |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_4)(ExchangeTask, UpdateTaskOptions) | 更新指定的任务。 |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_1)(string, MapiTask) | 更新指定的任务。 |
| [UpdateTask](../../aspose.email.clients.exchange.webservice/iewsclient/updatetask/#updatetask_2)(string, MapiTask, IEnumerable&lt;PropertyDescriptor&gt;) | 更新指定的任务。 |
| [UpdateUserConfiguration](../../aspose.email.clients.exchange.webservice/iewsclient/updateuserconfiguration/)(UserConfiguration) | 更新指定的用户配置 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [CalendarFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/calendarfolderservernotifications/) | 当为 Calendar 文件夹出现指定事件类型时发生。 |
| event [ContactsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/contactsfolderservernotifications/) | 当为 Contacts 文件夹出现指定事件类型时发生。 |
| event [DeletedItemsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/deleteditemsfolderservernotifications/) | 当为 DeletedItems 文件夹出现指定事件类型时发生。 |
| event [DraftsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/draftsfolderservernotifications/) | 当为 Drafts 文件夹出现指定事件类型时发生。 |
| event [InboxFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/inboxfolderservernotifications/) | 当为 Inbox 文件夹出现指定事件类型时发生。 |
| event [ItemSent](../../aspose.email.clients.exchange.webservice/iewsclient/itemsent/) | 当项目已发送并保存在 Sent Items 文件夹时触发。 |
| event [JournalFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/journalfolderservernotifications/) | 当为 Journal 文件夹出现指定事件类型时发生。 |
| event [NotesFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/notesfolderservernotifications/) | 当为 Notes 文件夹出现指定事件类型时发生。 |
| event [OutboxFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/outboxfolderservernotifications/) | 当为 Outbox 文件夹出现指定事件类型时发生。 |
| event [RootFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/rootfolderservernotifications/) | 当为 Root 文件夹出现指定事件类型时发生。 |
| event [SentItemsFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/sentitemsfolderservernotifications/) | 当为 SentItems 文件夹出现指定事件类型时发生。 |
| event [TasksFolderServerNotifications](../../aspose.email.clients.exchange.webservice/iewsclient/tasksfolderservernotifications/) | 当为 Tasks 文件夹出现指定事件类型时发生。 |

### 另请参见

* interface [IExchangeClientBase](../../aspose.email.clients.exchange/iexchangeclientbase/)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../aspose.email.clients.exchange.webservice/)
* assembly [Aspose.Email](../../)


