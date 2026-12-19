---
title: "Aspose.Email.Mapi"
second_title: "Aspose.Email 的 .NET API 参考"
description: "处理 Outlook 项目、邮件、联系人、约会、任务和笔记及其 MAPI 属性。"
type: docs
weight: 310
url: /zh/net/aspose.email.mapi/
---
处理 Outlook 项目——消息、联系人、约会、任务和笔记——以及它们的 MAPI 属性。

## 类

| 类 | 描述 |
| --- | --- |
| [ContactSaveOptions](./contactsaveoptions/) | 用于控制联系人保存方式的选项的基类。派生类选择格式：[`VCardSaveOptions`](../aspose.email.personalinfo.vcard/vcardsaveoptions/) 用于 vCard，[`WebDavContactSaveOptions`](../aspose.email.mapi/webdavcontactsaveoptions/) 用于 WebDAV，[`MapiContactSaveOptions`](../aspose.email.mapi/mapicontactsaveoptions/) 用于 MSG。 |
| [FileAccessViolationException](./fileaccessviolationexception/) | 当文件因被其他进程打开并锁定而无法打开时抛出的异常。 |
| [FollowUpManager](./followupmanager/) | 管理 Outlook 消息的跟进标记、提醒、类别和投票按钮。 |
| [FollowUpOptions](./followupoptions/) | 消息的跟进设置：标记、日期、提醒、类别和投票按钮。 |
| [InlineAttachmentExtractor](./inlineattachmentextractor/) | 提取打包在 MSO 包中的文件，例如 Outlook 在包含嵌入图像或对象的邮件中添加的 `oledata.mso` 附件。 |
| [KnownPropertyList](./knownpropertylist/) | 只读的主属性列表为实现者提供了一个关于所有由构成 Exchange Server 协议文档的规范（MS-OXPROPS）描述的属性的单一信息来源。对应 MS-OXPROPS 2014 年 7 月 31 日的第 16.2 版修订。 |
| [KnownPropertySets](./knownpropertysets/) | 常用属性集的 GUID，如在 [MS-OXCDATA] 中列出。属性集 GUID 与名称或数值 ID 共同标识一个已命名属性。 |
| [MailConversionOptions](./mailconversionoptions/) | 控制如何将 [`MapiMessage`](../aspose.email.mapi/mapimessage/) 转换为 [`MailMessage`](../aspose.email/mailmessage/) 的选项。 |
| [MapiAttachment](./mapiattachment/) | 表示 Outlook 项目的附件。 |
| [MapiAttachmentCollection](./mapiattachmentcollection/) | Outlook 项目的附件。 |
| [MapiAttachmentPropertyStream](./mapiattachmentpropertystream/) | 附件的属性流。 |
| [MapiCalendar](./mapicalendar/) | 表示 Outlook 日历项：约会或会议。 |
| [MapiCalendarAttendees](./mapicalendarattendees/) | 会议的与会者及其响应设置。 |
| [MapiCalendarCollection](./mapicalendarcollection/) | 一组 [`MapiCalendar`](../aspose.email.mapi/mapicalendar/) 项目。 |
| [MapiCalendarDailyRecurrencePattern](./mapicalendardailyrecurrencepattern/) | 每 N 天重复一次，或在每周的选定天重复的循环。 |
| [MapiCalendarEventRecurrence](./mapicalendareventrecurrence/) | 日历事件的循环：模式、时区和系列范围。 |
| [MapiCalendarExceptionInfo](./mapicalendarexceptioninfo/) | 循环系列的例外：其时间、主题或其他细节与系列不同的出现。 |
| [MapiCalendarIcsSaveOptions](./mapicalendaricssaveoptions/) | 将 [`MapiCalendar`](../aspose.email.mapi/mapicalendar/) 保存为 iCalendar（.ics）格式的选项。 |
| [MapiCalendarMonthlyNthRecurrencePattern](./mapicalendarmonthlynthrecurrencepattern/) | 每 N 个月的第 N 个工作日的循环，例如“每月的第二个星期一”。 |
| [MapiCalendarMonthlyRecurrencePattern](./mapicalendarmonthlyrecurrencepattern/) | 每 N 个月的特定日期的循环，例如“每月的第 15 天”。 |
| [MapiCalendarMsgSaveOptions](./mapicalendarmsgsaveoptions/) | 将 [`MapiCalendar`](../aspose.email.mapi/mapicalendar/) 保存为 Outlook MSG 格式的选项。 |
| [MapiCalendarRecurrencePattern](./mapicalendarrecurrencepattern/) | 循环模式的基类：系列重复的频率、起始时间以及结束时间。 |
| [MapiCalendarRecurrencePatternFactory](./mapicalendarrecurrencepatternfactory/) | 从 iCalendar 循环规则创建循环模式。 |
| [MapiCalendarSaveOptions](./mapicalendarsaveoptions/) | 保存 [`MapiCalendar`](../aspose.email.mapi/mapicalendar/) 选项的基类。派生类选择格式。 |
| [MapiCalendarTimeZone](./mapicalendartimezone/) | 日历项的时区，包括其标准时间和夏令时规则。 |
| [MapiCalendarTimeZoneInfo](./mapicalendartimezoneinfo/) | 时区规则：其偏移量以及夏令时的开始和结束时间。 |
| [MapiCalendarTimeZoneInfoCollection](./mapicalendartimezoneinfocollection/) | 时区规则的集合。 |
| [MapiCalendarTimeZoneRule](./mapicalendartimezonerule/) | 标准时间或夏令时开始的时刻。 |
| [MapiCalendarWeeklyRecurrencePattern](./mapicalendarweeklyrecurrencepattern/) | 每 N 周的选定天的循环，例如“每两周的星期一和星期五”。 |
| [MapiCalendarYearlyAndMonthlyRecurrencePattern](./mapicalendaryearlyandmonthlyrecurrencepattern/) | 每 N 个月的循环：在当月的特定日期或当月的第 N 个工作日。周期为 12 的倍数时即为年度循环。 |
| [MapiContact](./mapicontact/) | 表示一个 MAPI 联系人项。 |
| [MapiContactAddress](./mapicontactaddress/) | 联系人地址的基类：电子邮件和传真地址（[`MapiContactElectronicAddress`](../aspose.email.mapi/mapicontactelectronicaddress/)）以及邮政地址（[`MapiContactPhysicalAddress`](../aspose.email.mapi/mapicontactphysicaladdress/)）。 |
| [MapiContactCollection](./mapicontactcollection/) | 一个包含 [`MapiContact`](../aspose.email.mapi/mapicontact/) 项目的集合。 |
| [MapiContactElectronicAddress](./mapicontactelectronicaddress/) | 联系人的电子邮件地址或传真号码。 |
| [MapiContactElectronicAddressPropertySet](./mapicontactelectronicaddresspropertyset/) | 联系人的电子邮件地址（Email1、Email2、Email3）和传真号码（主要、商务、住宅）。 |
| [MapiContactEventPropertySet](./mapicontacteventpropertyset/) | 与联系人关联的日期。 |
| [MapiContactNamePropertySet](./mapicontactnamepropertyset/) | 联系人的姓名：名、姓、头衔等。 |
| [MapiContactOtherPropertySet](./mapicontactotherpropertyset/) | 联系人的其他字段：提醒、隐私、日志以及四个用户自定义字段。 |
| [MapiContactPersonalInfoPropertySet](./mapicontactpersonalinfopropertyset/) | 联系人的个人详细信息，例如网页、配偶、子女、爱好和备注。 |
| [MapiContactPhoto](./mapicontactphoto/) | 联系人的照片：图像数据及其格式。 |
| [MapiContactPhysicalAddress](./mapicontactphysicaladdress/) | 联系人的邮政地址：街道、城市、州或省、邮政编码和国家。 |
| [MapiContactPhysicalAddressPropertySet](./mapicontactphysicaladdresspropertyset/) | 联系人的邮政地址：住宅、工作和其他。其中一个可以标记为邮件地址。 |
| [MapiContactProfessionalPropertySet](./mapicontactprofessionalpropertyset/) | 联系人的职业详细信息：公司、职位、部门、办公室、经理和助理。 |
| [MapiContactPropertySet](./mapicontactpropertyset/) | 联系人属性组的基类，例如姓名、地址和电话号码。 |
| [MapiContactSaveOptions](./mapicontactsaveoptions/) | 将联系人保存为 Outlook MSG 格式的选项。 |
| [MapiContactTelephonePropertySet](./mapicontacttelephonepropertyset/) | 联系人的电话号码。 |
| [MapiConversionOptions](./mapiconversionoptions/) | 控制如何将 [`MailMessage`](../aspose.email/mailmessage/) 转换为 [`MapiMessage`](../aspose.email.mapi/mapimessage/) 的选项。 |
| [MapiDistributionList](./mapidistributionlist/) | 表示一个 MAPI 通讯组项。 |
| [MapiDistributionListMember](./mapidistributionlistmember/) | 个人通讯组的成员。 |
| [MapiDistributionListMemberCollection](./mapidistributionlistmembercollection/) | 通讯组的成员。 |
| [MapiDistributionListSaveOptions](./mapidistributionlistsaveoptions/) | 保存通讯组的选项。 |
| [MapiElectronicAddress](./mapielectronicaddress/) | 电子邮件地址或传真号码，例如会议组织者。 |
| [MapiJournal](./mapijournal/) | 表示一个 MAPI 日志项。 |
| [MapiMessage](./mapimessage/) | 表示一个 Outlook 消息：MSG 文件的内容。 |
| [MapiMessageItemBase](./mapimessageitembase/) | Outlook 项目的基类：消息、约会、任务、联系人等。保存它们的属性、附件和收件人。 |
| [MapiMessageParseException](./mapimessageparseexception/) | 当消息无法解析时抛出的异常。 |
| [MapiMessagePropertyStream](./mapimessagepropertystream/) | 消息的属性流。 |
| [MapiMessageReader](./mapimessagereader/) | 从文件或流中读取 Outlook 消息（MSG 文件）。 |
| [MapiNamedProperty](./mapinamedproperty/) | 命名属性：一种通过属性集 GUID 和名称或数值 ID 而非固定标签来标识的 MAPI 属性。 |
| [MapiNamedPropertyMappingStorage](./mapinamedpropertymappingstorage/) | 消息的命名属性与其存储标签之间的映射。 |
| [MapiNote](./mapinote/) | 表示一个 MAPI 便签（\"sticky note\"）项。 |
| [MapiObjectProperty](./mapiobjectproperty/) | 嵌入在附件中的对象，例如附加的 Outlook 消息或 OLE 文档。 |
| [MapiProperty](./mapiproperty/) | MAPI 属性：通过标签标识的值，包含属性 ID 和数据类型。 |
| [MapiPropertyCollection](./mapipropertycollection/) | 消息、附件或收件人的 MAPI 属性，按标签键入。 |
| [MapiPropertyContainer](./mapipropertycontainer/) | 由 MAPI 属性组成的对象（消息、附件和收件人）的基类。 |
| [MapiPropertyStream](./mapipropertystream/) | 消息、附件和收件人属性流的基类：保存其固定大小属性的存储。 |
| [MapiPropertyTag](./mapipropertytag/) | 表示 MAPI 属性标签的定义。 |
| [MapiRecipient](./mapirecipient/) | Outlook 消息或其他项目（如会议）的收件人。 |
| [MapiRecipientCollection](./mapirecipientcollection/) | Outlook 项目的收件人。 |
| [MapiRecipientPropertyStream](./mapirecipientpropertystream/) | 收件人的属性流。 |
| [MapiTask](./mapitask/) | 表示一个 MAPI 任务项。 |
| [MapiTaskCollection](./mapitaskcollection/) | [`MapiTask`](../aspose.email.mapi/mapitask/) 项的集合。 |
| [MapiTaskUsers](./mapitaskusers/) | 任务中涉及的人员：所有者、指派者、委托者以及其他用户。 |
| [OleDocumentFormat](./oledocumentformat/) | 嵌入在附件中的 OLE 文档的格式，由其类 GUID 标识。 |
| [PidLidPropertyDescriptor](./pidlidpropertydescriptor/) | 描述在属性集内由数值 ID（LID）标识的命名属性。 |
| [PidNamePropertyDescriptor](./pidnamepropertydescriptor/) | 描述在属性集内由字符串名称标识的命名属性。 |
| [PidTagPropertyDescriptor](./pidtagpropertydescriptor/) | 描述带标签的属性：具有固定 16 位 ID 和 16 位数据类型的属性。 |
| [PropertyDescriptor](./propertydescriptor/) | 属性描述符的基类：MAPI 属性的标识和数据类型。 |
| [ReferenceAttachmentOptions](./referenceattachmentoptions/) | 引用附件的选项：指向云存储（如 OneDrive）中文件的链接，而不是文件本身。 |
| [UserReaction](./userreaction/) | 用户对消息的反应：谁做出的反应、方式以及时间。 |
| [WebDavContactSaveOptions](./webdavcontactsaveoptions/) | 将联系人保存为 Exchange Server 的 WebDAV XML 格式的选项。 |
## 接口

