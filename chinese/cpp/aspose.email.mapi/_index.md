---
title: "Aspose::Email::Mapi 命名空间"
linktitle: "Aspose::Email::Mapi"
articleTitle: "Aspose::Email::Mapi"
second_title: "Aspose.Email for C++"
description: "提供用于创建、解析和管理 MAPI 对象（如消息、联系人和跟进信息）的类和接口。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/
---

## Aspose::Email::Mapi namespace

Aspose::Email::Mapi 命名空间对 API 表面进行分组，使开发者能够直接从 C++ 使用 Microsoft Outlook MAPI 数据结构。它包括用于处理联系人、消息解析错误、后续管理、属性标记以及内联附件提取的实用工具。


## 类

| 名称 | 描述 |
| --- | --- |
| [ContactSaveOptions](./contactsaveoptions/) | 表示基础联系人保存选项 |
| [Details_FileAccessViolationException](./details_fileaccessviolationexception/) | 当文件被其他调用者打开并锁定时，将抛出此异常。 |
| [Details_MapiMessageParseException](./details_mapimessageparseexception/) | 在解析 MapiMessage 时出现错误时会抛出此异常。 |
| [FollowUpManager](./followupmanager/) | 提供设置和处理 Outlook 后续标记及类别的能力。 |
| [FollowUpOptions](./followupoptions/) | 表示在消息中使用后续标记和提醒的选项。 |
| [IMapiMessageItem](./imapimessageitem/) | Outlook 中所有消息项的基础接口 |
| [INamedPropertyTagProvider](./inamedpropertytagprovider/) | 具名 MAPI 属性标签提供程序的接口。 |
| [InlineAttachmentExtractor](./inlineattachmentextractor/) | Provides ability to extract files from MSO packages. Can be used to process \"ole |
| [KnownPropertyList](./knownpropertylist/) | 只读的主属性列表为实现者提供了单一来源的 |
| [KnownPropertySets](./knownpropertysets/) | [MS-OXCDATA]: 常用属性集 |
| [MailConversionOptions](./mailconversionoptions/) | 在从 MapiMessage 转换为 MailMessage 时指定其他选项。 |
| [MapiAttachment](./mapiattachment/) | 表示消息附件。 |
| [MapiAttachmentCollection](./mapiattachmentcollection/) | 表示 MapiAttachment 对象的集合。 |
| [MapiAttachmentPropertyStream](./mapiattachmentpropertystream/) | 表示附件对象的属性流。 |
| [MapiCalendar](./mapicalendar/) | 表示一个 MAPI 日历项。 |
| [MapiCalendarAttendees](./mapicalendarattendees/) | 表示 MAPI 日历的与会者 |
| [MapiCalendarCollection](./mapicalendarcollection/) | 表示 MapiCalendar 的集合。 |
| [MapiCalendarDailyRecurrencePattern](./mapicalendardailyrecurrencepattern/) | 表示 MAPI 日历的每日重复模式 |
| [MapiCalendarEventRecurrence](./mapicalendareventrecurrence/) | 表示日历对象的重复属性 |
| [MapiCalendarExceptionInfo](./mapicalendarexceptioninfo/) | 异常指定对重复系列实例的更改。 |
| [MapiCalendarIcsSaveOptions](./mapicalendaricssaveoptions/) |  |
| [MapiCalendarMonthlyNthRecurrencePattern](./mapicalendarmonthlynthrecurrencepattern/) | 表示 MAPI 日历的每月第 n 次重复模式 |
| [MapiCalendarMonthlyRecurrencePattern](./mapicalendarmonthlyrecurrencepattern/) | 表示 MAPI 日历的每月重复模式 |
| [MapiCalendarMsgSaveOptions](./mapicalendarmsgsaveoptions/) |  |
| [MapiCalendarRecurrencePattern](./mapicalendarrecurrencepattern/) | 表示 MAPI 重复模式 |
| [MapiCalendarRecurrencePatternFactory](./mapicalendarrecurrencepatternfactory/) | 表示 MapiCalendarRecurrencePattern 的工厂 |
| [MapiCalendarSaveOptions](./mapicalendarsaveoptions/) |  |
| [MapiCalendarTimeZone](./mapicalendartimezone/) | 表示 MAPI 日历时区信息 |
| [MapiCalendarTimeZoneInfo](./mapicalendartimezoneinfo/) | 表示 MAPI 日历时区规则 |
| [MapiCalendarTimeZoneInfoCollection](./mapicalendartimezoneinfocollection/) | 表示 MapiCalendarTimeZoneInfo 的集合 |
| [MapiCalendarTimeZoneRule](./mapicalendartimezonerule/) | 表示指示何时开始使用标准/夏令时的时区规则 |
| [MapiCalendarWeeklyRecurrencePattern](./mapicalendarweeklyrecurrencepattern/) | 表示 MAPI 日历的每周重复模式 |
| [MapiCalendarYearlyAndMonthlyRecurrencePattern](./mapicalendaryearlyandmonthlyrecurrencepattern/) | 表示 MAPI 日历的年度和月度重复模式 |
| [MapiContact](./mapicontact/) | 表示一个 MAPI 联系人项。 |
| [MapiContactAddress](./mapicontactaddress/) | MapiContactElectronicAddress 和 MapiContactPhysicalAddr 的基抽象类 |
| [MapiContactCollection](./mapicontactcollection/) | 表示 MapiContact 的集合 |
| [MapiContactElectronicAddress](./mapicontactelectronicaddress/) | 指代定义电子邮件地址或传真地址的属性组 |
| [MapiContactElectronicAddressPropertySet](./mapicontactelectronicaddresspropertyset/) | 指定最多三个不同电子邮件地址（Email1、Email2、a）的属性 |
| [MapiContactEventPropertySet](./mapicontacteventpropertyset/) | 指定与联系人关联的事件 |
| [MapiContactNamePropertySet](./mapicontactnamepropertyset/) | 这些属性用于指定联系人所代表的人的姓名 |
| [MapiContactOtherPropertySet](./mapicontactotherpropertyset/) | 这些属性用于指定联系人的其他属性。 |
| [MapiContactPersonalInfoPropertySet](./mapicontactpersonalinfopropertyset/) | 指定其他附加的联系信息 |
| [MapiContactPhoto](./mapicontactphoto/) | 包含联系人的照片数据和类型。 |
| [MapiContactPhysicalAddress](./mapicontactphysicaladdress/) | 指代定义联系人实体地址的属性组。 |
| [MapiContactPhysicalAddressPropertySet](./mapicontactphysicaladdresspropertyset/) | 指定三个实体地址：家庭地址、工作地址和其他地址。 |
| [MapiContactProfessionalPropertySet](./mapicontactprofessionalpropertyset/) | 这些属性用于存储所代表的人的专业详细信息 |
| [MapiContactPropertySet](./mapicontactpropertyset/) | 所有 MapiContact 属性集的基类。 |
| [MapiContactSaveOptions](./mapicontactsaveoptions/) | 指定联系人的保存选项。 |
| [MapiContactTelephonePropertySet](./mapicontacttelephonepropertyset/) | 为联系人指定可选的电话号码 |
| [MapiConversionOptions](./mapiconversionoptions/) | 此类允许用户在从 Ma 转换时指定其他选项 |
| [MapiDistributionList](./mapidistributionlist/) | 表示一个 MAPI 通讯组项目。 |
| [MapiDistributionListMember](./mapidistributionlistmember/) | 表示个人通讯组的成员。 |
| [MapiDistributionListMemberCollection](./mapidistributionlistmembercollection/) | 表示 MapiDistributionListMember 对象的集合。 |
| [MapiDistributionListSaveOptions](./mapidistributionlistsaveoptions/) | 指定 DistributionList 的保存选项。 |
| [MapiElectronicAddress](./mapielectronicaddress/) | 指代定义电子邮件地址或传真地址的属性组。 |
| [MapiJournal](./mapijournal/) | 表示一个 MAPI 日志项目。 |
| [MapiLazyRtfProperty](./mapilazyrtfproperty/) | 继承 Aspose::Email::Mapi::MapiProperty。 |
| [MapiMessage](./mapimessage/) | 表示可解析的 Outlook Message 格式文档。 |
| [MapiMessageItemBase](./mapimessageitembase/) | 表示所有 MapiMessageItem 类的基类并保留公共集合 |
| [MapiMessagePropertyStream](./mapimessagepropertystream/) | 表示属性流。 |
| [MapiMessageReader](./mapimessagereader/) | 表示可以读取 Microsoft Outlook Message 格式文档的读取器。 |
| [MapiNamedProperty](./mapinamedproperty/) | 表示命名属性的数据类型。 |
| [MapiNamedPropertyMappingStorage](./mapinamedpropertymappingstorage/) | 表示已命名属性的映射 |
| [MapiNote](./mapinote/) | 表示一个 MAPI 便笺（"sticky note"）项目。 |
| [MapiObjectProperty](./mapiobjectproperty/) | 表示包含在 Outlook Message 文档中的自定义对象。 |
| [MapiProperty](./mapiproperty/) | 表示 mapi 属性。 |
| [MapiPropertyCollection](./mapipropertycollection/) | 表示 MapiProperty 项目的集合。 |
| [MapiPropertyContainer](./mapipropertycontainer/) | 表示 MapiAttachment、MapiRecipient、MapiMessage 的基类。 |
| [MapiPropertyStream](./mapipropertystream/) | 表示属性流。 |
| [MapiPropertyTag](./mapipropertytag/) | 表示 MAPI 属性标签的定义。 |
| [MapiRecipient](./mapirecipient/) | 表示 Microsoft Outlook Message 中的收件人信息。 |
| [MapiRecipientCollection](./mapirecipientcollection/) | 表示 MapiRecipient 对象的集合。 |
| [MapiRecipientPropertyStream](./mapirecipientpropertystream/) | 表示收件人对象的属性流。 |
| [MapiTask](./mapitask/) | 表示一个 MAPI 任务项目。 |
| [MapiTaskCollection](./mapitaskcollection/) | 表示 MapiTask 的集合 |
| [MapiTaskUsers](./mapitaskusers/) | 表示有关任务用户的信息。 |
| [OleDocumentFormat](./oledocumentformat/) | 表示 OLE 文档的格式。 |
| [PidLidPropertyDescriptor](./pidlidpropertydescriptor/) | 类包含属性描述信息。 |
| [PidNamePropertyDescriptor](./pidnamepropertydescriptor/) | 类包含属性描述信息。 |
| [PidTagPropertyDescriptor](./pidtagpropertydescriptor/) | 类包含属性描述信息。 |
| [PropertyDescriptor](./propertydescriptor/) | 类包含属性描述信息。 |
| [ReferenceAttachmentOptions](./referenceattachmentoptions/) | 表示向 MAPI mes 添加引用附件的配置选项。 |
| [UserReaction](./userreaction/) | 表示用户的反应。 |
| [WebDavContactSaveOptions](./webdavcontactsaveoptions/) | 指定联系人的保存选项。 |

