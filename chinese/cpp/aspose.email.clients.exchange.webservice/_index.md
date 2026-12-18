---
title: "Aspose::Email::Clients::Exchange::WebService 命名空间"
linktitle: "Aspose::Email::Clients::Exchange::WebService"
articleTitle: "Aspose::Email::Clients::Exchange::WebService"
second_title: "Aspose.Email for C++"
description: "提供用于与 Microsoft Exchange Web Services 交互的类和枚举，包括日历、会话和删除操作。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange.webservice/
---

## Aspose::Email::Clients::Exchange::WebService namespace

Aspose::Email::Clients::Exchange::WebService 命名空间将用于与 Exchange Web Services (EWS) 通信的核心类型进行分组。它包括客户端、日历事件的数据模型、会话以及用于管理删除和日期范围的选项。


## 类

| 名称 | 描述 |
| --- | --- |
| [CalendarDeletionOptions](./calendardeletionoptions/) | 定义项目删除的参数 |
| [CallInformation](./callinformation/) | 电话呼叫信息 |
| [DateRange](./daterange/) | 表示日期范围 |
| [DeletionOptions](./deletionoptions/) | 定义项目删除的参数 |
| [EWSClient](./ewsclient/) | 通过使用 Exchange Web Services (EWS) 提供对 MS Exchange Server 的访问。 |
| [ExchangeCalendarEvent](./exchangecalendarevent/) | 表示用户日历中的事件 |
| [ExchangeCalendarEventCollection](./exchangecalendareventcollection/) | 表示 ExchangeCalendarEvent 的集合 |
| [ExchangeConversation](./exchangeconversation/) | 表示单个会话。 |
| [ExchangeDelegatePermissions](./exchangedelegatepermissions/) | 表示委托用户的文件夹权限 |
| [ExchangeDelegateUser](./exchangedelegateuser/) | 表示被授予对主邮箱访问权限的用户 |
| [ExchangeDelegateUserCollection](./exchangedelegateusercollection/) | 表示 ExchangeDelegateUser 的集合 |
| [ExchangeStreamedItem](./exchangestreameditem/) | 表示 ExportItems 响应中收到的项 |
| [ExchangeTask](./exchangetask/) | 表示 Exchange 任务信息。 |
| [ExchangeUploadItemResult](./exchangeuploaditemresult/) | 表示更新或创建流式项的结果 |
| [ExchangeUserAvailability](./exchangeuseravailability/) | 表示用户可用性信息 |
| [ExchangeUserAvailabilityCollection](./exchangeuseravailabilitycollection/) | 表示 ExchangeUserAvailability 的集合 |
| [ExchangeUserWorkingHours](./exchangeuserworkinghours/) | 表示用户工作时间。 |
| [ExchangeUserWorkingHoursCollection](./exchangeuserworkinghourscollection/) | 表示 ExchangeUserWorkingHours 的集合 |
| [FindMessageTrackingReportOptions](./findmessagetrackingreportoptions/) | 表示 FindMessageTrackingReport 操作的选项 |
| [GetMailTipsOptions](./getmailtipsoptions/) | 表示 GetMailTips 的选项 |
| [GetMessageTrackingReportOptions](./getmessagetrackingreportoptions/) | 表示 GetMessageTrackingReport 操作的选项 |
| [IEWSClient](./iewsclient/) | 表示 Exchange 客户端的接口。 |
| [MailTips](./mailtips/) | 表示邮件提示的值 |
| [MessageTrackingReport](./messagetrackingreport/) | 表示要包含在报告中的信息。 |
| [MessageTrackingReportInfo](./messagetrackingreportinfo/) | 表示使用 FindMess 找到的消息的信息 |
| [OutOfOfficeMailTip](./outofofficemailtip/) | 表示 OOF 邮件提示 |
| [RecipientTrackingEvent](./recipienttrackingevent/) | 表示跟踪报告中特定事件的详细信息。 |
| [ReplyBody](./replybody/) | 表示 OOF 消息响应。 |
| [RestoreSettings](./restoresettings/) | IE​​WSClient.Restore 方法的设置 |
| [SentItemEventArgs](./sentitemeventargs/) | 包含 SentItem 事件的数据。 |
| [ServerNotificationEventArgs](./servernotificationeventargs/) | 包含服务器通知的事件数据。 |
| [SyncFolderResult](./syncfolderresult/) | SyncFolder 操作的结果 |
| [SyncState](./syncstate/) | 文件夹同步操作的同步对象。 |
| [TaskRegeneratingPattern](./taskregeneratingpattern/) | 表示再生成的重复模式，指定多少天，周 |
| [UnifiedMessagingConfiguration](./unifiedmessagingconfiguration/) | 统一消息配置 |
| [UserConfiguration](./userconfiguration/) | 表示用户配置 |
| [UserConfigurationName](./userconfigurationname/) | 表示用户配置名称 |

## 枚举

| 名称 | 描述 |
| --- | --- |
| [CalendarItemCreateOrDeleteOperation](./calendaritemcreateordeleteoperation/) | 表示创建和删除操作的选项 |
| [ConnectionFailureCause](./connectionfailurecause/) | 连接失败原因 |
| [DeleteTaskOptions](./deletetaskoptions/) | 枚举删除任务选项。 |
| [DeletionType](./deletiontype/) | 删除类型 |
| [EmptyFolderOptions](./emptyfolderoptions/) | 枚举空文件夹选项 |
| [EventTypes](./eventtypes/) | 指定事件类型 |
| [ExchangeConversationFlagStatus](./exchangeconversationflagstatus/) | 枚举会话的标志状态。 |
| [ExchangeDelegateFolderPermissionLevel](./exchangedelegatefolderpermissionlevel/) | 枚举委托用户在文件夹上可能拥有的权限级别 |
| [ExchangeDelegateOptions](./exchangedelegateoptions/) | 枚举委托选项 |
| [ExchangeListContactsOptions](./exchangelistcontactsoptions/) | 枚举列出联系人选项 |
| [ExchangeTaskStatus](./exchangetaskstatus/) | 枚举任务状态。 |
| [ExchangeUserBusyness](./exchangeuserbusyness/) | 枚举用户空闲/忙碌状态 |
| [ExchangeVersion](./exchangeversion/) | Exchange 服务器版本 |
| [ItemChoice](./itemchoice/) | 指定用于 Exchange 冒充的属性类型。 |
| [KnownFolders](./knownfolders/) | 指定已知的 Exchange 服务器文件夹。 |
| [MailTipsType](./mailtipstype/) | 枚举邮件提示的类型 |
| [MessageTrackingReportTemplate](./messagetrackingreporttemplate/) | 枚举要显示的报告类型。 |
| [PhoneCallState](./phonecallstate/) | 电话呼叫状态。 |
| [SyncFolderType](./syncfoldertype/) | 文件夹同步类型 |
| [TaskRegeneratingType](./taskregeneratingtype/) | 枚举再生成模式的类型。 |
| [UpdateTaskOptions](./updatetaskoptions/) | 枚举更新任务选项。 |