| 接口 | 描述 |
| --- | --- |
| [IMapiMessageItem](./imapimessageitem/) | Outlook 项目的通用接口：邮件、约会、任务、联系人、笔记、日志条目和通讯组列表。 |
| [INamedPropertyTagProvider](./inamedpropertytagprovider/) | 提供已命名属性的属性标签，以便将已命名属性存储在属性集合中。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [BodyContentType](./bodycontenttype/) | 指定邮件正文的格式。 |
| [ContactSaveFormat](./contactsaveformat/) | 定义联系人可以保存的格式。 |
| [MapiCalendarBusyStatus](./mapicalendarbusystatus/) | 定义事件时间在日历中的显示方式。 |
| [MapiCalendarClientIntent](./mapicalendarclientintent/) | 定义用户对会议所采取的操作。可以组合这些值。 |
| [MapiCalendarDayOfWeek](./mapicalendardayofweek/) | 定义循环的星期几。可以组合这些值。 |
| [MapiCalendarOverrideFlags](./mapicalendaroverrideflags/) | 定义异常的哪些细节与循环系列不同。可以组合这些值。 |
| [MapiCalendarRecurrenceCalendarType](./mapicalendarrecurrencecalendartype/) | 定义循环计算所使用的日历系统。 |
| [MapiCalendarRecurrenceEndType](./mapicalendarrecurrenceendtype/) | 定义循环系列的结束方式。 |
| [MapiCalendarRecurrenceFrequency](./mapicalendarrecurrencefrequency/) | 定义循环系列的重复频率。 |
| [MapiCalendarRecurrencePatternType](./mapicalendarrecurrencepatterntype/) | 定义循环模式的类型。 |
| [MapiCalendarState](./mapicalendarstate/) | 定义日历项的状态。可以组合这些值。 |
| [MapiCalendarTimeZoneFlags](./mapicalendartimezoneflags/) | 定义时区规则的标志。可以组合这些值。 |
| [MapiContactGender](./mapicontactgender/) | 定义联系人的性别。 |
| [MapiContactPhotoImageFormat](./mapicontactphotoimageformat/) | 定义联系人照片的图像格式。 |
| [MapiDistributionListContactAddressType](./mapidistributionlistcontactaddresstype/) | 定义通讯组列表成员引用的联系人的哪个地址。 |
| [MapiDistributionListEntryIdType](./mapidistributionlistentryidtype/) | 定义通讯组列表成员的 EntryID 所指代的内容。 |
| [MapiItemType](./mapiitemtype/) | 定义 Outlook 项目的类型，该类型决定其被转换为的类 [`ToMapiMessageItem`](../aspose.email.mapi/mapimessage/tomapimessageitem/)。 |
| [MapiJournalDocumentStatus](./mapijournaldocumentstatus/) | 定义文档在日志活动期间发生的情况。可以组合这些值。 |
| [MapiJournalFlags](./mapijournalflags/) | 定义日志条目的标志。 |
| [MapiMessageFlags](./mapimessageflags/) | 定义消息的标志，例如已读、未发送或有附件。可以组合这些值。 |
| [MapiObjectType](./mapiobjecttype/) | 定义 MAPI 对象的类型。 |
| [MapiPropertyType](./mapipropertytype/) | 定义 MAPI 属性的数据类型：属性标签的低位 16 位。 |
| [MapiRecipientTrackStatus](./mapirecipienttrackstatus/) | 定义与会者对会议请求的响应。 |
| [MapiRecipientType](./mapirecipienttype/) | 定义消息收件人的类型（`PR_RECIPIENT_TYPE` 属性）。 |
| [MapiTaskAcceptanceState](./mapitaskacceptancestate/) | 定义受让人是否已接受任务。 |
| [MapiTaskFlags](./mapitaskflags/) | 定义任务的标志。可以组合这些值。 |
| [MapiTaskHistory](./mapitaskhistory/) | 定义对任务所做的最后更改。 |
| [MapiTaskMode](./mapitaskmode/) | 定义任务的分配状态。 |
| [MapiTaskOwnership](./mapitaskownership/) | 定义当前用户在任务中的角色。 |
| [MapiTaskPriority](./mapitaskpriority/) | 定义任务的优先级。 |
| [MapiTaskState](./mapitaskstate/) | 定义任务的分配状态。 |
| [MapiTaskStatus](./mapitaskstatus/) | 定义任务的进度状态。 |
| [NoteColor](./notecolor/) | 定义便笺的背景颜色。 |
| [NoteSaveFormat](./notesaveformat/) | 定义便笺可以保存的格式。 |
| [OutlookMessageFormat](./outlookmessageformat/) | 定义 Outlook 邮件的字符串格式。 |
| [PropertyDataType](./propertydatatype/) | 定义属性值的数据类型，依据 [MS-OXCDATA] 中的规定。 |
| [ReactionType](./reactiontype/) | 定义用户可以在消息上留下的回应。 |
| [TaskSaveFormat](./tasksaveformat/) | 定义任务的格式。 |


