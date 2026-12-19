---
title: "Aspose.Email.Clients.Exchange"
second_title: "Aspose.Email 的 .NET API 参考"
description: "用于连接 Microsoft Exchange Server 邮箱的共享类型"
type: docs
weight: 130
url: /zh/net/aspose.email.clients.exchange/
---
用于连接 Microsoft Exchange Server 邮箱的共享类型。

## 类

| 类 | 描述 |
| --- | --- |
| [AppointmentPageInfo](./appointmentpageinfo/) | 在使用分页方法时，包含检索页面的信息。 |
| [AppointmentQueryBuilder](./appointmentquerybuilder/) | 表示 Exchange 协议使用的搜索表达式构建器。 |
| [AutodiscoverRedirectionUrlValidationCallback](./autodiscoverredirectionurlvalidationcallback/) | 定义 AutodiscoverService 使用的委托，用于询问是否可以使用 redirectionUrl。 |
| [AutodiscoverResponse](./autodiscoverresponse/) | 表示 Autodiscover 服务返回的所有响应的基类。 |
| [AutodiscoverResponseCollection&lt;TResponse&gt;](./autodiscoverresponsecollection-1/) | 表示对 Autodiscover 服务调用的响应集合。 |
| [AutodiscoverService](./autodiscoverservice/) | 表示对 Exchange Autodiscover 服务的绑定。 |
| [AutodiscoverServiceBase](./autodiscoverservicebase/) | 表示对 Autodiscover 服务的抽象绑定。 |
| [ComparisonFieldAdapter](./comparisonfieldadapter/) | 实现根据其类型使用 [`ComparisonField`](../aspose.email.tools.search/comparisonfield/) 的适配器 |
| [ContactQueryBuilder](./contactquerybuilder/) | 表示 Exchange 协议使用的搜索表达式构建器。 |
| [ExchangeAdvancedSyntaxMailQuery](./exchangeadvancedsyntaxmailquery/) | 表示用于匹配邮箱中多个邮件属性的搜索条件。实现了 EWS 使用的高级查询语法（AQS）搜索。AQS 的描述位于 https://docs.microsoft.com/exchange/client-developer/exchange-web-services/how-to-perform-an-aqs-search-by-using-ews-in-exchange。 |
| [ExchangeAdvancedSyntaxQueryBuilder](./exchangeadvancedsyntaxquerybuilder/) | 表示基于 Exchange 协议使用的高级查询语法 (AQS) 的搜索表达式构建器。AQS 是用于表达搜索条件的搜索过滤器的替代方案。 |
| [ExchangeAttachmentInfo](./exchangeattachmentinfo/) | 表示通过 Exchange 协议传输的附件信息 |
| [ExchangeAttachmentInfoCollection](./exchangeattachmentinfocollection/) | 表示 [`ExchangeAttachmentInfo`](../aspose.email.clients.exchange/exchangeattachmentinfo/) 的集合 |
| [ExchangeBasePermission](./exchangebasepermission/) | 提供用于 Exchange Server 上文件夹权限的抽象基类。 |
| [ExchangeCalendarPermission](./exchangecalendarpermission/) | 表示日历文件夹上的权限。 |
| [ExchangeClientBase](./exchangeclientbase/) | 提供用于访问 MS Exchange Server 的抽象基类。 |
| [ExchangeDistributionList](./exchangedistributionlist/) | 表示分发列表属性。 |
| [ExchangeFolderInfo](./exchangefolderinfo/) | 提供有关 MS Exchange 文件夹的信息。 |
| [ExchangeFolderInfoCollection](./exchangefolderinfocollection/) | 表示 ExchangeMessageInfo 对象的集合。 |
| [ExchangeFolderPageInfo](./exchangefolderpageinfo/) | 在使用分页方法时，包含检索页面的信息。 |
| [ExchangeFolderPermission](./exchangefolderpermission/) | 表示文件夹上的权限。 |
| [ExchangeFolderPermissionCollection](./exchangefolderpermissioncollection/) | 表示 [`ExchangeFolderPermission`](../aspose.email.clients.exchange/exchangefolderpermission/) 的集合。 |
| [ExchangeFolderUserInfo](./exchangefolderuserinfo/) | 表示拥有文件夹访问权限的用户。 |
| [ExchangeMailboxInfo](./exchangemailboxinfo/) | 表示 Exchange 服务器的邮箱信息。 |
| [ExchangeMessageInfo](./exchangemessageinfo/) | ExchangeMessageInfo 表示从 Exchange 存储中获取的电子邮件信息。 |
| [ExchangeMessageInfoCollection](./exchangemessageinfocollection/) | 表示 ExchangeMessageInfo 对象的集合。 |
| [ExchangeMessagePageInfo](./exchangemessagepageinfo/) | 在使用分页方法时，包含检索页面的信息。 |
| [ExchangePermissionCollection](./exchangepermissioncollection/) | 表示 [`ExchangeBasePermission`](../aspose.email.clients.exchange/exchangebasepermission/) 的集合。 |
| [ExchangeQueryBuilder](./exchangequerybuilder/) | 表示基于 Exchange 协议使用的搜索过滤器的搜索表达式构建器。 |
| [ExtendedPropertiesComparisonField](./extendedpropertiescomparisonfield/) | 定义包含属性描述符和比较字段对的字典，以通过扩展属性进行搜索。 |
| [GetUserSettingsResponse](./getusersettingsresponse/) | 表示对单个用户的 GetUsersSettings 调用的响应。 |
| [GetUserSettingsResponseCollection](./getusersettingsresponsecollection/) | 表示对 GetUserSettings 的响应集合。 |
| [InboxRule](./inboxrule/) | 表示一个收件箱规则。 |
| [RuleActions](./ruleactions/) | 表示规则可用的操作集合。 |
| [RulePredicates](./rulepredicates/) | 表示规则谓词。 |
| [SizeRange](./sizerange/) | 表示大小范围。 |
| [UserSettingError](./usersettingerror/) | 表示 GetUserSettings 请求产生的错误。 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IExchangeClientBase](./iexchangeclientbase/) | 表示基础 Exchange 客户端的接口。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [AutodiscoverErrorCode](./autodiscovererrorcode/) | 定义 Autodiscover 服务可能返回的错误代码。 |
| [ExchangeCalendarPermissionLevel](./exchangecalendarpermissionlevel/) | 指定用户在日历文件夹上的权限级别。 |
| [ExchangeCalendarPermissionReadAccess](./exchangecalendarpermissionreadaccess/) | Sspecifies 是否用户有权限读取文件夹中的项目。 |
| [ExchangeFolderPermissionAction](./exchangefolderpermissionaction/) | 定义用户在文件夹中拥有编辑或删除权限的项目。 |
| [ExchangeFolderPermissionLevel](./exchangefolderpermissionlevel/) | 指定用户在文件夹上的权限级别。 |
| [ExchangeFolderPermissionReadAccess](./exchangefolderpermissionreadaccess/) | Sspecifies 是否用户有权限读取文件夹中的项目。 |
| [ExchangeFolderType](./exchangefoldertype/) | 枚举特殊文件夹类型。这些值也包含在 PidTagContainerClass 属性中。 |
| [ExchangeFolderUserType](./exchangefolderusertype/) | 枚举特殊用户账户 |
| [ExchangeListMessagesOptions](./exchangelistmessagesoptions/) | 枚举列表消息选项 |
| [ExchangeMessageFlag](./exchangemessageflag/) | 表示消息的标志。 |
| [FlaggedForAction](./flaggedforaction/) | 枚举已标记为操作的项 |
| [ImportanceChoices](./importancechoices/) | 枚举项目的重要性级别 |
| [MessageInfoType](./messageinfotype/) | 枚举消息类型。 |
| [RulePredicateFlags](./rulepredicateflags/) | 表示 RulePredicate 标志 |
| [SearchItemType](./searchitemtype/) | 提供项目类型值，以将搜索结果限制为仅特定类型的项目。 |
| [SensitivityChoices](./sensitivitychoices/) | 枚举项目可用的敏感级别类型。 |
| [UserSettingName](./usersettingname/) | 可以使用 GetUserSettings 请求的用户设置。 |


