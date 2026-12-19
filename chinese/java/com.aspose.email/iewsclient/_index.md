---
title: "IEWSClient"
second_title: "Aspose.Email for Java API 参考"
description: "表示 Exchange 客户端的接口。"
type: docs
weight: 777
url: /zh/java/com.aspose.email/iewsclient/
---

**All Implemented Interfaces:**
[com.aspose.email.IExchangeClientBase](../../com.aspose.email/iexchangeclientbase)
```
public interface IEWSClient extends IExchangeClientBase
```

表示 Exchange 客户端的接口。
## 方法

| 方法 | 描述 |
| --- | --- |
| [addHeader(String name, String value)](#addHeader-java.lang.String-java.lang.String-) | 在 EWS 请求中向 WebHeaderCollection 添加名称和值。 |
| [addToDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)](#addToDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-) | 将成员追加到通讯组列表。 |
| [appendMapiMessages(String folderUri, Iterable<MapiMessage> messages)](#appendMapiMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MapiMessage--) | 将 MAPI 消息上传到指定文件夹 |
| [appendMessage(MailMessage message)](#appendMessage-com.aspose.email.MailMessage-) | 将邮件消息上传到收件箱文件夹 |
| [appendMessage(MapiMessage mapiMessage)](#appendMessage-com.aspose.email.MapiMessage-) | 将邮件消息上传到指定文件夹 |
| [appendMessage(MapiMessage mapiMessage, boolean markAsSent)](#appendMessage-com.aspose.email.MapiMessage-boolean-) | 将邮件消息上传到指定文件夹 |
| [appendMessage(String folderUri, MailMessage message)](#appendMessage-java.lang.String-com.aspose.email.MailMessage-) | 将邮件消息上传到指定文件夹 |
| [appendMessage(String folder, MapiMessage mapiMessage, boolean markAsSent)](#appendMessage-java.lang.String-com.aspose.email.MapiMessage-boolean-) | 将邮件消息上传到指定文件夹 |
| [appendMessages(MailMessage[] messages)](#appendMessages-com.aspose.email.MailMessage...-) | 将邮件消息上传到指定文件夹 |
| [appendMessages(Iterable<MailMessage> messages)](#appendMessages-java.lang.Iterable-com.aspose.email.MailMessage--) | 将邮件消息上传到指定文件夹 |
| [appendMessages(String folderUri, MailMessage[] messages)](#appendMessages-java.lang.String-com.aspose.email.MailMessage...-) | 将邮件消息上传到指定文件夹 |
| [appendMessages(String folderUri, Iterable<MailMessage> messages)](#appendMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MailMessage--) | 将邮件消息上传到指定文件夹 |
| [archiveItem(String sourceFolderUri, Appointment appointment)](#archiveItem-java.lang.String-com.aspose.email.Appointment-) | ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [archiveItem(String sourceFolderUri, ExchangeTask task)](#archiveItem-java.lang.String-com.aspose.email.ExchangeTask-) | ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [archiveItem(String sourceFolderUri, MapiMessageItemBase item)](#archiveItem-java.lang.String-com.aspose.email.MapiMessageItemBase-) | ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [archiveItem(String sourceFolderUri, String uniqueId)](#archiveItem-java.lang.String-java.lang.String-) | ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。 |
| [backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-) | 备份指定文件夹的内容 |
| [backup(ExchangeFolderInfoCollection folders, String fileName, int options)](#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-) | 备份指定文件夹的内容 |
| [cancelAppointment(Appointment appointment)](#cancelAppointment-com.aspose.email.Appointment-) | 取消约会。 |
| [cancelAppointment(Appointment appointment, String folderUri)](#cancelAppointment-com.aspose.email.Appointment-java.lang.String-) | 取消约会。 |
| [cancelAppointment(MapiCalendar appointment)](#cancelAppointment-com.aspose.email.MapiCalendar-) | 取消约会。 |
| [cancelAppointment(MapiCalendar appointment, String folderUri)](#cancelAppointment-com.aspose.email.MapiCalendar-java.lang.String-) | 取消约会。 |
| [cancelAppointment(String uniqueId)](#cancelAppointment-java.lang.String-) | 取消组织者日历上的已存在会议。 |
| [cancelAppointment(String uniqueId, String folderUri)](#cancelAppointment-java.lang.String-java.lang.String-) | 取消组织者日历上的已存在会议。 |
| [checkUserAvailability(System.Collections.Specialized.StringCollection users, DateRange timeWindow)](#checkUserAvailability-com.aspose.ms.System.Collections.Specialized.StringCollection-com.aspose.email.DateRange-) | 检查用户在指定时间窗口内的可用性。 |
| [checkUserAvailability(String user, DateRange timeWindow)](#checkUserAvailability-java.lang.String-com.aspose.email.DateRange-) | 检查用户在指定时间窗口内的可用性。 |
| [closeAccess(ExchangeDelegateUser delegateUser, String mailbox)](#closeAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-) | 关闭对指定用户的指定邮箱的访问。 |
| [closeAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)](#closeAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-) | 关闭对指定用户的指定邮箱的访问。 |
| [closeAccess(ExchangeFolderUserInfo userInfo, String mailbox)](#closeAccess-com.aspose.email.ExchangeFolderUserInfo-java.lang.String-) | 关闭对指定用户的指定邮箱的访问。 |
| [closeAccess(String delegateSmtpAddress, String mailbox)](#closeAccess-java.lang.String-java.lang.String-) | 关闭对指定用户的指定邮箱的访问。 |
| [copyConversationItems(String conversationId, String destinationFolderId)](#copyConversationItems-java.lang.String-java.lang.String-) | 将会话项复制到指定的目标文件夹 |
| [copyConversationItems(String conversationId, String contextFolderId, String destinationFolderId)](#copyConversationItems-java.lang.String-java.lang.String-java.lang.String-) | 将位于指定文件夹中的会话项复制到指定的目标文件夹 |
| [copyItem(String itemUri, String destinationFolderUri)](#copyItem-java.lang.String-java.lang.String-) | 将项目复制到指定文件夹 |
| [createAppointment(Appointment appointment)](#createAppointment-com.aspose.email.Appointment-) | 创建约会。 |
| [createAppointment(Appointment appointment, String folderUri)](#createAppointment-com.aspose.email.Appointment-java.lang.String-) | 创建约会。 |
| [createAppointment(MapiCalendar appointment, String folderUri, boolean suppressInvitations)](#createAppointment-com.aspose.email.MapiCalendar-java.lang.String-boolean-) | 创建约会。 |
| [createCalendarSharingInvitationMessage(String recipient)](#createCalendarSharingInvitationMessage-java.lang.String-) | 创建日历共享邀请消息。 |
| [createContact(Contact contact)](#createContact-com.aspose.email.Contact-) | 在 Exchange 存储中创建联系人项。 |
| [createContact(String folderUri, Contact contact)](#createContact-java.lang.String-com.aspose.email.Contact-) | 在指定文件夹中创建联系人项。 |
| [createDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)](#createDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-) | 创建私有分发列表。 |
| [createFolder(String name)](#createFolder-java.lang.String-) | 在根文件夹中创建新文件夹。 |
| [createFolder(String name, int folderType)](#createFolder-java.lang.String-int-) | 在根文件夹中创建新文件夹。 |
| [createFolder(String parentFolderUri, String name)](#createFolder-java.lang.String-java.lang.String-) | 在指定的父文件夹中创建具有指定名称的新文件夹。 |
| [createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)](#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-) | 创建新文件夹 |
| [createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions, String folderClass)](#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-java.lang.String-) | 创建新文件夹 |
| [createFolder(String parentFolderUri, String name, int folderType)](#createFolder-java.lang.String-java.lang.String-int-) | 创建新文件夹 |
| [createInboxRule(InboxRule rule)](#createInboxRule-com.aspose.email.InboxRule-) | 创建指定的收件箱规则 |
| [createInboxRule(InboxRule rule, String mailbox)](#createInboxRule-com.aspose.email.InboxRule-java.lang.String-) | 创建指定的收件箱规则 |
| [createItem(MapiMessageItemBase item)](#createItem-com.aspose.email.MapiMessageItemBase-) | 在默认项目文件夹中创建给定的项目。 |
| [createItem(String folderUri, MapiMessageItemBase item)](#createItem-java.lang.String-com.aspose.email.MapiMessageItemBase-) | 在指定文件夹中创建给定的项目。 |
| [createItems(ExchangeStreamedItem[] items, String parentFolderUri)](#createItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-) | 在指定文件夹中创建指定的项目。 |
| [createPublicFolder(String name, ExchangeFolderPermissionCollection permissions)](#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-) | 在根公共文件夹中创建指定的公共文件夹 |
| [createPublicFolder(String name, ExchangeFolderPermissionCollection permissions, int folderType)](#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-int-) | 在根公共文件夹中创建指定的公共文件夹 |
| [createPublicFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)](#createPublicFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-) | 在根公共文件夹中创建指定的公共文件夹 |
| [createTask(ExchangeTask task)](#createTask-com.aspose.email.ExchangeTask-) | 在默认任务文件夹中创建给定的任务。 |
| [createTask(String folder, ExchangeTask task)](#createTask-java.lang.String-com.aspose.email.ExchangeTask-) | 在指定的文件夹中创建给定的任务。 |
| [createUserConfiguration(UserConfiguration userConfiguration)](#createUserConfiguration-com.aspose.email.UserConfiguration-) | 创建指定的用户配置 |
| [delegateAccess(ExchangeDelegateUser delegateUser, String mailbox)](#delegateAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-) | 将对指定邮箱的访问委派给指定的用户。 |
| [delegateAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)](#delegateAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-) | 将对邮箱的访问委派给指定的用户。 |
| [delegateAccess(String delegateSmtpAddress, int permissionLevel, String mailbox)](#delegateAccess-java.lang.String-int-java.lang.String-) | 将对主要邮箱的访问委派给指定的用户。 |
| [deleteConversationItems(String conversationId)](#deleteConversationItems-java.lang.String-) | 删除指定会话的所有项目 |
| [deleteConversationItems(String conversationId, String contextFolderId)](#deleteConversationItems-java.lang.String-java.lang.String-) | 删除位于指定文件夹中的会话项目 |
| [deleteDistributionList(ExchangeDistributionList distributionList, boolean deletePermanently)](#deleteDistributionList-com.aspose.email.ExchangeDistributionList-boolean-) | 删除通讯组列表。 |
| [deleteFolder(String folderUri)](#deleteFolder-java.lang.String-) | 删除文件夹。 |
| [deleteFolder(String folderUri, boolean deletePermanently)](#deleteFolder-java.lang.String-boolean-) | 删除文件夹。 |
| [deleteFolders(ExchangeFolderInfoCollection folders)](#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-) | 删除指定的文件夹。 |
| [deleteFolders(ExchangeFolderInfoCollection folders, boolean deletePermanently)](#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-boolean-) | 删除指定的文件夹。 |
| [deleteFolders(System.Collections.Specialized.StringCollection folderUris)](#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 删除指定的文件夹。 |
| [deleteFolders(System.Collections.Specialized.StringCollection folderUris, boolean deletePermanently)](#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-boolean-) | 删除文件夹。 |
| [deleteFromDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)](#deleteFromDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-) | 从通讯组列表中删除成员。 |
| [deleteInboxRule(String ruleId)](#deleteInboxRule-java.lang.String-) | 删除指定的收件箱规则。 |
| [deleteInboxRule(String ruleId, String mailbox)](#deleteInboxRule-java.lang.String-java.lang.String-) | 删除指定的收件箱规则。 |
| [deleteItem(String itemUri, DeletionOptions options)](#deleteItem-java.lang.String-com.aspose.email.DeletionOptions-) | 删除指定的项目 |
| [deleteItems(Iterable<String> itemUris, DeletionOptions options)](#deleteItems-java.lang.Iterable-java.lang.String--com.aspose.email.DeletionOptions-) | 删除指定的项目 |
| [deleteUserConfiguration(UserConfigurationName userConfigurationName)](#deleteUserConfiguration-com.aspose.email.UserConfigurationName-) | 删除指定的用户配置。 |
| [disconnectPhoneCall(String callId)](#disconnectPhoneCall-java.lang.String-) | 断开由 ID 指定的电话呼叫。 |
| [emptyFolder(String folderUri)](#emptyFolder-java.lang.String-) | 清空指定的文件夹。 |
| [emptyFolder(String folderUri, int options)](#emptyFolder-java.lang.String-int-) | 清空指定的文件夹 |
| [expandDistributionList(MailAddress mailAddress)](#expandDistributionList-com.aspose.email.MailAddress-) | 展开公共通讯组列表成员。 |
| [exportItems(String[] itemIds)](#exportItems-java.lang.String...-) | 从邮箱导出指定的项目 |
| [fetchAppointment(String appointmentUri)](#fetchAppointment-java.lang.String-) | 从服务器获取指定的约会。 |
| [fetchAppointment(String appointmentUri, String folderUri)](#fetchAppointment-java.lang.String-java.lang.String-) | 从服务器获取指定的约会。 |
| [fetchAttachment(String attachmentUri)](#fetchAttachment-java.lang.String-) | 获取附件 |
| [fetchContact(String contactUri)](#fetchContact-java.lang.String-) | 获取 [MapiContact](../../com.aspose.email/mapicontact) 对象 |
| [fetchContact(String contactUri, Iterable<PropertyDescriptor> customProperties)](#fetchContact-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiContact](../../com.aspose.email/mapicontact) 对象 |
| [fetchConversationMessages(String conversationId)](#fetchConversationMessages-java.lang.String-) | 获取指定的会话消息 |
| [fetchDistributionList(ExchangeDistributionList distributionList)](#fetchDistributionList-com.aspose.email.ExchangeDistributionList-) | 获取私人通讯组列表成员。 |
| [fetchItem(String uri)](#fetchItem-java.lang.String-) | 检索带有附件的完整项目。 |
| [fetchItem(String uri, Iterable<PropertyDescriptor> extendedProperties)](#fetchItem-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 检索带有附件的完整项目。 |
| [fetchMapiCalendar(Iterable<String> calendarUris)](#fetchMapiCalendar-java.lang.Iterable-java.lang.String--) | 获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象的数组。 |
| [fetchMapiCalendar(Iterable<String> calendarUris, Iterable<PropertyDescriptor> customProperties)](#fetchMapiCalendar-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象的数组。 |
| [fetchMapiCalendar(String calendarUri)](#fetchMapiCalendar-java.lang.String-) | 获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象。 |
| [fetchMapiCalendar(String calendarUri, Iterable<PropertyDescriptor> customProperties)](#fetchMapiCalendar-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象。 |
| [fetchMapiMessage(String uri)](#fetchMapiMessage-java.lang.String-) | 获取指定的消息 |
| [fetchMapiMessage(String uri, Iterable<PropertyDescriptor> extendedProperties)](#fetchMapiMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取指定的消息 |
| [fetchMapiMessages(Iterable<String> uris)](#fetchMapiMessages-java.lang.Iterable-java.lang.String--) | 获取指定的消息 |
| [fetchMapiMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)](#fetchMapiMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取指定的消息 |
| [fetchMapiNote(String noteUri)](#fetchMapiNote-java.lang.String-) | 获取 [MapiNote](../../com.aspose.email/mapinote) 对象。 |
| [fetchMapiNote(String noteUri, Iterable<PropertyDescriptor> customProperties)](#fetchMapiNote-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiNote](../../com.aspose.email/mapinote) 对象。 |
| [fetchMapiNotes(Iterable<String> noteUris)](#fetchMapiNotes-java.lang.Iterable-java.lang.String--) | 获取 [MapiNote](../../com.aspose.email/mapinote) 对象的数组。 |
| [fetchMapiNotes(Iterable<String> noteUris, Iterable<PropertyDescriptor> customProperties)](#fetchMapiNotes-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiNote](../../com.aspose.email/mapinote) 对象的数组。 |
| [fetchMapiTask(String taskUri)](#fetchMapiTask-java.lang.String-) | 获取 [MapiTask](../../com.aspose.email/mapitask) 对象。 |
| [fetchMapiTask(String taskUri, Iterable<PropertyDescriptor> customProperties)](#fetchMapiTask-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiTask](../../com.aspose.email/mapitask) 对象。 |
| [fetchMapiTasks(Iterable<String> taskUris)](#fetchMapiTasks-java.lang.Iterable-java.lang.String--) | 获取 [MapiTask](../../com.aspose.email/mapitask) 对象的数组。 |
| [fetchMapiTasks(Iterable<String> taskUris, Iterable<PropertyDescriptor> customProperties)](#fetchMapiTasks-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取 [MapiTask](../../com.aspose.email/mapitask) 对象的数组。 |
| [fetchMessage(String messageUri)](#fetchMessage-java.lang.String-) | 获取该消息。 |
| [fetchMessage(String messageUri, Iterable<PropertyDescriptor> extendedProperties)](#fetchMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 从服务器获取该消息 |
| [fetchMessages(ExchangeMessageInfoCollection messageInfos)](#fetchMessages-com.aspose.email.ExchangeMessageInfoCollection-) | 获取指定的消息 |
| [fetchMessages(System.Collections.Specialized.StringCollection messageUris)](#fetchMessages-com.aspose.ms.System.Collections.Specialized.StringCollection-) | 获取指定的消息 |
| [fetchMessages(Iterable<String> uris)](#fetchMessages-java.lang.Iterable-java.lang.String--) | 获取指定的消息 |
| [fetchMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)](#fetchMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 获取指定的消息 |
| [fetchTask(String taskUri)](#fetchTask-java.lang.String-) | 获取指定的任务。 |
| [findConversations(String folderId)](#findConversations-java.lang.String-) | 在指定文件夹中查找会话 |
| [findMessageTrackingReport(FindMessageTrackingReportOptions options)](#findMessageTrackingReport-com.aspose.email.FindMessageTrackingReportOptions-) | 查找符合指定条件的消息。 |
| [findPeople(String folderUri, MailQuery query, int maxNumberOfItems)](#findPeople-java.lang.String-com.aspose.email.MailQuery-int-) | 在服务器上查找位于指定用户个人邮箱中的联系人。 |
| [findPeople(String queryString, int maxNumberOfItems)](#findPeople-java.lang.String-int-) | 在服务器上查找位于全局地址列表 (GAL) 中的联系人。 |
| [folderExists(String parentFolderUri, String folderName)](#folderExists-java.lang.String-java.lang.String-) | 检查指定的文件夹是否存在。 |
| [folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)](#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---) | 检查指定的文件夹是否存在。 |
| [forward(MailMessage message, ExchangeMessageInfo referencedMessage)](#forward-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-) | 转发一条消息。 |
| [forward(MailMessage message, String referencedUri)](#forward-com.aspose.email.MailMessage-java.lang.String-) | 转发一条消息。 |
| [getCalendarFolderEventFilter()](#getCalendarFolderEventFilter--) | 指定日历文件夹的事件类型 |
| [getCallInfo(String callId)](#getCallInfo-java.lang.String-) | 通过呼叫 ID 检索电话信息 |
| [getContact(ObjectIdentifier contactId)](#getContact-com.aspose.email.ObjectIdentifier-) | 根据指定标识符检索联系人信息。 |
| [getContact(ObjectIdentifier contactId, int options)](#getContact-com.aspose.email.ObjectIdentifier-int-) | 根据指定标识符检索联系人信息。 |
| [getContact(String contactId)](#getContact-java.lang.String-) | 根据指定标识符检索联系人信息。 |
| [getContact(String contactId, int options)](#getContact-java.lang.String-int-) | 根据指定标识符检索联系人信息。 |
| [getContacts(String folder)](#getContacts-java.lang.String-) | 列出位于服务器上指定文件夹中的联系人 |
| [getContacts(String folder, int options)](#getContacts-java.lang.String-int-) | 列出位于服务器上指定文件夹中的联系人 |
| [getContactsFolderEventFilter()](#getContactsFolderEventFilter--) | 指定联系人文件夹的事件类型 |
| [getCurrentCalendarFolderUri()](#getCurrentCalendarFolderUri--) | 获取或设置当前日历文件夹的 URI |
| [getDeletedItemsFolderEventFilter()](#getDeletedItemsFolderEventFilter--) | 指定已删除项目文件夹的事件类型 |
| [getDraftsFolderEventFilter()](#getDraftsFolderEventFilter--) | 指定草稿文件夹的事件类型 |
| [getEnableDecompression()](#getEnableDecompression--) | 获取或设置指示是否启用解压缩的值 |
| [getExchangeType()](#getExchangeType--) | 获取有关当前 MS Exchange 版本的信息。 |
| [getFolderInfo(String folder)](#getFolderInfo-java.lang.String-) | 获取文件夹信息 |
| [getFolderPermissions(String folderUrl)](#getFolderPermissions-java.lang.String-) | 获取文件夹权限。 |
| [getHeaders()](#getHeaders--) | 获取在 EWS 请求中添加到 WebHeaderCollection 的名称-值对数组。 |
| [getInboxFolderEventFilter()](#getInboxFolderEventFilter--) | 指定收件箱文件夹的事件类型 |
| [getInboxRules()](#getInboxRules--) | 获取收件箱规则 |
| [getInboxRules(String mailbox)](#getInboxRules-java.lang.String-) | 获取收件箱规则 |
| [getJournalFolderEventFilter()](#getJournalFolderEventFilter--) | 指定日志文件夹的事件类型 |
| [getLogFileName()](#getLogFileName--) | 获取或设置日志文件名 |
| [getMailTips(GetMailTipsOptions options)](#getMailTips-com.aspose.email.GetMailTipsOptions-) | 获取邮件提示 |
| [getMailboxInfo()](#getMailboxInfo--) | 获取邮箱信息。 |
| [getMailboxInfo(String mailbox)](#getMailboxInfo-java.lang.String-) | 获取邮箱信息 |
| [getMailboxSize()](#getMailboxSize--) | 获取邮箱大小。 |
| [getMailboxSize(String mailbox)](#getMailboxSize-java.lang.String-) | 获取邮箱大小 |
| [getMailboxSizeEx(String folderUri)](#getMailboxSizeEx-java.lang.String-) | 获取邮箱大小。请注意，此操作会递归地对所有子文件夹执行，可能需要一些时间。 |
| [getMailboxUri()](#getMailboxUri--) | 获取或设置邮箱 URI。 |
| [getMailboxes()](#getMailboxes--) | 列出具有 SMTP 地址的邮箱。 |
| [getMessageTrackingReport(GetMessageTrackingReportOptions options)](#getMessageTrackingReport-com.aspose.email.GetMessageTrackingReportOptions-) | 获取消息跟踪报告 |
| [getNotesFolderEventFilter()](#getNotesFolderEventFilter--) | 指定笔记文件夹的事件类型 |
| [getNotificationTimeout()](#getNotificationTimeout--) | 定义服务器通知的超时时间 |
| [getNotificationsCheckInterval()](#getNotificationsCheckInterval--) | 定义通知检查的间隔 |
| [getOutboxFolderEventFilter()](#getOutboxFolderEventFilter--) | 指定发件箱文件夹的事件类型 |
| [getReconnectCount()](#getReconnectCount--) | 获取或设置连接中断时的重新连接尝试次数。 |
| [getReturnClientRequestId()](#getReturnClientRequestId--) | 获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。 |
| [getRootFolderEventFilter()](#getRootFolderEventFilter--) | 指定根文件夹的事件类型 |
| [getSentItemsFolderEventFilter()](#getSentItemsFolderEventFilter--) | 指定已发送项目文件夹的事件类型 |
| [getServerTimeZoneIds()](#getServerTimeZoneIds--) | GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区 ID 信息。 |
| [getServerTimeZoneIds(Iterable<String> timeZoneIds)](#getServerTimeZoneIds-java.lang.Iterable-java.lang.String--) | GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区 ID 信息。 |
| [getServerTimeZoneIds(String[] timeZoneIds)](#getServerTimeZoneIds-java.lang.String...-) | GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区 ID 信息。 |
| [getServerVersion()](#getServerVersion--) | 获取有关当前 MS Exchange 版本的信息。 |
| [getTasksFolderEventFilter()](#getTasksFolderEventFilter--) | 指定任务文件夹的事件类型 |
| [getTimezoneId()](#getTimezoneId--) | 获取或设置时区标识 |
| [getUMConfiguration()](#getUMConfiguration--) | 检索统一消息配置 |
| [getUseDateInLogFileName()](#getUseDateInLogFileName--) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [getUseSlashAsFolderSeparator()](#getUseSlashAsFolderSeparator--) | 获取或设置决定是否使用斜杠 '/' 作为文件夹分隔符的值。 |
| [getUserConfiguration(UserConfigurationName userConfigurationName)](#getUserConfiguration-com.aspose.email.UserConfigurationName-) | 获取指定的用户配置 |
| [getVersionInfo()](#getVersionInfo--) | 返回 Exchange 服务器版本信息 |
| [impersonateUser(int valueType, String value)](#impersonateUser-int-java.lang.String-) | 模拟该用户。 |
| [listAppointments()](#listAppointments--) | 检索默认日历文件夹的约会列表 |
| [listAppointments(boolean recursive)](#listAppointments-boolean-) | 检索默认日历文件夹的约会列表 |
| [listAppointments(MailQuery query)](#listAppointments-com.aspose.email.MailQuery-) | 检索默认日历文件夹的约会列表 |
| [listAppointments(MailQuery query, boolean recursive)](#listAppointments-com.aspose.email.MailQuery-boolean-) | 检索默认日历文件夹的约会列表 |
| [listAppointments(String folderUri)](#listAppointments-java.lang.String-) | 检索指定日历文件夹的约会列表 |
| [listAppointments(String folderUri, boolean recursive)](#listAppointments-java.lang.String-boolean-) | 检索指定日历文件夹的约会列表 |
| [listAppointments(String folderUri, MailQuery query)](#listAppointments-java.lang.String-com.aspose.email.MailQuery-) | 检索指定日历文件夹的约会列表 |
| [listAppointments(String folderUri, MailQuery query, boolean recursive)](#listAppointments-java.lang.String-com.aspose.email.MailQuery-boolean-) | 检索指定日历文件夹的约会列表 |
| [listAppointmentsByPage(MailQuery query, int itemsPerPage)](#listAppointmentsByPage-com.aspose.email.MailQuery-int-) | 检索日历文件夹的约会页面 |
| [listAppointmentsByPage(MailQuery query, int itemsPerPage, int itemOffset)](#listAppointmentsByPage-com.aspose.email.MailQuery-int-int-) | 检索日历文件夹的约会页面 |
| [listAppointmentsByPage(int itemsPerPage)](#listAppointmentsByPage-int-) | 检索日历文件夹的约会页面 |
| [listAppointmentsByPage(int itemsPerPage, int itemOffset)](#listAppointmentsByPage-int-int-) | 检索日历文件夹的约会页面 |
| [listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage)](#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-) | 检索指定日历文件夹的约会页面 |
| [listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage, int itemOffset)](#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-int-) | 检索指定日历文件夹的约会页面 |
| [listAppointmentsByPage(String folderUri, int itemsPerPage)](#listAppointmentsByPage-java.lang.String-int-) | 检索指定日历文件夹的约会页面 |
| [listAppointmentsByPage(String folderUri, int itemsPerPage, int itemOffset)](#listAppointmentsByPage-java.lang.String-int-int-) | 检索指定日历文件夹的约会页面 |
| [listContacts(String folderUri)](#listContacts-java.lang.String-) | 列出位于服务器上指定文件夹中的联系人 |
| [listContacts(String folderUri, Iterable<PropertyDescriptor> mapiProperties)](#listContacts-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 列出位于服务器上指定文件夹中的联系人 |
| [listDelegates(String mailbox)](#listDelegates-java.lang.String-) | 列出在指定邮箱上被授予访问权限的用户。 |
| [listDistributionLists()](#listDistributionLists--) | 列出私有分发列表。 |
| [listItems(String folder)](#listItems-java.lang.String-) | 检索指定文件夹中项目 URI 列表 |
| [listItems(String folder, MailQuery query)](#listItems-java.lang.String-com.aspose.email.MailQuery-) | 检索指定文件夹中项目 URI 列表 |
| [listItems(String folder, MailQuery query, boolean recursive)](#listItems-java.lang.String-com.aspose.email.MailQuery-boolean-) | 检索指定文件夹中项目 URI 列表 |
| [listItems(String mailbox, String folder)](#listItems-java.lang.String-java.lang.String-) | 检索指定文件夹中项目 URI 列表 |
| [listItems(String mailbox, String folder, MailQuery query)](#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-) | 检索指定文件夹中项目 URI 列表 |
| [listItems(String mailbox, String folder, MailQuery query, boolean recursive)](#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-boolean-) | 检索指定文件夹中项目 URI 列表 |
| [listMailboxes()](#listMailboxes--) | 列出邮箱。 |
| [listMailboxes(String filter)](#listMailboxes-java.lang.String-) | 请注意，此重写方法适用于 Exchange Server 2013 及更高版本。 |
| [listMessages()](#listMessages--) | 列出收件箱文件夹中的邮件。 |
| [listMessages(Iterable<String> iDs)](#listMessages-java.lang.Iterable-java.lang.String--) | 列出指定文件夹中的邮件。 |
| [listMessages(String folder)](#listMessages-java.lang.String-) | 列出消息。 |
| [listMessages(String folder, boolean recursive)](#listMessages-java.lang.String-boolean-) | 列出指定文件夹中的邮件 |
| [listMessages(String folder, MailQuery query)](#listMessages-java.lang.String-com.aspose.email.MailQuery-) | 列出指定文件夹中的邮件。 |
| [listMessages(String folder, MailQuery query, boolean recursive)](#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-) | 列出指定文件夹中的邮件。 |
| [listMessages(String folder, int maxNumberOfMessages)](#listMessages-java.lang.String-int-) | 列出消息。 |
| [listMessages(String folder, int maxNumberOfMessages, MailQuery query)](#listMessages-java.lang.String-int-com.aspose.email.MailQuery-) | 列出指定文件夹中的邮件。 |
| [listMessages(String folder, int maxNumberOfMessages, MailQuery query, boolean recursive)](#listMessages-java.lang.String-int-com.aspose.email.MailQuery-boolean-) | 列出指定文件夹中的邮件。 |
| [listMessages(String mailbox, String folder, boolean recursive)](#listMessages-java.lang.String-java.lang.String-boolean-) | 列出指定文件夹中的邮件 |
| [listMessages(String mailbox, String folder, MailQuery query)](#listMessages-java.lang.String-java.lang.String-com.aspose.email.MailQuery-) | 列出指定文件夹中的邮件。 |
| [listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)](#listMessagesByMaxNumberOfMessages-java.lang.String-int-) | 列出消息。 |
| [listMessagesByOption(String folder, int options)](#listMessagesByOption-java.lang.String-int-) | 列出消息。 |
| [listMessagesByOption(String folder, int maxNumberOfMessages, int options)](#listMessagesByOption-java.lang.String-int-int-) | 列出消息。 |
| [listMessagesByPage(String folder, MailQuery query, int itemsPerPage)](#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPage(String folder, MailQuery query, int itemsPerPage, int offset)](#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPage(String folder, PageInfo pageInfo)](#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPage(String folder, PageInfo pageInfo, int options)](#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPage(String folder, int itemsPerPage)](#listMessagesByPage-java.lang.String-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPage(String folder, int itemsPerPage, int offset)](#listMessagesByPage-java.lang.String-int-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPage(String folder, int itemsPerPage, int pageOffset, int options)](#listMessagesByPage-java.lang.String-int-int-int-) | 列出指定文件夹中的邮件。 |
| [listMessagesByPropertyDescriptor(String folder, int options, Iterable<PropertyDescriptor> extendedProperties)](#listMessagesByPropertyDescriptor-java.lang.String-int-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 列出指定文件夹中的邮件 |
| [listMessagesFromPublicFolder(ExchangeFolderInfo folder)](#listMessagesFromPublicFolder-com.aspose.email.ExchangeFolderInfo-) | 获取公共文件夹中的邮件集合 |
| [listMessagesFromPublicFolder(String folderUri)](#listMessagesFromPublicFolder-java.lang.String-) | 获取公共文件夹中的邮件集合 |
| [listPublicFolders()](#listPublicFolders--) | 获取根公共文件夹中的公共文件夹集合 |
| [listSubFolders(ExchangeFolderInfo parentFolder)](#listSubFolders-com.aspose.email.ExchangeFolderInfo-) | 获取父级中的子公共文件夹集合 |
| [listSubFolders(String parentFolderUri)](#listSubFolders-java.lang.String-) | 获取父级中的子文件夹集合 |
| [listSubFolders(String mailbox, String parentFolderUri)](#listSubFolders-java.lang.String-java.lang.String-) | 获取父级中的子文件夹集合 |
| [listSubFoldersByPage(String parentFolderUri, PageInfo page)](#listSubFoldersByPage-java.lang.String-com.aspose.email.PageInfo-) | 在给定的父文件夹中搜索指定文件夹，方法支持分页。 |
| [listSubFoldersByPage(String parentFolderUri, int itemsPerPage)](#listSubFoldersByPage-java.lang.String-int-) | 在给定的父文件夹中搜索指定文件夹，方法支持分页。 |
| [listSubFoldersByPage(String parentFolderUri, int itemsPerPage, int pageOffset)](#listSubFoldersByPage-java.lang.String-int-int-) | 在给定的父文件夹中搜索指定文件夹，方法支持分页。 |
| [listTasks()](#listTasks--) | 检索默认文件夹的 Exchange 任务列表。 |
| [listTasks(String folder)](#listTasks-java.lang.String-) | 检索 Exchange 任务的列表。 |
| [listTasks(String folder, MailQuery query)](#listTasks-java.lang.String-com.aspose.email.MailQuery-) | 检索 Exchange 任务的列表。 |
| [listTasks(String folder, int maxNumberOfItems)](#listTasks-java.lang.String-int-) | 检索 Exchange 任务的列表。 |
| [listTasks(String folder, int maxNumberOfItems, MailQuery query)](#listTasks-java.lang.String-int-com.aspose.email.MailQuery-) | 检索 Exchange 任务的列表。 |
| [listTasks(String folder, int maxNumberOfItems, MailQuery query, boolean recursive)](#listTasks-java.lang.String-int-com.aspose.email.MailQuery-boolean-) | 检索 Exchange 任务的列表。 |
| [loadContactPhoto(ContactPhoto photo)](#loadContactPhoto-com.aspose.email.ContactPhoto-) | 加载联系人照片的二进制数据 |
| [mailDisablePublicFolder(String folderUri)](#mailDisablePublicFolder-java.lang.String-) | 禁用公共文件夹的邮件 |
| [mailEnablePublicFolder(String folderUri)](#mailEnablePublicFolder-java.lang.String-) | 启用公共文件夹的邮件 |
| [markAllItems(boolean read, boolean suppressReadReceipts, Iterable<String> folderIds)](#markAllItems-boolean-boolean-java.lang.Iterable-java.lang.String--) | 标记指定文件夹中的所有项目。 |
| [markAllItems(boolean read, boolean suppressReadReceipts, String[] folderIds)](#markAllItems-boolean-boolean-java.lang.String...-) | 标记指定文件夹中的所有项目。 |
| [markAllItems(boolean read, String[] folderIds)](#markAllItems-boolean-java.lang.String...-) | 标记指定文件夹中的所有项目。 |
| [markAllItemsAsRead()](#markAllItemsAsRead--) | 将收件箱文件夹中的所有项目标记为已读且不发送回执。 |
| [markAllItemsAsRead(Iterable<String> folderIds)](#markAllItemsAsRead-java.lang.Iterable-java.lang.String--) | 将指定文件夹中的所有项目标记为已读且不发送回执。 |
| [markAllItemsAsRead(String[] folderIds)](#markAllItemsAsRead-java.lang.String...-) | 将指定文件夹中的所有项目标记为已读且不发送回执。 |
| [markAllItemsAsUnread()](#markAllItemsAsUnread--) | 将收件箱文件夹中的所有项目标记为未读。 |
| [markAllItemsAsUnread(Iterable<String> folderIds)](#markAllItemsAsUnread-java.lang.Iterable-java.lang.String--) | 将指定文件夹中的所有项目标记为未读。 |
| [markAllItemsAsUnread(String[] folderIds)](#markAllItemsAsUnread-java.lang.String...-) | 将指定文件夹中的所有项目标记为未读。 |
| [markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn)](#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn, String[][] movedMessageIds, String[][] failedMessageIds, String[][] errorMessages)](#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--java.lang.String-----java.lang.String-----java.lang.String-----) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [markAsJunk(boolean isJunk, boolean moveItem, String[] messageUriEn)](#markAsJunk-boolean-boolean-java.lang.String...-) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [markAsJunk(boolean isJunk, Iterable<String> messageUriEn)](#markAsJunk-boolean-java.lang.Iterable-java.lang.String--) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [markAsJunk(boolean isJunk, String[] messageUriEn)](#markAsJunk-boolean-java.lang.String...-) | MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。 |
| [moveConversationItems(String conversationId, String destinationFolderId)](#moveConversationItems-java.lang.String-java.lang.String-) | 将会话项目移动到指定的目标文件夹 |
| [moveConversationItems(String conversationId, String contextFolderId, String destinationFolderId)](#moveConversationItems-java.lang.String-java.lang.String-java.lang.String-) | 将位于指定文件夹中的会话项目移动到指定的目标文件夹 |
| [moveItem(String itemUri, String destinationFolderUri)](#moveItem-java.lang.String-java.lang.String-) | 将项目移动到指定文件夹 |
| [playOnPhone(String messageId, String dialString)](#playOnPhone-java.lang.String-java.lang.String-) | PlayOnPhone 操作发起外拨电话并通过电话播放消息。 |
| [removeHeader(String name)](#removeHeader-java.lang.String-) | 在 EWS 请求中从 WebHeaderCollection 中移除 WebHeader。 |
| [reply(MailMessage message, ExchangeMessageInfo referencedMessage)](#reply-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-) | 回复发件人的消息。 |
| [reply(MailMessage message, String referencedUri)](#reply-com.aspose.email.MailMessage-java.lang.String-) | 回复发件人的消息。 |
| [replyAll(MailMessage message, ExchangeMessageInfo referencedMessage)](#replyAll-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-) | 回复发件人及消息的所有收件人。 |
| [resetImpersonation()](#resetImpersonation--) | 执行冒充重置。 |
| [resetSubscription()](#resetSubscription--) | 重置所有订阅 |
| [resolveContact(String unresolvedEntry)](#resolveContact-java.lang.String-) | 解析模糊的邮箱名称。 |
| [resolveContacts(String unresolvedEntry)](#resolveContacts-java.lang.String-) | 解析模糊的邮箱显示名称。 |
| [resolveContacts(String unresolvedEntry, int options)](#resolveContacts-java.lang.String-int-) | 解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。 |
| [restore(PersonalStorage pst, RestoreSettings settings)](#restore-com.aspose.email.PersonalStorage-com.aspose.email.RestoreSettings-) | 从给定的个人存储中恢复指定的 Exchange 文件夹。 |
| [saveMessage(String messageUri, OutputStream stream)](#saveMessage-java.lang.String-java.io.OutputStream-) | 保存消息。 |
| [saveMessage(String messageUri, String path)](#saveMessage-java.lang.String-java.lang.String-) | 保存消息。 |
| [saveMessageInternal(String messageUri, System.IO.Stream stream)](#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-) |  |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | 发送指定的消息。 |
| [send(MailMessage message, FollowUpOptions messageOptions)](#send-com.aspose.email.MailMessage-com.aspose.email.FollowUpOptions-) | 发送消息。 |
| [send(String from, String to, String subject, String body)](#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 发送指定的消息 |
| [setCalendarFolderEventFilter(int value)](#setCalendarFolderEventFilter-int-) | 指定日历文件夹的事件类型 |
| [setContactsFolderEventFilter(int value)](#setContactsFolderEventFilter-int-) | 指定联系人文件夹的事件类型 |
| [setConversationReadState(String conversationId, boolean isRead)](#setConversationReadState-java.lang.String-boolean-) | 将对话项的已读状态设置为指定值 |
| [setConversationReadState(String conversationId, String contextFolderId, boolean isRead)](#setConversationReadState-java.lang.String-java.lang.String-boolean-) | 将位于指定文件夹中的对话项的已读状态设置为指定值 |
| [setCurrentCalendarFolderUri(String value)](#setCurrentCalendarFolderUri-java.lang.String-) | 获取或设置当前日历文件夹的 URI |
| [setDeletedItemsFolderEventFilter(int value)](#setDeletedItemsFolderEventFilter-int-) | 指定已删除项目文件夹的事件类型 |
| [setDraftsFolderEventFilter(int value)](#setDraftsFolderEventFilter-int-) | 指定草稿文件夹的事件类型 |
| [setEnableDecompression(boolean value)](#setEnableDecompression-boolean-) | 获取或设置指示是否启用解压缩的值 |
| [setInboxFolderEventFilter(int value)](#setInboxFolderEventFilter-int-) | 指定收件箱文件夹的事件类型 |
| [setJournalFolderEventFilter(int value)](#setJournalFolderEventFilter-int-) | 指定日志文件夹的事件类型 |
| [setLogFileName(String value)](#setLogFileName-java.lang.String-) | 获取或设置日志文件名 |
| [setMailboxUri(String value)](#setMailboxUri-java.lang.String-) | 获取或设置邮箱 URI。 |
| [setNotesFolderEventFilter(int value)](#setNotesFolderEventFilter-int-) | 指定笔记文件夹的事件类型 |
| [setNotificationTimeout(int value)](#setNotificationTimeout-int-) | 定义服务器通知的超时时间 |
| [setNotificationsCheckInterval(int value)](#setNotificationsCheckInterval-int-) | 定义通知检查的间隔 |
| [setOutboxFolderEventFilter(int value)](#setOutboxFolderEventFilter-int-) | 指定发件箱文件夹的事件类型 |
| [setReadFlag(String messageUri)](#setReadFlag-java.lang.String-) | 设置已读标记。 |
| [setReadFlag(String messageUri, boolean isRead)](#setReadFlag-java.lang.String-boolean-) | 将指定的消息标记为已读。 |
| [setReconnectCount(int value)](#setReconnectCount-int-) | 获取或设置连接中断时的重新连接尝试次数。 |
| [setReturnClientRequestId(boolean value)](#setReturnClientRequestId-boolean-) | 获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。 |
| [setRootFolderEventFilter(int value)](#setRootFolderEventFilter-int-) | 指定根文件夹的事件类型 |
| [setSentItemsFolderEventFilter(int value)](#setSentItemsFolderEventFilter-int-) | 指定已发送项目文件夹的事件类型 |
| [setTasksFolderEventFilter(int value)](#setTasksFolderEventFilter-int-) | 指定任务文件夹的事件类型 |
| [setTimezoneId(String value)](#setTimezoneId-java.lang.String-) | 获取或设置时区标识 |
| [setUseDateInLogFileName(boolean value)](#setUseDateInLogFileName-boolean-) | 获取或设置一个值，指示是否需要在日志文件名中使用日期。 |
| [setUseSlashAsFolderSeparator(boolean value)](#setUseSlashAsFolderSeparator-boolean-) | 获取或设置决定是否使用斜杠 '/' 作为文件夹分隔符的值。 |
| [syncFolder(SyncState syncState)](#syncFolder-com.aspose.email.SyncState-) | 检索指定文件夹中项目的更改。 |
| [syncFolder(String folderUri)](#syncFolder-java.lang.String-) | 检索指定文件夹中项目和子文件夹的更改。 |
| [syncFolder(String folderUri, int syncType)](#syncFolder-java.lang.String-int-) | 检索指定文件夹中项目和子文件夹的更改。 |
| [syncFolder(String folderUri, String syncState)](#syncFolder-java.lang.String-java.lang.String-) | 检索指定文件夹中项目的更改。 |
| [syncFolder(String folderUri, String syncState, Iterable<String> ignoreList)](#syncFolder-java.lang.String-java.lang.String-java.lang.Iterable-java.lang.String--) | 检索指定文件夹中项目的更改。 |
| [updateAppointment(Appointment appointment)](#updateAppointment-com.aspose.email.Appointment-) | 更新约会。 |
| [updateAppointment(Appointment appointment, String folderUri)](#updateAppointment-com.aspose.email.Appointment-java.lang.String-) | 更新约会。 |
| [updateAppointment(MapiCalendar appointment)](#updateAppointment-com.aspose.email.MapiCalendar-) | 更新约会。 |
| [updateAppointment(MapiCalendar appointment, String folderUri)](#updateAppointment-com.aspose.email.MapiCalendar-java.lang.String-) | 更新约会。 |
| [updateContact(Contact contact)](#updateContact-com.aspose.email.Contact-) | 更新 Exchange 存储中的联系人项。 |
| [updateContact(MapiContact contact)](#updateContact-com.aspose.email.MapiContact-) | 更新 Exchange 存储中的联系人项。 |
| [updateDelegate(ExchangeDelegateUser delegateUser, String mailbox)](#updateDelegate-com.aspose.email.ExchangeDelegateUser-java.lang.String-) | 更新已获准访问指定邮箱的委托用户设置。 |
| [updateDelegates(ExchangeDelegateUserCollection delegateUsers, String mailbox)](#updateDelegates-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-) | 更新已获准访问指定邮箱的委托用户设置。 |
| [updateInboxRule(InboxRule rule)](#updateInboxRule-com.aspose.email.InboxRule-) | 更新指定的收件箱规则 |
| [updateInboxRule(InboxRule rule, String mailbox)](#updateInboxRule-com.aspose.email.InboxRule-java.lang.String-) | 更新指定的收件箱规则 |
| [updateItems(ExchangeStreamedItem[] items, String parentFolderUri)](#updateItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-) | 将指定的项目更新到邮箱中 |
| [updateNote(MapiNote note)](#updateNote-com.aspose.email.MapiNote-) | 更新指定的笔记。 |
| [updateNote(String uri, MapiNote note)](#updateNote-java.lang.String-com.aspose.email.MapiNote-) | 更新指定的笔记。 |
| [updateNote(String uri, MapiNote note, Iterable<PropertyDescriptor> additionalProperties)](#updateNote-java.lang.String-com.aspose.email.MapiNote-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 更新指定的笔记。 |
| [updateSubscription()](#updateSubscription--) | 更新订阅 |
| [updateTask(ExchangeTask task)](#updateTask-com.aspose.email.ExchangeTask-) | 更新指定的任务。 |
| [updateTask(ExchangeTask task, int options)](#updateTask-com.aspose.email.ExchangeTask-int-) | 更新指定的任务。 |
| [updateTask(MapiTask task)](#updateTask-com.aspose.email.MapiTask-) | 更新指定的任务。 |
| [updateTask(String uri, MapiTask task)](#updateTask-java.lang.String-com.aspose.email.MapiTask-) | 更新指定的任务。 |
| [updateTask(String uri, MapiTask task, Iterable<PropertyDescriptor> additionalProperties)](#updateTask-java.lang.String-com.aspose.email.MapiTask-java.lang.Iterable-com.aspose.email.PropertyDescriptor--) | 更新指定的任务。 |
| [updateUserConfiguration(UserConfiguration userConfiguration)](#updateUserConfiguration-com.aspose.email.UserConfiguration-) | 更新指定的用户配置 |
### addHeader(String name, String value) {#addHeader-java.lang.String-java.lang.String-}
```
public abstract void addHeader(String name, String value)
```


在 EWS 请求中向 WebHeaderCollection 添加名称和值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 标头名称 |
| value | java.lang.String | 标头值 |

### addToDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members) {#addToDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-}
```
public abstract void addToDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)
```


将成员追加到通讯组列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | 一个包含要更新的分发列表信息的 [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist)。 |
| members | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 一个包含要添加的邮件地址的 [MailAddressCollection](../../com.aspose.email/mailaddresscollection)。 |

### appendMapiMessages(String folderUri, Iterable<MapiMessage> messages) {#appendMapiMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MapiMessage--}
```
public abstract String[] appendMapiMessages(String folderUri, Iterable<MapiMessage> messages)
```


将 MAPI 消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于上传消息的文件夹 URI |
| 消息 | java.lang.Iterable<com.aspose.email.MapiMessage> | 要上传的消息 |

**Returns:**
java.lang.String[] - 已创建消息的 URI 列表
### appendMessage(MailMessage message) {#appendMessage-com.aspose.email.MailMessage-}
```
public abstract String appendMessage(MailMessage message)
```


将邮件消息上传到收件箱文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要上传的消息 |

**Returns:**
java.lang.String - 已创建消息的 URI
### appendMessage(MapiMessage mapiMessage) {#appendMessage-com.aspose.email.MapiMessage-}
```
public abstract String appendMessage(MapiMessage mapiMessage)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiMessage | [MapiMessage](../../com.aspose.email/mapimessage) | 要上传的消息 |

**Returns:**
java.lang.String - 已创建消息的 URI
### appendMessage(MapiMessage mapiMessage, boolean markAsSent) {#appendMessage-com.aspose.email.MapiMessage-boolean-}
```
public abstract String appendMessage(MapiMessage mapiMessage, boolean markAsSent)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mapiMessage | [MapiMessage](../../com.aspose.email/mapimessage) | 要上传的消息 |
| markAsSent | boolean | 指示该消息应作为已发送邮件还是草稿追加的值。 |

**Returns:**
java.lang.String - 已创建消息的 URI
### appendMessage(String folderUri, MailMessage message) {#appendMessage-java.lang.String-com.aspose.email.MailMessage-}
```
public abstract String appendMessage(String folderUri, MailMessage message)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于上传消息的文件夹 URI |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要上传的消息 |

**Returns:**
java.lang.String - 已创建消息的 URI
### appendMessage(String folder, MapiMessage mapiMessage, boolean markAsSent) {#appendMessage-java.lang.String-com.aspose.email.MapiMessage-boolean-}
```
public abstract String appendMessage(String folder, MapiMessage mapiMessage, boolean markAsSent)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 消息上传到的文件夹 |
| mapiMessage | [MapiMessage](../../com.aspose.email/mapimessage) | 要上传的消息 |
| markAsSent | boolean | 指示该消息应作为已发送邮件还是草稿追加的值。 |

**Returns:**
java.lang.String - 已创建消息的 URI
### appendMessages(MailMessage[] messages) {#appendMessages-com.aspose.email.MailMessage...-}
```
public abstract String[] appendMessages(MailMessage[] messages)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | 要上传的消息 |

**Returns:**
java.lang.String[] - 已创建消息的 URI 列表
### appendMessages(Iterable<MailMessage> messages) {#appendMessages-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public abstract String[] appendMessages(Iterable<MailMessage> messages)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 要上传的消息 |

**Returns:**
java.lang.String[] - 已创建消息的 URI 列表
### appendMessages(String folderUri, MailMessage[] messages) {#appendMessages-java.lang.String-com.aspose.email.MailMessage...-}
```
public abstract String[] appendMessages(String folderUri, MailMessage[] messages)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于上传消息的文件夹 URI |
| messages | [MailMessage\[\]](../../com.aspose.email/mailmessage) | 要上传的消息 |

**Returns:**
java.lang.String[] - 已创建消息的 URI 列表
### appendMessages(String folderUri, Iterable<MailMessage> messages) {#appendMessages-java.lang.String-java.lang.Iterable-com.aspose.email.MailMessage--}
```
public abstract String[] appendMessages(String folderUri, Iterable<MailMessage> messages)
```


将邮件消息上传到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于上传消息的文件夹 URI |
| 消息 | java.lang.Iterable<com.aspose.email.MailMessage> | 要上传的消息 |

**Returns:**
java.lang.String[] - 已创建消息的 URI 列表
### archiveItem(String sourceFolderUri, Appointment appointment) {#archiveItem-java.lang.String-com.aspose.email.Appointment-}
```
public abstract void archiveItem(String sourceFolderUri, Appointment appointment)
```


ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| appointment | [Appointment](../../com.aspose.email/appointment) | 将被归档的项目 |

### archiveItem(String sourceFolderUri, ExchangeTask task) {#archiveItem-java.lang.String-com.aspose.email.ExchangeTask-}
```
public abstract void archiveItem(String sourceFolderUri, ExchangeTask task)
```


ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | 将被归档的项目 |

### archiveItem(String sourceFolderUri, MapiMessageItemBase item) {#archiveItem-java.lang.String-com.aspose.email.MapiMessageItemBase-}
```
public abstract void archiveItem(String sourceFolderUri, MapiMessageItemBase item)
```


ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| item | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 将被归档的项目 |

### archiveItem(String sourceFolderUri, String uniqueId) {#archiveItem-java.lang.String-java.lang.String-}
```
public abstract void archiveItem(String sourceFolderUri, String uniqueId)
```


ArchiveItem 操作将项目移动到邮箱用户的存档邮箱中。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceFolderUri | java.lang.String |  |
| uniqueId | java.lang.String | 项目 ID |

### backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.io.OutputStream-int-}
```
public abstract void backup(ExchangeFolderInfoCollection folders, OutputStream stream, int options)
```


备份指定文件夹的内容

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要备份的文件夹 |
| stream | java.io.OutputStream | 要写入的流 |
| 选项 | int | 备份选项 |

### backup(ExchangeFolderInfoCollection folders, String fileName, int options) {#backup-com.aspose.email.ExchangeFolderInfoCollection-java.lang.String-int-}
```
public abstract void backup(ExchangeFolderInfoCollection folders, String fileName, int options)
```


备份指定文件夹的内容

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 要备份的文件夹 |
| fileName | java.lang.String | 个人存储文件的路径 |
| 选项 | int | 备份选项 |

### cancelAppointment(Appointment appointment) {#cancelAppointment-com.aspose.email.Appointment-}
```
public abstract void cancelAppointment(Appointment appointment)
```


取消约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | 日历约会。 |

### cancelAppointment(Appointment appointment, String folderUri) {#cancelAppointment-com.aspose.email.Appointment-java.lang.String-}
```
public abstract void cancelAppointment(Appointment appointment, String folderUri)
```


取消约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | 日历约会。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

### cancelAppointment(MapiCalendar appointment) {#cancelAppointment-com.aspose.email.MapiCalendar-}
```
public abstract void cancelAppointment(MapiCalendar appointment)
```


取消约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | 日历约会。 |

### cancelAppointment(MapiCalendar appointment, String folderUri) {#cancelAppointment-com.aspose.email.MapiCalendar-java.lang.String-}
```
public abstract void cancelAppointment(MapiCalendar appointment, String folderUri)
```


取消约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | 日历约会。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

### cancelAppointment(String uniqueId) {#cancelAppointment-java.lang.String-}
```
public abstract void cancelAppointment(String uniqueId)
```


取消组织者日历上的已存在会议。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 唯一标识符 |

### cancelAppointment(String uniqueId, String folderUri) {#cancelAppointment-java.lang.String-java.lang.String-}
```
public abstract void cancelAppointment(String uniqueId, String folderUri)
```


取消组织者日历上的已存在会议。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uniqueId | java.lang.String | 唯一标识符 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

### checkUserAvailability(System.Collections.Specialized.StringCollection users, DateRange timeWindow) {#checkUserAvailability-com.aspose.ms.System.Collections.Specialized.StringCollection-com.aspose.email.DateRange-}
```
public abstract ExchangeUserAvailabilityCollection checkUserAvailability(System.Collections.Specialized.StringCollection users, DateRange timeWindow)
```


检查用户在指定时间窗口内的可用性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 用户 | com.aspose.ms.System.Collections.Specialized.StringCollection | 用户的 SMTP 地址。 |
| timeWindow | [DateRange](../../com.aspose.email/daterange) | 查询的用户可用时间跨度。 |

**Returns:**
[ExchangeUserAvailabilityCollection](../../com.aspose.email/exchangeuseravailabilitycollection) - [ExchangeUserAvailabilityCollection](../../com.aspose.email/exchangeuseravailabilitycollection) containing the users availability informaiton.
### checkUserAvailability(String user, DateRange timeWindow) {#checkUserAvailability-java.lang.String-com.aspose.email.DateRange-}
```
public abstract ExchangeUserAvailability checkUserAvailability(String user, DateRange timeWindow)
```


检查用户在指定时间窗口内的可用性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 用户 | java.lang.String | 用户的 SMTP 地址。 |
| timeWindow | [DateRange](../../com.aspose.email/daterange) | 查询的用户可用时间跨度。 |

**Returns:**
[ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability) - [ExchangeUserAvailability](../../com.aspose.email/exchangeuseravailability) containing user availability information.
### closeAccess(ExchangeDelegateUser delegateUser, String mailbox) {#closeAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-}
```
public abstract void closeAccess(ExchangeDelegateUser delegateUser, String mailbox)
```


关闭对指定用户的指定邮箱的访问。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUser | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) | 委托用户。 |
| 邮箱 | java.lang.String | 一个邮箱。 |

### closeAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox) {#closeAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-}
```
public abstract void closeAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)
```


关闭对指定用户的指定邮箱的访问。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUsers | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) | 委托用户。 |
| 邮箱 | java.lang.String | 一个邮箱。 |

### closeAccess(ExchangeFolderUserInfo userInfo, String mailbox) {#closeAccess-com.aspose.email.ExchangeFolderUserInfo-java.lang.String-}
```
public abstract void closeAccess(ExchangeFolderUserInfo userInfo, String mailbox)
```


关闭对指定用户的指定邮箱的访问。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userInfo | [ExchangeFolderUserInfo](../../com.aspose.email/exchangefolderuserinfo) | 用户信息。 |
| 邮箱 | java.lang.String | 一个邮箱。 |

### closeAccess(String delegateSmtpAddress, String mailbox) {#closeAccess-java.lang.String-java.lang.String-}
```
public abstract void closeAccess(String delegateSmtpAddress, String mailbox)
```


关闭对指定用户的指定邮箱的访问。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateSmtpAddress | java.lang.String | 委托用户的主 SMTP 地址。 |
| 邮箱 | java.lang.String | 一个邮箱。 |

### copyConversationItems(String conversationId, String destinationFolderId) {#copyConversationItems-java.lang.String-java.lang.String-}
```
public abstract void copyConversationItems(String conversationId, String destinationFolderId)
```


将会话项复制到指定的目标文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要复制的会话 ID |
| destinationFolderId | java.lang.String | 复制项目的目标文件夹 ID |

### copyConversationItems(String conversationId, String contextFolderId, String destinationFolderId) {#copyConversationItems-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract void copyConversationItems(String conversationId, String contextFolderId, String destinationFolderId)
```


将位于指定文件夹中的会话项复制到指定的目标文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要复制的会话 ID |
| contextFolderId | java.lang.String | 会话项目所在文件夹的 ID。注意：如果设置为 null（或空），将复制所有会话项目 |
| destinationFolderId | java.lang.String | 复制项目的目标文件夹 ID |

### copyItem(String itemUri, String destinationFolderUri) {#copyItem-java.lang.String-java.lang.String-}
```
public abstract String copyItem(String itemUri, String destinationFolderUri)
```


将项目复制到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemUri | java.lang.String | 项目 URI |
| destinationFolderUri | java.lang.String | 目标文件夹 URI |

**Returns:**
java.lang.String - 已复制消息的 URI
### createAppointment(Appointment appointment) {#createAppointment-com.aspose.email.Appointment-}
```
public abstract String createAppointment(Appointment appointment)
```


创建约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | 日历约会。 |

**Returns:**
java.lang.String - 返回约会 UID
### createAppointment(Appointment appointment, String folderUri) {#createAppointment-com.aspose.email.Appointment-java.lang.String-}
```
public abstract String createAppointment(Appointment appointment, String folderUri)
```


创建约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | 日历约会。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

**Returns:**
java.lang.String - 返回约会 UID
### createAppointment(MapiCalendar appointment, String folderUri, boolean suppressInvitations) {#createAppointment-com.aspose.email.MapiCalendar-java.lang.String-boolean-}
```
public abstract String createAppointment(MapiCalendar appointment, String folderUri, boolean suppressInvitations)
```


创建约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | 日历约会。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |
| suppressInvitations | boolean | 如果为 true，则不会向与会者发送邀请。 |

**Returns:**
java.lang.String - 将 PidLidGlobalObjectId 作为 base64 字符串返回
### createCalendarSharingInvitationMessage(String recipient) {#createCalendarSharingInvitationMessage-java.lang.String-}
```
public abstract MapiMessage createCalendarSharingInvitationMessage(String recipient)
```


创建日历共享邀请消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| recipient | java.lang.String | 收件人的地址。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - A [MapiMessage](../../com.aspose.email/mapimessage) that represents sharing invitation message.
### createContact(Contact contact) {#createContact-com.aspose.email.Contact-}
```
public abstract String createContact(Contact contact)
```


在 Exchange 存储中创建联系人项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 联系人项目 |

**Returns:**
java.lang.String - 联系 Uri
### createContact(String folderUri, Contact contact) {#createContact-java.lang.String-com.aspose.email.Contact-}
```
public abstract String createContact(String folderUri, Contact contact)
```


在指定文件夹中创建联系人项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 uri |
| contact | [Contact](../../com.aspose.email/contact) | 联系人项目 |

**Returns:**
java.lang.String - 联系 Uri
### createDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members) {#createDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-}
```
public abstract String createDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)
```


创建私有分发列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | 一个包含要创建的分发列表信息的 [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist)。 |
| members | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 一个包含要创建的分发列表邮件地址的 [MailAddressCollection](../../com.aspose.email/mailaddresscollection)。 |

**Returns:**
java.lang.String - 包含分发列表 Id 的字符串。
### createFolder(String name) {#createFolder-java.lang.String-}
```
public abstract ExchangeFolderInfo createFolder(String name)
```


在根文件夹中创建新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 新文件夹的名称 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String name, int folderType) {#createFolder-java.lang.String-int-}
```
public abstract ExchangeFolderInfo createFolder(String name, int folderType)
```


在根文件夹中创建新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 新文件夹的名称 |
| folderType | int | 文件夹类型 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String parentFolderUri, String name) {#createFolder-java.lang.String-java.lang.String-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name)
```


在指定的父文件夹中创建具有指定名称的新文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 uri。 |
| name | java.lang.String | 要创建的文件夹名称。 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo)
### createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions) {#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)
```


创建新文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 URI |
| name | java.lang.String | 新文件夹的名称 |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | 新文件夹的权限 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions, String folderClass) {#createFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-java.lang.String-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions, String folderClass)
```


创建新文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 URI |
| name | java.lang.String | 新文件夹的名称 |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | 新文件夹的权限 |
| folderClass | java.lang.String | 新文件夹的类 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createFolder(String parentFolderUri, String name, int folderType) {#createFolder-java.lang.String-java.lang.String-int-}
```
public abstract ExchangeFolderInfo createFolder(String parentFolderUri, String name, int folderType)
```


创建新文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 URI |
| name | java.lang.String | 新文件夹的名称 |
| folderType | int | 文件夹类型 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createInboxRule(InboxRule rule) {#createInboxRule-com.aspose.email.InboxRule-}
```
public abstract void createInboxRule(InboxRule rule)
```


创建指定的收件箱规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | 要创建的收件箱规则 |

### createInboxRule(InboxRule rule, String mailbox) {#createInboxRule-com.aspose.email.InboxRule-java.lang.String-}
```
public abstract void createInboxRule(InboxRule rule, String mailbox)
```


创建指定的收件箱规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | 要创建的收件箱规则 |
| 邮箱 | java.lang.String | 要为其创建规则的邮箱。注意：如果设置为  null  或  empty ，规则将创建在默认邮箱中 |

### createItem(MapiMessageItemBase item) {#createItem-com.aspose.email.MapiMessageItemBase-}
```
public abstract String createItem(MapiMessageItemBase item)
```


在默认项目文件夹中创建给定的项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 要创建的项。 |

**Returns:**
java.lang.String - 项目 Uri
### createItem(String folderUri, MapiMessageItemBase item) {#createItem-java.lang.String-com.aspose.email.MapiMessageItemBase-}
```
public abstract String createItem(String folderUri, MapiMessageItemBase item)
```


在指定文件夹中创建给定的项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 应创建项目的文件夹 Uri。 |
| item | [MapiMessageItemBase](../../com.aspose.email/mapimessageitembase) | 要创建的项。 |

**Returns:**
java.lang.String - 项目 Uri
### createItems(ExchangeStreamedItem[] items, String parentFolderUri) {#createItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-}
```
public abstract ExchangeUploadItemResult[] createItems(ExchangeStreamedItem[] items, String parentFolderUri)
```


在指定文件夹中创建指定的项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| items | [ExchangeStreamedItem\[\]](../../com.aspose.email/exchangestreameditem) | 要上传的项目 |
| parentFolderUri | java.lang.String | 指定放置项目的文件夹 |

**Returns:**
com.aspose.email.ExchangeUploadItemResult[] - [ExchangeUploadItemResult](../../com.aspose.email/exchangeuploaditemresult) 的数组
### createPublicFolder(String name, ExchangeFolderPermissionCollection permissions) {#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-}
```
public abstract ExchangeFolderInfo createPublicFolder(String name, ExchangeFolderPermissionCollection permissions)
```


在根公共文件夹中创建指定的公共文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 新文件夹的名称 |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | 新文件夹的权限 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createPublicFolder(String name, ExchangeFolderPermissionCollection permissions, int folderType) {#createPublicFolder-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-int-}
```
public abstract ExchangeFolderInfo createPublicFolder(String name, ExchangeFolderPermissionCollection permissions, int folderType)
```


在根公共文件夹中创建指定的公共文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 新文件夹的名称 |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | 新文件夹的权限 |
| folderType | int | 文件夹类型 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createPublicFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions) {#createPublicFolder-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderPermissionCollection-}
```
public abstract ExchangeFolderInfo createPublicFolder(String parentFolderUri, String name, ExchangeFolderPermissionCollection permissions)
```


在根公共文件夹中创建指定的公共文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 URI |
| name | java.lang.String | 新文件夹的名称 |
| permissions | [ExchangeFolderPermissionCollection](../../com.aspose.email/exchangefolderpermissioncollection) | 新文件夹的权限 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - Returns folder information
### createTask(ExchangeTask task) {#createTask-com.aspose.email.ExchangeTask-}
```
public abstract String createTask(ExchangeTask task)
```


在默认任务文件夹中创建给定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | 要创建的任务。 |

**Returns:**
java.lang.String - 任务 uri
### createTask(String folder, ExchangeTask task) {#createTask-java.lang.String-com.aspose.email.ExchangeTask-}
```
public abstract String createTask(String folder, ExchangeTask task)
```


在指定的文件夹中创建给定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 应创建任务的文件夹。 |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | 要创建的任务。 |

**Returns:**
java.lang.String - 任务 uri
### createUserConfiguration(UserConfiguration userConfiguration) {#createUserConfiguration-com.aspose.email.UserConfiguration-}
```
public abstract void createUserConfiguration(UserConfiguration userConfiguration)
```


创建指定的用户配置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userConfiguration | [UserConfiguration](../../com.aspose.email/userconfiguration) | 要创建的[UserConfiguration](../../com.aspose.email/userconfiguration) |

### delegateAccess(ExchangeDelegateUser delegateUser, String mailbox) {#delegateAccess-com.aspose.email.ExchangeDelegateUser-java.lang.String-}
```
public abstract void delegateAccess(ExchangeDelegateUser delegateUser, String mailbox)
```


将对指定邮箱的访问委派给指定的用户。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUser | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) | 包含用户信息和委托设置的[ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser)。 |
| 邮箱 | java.lang.String | 要授予访问权限的邮箱。 |

### delegateAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox) {#delegateAccess-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-}
```
public abstract void delegateAccess(ExchangeDelegateUserCollection delegateUsers, String mailbox)
```


将对邮箱的访问委派给指定的用户。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUsers | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) | 包含用户信息和委托设置的[ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection)。 |
| 邮箱 | java.lang.String | 要授予访问权限的邮箱。 |

### delegateAccess(String delegateSmtpAddress, int permissionLevel, String mailbox) {#delegateAccess-java.lang.String-int-java.lang.String-}
```
public abstract void delegateAccess(String delegateSmtpAddress, int permissionLevel, String mailbox)
```


将对主要邮箱的访问委派给指定的用户。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateSmtpAddress | java.lang.String | 用户的主要 SMTP 地址。 |
| permissionLevel | int | 授予用户在所有文件夹上的权限级别。 |
| 邮箱 | java.lang.String | 要授予访问权限的邮箱。 |

### deleteConversationItems(String conversationId) {#deleteConversationItems-java.lang.String-}
```
public abstract void deleteConversationItems(String conversationId)
```


删除指定会话的所有项目

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要删除的会话 Id |

### deleteConversationItems(String conversationId, String contextFolderId) {#deleteConversationItems-java.lang.String-java.lang.String-}
```
public abstract void deleteConversationItems(String conversationId, String contextFolderId)
```


删除位于指定文件夹中的会话项目

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要删除的会话 Id |
| contextFolderId | java.lang.String | 要删除会话项的文件夹 Id。注意：如果设置为 null（或为空），所有会话项将被删除 |

### deleteDistributionList(ExchangeDistributionList distributionList, boolean deletePermanently) {#deleteDistributionList-com.aspose.email.ExchangeDistributionList-boolean-}
```
public abstract void deleteDistributionList(ExchangeDistributionList distributionList, boolean deletePermanently)
```


删除通讯组列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | 包含要删除的分发列表信息的[ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist)。 |
| deletePermanently | boolean | 指示是否应永久删除指定的列表，或将其移动到 DeletedItems 文件夹。 |

### deleteFolder(String folderUri) {#deleteFolder-java.lang.String-}
```
public abstract void deleteFolder(String folderUri)
```


删除文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 Uri |

### deleteFolder(String folderUri, boolean deletePermanently) {#deleteFolder-java.lang.String-boolean-}
```
public abstract void deleteFolder(String folderUri, boolean deletePermanently)
```


删除文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 Uri |
| deletePermanently | boolean | 指示是否应永久删除文件夹，或将其移动到 DeletedItems 文件夹。 |

### deleteFolders(ExchangeFolderInfoCollection folders) {#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-}
```
public abstract void deleteFolders(ExchangeFolderInfoCollection folders)
```


删除指定的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 包含要删除的文件夹信息的[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection)。 |

### deleteFolders(ExchangeFolderInfoCollection folders, boolean deletePermanently) {#deleteFolders-com.aspose.email.ExchangeFolderInfoCollection-boolean-}
```
public abstract void deleteFolders(ExchangeFolderInfoCollection folders, boolean deletePermanently)
```


删除指定的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folders | [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) | 包含要删除的文件夹信息的[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection)。 |
| deletePermanently | boolean | 指示是否应永久删除文件夹，或将其移动到 DeletedItems 文件夹。 |

### deleteFolders(System.Collections.Specialized.StringCollection folderUris) {#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public abstract void deleteFolders(System.Collections.Specialized.StringCollection folderUris)
```


删除指定的文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUris | com.aspose.ms.System.Collections.Specialized.StringCollection | 文件夹 uris |

### deleteFolders(System.Collections.Specialized.StringCollection folderUris, boolean deletePermanently) {#deleteFolders-com.aspose.ms.System.Collections.Specialized.StringCollection-boolean-}
```
public abstract void deleteFolders(System.Collections.Specialized.StringCollection folderUris, boolean deletePermanently)
```


删除文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUris | com.aspose.ms.System.Collections.Specialized.StringCollection | 文件夹 Uri |
| deletePermanently | boolean | 指示是否应永久删除文件夹，或将其移动到 DeletedItems 文件夹。 |

### deleteFromDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members) {#deleteFromDistributionList-com.aspose.email.ExchangeDistributionList-com.aspose.email.MailAddressCollection-}
```
public abstract void deleteFromDistributionList(ExchangeDistributionList distributionList, MailAddressCollection members)
```


从通讯组列表中删除成员。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | 一个包含要更新的分发列表信息的 [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist)。 |
| members | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | 包含要删除的邮件地址的[MailAddressCollection](../../com.aspose.email/mailaddresscollection)。MailAddress 必须包含 id。 |

### deleteInboxRule(String ruleId) {#deleteInboxRule-java.lang.String-}
```
public abstract void deleteInboxRule(String ruleId)
```


删除指定的收件箱规则。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ruleId | java.lang.String | 要删除的收件箱规则 Id |

### deleteInboxRule(String ruleId, String mailbox) {#deleteInboxRule-java.lang.String-java.lang.String-}
```
public abstract void deleteInboxRule(String ruleId, String mailbox)
```


删除指定的收件箱规则。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| ruleId | java.lang.String | 要删除的收件箱规则 Id |
| 邮箱 | java.lang.String | 规则所在的邮箱。注意：如果设置为 null 或为空，将在默认邮箱中搜索该规则 |

### deleteItem(String itemUri, DeletionOptions options) {#deleteItem-java.lang.String-com.aspose.email.DeletionOptions-}
```
public abstract void deleteItem(String itemUri, DeletionOptions options)
```


删除指定的项目

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemUri | java.lang.String | 项目 uri |
| options | [DeletionOptions](../../com.aspose.email/deletionoptions) | 定义项目删除的参数 |

### deleteItems(Iterable<String> itemUris, DeletionOptions options) {#deleteItems-java.lang.Iterable-java.lang.String--com.aspose.email.DeletionOptions-}
```
public abstract void deleteItems(Iterable<String> itemUris, DeletionOptions options)
```


删除指定的项目

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemUris | java.lang.Iterable<java.lang.String> | 项目 uris |
| options | [DeletionOptions](../../com.aspose.email/deletionoptions) | 定义项目删除的参数 |

### deleteUserConfiguration(UserConfigurationName userConfigurationName) {#deleteUserConfiguration-com.aspose.email.UserConfigurationName-}
```
public abstract void deleteUserConfiguration(UserConfigurationName userConfigurationName)
```


删除指定的用户配置。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userConfigurationName | [UserConfigurationName](../../com.aspose.email/userconfigurationname) | 指定要删除的用户配置 |

### disconnectPhoneCall(String callId) {#disconnectPhoneCall-java.lang.String-}
```
public abstract void disconnectPhoneCall(String callId)
```


断开由 ID 指定的电话呼叫。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callId | java.lang.String | 电话呼叫 ID。 |

### emptyFolder(String folderUri) {#emptyFolder-java.lang.String-}
```
public abstract void emptyFolder(String folderUri)
```


清空指定的文件夹。子文件夹不会被删除；已删除的项目将被移动到 DeletedItems 文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 指定要清空的文件夹 |

### emptyFolder(String folderUri, int options) {#emptyFolder-java.lang.String-int-}
```
public abstract void emptyFolder(String folderUri, int options)
```


清空指定的文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 指定要清空的文件夹 |
| 选项 | int | 指定清空文件夹的选项 |

### expandDistributionList(MailAddress mailAddress) {#expandDistributionList-com.aspose.email.MailAddress-}
```
public abstract MailAddressCollection expandDistributionList(MailAddress mailAddress)
```


展开公共通讯组列表成员。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailAddress | [MailAddress](../../com.aspose.email/mailaddress) | 一个公共的 [MailAddress](../../com.aspose.email/mailaddress) 用于展开。 |

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) that contains members from the specified public Distribution List.
### exportItems(String[] itemIds) {#exportItems-java.lang.String...-}
```
public abstract ExchangeStreamedItem[] exportItems(String[] itemIds)
```


从邮箱导出指定的项目

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemIds | java.lang.String[] | 要导出的项目 ID |

**Returns:**
com.aspose.email.ExchangeStreamedItem[] - 一个 [ExchangeStreamedItem](../../com.aspose.email/exchangestreameditem) 数组
### fetchAppointment(String appointmentUri) {#fetchAppointment-java.lang.String-}
```
public abstract Appointment fetchAppointment(String appointmentUri)
```


从服务器获取指定的约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointmentUri | java.lang.String | 要获取的约会 URI。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A fetched [Appointment](../../com.aspose.email/appointment).
### fetchAppointment(String appointmentUri, String folderUri) {#fetchAppointment-java.lang.String-java.lang.String-}
```
public abstract Appointment fetchAppointment(String appointmentUri, String folderUri)
```


从服务器获取指定的约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointmentUri | java.lang.String | 要获取的约会 URI。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - A fetched [Appointment](../../com.aspose.email/appointment).
### fetchAttachment(String attachmentUri) {#fetchAttachment-java.lang.String-}
```
public abstract Attachment fetchAttachment(String attachmentUri)
```


获取附件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| attachmentUri | java.lang.String | 附件 URI |

**Returns:**
[Attachment](../../com.aspose.email/attachment) - [Attachment](../../com.aspose.email/attachment) that represents fetched attachment
### fetchContact(String contactUri) {#fetchContact-java.lang.String-}
```
public abstract MapiContact fetchContact(String contactUri)
```


获取 [MapiContact](../../com.aspose.email/mapicontact) 对象

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactUri | java.lang.String | 联系人对象 URI |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - [MapiContact](../../com.aspose.email/mapicontact) object
### fetchContact(String contactUri, Iterable<PropertyDescriptor> customProperties) {#fetchContact-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiContact fetchContact(String contactUri, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiContact](../../com.aspose.email/mapicontact) 对象

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactUri | java.lang.String | 联系人对象 URI |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
[MapiContact](../../com.aspose.email/mapicontact) - [MapiContact](../../com.aspose.email/mapicontact) object
### fetchConversationMessages(String conversationId) {#fetchConversationMessages-java.lang.String-}
```
public abstract MailMessageCollection fetchConversationMessages(String conversationId)
```


获取指定的会话消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 会话 ID |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection)
### fetchDistributionList(ExchangeDistributionList distributionList) {#fetchDistributionList-com.aspose.email.ExchangeDistributionList-}
```
public abstract MailAddressCollection fetchDistributionList(ExchangeDistributionList distributionList)
```


获取私人通讯组列表成员。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| distributionList | [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) | 一个包含要获取的分发列表信息的 [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist)。 |

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection) - A [MailAddressCollection](../../com.aspose.email/mailaddresscollection) that contains members from the specified private Distribution List.
### fetchItem(String uri) {#fetchItem-java.lang.String-}
```
public abstract MapiMessage fetchItem(String uri)
```


检索带有附件的完整项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 项目 URI。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - [MapiMessage](../../com.aspose.email/mapimessage) object.
### fetchItem(String uri, Iterable<PropertyDescriptor> extendedProperties) {#fetchItem-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiMessage fetchItem(String uri, Iterable<PropertyDescriptor> extendedProperties)
```


检索带有附件的完整项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 项目 URI。 |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的指定属性。 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - [MapiMessage](../../com.aspose.email/mapimessage) object.
### fetchMapiCalendar(Iterable<String> calendarUris) {#fetchMapiCalendar-java.lang.Iterable-java.lang.String--}
```
public abstract System.Collections.Generic.IGenericList<MapiCalendar> fetchMapiCalendar(Iterable<String> calendarUris)
```


获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象的数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarUris | java.lang.Iterable<java.lang.String> | 要获取的日历 URI 列表。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiCalendar> - 获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象的数组。
### fetchMapiCalendar(Iterable<String> calendarUris, Iterable<PropertyDescriptor> customProperties) {#fetchMapiCalendar-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract System.Collections.Generic.IGenericList<MapiCalendar> fetchMapiCalendar(Iterable<String> calendarUris, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象的数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarUris | java.lang.Iterable<java.lang.String> | 要获取的日历 URI 列表。 |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiCalendar> - 获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象的数组。
### fetchMapiCalendar(String calendarUri) {#fetchMapiCalendar-java.lang.String-}
```
public abstract MapiCalendar fetchMapiCalendar(String calendarUri)
```


获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarUri | java.lang.String | 要获取的日历 URI。 |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Fetch [MapiCalendar](../../com.aspose.email/mapicalendar) object.
### fetchMapiCalendar(String calendarUri, Iterable<PropertyDescriptor> customProperties) {#fetchMapiCalendar-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiCalendar fetchMapiCalendar(String calendarUri, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiCalendar](../../com.aspose.email/mapicalendar) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| calendarUri | java.lang.String | 要获取的日历 URI。 |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
[MapiCalendar](../../com.aspose.email/mapicalendar) - Fetch [MapiCalendar](../../com.aspose.email/mapicalendar) object.
### fetchMapiMessage(String uri) {#fetchMapiMessage-java.lang.String-}
```
public abstract MapiMessage fetchMapiMessage(String uri)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 包含要检索的消息 URI 的字符串 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Fetched [MapiMessage](../../com.aspose.email/mapimessage).
### fetchMapiMessage(String uri, Iterable<PropertyDescriptor> extendedProperties) {#fetchMapiMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiMessage fetchMapiMessage(String uri, Iterable<PropertyDescriptor> extendedProperties)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 包含要检索的消息 URI 的字符串 |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 扩展属性的枚举 |

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - Fetched [MapiMessage](../../com.aspose.email/mapimessage).
### fetchMapiMessages(Iterable<String> uris) {#fetchMapiMessages-java.lang.Iterable-java.lang.String--}
```
public abstract MapiMessage[] fetchMapiMessages(Iterable<String> uris)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | A  IEnumerable\{String\}IEnumerable<string>  "/> 包含要检索的消息 URI |

**Returns:**
com.aspose.email.MapiMessage[] - 包含已获取消息的 [MapiMessage](../../com.aspose.email/mapimessage) 数组
### fetchMapiMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties) {#fetchMapiMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiMessage[] fetchMapiMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | 包含要检索的消息 URI 的 StringCollection |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 扩展属性的枚举 |

**Returns:**
com.aspose.email.MapiMessage[] - 包含已获取消息的 [MapiMessage](../../com.aspose.email/mapimessage) 数组
### fetchMapiNote(String noteUri) {#fetchMapiNote-java.lang.String-}
```
public abstract MapiNote fetchMapiNote(String noteUri)
```


获取 [MapiNote](../../com.aspose.email/mapinote) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| noteUri | java.lang.String | 要获取的笔记 URI。 |

**Returns:**
[MapiNote](../../com.aspose.email/mapinote) - [MapiNote](../../com.aspose.email/mapinote) object.
### fetchMapiNote(String noteUri, Iterable<PropertyDescriptor> customProperties) {#fetchMapiNote-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiNote fetchMapiNote(String noteUri, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiNote](../../com.aspose.email/mapinote) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| noteUri | java.lang.String | 要获取的笔记 URI。 |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
[MapiNote](../../com.aspose.email/mapinote) - [MapiNote](../../com.aspose.email/mapinote) object.
### fetchMapiNotes(Iterable<String> noteUris) {#fetchMapiNotes-java.lang.Iterable-java.lang.String--}
```
public abstract System.Collections.Generic.IGenericList<MapiNote> fetchMapiNotes(Iterable<String> noteUris)
```


获取 [MapiNote](../../com.aspose.email/mapinote) 对象的数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| noteUris | java.lang.Iterable<java.lang.String> | 要获取的笔记 URI 列表。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiNote> - 获取 [MapiNote](../../com.aspose.email/mapinote) 对象的数组。
### fetchMapiNotes(Iterable<String> noteUris, Iterable<PropertyDescriptor> customProperties) {#fetchMapiNotes-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract System.Collections.Generic.IGenericList<MapiNote> fetchMapiNotes(Iterable<String> noteUris, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiNote](../../com.aspose.email/mapinote) 对象的数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| noteUris | java.lang.Iterable<java.lang.String> | 要获取的笔记 URI 列表。 |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiNote> - 获取 [MapiNote](../../com.aspose.email/mapinote) 对象的数组。
### fetchMapiTask(String taskUri) {#fetchMapiTask-java.lang.String-}
```
public abstract MapiTask fetchMapiTask(String taskUri)
```


获取 [MapiTask](../../com.aspose.email/mapitask) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskUri | java.lang.String | 要获取的任务 URI。 |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - [MapiTask](../../com.aspose.email/mapitask) object.
### fetchMapiTask(String taskUri, Iterable<PropertyDescriptor> customProperties) {#fetchMapiTask-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiTask fetchMapiTask(String taskUri, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiTask](../../com.aspose.email/mapitask) 对象。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskUri | java.lang.String | 要获取的任务 URI。 |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
[MapiTask](../../com.aspose.email/mapitask) - [MapiTask](../../com.aspose.email/mapitask) object.
### fetchMapiTasks(Iterable<String> taskUris) {#fetchMapiTasks-java.lang.Iterable-java.lang.String--}
```
public abstract System.Collections.Generic.IGenericList<MapiTask> fetchMapiTasks(Iterable<String> taskUris)
```


获取 [MapiTask](../../com.aspose.email/mapitask) 对象的数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskUris | java.lang.Iterable<java.lang.String> | 要获取的任务 URI 列表。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiTask> - 获取 [MapiTask](../../com.aspose.email/mapitask) 对象的数组。
### fetchMapiTasks(Iterable<String> taskUris, Iterable<PropertyDescriptor> customProperties) {#fetchMapiTasks-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract System.Collections.Generic.IGenericList<MapiTask> fetchMapiTasks(Iterable<String> taskUris, Iterable<PropertyDescriptor> customProperties)
```


获取 [MapiTask](../../com.aspose.email/mapitask) 对象的数组。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskUris | java.lang.Iterable<java.lang.String> | 要获取的任务 URI 列表。 |
| customProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 要检索的自定义 MAPI 属性。 |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.email.MapiTask> - 获取 [MapiTask](../../com.aspose.email/mapitask) 对象的数组。
### fetchMessage(String messageUri) {#fetchMessage-java.lang.String-}
```
public abstract MailMessage fetchMessage(String messageUri)
```


获取该消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - Returns a message
### fetchMessage(String messageUri, Iterable<PropertyDescriptor> extendedProperties) {#fetchMessage-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MailMessage fetchMessage(String messageUri, Iterable<PropertyDescriptor> extendedProperties)
```


从服务器获取该消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息的 URI |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 扩展属性的枚举 |

**Returns:**
[MailMessage](../../com.aspose.email/mailmessage) - [MailMessage](../../com.aspose.email/mailmessage) that represents e-mail message, if custom properties have been found and set you can access them using  MailMessage.Headers ([MailMessage.getHeaders](../../com.aspose.email/mailmessage\#getHeaders)) collection.
### fetchMessages(ExchangeMessageInfoCollection messageInfos) {#fetchMessages-com.aspose.email.ExchangeMessageInfoCollection-}
```
public abstract MailMessageCollection fetchMessages(ExchangeMessageInfoCollection messageInfos)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageInfos | [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) | A  IEnumerable\{ExchangeMessageInfo\}IEnumerable<ExchangeMessageInfo>  "/> 要检索的消息 |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchMessages(System.Collections.Specialized.StringCollection messageUris) {#fetchMessages-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public abstract MailMessageCollection fetchMessages(System.Collections.Specialized.StringCollection messageUris)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUris | com.aspose.ms.System.Collections.Specialized.StringCollection | 包含要检索的消息 URI 的 StringCollection |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchMessages(Iterable<String> uris) {#fetchMessages-java.lang.Iterable-java.lang.String--}
```
public abstract MailMessageCollection fetchMessages(Iterable<String> uris)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | 包含要检索的消息 URI 的 StringCollection |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties) {#fetchMessages-java.lang.Iterable-java.lang.String--java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MailMessageCollection fetchMessages(Iterable<String> uris, Iterable<PropertyDescriptor> extendedProperties)
```


获取指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uris | java.lang.Iterable<java.lang.String> | 包含要检索的消息 URI 的 StringCollection |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 扩展属性的枚举 |

**Returns:**
[MailMessageCollection](../../com.aspose.email/mailmessagecollection) - A [MailMessageCollection](../../com.aspose.email/mailmessagecollection) containing fetched messages
### fetchTask(String taskUri) {#fetchTask-java.lang.String-}
```
public abstract ExchangeTask fetchTask(String taskUri)
```


获取指定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| taskUri | java.lang.String | 任务 URI。 |

**Returns:**
[ExchangeTask](../../com.aspose.email/exchangetask) - A fetched [ExchangeTask](../../com.aspose.email/exchangetask)
### findConversations(String folderId) {#findConversations-java.lang.String-}
```
public abstract ExchangeConversation[] findConversations(String folderId)
```


在指定文件夹中查找会话

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderId | java.lang.String | 用于搜索的文件夹 ID |

**Returns:**
com.aspose.email.ExchangeConversation[] - 找到的 [ExchangeConversation](../../com.aspose.email/exchangeconversation) 数组
### findMessageTrackingReport(FindMessageTrackingReportOptions options) {#findMessageTrackingReport-com.aspose.email.FindMessageTrackingReportOptions-}
```
public abstract MessageTrackingReportInfo[] findMessageTrackingReport(FindMessageTrackingReportOptions options)
```


查找符合指定条件的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [FindMessageTrackingReportOptions](../../com.aspose.email/findmessagetrackingreportoptions) | 指定搜索条件的选项 |

**Returns:**
com.aspose.email.MessageTrackingReportInfo[] - 表示邮件跟踪报告信息的 [MessageTrackingReportInfo](../../com.aspose.email/messagetrackingreportinfo) 数组
### findPeople(String folderUri, MailQuery query, int maxNumberOfItems) {#findPeople-java.lang.String-com.aspose.email.MailQuery-int-}
```
public abstract Contact[] findPeople(String folderUri, MailQuery query, int maxNumberOfItems)
```


在服务器上查找位于指定用户个人邮箱中的联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹的 URI。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示联系人搜索条件。 |
| maxNumberOfItems | int | 最大项数。 |

**Returns:**
com.aspose.email.Contact[] - 表示联系信息的 [Contact](../../com.aspose.email/contact) 数组
### findPeople(String queryString, int maxNumberOfItems) {#findPeople-java.lang.String-int-}
```
public abstract Contact[] findPeople(String queryString, int maxNumberOfItems)
```


在服务器上查找位于全局地址列表 (GAL) 中的联系人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| queryString | java.lang.String | 表示联系人搜索条件。 |
| maxNumberOfItems | int | 最大项数。 |

**Returns:**
com.aspose.email.Contact[] - 表示联系信息的 [Contact](../../com.aspose.email/contact) 数组
### folderExists(String parentFolderUri, String folderName) {#folderExists-java.lang.String-java.lang.String-}
```
public abstract boolean folderExists(String parentFolderUri, String folderName)
```


检查指定的文件夹是否存在。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 uri。 |
| folderName | java.lang.String | 文件夹名称。 |

**Returns:**
boolean -  true  如果指定的文件夹在指定的父文件夹中存在；否则为  false 。
### folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder) {#folderExists-java.lang.String-java.lang.String-com.aspose.email.ExchangeFolderInfo---}
```
public abstract boolean folderExists(String parentFolderUri, String folderName, ExchangeFolderInfo[] folder)
```


检查指定的文件夹是否存在。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 uri。 |
| folderName | java.lang.String | 文件夹名称。 |
| folder | [ExchangeFolderInfo\[\]](../../com.aspose.email/exchangefolderinfo) | 一个 [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) 表示找到的文件夹信息，如果文件夹存在。 |

**Returns:**
boolean -  true  如果指定的文件夹在指定的父文件夹中存在；否则为  false 。
### forward(MailMessage message, ExchangeMessageInfo referencedMessage) {#forward-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-}
```
public abstract void forward(MailMessage message, ExchangeMessageInfo referencedMessage)
```


转发一条消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 该 [MailMessage](../../com.aspose.email/mailmessage) 表示预先编写的转发消息。 |
| referencedMessage | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | 该 [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) 表示原始消息。 |

### forward(MailMessage message, String referencedUri) {#forward-com.aspose.email.MailMessage-java.lang.String-}
```
public abstract void forward(MailMessage message, String referencedUri)
```


转发一条消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 该 [MailMessage](../../com.aspose.email/mailmessage) 表示预先编写的转发消息。 |
| referencedUri | java.lang.String | 该 URI 表示原始消息。 |

### getCalendarFolderEventFilter() {#getCalendarFolderEventFilter--}
```
public abstract int getCalendarFolderEventFilter()
```


指定日历文件夹的事件类型

**Returns:**
int
### getCallInfo(String callId) {#getCallInfo-java.lang.String-}
```
public abstract CallInformation getCallInfo(String callId)
```


通过呼叫 ID 检索电话信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| callId | java.lang.String | 调用 ID |

**Returns:**
[CallInformation](../../com.aspose.email/callinformation) - Returns phone call information object
### getContact(ObjectIdentifier contactId) {#getContact-com.aspose.email.ObjectIdentifier-}
```
public abstract Contact getContact(ObjectIdentifier contactId)
```


根据指定标识符检索联系人信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactId | [ObjectIdentifier](../../com.aspose.email/objectidentifier) | 联系人标识符 |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContact(ObjectIdentifier contactId, int options) {#getContact-com.aspose.email.ObjectIdentifier-int-}
```
public abstract Contact getContact(ObjectIdentifier contactId, int options)
```


根据指定标识符检索联系人信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactId | [ObjectIdentifier](../../com.aspose.email/objectidentifier) | 联系人标识符 |
| 选项 | int | 检索联系人的设置。 |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContact(String contactId) {#getContact-java.lang.String-}
```
public abstract Contact getContact(String contactId)
```


根据指定标识符检索联系人信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactId | java.lang.String | 联系人标识符 |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContact(String contactId, int options) {#getContact-java.lang.String-int-}
```
public abstract Contact getContact(String contactId, int options)
```


根据指定标识符检索联系人信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactId | java.lang.String | 联系人标识符 |
| 选项 | int | 检索联系人的设置。 |

**Returns:**
[Contact](../../com.aspose.email/contact) - Contact information
### getContacts(String folder) {#getContacts-java.lang.String-}
```
public abstract Contact[] getContacts(String folder)
```


列出位于服务器上指定文件夹中的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索联系人的文件夹 |

**Returns:**
com.aspose.email.Contact[] - 已读取的 [Contact](../../com.aspose.email/contact) 表示联系信息的数组
### getContacts(String folder, int options) {#getContacts-java.lang.String-int-}
```
public abstract Contact[] getContacts(String folder, int options)
```


列出位于服务器上指定文件夹中的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索联系人的文件夹 |
| 选项 | int | 枚举联系人列表选项 |

**Returns:**
com.aspose.email.Contact[] - 已读取的 [Contact](../../com.aspose.email/contact) 表示联系信息的数组
### getContactsFolderEventFilter() {#getContactsFolderEventFilter--}
```
public abstract int getContactsFolderEventFilter()
```


指定联系人文件夹的事件类型

**Returns:**
int
### getCurrentCalendarFolderUri() {#getCurrentCalendarFolderUri--}
```
public abstract String getCurrentCalendarFolderUri()
```


获取或设置当前日历文件夹的 URI

**Returns:**
java.lang.String
### getDeletedItemsFolderEventFilter() {#getDeletedItemsFolderEventFilter--}
```
public abstract int getDeletedItemsFolderEventFilter()
```


指定已删除项目文件夹的事件类型

**Returns:**
int
### getDraftsFolderEventFilter() {#getDraftsFolderEventFilter--}
```
public abstract int getDraftsFolderEventFilter()
```


指定草稿文件夹的事件类型

**Returns:**
int
### getEnableDecompression() {#getEnableDecompression--}
```
public abstract boolean getEnableDecompression()
```


获取或设置指示是否启用解压缩的值

**Returns:**
boolean
### getExchangeType() {#getExchangeType--}
```
public abstract int getExchangeType()
```


获取有关当前 MS Exchange 版本的信息。

**Returns:**
int - 返回 Exchange 服务器版本
### getFolderInfo(String folder) {#getFolderInfo-java.lang.String-}
```
public abstract ExchangeFolderInfo getFolderInfo(String folder)
```


获取文件夹信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹 uri 或已辨识的文件夹名称 |

**Returns:**
[ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) - A [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) that represents the folder information
### getFolderPermissions(String folderUrl) {#getFolderPermissions-java.lang.String-}
```
public abstract ExchangePermissionCollection getFolderPermissions(String folderUrl)
```


获取文件夹权限。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUrl | java.lang.String | 文件夹 URL。 |

**Returns:**
[ExchangePermissionCollection](../../com.aspose.email/exchangepermissioncollection) - The [ExchangePermissionCollection](../../com.aspose.email/exchangepermissioncollection)
### getHeaders() {#getHeaders--}
```
public abstract System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<String,String>> getHeaders()
```


获取在 EWS 请求中添加到 WebHeaderCollection 的名称-值对数组。

**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.aspose.ms.System.Collections.Generic.KeyValuePair<java.lang.String,java.lang.String>>
### getInboxFolderEventFilter() {#getInboxFolderEventFilter--}
```
public abstract int getInboxFolderEventFilter()
```


指定收件箱文件夹的事件类型

**Returns:**
int
### getInboxRules() {#getInboxRules--}
```
public abstract InboxRule[] getInboxRules()
```


获取收件箱规则

**Returns:**
com.aspose.email.InboxRule[] - [InboxRule](../../com.aspose.email/inboxrule) 的数组
### getInboxRules(String mailbox) {#getInboxRules-java.lang.String-}
```
public abstract InboxRule[] getInboxRules(String mailbox)
```


获取收件箱规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于读取收件箱规则的邮箱。注意：如果它被设置为 null 或 empty，规则将从默认邮箱读取 |

**Returns:**
com.aspose.email.InboxRule[] - [InboxRule](../../com.aspose.email/inboxrule) 的数组
### getJournalFolderEventFilter() {#getJournalFolderEventFilter--}
```
public abstract int getJournalFolderEventFilter()
```


指定日志文件夹的事件类型

**Returns:**
int
### getLogFileName() {#getLogFileName--}
```
public abstract String getLogFileName()
```


获取或设置日志文件名

**Returns:**
java.lang.String
### getMailTips(GetMailTipsOptions options) {#getMailTips-com.aspose.email.GetMailTipsOptions-}
```
public abstract MailTips[] getMailTips(GetMailTipsOptions options)
```


获取邮件提示

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [GetMailTipsOptions](../../com.aspose.email/getmailtipsoptions) | 指定搜索条件的选项 |

**Returns:**
com.aspose.email.MailTips[] - [MailTips](../../com.aspose.email/mailtips) 的数组
### getMailboxInfo() {#getMailboxInfo--}
```
public abstract ExchangeMailboxInfo getMailboxInfo()
```


获取邮箱信息。

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) - [ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) that represents mailbox information
### getMailboxInfo(String mailbox) {#getMailboxInfo-java.lang.String-}
```
public abstract ExchangeMailboxInfo getMailboxInfo(String mailbox)
```


获取邮箱信息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于读取的邮箱。 |

**Returns:**
[ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) - [ExchangeMailboxInfo](../../com.aspose.email/exchangemailboxinfo) that represents mailbox information
### getMailboxSize() {#getMailboxSize--}
```
public abstract long getMailboxSize()
```


获取邮箱的大小。请注意，此操作会对所有子文件夹递归执行，可能需要一些时间

**Returns:**
long - 邮箱大小（字节）
### getMailboxSize(String mailbox) {#getMailboxSize-java.lang.String-}
```
public abstract long getMailboxSize(String mailbox)
```


获取邮箱大小

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 一个邮箱。 |

**Returns:**
long - 邮箱大小（字节）
### getMailboxSizeEx(String folderUri) {#getMailboxSizeEx-java.lang.String-}
```
public abstract long getMailboxSizeEx(String folderUri)
```


获取邮箱大小。请注意，此操作会递归地对所有子文件夹执行，可能需要一些时间。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 uri |

**Returns:**
long - 邮箱大小（字节）
### getMailboxUri() {#getMailboxUri--}
```
public abstract String getMailboxUri()
```


获取或设置邮箱 URI。

**Returns:**
java.lang.String
### getMailboxes() {#getMailboxes--}
```
public abstract Contact[] getMailboxes()
```


列出具有 smtp 地址的邮箱。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

**Returns:**
com.aspose.email.Contact[] - 表示联系信息的联系人
### getMessageTrackingReport(GetMessageTrackingReportOptions options) {#getMessageTrackingReport-com.aspose.email.GetMessageTrackingReportOptions-}
```
public abstract MessageTrackingReport getMessageTrackingReport(GetMessageTrackingReportOptions options)
```


获取消息跟踪报告

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| options | [GetMessageTrackingReportOptions](../../com.aspose.email/getmessagetrackingreportoptions) | 指定搜索条件的选项 |

**Returns:**
[MessageTrackingReport](../../com.aspose.email/messagetrackingreport) - A found [MessageTrackingReport](../../com.aspose.email/messagetrackingreport) or  null  if no message tracking report was found
### getNotesFolderEventFilter() {#getNotesFolderEventFilter--}
```
public abstract int getNotesFolderEventFilter()
```


指定笔记文件夹的事件类型

**Returns:**
int
### getNotificationTimeout() {#getNotificationTimeout--}
```
public abstract int getNotificationTimeout()
```


定义服务器通知的超时时间

**Returns:**
int
### getNotificationsCheckInterval() {#getNotificationsCheckInterval--}
```
public abstract int getNotificationsCheckInterval()
```


定义通知检查的间隔

**Returns:**
int
### getOutboxFolderEventFilter() {#getOutboxFolderEventFilter--}
```
public abstract int getOutboxFolderEventFilter()
```


指定发件箱文件夹的事件类型

**Returns:**
int
### getReconnectCount() {#getReconnectCount--}
```
public abstract int getReconnectCount()
```


获取或设置连接中断时的重新连接尝试次数。

**Returns:**
int
### getReturnClientRequestId() {#getReturnClientRequestId--}
```
public abstract boolean getReturnClientRequestId()
```


获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。

**Returns:**
boolean
### getRootFolderEventFilter() {#getRootFolderEventFilter--}
```
public abstract int getRootFolderEventFilter()
```


指定根文件夹的事件类型

**Returns:**
int
### getSentItemsFolderEventFilter() {#getSentItemsFolderEventFilter--}
```
public abstract int getSentItemsFolderEventFilter()
```


指定已发送项目文件夹的事件类型

**Returns:**
int
### getServerTimeZoneIds() {#getServerTimeZoneIds--}
```
public abstract String[] getServerTimeZoneIds()
```


GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区 ID 信息。

**Returns:**
java.lang.String[] - 返回在 Exchange 服务器上可用的时区 ID 数组
### getServerTimeZoneIds(Iterable<String> timeZoneIds) {#getServerTimeZoneIds-java.lang.Iterable-java.lang.String--}
```
public abstract String[] getServerTimeZoneIds(Iterable<String> timeZoneIds)
```


GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区 ID 信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeZoneIds | java.lang.Iterable<java.lang.String> | 用于在服务器上检查是否存在的时区标识符。 |

**Returns:**
java.lang.String[] - 返回在 Exchange 服务器上可用的时区 ID 数组
### getServerTimeZoneIds(String[] timeZoneIds) {#getServerTimeZoneIds-java.lang.String...-}
```
public abstract String[] getServerTimeZoneIds(String[] timeZoneIds)
```


GetServerTimeZoneIds 返回 Exchange 服务器上可用的时区 ID 信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| timeZoneIds | java.lang.String[] | 用于在服务器上检查是否存在的时区标识符。 |

**Returns:**
java.lang.String[] - 返回在 Exchange 服务器上可用的时区 ID 数组
### getServerVersion() {#getServerVersion--}
```
public abstract int getServerVersion()
```


获取有关当前 MS Exchange 版本的信息。

**Returns:**
int
### getTasksFolderEventFilter() {#getTasksFolderEventFilter--}
```
public abstract int getTasksFolderEventFilter()
```


指定任务文件夹的事件类型

**Returns:**
int
### getTimezoneId() {#getTimezoneId--}
```
public abstract String getTimezoneId()
```


获取或设置时区标识

**Returns:**
java.lang.String
### getUMConfiguration() {#getUMConfiguration--}
```
public abstract UnifiedMessagingConfiguration getUMConfiguration()
```


检索统一消息配置

**Returns:**
[UnifiedMessagingConfiguration](../../com.aspose.email/unifiedmessagingconfiguration) - Returns unified messaging configuration
### getUseDateInLogFileName() {#getUseDateInLogFileName--}
```
public abstract boolean getUseDateInLogFileName()
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Returns:**
boolean
### getUseSlashAsFolderSeparator() {#getUseSlashAsFolderSeparator--}
```
public abstract boolean getUseSlashAsFolderSeparator()
```


获取或设置决定是否使用斜杠 '/' 作为文件夹分隔符的值。

**Returns:**
boolean
### getUserConfiguration(UserConfigurationName userConfigurationName) {#getUserConfiguration-com.aspose.email.UserConfigurationName-}
```
public abstract UserConfiguration getUserConfiguration(UserConfigurationName userConfigurationName)
```


获取指定的用户配置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userConfigurationName | [UserConfigurationName](../../com.aspose.email/userconfigurationname) | 指定要搜索的用户配置 |

**Returns:**
[UserConfiguration](../../com.aspose.email/userconfiguration) - A received [UserConfiguration](../../com.aspose.email/userconfiguration)
### getVersionInfo() {#getVersionInfo--}
```
public abstract String getVersionInfo()
```


返回 Exchange 服务器版本信息

**Returns:**
java.lang.String - 返回 Exchange 服务器版本信息
### impersonateUser(int valueType, String value) {#impersonateUser-int-java.lang.String-}
```
public abstract void impersonateUser(int valueType, String value)
```


模拟该用户。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| valueType | int | 用于模拟的 ItemChoiceType 枚举值。 |
| value | java.lang.String | 项目名称。 |

### listAppointments() {#listAppointments--}
```
public abstract Appointment[] listAppointments()
```


检索默认日历文件夹的约会列表

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(boolean recursive) {#listAppointments-boolean-}
```
public abstract Appointment[] listAppointments(boolean recursive)
```


检索默认日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(MailQuery query) {#listAppointments-com.aspose.email.MailQuery-}
```
public abstract Appointment[] listAppointments(MailQuery query)
```


检索默认日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(MailQuery query, boolean recursive) {#listAppointments-com.aspose.email.MailQuery-boolean-}
```
public abstract Appointment[] listAppointments(MailQuery query, boolean recursive)
```


检索默认日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(String folderUri) {#listAppointments-java.lang.String-}
```
public abstract Appointment[] listAppointments(String folderUri)
```


检索指定日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(String folderUri, boolean recursive) {#listAppointments-java.lang.String-boolean-}
```
public abstract Appointment[] listAppointments(String folderUri, boolean recursive)
```


检索指定日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(String folderUri, MailQuery query) {#listAppointments-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract Appointment[] listAppointments(String folderUri, MailQuery query)
```


检索指定日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointments(String folderUri, MailQuery query, boolean recursive) {#listAppointments-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract Appointment[] listAppointments(String folderUri, MailQuery query, boolean recursive)
```


检索指定日历文件夹的约会列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
com.aspose.email.Appointment[] - 返回约会数组
### listAppointmentsByPage(MailQuery query, int itemsPerPage) {#listAppointmentsByPage-com.aspose.email.MailQuery-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(MailQuery query, int itemsPerPage)
```


检索日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |
| itemsPerPage | int | 页面中的项目数量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(MailQuery query, int itemsPerPage, int itemOffset) {#listAppointmentsByPage-com.aspose.email.MailQuery-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(MailQuery query, int itemsPerPage, int itemOffset)
```


检索日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |
| itemsPerPage | int | 页面中的项目数量 |
| itemOffset | int | 视图中下一个项目的偏移量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(int itemsPerPage) {#listAppointmentsByPage-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(int itemsPerPage)
```


检索日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | int | 页面中的项目数量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(int itemsPerPage, int itemOffset) {#listAppointmentsByPage-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(int itemsPerPage, int itemOffset)
```


检索日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemsPerPage | int | 页面中的项目数量 |
| itemOffset | int | 视图中下一个项目的偏移量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage) {#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage)
```


检索指定日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |
| itemsPerPage | int | 页面中的项目数量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage, int itemOffset) {#listAppointmentsByPage-java.lang.String-com.aspose.email.MailQuery-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, MailQuery query, int itemsPerPage, int itemOffset)
```


检索指定日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示约会搜索条件 |
| itemsPerPage | int | 页面中的项目数量 |
| itemOffset | int | 视图中下一个项目的偏移量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listAppointmentsByPage(String folderUri, int itemsPerPage) {#listAppointmentsByPage-java.lang.String-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, int itemsPerPage)
```


检索指定日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| itemsPerPage | int | 页面中的项目数量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns collection of appointments
### listAppointmentsByPage(String folderUri, int itemsPerPage, int itemOffset) {#listAppointmentsByPage-java.lang.String-int-int-}
```
public abstract AppointmentPageInfo listAppointmentsByPage(String folderUri, int itemsPerPage, int itemOffset)
```


检索指定日历文件夹的约会页面

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索约会的文件夹。 |
| itemsPerPage | int | 页面中的项目数量 |
| itemOffset | int | 视图中下一个项目的偏移量 |

**Returns:**
[AppointmentPageInfo](../../com.aspose.email/appointmentpageinfo) - Returns page with appointments
### listContacts(String folderUri) {#listContacts-java.lang.String-}
```
public abstract MapiContact[] listContacts(String folderUri)
```


列出位于服务器上指定文件夹中的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹的 URI |

**Returns:**
com.aspose.email.MapiContact[] - 一个读取的 [MapiContact](../../com.aspose.email/mapicontact) 数组，表示联系信息
### listContacts(String folderUri, Iterable<PropertyDescriptor> mapiProperties) {#listContacts-java.lang.String-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract MapiContact[] listContacts(String folderUri, Iterable<PropertyDescriptor> mapiProperties)
```


列出位于服务器上指定文件夹中的联系人

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 用于搜索联系人的文件夹 |
| mapiProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 所需的额外 mapi 属性 |

**Returns:**
com.aspose.email.MapiContact[] - 一个读取的 [MapiContact](../../com.aspose.email/mapicontact) 数组，表示联系信息
### listDelegates(String mailbox) {#listDelegates-java.lang.String-}
```
public abstract ExchangeDelegateUserCollection listDelegates(String mailbox)
```


列出在指定邮箱上被授予访问权限的用户。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 一个邮箱。 |

**Returns:**
[ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) - A [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) representing the delegate users.
### listDistributionLists() {#listDistributionLists--}
```
public abstract ExchangeDistributionList[] listDistributionLists()
```


列出私有分发列表。

**Returns:**
com.aspose.email.ExchangeDistributionList[] - 一个 [ExchangeDistributionList](../../com.aspose.email/exchangedistributionlist) 数组，表示分发列表信息。
### listItems(String folder) {#listItems-java.lang.String-}
```
public abstract String[] listItems(String folder)
```


检索指定文件夹中项目 URI 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索项目的文件夹 |

**Returns:**
java.lang.String[] - 返回项目 URI 列表
### listItems(String folder, MailQuery query) {#listItems-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract String[] listItems(String folder, MailQuery query)
```


检索指定文件夹中项目 URI 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索项目的文件夹 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 选择项目的附加条件 |

**Returns:**
java.lang.String[] - 返回项目 URI 列表
### listItems(String folder, MailQuery query, boolean recursive) {#listItems-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract String[] listItems(String folder, MailQuery query, boolean recursive)
```


检索指定文件夹中项目 URI 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索项目的文件夹 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 选择项目的附加条件 |
| recursive | boolean | 指定请求是否应递归。 |

**Returns:**
java.lang.String[] - 返回项目 URI 列表
### listItems(String mailbox, String folder) {#listItems-java.lang.String-java.lang.String-}
```
public abstract String[] listItems(String mailbox, String folder)
```


检索指定文件夹中项目 URI 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | java.lang.String | 用于搜索项目的文件夹 |

**Returns:**
java.lang.String[] - 返回项目 URI 列表
### listItems(String mailbox, String folder, MailQuery query) {#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract String[] listItems(String mailbox, String folder, MailQuery query)
```


检索指定文件夹中项目 URI 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | java.lang.String | 用于搜索项目的文件夹 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 选择项目的附加条件 |

**Returns:**
java.lang.String[] - 返回项目 URI 列表
### listItems(String mailbox, String folder, MailQuery query, boolean recursive) {#listItems-java.lang.String-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract String[] listItems(String mailbox, String folder, MailQuery query, boolean recursive)
```


检索指定文件夹中项目 URI 列表

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | java.lang.String | 用于搜索项目的文件夹 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 选择项目的附加条件 |
| recursive | boolean | 指定请求是否应递归。 |

**Returns:**
java.lang.String[] - 返回项目 URI 列表
### listMailboxes() {#listMailboxes--}
```
public abstract MapiContactCollection listMailboxes()
```


列出邮箱。

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contact information.
### listMailboxes(String filter) {#listMailboxes-java.lang.String-}
```
public abstract MapiContactCollection listMailboxes(String filter)
```


请注意，此重写的方法适用于 Exchange Server 2013 及更高版本。列出邮箱。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filter | java.lang.String | 过滤字符串 |

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contact information.
### listMessages() {#listMessages--}
```
public abstract ExchangeMessageInfoCollection listMessages()
```


列出收件箱文件夹中的邮件。

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) from inbox folder.
### listMessages(Iterable<String> iDs) {#listMessages-java.lang.Iterable-java.lang.String--}
```
public abstract ExchangeMessageInfoCollection listMessages(Iterable<String> iDs)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| iDs | java.lang.Iterable<java.lang.String> | 消息 ID 的枚举 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages with.
### listMessages(String folder) {#listMessages-java.lang.String-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, boolean recursive) {#listMessages-java.lang.String-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, boolean recursive)
```


列出指定文件夹中的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹 |
| recursive | boolean | 指示是否递归列出 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessages(String folder, MailQuery query) {#listMessages-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, MailQuery query)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示消息搜索条件。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String folder, MailQuery query, boolean recursive) {#listMessages-java.lang.String-com.aspose.email.MailQuery-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, MailQuery query, boolean recursive)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示消息搜索条件。 |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String folder, int maxNumberOfMessages) {#listMessages-java.lang.String-int-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| maxNumberOfMessages | int | 最大消息数 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessages(String folder, int maxNumberOfMessages, MailQuery query) {#listMessages-java.lang.String-int-com.aspose.email.MailQuery-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages, MailQuery query)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| maxNumberOfMessages | int | 最大消息数。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示消息搜索条件。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String folder, int maxNumberOfMessages, MailQuery query, boolean recursive) {#listMessages-java.lang.String-int-com.aspose.email.MailQuery-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String folder, int maxNumberOfMessages, MailQuery query, boolean recursive)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| maxNumberOfMessages | int | 最大消息数。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示消息搜索条件。 |
| recursive | boolean | 指示是否进行递归列出。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessages(String mailbox, String folder, boolean recursive) {#listMessages-java.lang.String-java.lang.String-boolean-}
```
public abstract ExchangeMessageInfoCollection listMessages(String mailbox, String folder, boolean recursive)
```


列出指定文件夹中的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹 |
| recursive | boolean | 指示是否递归列出 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessages(String mailbox, String folder, MailQuery query) {#listMessages-java.lang.String-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract ExchangeMessageInfoCollection listMessages(String mailbox, String folder, MailQuery query)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于初始化文件夹 ID 类的邮箱。 |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示消息搜索条件。 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages) {#listMessagesByMaxNumberOfMessages-java.lang.String-int-}
```
public abstract ExchangeMessageInfoCollection listMessagesByMaxNumberOfMessages(String folder, int maxNumberOfMessages)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| maxNumberOfMessages | int | 最大消息数 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessagesByOption(String folder, int options) {#listMessagesByOption-java.lang.String-int-}
```
public abstract ExchangeMessageInfoCollection listMessagesByOption(String folder, int options)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| 选项 | int | 指定列表的设置 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection)
### listMessagesByOption(String folder, int maxNumberOfMessages, int options) {#listMessagesByOption-java.lang.String-int-int-}
```
public abstract ExchangeMessageInfoCollection listMessagesByOption(String folder, int maxNumberOfMessages, int options)
```


列出消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 文件夹。 |
| maxNumberOfMessages | int | 最大消息数 |
| 选项 | int | 指定列表的设置 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - A  ExchangeMessageInfoCollection 
### listMessagesByPage(String folder, MailQuery query, int itemsPerPage) {#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, MailQuery query, int itemsPerPage)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示搜索条件。 |
| itemsPerPage | int | 页面中的项目数量 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, MailQuery query, int itemsPerPage, int offset) {#listMessagesByPage-java.lang.String-com.aspose.email.MailQuery-int-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, MailQuery query, int itemsPerPage, int offset)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| query | [MailQuery](../../com.aspose.email/mailquery) | [MailQuery](../../com.aspose.email/mailquery) 表示搜索条件。 |
| itemsPerPage | int | 页面中的项目数量 |
| 偏移量 | int | 视图中下一页的偏移量 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, PageInfo pageInfo) {#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, PageInfo pageInfo)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| pageInfo | [PageInfo](../../com.aspose.email/pageinfo) | 页面信息 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, PageInfo pageInfo, int options) {#listMessagesByPage-java.lang.String-com.aspose.email.PageInfo-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, PageInfo pageInfo, int options)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| pageInfo | [PageInfo](../../com.aspose.email/pageinfo) | 页面信息 |
| 选项 | int | 指定列表的设置 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, int itemsPerPage) {#listMessagesByPage-java.lang.String-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, int itemsPerPage)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| itemsPerPage | int | 页面中的项目数量 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, int itemsPerPage, int offset) {#listMessagesByPage-java.lang.String-int-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, int itemsPerPage, int offset)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| itemsPerPage | int | 页面中的项目数量 |
| 偏移量 | int | 视图中下一页的偏移量 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPage(String folder, int itemsPerPage, int pageOffset, int options) {#listMessagesByPage-java.lang.String-int-int-int-}
```
public abstract ExchangeMessagePageInfo listMessagesByPage(String folder, int itemsPerPage, int pageOffset, int options)
```


列出指定文件夹中的邮件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹。 |
| itemsPerPage | int | 页面中的项目数量 |
| pageOffset | int | 视图中下一个项目的偏移量 |
| 选项 | int | 指定列表的设置 |

**Returns:**
[ExchangeMessagePageInfo](../../com.aspose.email/exchangemessagepageinfo) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder.
### listMessagesByPropertyDescriptor(String folder, int options, Iterable<PropertyDescriptor> extendedProperties) {#listMessagesByPropertyDescriptor-java.lang.String-int-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract ExchangeMessageInfoCollection listMessagesByPropertyDescriptor(String folder, int options, Iterable<PropertyDescriptor> extendedProperties)
```


列出指定文件夹中的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 用于搜索消息的文件夹 |
| 选项 | int | 指定列表的设置 |
| extendedProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 检索到的邮件的扩展属性 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessagesFromPublicFolder(ExchangeFolderInfo folder) {#listMessagesFromPublicFolder-com.aspose.email.ExchangeFolderInfo-}
```
public abstract ExchangeMessageInfoCollection listMessagesFromPublicFolder(ExchangeFolderInfo folder)
```


获取公共文件夹中的邮件集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folder | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) 表示文件夹信息 |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listMessagesFromPublicFolder(String folderUri) {#listMessagesFromPublicFolder-java.lang.String-}
```
public abstract ExchangeMessageInfoCollection listMessagesFromPublicFolder(String folderUri)
```


获取公共文件夹中的邮件集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹的 URI |

**Returns:**
[ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) - [ExchangeMessageInfoCollection](../../com.aspose.email/exchangemessageinfocollection) that contains messages from the specified folder
### listPublicFolders() {#listPublicFolders--}
```
public abstract ExchangeFolderInfoCollection listPublicFolders()
```


获取根公共文件夹中的公共文件夹集合

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the root public folder
### listSubFolders(ExchangeFolderInfo parentFolder) {#listSubFolders-com.aspose.email.ExchangeFolderInfo-}
```
public abstract ExchangeFolderInfoCollection listSubFolders(ExchangeFolderInfo parentFolder)
```


获取父级中的子公共文件夹集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolder | [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) | 父级 [ExchangeFolderInfo](../../com.aspose.email/exchangefolderinfo) |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFolders(String parentFolderUri) {#listSubFolders-java.lang.String-}
```
public abstract ExchangeFolderInfoCollection listSubFolders(String parentFolderUri)
```


获取父级中的子文件夹集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹的 URI |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFolders(String mailbox, String parentFolderUri) {#listSubFolders-java.lang.String-java.lang.String-}
```
public abstract ExchangeFolderInfoCollection listSubFolders(String mailbox, String parentFolderUri)
```


获取父级中的子文件夹集合

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 邮箱 | java.lang.String | 用于初始化文件夹 ID 类的邮箱。 |
| parentFolderUri | java.lang.String | 父文件夹 |

**Returns:**
[ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) - [ExchangeFolderInfoCollection](../../com.aspose.email/exchangefolderinfocollection) that contains subfolders from the parent folder
### listSubFoldersByPage(String parentFolderUri, PageInfo page) {#listSubFoldersByPage-java.lang.String-com.aspose.email.PageInfo-}
```
public abstract ExchangeFolderPageInfo listSubFoldersByPage(String parentFolderUri, PageInfo page)
```


在给定的父文件夹中搜索指定文件夹，方法支持分页。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹 URI |
| page | [PageInfo](../../com.aspose.email/pageinfo) | 页面信息 |

**Returns:**
[ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) - A [ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) containing the found folder if folder name is specified; otherwise, returns all subfolders
### listSubFoldersByPage(String parentFolderUri, int itemsPerPage) {#listSubFoldersByPage-java.lang.String-int-}
```
public abstract ExchangeFolderPageInfo listSubFoldersByPage(String parentFolderUri, int itemsPerPage)
```


在给定的父文件夹中搜索指定的文件夹，支持分页的方法。首次在分页循环中调用。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹 URI |
| itemsPerPage | int | 页面中的文件夹数量 |

**Returns:**
[ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) - A [ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) containing the found folder if folder name is specified; otherwise, returns all subfolders
### listSubFoldersByPage(String parentFolderUri, int itemsPerPage, int pageOffset) {#listSubFoldersByPage-java.lang.String-int-int-}
```
public abstract ExchangeFolderPageInfo listSubFoldersByPage(String parentFolderUri, int itemsPerPage, int pageOffset)
```


在给定的父文件夹中搜索指定文件夹，方法支持分页。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| parentFolderUri | java.lang.String | 父文件夹 URI |
| itemsPerPage | int | 页面中的文件夹数量 |
| pageOffset | int | 视图中下一个项目的偏移量 |

**Returns:**
[ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) - A [ExchangeFolderPageInfo](../../com.aspose.email/exchangefolderpageinfo) containing the found folder if folder name is specified; otherwise, returns all subfolders
### listTasks() {#listTasks--}
```
public abstract TaskCollection listTasks()
```


检索默认文件夹的 Exchange 任务列表。

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder) {#listTasks-java.lang.String-}
```
public abstract TaskCollection listTasks(String folder)
```


检索 Exchange 任务的列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 任务文件夹 |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, MailQuery query) {#listTasks-java.lang.String-com.aspose.email.MailQuery-}
```
public abstract TaskCollection listTasks(String folder, MailQuery query)
```


检索 Exchange 任务的列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 任务文件夹 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 邮件查询 |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, int maxNumberOfItems) {#listTasks-java.lang.String-int-}
```
public abstract TaskCollection listTasks(String folder, int maxNumberOfItems)
```


检索 Exchange 任务的列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 任务文件夹 |
| maxNumberOfItems | int | 最大项目数 |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, int maxNumberOfItems, MailQuery query) {#listTasks-java.lang.String-int-com.aspose.email.MailQuery-}
```
public abstract TaskCollection listTasks(String folder, int maxNumberOfItems, MailQuery query)
```


检索 Exchange 任务的列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 任务文件夹 |
| maxNumberOfItems | int | 最大项目数 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 邮件查询 |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### listTasks(String folder, int maxNumberOfItems, MailQuery query, boolean recursive) {#listTasks-java.lang.String-int-com.aspose.email.MailQuery-boolean-}
```
public abstract TaskCollection listTasks(String folder, int maxNumberOfItems, MailQuery query, boolean recursive)
```


检索 Exchange 任务的列表。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 文件夹 | java.lang.String | 任务文件夹 |
| maxNumberOfItems | int | 最大项目数 |
| query | [MailQuery](../../com.aspose.email/mailquery) | 邮件查询 |
| recursive | boolean | 递归检索任务 |

**Returns:**
[TaskCollection](../../com.aspose.email/taskcollection) - Tasks collection
### loadContactPhoto(ContactPhoto photo) {#loadContactPhoto-com.aspose.email.ContactPhoto-}
```
public abstract void loadContactPhoto(ContactPhoto photo)
```


加载联系人照片的二进制数据

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| photo | [ContactPhoto](../../com.aspose.email/contactphoto) | 联系人照片 |

### mailDisablePublicFolder(String folderUri) {#mailDisablePublicFolder-java.lang.String-}
```
public abstract void mailDisablePublicFolder(String folderUri)
```


禁用公共文件夹的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI |

### mailEnablePublicFolder(String folderUri) {#mailEnablePublicFolder-java.lang.String-}
```
public abstract void mailEnablePublicFolder(String folderUri)
```


启用公共文件夹的邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI |

### markAllItems(boolean read, boolean suppressReadReceipts, Iterable<String> folderIds) {#markAllItems-boolean-boolean-java.lang.Iterable-java.lang.String--}
```
public abstract void markAllItems(boolean read, boolean suppressReadReceipts, Iterable<String> folderIds)
```


标记指定文件夹中的所有项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 已读 | boolean | 设置指定文件夹中邮件的已读/未读状态。True 将文件夹中的邮件标记为已读。False 将邮件标记为未读。 |
| suppressReadReceipts | boolean | True 表示抑制发送邮件的已读回执；否则为 false。 |
| folderIds | java.lang.Iterable<java.lang.String> | 用于处理的文件夹 URI 列表。 |

### markAllItems(boolean read, boolean suppressReadReceipts, String[] folderIds) {#markAllItems-boolean-boolean-java.lang.String...-}
```
public abstract void markAllItems(boolean read, boolean suppressReadReceipts, String[] folderIds)
```


标记指定文件夹中的所有项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 已读 | boolean | 设置指定文件夹中邮件的已读/未读状态。True 将文件夹中的邮件标记为已读。False 将邮件标记为未读。 |
| suppressReadReceipts | boolean | True 表示抑制发送邮件的已读回执；否则为 false。 |
| folderIds | java.lang.String[] | 用于处理的文件夹 URI 列表。 |

### markAllItems(boolean read, String[] folderIds) {#markAllItems-boolean-java.lang.String...-}
```
public abstract void markAllItems(boolean read, String[] folderIds)
```


标记指定文件夹中的所有项目。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 已读 | boolean | 设置指定文件夹中邮件的已读/未读状态。True 将文件夹中的邮件标记为已读。False 将邮件标记为未读。 |
| folderIds | java.lang.String[] | 用于处理的文件夹 URI 列表。 |

### markAllItemsAsRead() {#markAllItemsAsRead--}
```
public abstract void markAllItemsAsRead()
```


将收件箱文件夹中的所有项目标记为已读且不发送回执。

### markAllItemsAsRead(Iterable<String> folderIds) {#markAllItemsAsRead-java.lang.Iterable-java.lang.String--}
```
public abstract void markAllItemsAsRead(Iterable<String> folderIds)
```


将指定文件夹中的所有项目标记为已读且不发送回执。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderIds | java.lang.Iterable<java.lang.String> | 用于处理的文件夹 URI 列表。 |

### markAllItemsAsRead(String[] folderIds) {#markAllItemsAsRead-java.lang.String...-}
```
public abstract void markAllItemsAsRead(String[] folderIds)
```


将指定文件夹中的所有项目标记为已读且不发送回执。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderIds | java.lang.String[] | 用于处理的文件夹 URI 列表。 |

### markAllItemsAsUnread() {#markAllItemsAsUnread--}
```
public abstract void markAllItemsAsUnread()
```


将收件箱文件夹中的所有项目标记为未读。

### markAllItemsAsUnread(Iterable<String> folderIds) {#markAllItemsAsUnread-java.lang.Iterable-java.lang.String--}
```
public abstract void markAllItemsAsUnread(Iterable<String> folderIds)
```


将指定文件夹中的所有项目标记为未读。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderIds | java.lang.Iterable<java.lang.String> | 用于处理的文件夹 URI 列表。 |

### markAllItemsAsUnread(String[] folderIds) {#markAllItemsAsUnread-java.lang.String...-}
```
public abstract void markAllItemsAsUnread(String[] folderIds)
```


将指定文件夹中的所有项目标记为未读。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderIds | java.lang.String[] | 用于处理的文件夹 URI 列表。 |

### markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn) {#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--}
```
public abstract String[] markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn)
```


MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | boolean | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | boolean | 指示消息是否已移动到垃圾邮件文件夹。 |
| messageUriEn | java.lang.Iterable<java.lang.String> | 消息 URI 的枚举 |

**Returns:**
java.lang.String[] - 返回已移动到垃圾邮件文件夹的消息 ID 数组。
### markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn, String[][] movedMessageIds, String[][] failedMessageIds, String[][] errorMessages) {#markAsJunk-boolean-boolean-java.lang.Iterable-java.lang.String--java.lang.String-----java.lang.String-----java.lang.String-----}
```
public abstract void markAsJunk(boolean isJunk, boolean moveItem, Iterable<String> messageUriEn, String[][] movedMessageIds, String[][] failedMessageIds, String[][] errorMessages)
```


MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | boolean | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | boolean | 指示消息是否已移动到垃圾邮件文件夹。 |
| messageUriEn | java.lang.Iterable<java.lang.String> | 消息 URI 的枚举 |
| movedMessageIds | java.lang.String[][] | 返回已移动到垃圾邮件文件夹的消息 ID 数组。 |
| failedMessageIds | java.lang.String[][] | 返回未移动到垃圾邮件文件夹的消息 ID 数组。 |
| errorMessages | java.lang.String[][] | 失败操作的错误信息 |

### markAsJunk(boolean isJunk, boolean moveItem, String[] messageUriEn) {#markAsJunk-boolean-boolean-java.lang.String...-}
```
public abstract String[] markAsJunk(boolean isJunk, boolean moveItem, String[] messageUriEn)
```


MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | boolean | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| moveItem | boolean | 指示消息是否已移动到垃圾邮件文件夹。 |
| messageUriEn | java.lang.String[] | 消息 URI 数组 |

**Returns:**
java.lang.String[] - 返回已移动到垃圾邮件文件夹的消息 ID 数组。
### markAsJunk(boolean isJunk, Iterable<String> messageUriEn) {#markAsJunk-boolean-java.lang.Iterable-java.lang.String--}
```
public abstract String[] markAsJunk(boolean isJunk, Iterable<String> messageUriEn)
```


MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | boolean | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| messageUriEn | java.lang.Iterable<java.lang.String> | 消息 URI 的枚举 |

**Returns:**
java.lang.String[] - 返回被标记为垃圾邮件的消息项 ID。
### markAsJunk(boolean isJunk, String[] messageUriEn) {#markAsJunk-boolean-java.lang.String...-}
```
public abstract String[] markAsJunk(boolean isJunk, String[] messageUriEn)
```


MarkAsJunk 方法将邮件移动到垃圾邮件文件夹并阻止发件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| isJunk | boolean | 指示消息是否被标记为垃圾邮件。如果值为 true，则将发件人添加到阻止列表；如果值为 false，则将发件人从阻止列表中移除。 |
| messageUriEn | java.lang.String[] | 消息 URI 数组 |

**Returns:**
java.lang.String[] - 返回已移动到垃圾邮件文件夹的消息 ID 数组。
### moveConversationItems(String conversationId, String destinationFolderId) {#moveConversationItems-java.lang.String-java.lang.String-}
```
public abstract void moveConversationItems(String conversationId, String destinationFolderId)
```


将会话项目移动到指定的目标文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要删除的会话 Id |
| destinationFolderId | java.lang.String | 要将项目移动到的文件夹 ID |

### moveConversationItems(String conversationId, String contextFolderId, String destinationFolderId) {#moveConversationItems-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract void moveConversationItems(String conversationId, String contextFolderId, String destinationFolderId)
```


将位于指定文件夹中的会话项目移动到指定的目标文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要移动的会话 ID |
| contextFolderId | java.lang.String | 要从中移动会话项目的文件夹 ID。注意：如果设置为 null（或空），则会移动所有会话项目。 |
| destinationFolderId | java.lang.String | 要将项目移动到的文件夹 ID |

### moveItem(String itemUri, String destinationFolderUri) {#moveItem-java.lang.String-java.lang.String-}
```
public abstract String moveItem(String itemUri, String destinationFolderUri)
```


将项目移动到指定文件夹

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| itemUri | java.lang.String | 项目 URI |
| destinationFolderUri | java.lang.String | 目标文件夹 URI |

**Returns:**
java.lang.String - 已移动消息的 URI
### playOnPhone(String messageId, String dialString) {#playOnPhone-java.lang.String-java.lang.String-}
```
public abstract String playOnPhone(String messageId, String dialString)
```


PlayOnPhone 操作发起外拨电话并通过电话播放消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageId | java.lang.String | 指定消息 ID。 |
| dialString | java.lang.String | 指定用于播放消息的电话号码。 |

**Returns:**
java.lang.String - 返回电话呼叫 ID
### removeHeader(String name) {#removeHeader-java.lang.String-}
```
public abstract void removeHeader(String name)
```


在 EWS 请求中从 WebHeaderCollection 中移除 WebHeader。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 标头名称 |

### reply(MailMessage message, ExchangeMessageInfo referencedMessage) {#reply-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-}
```
public abstract void reply(MailMessage message, ExchangeMessageInfo referencedMessage)
```


回复发件人的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示预先撰写的回复消息的 [MailMessage](../../com.aspose.email/mailmessage)。 |
| referencedMessage | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | 该 [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) 表示原始消息。 |

### reply(MailMessage message, String referencedUri) {#reply-com.aspose.email.MailMessage-java.lang.String-}
```
public abstract void reply(MailMessage message, String referencedUri)
```


回复发件人的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示预先撰写的回复消息的 [MailMessage](../../com.aspose.email/mailmessage)。 |
| referencedUri | java.lang.String | 该 URI 表示原始消息。 |

### replyAll(MailMessage message, ExchangeMessageInfo referencedMessage) {#replyAll-com.aspose.email.MailMessage-com.aspose.email.ExchangeMessageInfo-}
```
public abstract void replyAll(MailMessage message, ExchangeMessageInfo referencedMessage)
```


回复发件人及消息的所有收件人。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示预先撰写的回复消息的 [MailMessage](../../com.aspose.email/mailmessage)。 |
| referencedMessage | [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) | 该 [ExchangeMessageInfo](../../com.aspose.email/exchangemessageinfo) 表示原始消息。 |

### resetImpersonation() {#resetImpersonation--}
```
public abstract void resetImpersonation()
```


执行冒充重置。

### resetSubscription() {#resetSubscription--}
```
public abstract void resetSubscription()
```


重置所有订阅

### resolveContact(String unresolvedEntry) {#resolveContact-java.lang.String-}
```
public abstract MapiContactCollection resolveContact(String unresolvedEntry)
```


解析模糊的邮箱名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | 要解析的联系人名称。 |

**Returns:**
[MapiContactCollection](../../com.aspose.email/mapicontactcollection) - A [MapiContactCollection](../../com.aspose.email/mapicontactcollection) that represents contacts information.
### resolveContacts(String unresolvedEntry) {#resolveContacts-java.lang.String-}
```
public abstract Contact[] resolveContacts(String unresolvedEntry)
```


解析模糊的邮箱显示名称。注意：返回的联系人最大数量为 100。这是所使用的 Exchange 命令的限制。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | 要解析的联系人名称。 |

**Returns:**
com.aspose.email.Contact[] - 一个包含 [Contact](../../com.aspose.email/contact) 对象的数组。
### resolveContacts(String unresolvedEntry, int options) {#resolveContacts-java.lang.String-int-}
```
public abstract Contact[] resolveContacts(String unresolvedEntry, int options)
```


解析模糊的电子邮件地址和显示名称。注意：返回的联系人最大数量为 100。这是所使用的 EWS 操作的限制。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| unresolvedEntry | java.lang.String | 要解析的联系人名称 |
| 选项 | int | 枚举联系人列表选项 |

**Returns:**
com.aspose.email.Contact[] - 表示联系人信息的联系人
### restore(PersonalStorage pst, RestoreSettings settings) {#restore-com.aspose.email.PersonalStorage-com.aspose.email.RestoreSettings-}
```
public abstract void restore(PersonalStorage pst, RestoreSettings settings)
```


从给定的个人存储中恢复指定的 Exchange 文件夹。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pst | [PersonalStorage](../../com.aspose.email/personalstorage) | 包含已备份 Exchange 文件夹的个人存储。 |
| settings | [RestoreSettings](../../com.aspose.email/restoresettings) | 恢复设置。 |

### saveMessage(String messageUri, OutputStream stream) {#saveMessage-java.lang.String-java.io.OutputStream-}
```
public abstract void saveMessage(String messageUri, OutputStream stream)
```


保存消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |
| stream | java.io.OutputStream | 该流。 |

### saveMessage(String messageUri, String path) {#saveMessage-java.lang.String-java.lang.String-}
```
public abstract void saveMessage(String messageUri, String path)
```


保存消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |
| 路径 | java.lang.String | 保存消息的路径。 |

### saveMessageInternal(String messageUri, System.IO.Stream stream) {#saveMessageInternal-java.lang.String-com.aspose.ms.System.IO.Stream-}
```
public abstract void saveMessageInternal(String messageUri, System.IO.Stream stream)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String |  |
| stream | com.aspose.ms.System.IO.Stream |  |

### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public abstract void send(MailMessage message)
```


发送指定的消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 消息。 |

### send(MailMessage message, FollowUpOptions messageOptions) {#send-com.aspose.email.MailMessage-com.aspose.email.FollowUpOptions-}
```
public abstract void send(MailMessage message, FollowUpOptions messageOptions)
```


发送消息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 要发送的 [MailMessage](../../com.aspose.email/mailmessage)。 |
| messageOptions | [FollowUpOptions](../../com.aspose.email/followupoptions) | 表示使用跟进标记和投票按钮的附加选项的 [FollowUpOptions](../../com.aspose.email/followupoptions)。 |

### send(String from, String to, String subject, String body) {#send-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract void send(String from, String to, String subject, String body)
```


发送指定的消息

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 发件人 | java.lang.String | 发件人地址 |
| 至 | java.lang.String | 收件人地址 |
| 主题 | java.lang.String | 消息的主题 |
| 正文 | java.lang.String | 消息的正文 |

### setCalendarFolderEventFilter(int value) {#setCalendarFolderEventFilter-int-}
```
public abstract void setCalendarFolderEventFilter(int value)
```


指定日历文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setContactsFolderEventFilter(int value) {#setContactsFolderEventFilter-int-}
```
public abstract void setContactsFolderEventFilter(int value)
```


指定联系人文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setConversationReadState(String conversationId, boolean isRead) {#setConversationReadState-java.lang.String-boolean-}
```
public abstract void setConversationReadState(String conversationId, boolean isRead)
```


将对话项的已读状态设置为指定值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要更改的会话 ID |
| isRead | boolean | 一个用于设置会话中项目已读状态的标志。 |

### setConversationReadState(String conversationId, String contextFolderId, boolean isRead) {#setConversationReadState-java.lang.String-java.lang.String-boolean-}
```
public abstract void setConversationReadState(String conversationId, String contextFolderId, boolean isRead)
```


将位于指定文件夹中的对话项的已读状态设置为指定值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| conversationId | java.lang.String | 要更改的会话 ID |
| contextFolderId | java.lang.String | 会话项目所在文件夹的 ID。注意：如果设置为 null（或空），将复制所有会话项目 |
| isRead | boolean | 一个用于设置会话中项目已读状态的标志。 |

### setCurrentCalendarFolderUri(String value) {#setCurrentCalendarFolderUri-java.lang.String-}
```
public abstract void setCurrentCalendarFolderUri(String value)
```


获取或设置当前日历文件夹的 URI

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setDeletedItemsFolderEventFilter(int value) {#setDeletedItemsFolderEventFilter-int-}
```
public abstract void setDeletedItemsFolderEventFilter(int value)
```


指定已删除项目文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setDraftsFolderEventFilter(int value) {#setDraftsFolderEventFilter-int-}
```
public abstract void setDraftsFolderEventFilter(int value)
```


指定草稿文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setEnableDecompression(boolean value) {#setEnableDecompression-boolean-}
```
public abstract void setEnableDecompression(boolean value)
```


获取或设置指示是否启用解压缩的值

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setInboxFolderEventFilter(int value) {#setInboxFolderEventFilter-int-}
```
public abstract void setInboxFolderEventFilter(int value)
```


指定收件箱文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setJournalFolderEventFilter(int value) {#setJournalFolderEventFilter-int-}
```
public abstract void setJournalFolderEventFilter(int value)
```


指定日志文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setLogFileName(String value) {#setLogFileName-java.lang.String-}
```
public abstract void setLogFileName(String value)
```


获取或设置日志文件名

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMailboxUri(String value) {#setMailboxUri-java.lang.String-}
```
public abstract void setMailboxUri(String value)
```


获取或设置邮箱 URI。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setNotesFolderEventFilter(int value) {#setNotesFolderEventFilter-int-}
```
public abstract void setNotesFolderEventFilter(int value)
```


指定笔记文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setNotificationTimeout(int value) {#setNotificationTimeout-int-}
```
public abstract void setNotificationTimeout(int value)
```


定义服务器通知的超时时间

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setNotificationsCheckInterval(int value) {#setNotificationsCheckInterval-int-}
```
public abstract void setNotificationsCheckInterval(int value)
```


定义通知检查的间隔

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setOutboxFolderEventFilter(int value) {#setOutboxFolderEventFilter-int-}
```
public abstract void setOutboxFolderEventFilter(int value)
```


指定发件箱文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setReadFlag(String messageUri) {#setReadFlag-java.lang.String-}
```
public abstract void setReadFlag(String messageUri)
```


设置已读标记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |

### setReadFlag(String messageUri, boolean isRead) {#setReadFlag-java.lang.String-boolean-}
```
public abstract void setReadFlag(String messageUri, boolean isRead)
```


将指定的消息标记为已读。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| messageUri | java.lang.String | 消息 URI。 |
| isRead | boolean | 指示消息是否已读的值 |

### setReconnectCount(int value) {#setReconnectCount-int-}
```
public abstract void setReconnectCount(int value)
```


获取或设置连接中断时的重新连接尝试次数。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setReturnClientRequestId(boolean value) {#setReturnClientRequestId-boolean-}
```
public abstract void setReturnClientRequestId(boolean value)
```


获取或设置一个标志，以指示客户端是否需要服务器端返回请求 ID。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setRootFolderEventFilter(int value) {#setRootFolderEventFilter-int-}
```
public abstract void setRootFolderEventFilter(int value)
```


指定根文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setSentItemsFolderEventFilter(int value) {#setSentItemsFolderEventFilter-int-}
```
public abstract void setSentItemsFolderEventFilter(int value)
```


指定已发送项目文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTasksFolderEventFilter(int value) {#setTasksFolderEventFilter-int-}
```
public abstract void setTasksFolderEventFilter(int value)
```


指定任务文件夹的事件类型

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setTimezoneId(String value) {#setTimezoneId-java.lang.String-}
```
public abstract void setTimezoneId(String value)
```


获取或设置时区标识

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseDateInLogFileName(boolean value) {#setUseDateInLogFileName-boolean-}
```
public abstract void setUseDateInLogFileName(boolean value)
```


获取或设置一个值，指示是否需要在日志文件名中使用日期。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setUseSlashAsFolderSeparator(boolean value) {#setUseSlashAsFolderSeparator-boolean-}
```
public abstract void setUseSlashAsFolderSeparator(boolean value)
```


获取或设置决定是否使用斜杠 '/' 作为文件夹分隔符的值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### syncFolder(SyncState syncState) {#syncFolder-com.aspose.email.SyncState-}
```
public abstract SyncFolderResult syncFolder(SyncState syncState)
```


检索指定文件夹中项目的更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| syncState | [SyncState](../../com.aspose.email/syncstate) | 同步状态。 |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri) {#syncFolder-java.lang.String-}
```
public abstract SyncFolderResult syncFolder(String folderUri)
```


检索指定文件夹中项目和子文件夹的更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri, int syncType) {#syncFolder-java.lang.String-int-}
```
public abstract SyncFolderResult syncFolder(String folderUri, int syncType)
```


检索指定文件夹中项目和子文件夹的更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI |
| syncType | int | 文件夹同步类型 |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri, String syncState) {#syncFolder-java.lang.String-java.lang.String-}
```
public abstract SyncFolderResult syncFolder(String folderUri, String syncState)
```


检索指定文件夹中项目的更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI |
| syncState | java.lang.String | 可选的同步状态。首次同步时必须为 null。 |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### syncFolder(String folderUri, String syncState, Iterable<String> ignoreList) {#syncFolder-java.lang.String-java.lang.String-java.lang.Iterable-java.lang.String--}
```
public abstract SyncFolderResult syncFolder(String folderUri, String syncState, Iterable<String> ignoreList)
```


检索指定文件夹中项目的更改。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| folderUri | java.lang.String | 文件夹 URI |
| syncState | java.lang.String | 可选的同步状态。首次同步时必须为 null。 |
| ignoreList | java.lang.Iterable<java.lang.String> | 可选的应被忽略的项目 URI 列表。 |

**Returns:**
[SyncFolderResult](../../com.aspose.email/syncfolderresult) - Returns result of SyncFolder operation.
### updateAppointment(Appointment appointment) {#updateAppointment-com.aspose.email.Appointment-}
```
public abstract void updateAppointment(Appointment appointment)
```


更新约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | 日历约会。 |

### updateAppointment(Appointment appointment, String folderUri) {#updateAppointment-com.aspose.email.Appointment-java.lang.String-}
```
public abstract void updateAppointment(Appointment appointment, String folderUri)
```


更新约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [Appointment](../../com.aspose.email/appointment) | 日历约会。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

### updateAppointment(MapiCalendar appointment) {#updateAppointment-com.aspose.email.MapiCalendar-}
```
public abstract void updateAppointment(MapiCalendar appointment)
```


更新约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | 日历约会。 |

### updateAppointment(MapiCalendar appointment, String folderUri) {#updateAppointment-com.aspose.email.MapiCalendar-java.lang.String-}
```
public abstract void updateAppointment(MapiCalendar appointment, String folderUri)
```


更新约会。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| appointment | [MapiCalendar](../../com.aspose.email/mapicalendar) | 日历约会。 |
| folderUri | java.lang.String | 约会父文件夹的 URI。 |

### updateContact(Contact contact) {#updateContact-com.aspose.email.Contact-}
```
public abstract void updateContact(Contact contact)
```


更新 Exchange 存储中的联系人项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | 联系人项目 |

### updateContact(MapiContact contact) {#updateContact-com.aspose.email.MapiContact-}
```
public abstract void updateContact(MapiContact contact)
```


更新 Exchange 存储中的联系人项。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contact | [MapiContact](../../com.aspose.email/mapicontact) | 联系人项目 |

### updateDelegate(ExchangeDelegateUser delegateUser, String mailbox) {#updateDelegate-com.aspose.email.ExchangeDelegateUser-java.lang.String-}
```
public abstract void updateDelegate(ExchangeDelegateUser delegateUser, String mailbox)
```


更新已获准访问指定邮箱的委托用户设置。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUser | [ExchangeDelegateUser](../../com.aspose.email/exchangedelegateuser) | 新的委托用户设置。 |
| 邮箱 | java.lang.String | 委托用户被授予访问权限的邮箱。 |

### updateDelegates(ExchangeDelegateUserCollection delegateUsers, String mailbox) {#updateDelegates-com.aspose.email.ExchangeDelegateUserCollection-java.lang.String-}
```
public abstract void updateDelegates(ExchangeDelegateUserCollection delegateUsers, String mailbox)
```


更新已获准访问指定邮箱的委托用户设置。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| delegateUsers | [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection) | 包含新委托设置的 [ExchangeDelegateUserCollection](../../com.aspose.email/exchangedelegateusercollection)。 |
| 邮箱 | java.lang.String | 委托用户被授予访问权限的邮箱。 |

### updateInboxRule(InboxRule rule) {#updateInboxRule-com.aspose.email.InboxRule-}
```
public abstract void updateInboxRule(InboxRule rule)
```


更新指定的收件箱规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | 要更新的收件箱规则 |

### updateInboxRule(InboxRule rule, String mailbox) {#updateInboxRule-com.aspose.email.InboxRule-java.lang.String-}
```
public abstract void updateInboxRule(InboxRule rule, String mailbox)
```


更新指定的收件箱规则

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rule | [InboxRule](../../com.aspose.email/inboxrule) | 要更新的收件箱规则 |
| 邮箱 | java.lang.String | 规则所在的邮箱。注意：如果设置为 null 或为空，将在默认邮箱中搜索该规则 |

### updateItems(ExchangeStreamedItem[] items, String parentFolderUri) {#updateItems-com.aspose.email.ExchangeStreamedItem---java.lang.String-}
```
public abstract ExchangeUploadItemResult[] updateItems(ExchangeStreamedItem[] items, String parentFolderUri)
```


将指定的项目更新到邮箱中

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| items | [ExchangeStreamedItem\[\]](../../com.aspose.email/exchangestreameditem) | 要更新的项目 |
| parentFolderUri | java.lang.String | 指定包含要更新项目的文件夹 |

**Returns:**
com.aspose.email.ExchangeUploadItemResult[] - [ExchangeUploadItemResult](../../com.aspose.email/exchangeuploaditemresult) 的数组
### updateNote(MapiNote note) {#updateNote-com.aspose.email.MapiNote-}
```
public abstract String updateNote(MapiNote note)
```


更新指定的笔记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| note | [MapiNote](../../com.aspose.email/mapinote) | 包含笔记信息的 [MapiNote](../../com.aspose.email/mapinote)。 |

**Returns:**
java.lang.String - 笔记 URI。
### updateNote(String uri, MapiNote note) {#updateNote-java.lang.String-com.aspose.email.MapiNote-}
```
public abstract String updateNote(String uri, MapiNote note)
```


更新指定的笔记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 笔记标识符 |
| note | [MapiNote](../../com.aspose.email/mapinote) | 包含笔记信息的 [MapiNote](../../com.aspose.email/mapinote)。 |

**Returns:**
java.lang.String - 笔记 URI。
### updateNote(String uri, MapiNote note, Iterable<PropertyDescriptor> additionalProperties) {#updateNote-java.lang.String-com.aspose.email.MapiNote-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract String updateNote(String uri, MapiNote note, Iterable<PropertyDescriptor> additionalProperties)
```


更新指定的笔记。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 笔记标识符 |
| note | [MapiNote](../../com.aspose.email/mapinote) | 包含笔记信息的 [MapiNote](../../com.aspose.email/mapinote)。 |
| additionalProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 可用于 MAPI 对象的附加 MAPI 属性。 |

**Returns:**
java.lang.String - 笔记 URI。
### updateSubscription() {#updateSubscription--}
```
public abstract void updateSubscription()
```


更新订阅

### updateTask(ExchangeTask task) {#updateTask-com.aspose.email.ExchangeTask-}
```
public abstract void updateTask(ExchangeTask task)
```


更新指定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | 包含任务信息的 [ExchangeTask](../../com.aspose.email/exchangetask)。 |

### updateTask(ExchangeTask task, int options) {#updateTask-com.aspose.email.ExchangeTask-int-}
```
public abstract void updateTask(ExchangeTask task, int options)
```


更新指定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [ExchangeTask](../../com.aspose.email/exchangetask) | 包含任务信息的 [ExchangeTask](../../com.aspose.email/exchangetask)。 |
| 选项 | int | 更新选项。 |

### updateTask(MapiTask task) {#updateTask-com.aspose.email.MapiTask-}
```
public abstract String updateTask(MapiTask task)
```


更新指定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| task | [MapiTask](../../com.aspose.email/mapitask) | 包含任务信息的 [MapiTask](../../com.aspose.email/mapitask)。 |

**Returns:**
java.lang.String - 任务 URI。
### updateTask(String uri, MapiTask task) {#updateTask-java.lang.String-com.aspose.email.MapiTask-}
```
public abstract String updateTask(String uri, MapiTask task)
```


更新指定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 任务标识符 |
| task | [MapiTask](../../com.aspose.email/mapitask) | 包含任务信息的 [ExchangeTask](../../com.aspose.email/exchangetask)。 |

**Returns:**
java.lang.String - 任务 URI。
### updateTask(String uri, MapiTask task, Iterable<PropertyDescriptor> additionalProperties) {#updateTask-java.lang.String-com.aspose.email.MapiTask-java.lang.Iterable-com.aspose.email.PropertyDescriptor--}
```
public abstract String updateTask(String uri, MapiTask task, Iterable<PropertyDescriptor> additionalProperties)
```


更新指定的任务。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| uri | java.lang.String | 任务标识符 |
| task | [MapiTask](../../com.aspose.email/mapitask) | 包含任务信息的 [ExchangeTask](../../com.aspose.email/exchangetask)。 |
| additionalProperties | java.lang.Iterable<com.aspose.email.PropertyDescriptor> | 可用于 MAPI 对象的附加 MAPI 属性。 |

**Returns:**
java.lang.String - 任务 URI。
### updateUserConfiguration(UserConfiguration userConfiguration) {#updateUserConfiguration-com.aspose.email.UserConfiguration-}
```
public abstract void updateUserConfiguration(UserConfiguration userConfiguration)
```


更新指定的用户配置

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| userConfiguration | [UserConfiguration](../../com.aspose.email/userconfiguration) | 要更新的 [UserConfiguration](../../com.aspose.email/userconfiguration)。 |

