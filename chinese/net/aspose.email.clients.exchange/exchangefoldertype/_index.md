---
title: "枚举 ExchangeFolderType"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.ExchangeFolderType 枚举。枚举已区分的文件夹类型。此值也包含在 PidTagContainerClass 属性中。"
type: docs
weight: 1940
url: /zh/net/aspose.email.clients.exchange/exchangefoldertype/
---
## ExchangeFolderType enumeration

枚举特殊文件夹类型。这些值也包含在 PidTagContainerClass 属性中。

```csharp
public enum ExchangeFolderType
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| Undefined | `0` | 文件夹类型未设置。该值用于以下已知文件夹：Root - 消息存储层次结构的顶层文件夹，包含该消息存储中的所有其他 Folder 对象。Finder - 包含默认搜索文件夹。FreeBusy Data - 包含邮箱所有者的空闲/忙碌数据。Top of Personal Folders - 人际消息层次结构的顶层文件夹，包含用户数据文件夹，包括大多数特殊文件夹，如收件箱文件夹。Common Views - 包含消息存储的标准默认视图数据，可供任何访问该消息存储的客户端用户使用。Personal Views - 包含特定用户定义的视图数据。Deferred Action - 包含因执行客户端规则而产生的任何延迟操作消息 (DAM) 或延迟错误消息 (DEM)。 |
| Note | `1` | 此值表示电子邮件消息文件夹类型 ("IPF.Note")。该值用于以下已知文件夹：Deleted Items - 已删除对象的默认位置。Outbox - 当 Message 对象发送时，外发电子邮件消息对象放置在此文件夹。Sent Items - 已提交（发送）后电子邮件消息对象副本的默认位置。Inbox - 收件（接收）电子邮件消息对象的默认位置。Drafts - 已保存但未发送的已撰写电子邮件消息对象的默认位置。Junk E-mail - 通过垃圾邮件规则确定为垃圾邮件的电子邮件消息对象的默认位置。Sync Issues - 包含指示客户端与服务器同步期间出现的特定问题的消息的文件夹。它是 Conflicts、Local Failures 和 Server Failures 文件夹的父文件夹。Conflicts - 包含指示客户端与服务器同步冲突的 Message 对象。Local Failures - 包含指示客户端侧同步失败的消息。Server Failures - 包含指示服务器侧同步失败的消息。Tracked Mail Processing - 包含已标记对象的搜索文件夹。Spooler Queue - 包含已发送或已接收的电子邮件对象。 |
| RSSFeeds | `2` | 此值表示 RSS 消息文件夹类型 ("IPF.Note.OutlookHomepage")。该值用于以下已知文件夹：RSS Feeds - 包含简易信息聚合 (RSS) 订阅消息。 |
| Appointment | `3` | 此值表示 “appointment” 文件夹类型 ("IPF.Appointment")。该值用于以下已知文件夹：Calendar - 包含日历对象，例如约会。 |
| Contact | `4` | 此值表示 “contacts” 文件夹类型 ("IPF.Contact")。该值用于以下已知文件夹：Contacts - 包含联系人对象。Suggested Contacts - 当收件人在通讯录中不存在时创建的联系人对象。Contacts Search - 显示符合搜索条件的联系人列表的搜索文件夹。 |
| QuickContacts | `5` | 此值表示收藏联系人文件夹类型 ("IPF.Contact.MOC.QuickContacts")。该值用于以下已知文件夹：Quick Contacts - 包含用户的收藏联系人和即时通讯联系人的联系人对象。 |
| ImContactsList | `6` | 此值表示即时通讯联系人文件夹类型 ("IPF.Contact.MOC.ImContactList")。该值用于以下已知文件夹：IM Contacts List - 包含收藏联系人和即时通讯联系人的个人分发列表对象。 |
| DocumentLibraries | `7` | 此值表示 “documents” 文件夹类型 ("IPF.ShortcutFolder")。该值用于以下已知文件夹：Document Libraries - 包含要上传到共享位置的文档。 |
| Journal | `8` | 此值表示 “Journal” 文件夹类型 ("IPF.Journal")。该值用于以下已知文件夹：Journal - 包含日志对象。 |
| StickyNote | `9` | 此值表示 “notes” 文件夹类型 ("IPF.StickyNote")。该值用于以下已知文件夹：Notes - 包含便笺对象。 |
| Task | `10` | 此值表示 “Task” 文件夹类型 ("IPF.Task")。该值用于以下已知文件夹：To-Do - 用于跟踪任务对象的搜索文件夹。Tasks - 包含任务对象。 |
| Imap | `11` | 此值表示 “imap” 文件夹类型 ("IPF.IMAP")。用于从 IMAP 配置文件迁移到 Exchange。 |
| Unknown | `12` | 文件夹类型未知。 |

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