## 枚举

| 名称 | 描述 |
| --- | --- |
| [BodyContentType](./bodycontenttype/) | 消息正文的内容类型。 |
| [ContactSaveFormat](./contactsaveformat/) | 枚举联系人保存格式 |
| [MapiCalendarBusyStatus](./mapicalendarbusystatus/) | 枚举 mapi 日历可能的忙碌状态 |
| [MapiCalendarClientIntent](./mapicalendarclientintent/) | 枚举用户可以在 Meeting 对象上执行的操作 |
| [MapiCalendarDayOfWeek](./mapicalendardayofweek/) | 枚举 mapi 日历重复模式的星期几 |
| [MapiCalendarOverrideFlags](./mapicalendaroverrideflags/) | 指定 MapiCalendarOverrideFlags 结构中哪些数据具有不同的值。 |
| [MapiCalendarRecurrenceCalendarType](./mapicalendarrecurrencecalendartype/) | 枚举 mapi 重复的日历类型 |
| [MapiCalendarRecurrenceEndType](./mapicalendarrecurrenceendtype/) | 枚举重复的结束类型。 |
| [MapiCalendarRecurrenceFrequency](./mapicalendarrecurrencefrequency/) | 枚举 mapi 日历重复频率 |
| [MapiCalendarRecurrencePatternType](./mapicalendarrecurrencepatterntype/) | 枚举 mapi 日历重复模式类型 |
| [MapiCalendarState](./mapicalendarstate/) | 枚举约会状态 |
| [MapiCalendarTimeZoneFlags](./mapicalendartimezoneflags/) | 枚举指定 TimeZoneRule 信息的各个位标志 |
| [MapiContactGender](./mapicontactgender/) | 联系人的性别 |
| [MapiContactPhotoImageFormat](./mapicontactphotoimageformat/) | 枚举 MapiContact 照片图像格式。 |
| [MapiDistributionListContactAddressType](./mapidistributionlistcontactaddresstype/) | 表示个人分发列表成员的地址类型。 |
| [MapiDistributionListEntryIdType](./mapidistributionlistentryidtype/) | 指定 EntryID 的类型。 |
| [MapiItemType](./mapiitemtype/) | 表示可显式转换为 t 对象的 MAPI 项目类型 |
| [MapiJournalDocumentStatus](./mapijournaldocumentstatus/) | 指示文档的状态。 |
| [MapiJournalFlags](./mapijournalflags/) | 包含关于 Journal 对象的元数据。必须为零或以下之一 |
| [MapiMessageFlags](./mapimessageflags/) | MapiMessageFlags。 |
| [MapiObjectType](./mapiobjecttype/) | 表示 mapi 对象类型。 |
| [MapiPropertyType](./mapipropertytype/) | 表示 MapiProperty 数据的数据类型。 |
| [MapiRecipientTrackStatus](./mapirecipienttrackstatus/) | 表示与会者返回的响应状态。 |
| [MapiRecipientType](./mapirecipienttype/) | 表示 PR_RECIPIENT_TYPE 属性，其中包含收件人的类型 |
| [MapiTaskAcceptanceState](./mapitaskacceptancestate/) | 指示任务的接受状态。 |
| [MapiTaskFlags](./mapitaskflags/) | 包含 Task 对象的指示标志。 |
| [MapiTaskHistory](./mapitaskhistory/) | 指示对 Task 对象最近所做更改的类型。 |
| [MapiTaskMode](./mapitaskmode/) | 表示任务对象的分配状态。 |
| [MapiTaskOwnership](./mapitaskownership/) | 指示当前用户相对于 Task 对象的角色。 |
| [MapiTaskPriority](./mapitaskpriority/) | 表示任务的优先级。 |
| [MapiTaskState](./mapitaskstate/) | 指示 Task 对象的分配状态。 |
| [MapiTaskStatus](./mapitaskstatus/) | 表示用户在任务上的进度状态。 |
| [NoteColor](./notecolor/) | 指定 Note 对象的建议背景颜色 |
| [NoteSaveFormat](./notesaveformat/) | 枚举 NoteSaveFormat |
| [OutlookMessageFormat](./outlookmessageformat/) | 表示 outlook 消息格式。 |
| [PropertyDataType](./propertydatatype/) | [MS-OXCDATA]：数据结构 |
| [ReactionType](./reactiontype/) | 指定用户对消息可以拥有的反应类型。 |
| [TaskSaveFormat](./tasksaveformat/) | 枚举 TaskSaveFormat |

