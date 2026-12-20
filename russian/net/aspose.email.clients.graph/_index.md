---
title: "Aspose.Email.Clients.Graph"
second_title: "Aspose.Email для .NET справка по API"
description: "Доступ к почте, календарям, контактам и блокнотам Microsoft 365 через REST API Microsoft Graph"
type: docs
weight: 200
url: /ru/net/aspose.email.clients.graph/
---
Получайте доступ к почте, календарям, контактам и блокнотам Microsoft 365 через Microsoft Graph REST API.

## Классы

| Класс | Описание |
| --- | --- |
| [BaseRestObject](./baserestobject/) | https://docs.microsoft.com/en-us/graph/api/resources/plannerbucket?view=graph-rest-1.0 Ресурс plannerBucket представляет собой корзину (или «настраиваемый столбец») для задач в плане в Office 365. Он находится в plannerPlan и может иметь коллекцию plannerTasks. |
| [Bucket](./bucket/) | Представляет информацию о календаре. |
| [CalendarInfo](./calendarinfo/) | Представляет коллекцию GraphCalendarInfo. |
| [CalendarInfoCollection](./calendarinfocollection/) | Представляет переопределение пользователя для того, как входящие сообщения от конкретного отправителя всегда должны классифицироваться. |
| [ClassificationOverride](./classificationoverride/) | Представляет информацию о личной папке. |
| [FolderInfo](./folderinfo/) | Представляет коллекцию GraphFolderInfo. |
| [FolderInfoCollection](./folderinfocollection/) | Обеспечивает доступ к MS Graph с использованием REST API. |
| [GraphClient](./graphclient/) | Содержит информацию о полученной странице при использовании методов постраничного вывода. |
| [GraphMessagePageInfo](./graphmessagepageinfo/) | Содержит информацию о полученной странице, когда используются методы постраничного вывода. |
| [GraphQueryBuilder](./graphquerybuilder/) | Представляет построитель поискового выражения на основе поисковых фильтров, используемых протоколом MS Graph. |
| [GraphRetryPolicy](./graphretrypolicy/) | Настраивает автоматическую обработку повторных попыток для временных ответов Microsoft Graph. |
| [GraphThrottlingException](./graphthrottlingexception/) | Представляет throttling или временный ответ сервиса Microsoft Graph. |
| [Identity](./identity/) | https://docs.microsoft.com/en-us/graph/api/resources/identity?view=graph-rest-1.0 Ресурс Identity представляет идентичность актёра. Например, актёром может быть пользователь, устройство или приложение. |
| [IdentitySet](./identityset/) | https://docs.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-1.0 Ресурс IdentitySet — это коллекция ресурсов идентичности с ключами. Он используется для представления набора идентичностей, связанных с различными событиями элемента, такими как создано кем‑то или последняя модификация кем‑то. |
| [KnownFolders](./knownfolders/) | Известные папки |
| [MessageInfo](./messageinfo/) | MessageInfo представляет информацию о серверном элементе, полученную из сервиса Graph. |
| [MessageInfoCollection](./messageinfocollection/) | Представляет коллекцию GraphMessageInfo. |
| [Notebook](./notebook/) | https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0 OneNote блокнот. |
| [NotebookCollection](./notebookcollection/) | Представляет коллекцию Notebook. |
| [NotebookLinks](./notebooklinks/) | https://docs.microsoft.com/en-us/graph/api/resources/notebooklinks?view=graph-rest-1.0 Ссылки для открытия OneNote блокнота. |
| [ODataQueryBuilder](./odataquerybuilder/) | Этот класс предоставляет параметры (поддерживаемые Microsoft Graph) и формирует запрос, который определяет и контролирует объём данных, возвращаемых в ответе. |
| [OnenoteOperation](./onenoteoperation/) | Статус некоторых длительных операций OneNote. |
| [OutlookCategory](./outlookcategory/) | Представляет категорию, с помощью которой пользователь может группировать элементы Outlook, такие как сообщения и события. Пользователь определяет категории в основном списке и может применить одну или несколько этих пользовательских категорий к элементу. https://docs.microsoft.com/en-us/graph/api/resources/outlookcategory?view=graph-rest-1.0 |
| [TaskListInfo](./tasklistinfo/) | Представляет информацию о TaskList. |
| [TaskListInfoCollection](./tasklistinfocollection/) | Представляет коллекцию TaskListInfo. |
| [Thumbnail](./thumbnail/) | https://docs.microsoft.com/en-us/graph/api/resources/thumbnail?view=graph-rest-1.0 Тип ресурса thumbnail представляет миниатюру изображения, видео, документа или любого элемента, имеющего растровое представление. |
| [ThumbnailSet](./thumbnailset/) | https://docs.microsoft.com/en-us/graph/api/resources/thumbnailset?view=graph-rest-1.0 Ресурс ThumbnailSet — это коллекция ресурсов thumbnail с ключами. Он используется для представления набора миниатюр, связанных с DriveItem. |
| [UpdateSettings](./updatesettings/) | Обновить настройки |
## Интерфейсы

| Интерфейс | Описание |
| --- | --- |
| [IGraphClient](./igraphclient/) | Представляет интерфейс для клиента Graph REST. |
| [IGraphClientAsync](./igraphclientasync/) | Представляет интерфейс с асинхронными операциями для GraphClient. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [CalendarColor](./calendarcolor/) | Перечисляет цветовую тему, позволяющую отличать календарь от других календарей в пользовательском интерфейсе. Значения свойства: auto, lightBlue, lightGreen, lightOrange, lightGray, lightYellow, lightTeal, lightPink, lightBrown, lightRed, maxColor. |
| [CalendarRoleType](./calendarroletype/) | Представляет уровни прав доступа для совместного использования или делегирования календаря. |
| [CategoryPreset](./categorypreset/) | Предустановленное перечисление цветов, характеризующее категории и сопоставляемое с одним из 25 предопределённых цветов. Примечание: возможные значения цвета — предустановленные константы, такие как None, preset0 и preset1. Каждая предустановленная константа далее сопоставляется с цветом; фактический цвет зависит от клиента Outlook, в котором отображаются категории. |
| [ClassificationType](./classificationtype/) | https://docs.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-1.0 https://docs.microsoft.com/en-us/graph/api/resources/inferenceclassificationoverride?view=graph-rest-1.0 Указывает, как входящие сообщения от конкретного отправителя всегда должны классифицироваться. |
| [GraphRetryDelayStrategy](./graphretrydelaystrategy/) | Указывает, как рассчитываются задержки повторных попыток для временных ответов Microsoft Graph. |
| [OnlineMeetingProvider](./onlinemeetingprovider/) | Поставщик онлайн‑встреч по умолчанию для встреч, отправляемых из этого календаря. Возможные значения: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness. |
| [ResourceType](./resourcetype/) | Ресурс в Microsoft Graph, на который вы ссылаетесь. |
| [UserRole](./userrole/) | Роль пользователя OneNote |
| [WellknownTaskListName](./wellknowntasklistname/) | Свойство, указывающее имя списка, если данный список является известным. Возможные значения: none, defaultList, flaggedEmails, unknownFutureValue. |


