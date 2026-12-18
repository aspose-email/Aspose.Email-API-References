---
title: "Aspose::Email::Clients::Imap::ImapClient 类"
linktitle: "ImapClient"
articleTitle: "ImapClient"
second_title: "Aspose.Email for C++"
description: "允许应用程序使用互联网邮件访问协议（IMAP）来访问和操作消息。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/imapclient/
---

## ImapClient class

**Inherits:** Aspose::Email::Clients::EmailClient

允许应用程序使用互联网邮件访问协议（IMAP）来访问和操作消息。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [ImapClient (19 overloads)](./imapclient/) | 初始化 ImapClient 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddMessageFlags (28 overloads)](./addmessageflags/) | 向消息添加标志 |
| [AppendMessage (8 overloads)](./appendmessage/) | 将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。 |
| [AppendMessages (4 overloads)](./appendmessages/) | 将邮件消息上传到当前文件夹；如果未指定当前文件夹，则使用默认文件夹。 |
| [Backup (4 overloads)](./backup/) | 备份指定文件夹的内容 |
| [BeginAddMessageFlags (84 overloads)](./beginaddmessageflags/) | 异步向消息添加标志 |
| [BeginAppendMessage (16 overloads)](./beginappendmessage/) | 开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。 |
| [BeginAppendMessages (16 overloads)](./beginappendmessages/) | 开始将消息追加到指定文件夹的末尾；如果未指定当前文件夹，则使用默认文件夹。 |
| [BeginBackup (12 overloads)](./beginbackup/) | 开始备份指定文件夹的内容 |
| [BeginChangeMessageFlags (84 overloads)](./beginchangemessageflags/) | 更改消息的标志 |
| [BeginClientCapabilities (6 overloads)](./beginclientcapabilities/) | 异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161 |
| [BeginCommitDeletes (28 overloads)](./begincommitdeletes/) | 开始提交删除操作 |
| [BeginCopyMessage (12 overloads)](./begincopymessage/) | 开始异步复制。 |
| [BeginCopyMessages (30 overloads)](./begincopymessages/) | 异步开始复制操作。 |
| [BeginCreateFolder (6 overloads)](./begincreatefolder/) | 开始异步创建文件夹。 |
| [BeginDeleteFolder (6 overloads)](./begindeletefolder/) | 开始异步删除文件夹。 |
| [BeginDeleteMessage (36 overloads)](./begindeletemessage/) | 异步将具有指定序列号的消息标记为已删除 |
| [BeginDeleteMessages (96 overloads)](./begindeletemessages/) | 异步将具有指定序列号的消息标记为已删除 |
| [BeginExistFolder (6 overloads)](./beginexistfolder/) | 检查此文件夹是否存在 |
| [BeginFetchAttachment (6 overloads)](./beginfetchattachment/) | 开始获取附件。 |
| [BeginFetchMessage (18 overloads)](./beginfetchmessage/) | 开始异步获取消息。 |
| [BeginFetchMessages (12 overloads)](./beginfetchmessages/) | 异步开始 FetchMessages 操作 |
| [BeginGetFolderInfo (6 overloads)](./begingetfolderinfo/) | 开始异步列出文件夹。 |
| [BeginGetMessageThreads (2 overloads)](./begingetmessagethreads/) | 开始异步获取邮件线程。 |
| [BeginGetNamespaces (6 overloads)](./begingetnamespaces/) | 开始异步获取服务器上可用的命名空间。 |
| [BeginGetQuota (6 overloads)](./begingetquota/) | 开始获取配额信息 |
| [BeginGetQuotaRoot (6 overloads)](./begingetquotaroot/) | 开始获取邮箱的配额根信息 |
| [BeginIntroduceClient (12 overloads)](./beginintroduceclient/) | 开始异步向服务器介绍客户端信息。 |
| [BeginListAttachments (2 overloads)](./beginlistattachments/) |  |
| [BeginListFolders (30 overloads)](./beginlistfolders/) | 开始获取邮箱中的文件夹列表 |
| [BeginListMessage (24 overloads)](./beginlistmessage/) | 开始获取关于消息的信息。 |
| [BeginListMessages (44 overloads)](./beginlistmessages/) | 开始在当前文件夹中异步获取消息列表 |
| [BeginListMessagesByPage (2 overloads)](./beginlistmessagesbypage/) | 开始异步获取消息列表 |
| [BeginLogin (6 overloads)](./beginlogin/) | 开始登录服务器 |
| [BeginLogout (6 overloads)](./beginlogout/) | 开始登录服务器 |
| [BeginMoveFolder (6 overloads)](./beginmovefolder/) | 异步将指定文件夹及其子文件夹移动到新位置。 |
| [BeginMoveMessage (24 overloads)](./beginmovemessage/) | 开始异步移动。 |
| [BeginMoveMessages (60 overloads)](./beginmovemessages/) | 开始异步移动。 |
| [BeginNoop (6 overloads)](./beginnoop/) | 开始执行 'No operation' 命令 |
| [BeginRemoveMessageFlags (84 overloads)](./beginremovemessageflags/) | 异步移除消息的标志 |
| [BeginRenameFolder (6 overloads)](./beginrenamefolder/) | 异步开始 RenameFolder 操作 |
| [BeginRequestCheckpoint (6 overloads)](./beginrequestcheckpoint/) | 开始请求当前选定邮箱的检查点。 |
| [BeginRestore](./beginrestore/) | 开始从给定的个人存储恢复 imap 文件夹。 |
| [BeginSaveMessage (24 overloads)](./beginsavemessage/) | 异步开始 SaveMessage 操作 |
| [BeginSelectFolder (8 overloads)](./beginselectfolder/) | 异步开始选择指定的文件夹。 |
| [BeginSetQuota (6 overloads)](./beginsetquota/) | 开始设置配额信息 |
| [BeginSortMessageThreads (2 overloads)](./beginsortmessagethreads/) | 异步开始对消息线程进行排序。 |
| [BeginSubscribeFolder (6 overloads)](./beginsubscribefolder/) | 开始订阅操作，将指定的邮箱名称添加到服务器的 "active" 邮箱集合中。 |
| [BeginUndeleteMessage (24 overloads)](./beginundeletemessage/) | 将具有指定序列号的消息标记为未删除。 |
| [BeginUnselectFolder (12 overloads)](./beginunselectfolder/) | 异步开始永久删除当前选定文件夹中标记为已删除的所有消息，并删除该文件夹的已选状态。 |
| [BeginUnsubscribeFolder (6 overloads)](./beginunsubscribefolder/) | 开始取消订阅操作，将指定的邮箱名称从服务器的 "active" 邮箱集合中移除 |
| [BeginValidateCredentials (6 overloads)](./beginvalidatecredentials/) | 开始执行凭据验证 |
| [ChangeMessageFlags (28 overloads)](./changemessageflags/) | 更改消息的标志 |
| [ClientCapabilities (2 overloads)](./clientcapabilities/) | 通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161 |
| [CommitDeletes (10 overloads)](./commitdeletes/) | 提交删除 |
| [ConnectionFinalize](./connectionfinalize/) | 执行指定连接的完成操作 |
| [CopyMessage (4 overloads)](./copymessage/) | 复制该消息 |
| [CopyMessages (11 overloads)](./copymessages/) | 复制消息 |
| [CreateFolder (2 overloads)](./createfolder/) | 创建具有指定名称的文件夹 |
| [DeleteFolder (2 overloads)](./deletefolder/) | 删除指定的文件夹。此方法对应 IMAP DELETE 命令 |
| [DeleteMessage (12 overloads)](./deletemessage/) | 将具有指定序列号的消息标记为已删除 |
| [DeleteMessages (32 overloads)](./deletemessages/) | 将具有指定序列号的消息标记为已删除 |
| [Dispose](./dispose/) | 完成与服务器的所有操作。 |
| [EndAddMessageFlags](./endaddmessageflags/) | 等待挂起的异步操作完成。 |
| [EndAppendMessage](./endappendmessage/) | 等待挂起的异步操作完成。 |
| [EndAppendMessages](./endappendmessages/) | 等待挂起的异步操作完成。 |
| [EndBackup](./endbackup/) | 等待挂起的异步操作完成。 |
| [EndChangeMessageFlags](./endchangemessageflags/) | 等待挂起的异步操作完成。 |
| [EndClientCapabilities](./endclientcapabilities/) | 等待挂起的异步操作完成。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161 |
| [EndCommitDeletes](./endcommitdeletes/) | 等待挂起的异步操作完成。 |
| [EndCopyMessage](./endcopymessage/) | 等待挂起的异步操作完成。 |
| [EndCopyMessages](./endcopymessages/) | 等待挂起的异步操作完成。 |
| [EndCreateFolder](./endcreatefolder/) | 等待挂起的异步文件夹创建完成。 |
| [EndDeleteFolder](./enddeletefolder/) | 等待挂起的异步文件夹删除完成。 |
| [EndDeleteMessage](./enddeletemessage/) | 等待挂起的异步消息删除完成。 |
| [EndDeleteMessages](./enddeletemessages/) | 等待挂起的异步消息删除完成。 |
| [EndExistFolder (2 overloads)](./endexistfolder/) | 等待挂起的异步操作完成。 |
| [EndFetchAttachment](./endfetchattachment/) | 等待异步操作完成。 |
| [EndFetchMessage](./endfetchmessage/) | 等待挂起的异步消息获取完成。 |
| [EndFetchMessages](./endfetchmessages/) | 等待异步操作完成。 |
| [EndGetFolderInfo](./endgetfolderinfo/) | 等待挂起的异步文件夹列出操作完成。 |
| [EndGetMessageThreads](./endgetmessagethreads/) | 等待挂起的异步文件夹删除完成。 |
| [EndGetNamespaces](./endgetnamespaces/) | 等待挂起的异步操作完成。 |
| [EndGetQuota](./endgetquota/) | 等待挂起的异步操作完成。 |
| [EndGetQuotaRoot](./endgetquotaroot/) | 等待挂起的异步操作完成。 |
| [EndIntroduceClient](./endintroduceclient/) | 等待挂起的异步操作完成。 |
| [EndListAttachments](./endlistattachments/) |  |
| [EndListFolders](./endlistfolders/) | 等待挂起的异步操作完成。 |
| [EndListMessage](./endlistmessage/) | 等待异步 ListMessage 操作完成。 |
| [EndListMessages](./endlistmessages/) | 等待异步 ListMessages 操作完成。 |
| [EndListMessagesByPage](./endlistmessagesbypage/) | 等待异步 ListMessagesByPage 操作完成。 |
| [EndLogin](./endlogin/) | 等待挂起的异步操作完成。 |
| [EndLogout](./endlogout/) | 等待挂起的异步操作完成。 |
| [EndMoveFolder](./endmovefolder/) | 等待异步操作完成。 |
| [EndMoveMessage](./endmovemessage/) | 等待挂起的异步操作完成。 |
| [EndMoveMessages](./endmovemessages/) | 等待挂起的异步操作完成。 |
| [EndNoop](./endnoop/) | 等待挂起的异步操作完成。 |
| [EndRemoveMessageFlags](./endremovemessageflags/) | 等待挂起的异步操作完成。 |
| [EndRenameFolder](./endrenamefolder/) | 等待异步操作完成。 |
| [EndRequestCheckpoint](./endrequestcheckpoint/) | 等待挂起的异步操作完成。 |
| [EndRestore](./endrestore/) | 等待挂起的异步操作完成。 |
| [EndSaveMessage](./endsavemessage/) | 等待异步操作完成。 |
| [EndSelectFolder](./endselectfolder/) | 等待挂起的异步消息获取完成。 |
| [EndSetQuota](./endsetquota/) | 等待挂起的异步操作完成。 |
| [EndSortMessageThreads](./endsortmessagethreads/) | 等待挂起的异步文件夹删除完成。 |
| [EndSubscribeFolder](./endsubscribefolder/) | 等待挂起的异步操作完成。 |
| [EndUndeleteMessage](./endundeletemessage/) | 等待挂起的异步操作完成。 |
| [EndUnselectFolder](./endunselectfolder/) | 等待挂起的异步操作完成。 |
| [EndUnsubscribeFolder](./endunsubscribefolder/) | 等待挂起的异步操作完成。 |
| [EndValidateCredentials](./endvalidatecredentials/) | 等待挂起的异步操作完成。 |
| [ExistFolder (4 overloads)](./existfolder/) | 检查此文件夹是否存在 |
| [FetchAttachment (2 overloads)](./fetchattachment/) | 获取指定的附件 |
| [FetchMessage (6 overloads)](./fetchmessage/) | 获取消息 |
| [FetchMessages (4 overloads)](./fetchmessages/) | 获取消息 |
| [get_AllowedAuthentication](./get_allowedauthentication/) | 获取用户允许的身份验证类型的枚举 |
| [get_AnnotateSupported](./get_annotatesupported/) | 获取是否支持 ANNOTATE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc5257 |
| [get_AutoCommit](./get_autocommit/) | 指示在文件夹更改时或在连接关闭前，提交操作是否自动执行。 |
| [get_ChildrenSupported](./get_childrensupported/) | 获取是否支持 CHILDREN 扩展的信息 查看更多: https://tools.ietf.org/html/rfc3348 |
| [get_ClientIdentificationInfo](./get_clientidentificationinfo/) | 获取客户端标识信息 查看更多: https://tools.ietf.org/html/rfc2971 |
| [get_CompressSupported](./get_compresssupported/) | 获取是否支持 COMPRESS 扩展的信息 查看更多: https://tools.ietf.org/html/rfc4978 |
| [get_CondstoreSupported](./get_condstoresupported/) | 获取是否支持 CONDSTORE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc7162 |
| [get_CurrentFolder](./get_currentfolder/) | 获取当前文件夹 |
| [get_DefaultFolder](./get_defaultfolder/) | ImapClients 的默认文件夹 |
| [get_DefaultPort](./get_defaultport/) | 获取客户端的默认端口 |
| [get_Delimiter](./get_delimiter/) | 获取文件夹层级的分隔符。 |
| [get_EnableSupported](./get_enablesupported/) | 获取是否支持 ENABLE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc5161 |
| [get_ESearchSupported](./get_esearchsupported/) | 获取是否支持 ESEARCH 扩展的信息 查看更多: https://tools.ietf.org/html/rfc4731 |
| [get_ExchangeIdAutomatically](./get_exchangeidautomatically/) | 获取指示客户端是否应自动向服务器介绍自身信息的值。 查看更多: https://tools.ietf.org/html/rfc2971 |
| [get_ExtendedListSupported](./get_extendedlistsupported/) | 获取是否支持 LIST 命令扩展的信息 查看更多 https://tools.ietf.org/html/rfc5258 |
| [get_GmExt1Supported](./get_gmext1supported/) | 定义是否支持 Google X-GM-EXT-1 扩展 |
| [get_IdSupported](./get_idsupported/) | 获取是否支持 ID 扩展的信息 查看更多: https://tools.ietf.org/html/rfc2971 |
| [get_MailboxInfo](./get_mailboxinfo/) | 获取特殊用途邮箱集合 查看更多: http://tools.ietf.org/html/rfc6154 and https://tools.ietf.org/html/rfc8457 |
| [get_MoveSupported](./get_movesupported/) | 获取是否支持 MOVE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc6851 |
| [get_NamespaceSupported](./get_namespacesupported/) | 获取是否支持 NAMESPACE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc2342 |
| [get_Pool](./get_pool/) | 获取客户端的连接池 |
| [get_QresyncSupported](./get_qresyncsupported/) | 获取是否支持 QRESYNC 扩展的信息 查看更多: https://tools.ietf.org/html/rfc7162 |
| [get_QuotaSupported](./get_quotasupported/) | 获取有关是否支持配额的信息 |
| [get_ReadOnly](./get_readonly/) | 获取指示是否允许对邮箱的永久状态（包括每用户状态）进行更改的值。 |
| [get_SaslIrSupported](./get_saslirsupported/) | 获取有关是否支持 SASL Initial Client Response 扩展的信息 请参见: https://tools.ietf.org/html/rfc4959 |
| [get_SelectedCompression](./get_selectedcompression/) | 获取用于与服务器通信的压缩类型。请参见: https://tools.ietf.org/html/rfc4978 |
| [get_ServerIdentificationInfo](./get_serveridentificationinfo/) | 获取服务器标识信息。请参见: https://tools.ietf.org/html/rfc2971 |
| [get_ServerSupportedCompression](./get_serversupportedcompression/) | 获取服务器支持的压缩类型信息。请参见: https://tools.ietf.org/html/rfc4978 |
| [get_SortSupported](./get_sortsupported/) | 获取有关是否支持 Sort 命令的信息 |
| [get_SpecialUseSupported](./get_specialusesupported/) | 获取有关是否支持 Special-Use Mailboxes 的信息。请参见: https://tools.ietf.org/html/rfc6154 |
| [get_SupportedAuthentication](./get_supportedauthentication/) | 获取服务器支持的身份验证类型的枚举 |
| [get_SupportOldServer](./get_supportoldserver/) | 指示在接收邮件时是否需要支持旧服务器。 |
| [get_ThreadAlgorithms](./get_threadalgorithms/) | 获取受支持的线程算法 |
| [get_ThreadSupported](./get_threadsupported/) | 获取有关是否支持 Thread 命令的信息 |
| [get_UidPlusSupported](./get_uidplussupported/) | 获取有关是否支持 UIDPLUS 扩展的信息。请参见: https://tools.ietf.org/html/rfc4315 |
| [get_UnselectSupported](./get_unselectsupported/) | 获取有关是否支持 UNSELECT 扩展的信息。请参见: https://tools.ietf.org/html/rfc2342 |
| [GetFolderInfo (2 overloads)](./getfolderinfo/) | 返回关于指定文件夹的信息，而不选中它 |
| [GetMessageThreads (2 overloads)](./getmessagethreads/) | 获取邮件线程。 |
| [GetNamespaces (2 overloads)](./getnamespaces/) | 获取服务器上可用的命名空间。 |
| [GetQuota (2 overloads)](./getquota/) | 获取配额信息 |
| [GetQuotaRoot (2 overloads)](./getquotaroot/) | 获取邮箱的配额根信息 |
| [IntroduceClient (4 overloads)](./introduceclient/) | 向服务器介绍客户端信息。 |
| [ListAttachments (2 overloads)](./listattachments/) | 获取邮件附件列表。获取邮件中每个附件的信息。 |
| [ListFolders (10 overloads)](./listfolders/) | 获取邮箱中的文件夹列表 |
| [ListMessage (8 overloads)](./listmessage/) | 获取关于邮件的信息。 |
| [ListMessages (27 overloads)](./listmessages/) | 获取当前文件夹中的邮件列表 |
| [ListMessagesByPage (4 overloads)](./listmessagesbypage/) | 获取邮件列表 |
| [Login (2 overloads)](./login/) | 登录服务器 |
| [Logout (2 overloads)](./logout/) | 登录服务器 |
| [MoveFolder (2 overloads)](./movefolder/) | 将指定文件夹及其子文件夹移动到新位置。 |
| [MoveMessage (8 overloads)](./movemessage/) | 移动该消息 |
| [MoveMessages (20 overloads)](./movemessages/) | 移动该消息 |
| [NeedSupportOldServers](./needsupportoldservers/) |  |
| [Noop (3 overloads)](./noop/) | “No operation” 命令 |
| [RemoveMessageFlags (28 overloads)](./removemessageflags/) | 移除该消息的标志 |
| [RenameFolder (2 overloads)](./renamefolder/) | 将指定文件夹重命名为新名称 |
| [RequestCheckpoint (2 overloads)](./requestcheckpoint/) | 请求对当前选定的邮箱进行检查点。 |
| [Restore](./restore/) | 开始从给定的个人存储恢复 imap 文件夹。 |
| [ResumeMonitoring](./resumemonitoring/) | 恢复对指定文件夹的消息更改监控。与 StartMonitoring 方法不同，它将查找所有缺失的邮箱更改并为它们调用回调。 |
| [SaveMessage (8 overloads)](./savemessage/) | 下载具有指定序列号的消息，并将其数据写入提供的流中 |
| [SelectFolder (4 overloads)](./selectfolder/) | 选择指定的文件夹 |
| [set_AllowedAuthentication](./set_allowedauthentication/) | 设置用户允许的身份验证类型的枚举 |
| [set_AnnotateSupported](./set_annotatesupported/) | 获取是否支持 ANNOTATE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc5257 |
| [set_AutoCommit](./set_autocommit/) | 指示在文件夹更改时或在连接关闭前，提交操作是否自动执行。 |
| [set_ChildrenSupported](./set_childrensupported/) | 获取是否支持 CHILDREN 扩展的信息 查看更多: https://tools.ietf.org/html/rfc3348 |
| [set_ClientIdentificationInfo](./set_clientidentificationinfo/) | 设置客户端标识信息 更多信息请参见：https://tools.ietf.org/html/rfc2971 |
| [set_CompressSupported](./set_compresssupported/) | 获取是否支持 COMPRESS 扩展的信息 查看更多: https://tools.ietf.org/html/rfc4978 |
| [set_CondstoreSupported](./set_condstoresupported/) | 获取是否支持 CONDSTORE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc7162 |
| [set_CurrentFolder](./set_currentfolder/) | 获取当前文件夹 |
| [set_DefaultFolder](./set_defaultfolder/) | ImapClients 的默认文件夹 |
| [set_Delimiter](./set_delimiter/) | 设置文件夹层次结构的分隔符。 |
| [set_EnableSupported](./set_enablesupported/) | 获取是否支持 ENABLE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc5161 |
| [set_ESearchSupported](./set_esearchsupported/) | 获取是否支持 ESEARCH 扩展的信息 查看更多: https://tools.ietf.org/html/rfc4731 |
| [set_ExchangeIdAutomatically](./set_exchangeidautomatically/) | 设置一个值，指示客户端是否应自动向服务器提供自身信息。更多信息请参见：https://tools.ietf.org/html/rfc2971 |
| [set_ExtendedListSupported](./set_extendedlistsupported/) | 获取是否支持 LIST 命令扩展的信息 查看更多 https://tools.ietf.org/html/rfc5258 |
| [set_GmExt1Supported](./set_gmext1supported/) | 定义是否支持 Google X-GM-EXT-1 扩展 |
| [set_IdSupported](./set_idsupported/) | 获取是否支持 ID 扩展的信息 查看更多: https://tools.ietf.org/html/rfc2971 |
| [set_MoveSupported](./set_movesupported/) | 获取是否支持 MOVE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc6851 |
| [set_NamespaceSupported](./set_namespacesupported/) | 获取是否支持 NAMESPACE 扩展的信息 查看更多: https://tools.ietf.org/html/rfc2342 |
| [set_QresyncSupported](./set_qresyncsupported/) | 获取是否支持 QRESYNC 扩展的信息 查看更多: https://tools.ietf.org/html/rfc7162 |
| [set_QuotaSupported](./set_quotasupported/) | 获取有关是否支持配额的信息 |
| [set_ReadOnly](./set_readonly/) | 设置一个值，指示是否允许对邮箱的永久状态（包括每用户状态）进行更改。 |
| [set_SaslIrSupported](./set_saslirsupported/) | 获取有关是否支持 SASL Initial Client Response 扩展的信息 请参见: https://tools.ietf.org/html/rfc4959 |
| [set_SelectedCompression](./set_selectedcompression/) | 设置用于与服务器通信的压缩类型。更多信息请参见：https://tools.ietf.org/html/rfc4978 |
| [set_SortSupported](./set_sortsupported/) | 获取有关是否支持 Sort 命令的信息 |
| [set_SpecialUseSupported](./set_specialusesupported/) | 获取有关是否支持 Special-Use Mailboxes 的信息。请参见: https://tools.ietf.org/html/rfc6154 |
| [set_SupportOldServer](./set_supportoldserver/) | 指示在接收邮件时是否需要支持旧服务器。 |
| [set_ThreadSupported](./set_threadsupported/) | 获取有关是否支持 Thread 命令的信息 |
| [set_UidPlusSupported](./set_uidplussupported/) | 获取有关是否支持 UIDPLUS 扩展的信息。请参见: https://tools.ietf.org/html/rfc4315 |
| [set_UnselectSupported](./set_unselectsupported/) | 获取有关是否支持 UNSELECT 扩展的信息。请参见: https://tools.ietf.org/html/rfc2342 |
| [SetQuota (2 overloads)](./setquota/) | 设置配额信息 |
| [SortMessageThreads (2 overloads)](./sortmessagethreads/) | 获取邮件线程。 |
| [StartMonitoring](./startmonitoring/) | 开始监控指定文件夹的消息更改。 |
| [StopMonitoring (2 overloads)](./stopmonitoring/) | 停止所有更改监控。 |
| [SubscribeFolder (2 overloads)](./subscribefolder/) | 发送 SUBSCRIBE 命令，将指定的邮箱名称添加到服务器的“active”邮箱集合中。 |
| [UndeleteMessage (8 overloads)](./undeletemessage/) | 将具有指定序列号的消息标记为未删除 |
| [UnselectFolder (4 overloads)](./unselectfolder/) | 永久删除当前选定文件夹中标记为已删除的所有消息，并移除该文件夹的已选状态。 |
| [UnsubscribeFolder (2 overloads)](./unsubscribefolder/) | 发送 UNSUBSCRIBE 命令，将指定的邮箱名称从服务器的“active”邮箱集合中移除 |
| [ValidateCredentials (2 overloads)](./validatecredentials/) | 执行凭据验证 |

