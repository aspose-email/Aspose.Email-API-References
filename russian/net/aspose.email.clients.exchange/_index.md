---
title: "Aspose.Email.Clients.Exchange"
second_title: "Aspose.Email для .NET справка по API"
description: "Общие типы для подключения к почтовым ящикам Microsoft Exchange Server"
type: docs
weight: 130
url: /ru/net/aspose.email.clients.exchange/
---
Общие типы для подключения к почтовым ящикам Microsoft Exchange Server.

## Классы

| Класс | Описание |
| --- | --- |
| [AppointmentPageInfo](./appointmentpageinfo/) | Содержит информацию о полученной странице, когда используются методы постраничного вывода. |
| [AppointmentQueryBuilder](./appointmentquerybuilder/) | Представляет построитель поискового выражения, используемого протоколом Exchange. |
| [AutodiscoverRedirectionUrlValidationCallback](./autodiscoverredirectionurlvalidationcallback/) | Определяет делегат, используемый AutodiscoverService для запроса, можно ли использовать redirectionUrl. |
| [AutodiscoverResponse](./autodiscoverresponse/) | Представляет базовый класс для всех ответов, возвращаемых службой Autodiscover. |
| [AutodiscoverResponseCollection&lt;TResponse&gt;](./autodiscoverresponsecollection-1/) | Представляет коллекцию ответов на вызов службы Autodiscover. |
| [AutodiscoverService](./autodiscoverservice/) | Представляет привязку к службе Exchange Autodiscover. |
| [AutodiscoverServiceBase](./autodiscoverservicebase/) | Представляет абстрактную привязку к службе Autodiscover. |
| [ComparisonFieldAdapter](./comparisonfieldadapter/) | Реализует адаптер для использования [`ComparisonField`](../aspose.email.tools.search/comparisonfield/) в соответствии с их типом |
| [ContactQueryBuilder](./contactquerybuilder/) | Представляет построитель поискового выражения, используемого протоколом Exchange. |
| [ExchangeAdvancedSyntaxMailQuery](./exchangeadvancedsyntaxmailquery/) | Представляет критерии поиска, которые используются для сопоставления нескольких свойств сообщений в почтовом ящике. Реализует поиск по Advanced Query Syntax (AQS), используемый EWS. AQS описан по адресу https://docs.microsoft.com/exchange/client-developer/exchange-web-services/how-to-perform-an-aqs-search-by-using-ews-in-exchange. |
| [ExchangeAdvancedSyntaxQueryBuilder](./exchangeadvancedsyntaxquerybuilder/) | Представляет построитель поискового выражения, основанного на Advanced Query Syntax (AQS), используемого протоколом Exchange. AQS является альтернативой поисковым фильтрам для выражения критериев поиска. |
| [ExchangeAttachmentInfo](./exchangeattachmentinfo/) | Представляет информацию о вложении, передаваемую через протоколы Exchange. |
| [ExchangeAttachmentInfoCollection](./exchangeattachmentinfocollection/) | Представляет коллекцию [`ExchangeAttachmentInfo`](../aspose.email.clients.exchange/exchangeattachmentinfo/) |
| [ExchangeBasePermission](./exchangebasepermission/) | Предоставляет абстрактный базовый класс для разрешений к папкам на сервере Exchange. |
| [ExchangeCalendarPermission](./exchangecalendarpermission/) | Представляет разрешение на календарную папку. |
| [ExchangeClientBase](./exchangeclientbase/) | Предоставляет абстрактный базовый класс для доступа к MS Exchange Server. |
| [ExchangeDistributionList](./exchangedistributionlist/) | Представляет свойства списка рассылки. |
| [ExchangeFolderInfo](./exchangefolderinfo/) | Предоставляет информацию о папке MS Exchange. |
| [ExchangeFolderInfoCollection](./exchangefolderinfocollection/) | Представляет коллекцию объектов ExchangeMessageInfo. |
| [ExchangeFolderPageInfo](./exchangefolderpageinfo/) | Содержит информацию о полученной странице, когда используются методы постраничного вывода. |
| [ExchangeFolderPermission](./exchangefolderpermission/) | Представляет разрешение на папку. |
| [ExchangeFolderPermissionCollection](./exchangefolderpermissioncollection/) | Представляет коллекцию [`ExchangeFolderPermission`](../aspose.email.clients.exchange/exchangefolderpermission/) |
| [ExchangeFolderUserInfo](./exchangefolderuserinfo/) | Представляет пользователя, имеющего разрешения доступа к папке. |
| [ExchangeMailboxInfo](./exchangemailboxinfo/) | Представляет информацию о почтовом ящике сервера Exchange. |
| [ExchangeMessageInfo](./exchangemessageinfo/) | Объект ExchangeMessageInfo представляет информацию о электронном письме, полученную из хранилища Exchange. |
| [ExchangeMessageInfoCollection](./exchangemessageinfocollection/) | Представляет коллекцию объектов ExchangeMessageInfo. |
| [ExchangeMessagePageInfo](./exchangemessagepageinfo/) | Содержит информацию о полученной странице, когда используются методы постраничного вывода. |
| [ExchangePermissionCollection](./exchangepermissioncollection/) | Представляет коллекцию [`ExchangeBasePermission`](../aspose.email.clients.exchange/exchangebasepermission/) |
| [ExchangeQueryBuilder](./exchangequerybuilder/) | Представляет построитель поискового выражения на основе поисковых фильтров, используемых протоколом Exchange. |
| [ExtendedPropertiesComparisonField](./extendedpropertiescomparisonfield/) | Определяет словарь с парами дескрипторов свойств и полей сравнения для поиска по расширенным свойствам. |
| [GetUserSettingsResponse](./getusersettingsresponse/) | Представляет ответ на вызов GetUsersSettings для отдельного пользователя. |
| [GetUserSettingsResponseCollection](./getusersettingsresponsecollection/) | Представляет коллекцию ответов на GetUserSettings. |
| [InboxRule](./inboxrule/) | Представляет правило входящей почты. |
| [RuleActions](./ruleactions/) | Представляет набор действий, доступных правилу. |
| [RulePredicates](./rulepredicates/) | Представляет предикат правила. |
| [SizeRange](./sizerange/) | Представляет диапазон размеров. |
| [UserSettingError](./usersettingerror/) | Представляет ошибку запроса GetUserSettings. |
## Интерфейсы

