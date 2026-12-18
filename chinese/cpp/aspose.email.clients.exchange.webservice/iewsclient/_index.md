---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient 类"
linktitle: "IEWSClient"
articleTitle: "IEWSClient"
second_title: "Aspose.Email for C++"
description: "表示 Exchange 客户端的接口。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange.webservice/iewsclient/
---

## IEWSClient class

**Inherits:** Aspose::Email::Clients::Exchange::IExchangeClientBase

表示 Exchange 客户端的接口。

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddHeader](./addheader/) | 向 EWS 请求中的 WebHeaderCollection 添加名称和值。 |
| [AddToDistributionList](./addtodistributionlist/) | 将成员追加到 Distribution List。 |
| [AppendMessage (5 overloads)](./appendmessage/) | 将邮件上传到 Inbox 文件夹 |
| [AppendMessages (5 overloads)](./appendmessages/) | 将邮件上传到指定的文件夹 |
| [ArchiveItem (4 overloads)](./archiveitem/) | ArchiveItem 操作将项目移动到邮箱用户的归档邮箱中。 |
| [Backup (2 overloads)](./backup/) | 备份指定文件夹的内容 |
| [CancelAppointment (6 overloads)](./cancelappointment/) | 取消约会。 |
| [CheckUserAvailability (2 overloads)](./checkuseravailability/) | 检查用户在指定时间窗口内的可用性。 |
| [CloseAccess (4 overloads)](./closeaccess/) | 关闭对指定用户的指定邮箱的访问。 |
| [CopyConversationItems (2 overloads)](./copyconversationitems/) | 将位于指定文件夹中的会话项目复制到指定的目标文件夹。 |
| [CopyItem](./copyitem/) | 将项目复制到指定文件夹 |
| [CreateAppointment (3 overloads)](./createappointment/) | 创建约会。 |
| [CreateCalendarSharingInvitationMessage](./createcalendarsharinginvitationmessage/) | 创建日历共享邀请消息。 |
| [CreateContact (2 overloads)](./createcontact/) | 在 Exchange 存储中创建联系人项。 |
| [CreateDistributionList](./createdistributionlist/) | 创建私有 Distribution List。 |
| [CreateFolder (6 overloads)](./createfolder/) | 从服务器获取指定的约会。 |
| [CreateInboxRule (2 overloads)](./createinboxrule/) | 创建指定的收件箱规则 |
| [CreateItem (2 overloads)](./createitem/) | 在默认项目文件夹中创建给定的项目。 |
| [CreateItems](./createitems/) | 在指定文件夹中创建指定的项目 |
| [CreatePublicFolder (3 overloads)](./createpublicfolder/) | 在根公共文件夹中创建指定的公共文件夹 |
| [CreateTask (2 overloads)](./createtask/) | 在默认任务文件夹中创建给定的任务。 |
| [CreateUserConfiguration](./createuserconfiguration/) | 创建指定的用户配置 |
| [DelegateAccess (3 overloads)](./delegateaccess/) | 将对指定邮箱的访问委派给指定用户。 |
| [DeleteConversationItems (2 overloads)](./deleteconversationitems/) | 删除指定会话的所有项目 |
| [DeleteDistributionList](./deletedistributionlist/) | 删除分发列表。 |
| [DeleteFolder (2 overloads)](./deletefolder/) | 删除文件夹 |
| [DeleteFolders (4 overloads)](./deletefolders/) | 删除指定的文件夹 |
| [DeleteFromDistributionList](./deletefromdistributionlist/) | 从分发列表中删除成员。 |
| [DeleteInboxRule (2 overloads)](./deleteinboxrule/) | 删除指定的收件箱规则 |
| [DeleteItem](./deleteitem/) | 删除指定的项目 |
| [DeleteItems](./deleteitems/) | 删除指定的多个项目 |
| [DeleteUserConfiguration](./deleteuserconfiguration/) | 删除指定的用户配置 |
| [DisconnectPhoneCall](./disconnectphonecall/) | 断开指定 ID 的电话呼叫。 |
| [EmptyFolder (2 overloads)](./emptyfolder/) | 清空指定的文件夹。子文件夹不会被删除；已删除的项目将移动到 DeletedItems 文件夹 |
| [ExpandDistributionList](./expanddistributionlist/) | 展开公共分发列表成员。 |
| [ExportItems](./exportitems/) | 从邮箱导出指定的项目 |
| [FetchAppointment (2 overloads)](./fetchappointment/) | 从服务器获取指定的约会。 |
| [FetchAttachment](./fetchattachment/) | 获取附件 |
| [FetchConversationMessages](./fetchconversationmessages/) | 获取指定会话的消息 |
| [FetchDistributionList](./fetchdistributionlist/) | 获取私有分发列表成员。 |
| [FetchItem (2 overloads)](./fetchitem/) | 将项目检索为 MapiMessage。 |
| [FetchMapiCalendar (2 overloads)](./fetchmapicalendar/) | 获取 MapiCalendar 对象数组。 |
| [FetchMapiMessages (2 overloads)](./fetchmapimessages/) | 获取指定的消息 |
| [FetchMapiNotes (2 overloads)](./fetchmapinotes/) | 获取 MapiNote 对象数组。 |
| [FetchMapiTasks (2 overloads)](./fetchmapitasks/) | 获取 MapiTask 对象数组。 |
| [FetchMessage (2 overloads)](./fetchmessage/) | 获取该消息。 |
| [FetchMessages (4 overloads)](./fetchmessages/) | 获取指定的消息 |
| [FetchTask](./fetchtask/) | 获取指定的任务。 |
| [FindConversations](./findconversations/) | 在指定文件夹中查找会话 |
| [FindMessageTrackingReport](./findmessagetrackingreport/) | 查找符合指定条件的邮件。 |
| [FindPeople (2 overloads)](./findpeople/) | 查找位于服务器上指定用户个人邮箱中的联系人。 |
| [FolderExists (2 overloads)](./folderexists/) | 检查指定的文件夹是否存在。 |
| [Forward](./forward/) | 转发邮件。 |
| [get_CalendarFolderEventFilter](./get_calendarfoldereventfilter/) | 指定日历文件夹的事件类型 |
| [get_ContactsFolderEventFilter](./get_contactsfoldereventfilter/) | 指定联系人文件夹的事件类型 |
| [get_CurrentCalendarFolderUri](./get_currentcalendarfolderuri/) | 获取当前日历文件夹的 URI |
| [get_DeletedItemsFolderEventFilter](./get_deleteditemsfoldereventfilter/) | 指定已删除项文件夹的事件类型 |
| [get_DraftsFolderEventFilter](./get_draftsfoldereventfilter/) | 指定草稿文件夹的事件类型 |
| [get_EnableDecompression](./get_enabledecompression/) | 获取指示是否启用解压缩的值 |
| [get_Headers](./get_headers/) | 获取在 EWS 请求中添加到 WebHeaderCollection 的名称-值对数组。 |
| [get_InboxFolderEventFilter](./get_inboxfoldereventfilter/) | 指定收件箱文件夹的事件类型 |
| [get_JournalFolderEventFilter](./get_journalfoldereventfilter/) | 指定日志文件夹的事件类型 |
| [get_MailboxInfo](./get_mailboxinfo/) | 获取邮箱信息。 |
| [get_NotesFolderEventFilter](./get_notesfoldereventfilter/) | 指定笔记文件夹的事件类型 |
| [get_NotificationsCheckInterval](./get_notificationscheckinterval/) | 定义通知检查的间隔 |
| [get_NotificationTimeout](./get_notificationtimeout/) | 定义服务器通知的超时时间 |
| [get_OutboxFolderEventFilter](./get_outboxfoldereventfilter/) | 指定发件箱文件夹的事件类型 |
| [get_ReconnectCount](./get_reconnectcount/) | 获取连接中断时的重新连接尝试次数。 |
| [get_ReturnClientRequestId](./get_returnclientrequestid/) | 获取指示客户端是否需要服务器返回请求 ID 的标志。 |
| [get_RootFolderEventFilter](./get_rootfoldereventfilter/) | 指定根文件夹的事件类型 |
| [get_SentItemsFolderEventFilter](./get_sentitemsfoldereventfilter/) | 指定已发送项文件夹的事件类型 |
| [get_ServerVersion](./get_serverversion/) | 获取有关当前 MS Exchange 版本的信息。 |
| [get_TasksFolderEventFilter](./get_tasksfoldereventfilter/) | 指定任务文件夹的事件类型 |
| [get_TimezoneId](./get_timezoneid/) | 获取时区 ID |
| [get_UseSlashAsFolderSeparator](./get_useslashasfolderseparator/) | 获取确定是否使用斜杠 '/' 作为文件夹分隔符的值。 |
| [GetCallInfo](./getcallinfo/) | 按通话 ID 检索电话呼叫信息 |
| [GetContact (4 overloads)](./getcontact/) | 根据指定标识符检索联系人信息。 |
| [GetContacts (2 overloads)](./getcontacts/) | 列出位于服务器上指定文件夹中的联系人 |
| [GetExchangeType](./getexchangetype/) | 获取有关当前 MS Exchange 版本的信息。 |
| [GetFolderInfo](./getfolderinfo/) | 获取文件夹信息。 |
| [GetFolderPermissions](./getfolderpermissions/) | 获取文件夹权限。 |
| [GetInboxRules (2 overloads)](./getinboxrules/) | 获取收件箱规则。 |
| [GetMailboxes](./getmailboxes/) | 列出具有 SMTP 地址的邮箱。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。 |
| [GetMailboxInfo (2 overloads)](./getmailboxinfo/) | 获取邮箱信息。 |
| [GetMailboxSize](./getmailboxsize/) | 获取邮箱的大小。请注意，此操作会递归地对所有子文件夹执行，可能需要一些时间。 |
| [GetMailboxSizeEx](./getmailboxsizeex/) | 获取邮箱的大小，请注意，此操作会递归地对所有子文件夹执行，可能需要一些时间。 |
| [GetMailTips](./getmailtips/) | 获取邮件提示。 |
| [GetMessageTrackingReport](./getmessagetrackingreport/) | 获取消息跟踪报告。 |
| [GetServerTimeZoneIds (3 overloads)](./getservertimezoneids/) | GetServerTimeZoneIds 返回在 Exchange 服务器上可用的时区 ID 信息。 |
| [GetUMConfiguration](./getumconfiguration/) | 检索统一消息配置。 |
| [GetUserConfiguration](./getuserconfiguration/) | 获取指定的用户配置。 |
| [GetVersionInfo](./getversioninfo/) | 返回 Exchange 服务器版本信息 |
| [ImpersonateUser](./impersonateuser/) | 模拟该用户。 |
| [ListAppointments (8 overloads)](./listappointments/) | 检索默认日历文件夹的约会列表。 |
| [ListAppointmentsByPage (8 overloads)](./listappointmentsbypage/) | 检索日历文件夹的约会页面。 |
| [ListContacts (2 overloads)](./listcontacts/) | 列出位于服务器上指定文件夹中的联系人 |
| [ListDelegates](./listdelegates/) | 列出被授予对指定邮箱访问权限的用户。 |
| [ListDistributionLists](./listdistributionlists/) | 列出私有分发列表。 |
| [ListItems (6 overloads)](./listitems/) | 检索指定文件夹中项目 URI 的列表。 |
| [ListMailboxes (2 overloads)](./listmailboxes/) | 列出邮箱。 |
| [ListMessages (14 overloads)](./listmessages/) | 列出收件箱文件夹中的消息。 |
| [ListMessagesByPage (7 overloads)](./listmessagesbypage/) | 列出指定文件夹中的消息。 |
| [ListMessagesFromPublicFolder (2 overloads)](./listmessagesfrompublicfolder/) | 获取公共文件夹中的消息集合。 |
| [ListPublicFolders](./listpublicfolders/) | 从根公共文件夹获取公共文件夹集合 |
| [ListSubFolders (3 overloads)](./listsubfolders/) | 从父文件夹获取子公共文件夹集合 |
| [ListSubFoldersByPage (3 overloads)](./listsubfoldersbypage/) | 在给定的父文件夹中分页搜索指定的文件夹。该方法支持分页，并在分页循环的首次调用时执行。 |
| [ListTasks (6 overloads)](./listtasks/) | 检索默认文件夹的 Exchange 任务列表。 |
| [LoadContactPhoto](./loadcontactphoto/) | 加载联系人照片的二进制数据 |
| [MailDisablePublicFolder](./maildisablepublicfolder/) | 禁用公共文件夹的 Mail-disable |
| [MailEnablePublicFolder](./mailenablepublicfolder/) | 启用公共文件夹的 Mail-enable |
| [MarkAllItems (3 overloads)](./markallitems/) | 标记指定文件夹中的所有项目。 |
| [MarkAllItemsAsRead (3 overloads)](./markallitemsasread/) | 将收件箱文件夹中的所有项目标记为已读且不发送回执。 |
| [MarkAllItemsAsUnread (3 overloads)](./markallitemsasunread/) | 将收件箱文件夹中的所有项目标记为未读。 |
| [MarkAsJunk (5 overloads)](./markasjunk/) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发送者。 |
| [MoveConversationItems (2 overloads)](./moveconversationitems/) | 将位于指定文件夹中的会话项目移动到指定的目标文件夹。 |
| [MoveItem](./moveitem/) | 将项目移动到指定文件夹。 |
| [PlayOnPhone](./playonphone/) | PlayOnPhone 操作发起外拨电话并通过电话播放消息。 |
| [RemoveHeader](./removeheader/) | 从 EWS 请求的 WebHeaderCollection 中移除 WebHeader。 |
| [Reply](./reply/) | 回复发件人的消息。 |
| [ReplyAll](./replyall/) | 回复发件人及消息的所有收件人。 |
| [ResetImpersonation](./resetimpersonation/) | 执行冒充重置。 |
| [ResetSubscription](./resetsubscription/) | 重置所有订阅。 |
| [ResolveContact](./resolvecontact/) | 解析模糊的邮箱名称。 |
| [ResolveContacts (2 overloads)](./resolvecontacts/) | 解析模糊的邮箱显示名称。注意：返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。 |
| [Restore](./restore/) | 从给定的个人存储中恢复指定的 Exchange 文件夹。 |
| [SaveMessage (2 overloads)](./savemessage/) | 保存该消息。 |
| [Send (3 overloads)](./send/) | 发送指定的消息。 |
| [set_CalendarFolderEventFilter](./set_calendarfoldereventfilter/) | 指定日历文件夹的事件类型 |
| [set_ContactsFolderEventFilter](./set_contactsfoldereventfilter/) | 指定联系人文件夹的事件类型 |
| [set_CurrentCalendarFolderUri](./set_currentcalendarfolderuri/) | 设置当前日历文件夹的 URI。 |
| [set_DeletedItemsFolderEventFilter](./set_deleteditemsfoldereventfilter/) | 指定已删除项文件夹的事件类型 |
| [set_DraftsFolderEventFilter](./set_draftsfoldereventfilter/) | 指定草稿文件夹的事件类型 |
| [set_EnableDecompression](./set_enabledecompression/) | 设置指示是否启用解压缩的值。 |
| [set_InboxFolderEventFilter](./set_inboxfoldereventfilter/) | 指定收件箱文件夹的事件类型 |
| [set_JournalFolderEventFilter](./set_journalfoldereventfilter/) | 指定日志文件夹的事件类型 |
| [set_NotesFolderEventFilter](./set_notesfoldereventfilter/) | 指定笔记文件夹的事件类型 |
| [set_NotificationsCheckInterval](./set_notificationscheckinterval/) | 定义通知检查的间隔 |
| [set_NotificationTimeout](./set_notificationtimeout/) | 定义服务器通知的超时时间 |
| [set_OutboxFolderEventFilter](./set_outboxfoldereventfilter/) | 指定发件箱文件夹的事件类型 |
| [set_ReconnectCount](./set_reconnectcount/) | 设置连接中断时的重新连接尝试次数。 |
| [set_ReturnClientRequestId](./set_returnclientrequestid/) | 设置标志以指示客户端是否需要服务器返回请求 ID。 |
| [set_RootFolderEventFilter](./set_rootfoldereventfilter/) | 指定根文件夹的事件类型 |
| [set_SentItemsFolderEventFilter](./set_sentitemsfoldereventfilter/) | 指定已发送项文件夹的事件类型 |
| [set_TasksFolderEventFilter](./set_tasksfoldereventfilter/) | 指定任务文件夹的事件类型 |
| [set_TimezoneId](./set_timezoneid/) | 设置时区 ID。 |
| [set_UseSlashAsFolderSeparator](./set_useslashasfolderseparator/) | 设置决定是否使用斜杠 '/' 作为文件夹分隔符的值。 |
| [SetConversationReadState (2 overloads)](./setconversationreadstate/) | 将对话项的已读状态设置为指定值 |
| [SetReadFlag (2 overloads)](./setreadflag/) | 设置已读标志。 |
| [SyncFolder (5 overloads)](./syncfolder/) | 检索指定文件夹中项目的更改。 |
| [UpdateAppointment (4 overloads)](./updateappointment/) | 更新约会。 |
| [UpdateContact (2 overloads)](./updatecontact/) | 更新 Exchange 存储中的联系人项。 |
| [UpdateDelegate](./updatedelegate/) | 更新已获准访问指定邮箱的委托用户设置。 |
| [UpdateDelegates](./updatedelegates/) | 更新已获准访问指定邮箱的委托用户设置。 |
| [UpdateInboxRule (2 overloads)](./updateinboxrule/) | 更新指定的收件箱规则 |
| [UpdateItems](./updateitems/) | 将指定项目更新到邮箱中 |
| [UpdateNote (3 overloads)](./updatenote/) | 更新指定的笔记。 |
| [UpdateSubscription](./updatesubscription/) | 更新订阅 |
| [UpdateTask (5 overloads)](./updatetask/) | 更新指定的任务。 |
| [UpdateUserConfiguration](./updateuserconfiguration/) | 更新指定的用户配置 |
| [CalendarFolderServerNotifications](./calendarfolderservernotifications/) | 当日历文件夹出现指定事件类型时触发。 |
| [ContactsFolderServerNotifications](./contactsfolderservernotifications/) | 当联系人文件夹出现指定事件类型时触发。 |
| [DeletedItemsFolderServerNotifications](./deleteditemsfolderservernotifications/) | 当已删除项目文件夹出现指定事件类型时触发。 |
| [DraftsFolderServerNotifications](./draftsfolderservernotifications/) | 当草稿文件夹出现指定事件类型时触发。 |
| [InboxFolderServerNotifications](./inboxfolderservernotifications/) | 当收件箱文件夹出现指定事件类型时触发。 |
| [ItemSent](./itemsent/) | 当项目已发送并保存在已发送项目文件夹时触发。 |
| [JournalFolderServerNotifications](./journalfolderservernotifications/) | 当日志文件夹出现指定事件类型时触发。 |
| [NotesFolderServerNotifications](./notesfolderservernotifications/) | 当笔记文件夹出现指定事件类型时触发。 |
| [OutboxFolderServerNotifications](./outboxfolderservernotifications/) | 当发件箱文件夹出现指定事件类型时触发。 |
| [RootFolderServerNotifications](./rootfolderservernotifications/) | 当根文件夹出现指定事件类型时触发。 |
| [SentItemsFolderServerNotifications](./sentitemsfolderservernotifications/) | 当已发送项目文件夹出现指定事件类型时触发。 |
| [TasksFolderServerNotifications](./tasksfolderservernotifications/) | 当任务文件夹出现指定事件类型时触发。 |

