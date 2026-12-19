---
title: "Aspose.Email.Clients.Imap"
second_title: "Aspose.Email 的 .NET API 参考"
description: "在 IMAP 服务器上读取、搜索、标记、复制和移动消息。"
type: docs
weight: 210
url: /zh/net/aspose.email.clients.imap/
---
在 IMAP 服务器上读取、搜索、标记、复制和移动邮件。

## 类

| 类 | 描述 |
| --- | --- |
| [AppendMessagesFromFileResult](./appendmessagesfromfileresult/) | 包含带有消息的操作结果。 |
| [AppendMessagesFromMessageObjectResult](./appendmessagesfrommessageobjectresult/) | 包含带有消息的操作结果。 |
| [AppendMessagesResult](./appendmessagesresult/) | 包含带有消息的操作结果。 |
| [BackupSettings](./backupsettings/) | 类包含备份操作的选项。 |
| [BaseSearchConditions](./basesearchconditions/) | 提供搜索条件的基类。 |
| [ESearchOptions](./esearchoptions/) | ESEARCH 结果选项 此方法仅在服务器支持 ESEARCH 扩展时工作。请阅读更多 https://tools.ietf.org/html/rfc4315 |
| [FetchTimeoutException](./fetchtimeoutexception/) | 表示在指定时间内无法读取消息时抛出的异常。 |
| [ImapAttachmentInfo](./imapattachmentinfo/) | 表示附件信息。 |
| [ImapAttachmentInfoCollection](./imapattachmentinfocollection/) | 表示 [`ImapAttachmentInfo`](../aspose.email.clients.imap/imapattachmentinfo/) 的集合 |
| [ImapClient](./imapclient/) | 允许应用程序通过使用互联网邮件访问协议 (IMAP) 来访问和操作消息。 |
| [ImapFolderInfo](./imapfolderinfo/) | 表示一个 IMAP 文件夹。 |
| [ImapFolderInfoCollection](./imapfolderinfocollection/) | 提供一个容器，用于存放 ImapFolderInfo 对象的集合。 |
| [ImapIdentificationInfo](./imapidentificationinfo/) | 表示用于在邮件客户端和服务器之间交换标识信息的类容器。请阅读更多 rfc2971 https://tools.ietf.org/html/rfc2971 |
| [ImapMailboxInfo](./imapmailboxinfo/) | 包含一组特殊用途的邮箱 |
| [ImapMessageFlags](./imapmessageflags/) | 表示与该消息关联的标志。 |
| [ImapMessageInfo](./imapmessageinfo/) | 表示一个 Imap 消息对象。 |
| [ImapMessageInfoCollection](./imapmessageinfocollection/) | 提供一个容器，用于存放 [`ImapMessageInfo`](../aspose.email.clients.imap/imapmessageinfo/) 对象的集合 |
| [ImapMonitoringErrorEventArgs](./imapmonitoringerroreventargs/) | 类包含监控错误事件数据。 |
| [ImapMonitoringErrorEventHandler](./imapmonitoringerroreventhandler/) | 表示将处理 imap 监控错误事件的方法。 |
| [ImapMonitoringEventArgs](./imapmonitoringeventargs/) | 类包含监控事件数据。 |
| [ImapMonitoringEventHandler](./imapmonitoringeventhandler/) | 表示将处理 imap 监控事件的方法。 |
| [ImapNamespace](./imapnamespace/) | 表示 IMAP 命名空间 更多详情: https://tools.ietf.org/html/rfc2342 |
| [ImapPageInfo](./imappageinfo/) | 在使用分页方法时，包含检索页面的信息。 |
| [ImapQueryBuilder](./imapquerybuilder/) | 表示用于 IMAP 协议的搜索表达式构建器。 |
| [ImapQuota](./imapquota/) | 包含有关邮箱资源配额的信息。 |
| [ImapQuotaRoot](./imapquotaroot/) | 包含有关邮箱资源配额根的信息。 |
| [MessageThreadResult](./messagethreadresult/) | 包含 SORT 或 THREAD 方法的结果 更多信息请参见: https://tools.ietf.org/html/rfc5256 |
| [ModificationSequenceField](./modificationsequencefield/) | 定义用于搜索的选定字段的值集合。 |
| [PageSettings](./pagesettings/) | ImapClient.ListMessagesByPage 方法的设置 |
| [PageSettingsAsync](./pagesettingsasync/) | ImapClient.BeginListMessagesByPage 异步方法的设置。 |
| [RangeSeqSet](./rangeseqset/) | 用于搜索的值范围容器。 |
| [RestoreSettings](./restoresettings/) | ImapClient.Restore 方法的设置 |
| [RestoreSettingsAsync](./restoresettingsasync/) | ImapClient.Restore 异步方法的设置。 |
| [SequenceSetBaseValue](./sequencesetbasevalue/) | 用于搜索值的不同容器的基类。 |
| [SequenceSetField](./sequencesetfield/) | 定义用于搜索的选定字段的值集合。 |
| [SimpleSeqSet](./simpleseqset/) | 用于搜索值的简单容器。 |
| [SortConditions](./sortconditions/) | 提供 SORT 扩展的搜索条件。兼容在 https://tools.ietf.org/html/rfc5256 中描述的 SORT IMAP 扩展。 |
| [ThreadSearchConditions](./threadsearchconditions/) | 提供检索电子邮件线程的搜索条件。兼容在 https://tools.ietf.org/html/rfc5256 中描述的 THREAD IMAP 扩展。 |
| [XGMThreadSearchConditions](./xgmthreadsearchconditions/) | 提供检索电子邮件线程的搜索条件。兼容在 https://developers.google.com/gmail/imap/imap-extensions#checking_for_the_presence_of_extensions 中描述的 X-GM-EXT-1 IMAP 扩展。 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IAsyncImapClient](./iasyncimapclient/) | 允许应用程序通过使用互联网邮件访问协议 (IMAP) 来访问和操作消息。 |
| [IImapMonitoringState](./iimapmonitoringstate/) | 保存文件夹监控状态。可用于在错误发生后从停止的地方恢复文件夹监控。使用 [`ResumeMonitoring`](../aspose.email.clients.imap/imapclient/resumemonitoring/) 方法。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [ImapCommandResult](./imapcommandresult/) | 枚举 IMAP 命令结果。 |
| [ImapKnownAuthenticationType](./imapknownauthenticationtype/) |  |
| [ImapListFields](./imaplistfields/) | 可以从服务器检索的字段 |
| [ImapNamespaceType](./imapnamespacetype/) | 表示 IMAP 命名空间类型 更多详情: https://tools.ietf.org/html/rfc2342 |
| [ImapSpecialFolderTypes](./imapspecialfoldertypes/) | 表示特殊用途邮箱的枚举 更多详情请参见 RFC6154 http://tools.ietf.org/html/rfc6154 |
| [ImapStatusCode](./imapstatuscode/) | 表示状态响应。 |
| [ListFoldersOptions](./listfoldersoptions/) | 文件夹列表选择选项 请注意，此选项仅在服务器支持 RFC 5258 \"IMAP LIST Command Extensions\" 时可用。更多详情请参见 https://tools.ietf.org/html/rfc5258 |
| [ListFoldersReturnOptions](./listfoldersreturnoptions/) | ListFolders 操作的返回选项 请注意，此选项仅在服务器支持 RFC 5258 \"IMAP LIST Command Extensions\" 时可用。更多详情请参见 https://tools.ietf.org/html/rfc5258 |
| [SortingKey](./sortingkey/) | “SORT” 命令的排序准则 更多信息请参见: https://tools.ietf.org/html/rfc5256 |


