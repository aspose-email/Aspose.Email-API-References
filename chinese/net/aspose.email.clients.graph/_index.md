---
title: "Aspose.Email.Clients.Graph"
second_title: "Aspose.Email 的 .NET API 参考"
description: "通过 Microsoft Graph REST API 访问 Microsoft 365 邮件、日历、联系人和笔记本。"
type: docs
weight: 200
url: /zh/net/aspose.email.clients.graph/
---
通过 Microsoft Graph REST API 访问 Microsoft 365 邮件、日历、联系人和笔记本。

## 类

| 类 | 描述 |
| --- | --- |
| [BaseRestObject](./baserestobject/) | 表示基对象的功能。 |
| [Bucket](./bucket/) | https://docs.microsoft.com/en-us/graph/api/resources/plannerbucket?view=graph-rest-1.0 plannerBucket 资源表示 Office 365 中计划任务的一个桶（或 "custom column"）。它包含在 plannerPlan 中，并且可以拥有 plannerTasks 的集合。 |
| [CalendarInfo](./calendarinfo/) | 表示日历信息。 |
| [CalendarInfoCollection](./calendarinfocollection/) | 表示 GraphCalendarInfo 的集合。 |
| [ClassificationOverride](./classificationoverride/) | 表示用户对特定发件人收到的邮件应始终被分类的覆盖设置。 |
| [FolderInfo](./folderinfo/) | 表示个人文件夹信息。 |
| [FolderInfoCollection](./folderinfocollection/) | 表示 GraphFolderInfo 的集合。 |
| [GraphClient](./graphclient/) | 通过使用 REST API 提供对 MS Graph 的访问。 |
| [GraphMessagePageInfo](./graphmessagepageinfo/) | 在使用分页方法时，包含检索页面的信息。 |
| [GraphQueryBuilder](./graphquerybuilder/) | 表示基于搜索过滤器的搜索表达式构建器，该构建器由 MS Graph 协议使用。 |
| [GraphRetryPolicy](./graphretrypolicy/) | 配置对瞬时 Microsoft Graph 响应的自动重试处理。 |
| [GraphThrottlingException](./graphthrottlingexception/) | 表示 Microsoft Graph 的限流或瞬时服务响应。 |
| [Identity](./identity/) | https://docs.microsoft.com/en-us/graph/api/resources/identity?view=graph-rest-1.0 Identity 资源表示行为者的身份。例如，行为者可以是用户、设备或应用程序。 |
| [IdentitySet](./identityset/) | https://docs.microsoft.com/en-us/graph/api/resources/identityset?view=graph-rest-1.0 IdentitySet 资源是身份资源的键控集合。它用于表示与项目的各种事件关联的一组身份，例如创建者或最后修改者。 |
| [KnownFolders](./knownfolders/) | 已知文件夹 |
| [MessageInfo](./messageinfo/) | MessageInfo 表示从 Graph 服务获取的服务器项目信息。 |
| [MessageInfoCollection](./messageinfocollection/) | 表示 GraphMessageInfo 的集合。 |
| [Notebook](./notebook/) | https://docs.microsoft.com/en-us/graph/api/resources/notebook?view=graph-rest-1.0 一个 OneNote 笔记本。 |
| [NotebookCollection](./notebookcollection/) | 表示 Notebook 的集合。 |
| [NotebookLinks](./notebooklinks/) | https://docs.microsoft.com/en-us/graph/api/resources/notebooklinks?view=graph-rest-1.0 用于打开 OneNote 笔记本的链接。 |
| [ODataQueryBuilder](./odataquerybuilder/) | 此类提供参数（支持 Microsoft Graph），并构建查询，以指定和控制响应中返回的数据量。 |
| [OnenoteOperation](./onenoteoperation/) | 某些长时间运行的 OneNote 操作的状态。 |
| [OutlookCategory](./outlookcategory/) | 表示用户可以用来对 Outlook 项目（如邮件和事件）进行分组的类别。用户在主列表中定义类别，并可以将一个或多个这些用户定义的类别应用于项目。 https://docs.microsoft.com/en-us/graph/api/resources/outlookcategory?view=graph-rest-1.0 |
| [TaskListInfo](./tasklistinfo/) | 表示关于 TaskList 的信息。 |
| [TaskListInfoCollection](./tasklistinfocollection/) | 表示 TaskListInfo 的集合。 |
| [Thumbnail](./thumbnail/) | https://docs.microsoft.com/en-us/graph/api/resources/thumbnail?view=graph-rest-1.0 thumbnail 资源类型表示图像、视频、文档或任何具有位图表示的项目的缩略图。 |
| [ThumbnailSet](./thumbnailset/) | https://docs.microsoft.com/en-us/graph/api/resources/thumbnailset?view=graph-rest-1.0 ThumbnailSet 资源是缩略图资源的键控集合。它用于表示与 DriveItem 关联的一组缩略图。 |
| [UpdateSettings](./updatesettings/) | 更新设置 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IGraphClient](./igraphclient/) | 表示 Graph REST 客户端的接口。 |
| [IGraphClientAsync](./igraphclientasync/) | 表示具有异步操作的 GraphClient 接口。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [CalendarColor](./calendarcolor/) | 枚举用于在 UI 中区分日历与其他日历的颜色主题。属性值包括：auto、lightBlue、lightGreen、lightOrange、lightGray、lightYellow、lightTeal、lightPink、lightBrown、lightRed、maxColor。 |
| [CalendarRoleType](./calendarroletype/) | 表示日历的共享或委派权限级别。 |
| [CategoryPreset](./categorypreset/) | 预设颜色枚举用于描述类别，并映射到 25 种预定义颜色之一。注意：颜色的可能取值为预设常量，如 None、preset0 和 preset1。每个预设常量进一步映射到一种颜色；实际颜色取决于显示这些类别的 Outlook 客户端。 |
| [ClassificationType](./classificationtype/) | https://docs.microsoft.com/en-us/graph/api/resources/enums?view=graph-rest-1.0 https://docs.microsoft.com/en-us/graph/api/resources/inferenceclassificationoverride?view=graph-rest-1.0 指定应始终如何对来自特定发件人的传入消息进行分类。 |
| [GraphRetryDelayStrategy](./graphretrydelaystrategy/) | 指定如何计算瞬时 Microsoft Graph 响应的重试延迟。 |
| [OnlineMeetingProvider](./onlinemeetingprovider/) | 此日历发送的会议的默认在线会议提供程序。可能的值有：unknown、skypeForBusiness、skypeForConsumer、teamsForBusiness。 |
| [ResourceType](./resourcetype/) | 您正在引用的 Microsoft Graph 中的资源。 |
| [UserRole](./userrole/) | OneNote 用户角色 |
| [WellknownTaskListName](./wellknowntasklistname/) | 属性指示列表名称（如果给定的列表是已知列表）。可能的值有：none、defaultList、flaggedEmails、unknownFutureValue。 |


