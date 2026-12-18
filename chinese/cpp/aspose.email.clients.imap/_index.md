---
title: "Aspose::Email::Clients::Imap 命名空间"
linktitle: "Aspose::Email::Clients::Imap"
articleTitle: "Aspose::Email::Clients::Imap"
second_title: "Aspose.Email for C++"
description: "提供用于与 IMAP 服务器交互、处理消息、附件、搜索和备份操作的类和枚举。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/
---

## Aspose::Email::Clients::Imap namespace

Aspose::Email::Clients::Imap 命名空间包含 Aspose.Email for C++ 中 IMAP 客户端功能的核心 API。它包括用于消息追加、监控、搜索条件、附件元数据和备份配置的类型。


## 类

| 名称 | 描述 |
| --- | --- |
| [AppendMessagesFromFileResult](./appendmessagesfromfileresult/) | 包含带有消息的操作结果 |
| [AppendMessagesFromMessageObjectResult](./appendmessagesfrommessageobjectresult/) | 包含带有消息的操作结果 |
| [AppendMessagesResult](./appendmessagesresult/) | 包含带有消息的操作结果 |
| [BackupSettings](./backupsettings/) | 类包含备份操作的选项 |
| [BaseSearchConditions](./basesearchconditions/) | 提供搜索条件的基类。 |
| [ESearchOptions](./esearchoptions/) | ESEARCH 结果选项 此方法仅在服务器支持 ESEARCH extensi 时有效 |
| [IImapMonitoringState](./iimapmonitoringstate/) | 保存文件夹监控状态。可用于从此恢复文件夹监控。 |
| [ImapAttachmentInfo](./imapattachmentinfo/) | 表示附件信息。 |
| [ImapAttachmentInfoCollection](./imapattachmentinfocollection/) | 表示 ImapAttachmentInfo 的集合 |
| [ImapClient](./imapclient/) | 允许应用程序通过使用 Internet Mess 访问和操作消息。 |
| [ImapFolderInfo](./imapfolderinfo/) | 表示 IMAP 文件夹。 |
| [ImapFolderInfoCollection](./imapfolderinfocollection/) | 提供一个用于 ImapFolderInfo 对象集合的容器。 |
| [ImapFolderInfoCollectionBase](./imapfolderinfocollectionbase/) | 提供一个用于 ImapFolderInfo 对象集合的容器 |
| [ImapIdentificationInfo](./imapidentificationinfo/) | 表示 class-container，带有在 m 之间交换的标识信息。 |
| [ImapMailboxInfo](./imapmailboxinfo/) | 包含一组特殊用途的邮箱 |
| [ImapMessageFlags](./imapmessageflags/) | 表示与该消息关联的标志。 |
| [ImapMessageInfo](./imapmessageinfo/) | 表示一个 Imap 消息对象。 |
| [ImapMessageInfoCollection](./imapmessageinfocollection/) | 提供一个用于 ImapMessageInfo 对象集合的容器 |
| [ImapMessageInfoCollectionBase](./imapmessageinfocollectionbase/) | 提供一个用于 ImapMessageInfo 对象集合的容器 |
| [ImapMonitoringErrorEventArgs](./imapmonitoringerroreventargs/) | 类包含监控错误事件数据。 |
| [ImapMonitoringEventArgs](./imapmonitoringeventargs/) | 类包含监控事件数据。 |
| [ImapNamespace](./imapnamespace/) | 表示 IMAP 命名空间 更多详情：https://tools.ietf.org/html/rfc2342 |
| [ImapPageInfo](./imappageinfo/) | 包含在使用分页方法时检索的页面信息。 |
| [ImapQueryBuilder](./imapquerybuilder/) | 表示用于 IMAP 协议的搜索表达式构建器。 |
| [ImapQuota](./imapquota/) | 包含有关邮箱资源配额的信息。 |
| [ImapQuotaRoot](./imapquotaroot/) | 包含有关邮箱资源配额根的信息。 |
| [MessageThreadResult](./messagethreadresult/) | 包含 SORT 或 THREAD 方法的结果 查看更多：https://tools.ietf.org/html |
| [ModificationSequenceField](./modificationsequencefield/) | 定义用于搜索的选定字段的值集合。 |
| [PageSettings](./pagesettings/) | ImapClient.ListMessagesByPage 方法的设置 |
| [PageSettingsAsync](./pagesettingsasync/) | ImapClient.BeginListMessagesByPage 异步方法的设置。 |
| [RangeSeqSet](./rangeseqset/) | 用于搜索的值范围容器。 |
| [RestoreSettings](./restoresettings/) | ImapClient.Restore 方法的设置 |
| [RestoreSettingsAsync](./restoresettingsasync/) | ImapClient.Restore 异步方法的设置。 |
| [SequenceSetBaseValue](./sequencesetbasevalue/) | 用于搜索值的不同容器的基类。 |
| [SequenceSetField](./sequencesetfield/) | 定义用于搜索的选定字段的值集合。 |
| [SimpleSeqSet](./simpleseqset/) | 用于搜索值的简单容器。 |
| [SortConditions](./sortconditions/) | 提供 SORT 扩展的搜索条件。兼容 SORT IMA。 |
| [ThreadSearchConditions](./threadsearchconditions/) | 提供检索电子邮件线程的搜索条件。兼容 THREAD。 |
| [XGMThreadSearchConditions](./xgmthreadsearchconditions/) | 提供检索电子邮件线程的搜索条件。兼容 X-GM-E。 |

## 枚举

| 名称 | 描述 |
| --- | --- |
| [ImapCommandResult](./imapcommandresult/) | 枚举 IMAP 命令结果。 |
| [ImapKnownAuthenticationType](./imapknownauthenticationtype/) | 无 |
| [ImapListFields](./imaplistfields/) | 可以从服务器检索的字段 |
| [ImapNamespaceType](./imapnamespacetype/) | 表示 IMAP 命名空间类型。更多详情：https://tools.ietf.org/html/rfc2342 |
| [ImapSpecialFolderTypes](./imapspecialfoldertypes/) | 表示特殊用途邮箱的枚举。更多详情请参见 RFC6154 http |
| [ImapStatusCode](./imapstatuscode/) | 表示状态响应。 |
| [ListFoldersOptions](./listfoldersoptions/) | 文件夹列表选择选项。请注意，此选项在 cas 中受支持。 |
| [ListFoldersReturnOptions](./listfoldersreturnoptions/) | ListFolders 操作的返回选项。请注意，此选项受支持。 |
| [SortingKey](./sortingkey/) | “SORT” 命令的排序条件。更多信息：https://tools.ietf.org/html/rfc5256 |