| Интерфейс | Описание |
| --- | --- |
| [IExchangeClientBase](./iexchangeclientbase/) | Представляет интерфейс базовых клиентов Exchange. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [AutodiscoverErrorCode](./autodiscovererrorcode/) | Определяет коды ошибок, которые может вернуть сервис Autodiscover. |
| [ExchangeCalendarPermissionLevel](./exchangecalendarpermissionlevel/) | Указывает уровень разрешения, который пользователь имеет на календарной папке. |
| [ExchangeCalendarPermissionReadAccess](./exchangecalendarpermissionreadaccess/) | Указывает, имеет ли пользователь разрешение на чтение элементов в папке. |
| [ExchangeFolderPermissionAction](./exchangefolderpermissionaction/) | Определяет, какие элементы в папке пользователь имеет право редактировать или удалять. |
| [ExchangeFolderPermissionLevel](./exchangefolderpermissionlevel/) | Указывает уровень разрешения, который пользователь имеет для папки. |
| [ExchangeFolderPermissionReadAccess](./exchangefolderpermissionreadaccess/) | Указывает, имеет ли пользователь разрешение на чтение элементов в папке. |
| [ExchangeFolderType](./exchangefoldertype/) | Перечисляет типы особых папок. Эти значения также содержатся в свойстве PidTagContainerClass. |
| [ExchangeFolderUserType](./exchangefolderusertype/) | Перечисляет особые учётные записи пользователей |
| [ExchangeListMessagesOptions](./exchangelistmessagesoptions/) | Перечисляет параметры списка сообщений |
| [ExchangeMessageFlag](./exchangemessageflag/) | Представляет флаги сообщения. |
| [FlaggedForAction](./flaggedforaction/) | Перечисляет помеченные для действия |
| [ImportanceChoices](./importancechoices/) | Перечисляет уровни важности элемента |
| [MessageInfoType](./messageinfotype/) | Перечисляет типы сообщений. |
| [RulePredicateFlags](./rulepredicateflags/) | Представляет флаги RulePredicate |
| [SearchItemType](./searchitemtype/) | Предоставляет значения типов элементов, чтобы ограничить результаты поиска только определённым типом элемента. |
| [SensitivityChoices](./sensitivitychoices/) | Перечисляет типы уровней чувствительности, доступные для элемента. |
| [UserSettingName](./usersettingname/) | Настройки пользователя, которые можно запросить с помощью GetUserSettings. |


