---
title: "Aspose::Email::Clients::Exchange 命名空间"
linktitle: "Aspose::Email::Clients::Exchange"
articleTitle: "Aspose::Email::Clients::Exchange"
second_title: "Aspose.Email for C++"
description: "提供用于与 Microsoft Exchange 服务交互的类和实用工具，包括 autodiscover、约会查询和比较适配器。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.exchange/
---

## Aspose::Email::Clients::Exchange namespace

该 Aspose::Email::Clients::Exchange 命名空间 将 类 进行 分组，这些类 使 程序能够 访问 Exchange 服务器 的 功能，例如 Autodiscover、约会 处理 和 查询 构建。使用 这些 类型 可 将 Exchange 功能 集成 到 C++ 应用 程序 中。


## 类

| 名称 | 描述 |
| --- | --- |
| [AppointmentPageInfo](./appointmentpageinfo/) | 包含在使用分页方法时检索的页面信息。 |
| [AppointmentQueryBuilder](./appointmentquerybuilder/) | 表示 由 Exchange 协议 使用 的 搜索 表达式 构建器。 |
| [AutodiscoverError](./autodiscovererror/) | 表示 Autodiscover 服务 返回 的 错误。 |
| [AutodiscoverResponse](./autodiscoverresponse/) | 表示 Autodiscover 服务 返回 的 所有 响应 的 基类。 |
| [AutodiscoverResponseCollection< TResponse >](./autodiscoverresponsecollection/) | 表示 对 Autodiscover 服务 调用 的 响应 集合。 |
| [AutodiscoverService](./autodiscoverservice/) | 表示 与 Exchange Autodiscover 服务 的 绑定。 |
| [AutodiscoverServiceBase](./autodiscoverservicebase/) | 表示 对 Autodiscover 服务 的 抽象 绑定。 |
| [ComparisonFieldAdapter](./comparisonfieldadapter/) | 实现 根据 类型 使用 ComparisonField 的 适配器。 |
| [ConfigurationSettingsBase](./configurationsettingsbase/) | 表示 配置 设置 的 基类。 |
| [ContactQueryBuilder](./contactquerybuilder/) | 表示 由 Exchange 协议 使用 的 搜索 表达式 构建器。 |
| [Details_AutodiscoverException](./details_autodiscoverexception/) | 当 MS Exchange Autodiscover 通信 失败 时 抛出。 |
| [ExchangeAdvancedSyntaxMailQuery](./exchangeadvancedsyntaxmailquery/) | 表示用于匹配多个邮件属性的搜索条件 |
| [ExchangeAdvancedSyntaxQueryBuilder](./exchangeadvancedsyntaxquerybuilder/) | 表示 基于 高级 查询 语法 ( 的 搜索 表达式 构建器。 |
| [ExchangeAttachmentInfo](./exchangeattachmentinfo/) | 表示 通过 Exchange 协议 传输 的 附件 信息。 |
| [ExchangeAttachmentInfoCollection](./exchangeattachmentinfocollection/) | 表示 ExchangeAttachmentInfo 的 集合。 |
| [ExchangeBasePermission](./exchangebasepermission/) | 提供 对 Exchange Server 上 文件夹 权限 的 抽象 基类。 |
| [ExchangeCalendarPermission](./exchangecalendarpermission/) | 表示 日历 文件夹 的 权限。 |
| [ExchangeClientBase](./exchangeclientbase/) | 提供 对 MS Exchange Server 访问 的 抽象 基类。 |
| [ExchangeDistributionList](./exchangedistributionlist/) | 表示 分发 列表 的 属性。 |
| [ExchangeFolderInfo](./exchangefolderinfo/) | 提供 有关 MS Exchange 文件夹 的 信息。 |
| [ExchangeFolderInfoCollection](./exchangefolderinfocollection/) | 表示 ExchangeMessageInfo 对象 的 集合。 |
| [ExchangeFolderPageInfo](./exchangefolderpageinfo/) | 包含在使用分页方法时检索的页面信息。 |
| [ExchangeFolderPermission](./exchangefolderpermission/) | 表示 文件夹 的 权限。 |
| [ExchangeFolderPermissionCollection](./exchangefolderpermissioncollection/) | 表示 ExchangeFolderPermission 的 集合。 |
| [ExchangeFolderUserInfo](./exchangefolderuserinfo/) | 表示 拥有 文件夹 访问 权限 的 用户。 |
| [ExchangeMailboxInfo](./exchangemailboxinfo/) | 表示 Exchange 服务器的邮箱信息。 |
| [ExchangeMessageInfo](./exchangemessageinfo/) | ExchangeMessageInfo 表示从 Exch 获取的电子邮件信息。 |
| [ExchangeMessageInfoCollection](./exchangemessageinfocollection/) | 表示 ExchangeMessageInfo 对象 的 集合。 |
| [ExchangeMessagePageInfo](./exchangemessagepageinfo/) | 包含在使用分页方法时检索的页面信息。 |
| [ExchangePermissionCollection](./exchangepermissioncollection/) | 表示 ExchangeBasePermission 的集合。 |
| [ExchangeQueryBuilder](./exchangequerybuilder/) | 表示基于搜索过滤器构建搜索表达式的构建器。 |
| [ExtendedPropertiesComparisonField](./extendedpropertiescomparisonfield/) | 定义包含属性描述符和比较字段对的字典。 |
| [GetUserSettingsResponse](./getusersettingsresponse/) | 表示对单个用户的 GetUsersSettings 调用的响应。 |
| [GetUserSettingsResponseCollection](./getusersettingsresponsecollection/) | 表示对 GetUserSettings 的响应集合。 |
| [IExchangeClientBase](./iexchangeclientbase/) | 表示基础 Exchange 客户端的接口。 |
| [InboxRule](./inboxrule/) | 表示收件箱规则。 |
| [RuleActions](./ruleactions/) | 表示规则可用的操作集合。 |
| [RulePredicates](./rulepredicates/) | 表示规则谓词。 |
| [SizeRange](./sizerange/) | 表示大小范围。 |
| [UserSettingError](./usersettingerror/) | 表示 GetUserSettings 请求中的错误。 |

## 枚举

| 名称 | 描述 |
| --- | --- |
| [AutodiscoverErrorCode](./autodiscovererrorcode/) | 定义 Autodiscover 服务可能返回的错误代码。 |
| [AutodiscoverResponseType](./autodiscoverresponsetype/) | 定义 Autodiscover 服务可以返回的响应类型。 |
| [ExchangeCalendarPermissionLevel](./exchangecalendarpermissionlevel/) | 指定用户在日历文件夹上的权限级别。 |
| [ExchangeCalendarPermissionReadAccess](./exchangecalendarpermissionreadaccess/) | 指定用户是否有权限读取文件夹中的项目。 |
| [ExchangeFolderPermissionAction](./exchangefolderpermissionaction/) | 定义用户在文件夹中有权限编辑或删除的项目。 |
| [ExchangeFolderPermissionLevel](./exchangefolderpermissionlevel/) | 指定用户在文件夹上的权限级别。 |
| [ExchangeFolderPermissionReadAccess](./exchangefolderpermissionreadaccess/) | 指定用户是否有权限读取文件夹中的项目。 |
| [ExchangeFolderType](./exchangefoldertype/) | 枚举已知文件夹类型。这些值也包含在 PidTagC 中。 |
| [ExchangeFolderUserType](./exchangefolderusertype/) | 枚举已知用户账户。 |
| [ExchangeListMessagesOptions](./exchangelistmessagesoptions/) | 枚举列表消息选项。 |
| [ExchangeMessageFlag](./exchangemessageflag/) | 表示消息的标志。 |
| [FlaggedForAction](./flaggedforaction/) | 枚举标记为操作的项。 |
| [ImportanceChoices](./importancechoices/) | 枚举项目的重要性级别。 |
| [MessageInfoType](./messageinfotype/) | 枚举消息类型。 |
| [RulePredicateFlags](./rulepredicateflags/) | 表示 RulePredicate 标志 |
| [SearchItemType](./searchitemtype/) | 提供项目类型值，以将搜索结果限制为仅特定类型的 |
| [SensitivityChoices](./sensitivitychoices/) | 枚举可用于项目的敏感级别类型。 |
| [UserSettingName](./usersettingname/) | 可使用 GetUserSettings 请求的用户设置。 |

