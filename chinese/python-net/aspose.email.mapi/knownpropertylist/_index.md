---
title: "KnownPropertyList"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 80
url: /zh/python-net/aspose.email.mapi/knownpropertylist/
---

## KnownPropertyList class

只读的主属性列表为实现者提供了关于所有属性的单一信息来源 <br/>            这些属性由构成 Exchange Server 协议文档 (MS-OXPROPS) 的规范描述。<br/>            与 2014 年 7 月 31 日的 MS-OXPROPS 修订版 16.2 相吻合。

KnownPropertyList 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| values | 获取包含所有属性的 PropertyList。 |
| MILEAGE | 包含与项目关联的里程信息。<br/>            区域：General Message Properties<br/>            规范名称：PidLidMileage<br/>            别名：dispidMileage |
| OBJECT_URI | 包含对象 uri。 <br/>            此属性不会通过传输协议发送。<br/>            区域：User-defined Aspose specified properties<br/>            别名：ObjectUri |
| G_DATA_CONTACT_VERSION | 包含 GData 联系人版本 (ETag)。 <br/>            https://developers.google.com/contacts/v3/<br/>            https://developers.google.com/gdata/docs/2.0/reference?csw=1#ResourceVersioning<br/>            此属性不会通过传输协议发送。<br/>            区域：User-defined Aspose specified properties |
| G_DATA_PHOTO_VERSION | 包含 GData 照片版本 (ETag)。 <br/>            https://developers.google.com/contacts/v3/<br/>            https://developers.google.com/gdata/docs/2.0/reference?csw=1#ResourceVersioning<br/>            此属性不会通过传输协议发送。<br/>            区域：User-defined Aspose specified properties |
| ATTACHMENT_ORIGINAL_URL | 附件的原始 URL。 |
| ATTACHMENT_PROVIDER_ENDPOINT_URL | 附件提供者的 URL。 |
| ATTACHMENT_PROVIDER_TYPE | 附件提供者的类型。 |
| ATTACHMENT_PERMISSION_TYPE | 附件的权限。 |
| ATTACHMENT_THUMBNAIL_URL | 附件缩略图的 URL。 |
| ATTACHMENT_PREVIEW_URL | 附件预览的 URL。 |
| ATTACHMENT_ORIGINAL_PERMISSION_TYPE | 附件的原始权限。 |
| ATTACHMENT_IS_FOLDER | 指示附件是否指向文件夹的值。 |
| ADDRESS_BOOK_PROVIDER_ARRAY_TYPE | 指定联系人电子地址的状态，并表示一组位标志。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidAddressBookProviderArrayType<br/>            替代名称: dispidABPArrayType |
| ADDRESS_BOOK_PROVIDER_EMAIL_LIST | 指定在 Contact 对象上设置了哪些电子地址属性。<br/>            区域: 联系人属性<br/>            标准名称: PidLidAddressBookProviderEmailList<br/>            替代名称: dispidABPEmailList |
| ADDRESS_COUNTRY_CODE | 指定联系人的邮寄地址中的国家代码部分。<br/>            区域: 联系人属性<br/>            标准名称: PidLidAddressCountryCode<br/>            替代名称: dispidAddressCountryCode |
| AGING_DONT_AGE_ME | 指定是否自动归档该消息。<br/>            区域: 通用<br/>            标准名称: PidLidAgingDontAgeMe<br/>            替代名称: dispidAgingDontAgeMe |
| ALL_ATTENDEES_STRING | 指定除组织者之外的所有与会者列表，包括资源和不可发送的与会者。 <br/>            区域: 会议<br/>            标准名称: PidLidAllAttendeesString<br/>            替代名称: dispidAllAttendeesString |
| ALLOW_EXTERNAL_CHECK | 此属性设置为 TRUE。<br/>            区域: 会议<br/>            标准名称: PidLidAllowExternalCheck<br/>            替代名称: dispidAllowExternCheck |
| ANNIVERSARY_EVENT_ENTRY_ID | 指定表示联系人的周年纪念的 Appointment 对象的 EntryID。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidAnniversaryEventEntryId<br/>            替代名称: dispidAnniversaryEventEID |
| APPOINTMENT_AUXILIARY_FLAGS | 指定描述对象辅助状态的位字段。<br/>            区域: 会议<br/>            标准名称: PidLidAppointmentAuxiliaryFlags<br/>            替代名称: dispidApptAuxFlags |
| APPOINTMENT_COLOR | 指定在显示 Calendar 对象时使用的颜色。<br/>            区域: 日历<br/>            标准名称: PidLidAppointmentColor<br/>            替代名称: dispidApptColor |
| APPOINTMENT_COUNTER_PROPOSAL | 指示 Meeting Response 对象是否为反提案。<br/>            区域: 会议<br/>            标准名称: PidLidAppointmentCounterProposal<br/>            替代名称: dispidApptCounterProposal |
| APPOINTMENT_DURATION | 指定事件的时长（分钟）。<br/>            区域: 日历<br/>            标准名称: PidLidAppointmentDuration<br/>            替代名称: dispidApptDuration |
| APPOINTMENT_END_DATE | 指示约会结束的日期。<br/>            区域: 日历<br/>            标准名称: PidLidAppointmentEndDate<br/>            替代名称: dispidApptEndDate |
| APPOINTMENT_END_TIME | 指示约会结束的时间。<br/>            区域: 日历<br/>            标准名称: PidLidAppointmentEndTime<br/>            替代名称: dispidApptEndTime |
| APPOINTMENT_END_WHOLE | 指定事件的结束日期和时间。<br/>            区域： Calendar<br/>            规范名称： PidLidAppointmentEndWhole<br/>            别名： dispidApptEndWhole |
| APPOINTMENT_LAST_SEQUENCE | 向组织者指示已发送给任何与会者的最后序列号。<br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentLastSequence<br/>            别名： dispidApptLastSequence |
| APPOINTMENT_MESSAGE_CLASS | 指示从会议请求对象生成的会议对象的消息类。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentMessageClass<br/>            别名： dispidApptMessageClass |
| APPOINTMENT_NOT_ALLOW_PROPOSE | 指示是否不允许与会者为会议提出新的日期和/或时间。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentNotAllowPropose<br/>            别名： dispidApptNotAllowPropose |
| APPOINTMENT_PROPOSAL_NUMBER | 指定已发送反提案但尚未被组织者接受或拒绝的与会者数量。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentProposalNumber<br/>            别名： dispidApptProposalNum |
| APPOINTMENT_PROPOSED_DURATION | 指示针对反提案的 PidLidAppointmentDuration 属性（第 2.11 节）的建议值。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentProposedDuration<br/>            别名： dispidApptProposedDuration |
| APPOINTMENT_PROPOSED_END_WHOLE | 指定针对反提案的 PidLidAppointmentEndWhole 属性（第 2.14 节）的建议值。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentProposedEndWhole<br/>            别名： dispidApptProposedEndWhole |
| APPOINTMENT_PROPOSED_START_WHOLE | 指定针对反提案的 PidLidAppointmentStartWhole 属性（第 2.29 节）的建议值。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentProposedStartWhole<br/>            别名： dispidApptProposedStartWhole |
| APPOINTMENT_RECUR | 指定重复系列发生的日期和时间。<br/>            区域： Calendar<br/>            规范名称： PidLidAppointmentRecur<br/>            别名： dispidApptRecur |
| APPOINTMENT_REPLY_NAME | 指定最后回复会议请求或会议更新的用户。<br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentReplyName<br/>            别名： dispidApptReplyName, http://schemas.microsoft.com/mapi/apptreplyname |
| APPOINTMENT_REPLY_TIME | 指定与会者对收到的会议请求或会议更新对象作出响应的日期和时间。 <br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentReplyTime<br/>            别名： dispidApptReplyTime |
| APPOINTMENT_SEQUENCE | 指定会议对象的序列号。<br/>            区域： Meetings<br/>            规范名称： PidLidAppointmentSequence<br/>            别名： dispidApptSequence |
| APPOINTMENT_SEQUENCE_TIME | 指示 PidLidAppointmentSequence 属性（第 2.25 节）上次修改的日期和时间。 <br/>            区域：会议<br/>            规范名称：PidLidAppointmentSequenceTime<br/>            别名：dispidApptSeqTime |
| APPOINTMENT_START_DATE | 标识约会开始的日期。<br/>            区域：日历<br/>            规范名称：PidLidAppointmentStartDate<br/>            别名：dispidApptStartDate |
| APPOINTMENT_START_TIME | 标识约会开始的时间。<br/>            区域：日历<br/>            规范名称：PidLidAppointmentStartTime<br/>            别名：dispidApptStartTime |
| APPOINTMENT_START_WHOLE | 指定约会的开始日期和时间。<br/>            区域：日历<br/>            规范名称：PidLidAppointmentStartWhole<br/>            别名：dispidApptStartWhole |
| APPOINTMENT_STATE_FLAGS | 指定描述对象状态的位字段。<br/>            区域：会议<br/>            规范名称：PidLidAppointmentStateFlags<br/>            别名：dispidApptStateFlags |
| APPOINTMENT_SUB_TYPE | 指定事件是否为全天事件。<br/>            区域：日历<br/>            规范名称：PidLidAppointmentSubType<br/>            别名：dispidApptSubType |
| APPOINTMENT_TIME_ZONE_DEFINITION_END_DISPLAY | 指定时区信息，指示 PidLidAppointmentEndWhole 属性（第 2.14 节）的时区。 <br/>            区域：日历<br/>            规范名称：PidLidAppointmentTimeZoneDefinitionEndDisplay<br/>            别名：dispidApptTZDefEndDisplay |
| APPOINTMENT_TIME_ZONE_DEFINITION_RECUR | 指定时区信息，描述如何在循环系列中将会议日期和时间与 UTC 相互转换。 <br/>            区域：日历<br/>            规范名称：PidLidAppointmentTimeZoneDefinitionRecur<br/>            别名：dispidApptTZDefRecur |
| APPOINTMENT_TIME_ZONE_DEFINITION_START_DISPLAY | 指定时区信息，指示 PidLidAppointmentStartWhole 属性（第 2.29 节）的时区。 <br/>            区域：日历<br/>            规范名称：PidLidAppointmentTimeZoneDefinitionStartDisplay<br/>            别名：dispidApptTZDefStartDisplay |
| APPOINTMENT_UNSENDABLE_RECIPIENTS | 包含不可发送的与会者列表。<br/>            区域：会议<br/>            规范名称：PidLidAppointmentUnsendableRecipients<br/>            别名：dispidApptUnsendableRecips |
| APPOINTMENT_UPDATE_TIME | 指示约会上次更新的时间。<br/>            区域：会议<br/>            规范名称：PidLidAppointmentUpdateTime<br/>            别名：dispidApptUpdateTime |
| ATTENDEE_CRITICAL_CHANGE | 指定会议相关对象发送的日期和时间。<br/>            区域：会议<br/>            规范名称：PidLidAttendeeCriticalChange<br/>            别名：LID_ATTENDEE_CRITICAL_CHANGE |
| AUTO_FILL_LOCATION | 指示 PidLidLocation 属性（第 2.159 节）的值是否设置为 PidTagDisplayName 属性（第 2.667 节）。 <br/>            区域：会议<br/>            规范名称：PidLidAutoFillLocation<br/>            别名：dispidAutoFillLocation |
| AUTO_LOG | 指定应用程序是否为与此 Contact 对象关联的每个操作创建 Journal 对象。 <br/>            Area: Contact Properties<br/>            Canonical name: PidLidAutoLog<br/>            Alternate names: dispidAutoLog |
| AUTO_PROCESS_STATE | 指定在电子邮件消息的自动处理过程中使用的选项。<br/>            Area: General Message Properties<br/>            Canonical name: PidLidAutoProcessState<br/>            Alternate names: dispidSniffState |
| AUTO_START_CHECK | 指定在执行会议开始提醒时是否自动启动会议应用程序。 <br/>            Area: Conferencing<br/>            Canonical name: PidLidAutoStartCheck<br/>            Alternate names: dispidAutoStartCheck |
| BILLING | 指定联系人的计费信息。<br/>            Area: General Message Properties<br/>            Canonical name: PidLidBilling<br/>            Alternate names: dispidBilling |
| BIRTHDAY_EVENT_ENTRY_ID | 指定表示联系人物生日的可选 Appointment 对象的 EntryID。 <br/>            Area: Contact Properties<br/>            Canonical name: PidLidBirthdayEventEntryId<br/>            Alternate names: dispidBirthdayEventEID |
| BIRTHDAY_LOCAL | 指定联系人的生日。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidBirthdayLocal<br/>            Alternate names: dispidApptBirthdayLocal |
| BUSINESS_CARD_CARD_PICTURE | 包含用于名片的图像。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidBusinessCardCardPicture<br/>            Alternate names: dispidBCCardPicture |
| BUSINESS_CARD_DISPLAY_DEFINITION | 包含将联系人显示为名片的用户自定义细节。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidBusinessCardDisplayDefinition<br/>            Alternate names: dispidBCDisplayDefinition |
| BUSY_STATUS | 指定用户对对象描述的事件的可用性。<br/>            Area: Calendar<br/>            Canonical name: PidLidBusyStatus<br/>            Alternate names: dispidBusyStatus |
| CALENDAR_TYPE | 包含来自 PidLidAppointmentRecur 属性（第 2.22 节）的 CalendarType 字段的值。 <br/>            Area: Meetings<br/>            Canonical name: PidLidCalendarType<br/>            Alternate names: LID_CALENDAR_TYPE |
| CATEGORIES | 包含分配给此 Message 对象的文本标签数组。<br/>            Area: Common<br/>            Canonical name: PidLidCategories<br/>            Alternate names: dispidCategories |
| CC_ATTENDEES_STRING | 包含所有可发送的与会者（也是可选与会者）的列表。<br/>            Area: Meetings<br/>            Canonical name: PidLidCcAttendeesString<br/>            Alternate names: dispidCCAttendeesString |
| CHANGE_HIGHLIGHT | 指定一个位字段，用于指示 Meeting 对象的更改方式。<br/>            Area: Meetings<br/>            Canonical name: PidLidChangeHighlight<br/>            Alternate names: dispidChangeHighlight |
| CLASSIFICATION | 包含已分配给关联的 Message 对象的分类类别列表。 <br/>            区域：General Message Properties<br/>            规范名称：PidLidClassification<br/>            备用名称：dispidClassification |
| CLASSIFICATION_DESCRIPTION | 包含对 PidLidClassification 属性（第 2.53 节）中包含的每个分类类别的可读摘要。 <br/>            区域：General Message Properties<br/>            规范名称：PidLidClassificationDescription<br/>            备用名称：dispidClassDesc |
| CLASSIFICATION_GUID | 包含标识 Message 对象使用的电子邮件分类类别列表的 GUID。 <br/>            区域：General Message Properties<br/>            规范名称：PidLidClassificationGuid<br/>            备用名称：dispidClassGuid |
| CLASSIFICATION_KEEP | 指示该消息是否使用任何分类类别。<br/>            区域：General Message Properties<br/>            规范名称：PidLidClassificationKeep<br/>            备用名称：dispidClassKeep |
| CLASSIFIED | 指示此消息的内容是否被视为机密信息。<br/>            区域：General Message Properties<br/>            规范名称：PidLidClassified<br/>            备用名称：dispidClassified |
| CLEAN_GLOBAL_OBJECT_ID | 包含对象全为零时的 PidLidGlobalObjectId 属性（第 2.142 节）的值。 <br/>            区域：Meetings<br/>            规范名称：PidLidCleanGlobalObjectId<br/>            备用名称：dispidCleanGlobalObjId |
| CLIENT_INTENT | 指示用户在此 Meeting 对象上采取了哪些操作。<br/>            区域：Calendar<br/>            规范名称：PidLidClientIntent<br/>            备用名称：dispidClientIntent |
| CLIP_END | 指定事件的结束日期和时间（UTC）。<br/>            区域：Calendar<br/>            规范名称：PidLidClipEnd<br/>            备用名称：dispidClipEnd |
| CLIP_START | 指定事件的开始日期和时间（UTC）。<br/>            区域：Calendar<br/>            规范名称：PidLidClipStart<br/>            备用名称：dispidClipStart |
| COLLABORATE_DOC | 指定用户加入会议时要启动的文档。<br/>            区域：Conferencing<br/>            规范名称：PidLidCollaborateDoc<br/>            备用名称：dispidCollaborateDoc |
| COMMON_END | 指示 Message 对象的结束时间。<br/>            区域：General Message Properties<br/>            规范名称：PidLidCommonEnd<br/>            备用名称：dispidCommonEnd |
| COMMON_START | 指示 Message 对象的开始时间。<br/>            区域：General Message Properties<br/>            规范名称：PidLidCommonStart<br/>            备用名称：dispidCommonStart |
| COMPANIES | 包含公司名称列表，每个名称都与在 PidLidContacts 属性中指定的联系人关联（[MS-OXCMSG] 第 2.2.1.57.2 节）。 <br/>            区域: General Message Properties<br/>            规范名称: PidLidCompanies<br/>            别名: dispidCompanies, http://schemas.microsoft.com/exchange/companies |
| CONFERENCING_CHECK | 区域: Conferencing<br/>            规范名称: PidLidConferencingCheck<br/>            别名: dispidConfCheck |
| CONFERENCING_TYPE | 指定会议的类型。<br/>            区域: Conferencing<br/>            规范名称: PidLidConferencingType<br/>            别名: dispidConfType |
| CONTACT_CHARACTER_SET | 指定用于 Contact 对象的字符集。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactCharacterSet<br/>            别名: dispidContactCharSet |
| CONTACT_ITEM_DATA | 指定应用程序用户界面中用于帮助显示联系信息的可见字段。 <br/>            区域: Contact Properties<br/>            规范名称: PidLidContactItemData<br/>            别名: dispidContactItemData |
| CONTACT_LINKED_GLOBAL_ADDRESS_LIST_ENTRY_ID | 指定重复联系人链接的 GAL 联系人的 EntryID。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkedGlobalAddressListEntryId<br/>            别名: dispidContactLinkedGALEntryID |
| CONTACT_LINK_ENTRY | 包含 PidLidContacts 属性的元素（第 2.77 节）。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkEntry<br/>            别名: dispidContactLinkEntry |
| CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_ID | 指定重复联系人链接的 GAL 联系人的 GUID。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkGlobalAddressListLinkId<br/>            别名: dispidContactLinkGALLinkID |
| CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_STATE | 指定 GAL 联系人与重复联系人之间链接的状态。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkGlobalAddressListLinkState<br/>            别名: dispidContactLinkGALLinkState |
| CONTACT_LINK_LINK_REJECT_HISTORY | 包含先前因与重复联系人链接而被拒绝的 GAL 联系人列表。 <br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkLinkRejectHistory<br/>            别名: dispidContactLinkLinkRejectHistory |
| CONTACT_LINK_NAME | 区域: Contact Properties<br/>            规范名称: PidLidContactLinkName<br/>            别名: dispidContactLinkName |
| CONTACT_LINK_SEARCH_KEY | 包含由 Message 对象链接的 Contact 对象的 SearchKey 列表。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkSearchKey<br/>            别名: dispidContactLinkSearchKey |
| CONTACT_LINK_SMTP_ADDRESS_CACHE | 包含联系人使用的 SMTP 地址列表。<br/>            区域: Contact Properties<br/>            规范名称: PidLidContactLinkSMTPAddressCache<br/>            别名: dispidContactLinkSMTPAddressCache |
| CONTACTS | 包含每个在 PidLidContactLinkEntry 属性值中引用的地址簿 EntryID 的 PidTagDisplayName 属性（第 2.667 节）。 <br/>            区域: 常规消息属性<br/>            标准名称: PidLidContacts<br/>            替代名称: dispidContacts |
| CONTACT_USER_FIELD1 | 包含用于向 Contact 对象的名片表示添加自定义文本的文字。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidContactUserField1<br/>            替代名称: dispidContactUserField1 |
| CONTACT_USER_FIELD2 | 包含用于向 Contact 对象的名片表示添加自定义文本的文字。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidContactUserField2<br/>            替代名称: dispidContactUserField2 |
| CONTACT_USER_FIELD3 | 包含用于向 Contact 对象的名片表示添加自定义文本的文字。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidContactUserField3<br/>            替代名称: dispidContactUserField3 |
| CONTACT_USER_FIELD4 | 包含用于向 Contact 对象的名片表示添加自定义文本的文字。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidContactUserField4<br/>            替代名称: dispidContactUserField4 |
| CONVERSATION_ACTION_LAST_APPLIED_TIME | 包含以 UTC 为单位的时间，指 Email 对象在会话中最后一次被接收的时间，或用户最后一次修改会话操作的时间，以较晚者为准。 <br/>            区域: 会话操作<br/>            标准名称: PidLidConversationActionLastAppliedTime<br/>            替代名称: dispidConvActionLastAppliedTime |
| CONVERSATION_ACTION_MAX_DELIVERY_TIME | 包含 PidTagMessageDeliveryTime 属性的最大值（客户端会话操作部分）。 <br/>            区域: 会话操作<br/>            标准名称: PidLidConversationActionMaxDeliveryTime<br/>            替代名称: dispidConvActionMaxDeliveryTime |
| CONVERSATION_ACTION_MOVE_FOLDER_EID | 包含目标文件夹的 EntryID。<br/>            区域: 会话操作<br/>            标准名称: PidLidConversationActionMoveFolderEid<br/>            替代名称: dispidConvActionMoveFolderEid |
| CONVERSATION_ACTION_MOVE_STORE_EID | 包含移动到不同消息存储中的文件夹的 EntryID。<br/>            区域: 会话操作<br/>            标准名称: PidLidConversationActionMoveStoreEid<br/>            替代名称: dispidConvActionMoveStoreEid |
| CONVERSATION_ACTION_VERSION | 包含会话操作 FAI 消息的版本。<br/>            区域: 会话操作<br/>            标准名称: PidLidConversationActionVersion<br/>            替代名称: dispidConvActionVersion |
| CONVERSATION_PROCESSED | 指定用于会话操作处理的顺序号。<br/>            区域: 会话操作<br/>            标准名称: PidLidConversationProcessed<br/>            替代名称: dispidConvExLegacyProcessedRand |
| 当前版本 | 指定发送该消息的客户端应用程序的构建号。<br/>            区域: 常规消息属性<br/>            标准名称: PidLidCurrentVersion<br/>            替代名称: dispidCurrentVersion |
| CURRENT_VERSION_NAME | 指定发送该消息的客户端应用程序的名称。<br/>            区域: 常规消息属性<br/>            标准名称: PidLidCurrentVersionName<br/>            替代名称: dispidCurrentVersionName |
| DAY_INTERVAL | 标识重复模式的天间隔。<br/>            区域：Meetings<br/>            规范名称：PidLidDayInterval<br/>            备用名称：LID_DAY_INTERVAL |
| DAY_OF_MONTH | 标识约会或会议的月份中的天数。<br/>            区域：Calendar<br/>            规范名称：PidLidDayOfMonth<br/>            备用名称： |
| DELEGATE_MAIL | 指示委派者是否已响应会议请求。<br/>            区域：Meetings<br/>            规范名称：PidLidDelegateMail<br/>            备用名称：LID_DELEGATE_MAIL |
| DEPARTMENT | 服务器会忽略此属性，客户端会将其设为空字符串。<br/>            区域：Contact Properties<br/>            规范名称：PidLidDepartment<br/>            备用名称：dispidDepartment |
| DIRECTORY | 指定要使用的目录服务器。<br/>            区域：Conferencing<br/>            规范名称：PidLidDirectory<br/>            备用名称：dispidDirectory |
| DISTRIBUTION_LIST_CHECKSUM | 指定 32 位循环冗余校验（CRC）多项式校验和，作为属性（第 2.96 节）。<br/>            区域：Contact Properties<br/>            规范名称：PidLidDistributionListChecksum<br/>            备用名称：dispidDLChecksum |
| DISTRIBUTION_LIST_MEMBERS | 指定个人分发列表成员对应对象的 EntryID 列表。<br/>            区域：Contact Properties<br/>            规范名称：PidLidDistributionListMembers<br/>            备用名称：dispidDLMembers |
| DISTRIBUTION_LIST_NAME | 指定个人分发列表的名称。<br/>            区域：Contact Properties<br/>            规范名称：PidLidDistributionListName<br/>            备用名称：dispidDLName |
| DISTRIBUTION_LIST_ONE_OFF_MEMBERS | 指定个人分发列表成员对应的一次性 EntryID 列表。<br/>            区域：Contact Properties<br/>            规范名称：PidLidDistributionListOneOffMembers<br/>            备用名称：dispidDLOneOffMembers |
| DISTRIBUTION_LIST_STREAM | 指定个人分发列表成员对应的 EntryID 与一次性 EntryID 列表。<br/>            区域：Contact Properties<br/>            规范名称：PidLidDistributionListStream<br/>            备用名称：dispidDLStream |
| EMAIL_1_ADDRESS_TYPE | 指定电子地址的地址类型。<br/>            区域：Contact Properties<br/>            规范名称：PidLidEmail1AddressType<br/>            备用名称：dispidEmail1AddrType |
| EMAIL_1_DISPLAY_NAME | 指定电子邮件地址的用户可读显示名称。<br/>            区域：Contact Properties<br/>            规范名称：PidLidEmail1DisplayName<br/>            备用名称：dispidEmail1DisplayName |
| EMAIL_1_EMAIL_ADDRESS | 指定联系人的电子邮件地址。<br/>            区域：Contact Properties<br/>            规范名称：PidLidEmail1EmailAddress<br/>            备用名称：dispidEmail1EmailAddress |
| EMAIL_1_ORIGINAL_DISPLAY_NAME | 指定对应于联系人对象的电子邮件地址的 SMTP 邮件地址。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail1OriginalDisplayName<br/>            替代名称: dispidEmail1OriginalDisplayName, Email1OriginalDisplayName, EXSCHEMA_MAPI_EMAIL1ORIGINALDISPLAYNAME |
| EMAIL_1_ORIGINAL_ENTRY_ID | 指定对应于此电子地址的对象的 EntryID。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail1OriginalEntryId<br/>            替代名称: dispidEmail1OriginalEntryID |
| EMAIL_2_ADDRESS_TYPE | 指定电子地址的地址类型。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail2AddressType<br/>            替代名称: dispidEmail2AddrType |
| EMAIL_2_DISPLAY_NAME | 指定电子邮件地址的用户可读显示名称。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail2DisplayName<br/>            替代名称: dispidEmail2DisplayName |
| EMAIL_2_EMAIL_ADDRESS | 指定联系人的电子邮件地址。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail2EmailAddress<br/>            替代名称: dispidEmail2EmailAddress |
| EMAIL_2_ORIGINAL_DISPLAY_NAME | 指定对应于联系人对象的电子邮件地址的 SMTP 邮件地址。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail2OriginalDisplayName<br/>            替代名称: dispidEmail2OriginalDisplayName |
| EMAIL_2_ORIGINAL_ENTRY_ID | 指定对应于此电子地址的对象的 EntryID。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail2OriginalEntryId<br/>            替代名称: dispidEmail2OriginalEntryID |
| EMAIL_3_ADDRESS_TYPE | 指定电子地址的地址类型。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail3AddressType<br/>            替代名称: dispidEmail3AddrType |
| EMAIL_3_DISPLAY_NAME | 指定电子邮件地址的用户可读显示名称。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail3DisplayName<br/>            替代名称: dispidEmail3DisplayName |
| EMAIL_3_EMAIL_ADDRESS | 指定联系人的电子邮件地址。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail3EmailAddress<br/>            替代名称: dispidEmail3EmailAddress |
| EMAIL_3_ORIGINAL_DISPLAY_NAME | 指定对应于联系人对象的电子邮件地址的 SMTP 邮件地址。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail3OriginalDisplayName<br/>            替代名称: dispidEmail3OriginalDisplayName |
| EMAIL_3_ORIGINAL_ENTRY_ID | 指定对应于此电子地址的对象的 EntryID。<br/>            区域: 联系人属性<br/>            标准名称: PidLidEmail3OriginalEntryId<br/>            替代名称: dispidEmail3OriginalEntryID |
| END_RECURRENCE_DATE | 标识重复范围的结束日期。<br/>            区域: 会议<br/>            标准名称: PidLidEndRecurrenceDate<br/>            替代名称: LID_END_RECUR_DATE |
| END_RECURRENCE_TIME | 标识重复范围的结束时间。<br/>            区域: 会议<br/>            标准名称: PidLidEndRecurrenceTime<br/>            替代名称: LID_END_RECUR_TIME |
| EXCEPTION_REPLACE_TIME | 指定在 UTC 中的日期和时间，用于在重复模式中被异常替换的时间点。<br/>            区域: 日历<br/>            标准名称: PidLidExceptionReplaceTime<br/>            替代名称: dispidExceptionReplaceTime |
| FAX_1_ADDRESS_TYPE | 包含字符串值 "FAX"。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax1AddressType<br/>            替代名称: dispidFax1AddrType |
| FAX_1_EMAIL_ADDRESS | 包含一个用户可读的显示名称，后跟 "@" 符号，再后跟传真号码。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax1EmailAddress<br/>            替代名称: dispidFax1EmailAddress |
| FAX_1_ORIGINAL_DISPLAY_NAME | 包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax1OriginalDisplayName<br/>            替代名称: dispidFax1OriginalDisplayName |
| FAX_1_ORIGINAL_ENTRY_ID | 指定一个一次性 EntryID，对应此传真地址。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax1OriginalEntryId<br/>            替代名称: dispidFax1OriginalEntryID |
| FAX_2_ADDRESS_TYPE | 包含字符串值 "FAX"。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax2AddressType<br/>            替代名称: dispidFax2AddrType |
| FAX_2_EMAIL_ADDRESS | 包含一个用户可读的显示名称，后跟 "@" 符号，再后跟传真号码。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax2EmailAddress<br/>            替代名称: dispidFax2EmailAddress |
| FAX_2_ORIGINAL_DISPLAY_NAME | 包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax2OriginalDisplayName<br/>            替代名称: dispidFax2OriginalDisplayName |
| FAX_2_ORIGINAL_ENTRY_ID | 指定一个一次性 EntryID，对应此传真地址。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax2OriginalEntryId<br/>            替代名称: dispidFax2OriginalEntryID |
| FAX_3_ADDRESS_TYPE | 包含字符串值 "FAX"。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax3AddressType<br/>            替代名称: dispidFax3AddrType |
| FAX_3_EMAIL_ADDRESS | 包含一个用户可读的显示名称，后跟 "@" 符号，再后跟传真号码。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax3EmailAddress<br/>            替代名称: dispidFax3EmailAddress |
| FAX_3_ORIGINAL_DISPLAY_NAME | 包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax3OriginalDisplayName<br/>            替代名称: dispidFax3OriginalDisplayName |
| FAX_3_ORIGINAL_ENTRY_ID | 指定与此传真地址对应的一次性 EntryID。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFax3OriginalEntryId<br/>            替代名称: dispidFax3OriginalEntryID |
| F_EXCEPTIONAL_ATTENDEES | 指示该对象是具有一个或多个例外的循环日历对象，其结构如 [MS-OXCDATA] 第 2.8.3 节所述。 <br/>            区域: 会议<br/>            标准名称: PidLidFExceptionalAttendees<br/>            替代名称: dispidFExceptionalAttendees |
| F_EXCEPTIONAL_BODY | 指示异常嵌入消息对象的正文与循环日历对象的正文不同。 <br/>            区域: 会议<br/>            标准名称: PidLidFExceptionalBody<br/>            替代名称: dispidFExceptionalBody |
| FILE_UNDER | 指定在显示联系人列表时用于归档联系人的名称。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFileUnder<br/>            替代名称: dispidFileUnder |
| FILE_UNDER_ID | 指定当其他联系人名称属性更改时，如何生成和重新计算 PidLidFileUnder 属性（第 2.132 节）的值。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidFileUnderId<br/>            替代名称: dispidFileUnderId |
| FILE_UNDER_LIST | 指定 PidLidFileUnderId 属性（第 2.133 节）的可能取值列表。<br/>            区域: 联系人属性<br/>            标准名称: PidLidFileUnderList<br/>            替代名称: dispidFileUnderList |
| F_INVITED | 指示是否已发送此 Meeting 对象所代表的会议的邀请。 <br/>            区域: 会议<br/>            标准名称: PidLidFInvited<br/>            替代名称: dispidFInvited |
| FLAG_REQUEST | 包含用户可指定的文本，用于与标记关联。<br/>            区域: 标记<br/>            标准名称: PidLidFlagRequest<br/>            替代名称: dispidRequest |
| FLAG_STRING | 包含一个索引，用于标识预定义文本字符串集合中的一个，以与标记关联。 <br/>            区域: 任务<br/>            标准名称: PidLidFlagString<br/>            替代名称: dispidFlagStringEnum |
| FORWARD_INSTANCE | 指示 Meeting Request 对象是否表示组织者发送的循环邀请的例外。 <br/>            区域: 会议<br/>            标准名称: PidLidForwardInstance<br/>            替代名称: dispidFwrdInstance |
| FORWARD_NOTIFICATION_RECIPIENTS | 包含一组 RecipientRow 结构，如 [MS-OXCDATA] 第 2.8.3 节所述，指示会议转发的收件人。 <br/>            区域: 会议<br/>            标准名称: PidLidForwardNotificationRecipients<br/>            替代名称: dispidForwardNotificationRecipients |
| F_OTHERS_APPOINTMENT | 指示打开会议的日历文件夹是否属于其他用户的日历。 <br/>            区域: 会议<br/>            标准名称: PidLidFOthersAppointment<br/>            替代名称: dispidFOthersAppt, http://schemas.microsoft.com/mapi/fothersappt |
| FREE_BUSY_LOCATION | 指定客户端可以检索联系人空闲/忙碌状态信息的 URL 路径。 <br/>            区域: 联系人属性<br/>            标准名称: PidLidFreeBusyLocation<br/>            替代名称: dispidFreeBusyLocation |
| GLOBAL_OBJECT_ID | 包含一个对象的 ID，该对象表示对重复系列的例外。<br/>            区域: 会议<br/>            标准名称: PidLidGlobalObjectId<br/>            替代名称: LID_GLOBAL_OBJID |
| HAS_PICTURE | 指定附件是否包含图片。<br/>            区域: 联系人属性<br/>            标准名称: PidLidHasPicture<br/>            替代名称: dispidHasPicture |
| HOME_ADDRESS | 指定联系人的家庭地址的完整地址。<br/>            区域: 联系人属性<br/>            标准名称: PidLidHomeAddress<br/>            替代名称: dispidHomeAddress |
| HOME_ADDRESS_COUNTRY_CODE | 指定联系人的家庭地址的国家代码部分。<br/>            区域: 联系人属性<br/>            标准名称: PidLidHomeAddressCountryCode<br/>            替代名称: dispidHomeAddressCountryCode |
| HTML | 指定联系人的商务网页 URL。<br/>            区域: 联系人属性<br/>            标准名称: PidLidHtml<br/>            替代名称: dispidHTML |
| I_CALENDAR_DAY_OF_WEEK_MASK | 标识约会或会议的星期几。<br/>            区域: 日历<br/>            标准名称: PidLidICalendarDayOfWeekMask<br/>            替代名称: http://schemas.microsoft.com/mapi/dayofweekmask |
| INBOUND_I_CAL_STREAM | 包含原始 MIME 消息中 iCalendar MIME 部分的内容。<br/>            区域: 日历<br/>            标准名称: PidLidInboundICalStream<br/>            替代名称: InboundICalStream, dispidInboundICalStream |
| INFO_PATH_FORM_NAME | 包含与此消息关联的表单名称。<br/>            区域: 通用<br/>            标准名称: PidLidInfoPathFormName<br/>            替代名称: |
| INSTANT_MESSAGING_ADDRESS | 指定联系人的即时通讯地址。<br/>            区域: 联系人属性<br/>            标准名称: PidLidInstantMessagingAddress<br/>            替代名称: dispidInstMsg |
| INTENDED_BUSY_STATUS | 包含在已发送的会议对象上 PidLidBusyStatus 属性（第 2.47 节）的值。<br/>            区域: 会议<br/>            标准名称: PidLidIntendedBusyStatus<br/>            替代名称: dispidIntendedBusyStatus |
| INTERNET_ACCOUNT_NAME | 指定用户可见的电子邮件账户名称，通过该账户发送电子邮件。<br/>            区域: 常规消息属性<br/>            标准名称: PidLidInternetAccountName<br/>            替代名称: dispidInetAcctName |
| INTERNET_ACCOUNT_STAMP | 指定用于发送电子邮件的电子邮件账户 ID。<br/>            区域: 常规邮件属性<br/>            标准名称: PidLidInternetAccountStamp<br/>            替代名称: dispidInetAcctStamp |
| IS_CONTACT_LINKED | 指定联系人是否链接到其他联系人。<br/>            区域: 联系人属性<br/>            标准名称: PidLidIsContactLinked<br/>            替代名称: dispidIsContactLinked |
| IS_EXCEPTION | 指示对象是否表示例外（包括孤立实例）。<br/>            区域: 会议<br/>            标准名称: PidLidIsException<br/>            替代名称: LID_IS_EXCEPTION |
| IS_RECURRING | 指定对象是否与循环系列关联。<br/>            区域: 会议<br/>            标准名称: PidLidIsRecurring<br/>            替代名称: LID_IS_RECURRING |
| IS_SILENT | 指示用户是否未在会议响应对象的正文中包含任何文本。 <br/>            区域: 会议<br/>            标准名称: PidLidIsSilent<br/>            替代名称: LID_IS_SILENT |
| LINKED_TASK_ITEMS | 指示用户是否未在会议响应对象的正文中包含任何文本。 <br/>            区域: 任务<br/>            标准名称: PidLidLinkedTaskItems<br/>            替代名称: dispidLinkedTaskItems |
| LOCATION | 指定事件的位置。<br/>            区域: 日历<br/>            标准名称: PidLidLocation<br/>            替代名称: dispidLocation |
| LOG_DOCUMENT_POSTED | 指示在日志记录期间文档是通过电子邮件发送还是发布到服务器文件夹。 <br/>            区域: 日志<br/>            标准名称: PidLidLogDocumentPosted<br/>            替代名称: dispidLogDocPosted |
| LOG_DOCUMENT_PRINTED | 指示文档是否在日志记录期间被打印。<br/>            区域: 日志<br/>            标准名称: PidLidLogDocumentPrinted<br/>            替代名称: dispidLogDocPrinted |
| LOG_DOCUMENT_ROUTED | 指示文档是否在日志记录期间被发送到路由收件人。<br/>            区域: 日志<br/>            标准名称: PidLidLogDocumentRouted<br/>            替代名称: dispidLogDocRouted |
| LOG_DOCUMENT_SAVED | 指示文档是否在日志记录期间被保存。<br/>            区域: 日志<br/>            标准名称: PidLidLogDocumentSaved<br/>            替代名称: dispidLogDocSaved |
| LOG_DURATION | 包含活动的持续时间（以分钟为单位）。<br/>            区域: 日志<br/>            标准名称: PidLidLogDuration<br/>            替代名称: dispidLogDuration |
| LOG_END | 包含活动结束的时间（UTC）。<br/>            区域: 日志<br/>            标准名称: PidLidLogEnd<br/>            替代名称: dispidLogEnd |
| LOG_FLAGS | 包含关于 Journal 对象的元数据。<br/>            Area: Journal<br/>            Canonical name: PidLidLogFlags<br/>            Alternate names: dispidLogFlags |
| LOG_START | 包含活动开始时的时间（UTC）。<br/>            Area: Journal<br/>            Canonical name: PidLidLogStart<br/>            Alternate names: dispidLogStart |
| LOG_TYPE | 简要描述正在记录的日志活动。<br/>            Area: Journal<br/>            Canonical name: PidLidLogType<br/>            Alternate names: dispidLogType |
| LOG_TYPE_DESC | 包含对正在记录的日志活动的扩展描述。<br/>            Area: Journal<br/>            Canonical name: PidLidLogTypeDesc<br/>            Alternate names: dispidLogTypeDesc |
| MEETING_TYPE | 指示会议请求对象或会议更新对象的类型。<br/>            Area: Meetings<br/>            Canonical name: PidLidMeetingType<br/>            Alternate names: dispidMeetingType |
| MEETING_WORKSPACE_URL | 指定与 Calendar 对象关联的会议工作区的 URL。<br/>            Area: Meetings<br/>            Canonical name: PidLidMeetingWorkspaceUrl<br/>            Alternate names: dispidMWSURL |
| MONTH_INTERVAL | 指示约会或会议的月间隔。<br/>            Area: Meetings<br/>            Canonical name: PidLidMonthInterval<br/>            Alternate names: LID_MONTH_INTERVAL |
| MONTH_OF_YEAR | 指示约会或会议发生的月份。<br/>            Area: Calendar<br/>            Canonical name: PidLidMonthOfYear<br/>            Alternate names: |
| MONTH_OF_YEAR_MASK | 指示约会或会议发生的计算月份。<br/>            Area: Meetings<br/>            Canonical name: PidLidMonthOfYearMask<br/>            Alternate names: LID_MOY_MASK |
| NET_SHOW_URL | 指定用户加入会议时要启动的 URL。<br/>            Area: Conferencing<br/>            Canonical name: PidLidNetShowUrl<br/>            Alternate names: dispidNetShowURL |
| NO_END_DATE_FLAG | 指示重复模式是否具有结束日期。<br/>            Area: Calendar<br/>            Canonical name: PidLidNoEndDateFlag<br/>            Alternate names: http://schemas.microsoft.com/mapi/fnoenddate |
| NON_SENDABLE_BCC | 包含所有不可发送且也是资源的与会者列表。<br/>            Area: Meetings<br/>            Canonical name: PidLidNonSendableBcc<br/>            Alternate names: dispidNonSendableBCC |
| NON_SENDABLE_CC | 包含所有不可发送且也是可选与会者的列表。<br/>            Area: Meetings<br/>            Canonical name: PidLidNonSendableCc<br/>            Alternate names: dispidNonSendableCC |
| NON_SENDABLE_TO | 包含所有不可发送且也是必需与会者的列表。<br/>            区域: 会议<br/>            规范名称: PidLidNonSendableTo<br/>            备用名称: dispidNonSendableTo |
| NON_SEND_BCC_TRACK_STATUS | 包含来自响应表的值。<br/>            区域: 常规消息属性<br/>            规范名称: PidLidNonSendBccTrackStatus<br/>            备用名称: dispidNonSendBccTrackStatus |
| NON_SEND_CC_TRACK_STATUS | 包含来自响应表的值。<br/>            区域: 常规消息属性<br/>            规范名称: PidLidNonSendCcTrackStatus<br/>            备用名称: dispidNonSendCcTrackStatus |
| NON_SEND_TO_TRACK_STATUS | 包含来自响应表的值。<br/>            区域: 常规消息属性<br/>            规范名称: PidLidNonSendToTrackStatus<br/>            备用名称: dispidNonSendToTrackStatus |
| NOTE_COLOR | 指定 Note 对象的建议背景颜色。<br/>            区域: 便签<br/>            规范名称: PidLidNoteColor<br/>            备用名称: dispidNoteColor |
| NOTE_HEIGHT | 指定可见消息窗口的高度（像素）。<br/>            区域: 便签<br/>            规范名称: PidLidNoteHeight<br/>            备用名称: dispidNoteHeight |
| NOTE_WIDTH | 指定可见消息窗口的宽度（像素）。<br/>            区域: 便签<br/>            规范名称: PidLidNoteWidth<br/>            备用名称: dispidNoteWidth |
| NOTE_X | 指定用户界面在屏幕左边缘显示 Note 对象的距离（像素）。<br/>            区域: 便签<br/>            规范名称: PidLidNoteX<br/>            备用名称: dispidNoteX |
| NOTE_Y | 指定用户界面在屏幕上边缘显示 Note 对象的距离（像素）。<br/>            区域: 便签<br/>            规范名称: PidLidNoteY<br/>            备用名称: dispidNoteY |
| OCCURRENCES | 指示循环约会或会议的出现次数。<br/>            区域: 日历<br/>            规范名称: PidLidOccurrences<br/>            备用名称: |
| OLD_LOCATION | 指示会议更新前 PidLidLocation 属性（第 2.159 节）的原始值。<br/>            区域: 会议<br/>            规范名称: PidLidOldLocation<br/>            备用名称: dispidOldLocation |
| OLD_RECURRENCE_TYPE | 指示约会或会议的重复模式。<br/>            区域: 会议<br/>            规范名称: PidLidOldRecurrenceType<br/>            备用名称: LID_RECUR_TYPE |
| OLD_WHEN_END_WHOLE | 指示会议更新前 PidLidAppointmentEndWhole 属性（第 2.14 节）的原始值。<br/>            区域: 会议<br/>            规范名称: PidLidOldWhenEndWhole<br/>            备用名称: dispidOldWhenEndWhole |
| OLD_WHEN_START_WHOLE | 指示在会议更新之前 PidLidAppointmentStartWhole 属性（第 2.29 节）的原始值。 <br/>            区域: 会议<br/>            规范名称: PidLidOldWhenStartWhole<br/>            别名: dispidOldWhenStartWhole |
| ONLINE_PASSWORD | 指定在 PidLidConferencingType 属性（第 2.66 节）值为 0x00000002 的会议的密码。 <br/>            区域: 会议<br/>            规范名称: PidLidOnlinePassword<br/>            别名: dispidOnlinePassword |
| OPTIONAL_ATTENDEES | 指定可选与会者。<br/>            区域: 会议<br/>            规范名称: PidLidOptionalAttendees<br/>            别名: LID_OPTIONAL_ATTENDEES |
| ORGANIZER_ALIAS | 指定组织者的电子邮件地址。<br/>            区域: 会议<br/>            规范名称: PidLidOrganizerAlias<br/>            别名: dispidOrgAlias |
| ORIGINAL_STORE_ENTRY_ID | 指定委托人的消息存储的 EntryID。<br/>            区域: 会议<br/>            规范名称: PidLidOriginalStoreEntryId<br/>            别名: dispidOrigStoreEid, http://schemas.microsoft.com/mapi/origstoreeid |
| OTHER_ADDRESS | 指定联系人的其他地址的完整地址。<br/>            区域: 联系人属性<br/>            规范名称: PidLidOtherAddress<br/>            别名: dispidOtherAddress |
| OTHER_ADDRESS_COUNTRY_CODE | 指定联系人的其他地址的国家代码部分。<br/>            区域: 联系人属性<br/>            规范名称: PidLidOtherAddressCountryCode<br/>            别名: dispidOtherAddressCountryCode |
| OWNER_CRITICAL_CHANGE | 指定组织者发送会议请求对象的日期和时间。 <br/>            区域: 会议<br/>            规范名称: PidLidOwnerCriticalChange<br/>            别名: LID_OWNER_CRITICAL_CHANGE |
| OWNER_NAME | 指示邮箱所有者的名称。<br/>            区域: 会议<br/>            规范名称: PidLidOwnerName<br/>            别名: dispidOwnerName |
| PENDING_STATE_FOR_SITE_MAILBOX_DOCUMENT | 指定站点邮箱的文档库文件夹中 Document 对象的同步状态。 <br/>            区域: 站点邮箱<br/>            规范名称: PidLidPendingStateForSiteMailboxDocument<br/>            别名: dispidPendingStateforTMDocument |
| PERCENT_COMPLETE | 指示时间标记的 Message 对象是否已完成。<br/>            区域: 任务<br/>            规范名称: PidLidPercentComplete<br/>            别名: dispidPercentComplete |
| POSTAL_ADDRESS_ID | 指定该联系人的哪个实际地址是邮寄地址。<br/>            区域: 联系人属性<br/>            规范名称: PidLidPostalAddressId<br/>            别名: dispidPostalAddressId |
| POST_RSS_CHANNEL | 包含来自 Atom 提要或 RSS 频道的 XML 中 title 字段的内容。<br/>            Area: RSS<br/>            Canonical name: PidLidPostRssChannel<br/>            Alternate names: dispidPostRssChannel |
| POST_RSS_CHANNEL_LINK | 包含 RSS 或 Atom 提要的 URL，即 XML 文件来源的提要。<br/>            Area: RSS<br/>            Canonical name: PidLidPostRssChannelLink<br/>            Alternate names: dispidPostRssChannelLink |
| POST_RSS_ITEM_GUID | 包含 RSS 对象的唯一标识符。<br/>            Area: RSS<br/>            Canonical name: PidLidPostRssItemGuid<br/>            Alternate names: dispidPostRssItemGuid |
| POST_RSS_ITEM_HASH | 包含使用实现依赖算法计算的提要 XML 的哈希值。 <br/>            Area: RSS<br/>            Canonical name: PidLidPostRssItemHash<br/>            Alternate names: dispidPostRssItemHash |
| POST_RSS_ITEM_LINK | 包含 RSS 或 Atom 项目中链接的 URL。<br/>            Area: RSS<br/>            Canonical name: PidLidPostRssItemLink<br/>            Alternate names: dispidPostRssItemLink |
| POST_RSS_ITEM_XML | 包含来自 RSS 提要的 item 元素及其所有子元素，或来自 Atom 提要的 entry 元素及其所有子元素。 <br/>            Area: RSS<br/>            Canonical name: PidLidPostRssItemXml<br/>            Alternate names: dispidPostRssItemXml |
| POST_RSS_SUBSCRIPTION | 包含用户对 RSS 或 Atom 订阅的首选名称。<br/>            Area: RSS<br/>            Canonical name: PidLidPostRssSubscription<br/>            Alternate names: dispidPostRssSubscription |
| PRIVATE | 指示最终用户是否希望此 Message 对象对拥有该对象访问权限的其他用户隐藏。 <br/>            Area: General Message Properties<br/>            Canonical name: PidLidPrivate<br/>            Alternate names: dispidPrivate |
| PROMPT_SEND_UPDATE | 指示在收到时 Meeting Response 对象已过期。<br/>            Area: Meeting Response<br/>            Canonical name: PidLidPromptSendUpdate<br/>            Alternate names: dispidPromptSendUpdate |
| RECURRENCE_DURATION | 标识约会或会议的时长（以分钟为单位）。<br/>            Area: Calendar<br/>            Canonical name: PidLidRecurrenceDuration<br/>            Alternate names: |
| RECURRENCE_PATTERN | 指定 Calendar 对象的重复模式描述。<br/>            Area: Calendar<br/>            Canonical name: PidLidRecurrencePattern<br/>            Alternate names: dispidRecurPattern |
| RECURRENCE_TYPE | 指定循环系列的重复类型。<br/>            Area: Calendar<br/>            Canonical name: PidLidRecurrenceType<br/>            Alternate names: dispidRecurType |
| RECURRING | 指定对象是否表示一个循环系列。<br/>            Area: Calendar<br/>            Canonical name: PidLidRecurring<br/>            Alternate names: dispidRecurring |
| REFERENCE_ENTRY_ID | 指定 Contact 对象的 EntryID 值，除非该 Contact 对象是早期原件的副本。 <br/>            Area: Contact Properties<br/>            Canonical name: PidLidReferenceEntryId<br/>            Alternate names: dispidReferenceEID |
| REMINDER_DELTA | 指定提醒首次逾期时间与日历对象的开始时间之间的间隔（以分钟为单位）。 <br/>            区域: 提醒<br/>            规范名称: PidLidReminderDelta<br/>            别名: dispidReminderDelta, http://schemas.microsoft.com/mapi/reminderdelta |
| REMINDER_FILE_PARAMETER | 指定当该对象的提醒逾期时，客户端要播放的声音文件名。 <br/>            区域: 提醒<br/>            规范名称: PidLidReminderFileParameter<br/>            别名: dispidReminderFileParam |
| REMINDER_OVERRIDE | 指定客户端是应遵守属性的当前值（第2.219节），还是使用这些属性的默认值。 <br/>            区域: 提醒<br/>            规范名称: PidLidReminderOverride<br/>            别名: dispidReminderOverride |
| REMINDER_PLAY_SOUND | 指定当提醒逾期时，客户端是否播放声音。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderPlaySound<br/>            别名: dispidReminderPlaySound |
| REMINDER_SET | 指定对象上是否设置了提醒。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderSet<br/>            别名: dispidReminderSet |
| REMINDER_SIGNAL_TIME | 指定提醒从待处理转为逾期的时间点。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderSignalTime<br/>            别名: dispidReminderNextTime |
| REMINDER_TIME | 指定非日历对象的初始信号时间。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderTime<br/>            别名: dispidReminderTime |
| REMINDER_TIME_DATE | 指示约会或会议的提醒时间和日期。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderTimeDate<br/>            别名: dispidReminderTimeDate |
| REMINDER_TIME_TIME | 指示约会或会议的提醒时间。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderTimeTime<br/>            别名: dispidReminderTimeTime |
| REMINDER_TYPE | 此属性未设置，若设置则会被忽略。<br/>            区域: 提醒<br/>            规范名称: PidLidReminderType<br/>            别名: dispidReminderType, http://schemas.microsoft.com/mapi/remindertype |
| REMOTE_STATUS | 指示日历项的远程状态。<br/>            区域: 运行时配置<br/>            规范名称: PidLidRemoteStatus<br/>            别名: dispidRemoteStatus |
| REQUIRED_ATTENDEES | 标识约会或会议的必需与会者。<br/>            区域: 会议<br/>            规范名称: PidLidRequiredAttendees<br/>            别名: LID_REQUIRED_ATTENDEES |
| RESOURCE_ATTENDEES | 标识约会或会议的资源与会者。<br/>            区域: 会议<br/>            规范名称: PidLidResourceAttendees<br/>            别名: LID_RESOURCE_ATTENDEES |
| RESPONSE_STATUS | 指定与会者的响应状态。<br/>            区域: 会议<br/>            规范名称: PidLidResponseStatus<br/>            替代名称: dispidResponseStatus |
| SERVER_PROCESSED | 指示会议请求对象或会议更新对象是否已被处理。 <br/>            区域: 日历<br/>            规范名称: PidLidServerProcessed<br/>            替代名称: dispidExchangeProcessed |
| SERVER_PROCESSING_ACTIONS | 指示已在此会议请求对象或会议更新对象上执行了哪些处理操作。 <br/>            区域: 日历<br/>            规范名称: PidLidServerProcessingActions<br/>            替代名称: dispidExchangeProcessingAction |
| SHARING_ANONYMITY | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingAnonymity<br/>            替代名称: dispidSharingAnonymity |
| SHARING_BINDING_ENTRY_ID | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingBindingEntryId<br/>            替代名称: dispidSharingBindingEid |
| SHARING_BROWSE_URL | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingBrowseUrl<br/>            替代名称: dispidSharingBrowseUrl |
| SHARING_CAPABILITIES | 指示该消息对象与特殊文件夹相关。<br/>            区域: 共享<br/>            规范名称: PidLidSharingCapabilities<br/>            替代名称: dispidSharingCaps |
| SHARING_CONFIGURATION_URL | 包含一个长度为零的字符串。<br/>            区域: 共享<br/>            规范名称: PidLidSharingConfigurationUrl<br/>            替代名称: dispidSharingConfigUrl |
| SHARING_DATA_RANGE_END | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingDataRangeEnd<br/>            替代名称: dispidSharingDataRangeEnd |
| SHARING_DATA_RANGE_START | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingDataRangeStart<br/>            替代名称: dispidSharingDataRangeStart |
| SHARING_DETAIL | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingDetail<br/>            替代名称: dispidSharingDetail |
| SHARING_EXTENSION_XML | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingExtensionXml<br/>            替代名称: dispidSharingExtXml |
| SHARING_FILTER | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingFilter<br/>            Alternate names: dispidSharingFilter |
| SHARING_FLAGS | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingFlags<br/>            Alternate names: dispidSharingFlags |
| SHARING_FLAVOR | 指示 Sharing Message 对象的类型。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingFlavor<br/>            Alternate names: dispidSharingFlavor |
| SHARING_FOLDER_ENTRY_ID | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingFolderEntryId<br/>            Alternate names: dispidSharingFolderEid |
| SHARING_INDEX_ENTRY_ID | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingIndexEntryId<br/>            Alternate names: dispidSharingIndexEid |
| SHARING_INITIATOR_ENTRY_ID | 包含当前登录用户的地址簿对象的 PidTagEntryId 属性（第 2.674 节）的值。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingInitiatorEntryId<br/>            Alternate names: dispidSharingInitiatorEid |
| SHARING_INITIATOR_NAME | 包含由 PidLidSharingInitiatorEntryId 属性（第 2.248 节）标识的地址簿对象的 PidTagDisplayName 属性（第 2.667 节）的值。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingInitiatorName<br/>            Alternate names: dispidSharingInitiatorName |
| SHARING_INITIATOR_SMTP | 包含由 PidLidSharingInitiatorEntryId 属性（第 2.248 节）标识的地址簿对象的 PidTagSmtpAddress 属性（第 2.1010 节）的值。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingInitiatorSmtp<br/>            Alternate names: dispidSharingInitiatorSmtp |
| SHARING_INSTANCE_GUID | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingInstanceGuid<br/>            Alternate names: dispidSharingInstanceGuid |
| SHARING_LAST_AUTO_SYNC_TIME | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingLastAutoSyncTime<br/>            Alternate names: dispidSharingLastAutoSync |
| SHARING_LAST_SYNC_TIME | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingLastSyncTime<br/>            Alternate names: dispidSharingLastSync |
| SHARING_LOCAL_COMMENT | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingLocalComment<br/>            Alternate names: dispidSharingLocalComment |
| SHARING_LOCAL_LAST_MODIFICATION_TIME | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            Area: Sharing<br/>            Canonical name: PidLidSharingLocalLastModificationTime<br/>            Alternate names: dispidSharingLocalLastMod |
| SHARING_LOCAL_NAME | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingLocalName<br/>            别名：dispidSharingLocalName |
| SHARING_LOCAL_PATH | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingLocalPath<br/>            别名：dispidSharingLocalPath |
| SHARING_LOCAL_STORE_UID | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingLocalStoreUid<br/>            别名：dispidSharingLocalStoreUid |
| SHARING_LOCAL_TYPE | 包含共享文件夹的 PidTagContainerClass 属性（第 2.633 节）的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingLocalType<br/>            别名：dispidSharingLocalType |
| SHARING_LOCAL_UID | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingLocalUid<br/>            别名：dispidSharingLocalUid |
| SHARING_ORIGINAL_MESSAGE_ENTRY_ID | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingOriginalMessageEntryId<br/>            别名：dispidSharingOriginalMessageEid |
| SHARING_PARENT_BINDING_ENTRY_ID | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingParentBindingEntryId<br/>            别名：dispidSharingParentBindingEid |
| SHARING_PARTICIPANTS | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingParticipants<br/>            别名：dispidSharingParticipants |
| SHARING_PERMISSIONS | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingPermissions<br/>            别名：dispidSharingPermissions |
| SHARING_PROVIDER_EXTENSION | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingProviderExtension<br/>            别名：dispidSharingProviderExtension |
| SHARING_PROVIDER_GUID | 包含值 "%xAE.F0.06.00.00.00.00.00.C0.00.00.00.00.00.00.46"。<br/>            区域：Sharing<br/>            规范名称：PidLidSharingProviderGuid<br/>            别名：dispidSharingProviderGuid |
| SHARING_PROVIDER_NAME | 包含由 PidLidSharingProviderGuid 属性（第 2.266 节）标识的共享提供程序的用户可显示名称。 <br/>            区域：Sharing<br/>            规范名称：PidLidSharingProviderName<br/>            别名：dispidSharingProviderName |
| SHARING_PROVIDER_URL | 包含与由 PidLidSharingProviderGuid 属性（第 2.266 节）标识的共享提供程序相关的 URL。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingProviderUrl<br/>            别名: dispidSharingProviderUrl |
| SHARING_RANGE_END | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRangeEnd<br/>            别名: dispidSharingRangeEnd |
| SHARING_RANGE_START | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRangeStart<br/>            别名: dispidSharingRangeStart |
| SHARING_RECIPROCATION | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingReciprocation<br/>            别名: dispidSharingReciprocation |
| SHARING_REMOTE_BYTE_SIZE | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteByteSize<br/>            别名: dispidSharingRemoteByteSize |
| SHARING_REMOTE_COMMENT | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteComment<br/>            别名: dispidSharingRemoteComment |
| SHARING_REMOTE_CRC | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteCrc<br/>            别名: dispidSharingRemoteCrc |
| SHARING_REMOTE_LAST_MODIFICATION_TIME | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteLastModificationTime<br/>            别名: dispidSharingRemoteLastMod |
| SHARING_REMOTE_MESSAGE_COUNT | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteMessageCount<br/>            别名: dispidSharingRemoteMsgCount |
| SHARING_REMOTE_NAME | 包含共享文件夹的 PidTagDisplayName 属性（第 2.667 节）的值。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteName<br/>            别名: dispidSharingRemoteName |
| SHARING_REMOTE_PASS | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemotePass<br/>            别名: dispidSharingRemotePass |
| SHARING_REMOTE_PATH | 包含一个值，无论客户端生成何种值，服务器都会忽略它。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemotePath<br/>            别名: dispidSharingRemotePath |
| SHARING_REMOTE_STORE_UID | 包含共享文件夹的 PidTagStoreEntryId 属性（第 2.1018 节）值的十六进制字符串表示。 <br/>            区域: 共享<br/>            规范名称: PidLidSharingRemoteStoreUid<br/>            别名: dispidSharingRemoteStoreUid |
| SHARING_REMOTE_TYPE | 包含与 PidLidSharingLocalType 属性相同的值（第 2.259 节）。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingRemoteType<br/>            Alternate names: dispidSharingRemoteType |
| SHARING_REMOTE_UID | 包含被共享文件夹的 EntryID。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingRemoteUid<br/>            Alternate names: dispidSharingRemoteUid |
| SHARING_REMOTE_USER | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingRemoteUser<br/>            Alternate names: dispidSharingRemoteUser |
| SHARING_REMOTE_VERSION | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingRemoteVersion<br/>            Alternate names: dispidSharingRemoteVersion |
| SHARING_RESPONSE_TIME | 包含接收共享请求的收件人发送共享响应的时间。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingResponseTime<br/>            Alternate names: dispidSharingResponseTime |
| SHARING_RESPONSE_TYPE | 包含收件人对共享请求作出的响应类型。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingResponseType<br/>            Alternate names: dispidSharingResponseType |
| SHARING_ROAM_LOG | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingRoamLog<br/>            Alternate names: dispidSharingRoamLog |
| SHARING_START | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingStart<br/>            Alternate names: dispidSharingStart |
| SHARING_STATUS | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingStatus<br/>            Alternate names: dispidSharingStatus |
| SHARING_STOP | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingStop<br/>            Alternate names: dispidSharingStop |
| SHARING_SYNC_FLAGS | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingSyncFlags<br/>            Alternate names: dispidSharingSyncFlags |
| SHARING_SYNC_INTERVAL | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            Area: Sharing<br/>            Canonical name: PidLidSharingSyncInterval<br/>            Alternate names: dispidSharingSyncInterval |
| SHARING_TIME_TO_LIVE | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            区域: Sharing<br/>            规范名称: PidLidSharingTimeToLive<br/>            备用名称: dispidSharingTimeToLive |
| SHARING_TIME_TO_LIVE_AUTO | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            区域: Sharing<br/>            规范名称: PidLidSharingTimeToLiveAuto<br/>            备用名称: dispidSharingTimeToLiveAuto |
| SHARING_WORKING_HOURS_DAYS | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            区域: Sharing<br/>            规范名称: PidLidSharingWorkingHoursDays<br/>            备用名称: dispidSharingWorkingHoursDays |
| SHARING_WORKING_HOURS_END | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            区域: Sharing<br/>            规范名称: PidLidSharingWorkingHoursEnd<br/>            备用名称: dispidSharingWorkingHoursEnd |
| SHARING_WORKING_HOURS_START | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            区域: Sharing<br/>            规范名称: PidLidSharingWorkingHoursStart<br/>            备用名称: dispidSharingWorkingHoursStart |
| SHARING_WORKING_HOURS_TIME_ZONE | 包含一个值，无论客户端生成什么值，服务器都会忽略它。 <br/>            区域: Sharing<br/>            规范名称: PidLidSharingWorkingHoursTimeZone<br/>            备用名称: dispidSharingWorkingHoursTZ |
| SIDE_EFFECTS | 指定客户端在用户执行某些用户界面操作（例如删除消息）时如何处理 Message 对象。 <br/>            区域: Run-time configuration<br/>            规范名称: PidLidSideEffects<br/>            备用名称: dispidSideEffects |
| SINGLE_BODY_I_CAL | 指示原始 MIME 消息仅包含单个 MIME 部分。<br/>            区域: Calendar<br/>            规范名称: PidLidSingleBodyICal<br/>            备用名称: IsSingleBodyICal, dispidIsSingleBodyICal |
| SMART_NO_ATTACH | 指示 Message 对象是否没有面向最终用户可见的附件。<br/>            区域: Run-time configuration<br/>            规范名称: PidLidSmartNoAttach<br/>            备用名称: dispidSmartNoAttach |
| SPAM_ORIGINAL_FOLDER | 指定消息在被过滤到垃圾邮件文件夹之前所在的文件夹。<br/>            区域: Spam<br/>            规范名称: PidLidSpamOriginalFolder<br/>            备用名称: dispidSpamOriginalFolder |
| START_RECURRENCE_DATE | 标识重复模式的开始日期。<br/>            区域: Meetings<br/>            规范名称: PidLidStartRecurrenceDate<br/>            备用名称: LID_START_RECUR_DATE |
| START_RECURRENCE_TIME | 标识重复模式的开始时间。<br/>            区域: Meetings<br/>            规范名称: PidLidStartRecurrenceTime<br/>            备用名称: LID_START_RECUR_TIME |
| TASK_ACCEPTANCE_STATE | 指示任务的接受状态。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskAcceptanceState<br/>            备用名称: dispidTaskDelegValue |
| TASK_ACCEPTED | 指示任务受让人是否已回复此 Task 对象的任务请求。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskAccepted<br/>            Alternate names: dispidTaskAccepted |
| TASK_ACTUAL_EFFORT | 指示用户实际在任务上工作所花费的分钟数。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskActualEffort<br/>            Alternate names: dispidTaskActualEffort |
| TASK_ASSIGNER | 指定最后分配该任务的用户的名称。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskAssigner<br/>            Alternate names: dispidTaskDelegator |
| TASK_ASSIGNERS | 包含一个条目堆栈，每个条目代表一个任务分配者。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskAssigners<br/>            Alternate names: dispidTaskMyDelegators |
| TASK_COMPLETE | 指示任务已完成。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskComplete<br/>            Alternate names: dispidTaskComplete |
| TASK_CUSTOM_FLAGS | 客户端可以设置此属性，但它对 Task-Related Objects Protocol 没有影响，服务器会忽略它。 <br/>            Area: Tasks<br/>            Canonical name: PidLidTaskCustomFlags<br/>            Alternate names: dispidTaskCustomFlags |
| TASK_DATE_COMPLETED | 指定用户完成任务工作的日期。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskDateCompleted<br/>            Alternate names: dispidTaskDateCompleted |
| TASK_DEAD_OCCURRENCE | 指示是否还有新的实例待生成。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskDeadOccurrence<br/>            Alternate names: dispidTaskDeadOccur |
| TASK_DUE_DATE | 指定用户期望任务工作完成的截止日期。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskDueDate<br/>            Alternate names: dispidTaskDueDate |
| TASK_ESTIMATED_EFFORT | 指示用户预计在任务上工作所需的分钟数。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskEstimatedEffort<br/>            Alternate names: dispidTaskEstimatedEffort |
| TASK_F_CREATOR | 指示该 Task 对象最初是由当前用户或用户代理的操作创建，而非通过任务请求的处理创建。 <br/>            Area: Tasks<br/>            Canonical name: PidLidTaskFCreator<br/>            Alternate names: dispidTaskFCreator |
| TASK_F_FIX_OFFLINE | 指示 PidLidTaskOwner 属性的准确性（第 2.328 节）。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskFFixOffline<br/>            Alternate names: dispidTaskFFixOffline |
| TASK_F_RECURRING | 指示任务是否包含重复模式。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskFRecurring<br/>            别名: dispidTaskFRecur |
| TASK_GLOBAL_ID | 包含此任务的唯一 GUID，用于在收到任务响应或任务更新时定位现有任务。 <br/>            区域: Tasks<br/>            规范名称: PidLidTaskGlobalId<br/>            别名: dispidTaskGlobalObjId |
| TASK_HISTORY | 指示对 Task 对象最近一次所做更改的类型。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskHistory<br/>            别名: dispidTaskHistory |
| TASK_LAST_DELEGATE | 包含最近一次分配任务的用户名称，或最近一次被分配任务的用户名称。 <br/>            区域: Tasks<br/>            规范名称: PidLidTaskLastDelegate<br/>            别名: dispidTaskLastDelegate |
| TASK_LAST_UPDATE | 包含对 Task 对象最近一次更改的日期和时间。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskLastUpdate<br/>            别名: dispidTaskLastUpdate |
| TASK_LAST_USER | 包含最近一次担任任务所有者的用户名称。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskLastUser<br/>            别名: dispidTaskLastUser |
| TASK_MODE | 指定嵌入的 Task 对象的分配状态。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskMode<br/>            别名: dispidTaskMode |
| TASK_MULTIPLE_RECIPIENTS | 提供有关 Task 对象收件人的优化提示。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskMultipleRecipients<br/>            别名: dispidTaskMultRecips |
| TASK_NO_COMPUTE | 未使用。客户端可以设置此属性，但它对任务相关对象协议没有影响，服务器会忽略它。 <br/>            区域: Tasks<br/>            规范名称: PidLidTaskNoCompute<br/>            别名: dispidTaskNoCompute |
| TASK_ORDINAL | 提供对 Task 对象自定义排序的辅助。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskOrdinal<br/>            别名: dispidTaskOrdinal |
| TASK_OWNER | 包含任务所有者的名称。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskOwner<br/>            别名: dispidTaskOwner |
| TASK_OWNERSHIP | 指示当前用户相对于 Task 对象的角色。<br/>            区域: Tasks<br/>            规范名称: PidLidTaskOwnership<br/>            别名: dispidTaskOwnership |
| TASK_RECURRENCE | 包含一个 RecurrencePattern 结构，提供有关循环任务的信息。 <br/>            区域: Tasks<br/>            规范名称: PidLidTaskRecurrence<br/>            别名: dispidTaskRecur |
| TASK_RESET_REMINDER | 指示即使 PidLidReminderSet 属性的值（第 2.222 节）为 0x00，是否需要对未来的循环任务实例进行提醒。 <br/>            Area: Tasks<br/>            Canonical name: PidLidTaskResetReminder<br/>            Alternate names: dispidTaskResetReminder |
| TASK_ROLE | 未使用。客户端可以设置此属性，但它对任务相关对象协议没有影响，服务器会忽略它。 <br/>            Area: Tasks<br/>            Canonical name: PidLidTaskRole<br/>            Alternate names: dispidTaskRole |
| TASK_START_DATE | 指定用户期望任务工作开始的日期。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskStartDate<br/>            Alternate names: dispidTaskStartDate |
| TASK_STATE | 指示 Task 对象的当前分配状态。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskState<br/>            Alternate names: dispidTaskState |
| TASK_STATUS | 指定任务的状态。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskStatus<br/>            Alternate names: dispidTaskStatus |
| TASK_STATUS_ON_COMPLETE | 指示是否已请求任务受让人在完成分配的任务后发送电子邮件更新。 <br/>            Area: Tasks<br/>            Canonical name: PidLidTaskStatusOnComplete<br/>            Alternate names: dispidTaskSOC |
| TASK_UPDATES | 指示是否已请求任务受让人在分配的 Task 对象更改时发送任务更新。 <br/>            Area: Tasks<br/>            Canonical name: PidLidTaskUpdates<br/>            Alternate names: dispidTaskUpdates |
| TASK_VERSION | 指示哪个副本是 Task 对象的最新更新。<br/>            Area: Tasks<br/>            Canonical name: PidLidTaskVersion<br/>            Alternate names: dispidTaskVersion |
| TEAM_TASK | 此属性由客户端设置，但服务器会忽略它。<br/>            Area: Tasks<br/>            Canonical name: PidLidTeamTask<br/>            Alternate names: dispidTeamTask |
| TIME_ZONE | 指定循环会议的时区信息。<br/>            Area: Meetings<br/>            Canonical name: PidLidTimeZone<br/>            Alternate names: LID_TIME_ZONE |
| TIME_ZONE_DESCRIPTION | 指定由 PidLidTimeZoneStruct 属性（第 2.342 节）中的数据表示的时区的人类可读描述。 <br/>            Area: Calendar<br/>            Canonical name: PidLidTimeZoneDescription<br/>            Alternate names: dispidTimeZoneDesc |
| TIME_ZONE_STRUCT | 指定循环会议的时区信息。<br/>            Area: Calendar<br/>            Canonical name: PidLidTimeZoneStruct<br/>            Alternate names: dispidTimeZoneStruct |
| TO_ATTENDEES_STRING | 包含所有可发送且也是必需与会者的列表。<br/>            Area: Meetings<br/>            Canonical name: PidLidToAttendeesString<br/>            Alternate names: dispidToAttendeesString |
| TO_DO_ORDINAL_DATE | 包含当前 UTC 时间，用于确定合并待办列表中对象的排序顺序。 <br/>            Area: Tasks<br/>            Canonical name: PidLidToDoOrdinalDate<br/>            Alternate names: dispidToDoOrdinalDate |
| TO_DO_SUB_ORDINAL | 包含用于在使用 PidLidToDoOrdinalDate 属性（第 2.344 节）对对象进行排序时打破平局的数字 0 到 9。 <br/>            Area: Tasks<br/>            Canonical name: PidLidToDoSubOrdinal<br/>            Alternate names: dispidToDoSubOrdinal |
| TO_DO_TITLE | 包含用户可指定的文本，用于在合并待办列表中标识此 Message 对象。<br/>            Area: Tasks<br/>            Canonical name: PidLidToDoTitle<br/>            Alternate names: dispidToDoTitle |
| USE_TNEF | 指定在将消息从 TNEF 转换为 MIME 或 SMTP 格式时，是否在消息中包含传输中性封装格式（TNEF）。 <br/>            Area: Run-time configuration<br/>            Canonical name: PidLidUseTnef<br/>            Alternate names: dispidUseTNEF |
| VALID_FLAG_STRING_PROOF | 在修改 PidLidFlagRequest 属性（第 2.136 节）时，包含 PidTagMessageDeliveryTime 属性（第 2.780 节）的值。 <br/>            Area: Tasks<br/>            Canonical name: PidLidValidFlagStringProof<br/>            Alternate names: dispidValidFlagStringProof |
| VERB_RESPONSE | 指定受访者选择的投票选项。<br/>            Area: General Message Properties<br/>            Canonical name: PidLidVerbResponse<br/>            Alternate names: dispidVerbResponse |
| VERB_STREAM | 指定用户在回复消息时可以做出的投票响应。<br/>            Area: Run-time configuration<br/>            Canonical name: PidLidVerbStream<br/>            Alternate names: dispidVerbStream |
| WEDDING_ANNIVERSARY_LOCAL | 指定联系人的结婚纪念日，以客户端本地时区的午夜时间保存，且不进行任何时区转换。 <br/>            Area: Contact Properties<br/>            Canonical name: PidLidWeddingAnniversaryLocal<br/>            Alternate names: dispidApptAnniversaryLocal |
| WEEK_INTERVAL | 标识每次会议之间的周数。<br/>            Area: Meetings<br/>            Canonical name: PidLidWeekInterval<br/>            Alternate names: LID_WEEK_INTERVAL |
| WHERE | 包含关联会议对象的 PidLidLocation 属性（第 2.159 节）的值。<br/>            Area: Meetings<br/>            Canonical name: PidLidWhere<br/>            Alternate names: LID_WHERE |
| WORK_ADDRESS | 指定联系人的工作地址的完整地址。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddress<br/>            Alternate names: dispidWorkAddress |
| WORK_ADDRESS_CITY | 指定联系人的工作地址的城市或地区部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressCity<br/>            Alternate names: dispidWorkAddressCity |
| WORK_ADDRESS_COUNTRY | 指定联系人工作地址的国家或地区部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressCountry<br/>            Alternate names: dispidWorkAddressCountry |
| WORK_ADDRESS_COUNTRY_CODE | 指定联系人工作地址的国家代码部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressCountryCode<br/>            Alternate names: dispidWorkAddressCountryCode |
| WORK_ADDRESS_POSTAL_CODE | 指定联系人工作地址的邮政编码（ZIP code）部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressPostalCode<br/>            Alternate names: dispidWorkAddressPostalCode |
| WORK_ADDRESS_POST_OFFICE_BOX | 指定联系人工作地址的邮政信箱部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressPostOfficeBox<br/>            Alternate names: dispidWorkAddressPostOfficeBox |
| WORK_ADDRESS_STATE | 指定联系人工作地址的州或省份部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressState<br/>            Alternate names: dispidWorkAddressState |
| WORK_ADDRESS_STREET | 指定联系人工作地址的街道部分。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidWorkAddressStreet<br/>            Alternate names: dispidWorkAddressStreet |
| YEAR_INTERVAL | 指示约会或会议的年度间隔。<br/>            Area: Meetings<br/>            Canonical name: PidLidYearInterval<br/>            Alternate names: LID_YEAR_INTERVAL |
| YOMI_COMPANY_NAME | 指定联系人公司名称的音标发音。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidYomiCompanyName<br/>            Alternate names: dispidYomiCompanyName |
| YOMI_FIRST_NAME | 指定联系人名字的音标发音。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidYomiFirstName<br/>            Alternate names: dispidYomiFirstName |
| YOMI_LAST_NAME | 指定联系人姓氏的音标发音。<br/>            Area: Contact Properties<br/>            Canonical name: PidLidYomiLastName<br/>            Alternate names: dispidYomiLastName |
| ACCEPT_LANGUAGE | 包含 MIME Accept-Language 头的值。<br/>            Area: Email<br/>            Canonical name: PidNameAcceptLanguage<br/>            Alternate names: AcceptLanguage |
| APPLICATION_NAME | 指定用于打开附加到 Document 对象的文件的应用程序。<br/>            Area: Common<br/>            Canonical name: PidNameApplicationName<br/>            Alternate names: urn:schemas-microsoft-com:office:office#NameOfApplication |
| ATTACHMENT_MAC_CONTENT_TYPE | 包含 Mac 附件的 Content-Type。<br/>            区域：Message Attachment Properties<br/>            规范名称：PidNameAttachmentMacContentType<br/>            备用名称： |
| ATTACHMENT_MAC_INFO | 包含与 Mac 附件关联的标头和资源分叉数据。<br/>            区域：Message Attachment Properties<br/>            规范名称：PidNameAttachmentMacInfo<br/>            备用名称： |
| AUDIO_NOTES | 在语音邮件已投递到用户邮箱后，包含对其的文本注释。 <br/>            区域：Unified Messaging<br/>            规范名称：PidNameAudioNotes<br/>            备用名称：UMAudioNotes |
| AUTHOR | 指定附加到 Document 对象的文件的作者。<br/>            区域：Common<br/>            规范名称：PidNameAuthor<br/>            备用名称：urn:schemas-microsoft-com:office:office#Author |
| AUTOMATIC_SPEECH_RECOGNITION_DATA | 包含未受保护的语音邮件。<br/>            区域：Unified Messaging<br/>            规范名称：PidNameAutomaticSpeechRecognitionData<br/>            备用名称： |
| BYTE_COUNT | 指定附加到 Document 对象的文件的大小（以字节为单位）。<br/>            区域：Common<br/>            规范名称：PidNameByteCount<br/>            备用名称：urn:schemas-microsoft-com:office:office#Bytes |
| CALENDAR_ATTENDEE_ROLE | 指定与会者的角色。<br/>            区域：Common<br/>            规范名称：PidNameCalendarAttendeeRole<br/>            备用名称：urn:schemas:calendar:attendeerole |
| CALENDAR_BUSYSTATUS | 指定与会者在其日历上约会时是否忙碌。<br/>            区域：Common<br/>            规范名称：PidNameCalendarBusystatus<br/>            备用名称：urn:schemas:calendar:busystatus |
| CALENDAR_CONTACT | 标识作为会议与会者的联系人的姓名。<br/>            区域：Common<br/>            规范名称：PidNameCalendarContact<br/>            备用名称：urn:schemas:calendar:contact |
| CALENDAR_CONTACT_URL | 标识可通过 HTML 格式访问联系信息的 URL。<br/>            区域：Common<br/>            规范名称：PidNameCalendarContactUrl<br/>            备用名称：urn:schemas:calendar:contacturl |
| CALENDAR_CREATED | 标识组织者在 UTC 时间创建约会或会议的日期和时间。 <br/>            区域：Common<br/>            规范名称：PidNameCalendarCreated<br/>            备用名称：urn:schemas:calendar:created |
| CALENDAR_DESCRIPTION_URL | 指定包含约会或会议描述的资源的 URL。 <br/>            区域：Common<br/>            规范名称：PidNameCalendarDescriptionUrl<br/>            备用名称：urn:schemas:calendar:descriptionurl |
| CALENDAR_DURATION | 标识约会或会议的持续时间（以秒为单位）。<br/>            区域：Common<br/>            规范名称：PidNameCalendarDuration<br/>            备用名称：urn:schemas:calendar:duration |
| CALENDAR_EXCEPTION_DATE | 标识一组对循环约会例外的日期。<br/>            区域: Common<br/>            规范名称: PidNameCalendarExceptionDate<br/>            备用名称: urn:schemas:calendar:exdate |
| CALENDAR_EXCEPTION_RULE | 指定循环约会的例外规则。<br/>            区域: Common<br/>            规范名称: PidNameCalendarExceptionRule<br/>            备用名称: urn:schemas:calendar:exrule |
| CALENDAR_GEO_LATITUDE | 指定约会地点的地理纬度。<br/>            区域: Common<br/>            规范名称: PidNameCalendarGeoLatitude<br/>            备用名称: urn:schemas:calendar:geolatitude |
| CALENDAR_GEO_LONGITUDE | 指定约会地点的地理经度。<br/>            区域: Common<br/>            规范名称: PidNameCalendarGeoLongitude<br/>            备用名称: urn:schemas:calendar:geolongitude |
| CALENDAR_INSTANCE_TYPE | 指定约会的类型。<br/>            区域: Common<br/>            规范名称: PidNameCalendarInstanceType<br/>            备用名称: urn:schemas:calendar:instancetype |
| CALENDAR_IS_ORGANIZER | 指定与会者是否为约会或会议的组织者。<br/>            区域: Common<br/>            规范名称: PidNameCalendarIsOrganizer<br/>            备用名称: urn:schemas:calendar:isorganizer |
| CALENDAR_LAST_MODIFIED | 指定约会最后一次修改的日期和时间（UTC）。<br/>            区域: Common<br/>            规范名称: PidNameCalendarLastModified<br/>            备用名称: urn:schemas:calendar:lastmodified |
| CALENDAR_LOCATION_URL | 指定包含位置信息的 HTML 格式 URL。<br/>            区域: Common<br/>            规范名称: PidNameCalendarLocationUrl<br/>            备用名称: urn:schemas:calendar:locationurl |
| CALENDAR_MEETING_STATUS | 指定约会或会议的状态。<br/>            区域: Common<br/>            规范名称: PidNameCalendarMeetingStatus<br/>            备用名称: urn:schemas:calendar:meetingstatus |
| CALENDAR_METHOD | 指定与约会对象关联的 iCalendar 方法。<br/>            区域: Common<br/>            规范名称: PidNameCalendarMethod<br/>            备用名称: urn:schemas:calendar:method |
| CALENDAR_PRODUCT_ID | 标识创建 iCalendar 格式流的产品。<br/>            区域: Common<br/>            规范名称: PidNameCalendarProductId<br/>            备用名称: urn:schemas:calendar:prodid |
| CALENDAR_RECURRENCE_ID_RANGE | 指定所指的循环约会的哪些实例。<br/>            区域: Common<br/>            规范名称: PidNameCalendarRecurrenceIdRange<br/>            备用名称: urn:schemas:calendar:recurrenceidrange |
| CALENDAR_REMINDER_OFFSET | 标识在约会开始前多少秒显示提醒。 <br/>            区域: Common<br/>            规范名称: PidNameCalendarReminderOffset<br/>            备用名称: urn:schemas:calendar:reminderoffset |
| CALENDAR_RESOURCES | 标识可用于约会的资源列表，例如房间和视频设备。 <br/>            区域: Common<br/>            规范名称: PidNameCalendarResources<br/>            备用名称: urn:schemas:calendar:resources |
| CALENDAR_RSVP | 指定约会或会议的组织者是否请求响应。<br/>            区域: Common<br/>            规范名称: PidNameCalendarRsvp<br/>            备用名称: urn:schemas:calendar:rsvp |
| CALENDAR_SEQUENCE | 指定约会版本的序列号。<br/>            区域: Common<br/>            规范名称: PidNameCalendarSequence<br/>            备用名称: urn:schemas:calendar:sequence |
| CALENDAR_TIME_ZONE | 指定约会或会议的时区。<br/>            区域: Common<br/>            规范名称: PidNameCalendarTimeZone<br/>            备用名称: urn:schemas:calendar:timezone |
| CALENDAR_TIME_ZONE_ID | 指定约会或会议的时区标识符。<br/>            区域: Common<br/>            规范名称: PidNameCalendarTimeZoneId<br/>            备用名称: urn:schemas:calendar:timezoneid |
| CALENDAR_TRANSPARENT | 指定约会或会议是否在忙碌时间搜索中可见。<br/>            区域: Common<br/>            规范名称: PidNameCalendarTransparent<br/>            备用名称: urn:schemas:calendar:transparent |
| CALENDAR_UID | 指定约会或会议的唯一标识符。<br/>            区域: Common<br/>            规范名称: PidNameCalendarUid<br/>            备用名称: urn:schemas:calendar:uid |
| CALENDAR_VERSION | 标识 iCalendar 规范的版本（如 [MS-OXCICAL] 第 2.1.3.1.1.3 节所指定），该版本用于正确解释 iCalendar 对象。 <br/>            区域: Common<br/>            规范名称: PidNameCalendarVersion<br/>            备用名称: urn:schemas:calendar:version |
| CATEGORY | 指定附加到 Document 对象的文件的类别。<br/>            区域: Common<br/>            规范名称: PidNameCategory<br/>            备用名称: urn:schemas-microsoft-com:office:office#Category |
| CHARACTER_COUNT | 指定附加到 Document 对象的文件的字符数。<br/>            区域: Common<br/>            规范名称: PidNameCharacterCount<br/>            备用名称: urn:schemas-microsoft-com:office:office#Characters |
| COMMENTS | 指定附加到 Document 对象的文件的注释。<br/>            区域: Common<br/>            规范名称: PidNameComments<br/>            备用名称: urn:schemas-microsoft-com:office:office#Comments |
| COMPANY | 指定创建该文件的公司。<br/>            区域: Common<br/>            规范名称: PidNameCompany<br/>            备用名称: urn:schemas-microsoft-com:office:office#Company |
| CONTENT_BASE | 指定 MIME Content-Base 标头的值，该标头定义用于解析消息正文中包含的相对 URL 的基础 URI。 <br/>            区域: Email<br/>            规范名称: PidNameContentBase<br/>            备用名称: BodyContentBase |
| CONTENT_CLASS | 包含一个字符串，用于标识 Message 对象的内容类型。<br/>            区域: Email<br/>            规范名称: PidNameContentClass<br/>            备用名称: DAV:contentclass, urn:schemas:mailheader:content-class |
| CONTENT_TYPE | 指定正文部分内容的类型。<br/>            区域: Email<br/>            规范名称: PidNameContentType<br/>            备用名称: urn:schemas:mailheader:content-type |
| CREATE_DATE_TIME_READ_ONLY | 指定文件首次创建的时间（UTC）。<br/>            区域: Common<br/>            规范名称: PidNameCreateDateTimeReadOnly<br/>            备用名称: urn:schemas-microsoft-com:office:office#Created |
| CROSS_REFERENCE | 包含主机名（省略域）以及以空格分隔的冒号分隔的新闻组名称和消息编号对列表。 <br/>            区域: Email<br/>            规范名称: PidNameCrossReference<br/>            备用名称: urn:schemas:mailheader:xref |
| DAV_ID | 指定日历项的唯一 ID。<br/>            区域: Common<br/>            规范名称: PidNameDavId<br/>            备用名称: DAV:id |
| DAV_IS_COLLECTION | 指示 Calendar 对象是否为集合。<br/>            区域: Common<br/>            规范名称: PidNameDavIsCollection<br/>            备用名称: DAV:iscollection |
| DAV_IS_STRUCTURED_DOCUMENT | 指示 Calendar 对象是否为结构化文档。<br/>            区域: Common<br/>            规范名称: PidNameDavIsStructuredDocument<br/>            备用名称: DAV:isstructureddocument |
| DAV_PARENT_NAME | 指定包含 Calendar 对象的 Folder 对象的名称。<br/>            区域: Common<br/>            规范名称: PidNameDavParentName<br/>            备用名称: DAV:parentname |
| DAV_UID | 指定项目的唯一标识符。<br/>            区域: Common<br/>            规范名称: PidNameDavUid<br/>            备用名称: DAV:uid |
| DOCUMENT_PARTS | 指定文档每个部分的标题。<br/>            区域: Common<br/>            规范名称: PidNameDocumentParts<br/>            备用名称: urn:schemas-microsoft-com:office:office#PartTitles |
| EDIT_TIME | 指定文件最后一次编辑的时间。<br/>            区域: Common<br/>            规范名称: PidNameEditTime<br/>            备用名称: urn:schemas-microsoft-com:office:office#TotalTime |
| EXCHANGE_INTENDED_BUSY_STATUS | 指定会议请求中会议的预期忙/闲状态。<br/>            区域：Common<br/>            规范名称：PidNameExchangeIntendedBusyStatus<br/>            备用名称：http://schemas.microsoft.com/exchange/intendedbusystatus |
| EXCHANGE_JUNK_EMAIL_MOVE_STAMP | 指示该消息不应由垃圾邮件过滤器处理。<br/>            区域：Secure Messaging Properties<br/>            规范名称：PidNameExchangeJunkEmailMoveStamp<br/>            备用名称：http://schemas.microsoft.com/exchange/junkemailmovestamp |
| EXCHANGE_MODIFY_EXCEPTION_STRUCTURE | 指定用于修改循环例外的结构。<br/>            区域：Common<br/>            规范名称：PidNameExchangeModifyExceptionStructure<br/>            备用名称：http://schemas.microsoft.com/exchange/modifyexceptionstruct |
| EXCHANGE_NO_MODIFY_EXCEPTIONS | 指示是否可以修改循环约会的例外。<br/>            区域：Common<br/>            规范名称：PidNameExchangeNoModifyExceptions<br/>            备用名称：http://schemas.microsoft.com/exchange/nomodifyexceptions |
| EXCHANGE_PATTERN_END | 标识循环约会实例结束的最晚时间。<br/>            区域：Common<br/>            规范名称：PidNameExchangePatternEnd<br/>            备用名称：http://schemas.microsoft.com/exchange/patternend |
| EXCHANGE_PATTERN_START | 标识循环约会实例开始的绝对最早时间。 <br/>            区域：Common<br/>            规范名称：PidNameExchangePatternStart<br/>            备用名称：http://schemas.microsoft.com/exchange/patternstart |
| EXCHANGE_REMINDER_INTERVAL | 标识提醒之间的时间（以秒为单位）。<br/>            区域：Common<br/>            规范名称：PidNameExchangeReminderInterval<br/>            备用名称：http://schemas.microsoft.com/exchange/reminderinterval |
| EXCH_DATABASE_SCHEMA | 指定一组 URL，用于标识同一消息存储中包含模式定义项的其他文件夹。 <br/>            区域：Common<br/>            规范名称：PidNameExchDatabaseSchema<br/>            备用名称：urn:schemas-microsoft-com:exch-data:baseschema |
| EXCH_DATA_EXPECTED_CONTENT_CLASS | 指定一组名称，指示文件夹内项目的预期内容类。 <br/>            区域：Common<br/>            规范名称：PidNameExchDataExpectedContentClass<br/>            备用名称：urn:schemas-microsoft-com:exch-data:expected-content-class |
| EXCH_DATA_SCHEMA_COLLECTION_REFERENCE | 指定一组名称，指示文件夹内项目的预期内容类。 <br/>            区域：Common<br/>            规范名称：PidNameExchDataSchemaCollectionReference<br/>            备用名称：urn:schemas-microsoft-com:exch-data:schema-collection-ref |
| EXTRACTED_ADDRESSES | 包含一个带有单个 AddressSet 元素的 XML 文档。<br/>            区域：Extracted Entities<br/>            规范名称：PidNameExtractedAddresses<br/>            备用名称：dispidXmlExtractedAddresses |
| EXTRACTED_CONTACTS | 包含一个带有单个 ContactSet 元素的 XML 文档。<br/>            区域：Extracted Entities<br/>            规范名称：PidNameExtractedContacts<br/>            备用名称：dispidXmlExtractedContacts |
| EXTRACTED_EMAILS | 包含一个带有单个 EmailSet 元素的 XML 文档。<br/>            区域：Extracted Entities<br/>            规范名称：PidNameExtractedEmails<br/>            备用名称：dispidXmlExtractedEmails |
| EXTRACTED_MEETINGS | 包含一个带有单个 MeetingSet 元素的 XML 文档。<br/>            区域: 提取的实体<br/>            标准名称: PidNameExtractedMeetings<br/>            替代名称: dispidXmlExtractedMeetings |
| EXTRACTED_PHONES | 包含一个带有单个 PhoneSet 元素的 XML 文档。<br/>            区域: 提取的实体<br/>            标准名称: PidNameExtractedPhones<br/>            替代名称: dispidXmlExtractedPhones |
| EXTRACTED_TASKS | 包含一个带有单个 TaskSet 元素的 XML 文档。<br/>            区域: 提取的实体<br/>            标准名称: PidNameExtractedTasks<br/>            替代名称: dispidXmlExtractedTasks |
| EXTRACTED_URLS | 包含一个带有单个 UrlSet 元素的 XML 文档。<br/>            区域: 提取的实体<br/>            标准名称: PidNameExtractedUrls<br/>            替代名称: dispidXmlExtractedUrls |
| FROM | 指定约会或会议组织者的 SMTP 电子邮件别名。<br/>            区域: 电子邮件<br/>            标准名称: PidNameFrom<br/>            替代名称: urn:schemas:calendar:organizer |
| HEADING_PAIRS | 指定文档中哪些标题组被缩进。<br/>            区域: 通用<br/>            标准名称: PidNameHeadingPairs<br/>            替代名称: urn:schemas-microsoft-com:office:office#HeadingPairs |
| HIDDEN_COUNT | 指定附加到 Document 对象的文件的隐藏值。<br/>            区域: 通用<br/>            标准名称: PidNameHiddenCount<br/>            替代名称: urn:schemas-microsoft-com:office:office#HiddenSlides |
| HTTPMAIL_CALENDAR | 指定特定用户的 Calendar 文件夹的 URL。<br/>            区域: 通用<br/>            标准名称: PidNameHttpmailCalendar<br/>            替代名称: urn:schemas:httpmail:calendar |
| HTTPMAIL_HTML_DESCRIPTION | 指定消息的 HTML 内容。<br/>            区域: 通用<br/>            标准名称: PidNameHttpmailHtmlDescription<br/>            替代名称: urn:schemas:httpmail:htmldescription |
| HTTPMAIL_SEND_MESSAGE | 指定用于提交外发电子邮件的电子邮件提交 URI。<br/>            区域: 通用<br/>            标准名称: PidNameHttpmailSendMessage<br/>            替代名称: urn:schemas:httpmail:sendmsg |
| I_CALENDAR_RECURRENCE_DATE | 标识循环约会实例的数组。<br/>            区域: 通用<br/>            标准名称: PidNameICalendarRecurrenceDate<br/>            替代名称: urn:schemas:calendar:rdate |
| I_CALENDAR_RECURRENCE_RULE | 指定定义循环约会的模式规则。<br/>            区域: 通用<br/>            标准名称: PidNameICalendarRecurrenceRule<br/>            替代名称: urn:schemas:calendar:rrule |
| INTERNET_SUBJECT | 指定消息的主题。<br/>            区域: 电子邮件<br/>            标准名称: PidNameInternetSubject<br/>            替代名称: urn:schemas:mailheader:subject |
| 关键字 | 包含消息对象的关键字或类别。<br/>            区域：通用消息属性<br/>            规范名称：PidNameKeywords<br/>            备用名称：urn:schemas-microsoft-com:office:office#Keywords, |
| 最后作者 | 指定附加到 Document 对象的文件的最新作者。<br/>            区域：通用<br/>            规范名称：PidNameLastAuthor<br/>            备用名称：urn:schemas-microsoft-com:office:office#LastAuthor |
| 最后打印时间 | 指定文件上次打印的时间（UTC）。<br/>            区域：通用<br/>            规范名称：PidNameLastPrinted<br/>            备用名称：urn:schemas-microsoft-com:office:office#LastPrinted |
| 最后保存日期时间 | 指定文件上次保存的时间（UTC）。<br/>            区域：通用<br/>            规范名称：PidNameLastSaveDateTime<br/>            备用名称：urn:schemas-microsoft-com:office:office#LastSaved |
| 行数 | 指定附加到 Document 对象的文件中的行数。<br/>            区域：通用<br/>            规范名称：PidNameLineCount<br/>            备用名称：urn:schemas-microsoft-com:office:office#Lines |
| 链接已损坏 | 指示文档中的链接是否是最新的。<br/>            区域：通用<br/>            规范名称：PidNameLinksDirty<br/>            备用名称：urn:schemas-microsoft-com:office:office#LinksUpToDate |
| 位置 URL | 区域：日历<br/>            规范名称：PidNameLocationUrl<br/>            备用名称：urn:schemas:calendar:locationurl, LocationUrl |
| MANAGER | 指定附加到 Document 对象的文件的管理者。<br/>            区域：通用<br/>            规范名称：PidNameManager<br/>            备用名称：urn:schemas-microsoft-com:office:office#Manager |
| 多媒体剪辑计数 | 指定附加到 Document 对象的文件中的多媒体剪辑数量。<br/>            区域：通用<br/>            规范名称：PidNameMultimediaClipCount<br/>            备用名称：urn:schemas-microsoft-com:office:office#MultimediaClips |
| 注释计数 | 指定附加到 Document 对象的文件中的注释数量。<br/>            区域：通用<br/>            规范名称：PidNameNoteCount<br/>            备用名称：urn:schemas-microsoft-com:office:office#Notes |
| OMS 账户 GUID | 包含用于发送消息的 SMS 账户的 GUID。<br/>            区域：SMS<br/>            规范名称：PidNameOMSAccountGuid<br/>            备用名称： |
| OMS 移动设备型号 | 指示用于发送 SMS 或 MMS 消息的移动设备型号。<br/>            区域：SMS<br/>            规范名称：PidNameOMSMobileModel<br/>            备用名称： |
| OMS 调度时间 | 包含客户端请求服务提供商发送 SMS 或 MMS 消息的时间（UTC）。 <br/>            区域：SMS<br/>            规范名称：PidNameOMSScheduleTime<br/>            备用名称： |
| OMS_SERVICE_TYPE | 包含用于发送 SMS 或 MMS 消息的服务类型。<br/>            区域: SMS<br/>            规范名称: PidNameOMSServiceType<br/>            备用名称: |
| OMS_SOURCE_TYPE | 包含 SMS 或 MMS 消息的来源。<br/>            区域: SMS<br/>            规范名称: PidNameOMSSourceType<br/>            备用名称: |
| PAGE_COUNT | 指定附加到 Document 对象的文件的页数。<br/>            区域: Common<br/>            规范名称: PidNamePageCount<br/>            备用名称: urn:schemas-microsoft-com:office:office#Pages |
| PARAGRAPH_COUNT | 指定附加到 Document 对象的文件中的段落数。<br/>            区域: Common<br/>            规范名称: PidNameParagraphCount<br/>            备用名称: urn:schemas-microsoft-com:office:office#Paragraphs |
| PHISHING_STAMP | 指示消息是否可能是网络钓鱼。<br/>            区域: Secure Messaging Properties<br/>            规范名称: PidNamePhishingStamp<br/>            备用名称: |
| PRESENTATION_FORMAT | 指定附加到 Document 对象的文件的演示格式。<br/>            区域: Common<br/>            规范名称: PidNamePresentationFormat<br/>            备用名称: urn:schemas-microsoft-com:office:office#PresentationFormat |
| QUARANTINE_ORIGINAL_SENDER | 指定消息的原始发送者。<br/>            区域: Common<br/>            规范名称: PidNameQuarantineOriginalSender<br/>            备用名称: |
| REVISION_NUMBER | 指定附加到 Document 对象的文件的修订号。<br/>            区域: Common<br/>            规范名称: PidNameRevisionNumber<br/>            备用名称: urn:schemas-microsoft-com:office:office#Revision |
| RIGHTS_MANAGEMENT_LICENSE | 指定用于缓存受权管理的电子邮件消息的使用许可证的值。 <br/>            区域: Secure Messaging Properties<br/>            规范名称: PidNameRightsManagementLicense<br/>            备用名称: |
| SCALE | 指示图像是否需要缩放或裁剪。<br/>            区域: Common<br/>            规范名称: PidNameScale<br/>            备用名称: urn:schemas-microsoft-com:office:office#ScaleCrop |
| 安全 | 指定附加到 Document 对象的文件的安全级别。<br/>            区域: Common<br/>            规范名称: PidNameSecurity<br/>            备用名称: urn:schemas-microsoft-com:office:office#Security |
| SLIDE_COUNT | 指定附加到 Document 对象的文件中的幻灯片数量。<br/>            区域: Common<br/>            规范名称: PidNameSlideCount<br/>            备用名称: urn:schemas-microsoft-com:office:office#Slides |
| SUBJECT | 指定附加到 Document 对象的文件的主题。<br/>            区域: Common<br/>            规范名称: PidNameSubject<br/>            备用名称: urn:schemas-microsoft-com:office:office#Subject |
| TEMPLATE | 指定附加到 Document 对象的文件的模板。<br/>            区域：Common<br/>            规范名称：PidNameTemplate<br/>            备用名称：urn:schemas-microsoft-com:office:office#Template |
| THUMBNAIL | 指定表示文档的缩略图的数据显示。<br/>            区域：Common<br/>            规范名称：PidNameThumbnail<br/>            备用名称：urn:schemas-microsoft-com:office:office#ThumbNail |
| 标题 | 指定附加到 Document 对象的文件的标题。<br/>            区域：Common<br/>            规范名称：PidNameTitle<br/>            备用名称：urn:schemas-microsoft-com:office:office#Title |
| WORD_COUNT | 指定附加到 Document 对象的文件的字数。<br/>            区域：Common<br/>            规范名称：PidNameWordCount<br/>            备用名称：urn:schemas-microsoft-com:office:office#Words |
| X_CALL_ID | 包含与电话呼叫关联的唯一标识符。<br/>            区域：Unified Messaging<br/>            规范名称：PidNameXCallId<br/>            备用名称： |
| X_FAX_NUMBER_OF_PAGES | 指定表示传真消息的附件中包含的离散页数。 <br/>            区域：Unified Messaging<br/>            规范名称：PidNameXFaxNumberOfPages<br/>            备用名称： |
| X_REQUIRE_PROTECTED_PLAY_ON_PHONE | 指示客户端仅在电话上呈现该消息。<br/>            区域：Unified Messaging<br/>            规范名称：PidNameXRequireProtectedPlayOnPhone<br/>            备用名称： |
| X_SENDER_TELEPHONE_NUMBER | 包含与语音邮件消息关联的来电者电话号码。<br/>            区域：Unified Messaging<br/>            规范名称：PidNameXSenderTelephoneNumber<br/>            备用名称： |
| X_SHARING_BROWSE_URL | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidNameXSharingBrowseUrl<br/>            备用名称： |
| X_SHARING_CAPABILITIES | 包含 PidLidSharingCapabilities 属性值的字符串表示形式（第 2.237 节）。 <br/>            区域：Sharing<br/>            规范名称：PidNameXSharingCapabilities<br/>            备用名称： |
| X_SHARING_CONFIG_URL | 包含与 PidLidSharingConfigurationUrl 属性相同的值（第 2.238 节）。 <br/>            区域：Sharing<br/>            规范名称：PidNameXSharingConfigUrl<br/>            备用名称： |
| X_SHARING_EXENDED_CAPS | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：Sharing<br/>            规范名称：PidNameXSharingExendedCaps<br/>            备用名称： |
| X_SHARING_FLAVOR | 包含 PidLidSharingFlavor 属性值的十六进制字符串表示形式（第 2.245 节）。 <br/>            区域：Sharing<br/>            规范名称：PidNameXSharingFlavor<br/>            备用名称： |
| X_SHARING_INSTANCE_GUID | 包含一个无论客户端生成何种值，服务器都会忽略的值。<br/>            区域：共享<br/>            规范名称：PidNameXSharingInstanceGuid<br/>            备用名称： |
| X_SHARING_LOCAL_TYPE | 包含与 PidLidSharingLocalType 属性相同的值（第 2.259 节）。<br/>            区域：共享<br/>            规范名称：PidNameXSharingLocalType<br/>            备用名称： |
| X_SHARING_PROVIDER_GUID | 包含 PidLidSharingProviderGuid 属性值的十六进制字符串表示（第 2.266 节）。 <br/>            区域：共享<br/>            规范名称：PidNameXSharingProviderGuid<br/>            备用名称： |
| X_SHARING_PROVIDER_NAME | 包含与 PidLidSharingProviderName 属性相同的值（第 2.267 节）。 <br/>            区域：共享<br/>            规范名称：PidNameXSharingProviderName<br/>            备用名称： |
| X_SHARING_PROVIDER_URL | 包含与 PidLidSharingProviderUrl 属性相同的值（第 2.268 节）。<br/>            区域：共享<br/>            规范名称：PidNameXSharingProviderUrl<br/>            备用名称： |
| X_SHARING_REMOTE_NAME | 包含与 PidLidSharingRemoteName 属性相同的值（第 2.277 节）。<br/>            区域：共享<br/>            规范名称：PidNameXSharingRemoteName<br/>            备用名称： |
| X_SHARING_REMOTE_PATH | 包含一个无论客户端生成何种值，服务器都会忽略的值。 <br/>            区域：共享<br/>            规范名称：PidNameXSharingRemotePath<br/>            备用名称： |
| X_SHARING_REMOTE_STORE_UID | 包含与 PidLidSharingRemoteStoreUid 属性相同的值（第 2.282 节）。 <br/>            区域：共享<br/>            规范名称：PidNameXSharingRemoteStoreUid<br/>            备用名称： |
| X_SHARING_REMOTE_TYPE | 包含与 PidLidSharingRemoteType 属性相同的值（第 2.281 节）。<br/>            区域：共享<br/>            规范名称：PidNameXSharingRemoteType<br/>            备用名称： |
| X_SHARING_REMOTE_UID | 包含与 PidLidSharingRemoteUid 属性相同的值（第 2.282 节）。<br/>            区域：共享<br/>            规范名称：PidNameXSharingRemoteUid<br/>            备用名称： |
| X_VOICE_MESSAGE_ATTACHMENT_ORDER | 包含要作为消息一部分播放的音频文件附件名称列表，顺序为相反顺序。 <br/>            区域：统一消息<br/>            规范名称：PidNameXVoiceMessageAttachmentOrder<br/>            备用名称： |
| X_VOICE_MESSAGE_DURATION | 指定附加音频消息的时长（秒）。<br/>            区域：统一消息<br/>            规范名称：PidNameXVoiceMessageDuration<br/>            备用名称： |
| X_VOICE_MESSAGE_SENDER_NAME | 包含通过语音网络来电显示系统提供的、留下附加语音消息的呼叫者姓名。 <br/>            区域：统一消息<br/>            规范名称：PidNameXVoiceMessageSenderName<br/>            备用名称： |
| ACCESS | 指示客户端可用于该对象的操作。<br/>            区域: Access Control Properties<br/>            规范名称: PidTagAccess<br/>            别名: PR_ACCESS, ptagAccess |
| ACCESS_CONTROL_LIST_DATA | 包含文件夹的权限列表。<br/>            区域: Access Control Properties<br/>            规范名称: PidTagAccessControlListData<br/>            别名: PR_ACL_DATA, ptagACLData |
| ACCESS_LEVEL | 指示客户端对该对象的访问级别。<br/>            区域: Access Control Properties<br/>            规范名称: PidTagAccessLevel<br/>            别名: PR_ACCESS_LEVEL, ptagAccessLevel |
| ACCOUNT | 包含地址簿对象的别名，即可用于标识该对象的替代名称。 <br/>            区域: Address Book<br/>            规范名称: PidTagAccount<br/>            别名: PR_ACCOUNT, PR_ACCOUNT_A, PR_ACCOUNT_W, urn:schemas:contacts:account |
| ADDITIONAL_REN_ENTRY_IDS | 包含与冲突、同步问题、本地故障、服务器故障、垃圾邮件和垃圾信息相关的多个特殊文件夹的索引条目 ID。 <br/>            区域: Outlook Application<br/>            规范名称: PidTagAdditionalRenEntryIds<br/>            别名: PR_ADDITIONAL_REN_ENTRYIDS, ptagAdditionalRenEntryIds |
| ADDITIONAL_REN_ENTRY_IDS_EX | 包含一个块数组，用于指定多个特殊文件夹的 EntryID。<br/>            区域: Outlook Application<br/>            规范名称: PidTagAdditionalRenEntryIdsEx<br/>            别名: PR_ADDITIONAL_REN_ENTRYIDS_EX, ptagAdditionalRenEntryIdsEx |
| ADDRESS_BOOK_AUTHORIZED_SENDERS | 指示收件人是否存在投递限制。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookAuthorizedSenders<br/>            别名: PR_EMS_AB_AUTH_ORIG |
| ADDRESS_BOOK_CONTAINER_ID | 包含 NSPI 服务器上容器的 ID。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookContainerId<br/>            别名: PR_EMS_AB_CONTAINERID |
| ADDRESS_BOOK_DELIVERY_CONTENT_LENGTH | 指定收件人可接收的消息的最大大小（字节）。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookDeliveryContentLength<br/>            别名: PR_EMS_AB_DELIV_CONT_LENGTH |
| ADDRESS_BOOK_DISPLAY_NAME_PRINTABLE | 包含显示名称的可打印字符串版本。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookDisplayNamePrintable<br/>            别名: PR_EMS_AB_DISPLAY_NAME_PRINTABLE, ptagSimpleDisplayName |
| ADDRESS_BOOK_DISPLAY_TYPE_EXTENDED | 包含一个值，指示如何在表格中或在消息的收件人列表中显示地址簿对象。 <br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookDisplayTypeExtended<br/>            别名: PR_EMS_AB_DISPLAY_TYPE_EX |
| ADDRESS_BOOK_DISTRIBUTION_LIST_EXTERNAL_MEMBER_COUNT | 包含分发列表中外部收件人的数量。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookDistributionListExternalMemberCount<br/>            别名: PR_EMS_AB_DL_EXTERNAL_MEMBER_COUNT |
| ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_COUNT | 包含分发列表中收件人的总数。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookDistributionListMemberCount<br/>            别名: PR_EMS_AB_DL_TOTAL_MEMBER_COUNT |
| ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_ACCEPTED | 指示收件人存在投递限制。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookDistributionListMemberSubmitAccepted<br/>            别名: PR_EMS_AB_DL_MEM_SUBMIT_PERMS_BL_O |
| ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_REJECTED | 指示收件人存在投递限制。<br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookDistributionListMemberSubmitRejected<br/>            备用名称：PR_EMS_AB_DL_MEM_SUBMIT_PERMS |
| ADDRESS_BOOK_DISTRIBUTION_LIST_REJECT_MESSAGES_FROM_DL_MEMBERS | 指示收件人存在投递限制。<br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookDistributionListRejectMessagesFromDLMembers<br/>            备用名称：PR_EMS_AB_DL_MEM_REJECT_PERMS |
| ADDRESS_BOOK_ENTRY_ID | 包含指向公共文件夹的目录对象的名称服务 EntryID。<br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookEntryId<br/>            备用名称：PR_ADDRESS_BOOK_ENTRYID, ptagAddressBookEntryId |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE1 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute1<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_1, PR_EMS_AB_EXTENSION_ATTRIBUTE_1_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_1_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE10 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute10<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_10, PR_EMS_AB_EXTENSION_ATTRIBUTE_10_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_10_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE11 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute11<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_11, PR_EMS_AB_EXTENSION_ATTRIBUTE_11_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_11_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE12 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute12<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_12, PR_EMS_AB_EXTENSION_ATTRIBUTE_12_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_12_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE13 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute13<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_13, PR_EMS_AB_EXTENSION_ATTRIBUTE_13_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_13_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE14 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute14<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_14, PR_EMS_AB_EXTENSION_ATTRIBUTE_14_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_14_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE15 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute15<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_15, PR_EMS_AB_EXTENSION_ATTRIBUTE_15_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_15_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE2 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute2<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_2, PR_EMS_AB_EXTENSION_ATTRIBUTE_2_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_2_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE3 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域：地址簿<br/>            规范名称：PidTagAddressBookExtensionAttribute3<br/>            备用名称：PR_EMS_AB_EXTENSION_ATTRIBUTE_3, PR_EMS_AB_EXTENSION_ATTRIBUTE_3_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_3_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE4 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookExtensionAttribute4<br/>            备用名称: PR_EMS_AB_EXTENSION_ATTRIBUTE_4, PR_EMS_AB_EXTENSION_ATTRIBUTE_4_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_4_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE5 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookExtensionAttribute5<br/>            备用名称: PR_EMS_AB_EXTENSION_ATTRIBUTE_5, PR_EMS_AB_EXTENSION_ATTRIBUTE_5_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_5_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE6 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookExtensionAttribute6<br/>            备用名称: PR_EMS_AB_EXTENSION_ATTRIBUTE_6, PR_EMS_AB_EXTENSION_ATTRIBUTE_6_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_6_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE7 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookExtensionAttribute7<br/>            备用名称: PR_EMS_AB_EXTENSION_ATTRIBUTE_7, PR_EMS_AB_EXTENSION_ATTRIBUTE_7_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_7_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE8 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookExtensionAttribute8<br/>            备用名称: PR_EMS_AB_EXTENSION_ATTRIBUTE_8, PR_EMS_AB_EXTENSION_ATTRIBUTE_8_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_8_W |
| ADDRESS_BOOK_EXTENSION_ATTRIBUTE9 | 包含由修改显示模板的组织定义并填充的自定义值。 <br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookExtensionAttribute9<br/>            备用名称: PR_EMS_AB_EXTENSION_ATTRIBUTE_9, PR_EMS_AB_EXTENSION_ATTRIBUTE_9_A, PR_EMS_AB_EXTENSION_ATTRIBUTE_9_W |
| ADDRESS_BOOK_FOLDER_PATHNAME | 此属性已弃用，应予以忽略。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookFolderPathname<br/>            备用名称: PR_EMS_AB_FOLDER_PATHNAME, PR_EMS_AB_FOLDER_PATHNAME_A, PR_EMS_AB_FOLDER_PATHNAME_W |
| ADDRESS_BOOK_HIERARCHICAL_CHILD_DEPARTMENTS | 包含部门层次结构中的子部门。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookHierarchicalChildDepartments<br/>            备用名称: PR_EMS_AB_HAB_CHILD_DEPARTMENTS |
| ADDRESS_BOOK_HIERARCHICAL_DEPARTMENT_MEMBERS | 包含属于此部门的所有邮件用户。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookHierarchicalDepartmentMembers<br/>            备用名称: PR_EMS_AB_HAB_DEPARTMENT_MEMBERS |
| ADDRESS_BOOK_HIERARCHICAL_IS_HIERARCHICAL_GROUP | 指示该分发列表是否代表部门组。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookHierarchicalIsHierarchicalGroup<br/>            备用名称: PR_EMS_AB_HAB_IS_HIERARCHICAL_GROUP, PR_EMS_AB_IS_ORGANIZATIONAL |
| ADDRESS_BOOK_HIERARCHICAL_PARENT_DEPARTMENT | 包含此部门所属的所有上级部门。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookHierarchicalParentDepartment<br/>            备用名称: PR_EMS_AB_HAB_PARENT_DEPARTMENT |
| ADDRESS_BOOK_HIERARCHICAL_ROOT_DEPARTMENT | 包含组织部门层次结构中根部门对象或根部门组的可分辨名称 (DN)。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookHierarchicalRootDepartment<br/>            备用名称: PR_EMS_AB_HAB_ROOT_DEPARTMENT |
| ADDRESS_BOOK_HIERARCHICAL_SHOW_IN_DEPARTMENTS | 列出邮件用户所属的所有部门对象。<br/>            区域: 地址簿<br/>            规范名称: PidTagAddressBookHierarchicalShowInDepartments<br/>            备用名称: PR_EMS_AB_HAB_SHOW_IN_DEPARTMENTS |
| ADDRESS_BOOK_HOME_MESSAGE_DATABASE | 包含以 X500 DN 格式表示的 DN。此属性从 PtypString8 返回。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookHomeMessageDatabase<br/>            替代名称: PR_EMS_AB_HOME_MDB, PR_EMS_AB_HOME_MDB_A, PR_EMS_AB_HOME_MDB_W |
| ADDRESS_BOOK_IS_MASTER | 如果可以在该容器中创建地址簿对象，则包含布尔值 TRUE；否则为 FALSE。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookIsMaster<br/>            替代名称: PR_EMS_AB_IS_MASTER |
| ADDRESS_BOOK_IS_MEMBER_OF_DISTRIBUTION_LIST | 列出对象所属的所有分发列表。此属性从 NSPI 服务器返回为 PtypEmbeddedTable。否则，数据类型为 PtypString8。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookIsMemberOfDistributionList<br/>            替代名称: PR_EMS_AB_IS_MEMBER_OF_DL, PR_EMS_AB_IS_MEMBER_OF_DL_A, PR_EMS_AB_IS_MEMBER_OF_DL_W |
| ADDRESS_BOOK_MANAGE_DISTRIBUTION_LIST | 包含用于分发列表显示模板的信息。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookManageDistributionList<br/>            替代名称: PR_EMS_AB_MANAGE_DL |
| ADDRESS_BOOK_MANAGER | 包含引用邮件用户经理的单行记录。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookManager<br/>            替代名称: PR_EMS_AB_MANAGER, PR_EMS_AB_MANAGER_A, PR_EMS_AB_MANAGER_W |
| ADDRESS_BOOK_MANAGER_DISTINGUISHED_NAME | 包含邮件用户经理的 DN。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookManagerDistinguishedName<br/>            替代名称: PR_EMS_AB_MANAGER_T |
| ADDRESS_BOOK_MEMBER | 包含分发列表的成员。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookMember<br/>            替代名称: PR_EMS_AB_MEMBER, PR_EMS_AB_MEMBER_A, PR_EMS_AB_MEMBER_W |
| ADDRESS_BOOK_MESSAGE_ID | 包含本地站点离线地址簿公共文件夹中第一条消息的短期消息 ID (MID)（[MS-OXCDATA] 第 2.2.1.2 节）。<br/>            区域: ProviderDefinedNonTransmittable<br/>            规范名称: PidTagAddressBookMessageId<br/>            替代名称: ptagAddrbookMID |
| ADDRESS_BOOK_MODERATION_ENABLED | 指示是否为邮件用户或分发列表启用了审核。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookModerationEnabled<br/>            替代名称: PR_EMS_AB_ENABLE_MODERATION |
| ADDRESS_BOOK_NETWORK_ADDRESS | 包含网络中各传输层使用的服务器已知名称列表。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookNetworkAddress<br/>            替代名称: PR_EMS_AB_NETWORK_ADDRESS, PR_EMS_AB_NETWORK_ADDRESS_A, PR_EMS_AB_NETWORK_ADDRESS_W |
| ADDRESS_BOOK_OBJECT_DISTINGUISHED_NAME | 包含地址簿对象的 DN。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookObjectDistinguishedName<br/>            替代名称: PR_EMS_AB_OBJ_DIST_NAME, PR_EMS_AB_OBJ_DIST_NAME_A, PR_EMS_AB_OBJ_DIST_NAME_W |
| ADDRESS_BOOK_OBJECT_GUID | 包含标识地址簿对象的 GUID。<br/>            区域: Address Book<br/>            规范名称: PidTagAddressBookObjectGuid<br/>            替代名称: PR_EMS_AB_OBJECT_GUID |
| ADDRESS_BOOK_ORGANIZATIONAL_UNIT_ROOT_DISTINGUISHED_NAME | 包含邮件用户组织的组织对象的 DN。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookOrganizationalUnitRootDistinguishedName<br/>            替代名称: PR_EMS_AB_ORG_UNIT_ROOT_DN, msExchOURoot |
| ADDRESS_BOOK_OWNER | 包含一行引用分发列表所有者的记录。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookOwner<br/>            替代名称: PR_EMS_AB_OWNER_O |
| ADDRESS_BOOK_OWNER_BACK_LINK | 包含由邮件用户拥有的分发列表的列表。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookOwnerBackLink<br/>            替代名称: PR_EMS_AB_OWNER_BL_O |
| ADDRESS_BOOK_PARENT_ENTRY_ID | 包含地址簿容器层次结构中父容器的 EntryID。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookParentEntryId<br/>            替代名称: PR_EMS_AB_PARENT_ENTRYID |
| ADDRESS_BOOK_PHONETIC_COMPANY_NAME | 包含 PidTagCompanyName 属性（第 2.630 节）的音标表示。 <br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookPhoneticCompanyName<br/>            替代名称: PR_EMS_AB_PHONETIC_COMPANY_NAME, PR_EMS_AB_PHONETIC_COMPANY_NAME_A, PR_EMS_AB_PHONETIC_COMPANY_NAME_W |
| ADDRESS_BOOK_PHONETIC_DEPARTMENT_NAME | 包含 PidTagDepartmentName 属性（第 2.663 节）的音标表示。 <br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookPhoneticDepartmentName<br/>            替代名称: PR_EMS_AB_PHONETIC_DEPARTMENT_NAME, PR_EMS_AB_PHONETIC_DEPARTMENT_NAME_A, PR_EMS_AB_PHONETIC_DEPARTMENT_NAME_W |
| ADDRESS_BOOK_PHONETIC_DISPLAY_NAME | 包含 PidTagDisplayName 属性（第 2.667 节）的音标表示。 <br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookPhoneticDisplayName<br/>            替代名称: PR_EMS_AB_PHONETIC_DISPLAY_NAME, PR_EMS_AB_PHONETIC_DISPLAY_NAME_A, PR_EMS_AB_PHONETIC_DISPLAY_NAME_W |
| ADDRESS_BOOK_PHONETIC_GIVEN_NAME | 包含 PidTagGivenName 属性（第 2.705 节）的音标表示。 <br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookPhoneticGivenName<br/>            替代名称: PR_EMS_AB_PHONETIC_GIVEN_NAME, PR_EMS_AB_PHONETIC_GIVEN_NAME_A, PR_EMS_AB_PHONETIC_GIVEN_NAME_W |
| ADDRESS_BOOK_PHONETIC_SURNAME | 包含 PidTagSurname 属性（第 2.1026 节）的音标表示。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookPhoneticSurname<br/>            替代名称: PR_EMS_AB_PHONETIC_SURNAME, PR_EMS_AB_PHONETIC_SURNAME_A, PR_EMS_AB_PHONETIC_SURNAME_W |
| ADDRESS_BOOK_PROXY_ADDRESSES | 包含地址簿对象的备用电子邮件地址。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookProxyAddresses<br/>            替代名称: PR_EMS_AB_PROXY_ADDRESSES, PR_EMS_AB_PROXY_ADDRESSES_A, PR_EMS_AB_PROXY_ADDRESSES_W |
| ADDRESS_BOOK_PUBLIC_DELEGATES | 包含被允许代表邮箱所有者发送电子邮件的邮件用户列表。 <br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookPublicDelegates<br/>            替代名称: PR_EMS_AB_PUBLIC_DELEGATES, PR_EMS_AB_PUBLIC_DELEGATES_A, PR_EMS_AB_PUBLIC_DELEGATES_W |
| ADDRESS_BOOK_REPORTS | 列出所有邮件用户的直接下属。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookReports<br/>            替代名称: PR_EMS_AB_REPORTS, PR_EMS_AB_REPORTS_A, PR_EMS_AB_REPORTS_W |
| ADDRESS_BOOK_ROOM_CAPACITY | 包含房间的最大容纳人数。<br/>            区域: 地址簿<br/>            标准名称: PidTagAddressBookRoomCapacity<br/>            替代名称: PR_EMS_AB_ROOM_CAPACITY |
| ADDRESS_BOOK_ROOM_CONTAINERS | 包含一个 DN 列表，这些 DN 表示保存资源对象（如会议室和设备）的地址簿容器。 <br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookRoomContainers<br/>            Alternate names: PR_EMS_AB_ROOM_CONTAINERS, PR_EMS_AB_ROOM_CONTAINERS_A, PR_EMS_AB_ROOM_CONTAINERS_W |
| ADDRESS_BOOK_ROOM_DESCRIPTION | 包含资源对象的描述。<br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookRoomDescription<br/>            Alternate names: PR_EMS_AB_ROOM_DESCRIPTION, PR_EMS_AB_ROOM_DESCRIPTION_A, PR_EMS_AB_ROOM_DESCRIPTION_W |
| ADDRESS_BOOK_SENDER_HINT_TRANSLATIONS | 包含默认邮件提示的区域标识符和翻译。<br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookSenderHintTranslations<br/>            Alternate names: PR_EMS_AB_DL_SENDER_HINT_TRANSLATIONS_W |
| ADDRESS_BOOK_SENIORITY_INDEX | 包含一个有符号整数，指定地址簿对象组的资历顺序，值越大表示成员资历越高。 <br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookSeniorityIndex<br/>            Alternate names: |
| ADDRESS_BOOK_TARGET_ADDRESS | 包含地址簿对象的外部系统电子邮件地址。<br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookTargetAddress<br/>            Alternate names: PR_EMS_AB_TARGET_ADDRESS, PR_EMS_AB_TARGET_ADDRESS_A, PR_EMS_AB_TARGET_ADDRESS_W |
| ADDRESS_BOOK_UNAUTHORIZED_SENDERS | 指示收件人是否存在投递限制。<br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookUnauthorizedSenders<br/>            Alternate names: PR_EMS_AB_UNAUTH_ORIG |
| ADDRESS_BOOK_X509_CERTIFICATE | 包含邮件用户的 ASN_1 DER 编码 X.509 证书。<br/>            Area: 地址簿<br/>            Canonical name: PidTagAddressBookX509Certificate<br/>            Alternate names: PR_EMS_AB_X509_CERT |
| ADDRESS_TYPE | 包含消息对象的电子邮件地址类型。<br/>            Area: 地址属性<br/>            Canonical name: PidTagAddressType<br/>            Alternate names: PR_ADDRTYPE, PR_ADDRTYPE_A, ptagAddrType, PR_ADDRTYPE_W |
| ALTERNATE_RECIPIENT_ALLOWED | Specifies whether the sender permits the message to be auto-forwarded.<br/>            Area: Address Properties<br/>            Canonical name: PidTagAlternateRecipientAllowed<br/>            Alternate names: PR_ALTERNATE_RECIPIENT_ALLOWED, ptagAlternateRecipientAllowed |
| ANR | Contains a filter value used in ambiguous name resolution.<br/>            Area: Address Book<br/>            Canonical name: PidTagAnr<br/>            Alternate names: PR_ANR, PR_ANR_A, PR_ANR_W |
| ARCHIVE_DATE | 指定以 UTC 为单位的日期，超过该日期后服务器会归档消息对象。<br/>            Area: 归档<br/>            Canonical name: PidTagArchiveDate<br/>            Alternate names: PR_ARCHIVE_DATE, ptagArchiveDate |
| ARCHIVE_PERIOD | 指定消息对象可以保持未归档的天数。<br/>            Area: 归档<br/>            Canonical name: PidTagArchivePeriod<br/>            Alternate names: PR_ARCHIVE_PERIOD, ptagArchivePeriod |
| ARCHIVE_TAG | 指定归档标签的 GUID。<br/>            Area: 归档<br/>            Canonical name: PidTagArchiveTag<br/>            Alternate names: PR_ARCHIVE_TAG, ptagArchiveTag |
| ASSISTANT | Contains the name of the mail user's administrative assistant.<br/>            Area: Address Properties<br/>            Canonical name: PidTagAssistant<br/>            Alternate names: PR_ASSISTANT, PR_ASSISTANT_A, PR_ASSISTANT_W, |
| ASSISTANT_TELEPHONE_NUMBER | 包含邮件用户行政助理的电话号码。<br/>            区域：地址属性<br/>            规范名称：PidTagAssistantTelephoneNumber<br/>            别名：PR_ASSISTANT_TELEPHONE_NUMBER, PR_ASSISTANT_TELEPHONE_NUMBER_A, |
| ASSOCIATED | 指定正在同步的消息是否为 FAI 消息。<br/>            区域：同步<br/>            规范名称：PidTagAssociated<br/>            别名：ptagAssociated |
| ATTACH_ADDITIONAL_INFORMATION | 包含附件编码信息。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachAdditionalInformation<br/>            别名：PR_ATTACH_ADDITIONAL_INFO |
| ATTACH_CONTENT_BASE | 包含相对 URI 的基准。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachContentBase<br/>            别名： |
| ATTACH_CONTENT_ID | 包含唯一对应于 Message 对象的内容标识符，匹配相应的<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachContentId<br/>            别名：PR_ATTACH_CONTENT_ID, PR_ATTACH_CONTENT_ID_A, PR_ATTACH_CONTENT_ID_W |
| ATTACH_CONTENT_LOCATION | 包含相对或完整的 URI，匹配 Message 对象的 HTML 正文中相应的引用。 <br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachContentLocation<br/>            别名：PR_ATTACH_CONTENT_LOCATION, PR_ATTACH_CONTENT_LOCATION_A, PR_ATTACH_CONTENT_LOCATION_W |
| ATTACH_DATA_BINARY | 包含要附加的文件内容。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachDataBinary<br/>            别名：PR_ATTACH_DATA_BIN, ptagAttachDataBin |
| ATTACH_DATA_OBJECT | 包含以特定应用程序格式的附件对象的二进制表示。 <br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachDataObject<br/>            别名：PR_ATTACH_DATA_OBJ, ptagAttachDataObj |
| ATTACH_ENCODING | 包含关于附件对象的编码信息。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachEncoding<br/>            别名：PR_ATTACH_ENCODING |
| ATTACH_EXTENSION | 包含指示附件文档类型的文件扩展名。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachExtension<br/>            别名：PR_ATTACH_EXTENSION, PR_ATTACH_EXTENSION_A, PR_ATTACH_EXTENSION_W |
| ATTACH_FILENAME | 包含 PidTagAttachLongFilename 属性的 8.3 名称（第 2.586 节）。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachFilename<br/>            别名：PR_ATTACH_FILENAME, PR_ATTACH_FILENAME_A, ptagAttachFilename, PR_ATTACH_FILENAME_W |
| ATTACH_FLAGS | 指示在渲染数据时哪些正文格式可能引用此附件。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachFlags<br/>            别名：PR_ATTACH_FLAGS |
| ATTACH_LONG_FILENAME | 包含附件对象的完整文件名和扩展名。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachLongFilename<br/>            别名：PR_ATTACH_LONG_FILENAME, PR_ATTACH_LONG_FILENAME_A, |
| ATTACH_LONG_PATHNAME | 包含带扩展名的完整限定路径和文件名。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachLongPathname<br/>            别名：PR_ATTACH_LONG_PATHNAME, PR_ATTACH_LONG_PATHNAME_A, ptagAttachLongPathname, PR_ATTACH_LONG_PATHNAME_W |
| ATTACHMENT_CONTACT_PHOTO | 指示已将联系人照片附件附加到联系人对象。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachmentContactPhoto<br/>            别名：PR_ATTACHMENT_CONTACTPHOTO |
| ATTACHMENT_FLAGS | 指示对附件对象的特殊处理。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachmentFlags<br/>            别名：PR_ATTACHMENT_FLAGS, ptagAttachmentFlags |
| ATTACHMENT_HIDDEN | 指示附件对象是否对最终用户隐藏。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachmentHidden<br/>            别名：PR_ATTACHMENT_HIDDEN |
| ATTACHMENT_LINK_ID | 包含附件所链接的 Message 对象的类型。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachmentLinkId<br/>            别名：PR_ATTACHMENT_LINKID, ptagAttachmentLinkId |
| 附加_方法 | 表示访问附件内容的方式。<br/>            区域：消息附件属性<br/>            规范名称：PidTagAttachMethod<br/>            别名：PR_ATTACH_METHOD, ptagAttachMethod |
| 附加_MIME_标签 | 包含一个 content-type MIME 标头。<br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachMimeTag<br/>            Alternate names: PR_ATTACH_MIME_TAG, PR_ATTACH_MIME_TAG_A, PR_ATTACH_MIME_TAG_W |
| ATTACH_NUMBER | 标识其 Message 对象中的 Attachment 对象。<br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachNumber<br/>            Alternate names: PR_ATTACH_NUM, ptagAttachNum |
| 附加_路径名 | 包含 PidTagAttachLongPathname 属性的 8.3 名称（第 2.587 节）。<br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachPathname<br/>            Alternate names: PR_ATTACH_PATHNAME, PR_ATTACH_PATHNAME_A, ptagAttachPathname, PR_ATTACH_PATHNAME_W |
| ATTACH_PAYLOAD_CLASS | 包含能够显示消息内容的对象的类名。<br/>            Area: Outlook Application<br/>            Canonical name: PidTagAttachPayloadClass<br/>            Alternate names: PR_ATTACH_PAYLOAD_CLASS, PR_ATTACH_PAYLOAD_CLASS_A, PR_ATTACH_PAYLOAD_CLASS_W, ptagAttachPayloadClass |
| ATTACH_PAYLOAD_PROVIDER_GUID_STRING | 包含能够显示消息内容的软件组件的 GUID。 <br/>            Area: Outlook Application<br/>            Canonical name: PidTagAttachPayloadProviderGuidString<br/>            Alternate names: PR_ATTACH_PAYLOAD_PROV_GUID_STR, PR_ATTACH_PAYLOAD_PROV_GUID_STR_A, PR_ATTACH_PAYLOAD_PROV_GUID_STR_W |
| 附加_渲染 | 为 Attachment 对象包含一个 Windows Metafile，参见 [MS-WMF]。<br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachRendering<br/>            Alternate names: PR_ATTACH_RENDERING, ptagAttachRendering |
| 附加_大小 | 包含服务器上 Attachment 对象占用的大小（字节）。<br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachSize<br/>            Alternate names: PR_ATTACH_SIZE, ptagAttachSize |
| 附加_标签 | 包含提供 Attachment 对象数据的应用程序的标识信息。 <br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachTag<br/>            Alternate names: PR_ATTACH_TAG |
| 附加_传输_名称 | 包含附件文件的名称，已修改以便与 TNEF 消息关联。 <br/>            Area: Message Attachment Properties<br/>            Canonical name: PidTagAttachTransportName<br/>            Alternate names: PR_ATTACH_TRANSPORT_NAME, PR_ATTACH_TRANSPORT_NAME_A, PR_ATTACH_TRANSPORT_NAME_W |
| ATTRIBUTE_HIDDEN | 指定文件夹的隐藏或显示状态。<br/>            Area: Access Control Properties<br/>            Canonical name: PidTagAttributeHidden<br/>            Alternate names: PR_ATTR_HIDDEN, ptagAttrHidden, DAV:ishidden |
| ATTRIBUTE_READ_ONLY | 指示项目是否可以被修改或删除。<br/>            Area: Access Control Properties<br/>            Canonical name: PidTagAttributeReadOnly<br/>            Alternate names: PR_ATTR_READONLY, ptagAttrReadonly, DAV:isreadonly |
| 自动_转发_注释 | 包含自动生成的消息中包含的文本。<br/>            Area: General Report Properties<br/>            Canonical name: PidTagAutoForwardComment<br/>            Alternate names: PR_AUTO_FORWARD_COMMENT, PR_AUTO_FORWARD_COMMENT_A, PR_AUTO_FORWARD_COMMENT_W |
| 已_自动_转发 | 指示 Message 对象已被自动生成或自动转发。 <br/>            Area: General Report Properties<br/>            Canonical name: PidTagAutoForwarded<br/>            Alternate names: PR_AUTO_FORWARDED, ptagAutoForwarded |
| 自动响应抑制 | 指定客户端或服务器应用程序是否应停止对该消息发送自动回复。 <br/>            Area: Email<br/>            Canonical name: PidTagAutoResponseSuppress<br/>            Alternate names: PR_AUTO_RESPONSE_SUPPRESS, ptagAutoResponseSuppress |
| 生日 | 包含邮件用户生日的日期（午夜时分）。<br/>            Area: Contact Properties<br/>            Canonical name: PidTagBirthday<br/>            Alternate names: PR_BIRTHDAY, urn:schemas:contacts:bday |
| BLOCK_STATUS | 指示用户在消息正文中查看外部内容（如 HTTP 服务器上的图像链接）的偏好。 <br/>            Area: Secure Messaging Properties<br/>            Canonical name: PidTagBlockStatus<br/>            Alternate names: PR_BLOCK_STATUS, ptagBlockStatus |
| 正文 | 包含纯文本格式的消息正文。<br/>            Area: General Message Properties<br/>            Canonical name: PidTagBody<br/>            Alternate names: PR_BODY, PR_BODY_A, ptagBody, PR_BODY_W, |
| BODY_CONTENT_ID | 包含对应当前消息正文的 GUID。<br/>            Area: Exchange<br/>            Canonical name: PidTagBodyContentId<br/>            Alternate names: PR_BODY_CONTENT_ID, PR_BODY_CONTENT_ID_A, PR_BODY_CONTENT_ID_W |
| BODY_CONTENT_LOCATION | 包含一个全局唯一的 Uniform Resource Identifier (URI)，用作当前消息正文的标签。 <br/>            区域: MIME 属性<br/>            标准名称: PidTagBodyContentLocation<br/>            替代名称: PR_BODY_CONTENT_LOCATION, PR_BODY_CONTENT_LOCATION_A, PR_BODY_CONTENT_LOCATION_W |
| BODY_HTML | 包含 Message 对象的 HTML 正文。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagBodyHtml<br/>            替代名称: PR_BODY_HTML, PR_BODY_HTML_A, ptagBodyHtml, PR_BODY_HTML_W |
| BUSINESS_2_TELEPHONE_NUMBER | 包含用户在工作场所的第二个电话号码。<br/>            区域: 联系人属性<br/>            标准名称: PidTagBusiness2TelephoneNumber<br/>            替代名称: \"PR_BUSINESS2_TELEPHONE_NUMBER, PR_BUSINESS2_TELEPHONE_NUMBER_A, PR_BUSINESS2_TELEPHONE_NUMBER_W, PR_OFFICE2_TELEPHONE_NUMBER, |
| BUSINESS_2_TELEPHONE_NUMBERS | 包含用户在工作场所的第二组电话号码。<br/>            区域: 联系人属性<br/>            标准名称: PidTagBusiness2TelephoneNumbers<br/>            替代名称: PR_BUSINESS2_TELEPHONE_NUMBER_A_MV |
| 企业传真号码 | 包含用户工作传真机的电话号码。<br/>            区域: 联系人属性<br/>            标准名称: PidTagBusinessFaxNumber<br/>            替代名称: PR_BUSINESS_FAX_NUMBER, PR_BUSINESS_FAX_NUMBER_A, |
| 业务_主页 | 包含用户工作主页的 URL。<br/>            区域: 联系人属性<br/>            标准名称: PidTagBusinessHomePage<br/>            替代名称: PR_BUSINESS_HOME_PAGE, PR_BUSINESS_HOME_PAGE_A, PR_BUSINESS_HOME_PAGE_W, |
| 业务_电话号码 | 包含用户工作场所的主要电话号码。<br/>            区域: 联系人属性<br/>            标准名称: PidTagBusinessTelephoneNumber<br/>            替代名称: PR_BUSINESS_TELEPHONE_NUMBER, PR_BUSINESS_TELEPHONE_NUMBER_A, PR_BUSINESS_TELEPHONE_NUMBER_W, PR_OFFICE_TELEPHONE_NUMBER, |
| 回拨_电话号码 | 包含用于联系用户的电话号码。<br/>            区域: 联系人属性<br/>            标准名称: PidTagCallbackTelephoneNumber<br/>            替代名称: PR_CALLBACK_TELEPHONE_NUMBER, PR_CALLBACK_TELEPHONE_NUMBER_A, |
| CALL_ID | 包含与电话呼叫关联的唯一标识符。<br/>            区域: 统一消息<br/>            标准名称: PidTagCallId<br/>            替代名称: InternalSchemaCallID |
| 汽车_电话号码 | 包含用户的车载电话号码。<br/>            区域: 联系人属性<br/>            标准名称: PidTagCarTelephoneNumber<br/>            替代名称: PR_CAR_TELEPHONE_NUMBER, PR_CAR_TELEPHONE_NUMBER_A, |
| CDO_RECURRENCEID | 标识循环约会的特定实例。<br/>            区域: Exchange<br/>            标准名称: PidTagCdoRecurrenceid<br/>            替代名称: PR_CDO_RECURRENCEID, urn:schemas:calendar:recurrenceid |
| 更改键 | 包含标识对象最近更改的结构。<br/>            区域: 历史属性<br/>            标准名称: PidTagChangeKey<br/>            替代名称: PR_CHANGE_KEY |
| CHANGE_NUMBER | 包含标识当前正在同步的消息或文件夹最近更改的结构。 <br/>            区域: 同步<br/>            标准名称: PidTagChangeNumber<br/>            替代名称: ptagCn |
| 儿童姓名 | 指定联系人子项的名称。<br/>            区域: 联系人属性<br/>            标准名称: PidTagChildrensNames<br/>            替代名称: PR_CHILDRENS_NAMES, PR_CHILDRENS_NAMES_A, PR_CHILDRENS_NAMES_W, |
| 客户端操作 | 指定客户端在消息上需要执行的操作。<br/>            区域: 服务器端规则属性<br/>            标准名称: PidTagClientActions<br/>            替代名称: PR_CLIENT_ACTIONS, ptagClientActions |
| 客户_提交时间 | 包含电子邮件消息提交时的当前 UTC 时间。<br/>            区域: 消息时间属性<br/>            标准名称: PidTagClientSubmitTime<br/>            替代名称: PR_CLIENT_SUBMIT_TIME, urn:schemas:httpmail:date, |
| 代码页ID | 包含用于 Unicode 到双字节字符集 (DBCS) 字符串转换的客户端代码页标识符。 <br/>            区域: Exchange 配置文件配置<br/>            标准名称: PidTagCodePageId<br/>            替代名称: PR_CODE_PAGE_ID, ptagCodePageId |
| 评论 | 包含关于地址簿对象目的或内容的注释。<br/>            区域: 通用<br/>            标准名称: PidTagComment<br/>            替代名称: PR_COMMENT, PR_COMMENT_A, ptagComment, PR_COMMENT_W, DAV:comment, |
| COMPANY_MAIN_TELEPHONE_NUMBER | 包含邮件用户公司主要电话号码。<br/>            区域: Contact Properties<br/>            规范名称: PidTagCompanyMainTelephoneNumber<br/>            备用名称: PR_COMPANY_MAIN_PHONE_NUMBER, PR_COMPANY_MAIN_PHONE_NUMBER_A, |
| 公司名称 | 包含邮件用户的公司名称。<br/>            区域: Contact Properties<br/>            规范名称: PidTagCompanyName<br/>            备用名称: PR_COMPANY_NAME, PR_COMPANY_NAME_A, PR_COMPANY_NAME_W, |
| 计算机网络名称 | 包含邮件用户计算机网络的名称。<br/>            区域: Contact Properties<br/>            规范名称: PidTagComputerNetworkName<br/>            备用名称: PR_COMPUTER_NETWORK_NAME, PR_COMPUTER_NETWORK_NAME_A, |
| CONFLICT_ENTRY_ID | 包含冲突解决消息的 EntryID。<br/>            区域: ICS<br/>            规范名称: PidTagConflictEntryId<br/>            备用名称: PR_CONFLICT_ENTRYID, ptagConflictEntryId |
| 容器类 | 包含一个字符串值，用于描述文件夹中 Message 对象的类型。<br/>            区域: Container Properties<br/>            规范名称: PidTagContainerClass<br/>            备用名称: PR_CONTAINER_CLASS, PR_CONTAINER_CLASS_A, ptagContainerClass, PR_CONTAINER_CLASS_W, |
| 容器内容 | 始终为空。NSPI 服务器为分发列表定义此值，其他对象则不存在。 <br/>            区域: Container Properties<br/>            规范名称: PidTagContainerContents<br/>            备用名称: PR_CONTAINER_CONTENTS, ptagContainerContents |
| 容器标志 | 包含描述地址簿容器功能的标志位掩码。<br/>            区域: Address Book<br/>            规范名称: PidTagContainerFlags<br/>            备用名称: PR_CONTAINER_FLAGS |
| 容器层次结构 | 标识当前文件夹的所有子文件夹。<br/>            区域: Container Properties<br/>            规范名称: PidTagContainerHierarchy<br/>            备用名称: PR_CONTAINER_HIERARCHY, ptagContainerHierarchy |
| 内容计数 | 指定标题行下的行数。<br/>            区域: Folder Properties<br/>            规范名称: PidTagContentCount<br/>            备用名称: PR_CONTENT_COUNT, ptagContentCount, DAV:visiblecount |
| CONTENT_FILTER_SPAM_CONFIDENCE_LEVEL | 指示消息为垃圾邮件的置信度级别。<br/>            区域: Secure Messaging Properties<br/>            规范名称: PidTagContentFilterSpamConfidenceLevel<br/>            备用名称: PR_CONTENT_FILTER_SCL, ptagContentFilterSCL |
| CONTENT_UNREAD_COUNT | 指定标题行下且 PidTagRead 属性（第 2.869 节）为 FALSE 的行数。 <br/>            区域: Folder Properties<br/>            规范名称: PidTagContentUnreadCount<br/>            备用名称: PR_CONTENT_UNREAD, ptagContentUnread, urn:schemas:httpmail:unreadcount |
| CONVERSATION_ID | 包含从其他会话相关属性计算得出的值。<br/>            区域: Conversations<br/>            规范名称: PidTagConversationId<br/>            备用名称: PR_CONVERSATION_ID |
| 对话索引 | 指示此消息在会话线程中的相对位置。<br/>            区域: General Message Properties<br/>            规范名称: PidTagConversationIndex<br/>            备用名称: PR_CONVERSATION_INDEX, ptagConversationIndex |
| 对话索引跟踪 | 指示是否使用 PidTagConversationIndex 属性（第 2.641 节）的 GUID 部分来计算 PidTagConversationId 属性（第 2.640 节）。 <br/>            区域: Conversations<br/>            规范名称: PidTagConversationIndexTracking<br/>            备用名称: PR_CONVERSATION_INDEX_TRACKING |
| 对话主题 | 包含原始主题的不变副本。<br/>            区域: General Message Properties<br/>            规范名称: PidTagConversationTopic<br/>            备用名称: PR_CONVERSATION_TOPIC, PR_CONVERSATION_TOPIC_A, |
| 国家 | 包含邮件用户所在国家/地区的名称。<br/>            区域: Contact Properties<br/>            规范名称: PidTagCountry<br/>            备用名称: PR_COUNTRY, PR_COUNTRY_A, PR_COUNTRY_W, PR_BUSINESS_ADDRESS_COUNTRY, PR_BUSINESS_ADDRESS_COUNTRY_A, |
| 创建时间 | 包含对象创建时的 UTC 时间。<br/>            区域: Message Time Properties<br/>            规范名称: PidTagCreationTime<br/>            备用名称: PR_CREATION_TIME, ptagCreationTime, DAV:creationdate |
| CREATOR_ENTRY_ID | 根据其地址簿 EntryID 指定消息的原始作者。<br/>            区域: ID Properties<br/>            规范名称: PidTagCreatorEntryId<br/>            备用名称: PR_CREATOR_ENTRYID, ptagCreatorEntryId |
| 创建者名称 | 包含 Message 对象创建者的名称。<br/>            区域: General Message Properties<br/>            规范名称: PidTagCreatorName<br/>            备用名称: PR_CREATOR_NAME, PR_CREATOR_NAME_A, ptagCreatorName, PR_CREATOR_NAME_W |
| 客户编号 | 包含邮件用户的客户识别号。<br/>            区域: Contact Properties<br/>            规范名称: PidTagCustomerId<br/>            备用名称: PR_CUSTOMER_ID, PR_CUSTOMER_ID_A, PR_CUSTOMER_ID_W, |
| DAM回补丁 | 指示服务器是否已更新延迟操作消息 (DAM)。<br/>            区域: Server-side Rules Properties<br/>            规范名称: PidTagDamBackPatched<br/>            别名: PR_DAM_BACK_PATCHED, ptagDamBackPatched |
| DAM_ORIGINAL_ENTRY_ID | 包含客户端必须处理的已投递消息的 EntryID。<br/>            区域: Server-side Rules Properties<br/>            规范名称: PidTagDamOriginalEntryId<br/>            别名: PR_DAM_ORIGINAL_ENTRYID |
| DEFAULT_POST_MESSAGE_CLASS | 包含对象的消息类。<br/>            区域: MapiContainer<br/>            规范名称: PidTagDefaultPostMessageClass<br/>            别名: PR_DEF_POST_MSGCLASS |
| DEFERRED_ACTION_MESSAGE_ORIGINAL_ENTRY_ID | 包含 DAM 的服务器 EntryID。<br/>            区域: Server-side Rules Properties<br/>            规范名称: PidTagDeferredActionMessageOriginalEntryId<br/>            别名: PR_DAM_ORIG_MSG_SVREID, ptagDamOrgMsgSvrEID |
| 延迟投递时间 | 包含发送方希望在 UTC 时间下递送消息的日期和时间。 <br/>            区域: MapiEnvelope<br/>            规范名称: PidTagDeferredDeliveryTime<br/>            别名: PR_DEFERRED_DELIVERY_TIME, ptagDeferredDeliveryTime, |
| 延迟发送数量 | 包含用于计算延迟发送消息时长的数字。<br/>            区域: MapiStatus<br/>            规范名称: PidTagDeferredSendNumber<br/>            别名: PR_DEFERRED_SEND_NUMBER |
| 延迟发送时间 | 包含客户端希望在此时间之后延迟发送消息的时长。 <br/>            区域: MapiStatus<br/>            规范名称: PidTagDeferredSendTime<br/>            别名: PR_DEFERRED_SEND_TIME, ptagDeferredSendTime |
| 延迟发送单位 | 指定与 PidTagDeferredSendNumber 属性（第 2.654 节）值一起使用的时间单位乘数。 <br/>            区域: MapiStatus<br/>            规范名称: PidTagDeferredSendUnits<br/>            别名: PR_DEFERRED_SEND_UNITS |
| 规则委托 | 指定消息是否因触发委托转发规则而被转发。 <br/>            区域: MapiStatus<br/>            规范名称: PidTagDelegatedByRule<br/>            别名: PR_DELEGATED_BY_RULE |
| DELEGATE_FLAGS | 指示委托是否可以查看标记为私有的 Message 对象。<br/>            区域: MessageClassDefinedTransmittable<br/>            规范名称: PidTagDelegateFlags<br/>            别名: PR_DELEGATE_FLAGS, ptagDelegateFlags |
| 提交后删除 | 指示原始消息在发送后将被删除。<br/>            区域: MapiNonTransmittable<br/>            规范名称: PidTagDeleteAfterSubmit<br/>            别名: PR_DELETE_AFTER_SUBMIT, ptagDeleteAfterSubmit |
| DELETED_COUNT_TOTAL | 包含已从文件夹中删除的消息总数，不包括在子文件夹中删除的消息。 <br/>            区域: Server<br/>            规范名称: PidTagDeletedCountTotal<br/>            别名: PR_DELETED_COUNT_TOTAL, ptagDeleteCountTotal |
| 已删除_时间 | 指定项目或文件夹在 UTC 时间下被软删除的时间。<br/>            区域: ExchangeFolder<br/>            规范名称: PidTagDeletedOn<br/>            别名: PR_DELETED_ON, ptagDeletedOn, urn:schemas:httpmail:deletedon |
| 投递时间 | 包含投递状态通知（如 [RFC3464] 所指定）或消息处置通知（如 [RFC3798] 所指定）的投递时间。 <br/>            区域: Email<br/>            规范名称: PidTagDeliverTime<br/>            别名: PR_DELIVER_TIME, ptagDeliverTime |
| 部门名称 | 包含邮件用户所在部门的名称。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagDepartmentName<br/>            别名: PR_DEPARTMENT_NAME, PR_DEPARTMENT_NAME_A, PR_DEPARTMENT_NAME_W, |
| 深度 | 指定给定行所在的嵌套类别数量。<br/>            区域: MapiCommon<br/>            规范名称: PidTagDepth<br/>            别名: PR_DEPTH, ptagDepth |
| 显示密件抄送 | 包含密件抄送 (Bcc) 收件人的显示名称列表。<br/>            区域: Message Properties<br/>            规范名称: PidTagDisplayBcc<br/>            别名: PR_DISPLAY_BCC, PR_DISPLAY_BCC_A, ptagDisplayBcc, PR_DISPLAY_BCC_W, |
| 显示抄送 | 包含抄送 (Cc) 收件人的显示名称列表。<br/>            区域: Message Properties<br/>            规范名称: PidTagDisplayCc<br/>            别名: PR_DISPLAY_CC, PR_DISPLAY_CC_A, ptagDisplayCc, PR_DISPLAY_CC_W, |
| 显示名称 | 包含文件夹的显示名称。<br/>            区域: MapiCommon<br/>            规范名称: PidTagDisplayName<br/>            别名: PR_DISPLAY_NAME, PR_DISPLAY_NAME_A, ptagDisplayName, |
| 显示名称前缀 | 包含邮件用户的敬称。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagDisplayNamePrefix<br/>            别名: PR_DISPLAY_NAME_PREFIX, PR_DISPLAY_NAME_PREFIX_A, |
| 显示收件人 | 当电子邮件有主要收件人时，包含一个用分号分隔的主要收件人显示名称列表。 <br/>            Area: Message Properties<br/>            Canonical name: PidTagDisplayTo<br/>            Alternate names: PR_DISPLAY_TO, PR_DISPLAY_TO_A, ptagDisplayTo, PR_DISPLAY_TO_W |
| 显示类型 | 包含一个整数值，用于指示如何在表格中或在消息上作为收件人显示地址簿对象。 <br/>            Area: MapiAddressBook<br/>            Canonical name: PidTagDisplayType<br/>            Alternate names: PR_DISPLAY_TYPE, ptagDisplayType |
| DISPLAY_TYPE_EX | 包含一个整数值，用于指示如何在表格中或在消息上作为收件人显示地址簿对象。 <br/>            Area: MapiAddressBook<br/>            Canonical name: PidTagDisplayTypeEx<br/>            Alternate names: PR_DISPLAY_TYPE_EX |
| 电子邮件地址 | 包含消息对象的电子邮件地址。<br/>            Area: MapiCommon<br/>            Canonical name: PidTagEmailAddress<br/>            Alternate names: PR_EMAIL_ADDRESS, PR_EMAIL_ADDRESS_A, PR_EMAIL_ADDRESS_W |
| 结束日期 | 包含 PidLidAppointmentEndWhole 属性（第 2.14 节）的值。<br/>            Area: MapiEnvelope Property set<br/>            Canonical name: PidTagEndDate<br/>            Alternate names: PR_END_DATE, http://schemas.microsoft.com/mapi/end_date |
| ENTRY_ID | 包含用于识别多种不同类型消息对象的信息。<br/>            Area: ID Properties<br/>            Canonical name: PidTagEntryId<br/>            Alternate names: PR_ENTRYID, ptagEntryId |
| EXCEPTION_END_TIME | 包含异常创建时所在计算机本地时区的异常结束日期和时间。 <br/>            Area: MessageClassDefinedNonTransmittable<br/>            Canonical name: PidTagExceptionEndTime<br/>            Alternate names: PR_EXCEPTION_ENDTIME, ptagExceptionEndTime |
| TAG_EXCEPTION_REPLACE_TIME | 指示如果不是异常，重复模式中的实例本应在 UTC 时间的原始日期和时间。 <br/>            Area: MessageClassDefinedNonTransmittable<br/>            Canonical name: PidTagExceptionReplaceTime<br/>            Alternate names: PR_EXCEPTION_REPLACETIME |
| EXCEPTION_START_TIME | 包含异常创建时所在计算机本地时区的异常开始日期和时间。 <br/>            Area: MessageClassDefinedNonTransmittable<br/>            Canonical name: PidTagExceptionStartTime<br/>            Alternate names: PR_EXCEPTION_STARTTIME, ptagExceptionStartTime |
| EXCHANGE_NT_SECURITY_DESCRIPTOR | 包含该项的已计算安全描述符。<br/>            Area: Calendar Document<br/>            Canonical name: PidTagExchangeNTSecurityDescriptor<br/>            Alternate names: http://schemas.microsoft.com/exchange/ntsecuritydescriptor, |
| EXPIRY_NUMBER | 包含一个整数值，该值与 PidTagExpiryUnits 属性（第 2.681 节）一起用于定义过期发送时间。 <br/>            Area: MapiStatus<br/>            Canonical name: PidTagExpiryNumber<br/>            Alternate names: PR_EXPIRY_NUMBER |
| 过期时间 | 包含以 UTC 为单位的时间，超过此时间后如果消息迟到，客户端希望接收过期事件。 <br/>            Area: MapiEnvelope<br/>            Canonical name: PidTagExpiryTime<br/>            Alternate names: PR_EXPIRY_TIME, ptagExpiryTime, urn:schemas:httpmail:expiry-date, |
| EXPIRY_UNITS | 包含 PidTagExpiryNumber 属性（第 2.679 节）值所乘的时间单位。 <br/>            Area: MapiStatus<br/>            Canonical name: PidTagExpiryUnits<br/>            Alternate names: PR_EXPIRY_UNITS |
| EXTENDED_FOLDER_FLAGS | 包含文件夹的已编码子属性。<br/>            Area: MapiContainer<br/>            Canonical name: PidTagExtendedFolderFlags<br/>            Alternate names: PR_EXTENDED_FOLDER_FLAGS, ptagExtendedFolderFlags |
| EXTENDED_RULE_MESSAGE_ACTIONS | 包含关于规则中使用的命名属性的操作信息。<br/>            Area: Rules<br/>            Canonical name: PidTagExtendedRuleMessageActions<br/>            Alternate names: PR_EXTENDED_RULE_MSG_ACTIONS |
| EXTENDED_RULE_MESSAGE_CONDITION | 包含关于规则中使用的命名属性的条件信息。<br/>            Area: Rules<br/>            Canonical name: PidTagExtendedRuleMessageCondition<br/>            Alternate names: PR_EXTENDED_RULE_MSG_CONDITION |
| EXTENDED_RULE_SIZE_LIMIT | 包含用户在单个扩展规则中允许累计的最大大小（字节）。 <br/>            区域: 规则<br/>            标准名称: PidTagExtendedRuleSizeLimit<br/>            替代名称: PR_EXTENDED_RULE_SIZE_LIMIT |
| FAX_NUMBER_OF_PAGES | 包含传真对象的页数。<br/>            区域: 统一消息<br/>            标准名称: PidTagFaxNumberOfPages<br/>            替代名称: InternalSchemaFaxNumberOfPages |
| FLAG_COMPLETE_TIME | 指定消息对象被标记为完成的日期和时间（UTC）。<br/>            区域: 杂项属性<br/>            标准名称: PidTagFlagCompleteTime<br/>            替代名称: PR_FLAG_COMPLETE_TIME, ptagFlagCompleteTime, |
| FLAG_STATUS | 指定消息对象的标记状态。<br/>            区域: 杂项属性<br/>            标准名称: PidTagFlagStatus<br/>            替代名称: PR_FLAG_STATUS, ptagFlagStatus |
| FLAT_URL_NAME | 包含跨消息存储的项目的唯一标识符。<br/>            区域: ExchangeAdministrative<br/>            标准名称: PidTagFlatUrlName<br/>            替代名称: PR_FLAT_URL_NAME, PR_FLAT_URL_NAME_A, PR_FLAT_URL_NAME_W, |
| 文件夹关联内容 | 标识当前文件夹中的所有 FAI 消息。<br/>            区域: MapiContainer<br/>            标准名称: PidTagFolderAssociatedContents<br/>            替代名称: PR_FOLDER_ASSOCIATED_CONTENTS |
| FOLDER_ID | 包含文件夹的文件夹 ID（FID）（[MS-OXCDATA] 第 2.2.1.1 节）。<br/>            区域: ID 属性<br/>            标准名称: PidTagFolderId<br/>            替代名称: ptagFID |
| FOLDER_FLAGS | 包含用于指定文件夹类型或状态的计算值。<br/>            区域: ExchangeAdministrative<br/>            标准名称: PidTagFolderFlags<br/>            替代名称: PR_FOLDER_FLAGS |
| 文件夹类型 | 指定文件夹的类型，包括根文件夹、通用文件夹和搜索文件夹。<br/>            区域: MapiContainer<br/>            标准名称: PidTagFolderType<br/>            替代名称: PR_FOLDER_TYPE, ptagFolderType |
| FOLLOWUP_ICON | 指定消息对象的标记颜色。<br/>            区域: RenMessageFolder<br/>            标准名称: PidTagFollowupIcon<br/>            替代名称: PR_FOLLOWUP_ICON, ptagFollowupIcon |
| FREE_BUSY_COUNT_MONTHS | 包含用于计算要发布到公共文件夹的空闲/忙碌数据范围的开始和结束日期的整数值。<br/>            区域: MessageClassDefinedTransmittable<br/>            标准名称: PidTagFreeBusyCountMonths<br/>            替代名称: PR_FREEBUSY_COUNT_MONTHS |
| FREE_BUSY_ENTRY_IDS | 包含委托信息对象的 EntryIDs，即 "Freebusy Data" 的空闲/忙碌消息。<br/>            区域: MapiContainer<br/>            标准名称: PidTagFreeBusyEntryIds<br/>            替代名称: PR_FREEBUSY_ENTRYIDS, ptagFreeBusyEntryIds |
| FREE_BUSY_MESSAGE_EMAIL_ADDRESS | 指定此空闲/忙碌消息适用的用户或资源的电子邮件地址。<br/>            区域: MessageClassDefinedTransmittable<br/>            标准名称: PidTagFreeBusyMessageEmailAddress<br/>            替代名称: PR_FREEBUSY_EMA |
| FREE_BUSY_PUBLISH_END | 指定发布范围的结束时间（UTC）。<br/>            区域: Free/Busy Properties<br/>            标准名称: PidTagFreeBusyPublishEnd<br/>            替代名称: PR_FREEBUSY_PUBLISH_END |
| FREE_BUSY_PUBLISH_START | 指定发布范围的开始时间（UTC）。<br/>            区域: Free/Busy Properties<br/>            标准名称: PidTagFreeBusyPublishStart<br/>            替代名称: PR_FREEBUSY_PUBLISH_START |
| FREE_BUSY_RANGE_TIMESTAMP | 指定数据发布的时间（UTC）。<br/>            区域：Free/Busy Properties<br/>            规范名称：PidTagFreeBusyRangeTimestamp<br/>            备用名称：PR_FREEBUSY_RANGE_TIMESTAMP |
| FTP站点 | 包含邮件用户的文件传输协议（FTP）站点地址。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagFtpSite<br/>            备用名称：PR_FTP_SITE, PR_FTP_SITE_A, PR_FTP_SITE_W, urn:schemas:contacts:ftpsite |
| GATEWAY_NEEDS_TO_REFRESH | 此属性已不推荐使用，且不应使用。<br/>            区域：MessageClassDefinedTransmittable<br/>            规范名称：PidTagGatewayNeedsToRefresh<br/>            备用名称：PR_GATEWAY_NEEDS_TO_REFRESH |
| 性别 | 包含表示邮件用户性别的值。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagGender<br/>            备用名称：PR_GENDER, urn:schemas:contacts:gender |
| 世代 | 包含在邮件用户全名后面的世代缩写。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagGeneration<br/>            备用名称：PR_GENERATION, PR_GENERATION_A, PR_GENERATION_W, |
| 名字 | 包含邮件用户的名。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagGivenName<br/>            备用名称：PR_GIVEN_NAME, PR_GIVEN_NAME_A, PR_GIVEN_NAME_W, |
| 政府身份证号 | 包含邮件用户的政府标识符。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagGovernmentIdNumber<br/>            备用名称：PR_GOVERNMENT_ID_NUMBER, PR_GOVERNMENT_ID_NUMBER_A, |
| HAS_ATTACHMENTS | 指示 Message 对象是否至少包含一个附件。<br/>            区域：Message Attachment Properties Property set<br/>            规范名称：PidTagHasAttachments<br/>            备用名称：PR_HASATTACH, ptagHasAttach, urn:schemas:httpmail:hasattachment |
| HAS_DEFERRED_ACTION_MESSAGES | 指示 Message 对象是否关联有延迟操作消息。<br/>            区域：Rules<br/>            规范名称：PidTagHasDeferredActionMessages<br/>            备用名称：PR_HAS_DAMS, ptagHasDAMs |
| HAS_NAMED_PROPERTIES | 指示 Message 对象是否具有命名属性。<br/>            区域：ExchangeMessageReadOnly<br/>            规范名称：PidTagHasNamedProperties<br/>            备用名称：PR_HAS_NAMED_PROPERTIES, ptagHasNamedProperties |
| HAS_RULES | 指示 Folder 对象是否有规则。<br/>            区域：ExchangeFolder<br/>            规范名称：PidTagHasRules<br/>            备用名称：PR_HAS_RULES, ptagHasRules |
| HIERARCHY_CHANGE_NUMBER | 包含一个数字，每当向此文件夹添加或删除子文件夹时，该数字单调递增。<br/>            区域：ExchangeFolder<br/>            规范名称：PidTagHierarchyChangeNumber<br/>            备用名称：PR_HIERARCHY_CHANGE_NUM |
| HIER_REV | 指定以 UTC 为单位的时间，以触发缓存模式下的客户端同步文件夹层次结构。<br/>            区域：TransportEnvelope<br/>            规范名称：PidTagHierRev<br/>            备用名称：PR_HIER_REV, ptagHierRev |
| 爱好 | 包含邮件用户的爱好名称。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagHobbies<br/>            备用名称：PR_HOBBIES, PR_HOBBIES_A, PR_HOBBIES_W, urn:schemas:contacts:hobbies |
| HOME_2_TELEPHONE_NUMBER | 包含邮件用户家庭的次要电话号码。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagHome2TelephoneNumber<br/>            备用名称：PR_HOME2_TELEPHONE_NUMBER, PR_HOME2_TELEPHONE_NUMBER_A, |
| HOME_2_TELEPHONE_NUMBERS | 包含邮件用户家庭的次要电话号码列表。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagHome2TelephoneNumbers<br/>            备用名称：PR_HOME2_TELEPHONE_NUMBER_A_MV |
| 家庭地址城市 | 包含邮件用户家庭所在地的名称，例如城镇或城市。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagHomeAddressCity<br/>            备用名称：PR_HOME_ADDRESS_CITY, PR_HOME_ADDRESS_CITY_A, |
| 家庭地址国家 | 包含邮件用户的家庭国家/地区名称。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeAddressCountry<br/>            备用名称: PR_HOME_ADDRESS_COUNTRY, PR_HOME_ADDRESS_COUNTRY_A, |
| 家庭地址邮政编码 | 包含邮件用户家庭邮政地址的邮政编码。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeAddressPostalCode<br/>            备用名称: PR_HOME_ADDRESS_POSTAL_CODE, PR_HOME_ADDRESS_POSTAL_CODE_A, |
| 家庭地址邮政信箱 | 包含邮件用户家庭邮政信箱的号码或标识符。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeAddressPostOfficeBox<br/>            备用名称: PR_HOME_ADDRESS_POST_OFFICE_BOX, PR_HOME_ADDRESS_POST_OFFICE_BOX_A, PR_HOME_ADDRESS_POST_OFFICE_BOX_W, |
| 家庭地址州或省 | 包含邮件用户家庭所在州或省的名称。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeAddressStateOrProvince<br/>            备用名称: PR_HOME_ADDRESS_STATE_OR_PROVINCE, PR_HOME_ADDRESS_STATE_OR_PROVINCE_A, PR_HOME_ADDRESS_STATE_OR_PROVINCE_W, |
| 家庭地址街道 | 包含邮件用户的家庭街道地址。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeAddressStreet<br/>            备用名称: PR_HOME_ADDRESS_STREET, PR_HOME_ADDRESS_STREET_A, |
| 家庭传真号码 | 包含邮件用户家庭传真机的电话号码。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeFaxNumber<br/>            备用名称: PR_HOME_FAX_NUMBER, PR_HOME_FAX_NUMBER_A, |
| 家庭电话号码 | 包含邮件用户家庭的主要电话号码。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagHomeTelephoneNumber<br/>            备用名称: PR_HOME_TELEPHONE_NUMBER, PR_HOME_TELEPHONE_NUMBER_A, |
| TAG_HTML | 包含 HTML 格式的消息正文文本。<br/>            区域: General Message Properties<br/>            规范名称: PidTagHtml<br/>            备用名称: PR_HTML, ptagHtml |
| I_CALENDAR_END_TIME | 包含约会或会议结束时的日期和时间（UTC）。<br/>            区域: Calendar<br/>            规范名称: PidTagICalendarEndTime<br/>            备用名称: urn:schemas:calendar:dtend |
| I_CALENDAR_REMINDER_NEXT_TIME | 包含下一个提醒激活的日期和时间（UTC）。<br/>            区域: Calendar<br/>            规范名称: PidTagICalendarReminderNextTime<br/>            备用名称: urn:schemas:calendar:remindernexttime |
| I_CALENDAR_START_TIME | 包含约会或会议开始的日期和时间（UTC）。<br/>            区域: Calendar Property set<br/>            规范名称: PidTagICalendarStartTime<br/>            备用名称: urn:schemas:calendar:dtstart |
| ICON_INDEX | 指定用户界面在显示一组 Message 对象时使用的图标。 <br/>            区域: General Message Properties<br/>            规范名称: PidTagIconIndex<br/>            备用名称: PR_ICON_INDEX, ptagIconIndex |
| 重要性 | 指示最终用户分配给 Message 对象的重要性级别。<br/>            区域: General Message Properties<br/>            规范名称: PidTagImportance<br/>            备用名称: PR_IMPORTANCE, ptagImportance, urn:schemas:httpmail:importance, |
| IN_CONFLICT | 指定附件是否代表备用副本。<br/>            区域: Conflict Note<br/>            规范名称: PidTagInConflict<br/>            备用名称: PR_IN_CONFLICT, ptagInConflict |
| 初始详情窗格 | 指示显示模板的哪一页首先显示。<br/>            区域: MAPI Display Tables<br/>            规范名称: PidTagInitialDetailsPane<br/>            备用名称: PR_INITIAL_DETAILS_PANE |
| 首字母 | 包含邮件用户全名各部分的首字母缩写。<br/>            区域: Address Properties<br/>            规范名称: PidTagInitials<br/>            备用名称: PR_INITIALS, PR_INITIALS_A, PR_INITIALS_W, urn:schemas:contacts:initials |
| IN_REPLY_TO_ID | 包含原始消息的 PidTagInternetMessageId 属性（第 2.739 节）的值。 <br/>            区域: General Message Properties<br/>            规范名称: PidTagInReplyToId<br/>            备用名称: PR_IN_REPLY_TO_ID, PR_IN_REPLY_TO_ID_A, PR_IN_REPLY_TO_ID_W |
| 实例键 | 包含 NSPI 服务器上的对象。<br/>            区域: Table Properties<br/>            规范名称: PidTagInstanceKey<br/>            备用名称: PR_INSTANCE_KEY, ptagInstanceKey |
| INSTANCE_NUM | 包含表中单行实例的标识符。<br/>            区域: ProviderDefinedNonTransmittable<br/>            规范名称: PidTagInstanceNum<br/>            备用名称: ptagInstanceNum |
| INST_ID | 包含表中行的所有实例的标识符。<br/>            Area: ProviderDefinedNonTransmittable<br/>            Canonical name: PidTagInstID<br/>            Alternate names: ptagInstID |
| INTERNET_CODEPAGE | 指示用于 PidTagBody 属性（第 2.609 节）或 PidTagBodyHtml 属性（第 2.612 节）的代码页。 <br/>            Area: Miscellaneous Properties<br/>            Canonical name: PidTagInternetCodepage<br/>            Alternate names: PR_INTERNET_CPID, ptagInternetCpid |
| INTERNET_MAIL_OVERRIDE_FORMAT | 指示附件的编码方式和 HTML 包含方式。<br/>            Area: MIME Properties<br/>            Canonical name: PidTagInternetMailOverrideFormat<br/>            Alternate names: PR_INETMAIL_OVERRIDE_FORMAT, ptagInetMailOverrideFormat |
| 互联网消息标识 | 对应于 message-id 字段。<br/>            Area: MIME Properties<br/>            Canonical name: PidTagInternetMessageId<br/>            Alternate names: PR_INTERNET_MESSAGE_ID, PR_INTERNET_MESSAGE_ID_A, PR_INTERNET_MESSAGE_ID_W |
| 互联网引用 | 包含一系列消息 ID，指定此回复关联的消息。<br/>            Area: MIME Properties<br/>            Canonical name: PidTagInternetReferences<br/>            Alternate names: PR_INTERNET_REFERENCES, PR_INTERNET_REFERENCES_A, PR_INTERNET_REFERENCES_W |
| IPM_APPOINTMENT_ENTRY_ID | 包含日历文件夹的 EntryID。<br/>            Area: Folder Properties<br/>            Canonical name: PidTagIpmAppointmentEntryId<br/>            Alternate names: PR_IPM_APPOINTMENT_ENTRYID |
| IPM_CONTACT_ENTRY_ID | 包含联系人文件夹的 EntryID。<br/>            Area: Folder Properties<br/>            Canonical name: PidTagIpmContactEntryId<br/>            Alternate names: PR_IPM_CONTACT_ENTRYID |
| IPM_DRAFTS_ENTRY_ID | 包含草稿文件夹的 EntryID。<br/>            Area: Folder Properties<br/>            Canonical name: PidTagIpmDraftsEntryId<br/>            Alternate names: PR_IPM_DRAFTS_ENTRYID |
| IPM_JOURNAL_ENTRY_ID | 包含日志文件夹的 EntryID。<br/>            Area: Folder Properties<br/>            Canonical name: PidTagIpmJournalEntryId<br/>            Alternate names: PR_IPM_JOURNAL_ENTRYID |
| IPM_NOTE_ENTRY_ID | 包含笔记文件夹的 EntryID。<br/>            Area: Folder Properties<br/>            Canonical name: PidTagIpmNoteEntryId<br/>            Alternate names: PR_IPM_NOTE_ENTRYID |
| IPM_TASK_ENTRY_ID | 包含任务文件夹的 EntryID。<br/>            Area: Folder Properties<br/>            Canonical name: PidTagIpmTaskEntryId<br/>            Alternate names: PR_IPM_TASK_ENTRYID |
| ISDN_号码 | 包含邮件用户的综合业务数字网 (ISDN) 电话号码。 <br/>            Area: Address Properties<br/>            Canonical name: PidTagIsdnNumber<br/>            Alternate names: PR_ISDN_NUMBER, PR_ISDN_NUMBER_A, PR_ISDN_NUMBER_W, |
| JUNK_ADD_RECIPIENTS_TO_SAFE_SENDERS_LIST | 指示是否将电子邮件收件人添加到安全发件人列表。<br/>            Area: Spam<br/>            Canonical name: PidTagJunkAddRecipientsToSafeSendersList<br/>            Alternate names: PR_JUNK_ADD_RECIPS_TO_SSL |
| JUNK_INCLUDE_CONTACTS | 指示是否对联系人文件夹中的电子邮件地址在垃圾邮件过滤器中进行特殊处理。 <br/>            Area: Spam<br/>            Canonical name: PidTagJunkIncludeContacts<br/>            Alternate names: PR_JUNK_INCLUDE_CONTACTS |
| JUNK_PERMANENTLY_DELETE | 指示是否可以永久删除被标记为垃圾邮件的消息。<br/>            区域: Spam<br/>            Canonical name: PidTagJunkPermanentlyDelete<br/>            Alternate names: PR_JUNK_PERMANENTLY_DELETE |
| JUNK_PHISHING_ENABLE_LINKS | 指示是否应忽略消息上的网络钓鱼标记。<br/>            区域: Spam<br/>            Canonical name: PidTagJunkPhishingEnableLinks<br/>            Alternate names: PR_JUNK_PHISHING_ENABLE_LINKS |
| JUNK_THRESHOLD | 指示传入电子邮件被发送到垃圾邮件文件夹的严格程度。<br/>            区域: Spam<br/>            Canonical name: PidTagJunkThreshold<br/>            Alternate names: PR_JUNK_THRESHOLD |
| 关键字 | Contains a keyword that identifies the mail user to the mail user's system administrator.<br/>            Area: Address Properties<br/>            Canonical name: PidTagKeyword<br/>            Alternate names: PR_KEYWORD, PR_KEYWORD_A, PR_KEYWORD_W |
| 语言 | 包含一个值，指示消息用户撰写消息时使用的语言。 <br/>            区域: Address Properties<br/>            Canonical name: PidTagLanguage<br/>            Alternate names: PR_LANGUAGE, PR_LANGUAGE_A, PR_LANGUAGE_W, |
| 最后修改时间 | 包含对象最近一次修改的时间（UTC）。<br/>            区域: Message Time Properties<br/>            Canonical name: PidTagLastModificationTime<br/>            Alternate names: PR_LAST_MODIFICATION_TIME, ptagLastModificationTime, |
| LAST_MODIFIER_ENTRY_ID | 指定最后修改消息内容的用户的通讯簿 EntryID。 <br/>            区域: History Properties<br/>            Canonical name: PidTagLastModifierEntryId<br/>            Alternate names: PR_LAST_MODIFIER_ENTRYID, ptagLastModifierEntryId |
| 最近修改者_名称 | 包含最后更改该消息对象的邮件用户的名称。<br/>            区域: History Properties<br/>            Canonical name: PidTagLastModifierName<br/>            Alternate names: PR_LAST_MODIFIER_NAME, PR_LAST_MODIFIER_NAME_A, ptagLastModifierName, PR_LAST_MODIFIER_NAME_W |
| LAST_VERB_EXECUTED | 指定与其关联的消息项最后执行的动词。<br/>            区域: History Properties<br/>            Canonical name: PidTagLastVerbExecuted<br/>            Alternate names: PR_LAST_VERB_EXECUTED, ptagLastVerbExecuted |
| LAST_VERB_EXECUTION_TIME | 包含在 PidTagLastVerbExecuted 属性（第 2.758 节）所表示的操作发生的日期和时间（UTC）。 <br/>            区域: History Properties<br/>            Canonical name: PidTagLastVerbExecutionTime<br/>            Alternate names: PR_LAST_VERB_EXECUTION_TIME, ptagLastVerbExecutionTime |
| LIST_HELP | 包含一个 URI，提供发送该电子邮件的邮件列表的详细帮助信息。 <br/>            区域: Miscellaneous Properties<br/>            Canonical name: PidTagListHelp<br/>            Alternate names: PR_LIST_HELP, PR_LIST_HELP_A, PR_LIST_HELP_W |
| LIST_SUBSCRIBE | 包含用于将收件人订阅到与消息关联的邮件列表的 URI。<br/>            区域: Miscellaneous Properties<br/>            Canonical name: PidTagListSubscribe<br/>            Alternate names: PR_LIST_SUBSCRIBE, PR_LIST_SUBSCRIBE_A, PR_LIST_SUBSCRIBE_W |
| LIST_UNSUBSCRIBE | 包含用于将收件人从与消息关联的邮件列表取消订阅的 URI。<br/>            区域: Miscellaneous Properties<br/>            Canonical name: PidTagListUnsubscribe<br/>            Alternate names: PR_LIST_UNSUBSCRIBE, PR_LIST_UNSUBSCRIBE_A, PR_LIST_UNSUBSCRIBE_W |
| LOCAL_COMMIT_TIME | 指定消息对象或文件夹对象最近一次更改的时间（UTC）。<br/>            区域: Server<br/>            Canonical name: PidTagLocalCommitTime<br/>            Alternate names: PR_LOCAL_COMMIT_TIME, ptagLocalCommitTime |
| LOCAL_COMMIT_TIME_MAX | 包含文件夹容器内最近一次消息更改的时间，不包括子文件夹内的更改。 <br/>            区域: Server<br/>            Canonical name: PidTagLocalCommitTimeMax<br/>            Alternate names: PR_LOCAL_COMMIT_TIME_MAX, ptagLocalCommitTimeMax |
| 区域设置_ID | 包含登录对象的 LocaleID。<br/>            区域: Miscellaneous Properties<br/>            Canonical name: PidTagLocaleId<br/>            Alternate names: PR_LOCALE_ID, ptagLocaleId |
| 地点 | 包含邮件用户所在地区的名称，例如城镇或城市。<br/>            区域：地址属性<br/>            标准名称：PidTagLocality<br/>            替代名称：PR_LOCALITY, PR_LOCALITY_A, PR_LOCALITY_W, PR_BUSINESS_ADDRESS_LOCALITY, PR_BUSINESS_ADDRESS_LOCALITY_A, |
| TAG_LOCATION | 包含邮件用户的位置。<br/>            区域：地址属性<br/>            标准名称：PidTagLocation<br/>            替代名称：PR_LOCATION, PR_LOCATION_A, PR_LOCATION_W, |
| MAILBOX_OWNER_ENTRY_ID | 包含邮箱所有者在全局地址列表 (GAL) 中的 EntryID。<br/>            区域：邮件存储属性<br/>            标准名称：PidTagMailboxOwnerEntryId<br/>            替代名称：PR_MAILBOX_OWNER_ENTRYID, ptagMailboxOwnerEntryId |
| 邮箱所有者_名称 | 包含邮箱所有者的显示名称。<br/>            区域：邮件存储属性<br/>            标准名称：PidTagMailboxOwnerName<br/>            替代名称：PR_MAILBOX_OWNER_NAME, PR_MAILBOX_OWNER_NAME_A, ptagMailboxOwnerName, PR_MAILBOX_OWNER_NAME_W |
| 经理姓名 | 包含邮件用户经理的名称。<br/>            区域：地址属性<br/>            标准名称：PidTagManagerName<br/>            替代名称：PR_MANAGER_NAME, PR_MANAGER_NAME_A, PR_MANAGER_NAME_W, |
| 映射签名 | 一个 16 字节的常量，存在于所有地址簿对象中，但在离线地址簿对象中不存在。<br/>            区域：杂项属性<br/>            标准名称：PidTagMappingSignature<br/>            替代名称：PR_MAPPING_SIGNATURE, ptagMappingSignature |
| MAXIMUM_SUBMIT_MESSAGE_SIZE | 用户允许提交以传输给其他用户的消息的最大大小（以千字节为单位）。<br/>            区域：邮件存储属性<br/>            标准名称：PidTagMaximumSubmitMessageSize<br/>            替代名称：PR_MAX_SUBMIT_MESSAGE_SIZE |
| 成员_ID | 包含消息服务器为每个用户生成的唯一标识符。<br/>            区域：访问控制属性<br/>            标准名称：PidTagMemberId<br/>            替代名称：PR_MEMBER_ID, ptagMemberId |
| 成员_名称 | 包含用户可读的名称。<br/>            区域：访问控制属性<br/>            标准名称：PidTagMemberName<br/>            替代名称：PR_MEMBER_NAME, PR_MEMBER_NAME_A, ptagMemberName, PR_MEMBER_NAME_W |
| 成员权限 | 包含指定用户的权限。<br/>            区域：访问控制属性<br/>            标准名称：PidTagMemberRights<br/>            替代名称：PR_MEMBER_RIGHTS, ptagMemberRights |
| 消息附件 | 标识当前消息的所有附件。<br/>            区域：消息附件属性<br/>            标准名称：PidTagMessageAttachments<br/>            替代名称：PR_MESSAGE_ATTACHMENTS, ptagMessageAttachments |
| 消息抄送给我 | 区域：常规消息属性<br/>            标准名称：PidTagMessageCcMe<br/>            替代名称：PR_MESSAGE_CC_ME, ptagMessageCcMe |
| 消息类别 | 表示 Message 对象的具体类型。<br/>            区域：公共属性集<br/>            标准名称：PidTagMessageClass<br/>            替代名称：PR_MESSAGE_CLASS, PR_MESSAGE_CLASS_A, ptagMessageClass, PR_MESSAGE_CLASS_W, |
| 消息代码页 | 指定用于对该 Message 对象上的非 Unicode 字符串属性进行编码的代码页。<br/>            区域：公共<br/>            标准名称：PidTagMessageCodepage<br/>            替代名称：PR_MESSAGE_CODEPAGE |
| 消息投递时间 | 指定服务器接收消息的时间（UTC）。<br/>            区域：消息时间属性<br/>            标准名称：PidTagMessageDeliveryTime<br/>            替代名称：PR_MESSAGE_DELIVERY_TIME, urn:schemas:httpmail:datereceived |
| MESSAGE_EDITOR_FORMAT | 指定电子邮件编辑器可用于编辑消息正文的格式。<br/>            区域：杂项属性<br/>            标准名称：PidTagMessageEditorFormat<br/>            替代名称：PR_MSG_EDITOR_FORMAT, ptagMsgEditorFormat |
| 消息标志 | 指定 Message 对象的状态。<br/>            区域：常规消息属性<br/>            标准名称：PidTagMessageFlags<br/>            替代名称：PR_MESSAGE_FLAGS, ptagMessageFlags |
| MESSAGE_HANDLING_SYSTEM_COMMON_NAME | 包含用于消息头的消息用户的通用名称。<br/>            区域：地址属性<br/>            标准名称：PidTagMessageHandlingSystemCommonName<br/>            替代名称：PR_MHS_COMMON_NAME, PR_MHS_COMMON_NAME_A, |
| 消息区域标识 | 包含创建此消息的最终用户的 Windows 区域标识符。<br/>            区域：杂项属性<br/>            标准名称：PidTagMessageLocaleId<br/>            替代名称：PR_MESSAGE_LOCALE_ID |
| MESSAGE_RECIPIENT_ME | 指示接收邮箱的所有者是此电子邮件的主要收件人或抄送 (Cc) 收件人。 <br/>            Area: General Message Properties<br/>            Canonical name: PidTagMessageRecipientMe<br/>            Alternate names: PR_MESSAGE_RECIP_ME, ptagMessageRecipMe |
| 消息收件人 | 标识当前消息的所有收件人。<br/>            Area: Address Properties<br/>            Canonical name: PidTagMessageRecipients<br/>            Alternate names: PR_MESSAGE_RECIPIENTS, ptagMessageRecipients |
| 消息大小 | 包含服务器上 Message 对象占用的大小（字节）。<br/>            Area: General Message Properties<br/>            Canonical name: PidTagMessageSize<br/>            Alternate names: PR_MESSAGE_SIZE, ptagMessageSize |
| 消息大小_扩展 | 指定 PidTagMessageSize 属性的 64 位版本（第 2.787 节）。<br/>            Area: General Message Properties<br/>            Canonical name: PidTagMessageSizeExtended<br/>            Alternate names: PR_MESSAGE_SIZE_EXTENDED, ptagMessageSizeExtended |
| MESSAGE_STATUS | 指定内容表中消息的状态。<br/>            Area: General Message Properties<br/>            Canonical name: PidTagMessageStatus<br/>            Alternate names: PR_MSG_STATUS, ptagMsgStatus |
| 消息提交ID | 包含由消息传输代理分配的消息标识符。<br/>            Area: Email<br/>            Canonical name: PidTagMessageSubmissionId<br/>            Alternate names: PR_MESSAGE_SUBMISSION_ID, ptagMessageSubmissionId |
| 消息给我 | 指示接收邮箱的所有者是此电子邮件的主要收件人之一。 <br/>            Area: General Message Properties<br/>            Canonical name: PidTagMessageToMe<br/>            Alternate names: PR_MESSAGE_TO_ME, ptagMessageToMe |
| MID | 包含当前正在同步的消息的 MID 值。<br/>            Area: ID Properties<br/>            Canonical name: PidTagMid<br/>            Alternate names: ptagMID, http://schemas.microsoft.com/exchange/mid |
| 中间名 | 指定联系人的中间名（们）。<br/>            Area: Address Properties<br/>            Canonical name: PidTagMiddleName<br/>            Alternate names: PR_MIDDLE_NAME, PR_MIDDLE_NAME_A, PR_MIDDLE_NAME_W, |
| MIME_SKELETON | 包含顶层 MIME 消息头、所有 MIME 消息体部分头以及附件。 <br/>            Area: MIME properties<br/>            Canonical name: PidTagMimeSkeleton<br/>            Alternate names: ptagMimeSkeleton |
| 移动电话号码 | 包含邮件用户的手机号码。<br/>            Area: Address Properties<br/>            Canonical name: PidTagMobileTelephoneNumber<br/>            Alternate names: PR_MOBILE_TELEPHONE_NUMBER, PR_MOBILE_TELEPHONE_NUMBER_A, |
| NATIVE_BODY | 指示用于存储消息正文的最佳可用格式。<br/>            Area: BestBody<br/>            Canonical name: PidTagNativeBody<br/>            Alternate names: PR_NATIVE_BODY_INFO, ptagNativeBodyInfo |
| NEXT_SEND_ACCT | 指定客户端当前尝试使用的发送电子邮件的服务器。<br/>            Area: Outlook Application<br/>            Canonical name: PidTagNextSendAcct<br/>            Alternate names: PR_NEXT_SEND_ACCT |
| 昵称 | 包含邮件用户的昵称。<br/>            Area: Address Properties<br/>            Canonical name: PidTagNickname<br/>            Alternate names: PR_NICKNAME, PR_NICKNAME_A, PR_NICKNAME_W, |
| NON_DELIVERY_REPORT_DIAG_CODE | 包含投递状态通知的诊断代码，参见 [RFC3464]。<br/>            Area: Email<br/>            Canonical name: PidTagNonDeliveryReportDiagCode<br/>            Alternate names: PR_NDR_DIAG_CODE, ptagNonDeliveryDiagCode |
| NON_DELIVERY_REPORT_REASON_CODE | 包含指示投递失败原因的整数值。<br/>            Area: Email<br/>            Canonical name: PidTagNonDeliveryReportReasonCode<br/>            Alternate names: PR_NDR_REASON_CODE, ptagNDRReasonCode |
| NON_DELIVERY_REPORT_STATUS_CODE | 包含投递状态通知中 Status 字段的值，参见 [RFC3464]。 <br/>            Area: Email<br/>            Canonical name: PidTagNonDeliveryReportStatusCode<br/>            Alternate names: PR_NDR_STATUS_CODE, ptagNDRStatusCode |
| 请求非收据通知 | 指定客户端是否发送未读回执。<br/>            区域: Email<br/>            规范名称: PidTagNonReceiptNotificationRequested<br/>            别名: PR_NON_RECEIPT_NOTIFICATION_REQUESTED |
| 标准化主题 | 包含消息的规范化主题。<br/>            区域: Email<br/>            规范名称: PidTagNormalizedSubject<br/>            别名: PR_NORMALIZED_SUBJECT, PR_NORMALIZED_SUBJECT_A, |
| 对象类型 | 指示服务器对象的类型。<br/>            区域: Common<br/>            规范名称: PidTagObjectType<br/>            别名: PR_OBJECT_TYPE, ptagObjectType |
| 办公室位置 | 包含邮件用户的办公地点。<br/>            区域: Address Properties<br/>            规范名称: PidTagOfficeLocation<br/>            别名: PR_OFFICE_LOCATION, PR_OFFICE_LOCATION_A, PR_OFFICE_LOCATION_W, |
| OFFLINE_ADDRESS_BOOK_CONTAINER_GUID | 表示地址列表容器对象的字符串格式 GUID。<br/>            区域: Offline Address Book Properties<br/>            规范名称: PidTagOfflineAddressBookContainerGuid<br/>            别名: PR_OAB_CONTAINER_GUID, PR_OAB_CONTAINER_GUID_W |
| OFFLINE_ADDRESS_BOOK_DISTINGUISHED_NAME | 包含 OAB 消息中包含的地址列表的 DN。<br/>            区域: Offline Address Book Properties<br/>            规范名称: PidTagOfflineAddressBookDistinguishedName<br/>            别名: PR_OAB_DN, PR_OAB_DN_W |
| OFFLINE_ADDRESS_BOOK_MESSAGE_CLASS | 包含完整 OAB 消息的消息类。<br/>            区域: Offline Address Book Properties<br/>            规范名称: PidTagOfflineAddressBookMessageClass<br/>            别名: PR_OAB_MESSAGE_CLASS |
| OFFLINE_ADDRESS_BOOK_NAME | 包含地址列表的显示名称。<br/>            区域: Offline Address Book Properties<br/>            规范名称: PidTagOfflineAddressBookName<br/>            别名: PR_OAB_NAME, PR_OAB_NAME_W |
| OFFLINE_ADDRESS_BOOK_SEQUENCE | 包含 OAB 的序列号。<br/>            区域: Offline Address Book Properties<br/>            规范名称: PidTagOfflineAddressBookSequence<br/>            别名: PR_OAB_SEQUENCE |
| OFFLINE_ADDRESS_BOOK_TRUNCATED_PROPERTIES | 包含服务器已截断或受限的属性标签列表。<br/>            区域: Offline Address Book Properties<br/>            规范名称: PidTagOfflineAddressBookTruncatedProperties<br/>            别名: PR_OAB_TRUNCATED_PROPS |
| ORDINAL_MOST | 包含一个正数，其负数小于或等于文件夹中所有任务对象的 PidLidTaskOrdinal 属性（第 2.327 节）的值。<br/>            区域: Tasks<br/>            规范名称: PidTagOrdinalMost<br/>            别名: PR_ORDINAL_MOST |
| 组织机构编号 | 包含在邮件用户组织内部使用的邮件用户标识符。<br/>            区域: Address Properties<br/>            规范名称: PidTagOrganizationalIdNumber<br/>            别名: PR_ORGANIZATIONAL_ID_NUMBER, PR_ORGANIZATIONAL_ID_NUMBER_A, |
| ORIGINAL_AUTHOR_ENTRY_ID | 包含地址簿 EntryID 结构（[MS-OXCDATA] 第 2.2.5.2 节），并在报告消息中定义以标识发送原始消息的用户。<br/>            区域: Email<br/>            规范名称: PidTagOriginalAuthorEntryId<br/>            别名: PR_ORIGINAL_AUTHOR_ENTRYID |
| 原始作者姓名 | 包含报告消息引用的原始消息发送者的显示名称。<br/>            区域: Email<br/>            规范名称: PidTagOriginalAuthorName<br/>            别名: PR_ORIGINAL_AUTHOR_NAME_W |
| 原始_投递_时间 | 包含原始消息的投递时间（UTC）。<br/>            区域: General Message Properties<br/>            规范名称: PidTagOriginalDeliveryTime<br/>            别名: PR_ORIGINAL_DELIVERY_TIME, ptagOriginalDeliveryTime |
| 原始_显示_BCC | 包含原始消息中 PidTagDisplayBcc 属性（第 2.665 节）的值。<br/>            区域: General Message Properties<br/>            规范名称: PidTagOriginalDisplayBcc<br/>            别名: PR_ORIGINAL_DISPLAY_BCC, PR_ORIGINAL_DISPLAY_BCC_A, ptagOriginalDisplayBcc, PR_ORIGINAL_DISPLAY_BCC_W, |
| 原始_显示_CC | 包含原始消息中 PidTagDisplayCc 属性（第 2.666 节）的值。<br/>            区域: General Message Properties<br/>            规范名称: PidTagOriginalDisplayCc<br/>            别名: PR_ORIGINAL_DISPLAY_CC, PR_ORIGINAL_DISPLAY_CC_A, ptagOriginalDisplayCc, PR_ORIGINAL_DISPLAY_CC_W, |
| 原始_显示_收件人 | 包含原始邮件中 PidTagDisplayTo 属性（第 2.669 节）的值。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalDisplayTo<br/>            替代名称: PR_ORIGINAL_DISPLAY_TO, PR_ORIGINAL_DISPLAY_TO_A, ptagOriginalDisplayTo, PR_ORIGINAL_DISPLAY_TO_W, |
| ORIGINAL_ENTRY_ID | 包含对象的原始 EntryID。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalEntryId<br/>            替代名称: PR_ORIGINAL_ENTRYID, ptagOriginalEntryId |
| ORIGINAL_MESSAGE_CLASS | 指定原始邮件中的 PidTagMessageClass 属性（[MS-OXCMSG] 第 2.2.1.3 节）。 <br/>            区域: 安全消息属性<br/>            标准名称: PidTagOriginalMessageClass<br/>            替代名称: PR_ORIG_MESSAGE_CLASS, PR_ORIG_MESSAGE_CLASS_A, PR_ORIG_MESSAGE_CLASS_W |
| ORIGINAL_MESSAGE_ID | 包含在回复或重新发送的邮件中原始邮件的消息 ID。<br/>            区域: 邮件<br/>            标准名称: PidTagOriginalMessageId<br/>            替代名称: ptagOriginalInternetMessageID, OriginalMessageId |
| ORIGINAL_SENDER_ADDRESS_TYPE | 包含原始邮件发送者的 PidTagSenderAddressType 属性（第 2.991 节）的值。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSenderAddressType<br/>            替代名称: PR_ORIGINAL_SENDER_ADDRTYPE, PR_ORIGINAL_SENDER_ADDRTYPE_A, ptagOriginalSenderAddrType, PR_ORIGINAL_SENDER_ADDRTYPE_W |
| 原始_发件人_电子邮件_地址 | 包含原始邮件发送者的 PidTagSenderEmailAddress 属性（第 2.992 节）的值。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSenderEmailAddress<br/>            替代名称: PR_ORIGINAL_SENDER_EMAIL_ADDRESS, PR_ORIGINAL_SENDER_EMAIL_ADDRESS_A, PR_ORIGINAL_SENDER_EMAIL_ADDRESS_W |
| ORIGINAL_SENDER_ENTRY_ID | 包含在投递报告消息上设置的地址簿 EntryID。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSenderEntryId<br/>            替代名称: PR_ORIGINAL_SENDER_ENTRYID, ptagOriginalSenderEntryId |
| 原始_发件人_名称 | 包含原始邮件发送者的 PidTagSenderName 属性（第 2.995 节）的值，并在投递报告消息中设置。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSenderName<br/>            替代名称: PR_ORIGINAL_SENDER_NAME, PR_ORIGINAL_SENDER_NAME_A, ptagOriginalSenderName, PR_ORIGINAL_SENDER_NAME_W, |
| 原始发送者搜索键 | 包含在原始电子邮件上设置的地址簿搜索键。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSenderSearchKey<br/>            替代名称: PR_ORIGINAL_SENDER_SEARCH_KEY, ptagOriginalSenderSearchKey |
| 原始敏感度 | 包含原始电子邮件的敏感度值。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSensitivity<br/>            替代名称: PR_ORIGINAL_SENSITIVITY, ptagOriginalSensitivity |
| ORIGINAL_SENT_REPRESENTING_ADDRESS_TYPE | 包含由原始电子邮件发送者代表的最终用户的地址类型。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSentRepresentingAddressType<br/>            替代名称: PR_ORIGINAL_SENT_REPRESENTING_ADDRTYPE, PR_ORIGINAL_SENT_REPRESENTING_ADDRTYPE_W |
| 原始已发送表示电子邮件地址 | 包含由原始电子邮件发送者代表的最终用户的电子邮件地址。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSentRepresentingEmailAddress<br/>            替代名称: PR_ORIGINAL_SENT_REPRESENTING_EMAIL_ADDRESS, PR_ORIGINAL_SENT_REPRESENTING_EMAIL_ADDRESS_W |
| ORIGINAL_SENT_REPRESENTING_ENTRY_ID | 标识包含由原始邮件发送者代表的最终用户的条目标识符的地址簿 EntryID。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSentRepresentingEntryId<br/>            替代名称: PR_ORIGINAL_SENT_REPRESENTING_ENTRYID, ptagOriginalSentRepresentingEntryId |
| 原始已发送表示名称 | 包含由原始电子邮件发送者代表的最终用户的显示名称。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSentRepresentingName<br/>            替代名称: PR_ORIGINAL_SENT_REPRESENTING_NAME, PR_ORIGINAL_SENT_REPRESENTING_NAME_W |
| 原始已发送表示搜索键 | 标识包含由原始邮件发送者代表的最终用户的 SearchKey 的地址簿搜索键。 <br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSentRepresentingSearchKey<br/>            替代名称: PR_ORIGINAL_SENT_REPRESENTING_SEARCH_KEY, ptagOriginalSentRepresentingSearchKey |
| 原始主题 | 指定原始邮件的主题。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSubject<br/>            替代名称: PR_ORIGINAL_SUBJECT, PR_ORIGINAL_SUBJECT_A, ptagOriginalSubject, |
| 原始提交时间 | 指定原始电子邮件的提交日期和时间（UTC）。<br/>            区域: 常规消息属性<br/>            标准名称: PidTagOriginalSubmitTime<br/>            替代名称: PR_ORIGINAL_SUBMIT_TIME, ptagOriginalSubmitTime, |
| 请求发件人投递报告 | 指示电子邮件发送者是否请求从消息系统获取邮件投递回执。 <br/>            区域: MIME 属性<br/>            标准名称: PidTagOriginatorDeliveryReportRequested<br/>            替代名称: PR_ORIGINATOR_DELIVERY_REPORT_REQUESTED, |
| 请求发件人未投递报告 | 指定电子邮件发送者是否请求抑制未送达回执。<br/>            区域: MIME Properties<br/>            规范名称: PidTagOriginatorNonDeliveryReportRequested<br/>            别名: PR_ORIGINATOR_NON_DELIVERY_REPORT_REQUESTED |
| OSC_SYNC_ENABLED | 指定是否由服务器处理与外部源的联系人同步。 <br/>            区域: Contact Properties<br/>            规范名称: PidTagOscSyncEnabled<br/>            别名: PR_OSC_SYNC_ENABLEDONSERVER |
| 其他地址城市 | 包含邮件用户的其他地区名称，例如城镇或城市。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherAddressCity<br/>            别名: PR_OTHER_ADDRESS_CITY, PR_OTHER_ADDRESS_CITY_A, |
| 其他地址国家 | 包含邮件用户的其他国家/地区名称。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherAddressCountry<br/>            别名: PR_OTHER_ADDRESS_COUNTRY, PR_OTHER_ADDRESS_COUNTRY_A, |
| 其他地址邮政编码 | 包含邮件用户的其他邮政地址的邮政编码。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherAddressPostalCode<br/>            别名: PR_OTHER_ADDRESS_POSTAL_CODE, PR_OTHER_ADDRESS_POSTAL_CODE_A, |
| 其他地址邮政信箱 | 包含邮件用户的其他邮政信箱的号码或标识符。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherAddressPostOfficeBox<br/>            别名: PR_OTHER_ADDRESS_POST_OFFICE_BOX, PR_OTHER_ADDRESS_POST_OFFICE_BOX_A, PR_OTHER_ADDRESS_POST_OFFICE_BOX_W, |
| 其他地址州或省 | 包含邮件用户的其他州或省的名称。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherAddressStateOrProvince<br/>            别名: PR_OTHER_ADDRESS_STATE_OR_PROVINCE, PR_OTHER_ADDRESS_STATE_OR_PROVINCE_A, PR_OTHER_ADDRESS_STATE_OR_PROVINCE_W, |
| 其他地址街道 | 包含邮件用户的其他街道地址。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherAddressStreet<br/>            别名: PR_OTHER_ADDRESS_STREET, PR_OTHER_ADDRESS_STREET_A, |
| 其他_电话号码 | 包含邮件用户的备用电话号码。<br/>            区域: Address Properties<br/>            规范名称: PidTagOtherTelephoneNumber<br/>            别名: PR_OTHER_TELEPHONE_NUMBER, PR_OTHER_TELEPHONE_NUMBER_A, |
| OUT_OF_OFFICE_STATE | 指示用户是否处于离开办公室状态（OOF）。<br/>            区域: Message Store Properties<br/>            规范名称: PidTagOutOfOfficeState<br/>            别名: PR_OOF_STATE, ptagOOFState |
| OWNER_APPOINTMENT_ID | 指定用户邮箱中所有日历对象之间的准唯一值。<br/>            区域: Appointment<br/>            规范名称: PidTagOwnerAppointmentId<br/>            别名: PR_OWNER_APPT_ID, http://schemas.microsoft.com/mapi/owner_appt_id |
| 呼叫器_电话号码 | 包含邮件用户的传呼电话号码。<br/>            区域: Address Properties<br/>            规范名称: PidTagPagerTelephoneNumber<br/>            别名: PR_PAGER_TELEPHONE_NUMBER, PR_PAGER_TELEPHONE_NUMBER_A, |
| PARENT_ENTRY_ID | 包含消息或子文件夹所在文件夹的 EntryID。<br/>            区域: ID Properties<br/>            规范名称: PidTagParentEntryId<br/>            别名: PR_PARENT_ENTRYID, ptagParentEntryId |
| PARENT_FOLDER_ID | 包含一个值，该值包含文件夹 ID（FID），如 [MS-OXCDATA] 第 2.2.1.1 节所指定，用于标识正在同步的消息对象的父文件夹。<br/>            区域: ID Properties<br/>            规范名称: PidTagParentFolderId<br/>            别名: ptagParentFID |
| 父项_键 | 包含用于关联原始消息及其报告的搜索键。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagParentKey<br/>            别名: PR_PARENT_KEY, ptagParentKey |
| 父源键 | 包含文件夹上的一个值，该值包含父文件夹的 PidTagSourceKey 属性（第 2.1012 节）。<br/>            区域: ExchangeNonTransmittableReserved<br/>            规范名称: PidTagParentSourceKey<br/>            别名: PR_PARENT_SOURCE_KEY |
| 个人_主页 | 包含邮件用户个人主页的 URL。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagPersonalHomePage<br/>            别名: PR_PERSONAL_HOME_PAGE, PR_PERSONAL_HOME_PAGE_A, |
| POLICY_TAG | 指定保留标签的 GUID。<br/>            区域: Archive<br/>            规范名称: PidTagPolicyTag<br/>            别名: PR_POLICY_TAG, ptagPolicyTag |
| 邮政地址 | 包含邮件用户的邮政地址。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagPostalAddress<br/>            别名: PR_POSTAL_ADDRESS, PR_POSTAL_ADDRESS_A, PR_POSTAL_ADDRESS_W, |
| 邮政编码 | 包含邮件用户邮政地址的邮政编码。<br/>            Area: MapiMailUser<br/>            Canonical name: PidTagPostalCode<br/>            Alternate names: PR_POSTAL_CODE, PR_POSTAL_CODE_A, PR_POSTAL_CODE_W, PR_BUSINESS_ADDRESS_POSTAL_CODE, PR_BUSINESS_ADDRESS_POSTAL_CODE_A, |
| 发布邮政信箱 | 包含邮件用户邮政信箱的号码或标识符。<br/>            Area: MapiMailUser<br/>            Canonical name: PidTagPostOfficeBox<br/>            Alternate names: PR_POST_OFFICE_BOX, PR_POST_OFFICE_BOX_A, PR_POST_OFFICE_BOX_W, PR_BUSINESS_ADDRESS_POST_OFFICE_BOX, PR_BUSINESS_ADDRESS_POST_OFFICE_BOX_A, |
| 前任更改列表 | 包含一个值，该值包含 PredecessorChangeList 结构的序列化表示。 <br/>            Area: Sync<br/>            Canonical name: PidTagPredecessorChangeList<br/>            Alternate names: PR_PREDECESSOR_CHANGE_LIST |
| 主要传真号码 | 包含邮件用户主要传真机的电话号码。<br/>            Area: MapiMailUser<br/>            Canonical name: PidTagPrimaryFaxNumber<br/>            Alternate names: PR_PRIMARY_FAX_NUMBER, PR_PRIMARY_FAX_NUMBER_A, |
| PRIMARY_SEND_ACCOUNT | 指定客户端用于发送电子邮件的首个服务器。<br/>            Area: MapiNonTransmittable<br/>            Canonical name: PidTagPrimarySendAccount<br/>            Alternate names: PR_PRIMARY_SEND_ACCT |
| 主要电话号码 | 包含邮件用户的主要电话号码。<br/>            Area: MapiMailUser<br/>            Canonical name: PidTagPrimaryTelephoneNumber<br/>            Alternate names: PR_PRIMARY_TELEPHONE_NUMBER, PR_PRIMARY_TELEPHONE_NUMBER_A, PR_PRIMARY_TELEPHONE_NUMBER_W |
| 优先级 | 指示客户端请求的消息在消息系统中发送的优先级。 <br/>            Area: Email<br/>            Canonical name: PidTagPriority<br/>            Alternate names: PR_PRIORITY, ptagPriority, urn:schemas:httpmail:priority, |
| PROCESSED | 指示客户端是否已经处理了收到的任务通信。<br/>            Area: Calendar<br/>            Canonical name: PidTagProcessed<br/>            Alternate names: PR_PROCESSED |
| 职业 | 包含邮件用户业务线的名称。<br/>            Area: MapiMailUser<br/>            Canonical name: PidTagProfession<br/>            Alternate names: PR_PROFESSION, PR_PROFESSION_A, PR_PROFESSION_W, |
| PROHIBIT_RECEIVE_QUOTA | 用户在邮箱中允许累计的最大大小（以千字节为单位），超过此大小后将不再向其邮箱投递邮件。 <br/>            Area: Exchange Administrative<br/>            Canonical name: PidTagProhibitReceiveQuota<br/>            Alternate names: PR_PROHIBIT_RECEIVE_QUOTA, ptagProhibitReceiveQuota |
| PROHIBIT_SEND_QUOTA | 用户在邮箱中允许累计的最大大小（以千字节为单位），超过此大小后用户将无法再发送任何邮件。 <br/>            Area: ExchangeAdministrative<br/>            Canonical name: PidTagProhibitSendQuota<br/>            Alternate names: PR_PROHIBIT_SEND_QUOTA, ptagProhibitSendQuota |
| PURPORTED_SENDER_DOMAIN | 包含负责传输当前消息的域。<br/>            Area: TransportEnvelope<br/>            Canonical name: PidTagPurportedSenderDomain<br/>            Alternate names: PR_PURPORTED_SENDER_DOMAIN |
| 无线电话号码 | 包含邮件用户的无线电话号码。<br/>            Area: MapiMailUser<br/>            Canonical name: PidTagRadioTelephoneNumber<br/>            Alternate names: PR_RADIO_TELEPHONE_NUMBER, PR_RADIO_TELEPHONE_NUMBER_A, PR_RADIO_TELEPHONE_NUMBER_W |
| READ | 指示消息是否已被阅读。<br/>            Area: MapiNonTransmittable Property set<br/>            Canonical name: PidTagRead<br/>            Alternate names: PR_READ, ptagRead, urn:schemas:httpmail:read |
| READ_RECEIPT_ADDRESS_TYPE | 包含收取已读回执的最终用户的地址类型。<br/>            Area: Transport Envelope<br/>            Canonical name: PidTagReadReceiptAddressType<br/>            Alternate names: ptagReadReceiptAddrType, ReadReceiptAddrType |
| READ_RECEIPT_EMAIL_ADDRESS | 包含收取已读回执的最终用户的电子邮件地址。<br/>            Area: Transport Envelope<br/>            Canonical name: PidTagReadReceiptEmailAddress<br/>            Alternate names: ptagReadReceiptEmailAddr, ReadReceiptEmailAddress |
| READ_RECEIPT_ENTRY_ID | 包含地址簿的 EntryID。<br/>            Area: MapiEnvelope<br/>            Canonical name: PidTagReadReceiptEntryId<br/>            Alternate names: PR_READ_RECEIPT_ENTRYID, ptagReadReceiptEntryId |
| READ_RECEIPT_NAME | 包含收件人（即阅读回执的目标终端用户）的显示名称。<br/>            区域：Transport Envelope<br/>            规范名称：PidTagReadReceiptName<br/>            别名：ptagReadReceiptDisplayName, ReadReceiptDisplayName |
| READ_RECEIPT_REQUESTED | 指定当此电子邮件被阅读或打开时，发送者是否请求所有收件人发送阅读回执。 <br/>            区域：Email<br/>            规范名称：PidTagReadReceiptRequested<br/>            别名：PR_READ_RECEIPT_REQUESTED, ptagReadReceiptRequested, |
| READ_RECEIPT_SEARCH_KEY | 包含地址簿搜索键。<br/>            区域：MapiEnvelope<br/>            规范名称：PidTagReadReceiptSearchKey<br/>            别名：PR_READ_RECEIPT_SEARCH_KEY, ptagReadReceiptSearchKey |
| READ_RECEIPT_SMTP_ADDRESS | 包含收件人（即阅读回执的目标用户）的 SMTP 电子邮件地址。<br/>            区域：Mail<br/>            规范名称：PidTagReadReceiptSmtpAddress<br/>            别名：ptagRecipientReadReceiptSmtpAddress |
| RECEIPT_TIME | 包含消息处置通知的发送时间，依据 [RFC3798]。<br/>            区域：Email<br/>            规范名称：PidTagReceiptTime<br/>            别名：PR_RECEIPT_TIME, ptagReceiptTime |
| RECEIVED_BY_ADDRESS_TYPE | 包含电子邮件接收者的电子邮件地址类型。<br/>            区域：MapiEnvelope<br/>            规范名称：PidTagReceivedByAddressType<br/>            别名：PR_RECEIVED_BY_ADDRTYPE, PR_RECEIVED_BY_ADDRTYPE_A, ptagReceivedByAddrType, PR_RECEIVED_BY_ADDRTYPE_W |
| RECEIVED_BY_EMAIL_ADDRESS | 包含电子邮件接收者的电子邮件地址。<br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedByEmailAddress<br/>            别名：PR_RECEIVED_BY_EMAIL_ADDRESS, PR_RECEIVED_BY_EMAIL_ADDRESS_A, PR_RECEIVED_BY_EMAIL_ADDRESS_W |
| RECEIVED_BY_ENTRY_ID | 包含接收该电子邮件对象的邮箱的地址簿 EntryID。<br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedByEntryId<br/>            别名：PR_RECEIVED_BY_ENTRYID |
| 接收者名称 | 包含电子邮件接收者的显示名称。<br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedByName<br/>            别名：PR_RECEIVED_BY_NAME, PR_RECEIVED_BY_NAME_A, PR_RECEIVED_BY_NAME_W |
| 通过搜索键接收 | 标识包含二进制可比较键的地址簿搜索键，该键用于在搜索时识别关联对象。 <br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedBySearchKey<br/>            别名：PR_RECEIVED_BY_SEARCH_KEY |
| RECEIVED_BY_SMTP_ADDRESS | 包含电子邮件接收者的 SMTP 电子邮件地址。<br/>            区域：Mail<br/>            规范名称：PidTagReceivedBySmtpAddress<br/>            别名：ptagRecipientRcvdBySmtpAddress |
| RECEIVED_REPRESENTING_ADDRESS_TYPE | 包含由接收邮箱所有者代表的终端用户的电子邮件地址类型。 <br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedRepresentingAddressType<br/>            别名：PR_RCVD_REPRESENTING_ADDRTYPE, PR_RCVD_REPRESENTING_ADDRTYPE_A, ptagRcvdRepresentingAddrType, PR_RCVD_REPRESENTING_ADDRTYPE_W |
| RECEIVED_REPRESENTING_EMAIL_ADDRESS | 包含由接收邮箱所有者代表的终端用户的电子邮件地址。 <br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedRepresentingEmailAddress<br/>            别名：PR_RCVD_REPRESENTING_EMAIL_ADDRESS, PR_RCVD_REPRESENTING_EMAIL_ADDRESS_A, PR_RCVD_REPRESENTING_EMAIL_ADDRESS_W |
| RECEIVED_REPRESENTING_ENTRY_ID | 包含一个地址簿 EntryID，用于标识由接收邮箱所有者代表的终端用户。 <br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedRepresentingEntryId<br/>            别名：PR_RCVD_REPRESENTING_ENTRYID, ptagRcvdRepresentingEntryId |
| RECEIVED_REPRESENTING_NAME | 包含由接收邮箱所有者代表的终端用户的显示名称。<br/>            区域：Address Properties<br/>            规范名称：PidTagReceivedRepresentingName<br/>            别名：PR_RCVD_REPRESENTING_NAME, PR_RCVD_REPRESENTING_NAME_A, ptagRcvdRepresentingName, PR_RCVD_REPRESENTING_NAME_W |
| RECEIVED_REPRESENTING_SEARCH_KEY | 标识一个地址簿搜索键，该键包含由接收邮箱所有者代表的最终用户的二进制可比较键。 <br/>            区域：地址属性<br/>            规范名称：PidTagReceivedRepresentingSearchKey<br/>            替代名称：PR_RCVD_REPRESENTING_SEARCH_KEY, ptagRcvdRepresentingSearchKey |
| RECEIVED_REPRESENTING_SMTP_ADDRESS | 包含由接收邮箱所有者代表的用户的 SMTP 电子邮件地址。 <br/>            区域：邮件<br/>            规范名称：PidTagReceivedRepresentingSmtpAddress<br/>            替代名称：ptagRecipientRcvdRepresentingSmtpAddress |
| RECIPIENT_DISPLAY_NAME | 指定收件人的显示名称。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientDisplayName<br/>            替代名称：PR_RECIPIENT_DISPLAY_NAME, PR_RECIPIENT_DISPLAY_NAME_W |
| RECIPIENT_ENTRY_ID | 标识一个指定收件人的地址簿对象。<br/>            区域：ID 属性<br/>            规范名称：PidTagRecipientEntryId<br/>            替代名称：PR_RECIPIENT_ENTRYID, ptagRecipientEntryId |
| RECIPIENT_FLAGS | 指定描述收件人状态的位字段。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientFlags<br/>            替代名称：PR_RECIPIENT_FLAGS |
| RECIPIENT_ORDER | 指定当前收件人在收件人表中的位置。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientOrder<br/>            替代名称：PR_RECIPIENT_ORDER, ptagRecipientOrder |
| RECIPIENT_PROPOSED | 指示与会者提出了新的日期和/或时间。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientProposed<br/>            替代名称：PR_RECIPIENT_PROPOSED, ptagRecipientProposed |
| RECIPIENT_PROPOSED_END_TIME | 指示与会者在反提议中请求的会议结束时间。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientProposedEndTime<br/>            替代名称：PR_RECIPIENT_PROPOSEDENDTIME, ptagRecipientProposedEndTime |
| RECIPIENT_PROPOSED_START_TIME | 指示与会者在反提议中请求的会议开始时间。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientProposedStartTime<br/>            替代名称：PR_RECIPIENT_PROPOSEDSTARTTIME, ptagRecipientProposedStartTime |
| 禁止重新分配收件人 | 指定在转发电子邮件时是否禁止为该邮件添加额外或不同的收件人。 <br/>            区域：MapiEnvelope<br/>            规范名称：PidTagRecipientReassignmentProhibited<br/>            替代名称：PR_RECIPIENT_REASSIGNMENT_PROHIBITED, ptagRecipientReassignmentProhibited |
| RECIPIENT_TRACK_STATUS | 指示与会者返回的响应状态。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientTrackStatus<br/>            替代名称：PR_RECIPIENT_TRACKSTATUS, ptagRecipientTrackStatus |
| RECIPIENT_TRACK_STATUS_TIME | 指示与会者作出回应的日期和时间。<br/>            区域：传输收件人<br/>            规范名称：PidTagRecipientTrackStatusTime<br/>            替代名称：PR_RECIPIENT_TRACKSTATUS_TIME, ptagRecipientTrackStatusTime |
| 收件人类型 | 表示消息中收件人的收件人类型。<br/>            区域：MapiRecipient<br/>            规范名称：PidTagRecipientType<br/>            替代名称：PR_RECIPIENT_TYPE, ptagRecipientType |
| 记录键 | 包含特定对象的唯一二进制可比较标识符。<br/>            区域：ID 属性<br/>            规范名称：PidTagRecordKey<br/>            替代名称：PR_RECORD_KEY, ptagRecordKey |
| 转介人名称 | 包含邮件用户的推荐人名称。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagReferredByName<br/>            替代名称：PR_REFERRED_BY_NAME, PR_REFERRED_BY_NAME_A, PR_REFERRED_BY_NAME_W |
| REMINDERS_ONLINE_ENTRY_ID | 包含提醒文件夹的 EntryID。<br/>            区域: MapiContainer<br/>            规范名称: PidTagRemindersOnlineEntryId<br/>            别名: PR_REM_ONLINE_ENTRYID, ptagRemOnlineEntryId |
| REMOTE_MESSAGE_TRANSFER_AGENT | 包含交付状态通知中 Remote-MTA 字段的值，如 [RFC3464] 所指定。<br/>            区域: Email<br/>            规范名称: PidTagRemoteMessageTransferAgent<br/>            别名: PR_DSN_REMOTE_MTA, ptagDsnRemoteMta |
| 渲染位置 | 表示在主消息文本中渲染附件时使用的偏移量（以渲染字符计）。<br/>            区域: MapiAttachment<br/>            规范名称: PidTagRenderingPosition<br/>            别名: PR_RENDERING_POSITION, ptagRenderingPosition |
| 回复收件人条目 | 标识用于接收回复的收件人的地址簿 EntryID 的 FlatEntryList 结构（[MS-OXCDATA] 第 2.3.3 节）。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReplyRecipientEntries<br/>            别名: PR_REPLY_RECIPIENT_ENTRIES, ptagReplyRecipientEntries, |
| 回复收件人名称 | 包含接收回复的收件人的显示名称列表。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReplyRecipientNames<br/>            别名: PR_REPLY_RECIPIENT_NAMES, PR_REPLY_RECIPIENT_NAMES_A, ptagReplyRecipientNames, PR_REPLY_RECIPIENT_NAMES_W |
| 请求回复 | 指示是否请求对 Message 对象进行回复。<br/>            区域: MapiRecipient<br/>            规范名称: PidTagReplyRequested<br/>            别名: PR_REPLY_REQUESTED, ptagReplyRequested |
| REPLY_TEMPLATE_ID | 包含指向回复模板的 GUID 值。<br/>            区域: Rules<br/>            规范名称: PidTagReplyTemplateId<br/>            别名: PR_REPLY_TEMPLATE_ID, ptagReplyTemplateId |
| 回复时间 | 指定发送者为相关工作项设定的截止时间（UTC）。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReplyTime<br/>            别名: PR_REPLY_TIME, urn:schemas:httpmail:reply-by, |
| REPORT_DISPOSITION | 包含一个字符串，指示原始消息是显示给用户还是被删除（仅限报告消息）。<br/>            区域: Email<br/>            规范名称: PidTagReportDisposition<br/>            别名: PR_REPORT_DISPOSITION_W |
| REPORT_DISPOSITION_MODE | 包含客户端代表用户执行的操作描述（仅限报告消息）。<br/>            区域: Email<br/>            规范名称: PidTagReportDispositionMode<br/>            别名: PR_REPORT_DISPOSITION_MODE_W |
| REPORT_ENTRY_ID | 指定用于标识生成报告消息的应用程序的 entry ID。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReportEntryId<br/>            别名: PR_REPORT_ENTRYID, ptagReportEntryId |
| REPORTING_MESSAGE_TRANSFER_AGENT | 包含交付状态通知中 Reporting-MTA 字段的值，如 [RFC3464] 所指定。<br/>            区域: Email<br/>            规范名称: PidTagReportingMessageTransferAgent<br/>            别名: ptagDsnReportingMta |
| 报告名称 | 包含生成报告消息的实体（通常为服务器代理）的显示名称。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReportName<br/>            别名: PR_REPORT_NAME, PR_REPORT_NAME_A, PR_REPORT_NAME_W |
| 报告搜索键 | 包含表示生成报告消息的实体（通常为服务器代理）的地址簿搜索键。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReportSearchKey<br/>            别名: PR_REPORT_SEARCH_KEY, ptagReportSearchKey |
| 报告标签 | 包含用于关联报告和原始消息的数据。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagReportTag<br/>            别名: PR_REPORT_TAG, ptagReportTag |
| 报告文本 | 包含报告消息的可选文本。<br/>            区域: MapiMessage<br/>            规范名称: PidTagReportText<br/>            别名: PR_REPORT_TEXT, PR_REPORT_TEXT_A, ptagReportText, PR_REPORT_TEXT_W |
| 报告时间 | 指示由 PidTagJunkIncludeContacts 属性（第 2.749 节）控制的联系人列表上次更新时间。<br/>            区域: MapiEnvelope Property set<br/>            规范名称: PidTagReportTime<br/>            别名: PR_REPORT_TIME, ptagReportTime, |
| 解析_方法 | 指定如何解决与该消息的任何冲突。<br/>            区域: MapiStatus<br/>            规范名称: PidTagResolveMethod<br/>            别名: PR_RESOLVE_METHOD, ptagResolveMethod |
| 请求响应 | 指示是否请求对 Message 对象进行响应。<br/>            区域: MapiEnvelope Property set<br/>            规范名称: PidTagResponseRequested<br/>            别名: PR_RESPONSE_REQUESTED, urn:schemas:calendar:responserequested, |
| 责任 | 指定是否有其他邮件代理确保该消息将被投递。<br/>            区域: MapiNonTransmittable<br/>            规范名称: PidTagResponsibility<br/>            备用名称: PR_RESPONSIBILITY, ptagResponsibility |
| RETENTION_DATE | 指定在 UTC 时间中，服务器在此日期之后使 Message 对象过期。<br/>            区域: Archive<br/>            规范名称: PidTagRetentionDate<br/>            备用名称: PR_RETENTION_DATE, ptagRetentionDate |
| RETENTION_FLAGS | 包含指定项目的保留标签或存档标签的状态或性质的标志。<br/>            区域: Archive<br/>            规范名称: PidTagRetentionFlags<br/>            备用名称: PR_RETENTION_FLAGS, ptagRetentionFlags |
| RETENTION_PERIOD | 指定 Message 对象可以保持未存档的天数。<br/>            区域: Archive<br/>            规范名称: PidTagRetentionPeriod<br/>            备用名称: PR_RETENTION_PERIOD, ptagRetentionPeriod |
| 权限 | 指定用户的文件夹权限。<br/>            区域: ExchangeFolder<br/>            规范名称: PidTagRights<br/>            备用名称: PR_RIGHTS, ptagRights |
| ROAMING_DATATYPES | 包含一个位掩码，指示消息上存在哪些流属性。<br/>            区域: Configuration<br/>            规范名称: PidTagRoamingDatatypes<br/>            备用名称: PR_ROAMING_DATATYPES |
| ROAMING_DICTIONARY | 包含字典流，如 [MS-OXOCFG] 第 2.2.5.1 节所指定。<br/>            区域: Configuration<br/>            规范名称: PidTagRoamingDictionary<br/>            备用名称: PR_ROAMING_DICTIONARY |
| ROAMING_XML_STREAM | 包含 XML 流，如 [MS-OXOCFG] 第 2.2.5.2 节所指定。<br/>            区域: Configuration<br/>            规范名称: PidTagRoamingXmlStream<br/>            备用名称: PR_ROAMING_XMLSTREAM |
| 行标识 | 包含消息收件人表中收件人的唯一标识符。<br/>            区域: MapiCommon<br/>            规范名称: PidTagRowid<br/>            备用名称: PR_ROWID, ptagRowId |
| 行类型 | 标识该行的类型。<br/>            区域: MapiNonTransmittable<br/>            规范名称: PidTagRowType<br/>            备用名称: PR_ROW_TYPE, ptagRowType |
| RTF_已压缩 | 包含压缩 RTF 格式的消息正文文本。<br/>            区域: Email<br/>            规范名称: PidTagRtfCompressed<br/>            备用名称: PR_RTF_COMPRESSED, ptagRTFCompressed |
| RTF_同步中 | 指示 PidTagBody 属性（第 2.609 节）和 PidTagRtfCompressed 属性（第 2.932 节）是否包含相同的文本（忽略格式）。 <br/>            区域: Email<br/>            规范名称: PidTagRtfInSync<br/>            备用名称: PR_RTF_IN_SYNC, ptagRTFInSync |
| 规则_操作_编号 | 包含失败的规则操作的索引。<br/>            区域: ExchangeMessageReadOnly<br/>            规范名称: PidTagRuleActionNumber<br/>            备用名称: PR_RULE_ACTION_NUMBER, ptagRuleActionNumber |
| 规则_操作 | 包含与规则关联的一组操作。<br/>            区域: Server-Side Rules Properties<br/>            规范名称: PidTagRuleActions<br/>            备用名称: PR_RULE_ACTIONS, ptagRuleActions |
| 规则_操作_类型 | 包含失败规则的 ActionType 字段（[MS-OXORULE] 第 2.2.5.1 节）。<br/>            区域: ExchangeMessageReadOnly<br/>            规范名称: PidTagRuleActionType<br/>            备用名称: PR_RULE_ACTION_TYPE, ptagRuleActionType |
| 规则_条件 | 定义在何种条件下执行规则操作。<br/>            区域: Server-Side Rules Properties<br/>            规范名称: PidTagRuleCondition<br/>            备用名称: PR_RULE_CONDITION, ptagRuleCondition |
| 规则_错误 | 包含指示在规则执行期间遇到错误原因的错误代码。 <br/>            区域: ExchangeMessageReadOnly<br/>            规范名称: PidTagRuleError<br/>            备用名称: PR_RULE_ERROR, ptagRuleError |
| RULE_FOLDER_ENTRY_ID | 包含触发生成 DAM 的规则所在文件夹的 EntryID。 <br/>            区域: ExchangeMessageReadOnly<br/>            规范名称: PidTagRuleFolderEntryId<br/>            备用名称: PR_RULE_FOLDER_ENTRYID, ptagRuleFolderEntryId |
| RULE_ID | 指定由消息服务器在首次创建规则时为每个规则生成的唯一标识符。 <br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleId<br/>            Alternate names: PR_RULE_ID, ptagRuleId |
| RULE_IDS | 包含通过连接 PidTagRuleId 属性获得的缓冲区（章节属性（第 2.625 节））。 <br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleIds<br/>            Alternate names: PR_RULE_IDS, ptagRuleIds |
| RULE_LEVEL | 包含 0x00000000。此属性未使用。<br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleLevel<br/>            Alternate names: PR_RULE_LEVEL, ptagRuleLevel |
| RULE_MESSAGE_LEVEL | 包含 0x00000000。设置在 FAI 消息上。<br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageLevel<br/>            Alternate names: PR_RULE_MSG_LEVEL, ptagRuleMsgLevel |
| RULE_MESSAGE_NAME | 指定规则的名称。设置在 FAI 消息上。<br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageName<br/>            Alternate names: ptagRuleMsgName |
| RULE_MESSAGE_PROVIDER | 标识拥有该规则的客户端应用程序。设置在 FAI 消息上。<br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageProvider<br/>            Alternate names: ptagRuleMsgProvider |
| RULE_MESSAGE_PROVIDER_DATA | 包含由客户端设置的供客户端专用的不透明数据。设置在 FAI 消息上。 <br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageProviderData<br/>            Alternate names: PR_RULE_MSG_PROVIDER_DATA, ptagRuleMsgProviderData |
| RULE_MESSAGE_SEQUENCE | 包含用于确定规则评估和执行顺序的值。设置在 FAI 消息上。 <br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageSequence<br/>            Alternate names: PR_RULE_MSG_SEQUENCE, ptagRuleMsgSequence |
| RULE_MESSAGE_STATE | 包含指定规则状态的标志。设置在 FAI 消息上。<br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageState<br/>            Alternate names: PR_RULE_MSG_STATE, ptagRuleMsgState |
| RULE_MESSAGE_USER_FLAGS | 包含客户端为其专用而设置的不透明属性。设置在 FAI 消息上。 <br/>            Area: ExchangeNonTransmittableReserved<br/>            Canonical name: PidTagRuleMessageUserFlags<br/>            Alternate names: PR_RULE_MSG_USER_FLAGS, ptagRuleMsgUserFlags |
| RULE_NAME | 指定规则的名称。<br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleName<br/>            Alternate names: PR_RULE_NAME, PR_RULE_NAME_A, ptagRuleName, PR_RULE_NAME_W |
| RULE_PROVIDER | 一个标识拥有规则的客户端应用程序的字符串。<br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleProvider<br/>            Alternate names: PR_RULE_PROVIDER, ptagRuleProvider, PR_RULE_PROVIDER_W |
| RULE_PROVIDER_DATA | 包含由客户端设置的供客户端专用的不透明数据。<br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleProviderData<br/>            Alternate names: PR_RULE_PROVIDER_DATA, ptagRuleProviderData |
| RULE_SEQUENCE | 包含用于确定规则评估和执行顺序的值。 <br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleSequence<br/>            Alternate names: PR_RULE_SEQUENCE, ptagRuleSequence |
| RULE_STATE | 包含指定规则状态的标志。<br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleState<br/>            Alternate names: PR_RULE_STATE, ptagRuleState |
| RULE_USER_FLAGS | 包含客户端为其专用而设置的不透明属性。<br/>            Area: Server-Side Rules Properties<br/>            Canonical name: PidTagRuleUserFlags<br/>            Alternate names: PR_RULE_USER_FLAGS, ptagRuleUserFlags |
| RW_RULES_STREAM | 包含关于 Rule FAI 消息的附加规则数据。<br/>            Area: Message Class Defined Transmittable<br/>            Canonical name: PidTagRwRulesStream<br/>            Alternate names: PR_RW_RULES_STREAM |
| SCHEDULE_INFO_APPOINTMENT_TOMBSTONE | 包含一系列墓碑，每个墓碑代表一个已被拒绝的 Meeting 对象。 <br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoAppointmentTombstone<br/>            Alternate names: PR_SCHDINFO_APPT_TOMBSTONE |
| SCHEDULE_INFO_AUTO_ACCEPT_APPOINTMENTS | 指示客户端或服务器是否应自动响应所有针对与会者或资源的会议请求。 <br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoAutoAcceptAppointments<br/>            Alternate names: PR_SCHDINFO_AUTO_ACCEPT_APPTS |
| SCHEDULE_INFO_DELEGATE_ENTRY_IDS | 指定委托人的 EntryIDs。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDelegateEntryIds<br/>            Alternate names: PR_SCHDINFO_DELEGATE_ENTRYIDS |
| SCHEDULE_INFO_DELEGATE_NAMES | 指定委托人的名称。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDelegateNames<br/>            Alternate names: PR_SCHDINFO_DELEGATE_NAMES |
| SCHEDULE_INFO_DELEGATE_NAMES_W | 指定以 Unicode 编码的委托人名称。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDelegateNamesW<br/>            Alternate names: PR_SCHDINFO_DELEGATE_NAMES_W, ptagDelegateNames |
| SCHEDULE_INFO_DELEGATOR_WANTS_COPY | 指示委托人是否希望接收发送给委托人的会议相关对象的副本。 <br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDelegatorWantsCopy<br/>            Alternate names: PR_SCHDINFO_BOSS_WANTS_COPY |
| SCHEDULE_INFO_DELEGATOR_WANTS_INFO | 指示委托人是否希望接收信息更新。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDelegatorWantsInfo<br/>            Alternate names: PR_SCHDINFO_BOSS_WANTS_INFO |
| SCHEDULE_INFO_DISALLOW_OVERLAPPING_APPTS | 指示客户端或服务器在自动响应会议请求时，是否应拒绝与先前已安排事件重叠的 Meeting Request 对象。 <br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDisallowOverlappingAppts<br/>            Alternate names: PR_SCHDINFO_DISALLOW_OVERLAPPING_APPTS |
| SCHEDULE_INFO_DISALLOW_RECURRING_APPTS | 指示客户端或服务器在自动响应会议请求时，是否应拒绝表示循环系列的 Meeting Request 对象。 <br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDisallowRecurringAppts<br/>            Alternate names: PR_SCHDINFO_DISALLOW_RECURRING_APPTS |
| SCHEDULE_INFO_DONT_MAIL_DELEGATES | 包含由客户端设置为 TRUE 的值，不受用户输入影响。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoDontMailDelegates<br/>            Alternate names: PR_SCHDINFO_DONT_MAIL_DELEGATES |
| SCHEDULE_INFO_FREE_BUSY | 此属性已弃用，不应使用。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoFreeBusy<br/>            Alternate names: PR_SCHDINFO_FREEBUSY |
| SCHEDULE_INFO_FREE_BUSY_AWAY | 指定将空闲/忙碌状态设置为 OOF 值的时间段。<br/>            Area: Free/Busy Properties<br/>            Canonical name: PidTagScheduleInfoFreeBusyAway<br/>            Alternate names: PR_SCHDINFO_FREEBUSY_OOF |
| SCHEDULE_INFO_FREE_BUSY_BUSY | 指定将空闲/忙碌状态设置为忙碌值的时间块。<br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoFreeBusyBusy<br/>            替代名称: PR_SCHDINFO_FREEBUSY_BUSY |
| SCHEDULE_INFO_FREE_BUSY_MERGED | 指定在空闲/忙碌消息中存在忙碌或外出（OOF）类型的空闲/忙碌数据的时间块。 <br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoFreeBusyMerged<br/>            替代名称: PR_SCHDINFO_FREEBUSY_MERGED |
| SCHEDULE_INFO_FREE_BUSY_TENTATIVE | 指定将空闲/忙碌状态设置为暂定值的时间块。 <br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoFreeBusyTentative<br/>            替代名称: PR_SCHDINFO_FREEBUSY_TENTATIVE |
| SCHEDULE_INFO_MONTHS_AWAY | 指定在空闲/忙碌消息中存在外出（OOF）类型的空闲/忙碌数据的月份。 <br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoMonthsAway<br/>            替代名称: PR_SCHDINFO_MONTHS_OOF |
| SCHEDULE_INFO_MONTHS_BUSY | 指定在空闲/忙碌消息中存在忙碌类型的空闲/忙碌数据的月份。 <br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoMonthsBusy<br/>            替代名称: PR_SCHDINFO_MONTHS_BUSY |
| SCHEDULE_INFO_MONTHS_MERGED | 指定在空闲/忙碌消息中存在忙碌或外出（OOF）类型的空闲/忙碌数据的月份。 <br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoMonthsMerged<br/>            替代名称: PR_SCHDINFO_MONTHS_MERGED |
| SCHEDULE_INFO_MONTHS_TENTATIVE | 指定在空闲/忙碌消息中存在暂定类型的空闲/忙碌数据的月份。 <br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoMonthsTentative<br/>            替代名称: PR_SCHDINFO_MONTHS_TENTATIVE |
| SCHEDULE_INFO_RESOURCE_TYPE | 发送时设置为 0x00000000，接收时将被忽略。<br/>            区域: 空闲/忙碌属性<br/>            标准名称: PidTagScheduleInfoResourceType<br/>            替代名称: PR_SCHDINFO_RESOURCE_TYPE |
| SCHEDULE_PLUS_FREE_BUSY_ENTRY_ID | 包含公共文件夹消息存储的非 IPM 子树下名为 "SCHEDULE+ FREE BUSY" 的文件夹的 EntryID。 <br/>            区域: ExchangeMessageStore<br/>            标准名称: PidTagSchedulePlusFreeBusyEntryId<br/>            替代名称: PR_SPLUS_FREE_BUSY_ENTRYID |
| SCRIPT_DATA | 包含一系列可执行的指令，用于格式化地址以及执行这些指令所需的数据。 <br/>            区域: 通讯簿<br/>            标准名称: PidTagScriptData<br/>            替代名称: PR_EMS_SCRIPT_BLOB |
| SEARCH_FOLDER_DEFINITION | 指定搜索条件和搜索选项。<br/>            区域: 搜索<br/>            标准名称: PidTagSearchFolderDefinition<br/>            替代名称: PR_WB_SF_DEFINITION |
| SEARCH_FOLDER_EFP_FLAGS | 指定控制文件夹显示方式的标志。<br/>            区域: 搜索<br/>            标准名称: PidTagSearchFolderEfpFlags<br/>            替代名称: PR_WB_SF_EFP_FLAGS |
| SEARCH_FOLDER_EXPIRATION | 包含搜索文件夹容器在 UTC 时间下变为陈旧并需要更新或重新创建的时间。 <br/>            区域: 搜索<br/>            标准名称: PidTagSearchFolderExpiration<br/>            替代名称: PR_WB_SF_EXPIRATION |
| SEARCH_FOLDER_ID | 包含一个标识搜索文件夹的 GUID。<br/>            区域：搜索<br/>            规范名称：PidTagSearchFolderId<br/>            别名：PR_WB_SF_ID |
| SEARCH_FOLDER_LAST_USED | 包含文件夹上次访问的时间（UTC）。<br/>            区域：搜索<br/>            规范名称：PidTagSearchFolderLastUsed<br/>            别名：PR_WB_SF_LAST_USED |
| SEARCH_FOLDER_RECREATE_INFO | 此属性不应使用。<br/>            区域：搜索<br/>            规范名称：PidTagSearchFolderRecreateInfo<br/>            别名：PR_WB_SF_RECREATE_INFO |
| SEARCH_FOLDER_STORAGE_TYPE | 包含指定在 PidTagSearchFolderDefinition（第 2.979 节）属性中出现的二进制大对象 (BLOB) 数据的标志。<br/>            区域：搜索<br/>            规范名称：PidTagSearchFolderStorageType<br/>            别名：PR_WB_SF_STORAGE_TYPE |
| SEARCH_FOLDER_TAG | 包含搜索文件夹容器的 PidTagExtendedFolderFlags（第 2.682 节）属性中 SearchFolderTag 子属性的值。<br/>            区域：搜索<br/>            规范名称：PidTagSearchFolderTag<br/>            别名：PR_WB_SF_TAG |
| SEARCH_FOLDER_TEMPLATE_ID | 包含用于搜索的模板的 ID。<br/>            区域：搜索<br/>            规范名称：PidTagSearchFolderTemplateId<br/>            别名：PR_WB_SF_TEMPLATE_ID |
| 搜索键 | 包含唯一的二进制可比较键，用于标识搜索对象。<br/>            区域：ID 属性<br/>            规范名称：PidTagSearchKey<br/>            别名：PR_SEARCH_KEY, ptagSearchKey |
| SECURITY_DESCRIPTOR_AS_XML | 以 XML 形式包含安全属性。<br/>            区域：访问控制属性<br/>            规范名称：PidTagSecurityDescriptorAsXml<br/>            别名：PR_NT_SECURITY_DESCRIPTOR_AS_XML, PR_NT_SECURITY_DESCRIPTOR_AS_XML_A, PR_NT_SECURITY_DESCRIPTOR_AS_XML_W, |
| 可选 | 此属性未设置，即使设置也会被忽略。<br/>            区域：AB 容器<br/>            规范名称：PidTagSelectable<br/>            别名：PR_SELECTABLE |
| SENDER_ADDRESS_TYPE | 包含发送邮箱所有者的电子邮件地址类型。<br/>            区域：地址属性<br/>            规范名称：PidTagSenderAddressType<br/>            别名：PR_SENDER_ADDRTYPE, PR_SENDER_ADDRTYPE_A, ptagSenderAddrType, PR_SENDER_ADDRTYPE_W |
| 发送者_电子邮件地址 | 包含发送邮箱所有者的电子邮件地址。<br/>            区域：地址属性<br/>            规范名称：PidTagSenderEmailAddress<br/>            别名：PR_SENDER_EMAIL_ADDRESS, PR_SENDER_EMAIL_ADDRESS_A, PR_SENDER_EMAIL_ADDRESS_W |
| SENDER_ENTRY_ID | 标识包含发送邮箱所有者地址簿 EntryID 的地址簿 EntryID。<br/>            区域：地址属性<br/>            规范名称：PidTagSenderEntryId<br/>            别名：PR_SENDER_ENTRYID, ptagSenderEntryId |
| SENDER_ID_STATUS | 报告 Sender-ID 检查的结果。<br/>            区域：安全消息属性<br/>            规范名称：PidTagSenderIdStatus<br/>            别名：PR_SENDER_ID_STATUS |
| SENDER_NAME | 包含发送邮箱所有者的显示名称。<br/>            区域：地址属性<br/>            规范名称：PidTagSenderName<br/>            别名：PR_SENDER_NAME, PR_SENDER_NAME_A, ptagSenderName, |
| SENDER_SEARCH_KEY | 标识地址簿搜索键。<br/>            区域：地址属性<br/>            规范名称：PidTagSenderSearchKey<br/>            别名：PR_SENDER_SEARCH_KEY, ptagSenderSearchKey |
| 发送者_SMTP地址 | 包含发送邮箱所有者的电子邮件地址的 SMTP 地址格式。<br/>            区域: Mail<br/>            规范名称: PidTagSenderSmtpAddress<br/>            别名: SenderSmtpAddress, ptagSenderSmtpAddress |
| SENDER_TELEPHONE_NUMBER | 包含与语音邮件关联的呼叫者的电话号码。<br/>            区域: Unified Messaging<br/>            规范名称: PidTagSenderTelephoneNumber<br/>            别名: InternalSchemaSenderTelephoneNumber |
| 发送_互联网编码 | 包含发送给此地址簿对象所代表的电子邮件启用实体的电子邮件的消息编码首选项位掩码。<br/>            区域: Address Properties<br/>            规范名称: PidTagSendInternetEncoding<br/>            别名: PR_SEND_INTERNET_ENCODING, ptagSendInternetEncoding |
| 发送_丰富信息 | 指示由地址簿对象所代表的电子邮件启用实体是否能够接收所有消息内容，包括富文本格式 (RTF) 和其他嵌入对象。<br/>            区域: Address Properties<br/>            规范名称: PidTagSendRichInfo<br/>            别名: PR_SEND_RICH_INFO, ptagSendRichInfo |
| SENSITIVITY | 指示发送者对 Message 对象敏感性的评估。<br/>            区域: General Message Properties<br/>            规范名称: PidTagSensitivity<br/>            别名: PR_SENSITIVITY, ptagSensitivity, |
| SENT_MAIL_SVR_EID | 包含表示该消息已发送项目文件夹的 EntryID。<br/>            区域: ProviderDefinedNonTransmittable<br/>            规范名称: PidTagSentMailSvrEID<br/>            别名: ptagSentMailSvrEID |
| SENT_REPRESENTING_ADDRESS_TYPE | 包含电子邮件地址类型。<br/>            区域: Address Properties<br/>            规范名称: PidTagSentRepresentingAddressType<br/>            别名: PR_SENT_REPRESENTING_ADDRTYPE, PR_SENT_REPRESENTING_ADDRTYPE_A, ptagSentRepresentingAddrType, PR_SENT_REPRESENTING_ADDRTYPE_W |
| SENT_REPRESENTING_EMAIL_ADDRESS | 包含由发送邮箱所有者所代表的最终用户的电子邮件地址。<br/>            区域: Address Properties<br/>            规范名称: PidTagSentRepresentingEmailAddress<br/>            别名: PR_SENT_REPRESENTING_EMAIL_ADDRESS, PR_SENT_REPRESENTING_EMAIL_ADDRESS_A, PR_SENT_REPRESENTING_EMAIL_ADDRESS_W |
| SENT_REPRESENTING_ENTRY_ID | 包含由发送邮箱所有者所代表的最终用户的标识符。<br/>            区域: Address Properties<br/>            规范名称: PidTagSentRepresentingEntryId<br/>            别名: PR_SENT_REPRESENTING_ENTRYID, ptagSentRepresentingEntryId |
| SENT_REPRESENTING_FLAGS | 区域: Miscellaneous Properties<br/>            规范名称: PidTagSentRepresentingFlags<br/>            别名: ptagSentRepresentingFlags |
| SENT_REPRESENTING_NAME | 包含由发送邮箱所有者所代表的最终用户的显示名称。<br/>            区域: Address Properties<br/>            规范名称: PidTagSentRepresentingName<br/>            别名: PR_SENT_REPRESENTING_NAME, PR_SENT_REPRESENTING_NAME_A, |
| SENT_REPRESENTING_SEARCH_KEY | 包含代表由发送邮箱所有者所代表的最终用户的二进制可比较键。<br/>            区域: Address Properties<br/>            规范名称: PidTagSentRepresentingSearchKey<br/>            别名: PR_SENT_REPRESENTING_SEARCH_KEY, ptagSentRepresentingSearchKey |
| SENT_REPRESENTING_SMTP_ADDRESS | 包含由发送邮箱所有者所代表的最终用户的 SMTP 电子邮件地址。<br/>            区域: Mail<br/>            规范名称: PidTagSentRepresentingSmtpAddress<br/>            别名: ptagRecipientSentRepresentingSMTPAddress, SentRepresentingSMTPAddressXSO, PR_SENT_REPRESENTING_SMTP_ADDRESS |
| SMTP_ADDRESS | 包含 Message 对象的 SMTP 地址。<br/>            区域: Address Properties<br/>            规范名称: PidTagSmtpAddress<br/>            别名: PR_SMTP_ADDRESS, PR_SMTP_ADDRESS_A, PR_SMTP_ADDRESS_W |
| SORT_LOCALE_ID | 包含区域标识符。<br/>            区域: ExchangeAdministrative<br/>            规范名称: PidTagSortLocaleId<br/>            别名: PR_SORT_LOCALE_ID, ptagSortLocaleId |
| SOURCE_KEY | 包含一个值，该值包含此文件夹或消息的内部全局标识符 (GID)。<br/>            区域: Sync<br/>            规范名称: PidTagSourceKey<br/>            别名: PR_SOURCE_KEY |
| SPOKEN_NAME | 包含邮件用户姓名发音的录音。<br/>            区域: Address Book<br/>            规范名称: PidTagSpokenName<br/>            别名: PR_EMS_AB_UM_SPOKEN_NAME |
| SPOUSE_NAME | 包含邮件用户配偶/伴侣的姓名。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagSpouseName<br/>            别名: PR_SPOUSE_NAME, PR_SPOUSE_NAME_A, PR_SPOUSE_NAME_W, |
| START_DATE | 包含 PidLidAppointmentStartWhole 属性的值（第 2.29 节）。<br/>            区域: MapiEnvelope<br/>            规范名称: PidTagStartDate<br/>            别名: PR_START_DATE, http://schemas.microsoft.com/mapi/start_date |
| START_DATE_ETC | 包含默认保留期限，以及计算 Message 对象年龄的起始日期。 <br/>            区域: Archive<br/>            规范名称: PidTagStartDateEtc<br/>            别名: PR_START_DATE_ETC, ptagStartDateEtc |
| STATE_OR_PROVINCE | 包含邮件用户的州或省的名称。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagStateOrProvince<br/>            别名: PR_STATE_OR_PROVINCE, PR_STATE_OR_PROVINCE_A, PR_BUSINESS_ADDRESS_STATE_OR_PROVINCE_A, |
| STORE_ENTRY_ID | 包含对象所在的消息存储的唯一 EntryID。<br/>            区域: ID Properties<br/>            规范名称: PidTagStoreEntryId<br/>            别名: PR_STORE_ENTRYID, ptagStoreEntryId |
| 存储状态 | 指示邮箱是否具有任何活动的搜索文件夹。<br/>            区域: MapiMessageStore<br/>            规范名称: PidTagStoreState<br/>            别名: PR_STORE_STATE |
| 存储支持掩码 | 指示 .msg 文件中的字符串属性是否采用 Unicode 编码。<br/>            区域: Miscellaneous Properties<br/>            规范名称: PidTagStoreSupportMask<br/>            别名: PR_STORE_SUPPORT_MASK, ptagStoreSupportMask |
| 街道地址 | 包含邮件用户的街道地址。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagStreetAddress<br/>            别名: PR_STREET_ADDRESS, PR_STREET_ADDRESS_A, PR_STREET_ADDRESS_W, PR_BUSINESS_ADDRESS_STREET, PR_BUSINESS_ADDRESS_STREET_A, |
| 子文件夹 | 指定文件夹是否包含子文件夹。<br/>            区域: MapiContainer<br/>            规范名称: PidTagSubfolders<br/>            别名: PR_SUBFOLDERS, ptagSubFolders, DAV:hassubs |
| TAG_SUBJECT | 包含电子邮件消息的主题。<br/>            区域: General Message Properties<br/>            规范名称: PidTagSubject<br/>            别名: PR_SUBJECT, PR_SUBJECT_A, ptagSubject, PR_SUBJECT_W, |
| 主题前缀 | 包含消息主题的前缀。<br/>            区域: General Message Properties<br/>            规范名称: PidTagSubjectPrefix<br/>            别名: PR_SUBJECT_PREFIX, PR_SUBJECT_PREFIX_A, ptagSubjectPrefix, PR_SUBJECT_PREFIX_W |
| 补充信息 | 包含关于投递状态通知的补充信息，如 [RFC3464] 中所指定。 <br/>            区域: Email<br/>            规范名称: PidTagSupplementaryInfo<br/>            别名: PR_SUPPLEMENTARY_INFO, ptagSupplementaryInfo |
| 姓氏 | 包含邮件用户的姓氏。<br/>            区域: MapiMailUser<br/>            规范名称: PidTagSurname<br/>            别名: PR_SURNAME, PR_SURNAME_A, PR_SURNAME_W, urn:schemas:contacts:sn |
| SWAPPED_TO_DO_DATA | 在支持发送者标记或发送者提醒时，包含标记的二级存储位置。 <br/>            区域: MapiNonTransmittable<br/>            规范名称: PidTagSwappedToDoData<br/>            别名: PR_SWAPPED_TODO_DATA, ptagSwappedTodoData |
| SWAPPED_TO_DO_STORE | 当设置 PidTagSwappedToDoData 属性（第 2.1027 节）的值时，包含消息的 PidTagStoreEntryId 属性（第 2.1018 节）的值。 <br/>            区域: MapiNonTransmittable<br/>            规范名称: PidTagSwappedToDoStore<br/>            别名: PR_SWAPPED_TODO_STORE, ptagSwappedTodoStore |
| TARGET_ENTRY_ID | 包含提交进行优化的 Message 对象的消息 ID（[MS- OXOMSG] 第 3.2.4.4 节）。 <br/>            区域: ID Properties<br/>            规范名称: PidTagTargetEntryId<br/>            别名: PR_TARGET_ENTRYID, ptagTargetEntryId |
| TELECOMMUNICATIONS_DEVICE_FOR_DEAF_TELEPHONE_NUMBER | 包含邮件用户的聋人通信设备（TTY/TDD）电话号码。 <br/>            区域: MapiMailUser<br/>            规范名称: PidTagTelecommunicationsDeviceForDeafTelephoneNumber<br/>            别名: PR_TTYTDD_PHONE_NUMBER, PR_TTYTDD_PHONE_NUMBER_A, |
| 电传号码 | 包含邮件用户的电传号码。此属性从 NSPI 服务器返回时为 PtypMultipleBinary 类型，否则为 PtypString 类型。 <br/>            区域: MapiMailUser<br/>            规范名称: PidTagTelexNumber<br/>            别名: PR_TELEX_NUMBER, PR_TELEX_NUMBER_A, PR_TELEX_NUMBER_W, |
| TEMPLATE_DATA | 描述在用于检索通讯录信息的模板中使用的控件。 <br/>            区域: Address Book<br/>            规范名称: PidTagTemplateData<br/>            别名: PR_EMS_TEMPLATE_BLOB |
| 模板ID | 包含 PidTagEntryId 属性的值（第 2.674 节），以永久条目 ID 格式表示。 <br/>            区域: MapiAddressBook<br/>            标准名称: PidTagTemplateid<br/>            替代名称: PR_TEMPLATEID |
| TEXT_ATTACHMENT_CHARSET | 指定通过 MIME 接收的、内容类型为 text 的附件的字符集。 <br/>            区域: Message Attachment Properties<br/>            标准名称: PidTagTextAttachmentCharset<br/>            替代名称: ptagTextAttachmentCharset |
| THUMBNAIL_PHOTO | 包含邮件用户的 .jpg 格式照片。<br/>            区域: Address Book<br/>            标准名称: PidTagThumbnailPhoto<br/>            替代名称: PR_EMS_AB_THUMBNAIL_PHOTO |
| TAG_TITLE | 包含邮件用户的职位头衔。<br/>            区域: MapiMailUser<br/>            标准名称: PidTagTitle<br/>            替代名称: PR_TITLE, PR_TITLE_A, PR_TITLE_W, urn:schemas:contacts:title |
| TNEF关联键 | 包含一个值，用于将传输中立封装格式 (TNEF) 附件与消息关联。 <br/>            区域: MapiEnvelope<br/>            标准名称: PidTagTnefCorrelationKey<br/>            替代名称: PR_TNEF_CORRELATION_KEY |
| TO_DO_ITEM_FLAGS | 包含与对象关联的标志。<br/>            区域: MapiNonTransmittable<br/>            标准名称: PidTagToDoItemFlags<br/>            替代名称: PR_TODO_ITEM_FLAGS, ptagToDoItemFlags |
| TRANSMITTABLE_DISPLAY_NAME | 包含随消息一起传输的地址簿对象的显示名称。<br/>            区域: Address Properties<br/>            标准名称: PidTagTransmittableDisplayName<br/>            替代名称: PR_TRANSMITABLE_DISPLAY_NAME, PR_TRANSMITABLE_DISPLAY_NAME_A, ptagTransmitableDisplayName, PR_TRANSMITABLE_DISPLAY_NAME_W |
| 传输消息头 | 包含电子邮件的特定传输的消息信封信息。<br/>            区域: Email<br/>            标准名称: PidTagTransportMessageHeaders<br/>            替代名称: PR_TRANSPORT_MESSAGE_HEADERS, PR_TRANSPORT_MESSAGE_HEADERS_A, PR_TRANSPORT_MESSAGE_HEADERS_W |
| TRUST_SENDER | 指定关联的消息是否通过受信任的传输通道递送。 <br/>            区域: MapiNonTransmittable<br/>            标准名称: PidTagTrustSender<br/>            替代名称: PR_TRUST_SENDER, ptagTrustSender |
| 用户证书 | 包含用于消息用户的 ASN.1 身份验证证书。<br/>            区域: MapiMailUser<br/>            标准名称: PidTagUserCertificate<br/>            替代名称: PR_USER_CERTIFICATE, ptagUserCertificate, urn:schemas:contacts:usercertificate |
| USER_ENTRY_ID | 已登录公共文件夹的用户的地址簿 EntryID。<br/>            区域: ExchangeMessageStore<br/>            标准名称: PidTagUserEntryId<br/>            替代名称: PR_USER_ENTRYID, ptagUserEntryId |
| 用户X509证书 | 包含邮件用户的证书列表。<br/>            区域: MapiMailUser<br/>            标准名称: PidTagUserX509Certificate<br/>            替代名称: PR_USER_X509_CERTIFICATE |
| VIEW_DESCRIPTOR_BINARY | 包含视图定义。<br/>            区域: MessageClassDefinedTransmittable<br/>            标准名称: PidTagViewDescriptorBinary<br/>            替代名称: PR_VD_BINARY |
| VIEW_DESCRIPTOR_NAME | 区域: MessageClassDefinedTransmittable<br/>            标准名称: PidTagViewDescriptorName<br/>            替代名称: PR_VD_NAME, PR_VD_NAME_W |
| VIEW_DESCRIPTOR_STRINGS | 以字符串格式包含视图定义。<br/>            区域: MessageClassDefinedTransmittable<br/>            标准名称: PidTagViewDescriptorStrings<br/>            替代名称: PR_VD_STRINGS, PR_VD_STRINGS_W |
| VIEW_DESCRIPTOR_VERSION | 包含视图描述符版本。<br/>            区域：杂项属性<br/>            规范名称：PidTagViewDescriptorVersion<br/>            别名：PR_VD_VERSION |
| VOICE_MESSAGE_ATTACHMENT_ORDER | 包含要作为消息一部分播放的音频文件附件的文件名列表。 <br/>            区域：统一消息<br/>            规范名称：PidTagVoiceMessageAttachmentOrder<br/>            别名：InternalSchemaVoiceMessageAttachmentOrder |
| VOICE_MESSAGE_DURATION | 指定附加音频消息的长度（秒）。<br/>            区域：统一消息<br/>            规范名称：PidTagVoiceMessageDuration<br/>            别名：InternalSchemaVoiceMessageDuration |
| VOICE_MESSAGE_SENDER_NAME | 指定通过语音网络来电显示系统提供的、留下附加语音邮件的呼叫者姓名。 <br/>            区域：统一消息<br/>            规范名称：PidTagVoiceMessageSenderName<br/>            别名：InternalSchemaVoiceMessageSenderName |
| 结婚纪念日 | 包含邮件用户的结婚周年日期。<br/>            区域：MapiMailUser<br/>            规范名称：PidTagWeddingAnniversary<br/>            别名：PR_WEDDING_ANNIVERSARY, urn:schemas:contacts:weddinganniversary |
| WLINK_ADDRESS_BOOK_EID | 指定文件夹所属用户的 PidTagEntryId 属性（第 2.674 节）的值。 <br/>            区域：配置<br/>            规范名称：PidTagWlinkAddressBookEID<br/>            别名：PR_WLINK_ABEID |
| WLINK_ADDRESS_BOOK_STORE_EID | 指定当前用户（而非文件夹所有者）的 PidTagStoreEntryId 属性（第 2.1018 节）的值。 <br/>            区域：配置<br/>            规范名称：PidTagWlinkAddressBookStoreEID<br/>            别名：PR_WLINK_AB_EXSTOREEID |
| WLINK_CALENDAR_COLOR | 指定日历的背景颜色。<br/>            区域：配置<br/>            规范名称：PidTagWlinkCalendarColor<br/>            别名：PR_WLINK_CALENDAR_COLOR |
| WLINK_CLIENT_ID | 指定客户端 ID，使客户端能够通过相等性测试判断快捷方式是否在当前机器/用户上创建。 <br/>            区域：配置<br/>            规范名称：PidTagWlinkClientID<br/>            别名：PR_WLINK_CLIENTID |
| WLINK_ENTRY_ID | 指定快捷方式指向的文件夹的 EntryID。<br/>            区域：配置<br/>            规范名称：PidTagWlinkEntryId<br/>            别名：PR_WLINK_ENTRYID |
| WLINK_FLAGS | 指定与快捷方式关联的条件。<br/>            区域：配置<br/>            规范名称：PidTagWlinkFlags<br/>            别名：PR_WLINK_FLAGS |
| WLINK_FOLDER_TYPE | 指定快捷方式指向的文件夹类型。<br/>            区域：配置<br/>            规范名称：PidTagWlinkFolderType<br/>            别名：PR_WLINK_FOLDER_TYPE |
| WLINK_GROUP_CLSID | 指定与快捷方式关联的组标头的 PidTagWlinkGroupHeaderID 属性（第 2.1060 节）的值。 <br/>            区域：配置<br/>            规范名称：PidTagWlinkGroupClsid<br/>            别名：PR_WLINK_GROUP_CLSID |
| WLINK_GROUP_HEADER_ID | 指定用于将其他导航快捷方式分组的导航快捷方式的 ID。<br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkGroupHeaderID<br/>            备用名称: |
| WLINK_GROUP_NAME | 指定与快捷方式关联的组标题的 PidTagNormalizedSubject（第 2.803 节）的值。 <br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkGroupName<br/>            备用名称: PR_WLINK_GROUP_NAME |
| WLINK_ORDINAL | 指定用于按字典顺序对快捷方式进行排序的可变长度二进制属性。<br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkOrdinal<br/>            备用名称: PR_WLINK_ORDINAL |
| WLINK_RECORD_KEY | 指定快捷方式指向的文件夹的 PidTagRecordKey 属性（第 2.901 节）的值。 <br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkRecordKey<br/>            备用名称: PR_WLINK_RECKEY |
| WLINK_RO_GROUP_TYPE | 指定组标题的类型。<br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkROGroupType<br/>            备用名称: PR_WLINK_RO_GROUP_TYPE |
| WLINK_SAVE_STAMP | 指定一个整数，使客户端能够高度概率地判断导航快捷方式是否由当前客户端会话保存。 <br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkSaveStamp<br/>            备用名称: |
| WLINK_SECTION | 指定应将快捷方式分组的节。<br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkSection<br/>            备用名称: PR_WLINK_SECTION |
| WLINK_STORE_ENTRY_ID | 指定快捷方式指向的文件夹的 PidTagStoreEntryId 属性（第 2.1018 节）的值。 <br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkStoreEntryId<br/>            备用名称: PR_WLINK_STORE_ENTRYID |
| WLINK_TYPE | 指定导航快捷方式的类型。<br/>            区域：Configuration<br/>            Canonical name: PidTagWlinkType<br/>            备用名称: PR_WLINK_TYPE |
| 摘要 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ABSTRACT |
| 活动用户_ENTRYID | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ACTIVE_USER_ENTRYID |
| 本地站点地址簿_ENTRYID | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ADDRBOOK_FOR_LOCAL_SITE_ENTRYID |
| 地址簿显示名称 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ADDRESS_BOOK_DISPLAY_NAME |
| 到达时间 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ARRIVAL_TIME |
| 关联消息大小 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ASSOC_MESSAGE_SIZE |
| 关联消息大小_扩展 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            Canonical name: <br/>            备用名称: PR_ASSOC_MESSAGE_SIZE_EXTENDED |
| 关联消息带附件计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_ASSOC_MSG_W_ATTACH_COUNT |
| 关联消息附件计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_ATTACH_ON_ASSOC_MSG_COUNT |
| 普通消息附件计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_ATTACH_ON_NORMAL_MSG_COUNT |
| 自动添加新订阅 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_AUTO_ADD_NEW_SUBS |
| 双边信息 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_BILATERAL_INFO |
| 缓存列计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CACHED_COLUMN_COUNT |
| 类别计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CATEG_COUNT |
| 更改顾问 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CHANGE_ADVISOR |
| 更改通知GUID | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CHANGE_NOTIFICATION_GUID |
| 收集器 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_COLLECTOR |
| 联系人计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CONTACT_COUNT |
| 内容搜索键 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_SEARCH_KEY |
| 内容同步器 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_CONTENTS_SYNCHRONIZER |
| 已删除关联消息大小扩展 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DELETED_ASSOC_MESSAGE_SIZE_EXTENDED |
| 已删除关联消息计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DELETED_ASSOC_MSG_COUNT |
| 已删除文件夹计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DELETED_FOLDER_COUNT |
| 已删除消息大小扩展 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DELETED_MESSAGE_SIZE_EXTENDED |
| 已删除_消息_计数 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DELETED_MSG_COUNT |
| 已删除_普通_消息_大小_扩展 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DELETED_NORMAL_MESSAGE_SIZE_EXTENDED |
| 设计_进行中 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DESIGN_IN_PROGRESS |
| 禁用_完整_保真度 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DISABLE_FULL_FIDELITY |
| 禁用_Winsock | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DISABLE_WINSOCK |
| 下载_报告_标志 | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_DL_REPORT_FLAGS |
| EFORMS_针对_区域设置_入口ID | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_EFORMS_FOR_LOCALE_ENTRYID |
| EFORMS_区域设置_ID | Microsoft Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            别名: PR_EFORMS_LOCALE_ID |
| EFORMS_注册表_入口ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EFORMS_REGISTRY_ENTRYID |
| EMS_AB_访问_类别 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ACCESS_CATEGORY |
| EMS_AB_激活_计划 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ACTIVATION_SCHEDULE |
| EMS_AB_激活_样式 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ACTIVATION_STYLE |
| EMS_AB_地址_条目_显示_表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE |
| EMS_AB_地址_条目_显示_表_MSDOS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE_MSDOS |
| EMS_AB_地址_语法 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADDRESS_SYNTAX |
| EMS_AB_地址_类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADDRESS_TYPE |
| EMS_AB_ADMD | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADMD |
| EMS_AB_管理员_描述 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADMIN_DESCRIPTION |
| EMS_AB_ADMIN_DISPLAY_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADMIN_DISPLAY_NAME |
| EMS_AB_ADMIN_EXTENSION_DLL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ADMIN_EXTENSION_DLL |
| EMS_AB_ALIASED_OBJECT_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ALIASED_OBJECT_NAME |
| EMS_AB_ALIASED_OBJECT_NAME_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ALIASED_OBJECT_NAME_O |
| EMS_AB_ALT_RECIPIENT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ALT_RECIPIENT |
| EMS_AB_ALT_RECIPIENT_BL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ALT_RECIPIENT_BL |
| EMS_AB_ALT_RECIPIENT_BL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ALT_RECIPIENT_BL_O |
| EMS_AB_ALT_RECIPIENT_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ALT_RECIPIENT_O |
| EMS_AB_ANCESTOR_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ANCESTOR_ID |
| EMS_AB_ANONYMOUS_ACCESS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ANONYMOUS_ACCESS |
| EMS_AB_ANONYMOUS_ACCOUNT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ANONYMOUS_ACCOUNT |
| EMS_AB_ASSOC_NT_ACCOUNT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ASSOC_NT_ACCOUNT |
| EMS_AB_ASSOC_PROTOCOL_CFG_NNTP | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ASSOC_PROTOCOL_CFG_NNTP |
| EMS_AB_ASSOC_PROTOCOL_CFG_NNTP_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ASSOC_PROTOCOL_CFG_NNTP_O |
| EMS_AB_ASSOC_REMOTE_DXA | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_EMS_AB_ASSOC_REMOTE_DXA |
| EMS_AB_ASSOC_REMOTE_DXA_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ASSOC_REMOTE_DXA_O |
| EMS_AB_ASSOCIATION_LIFETIME | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ASSOCIATION_LIFETIME |
| EMS_AB_ATTRIBUTE_CERTIFICATE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ATTRIBUTE_CERTIFICATE |
| EMS_AB_AUTH_ORIG_BL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTH_ORIG_BL |
| EMS_AB_AUTH_ORIG_BL_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTH_ORIG_BL_O |
| EMS_AB_AUTHENTICATION_TO_USE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTHENTICATION_TO_USE |
| EMS_AB_AUTHORITY_REVOCATION_LIST | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTHORITY_REVOCATION_LIST |
| EMS_AB_AUTHORIZED_DOMAIN | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTHORIZED_DOMAIN |
| EMS_AB_AUTHORIZED_PASSWORD | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTHORIZED_PASSWORD |
| EMS_AB_AUTHORIZED_PASSWORD_CONFIRM | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTHORIZED_PASSWORD_CONFIRM |
| EMS_AB_AUTHORIZED_USER | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTHORIZED_USER |
| EMS_AB_AUTOREPLY | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTOREPLY |
| EMS_AB_AUTOREPLY_MESSAGE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTOREPLY_MESSAGE |
| EMS_AB_AUTOREPLY_SUBJECT | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AUTOREPLY_SUBJECT |
| EMS_AB_可用_授权_包 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AVAILABLE_AUTHORIZATION_PACKAGES |
| EMS_AB_可用_分发 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_AVAILABLE_DISTRIBUTIONS |
| EMS_AB_桥接点_服务器 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_BRIDGEHEAD_SERVERS |
| EMS_AB_桥接点_服务器_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_BRIDGEHEAD_SERVERS_O |
| EMS_AB_业务_类别 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_BUSINESS_CATEGORY |
| EMS_AB_业务_角色 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_BUSINESS_ROLES |
| EMS_AB_CA_证书 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CA_CERTIFICATE |
| EMS_AB_可以_创建_PF | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF |
| EMS_AB_可以_创建_PF_BL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_BL |
| EMS_AB_可以_创建_PF_BL_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_BL_O |
| EMS_AB_可以_创建_PF_DL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_DL |
| EMS_AB_可以_创建_PF_DL_BL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_DL_BL |
| EMS_AB_可以_创建_PF_DL_BL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_DL_BL_O |
| EMS_AB_可以_创建_PF_DL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_DL_O |
| EMS_AB_可以_创建_PF_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_CREATE_PF_O |
| EMS_AB_不能_创建_PF | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF |
| EMS_AB_不能_创建_PF_BL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_BL |
| EMS_AB_不能_创建_PF_BL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_BL_O |
| EMS_AB_不能_创建_PF_DL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_DL |
| EMS_AB_不能_创建_PF_DL_BL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_DL_BL |
| EMS_AB_不能_创建_PF_DL_BL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_DL_BL_O |
| EMS_AB_不能_创建_PF_DL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_DL_O |
| EMS_AB_无法创建_PF_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_NOT_CREATE_PF_O |
| EMS_AB_可以保留_DNS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CAN_PRESERVE_DNS |
| EMS_AB_证书链_V3 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CERTIFICATE_CHAIN_V3 |
| EMS_AB_证书吊销列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CERTIFICATE_REVOCATION_LIST |
| EMS_AB_证书吊销列表_V1 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CERTIFICATE_REVOCATION_LIST_V1 |
| EMS_AB_证书吊销列表_V3 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CERTIFICATE_REVOCATION_LIST_V3 |
| EMS_AB_字符集 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CHARACTER_SET |
| EMS_AB_字符集列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CHARACTER_SET_LIST |
| EMS_AB_子_RDNS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CHILD_RDNS |
| EMS_AB_客户端访问已启用 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CLIENT_ACCESS_ENABLED |
| EMS_AB_时钟警报偏移 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CLOCK_ALERT_OFFSET |
| EMS_AB_时钟警报修复 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CLOCK_ALERT_REPAIR |
| EMS_AB_时钟警告偏移 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CLOCK_WARNING_OFFSET |
| EMS_AB_时钟警告修复 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CLOCK_WARNING_REPAIR |
| EMS_AB_受损密钥列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_COMPROMISED_KEY_LIST |
| EMS_AB_计算机名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_COMPUTER_NAME |
| EMS_AB_已连接域 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONNECTED_DOMAINS |
| EMS_AB_连接列表过滤器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONNECTION_LIST_FILTER |
| EMS_AB_连接列表过滤器类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONNECTION_LIST_FILTER_TYPE |
| EMS_AB_连接类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONNECTION_TYPE |
| EMS_AB_容器信息 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONTAINER_INFO |
| EMS_AB_内容类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONTENT_TYPE |
| EMS_AB_控制消息文件夹ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONTROL_MSG_FOLDER_ID |
| EMS_AB_控制消息规则 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CONTROL_MSG_RULES |
| EMS_AB_费用 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_COST |
| EMS_AB_国家名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_COUNTRY_NAME |
| EMS_AB_交叉证书CRL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CROSS_CERTIFICATE_CRL |
| EMS_AB_交叉证书对 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_CROSS_CERTIFICATE_PAIR |
| EMS_AB_默认消息格式 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DEFAULT_MESSAGE_FORMAT |
| EMS_AB_委托用户 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DELEGATE_USER |
| EMS_AB_投递EITS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DELIV_EITS |
| EMS_AB_投递扩展内容类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DELIV_EXT_CONT_TYPES |
| EMS_AB_投递并重定向 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DELIVER_AND_REDIRECT |
| EMS_AB_投递机制 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DELIVERY_MECHANISM |
| EMS_AB_增量吊销列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DELTA_REVOCATION_LIST |
| EMS_AB_描述 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DESCRIPTION |
| EMS_AB_目标指示器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DESTINATION_INDICATOR |
| EMS_AB_诊断注册键 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DIAGNOSTIC_REG_KEY |
| EMS_AB_禁用延迟提交 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DISABLE_DEFERRED_COMMIT |
| EMS_AB_已禁用网关代理 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DISABLED_GATEWAY_PROXY |
| EMS_AB_显示名称_覆盖 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DISPLAY_NAME_OVERRIDE |
| EMS_AB_显示名称_后缀 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DISPLAY_NAME_SUFFIX |
| EMS_AB_DL_成员_拒绝_权限_BL | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DL_MEM_REJECT_PERMS_BL |
| EMS_AB_DL_成员_拒绝_权限_BL_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DL_MEM_REJECT_PERMS_BL_O |
| EMS_AB_DL_成员_规则 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DL_MEMBER_RULE |
| EMS_AB_DMD_名称 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DMD_NAME |
| EMS_AB_DO_OAB_版本 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DO_OAB_VERSION |
| EMS_AB_域定义_备用收件人 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DOMAIN_DEF_ALT_RECIP |
| EMS_AB_域定义_备用收件人_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DOMAIN_DEF_ALT_RECIP_O |
| EMS_AB_域名 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DOMAIN_NAME |
| EMS_AB_DSA_签名 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DSA_SIGNATURE |
| EMS_AB_DXA_ADMIN_COPY | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_ADMIN_COPY |
| EMS_AB_DXA_ADMIN_FORWARD | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_ADMIN_FORWARD |
| EMS_AB_DXA_ADMIN_UPDATE | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_ADMIN_UPDATE |
| EMS_AB_DXA_APPEND_REQCN | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_APPEND_REQCN |
| EMS_AB_DXA_CONF_CONTAINER_LIST | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_CONF_CONTAINER_LIST |
| EMS_AB_DXA_CONF_CONTAINER_LIST_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_CONF_CONTAINER_LIST_O |
| EMS_AB_DXA_CONF_REQ_TIME | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_CONF_REQ_TIME |
| EMS_AB_DXA_CONF_SEQ | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_CONF_SEQ |
| EMS_AB_DXA_CONF_SEQ_USN | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_CONF_SEQ_USN |
| EMS_AB_DXA_EXCHANGE_OPTIONS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_EXCHANGE_OPTIONS |
| EMS_AB_DXA_EXPORT_NOW | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_EXPORT_NOW |
| EMS_AB_DXA_FLAGS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_FLAGS |
| EMS_AB_DXA_IMP_SEQ | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_IMP_SEQ |
| EMS_AB_DXA_IMP_SEQ_TIME | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_IMP_SEQ_TIME |
| EMS_AB_DXA_IMP_SEQ_USN | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_IMP_SEQ_USN |
| EMS_AB_DXA_IMPORT_NOW | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_IMPORT_NOW |
| EMS_AB_DXA_IN_TEMPLATE_MAP | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_IN_TEMPLATE_MAP |
| EMS_AB_DXA_LOCAL_ADMIN | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_LOCAL_ADMIN |
| EMS_AB_DXA_LOCAL_ADMIN_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_LOCAL_ADMIN_O |
| EMS_AB_DXA_LOGGING_LEVEL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_LOGGING_LEVEL |
| EMS_AB_DXA_NATIVE_ADDRESS_TYPE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_NATIVE_ADDRESS_TYPE |
| EMS_AB_DXA_OUT_TEMPLATE_MAP | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_OUT_TEMPLATE_MAP |
| EMS_AB_DXA_PASSWORD | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PASSWORD |
| EMS_AB_DXA_PREV_EXCHANGE_OPTIONS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_EXCHANGE_OPTIONS |
| EMS_AB_DXA_PREV_EXPORT_NATIVE_ONLY | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_EXPORT_NATIVE_ONLY |
| EMS_AB_DXA_PREV_IN_EXCHANGE_SENSITIVITY | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_IN_EXCHANGE_SENSITIVITY |
| EMS_AB_DXA_PREV_REMOTE_ENTRIES | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_REMOTE_ENTRIES |
| EMS_AB_DXA_PREV_REMOTE_ENTRIES_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_REMOTE_ENTRIES_O |
| EMS_AB_DXA_PREV_REPLICATION_SENSITIVITY | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_REPLICATION_SENSITIVITY |
| EMS_AB_DXA_PREV_TEMPLATE_OPTIONS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_TEMPLATE_OPTIONS |
| EMS_AB_DXA_PREV_TYPES | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_PREV_TYPES |
| EMS_AB_DXA_RECIPIENT_CP | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_RECIPIENT_CP |
| EMS_AB_DXA_REMOTE_CLIENT | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_REMOTE_CLIENT |
| EMS_AB_DXA_REMOTE_CLIENT_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_REMOTE_CLIENT_O |
| EMS_AB_DXA_REQ_SEQ | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_REQ_SEQ |
| EMS_AB_DXA_REQ_SEQ_TIME | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_REQ_SEQ_TIME |
| EMS_AB_DXA_REQ_SEQ_USN | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_REQ_SEQ_USN |
| EMS_AB_DXA_REQNAME | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称： <br/>            备用名称： PR_EMS_AB_DXA_REQNAME |
| EMS_AB_DXA_SVR_SEQ | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_SVR_SEQ |
| EMS_AB_DXA_SVR_SEQ_TIME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_SVR_SEQ_TIME |
| EMS_AB_DXA_SVR_SEQ_USN | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_SVR_SEQ_USN |
| EMS_AB_DXA_TASK | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_TASK |
| EMS_AB_DXA_TEMPLATE_OPTIONS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_TEMPLATE_OPTIONS |
| EMS_AB_DXA_TEMPLATE_TIMESTAMP | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_TEMPLATE_TIMESTAMP |
| EMS_AB_DXA_TYPES | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_TYPES |
| EMS_AB_DXA_UNCONF_CONTAINER_LIST | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_UNCONF_CONTAINER_LIST |
| EMS_AB_DXA_UNCONF_CONTAINER_LIST_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_DXA_UNCONF_CONTAINER_LIST_O |
| EMS_AB_EMPLOYEE_NUMBER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_EMPLOYEE_NUMBER |
| EMS_AB_EMPLOYEE_TYPE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_EMPLOYEE_TYPE |
| EMS_AB_启用_兼容性 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENABLE_COMPATIBILITY |
| EMS_AB_已启用 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENABLED |
| EMS_AB_已启用_授权包 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENABLED_AUTHORIZATION_PACKAGES |
| EMS_AB_已启用_协议_配置 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENABLED_PROTOCOL_CFG |
| EMS_AB_已启用_协议 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENABLED_PROTOCOLS |
| EMS_AB_封装_方法 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENCAPSULATION_METHOD |
| EMS_AB_加密 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENCRYPT |
| EMS_AB_加密_算法_列表_不适用 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENCRYPT_ALG_LIST_NA |
| EMS_AB_加密_算法_列表_其他 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENCRYPT_ALG_LIST_OTHER |
| EMS_AB_加密_算法_已选择_不适用 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENCRYPT_ALG_SELECTED_NA |
| EMS_AB_加密_算法_已选择_其他 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ENCRYPT_ALG_SELECTED_OTHER |
| EMS_AB_本地_展开_DLS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_EXPAND_DLS_LOCALLY |
| EMS_AB_过期_时间 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_EXPIRATION_TIME |
| EMS_AB_导出_容器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_EXPORT_CONTAINERS |
| EMS_AB_导出_容器_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_EXPORT_CONTAINERS_O |
| EMS_AB_导出_自定义_收件人 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_EXPORT_CUSTOM_RECIPIENTS |
| EMS_AB_允许_扩展字符 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_EXTENDED_CHARS_ALLOWED |
| EMS_AB_EXTENSION_DATA | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_EXTENSION_DATA |
| EMS_AB_EXTENSION_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_EXTENSION_NAME |
| EMS_AB_EXTENSION_NAME_INHERITED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_EXTENSION_NAME_INHERITED |
| EMS_AB_FACSIMILE_TELEPHONE_NUMBER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FACSIMILE_TELEPHONE_NUMBER |
| EMS_AB_FILE_VERSION | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FILE_VERSION |
| EMS_AB_FILTER_LOCAL_ADDRESSES | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FILTER_LOCAL_ADDRESSES |
| EMS_AB_FOLDERS_CONTAINER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FOLDERS_CONTAINER |
| EMS_AB_FOLDERS_CONTAINER_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FOLDERS_CONTAINER_O |
| EMS_AB_FORM_DATA | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FORM_DATA |
| EMS_AB_FORWARDING_ADDRESS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_FORWARDING_ADDRESS |
| EMS_AB_GARBAGE_COLL_PERIOD | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GARBAGE_COLL_PERIOD |
| EMS_AB_GATEWAY_LOCAL_CRED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GATEWAY_LOCAL_CRED |
| EMS_AB_GATEWAY_LOCAL_DESIG | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GATEWAY_LOCAL_DESIG |
| EMS_AB_GATEWAY_PROXY | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GATEWAY_PROXY |
| EMS_AB_GATEWAY_ROUTING_TREE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GATEWAY_ROUTING_TREE |
| EMS_AB_GENERATION_QUALIFIER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GENERATION_QUALIFIER |
| EMS_AB_GROUP_BY_ATTR1 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GROUP_BY_ATTR_1 |
| EMS_AB_GROUP_BY_ATTR2 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GROUP_BY_ATTR_2 |
| EMS_AB_GROUP_BY_ATTR3 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_GROUP_BY_ATTR_3 |
| EMS_AB_GROUP_BY_ATTR4 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_GROUP_BY_ATTR_4 |
| EMS_AB_GROUP_BY_ATTR_VALUE_DN | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_GROUP_BY_ATTR_VALUE_DN |
| EMS_AB_GROUP_BY_ATTR_VALUE_DN_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_GROUP_BY_ATTR_VALUE_DN_O |
| EMS_AB_GROUP_BY_ATTR_VALUE_STR | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_GROUP_BY_ATTR_VALUE_STR |
| EMS_AB_GWART_LAST_MODIFIED | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_GWART_LAST_MODIFIED |
| EMS_AB_HAS_FULL_REPLICA_NCS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HAS_FULL_REPLICA_NCS |
| EMS_AB_HAS_FULL_REPLICA_NCS_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HAS_FULL_REPLICA_NCS_O |
| EMS_AB_HAS_MASTER_NCS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HAS_MASTER_NCS |
| EMS_AB_HAS_MASTER_NCS_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HAS_MASTER_NCS_O |
| EMS_AB_HELP_DATA16 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HELP_DATA16 |
| EMS_AB_HELP_DATA32 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HELP_DATA32 |
| EMS_AB_HELP_FILE_NAME | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HELP_FILE_NAME |
| EMS_AB_HEURISTICS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HEURISTICS |
| EMS_AB_隐藏_DL_成员资格 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HIDE_DL_MEMBERSHIP |
| EMS_AB_从地址簿隐藏 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HIDE_FROM_ADDRESS_BOOK |
| EMS_AB_层次路径 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HIERARCHY_PATH |
| EMS_AB_主页_MDB_BL | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOME_MDB_BL |
| EMS_AB_主页_MDB_BL_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOME_MDB_BL_O |
| EMS_AB_主页_MTA | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOME_MTA |
| EMS_AB_主页_MTA_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOME_MTA_O |
| EMS_AB_主页_公共服务器 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOME_PUBLIC_SERVER |
| EMS_AB_主页_公共服务器_O | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOME_PUBLIC_SERVER_O |
| EMS_AB_房屋标识符 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HOUSE_IDENTIFIER |
| EMS_AB_HTTP_发布_AB_属性 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HTTP_PUB_AB_ATTRIBUTES |
| EMS_AB_HTTP_发布_GAL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HTTP_PUB_GAL |
| EMS_AB_HTTP_发布_GAL_限制 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HTTP_PUB_GAL_LIMIT |
| EMS_AB_HTTP_PUB_PF | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HTTP_PUB_PF |
| EMS_AB_HTTP_SERVERS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_HTTP_SERVERS |
| EMS_AB_IMPORT_CONTAINER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_IMPORT_CONTAINER |
| EMS_AB_IMPORT_CONTAINER_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_IMPORT_CONTAINER_O |
| EMS_AB_IMPORT_SENSITIVITY | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_IMPORT_SENSITIVITY |
| EMS_AB_IMPORTED_FROM | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_IMPORTED_FROM |
| EMS_AB_INBOUND_ACCEPT_ALL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_ACCEPT_ALL |
| EMS_AB_INBOUND_DN | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_DN |
| EMS_AB_INBOUND_DN_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_DN_O |
| EMS_AB_INBOUND_HOST | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_HOST |
| EMS_AB_INBOUND_NEWSFEED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_NEWSFEED |
| EMS_AB_INBOUND_NEWSFEED_TYPE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_NEWSFEED_TYPE |
| EMS_AB_INBOUND_SITES | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_SITES |
| EMS_AB_INBOUND_SITES_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INBOUND_SITES_O |
| EMS_AB_INCOMING_MSG_SIZE_LIMIT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INCOMING_MSG_SIZE_LIMIT |
| EMS_AB_INCOMING_PASSWORD | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INCOMING_PASSWORD |
| EMS_AB_INSADMIN | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INSADMIN |
| EMS_AB_INSADMIN_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INSADMIN_O |
| EMS_AB_INSTANCE_TYPE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INSTANCE_TYPE |
| EMS_AB_INTERNATIONAL_ISDN_NUMBER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INTERNATIONAL_ISDN_NUMBER |
| EMS_AB_INVOCATION_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_INVOCATION_ID |
| EMS_AB_IS_DELETED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_IS_DELETED |
| EMS_AB_IS_SINGLE_VALUED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_IS_SINGLE_VALUED |
| EMS_AB_KCC_STATUS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_KCC_STATUS |
| EMS_AB_KM_SERVER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_KM_SERVER |
| EMS_AB_KM_SERVER_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_KM_SERVER_O |
| EMS_AB_KNOWLEDGE_INFORMATION | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_KNOWLEDGE_INFORMATION |
| EMS_AB_LABELEDURI | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LABELEDURI |
| EMS_AB_LANGUAGE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LANGUAGE |
| EMS_AB_LANGUAGE_ISO639 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LANGUAGE_ISO639 |
| EMS_AB_LDAP_DISPLAY_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LDAP_DISPLAY_NAME |
| EMS_AB_LDAP_SEARCH_CFG | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LDAP_SEARCH_CFG |
| EMS_AB_LINE_WRAP | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LINE_WRAP |
| EMS_AB_LINK_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LINK_ID |
| EMS_AB_LIST_PUBLIC_FOLDERS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LIST_PUBLIC_FOLDERS |
| EMS_AB_LOCAL_BRIDGE_HEAD | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOCAL_BRIDGE_HEAD |
| EMS_AB_LOCAL_BRIDGE_HEAD_ADDRESS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOCAL_BRIDGE_HEAD_ADDRESS |
| EMS_AB_LOCAL_INITIAL_TURN | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOCAL_INITIAL_TURN |
| EMS_AB_LOCAL_SCOPE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOCAL_SCOPE |
| EMS_AB_LOCAL_SCOPE_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOCAL_SCOPE_O |
| EMS_AB_LOG_FILENAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOG_FILENAME |
| EMS_AB_LOG_ROLLOVER_INTERVAL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_LOG_ROLLOVER_INTERVAL |
| EMS_AB_MAIL_DROP | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MAIL_DROP |
| EMS_AB_MAINTAIN_AUTOREPLY_HISTORY | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MAINTAIN_AUTOREPLY_HISTORY |
| EMS_AB_MAPI_显示类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MAPI_DISPLAY_TYPE |
| EMS_AB_MAPI_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MAPI_ID |
| EMS_AB_最大对象ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MAXIMUM_OBJECT_ID |
| EMS_AB_MDB_退避间隔 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MDB_BACKOFF_INTERVAL |
| EMS_AB_MDB_消息超时时间段 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MDB_MSG_TIME_OUT_PERIOD |
| EMS_AB_MDB_超出配额限制 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MDB_OVER_QUOTA_LIMIT |
| EMS_AB_MDB_存储配额 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MDB_STORAGE_QUOTA |
| EMS_AB_MDB_未读限制 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MDB_UNREAD_LIMIT |
| EMS_AB_MDB_使用默认值 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MDB_USE_DEFAULTS |
| EMS_AB_消息跟踪已启用 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MESSAGE_TRACKING_ENABLED |
| EMS_AB_MIME类型 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MIME_TYPES |
| EMS_AB_已审核 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MODERATED |
| EMS_AB_版主 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MODERATOR |
| EMS_AB_监视时钟 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITOR_CLOCK |
| EMS_AB_监视服务器 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITOR_SERVERS |
| EMS_AB_监视服务 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITOR_SERVICES |
| EMS_AB_已监视配置 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORED_CONFIGURATIONS |
| EMS_AB_已监控配置_O | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORED_CONFIGURATIONS_O |
| EMS_AB_已监控服务器 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORED_SERVERS |
| EMS_AB_已监控服务器_O | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORED_SERVERS_O |
| EMS_AB_已监控服务 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORED_SERVICES |
| EMS_AB_监控警报延迟 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_ALERT_DELAY |
| EMS_AB_监控警报单位 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_ALERT_UNITS |
| EMS_AB_监控可用性样式 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_AVAILABILITY_STYLE |
| EMS_AB_监控可用性窗口 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_AVAILABILITY_WINDOW |
| EMS_AB_监控已缓存通过邮件 | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_CACHED_VIA_MAIL |
| EMS_AB_监控已缓存通过邮件_O | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_CACHED_VIA_MAIL_O |
| EMS_AB_监控已缓存通过RPC | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_CACHED_VIA_RPC |
| EMS_AB_监控已缓存通过RPC_O | Microsoft� Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_CACHED_VIA_RPC_O |
| EMS_AB_监控升级程序 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_ESCALATION_PROCEDURE |
| EMS_AB_监控热点站点轮询间隔 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_HOTSITE_POLL_INTERVAL |
| EMS_AB_监控热点站点轮询单位 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_HOTSITE_POLL_UNITS |
| EMS_AB_监控邮件更新间隔 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_MAIL_UPDATE_INTERVAL |
| EMS_AB_监控邮件更新单位 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_MAIL_UPDATE_UNITS |
| EMS_AB_监控正常轮询间隔 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_NORMAL_POLL_INTERVAL |
| EMS_AB_监控正常轮询单位 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_NORMAL_POLL_UNITS |
| EMS_AB_监控收件人 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_RECIPIENTS |
| EMS_AB_监控收件人不可达回执 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_RECIPIENTS_NDR |
| EMS_AB_监控收件人不可达回执_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_RECIPIENTS_NDR_O |
| EMS_AB_监控收件人_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_RECIPIENTS_O |
| EMS_AB_监控RPC更新间隔 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_RPC_UPDATE_INTERVAL |
| EMS_AB_监控RPC更新单位 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_RPC_UPDATE_UNITS |
| EMS_AB_监控_警告_延迟 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_WARNING_DELAY |
| EMS_AB_监控_警告_单位 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MONITORING_WARNING_UNITS |
| EMS_AB_MTA_本地_凭证 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MTA_LOCAL_CRED |
| EMS_AB_MTA_本地_指定 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_MTA_LOCAL_DESIG |
| EMS_AB_N_地址 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_N_ADDRESS |
| EMS_AB_N_地址_类型 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_N_ADDRESS_TYPE |
| EMS_AB_新闻源_类型 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NEWSFEED_TYPE |
| EMS_AB_新闻组 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NEWSGROUP |
| EMS_AB_新闻组_列表 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NEWSGROUP_LIST |
| EMS_AB_NNTP_字符集 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NNTP_CHARACTER_SET |
| EMS_AB_NNTP_内容_格式 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NNTP_CONTENT_FORMAT |
| EMS_AB_NNTP_分发 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NNTP_DISTRIBUTIONS |
| EMS_AB_NNTP_分发_标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NNTP_DISTRIBUTIONS_FLAG |
| EMS_AB_NNTP_新闻源 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NNTP_NEWSFEEDS |
| EMS_AB_NNTP_新闻提要_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NNTP_NEWSFEEDS_O |
| EMS_AB_NT_机器名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NT_MACHINE_NAME |
| EMS_AB_NT_安全描述符 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NT_SECURITY_DESCRIPTOR |
| EMS_AB_打开重试次数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NUM_OF_OPEN_RETRIES |
| EMS_AB_传输重试次数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_NUM_OF_TRANSFER_RETRIES |
| EMS_AB_对象视图容器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OBJ_VIEW_CONTAINERS |
| EMS_AB_对象视图容器_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OBJ_VIEW_CONTAINERS_O |
| EMS_AB_对象类类别 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OBJECT_CLASS_CATEGORY |
| EMS_AB_对象OID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OBJECT_OID |
| EMS_AB_对象版本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OBJECT_VERSION |
| EMS_AB_离线AB容器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OFF_LINE_AB_CONTAINERS |
| EMS_AB_离线AB容器_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OFF_LINE_AB_CONTAINERS_O |
| EMS_AB_离线AB计划 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OFF_LINE_AB_SCHEDULE |
| EMS_AB_离线AB服务器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OFF_LINE_AB_SERVER |
| EMS_AB_离线AB服务器_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OFF_LINE_AB_SERVER_O |
| EMS_AB_离线AB样式 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OFF_LINE_AB_STYLE |
| EMS_AB_OID类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OID_TYPE |
| EMS_AB_OM_OBJECT_CLASS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OM_OBJECT_CLASS |
| EMS_AB_OM_SYNTAX | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OM_SYNTAX |
| EMS_AB_OOF_REPLY_TO_ORIGINATOR | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OOF_REPLY_TO_ORIGINATOR |
| EMS_AB_OPEN_RETRY_INTERVAL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_OPEN_RETRY_INTERVAL |
| EMS_AB_ORGANIZATION_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ORGANIZATION_NAME |
| EMS_AB_ORGANIZATIONAL_UNIT_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ORGANIZATIONAL_UNIT_NAME |
| EMS_AB_ORIGINAL_DISPLAY_TABLE | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_ORIGINAL_DISPLAY_TABLE |
| EMS_AB_ORIGINAL_DISPLAY_TABLE_MSDOS | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_ORIGINAL_DISPLAY_TABLE_MSDOS |
| EMS_AB_OTHER_RECIPS | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OTHER_RECIPS |
| EMS_AB_OUTBOUND_HOST | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OUTBOUND_HOST |
| EMS_AB_OUTBOUND_HOST_TYPE | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OUTBOUND_HOST_TYPE |
| EMS_AB_OUTBOUND_NEWSFEED | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OUTBOUND_NEWSFEED |
| EMS_AB_OUTBOUND_SITES | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OUTBOUND_SITES |
| EMS_AB_OUTBOUND_SITES_O | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OUTBOUND_SITES_O |
| EMS_AB_OUTGOING_MSG_SIZE_LIMIT | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OUTGOING_MSG_SIZE_LIMIT |
| EMS_AB_OVERRIDE_NNTP_CONTENT_FORMAT | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OVERRIDE_NNTP_CONTENT_FORMAT |
| EMS_AB_OWA_SERVER | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_OWA_SERVER |
| EMS_AB_P_选择器 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_P_SELECTOR |
| EMS_AB_P_选择器_入站 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_P_SELECTOR_INBOUND |
| EMS_AB_每条消息_对话框_显示_表 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PER_MSG_DIALOG_DISPLAY_TABLE |
| EMS_AB_每收件人_对话框_显示_表 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PER_RECIP_DIALOG_DISPLAY_TABLE |
| EMS_AB_周期_复制_同步_次数 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PERIOD_REP_SYNC_TIMES |
| EMS_AB_周期_复制_错位 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PERIOD_REPL_STAGGER |
| EMS_AB_个人_标题 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PERSONAL_TITLE |
| EMS_AB_PF_联系人 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PF_CONTACTS |
| EMS_AB_PF_联系人_O | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PF_CONTACTS_O |
| EMS_AB_POP_字符_集 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_POP_CHARACTER_SET |
| EMS_AB_POP_内容_格式 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_POP_CONTENT_FORMAT |
| EMS_AB_端口_号码 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PORT_NUMBER |
| EMS_AB_邮政_地址 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_POSTAL_ADDRESS |
| EMS_AB_首选_投递_方式 | Microsoft Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_EMS_AB_PREFERRED_DELIVERY_METHOD |
| EMS_AB_保留_互联网_内容 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PRESERVE_INTERNET_CONTENT |
| EMS_AB_PRMD | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PRMD |
| EMS_AB_PROMO_EXPIRATION | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PROMO_EXPIRATION |
| EMS_AB_PROTOCOL_SETTINGS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PROTOCOL_SETTINGS |
| EMS_AB_PROXY_GENERATION_ENABLED | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PROXY_GENERATION_ENABLED |
| EMS_AB_PROXY_GENERATOR_DLL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PROXY_GENERATOR_DLL |
| EMS_AB_PUBLIC_DELEGATES_BL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PUBLIC_DELEGATES_BL |
| EMS_AB_PUBLIC_DELEGATES_BL_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_PUBLIC_DELEGATES_BL_O |
| EMS_AB_QUOTA_NOTIFICATION_SCHEDULE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_QUOTA_NOTIFICATION_SCHEDULE |
| EMS_AB_QUOTA_NOTIFICATION_STYLE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_QUOTA_NOTIFICATION_STYLE |
| EMS_AB_RANGE_LOWER | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RANGE_LOWER |
| EMS_AB_RANGE_UPPER | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RANGE_UPPER |
| EMS_AB_RAS_ACCOUNT | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RAS_ACCOUNT |
| EMS_AB_RAS_CALLBACK_NUMBER | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RAS_CALLBACK_NUMBER |
| EMS_AB_RAS_密码 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RAS_PASSWORD |
| EMS_AB_RAS_电话号码 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RAS_PHONE_NUMBER |
| EMS_AB_RAS_电话簿条目名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RAS_PHONEBOOK_ENTRY_NAME |
| EMS_AB_RAS_远程服务器名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_RAS_REMOTE_SRVR_NAME |
| EMS_AB_推荐列表 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REFERRAL_LIST |
| EMS_AB_注册地址 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REGISTERED_ADDRESS |
| EMS_AB_远程桥接头 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REMOTE_BRIDGE_HEAD |
| EMS_AB_远程桥接头地址 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REMOTE_BRIDGE_HEAD_ADDRESS |
| EMS_AB_远程外部BH服务器 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REMOTE_OUT_BH_SERVER |
| EMS_AB_远程外部BH服务器_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REMOTE_OUT_BH_SERVER_O |
| EMS_AB_远程站点 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_REMOTE_SITE |
| EMS_AB_远程站点_O | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REMOTE_SITE_O |
| EMS_AB_复制对象版本 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REPLICATED_OBJECT_VERSION |
| EMS_AB_复制邮件消息大小 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REPLICATION_MAIL_MSG_SIZE |
| EMS_AB_复制灵敏度 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REPLICATION_SENSITIVITY |
| EMS_AB_复制错开 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REPLICATION_STAGGER |
| EMS_AB_报告给发起者 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REPORT_TO_ORIGINATOR |
| EMS_AB_报告给所有者 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REPORT_TO_OWNER |
| EMS_AB_请求序列 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REQ_SEQ |
| EMS_AB_需要SSL | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_REQUIRE_SSL |
| EMS_AB_负责本地DXA | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RESPONSIBLE_LOCAL_DXA |
| EMS_AB_负责本地DXA_O | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RESPONSIBLE_LOCAL_DXA_O |
| EMS_AB_返回精确消息大小 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RETURN_EXACT_MSG_SIZE |
| EMS_AB_RID_服务器 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RID_SERVER |
| EMS_AB_RID_服务器_O | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RID_SERVER_O |
| EMS_AB_角色占用者 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ROLE_OCCUPANT |
| EMS_AB_角色占用者_O | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ROLE_OCCUPANT_O |
| EMS_AB_根新闻组文件夹ID | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ROOT_NEWSGROUPS_FOLDER_ID |
| EMS_AB_路由列表 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_ROUTING_LIST |
| EMS_AB_RTS_检查点大小 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RTS_CHECKPOINT_SIZE |
| EMS_AB_RTS_RECOVERY_TIMEOUT | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RTS_RECOVERY_TIMEOUT |
| EMS_AB_RTS_WINDOW_SIZE | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RTS_WINDOW_SIZE |
| EMS_AB_RUNS_ON | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RUNS_ON |
| EMS_AB_RUNS_ON_O | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_RUNS_ON_O |
| EMS_AB_S_SELECTOR | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_S_SELECTOR |
| EMS_AB_S_SELECTOR_INBOUND | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_S_SELECTOR_INBOUND |
| EMS_AB_SCHEMA_FLAGS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SCHEMA_FLAGS |
| EMS_AB_SCHEMA_VERSION | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SCHEMA_VERSION |
| EMS_AB_SEARCH_FLAGS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SEARCH_FLAGS |
| EMS_AB_SEARCH_GUIDE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SEARCH_GUIDE |
| EMS_AB_SECURITY_POLICY | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SECURITY_POLICY |
| EMS_AB_SECURITY_PROTOCOL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SECURITY_PROTOCOL |
| EMS_AB_SEE_ALSO | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SEE_ALSO |
| EMS_AB_SEE_ALSO_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SEE_ALSO_O |
| EMS_AB_SEND_EMAIL_MESSAGE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SEND_EMAIL_MESSAGE |
| EMS_AB_SEND_TNEF | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SEND_TNEF |
| EMS_AB_SERIAL_NUMBER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERIAL_NUMBER |
| EMS_AB_SERVER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERVER |
| EMS_AB_SERVICE_ACTION_FIRST | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERVICE_ACTION_FIRST |
| EMS_AB_SERVICE_ACTION_OTHER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERVICE_ACTION_OTHER |
| EMS_AB_SERVICE_ACTION_SECOND | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERVICE_ACTION_SECOND |
| EMS_AB_SERVICE_RESTART_DELAY | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERVICE_RESTART_DELAY |
| EMS_AB_SERVICE_RESTART_MESSAGE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SERVICE_RESTART_MESSAGE |
| EMS_AB_SESSION_DISCONNECT_TIMER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SESSION_DISCONNECT_TIMER |
| EMS_AB_SITE_AFFINITY | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SITE_AFFINITY |
| EMS_AB_SITE_FOLDER_GUID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SITE_FOLDER_GUID |
| EMS_AB_SITE_FOLDER_SERVER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SITE_FOLDER_SERVER |
| EMS_AB_SITE_FOLDER_SERVER_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SITE_FOLDER_SERVER_O |
| EMS_AB_SITE_PROXY_SPACE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SITE_PROXY_SPACE |
| EMS_AB_SMIME_ALG_LIST_NA | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SMIME_ALG_LIST_NA |
| EMS_AB_SMIME_ALG_LIST_OTHER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SMIME_ALG_LIST_OTHER |
| EMS_AB_SMIME_ALG_SELECTED_NA | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SMIME_ALG_SELECTED_NA |
| EMS_AB_SMIME_ALG_SELECTED_OTHER | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SMIME_ALG_SELECTED_OTHER |
| EMS_AB_SPACE_LAST_COMPUTED | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SPACE_LAST_COMPUTED |
| EMS_AB_STREET_ADDRESS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_STREET_ADDRESS |
| EMS_AB_SUB_REFS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUB_REFS |
| EMS_AB_SUB_REFS_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUB_REFS_O |
| EMS_AB_SUB_SITE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUB_SITE |
| EMS_AB_提交内容长度 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUBMISSION_CONT_LENGTH |
| EMS_AB_支持_SMIME_签名 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORT_SMIME_SIGNATURES |
| EMS_AB_支持的算法 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORTED_ALGORITHMS |
| EMS_AB_支持的应用上下文 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORTED_APPLICATION_CONTEXT |
| EMS_AB_支持的堆栈 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORTING_STACK |
| EMS_AB_支持的堆栈_BL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORTING_STACK_BL |
| EMS_AB_支持的堆栈_BL_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORTING_STACK_BL_O |
| EMS_AB_支持的堆栈_O | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_SUPPORTING_STACK_O |
| EMS_AB_T_选择器 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_T_SELECTOR |
| EMS_AB_T_选择器_入站 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_T_SELECTOR_INBOUND |
| EMS_AB_目标_MTAS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TARGET_MTAS |
| EMS_AB_电话号码 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TELEPHONE_NUMBER |
| EMS_AB_个人呼叫器电话号码 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TELEPHONE_PERSONAL_PAGER |
| EMS_AB_电传终端标识符 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TELETEX_TERMINAL_IDENTIFIER |
| EMS_AB_临时关联阈值 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TEMP_ASSOC_THRESHOLD |
| EMS_AB_墓碑生命周期 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TOMBSTONE_LIFETIME |
| EMS_AB_跟踪日志路径名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRACKING_LOG_PATH_NAME |
| EMS_AB_传输重试分钟 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANS_RETRY_MINS |
| EMS_AB_传输超时分钟 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANS_TIMEOUT_MINS |
| EMS_AB_传输重试间隔 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANSFER_RETRY_INTERVAL |
| EMS_AB_传输超时非紧急 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANSFER_TIMEOUT_NON_URGENT |
| EMS_AB_传输超时正常 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANSFER_TIMEOUT_NORMAL |
| EMS_AB_传输超时紧急 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANSFER_TIMEOUT_URGENT |
| EMS_AB_翻译表已使用 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANSLATION_TABLE_USED |
| EMS_AB_运输加速数据 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRANSPORT_EXPEDITED_DATA |
| EMS_AB_信任级别 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TRUST_LEVEL |
| EMS_AB_转向请求阈值 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TURN_REQUEST_THRESHOLD |
| EMS_AB_双向备用设施 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TWO_WAY_ALTERNATE_FACILITY |
| EMS_AB_类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_TYPE |
| EMS_AB_未授权原始BL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_UNAUTH_ORIG_BL |
| EMS_AB_未授权原始BL_O | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_UNAUTH_ORIG_BL_O |
| EMS_AB_使用服务器值 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USE_SERVER_VALUES |
| EMS_AB_使用站点值 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USE_SITE_VALUES |
| EMS_AB_USENET_站点名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USENET_SITE_NAME |
| EMS_AB_用户密码 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USER_PASSWORD |
| EMS_AB_USN_已更改 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USN_CHANGED |
| EMS_AB_USN_CREATED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USN_CREATED |
| EMS_AB_USN_DSA_LAST_OBJ_REMOVED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USN_DSA_LAST_OBJ_REMOVED |
| EMS_AB_USN_INTERSITE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USN_INTERSITE |
| EMS_AB_USN_LAST_OBJ_REM | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USN_LAST_OBJ_REM |
| EMS_AB_USN_SOURCE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_USN_SOURCE |
| EMS_AB_VIEW_CONTAINER1 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EMS_AB_VIEW_CONTAINER_1 |
| EMS_AB_VIEW_CONTAINER2 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VIEW_CONTAINER_2 |
| EMS_AB_VIEW_CONTAINER3 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VIEW_CONTAINER_3 |
| EMS_AB_VIEW_DEFINITION | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VIEW_DEFINITION |
| EMS_AB_VIEW_FLAGS | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VIEW_FLAGS |
| EMS_AB_VIEW_SITE | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VIEW_SITE |
| EMS_AB_VOICE_MAIL_FLAGS | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_FLAGS |
| EMS_AB_VOICE_MAIL_GREETINGS | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_GREETINGS |
| EMS_AB_VOICE_MAIL_PASSWORD | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_PASSWORD |
| EMS_AB_VOICE_MAIL_RECORDED_NAME | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_RECORDED_NAME |
| EMS_AB_VOICE_MAIL_RECORDING_LENGTH | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_RECORDING_LENGTH |
| EMS_AB_VOICE_MAIL_SPEED | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_SPEED |
| EMS_AB_VOICE_MAIL_SYSTEM_GUID | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_SYSTEM_GUID |
| EMS_AB_VOICE_MAIL_USER_ID | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_USER_ID |
| EMS_AB_VOICE_MAIL_VOLUME | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_VOICE_MAIL_VOLUME |
| EMS_AB_WWW_HOME_PAGE | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_WWW_HOME_PAGE |
| EMS_AB_X121_ADDRESS | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X121_ADDRESS |
| EMS_AB_X25_CALL_USER_DATA_INCOMING | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_CALL_USER_DATA_INCOMING |
| EMS_AB_X25_CALL_USER_DATA_OUTGOING | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_CALL_USER_DATA_OUTGOING |
| EMS_AB_X25_FACILITIES_DATA_INCOMING | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_FACILITIES_DATA_INCOMING |
| EMS_AB_X25_FACILITIES_DATA_OUTGOING | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_FACILITIES_DATA_OUTGOING |
| EMS_AB_X25_LEASED_LINE_PORT | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_LEASED_LINE_PORT |
| EMS_AB_X25_LEASED_OR_SWITCHED | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_LEASED_OR_SWITCHED |
| EMS_AB_X25_REMOTE_MTA_PHONE | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            别名： PR_EMS_AB_X25_REMOTE_MTA_PHONE |
| EMS_AB_X400_ATTACHMENT_TYPE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_X400_ATTACHMENT_TYPE |
| EMS_AB_X400_SELECTOR_SYNTAX | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_X400_SELECTOR_SYNTAX |
| EMS_AB_X500_ACCESS_CONTROL_LIST | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_X500_ACCESS_CONTROL_LIST |
| EMS_AB_X500_NC | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_X500_NC |
| EMS_AB_X500_RDN | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_X500_RDN |
| EMS_AB_XMIT_TIMEOUT_NON_URGENT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_XMIT_TIMEOUT_NON_URGENT |
| EMS_AB_XMIT_TIMEOUT_NORMAL | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_XMIT_TIMEOUT_NORMAL |
| EMS_AB_XMIT_TIMEOUT_URGENT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EMS_AB_XMIT_TIMEOUT_URGENT |
| EVENTS_ROOT_FOLDER_ENTRYID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EVENTS_ROOT_FOLDER_ENTRYID |
| EXCESS_STORAGE_USED | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EXCESS_STORAGE_USED |
| EXTENDED_ACL_DATA | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_EXTENDED_ACL_DATA |
| FAST_TRANSFER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FAST_TRANSFER |
| FAVORITES_DEFAULT_NAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FAVORITES_DEFAULT_NAME |
| FOLDER_CHILD_COUNT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FOLDER_CHILD_COUNT |
| FOLDER_DESIGN_FLAGS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FOLDER_DESIGN_FLAGS |
| FOLDER_PATHNAME | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FOLDER_PATHNAME |
| FOREIGN_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FOREIGN_ID |
| FOREIGN_REPORT_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FOREIGN_REPORT_ID |
| FOREIGN_SUBJECT_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FOREIGN_SUBJECT_ID |
| FREE_BUSY_FOR_LOCAL_SITE_ENTRYID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_FREE_BUSY_FOR_LOCAL_SITE_ENTRYID |
| GW_ADMIN_OPERATIONS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_GW_ADMIN_OPERATIONS |
| GW_MTSIN_ENTRYID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_GW_MTSIN_ENTRYID |
| GW_MTSOUT_ENTRYID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_GW_MTSOUT_ENTRYID |
| HAS_MODERATOR_RULES | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_HAS_MODERATOR_RULES |
| HIERARCHY_SERVER | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_HIERARCHY_SERVER |
| HIERARCHY_SYNCHRONIZER | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_HIERARCHY_SYNCHRONIZER |
| IMAP_INTERNAL_DATE | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IMAP_INTERNAL_DATE |
| IN_TRANSIT | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IN_TRANSIT |
| INBOUND_NEWSFEED_DN | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_INBOUND_NEWSFEED_DN |
| INTERNET_CHARSET | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_INTERNET_CHARSET |
| INTERNET_NEWSGROUP_NAME | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_INTERNET_NEWSGROUP_NAME |
| IPM_DAF_条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IPM_DAF_ENTRYID |
| IPM_收藏_条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IPM_FAVORITES_ENTRYID |
| IPM_公共文件夹_条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IPM_PUBLIC_FOLDERS_ENTRYID |
| 是否_新闻组 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IS_NEWSGROUP |
| 是否_新闻组_锚点 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IS_NEWSGROUP_ANCHOR |
| 最近访问时间 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_LAST_ACCESS_TIME |
| 最近完整备份 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_LAST_FULL_BACKUP |
| 最近注销时间 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_LAST_LOGOFF_TIME |
| 最近登录时间 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_LAST_LOGON_TIME |
| 长期_条目ID_来自_表 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_LONGTERM_ENTRYID_FROM_TABLE |
| 消息已处理 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_MESSAGE_PROCESSED |
| 消息站点名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_MESSAGE_SITE_NAME |
| 移动到文件夹_入口ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_MOVE_TO_FOLDER_ENTRYID |
| 移动到存储_入口ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_MOVE_TO_STORE_ENTRYID |
| 消息体_ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_MSG_BODY_ID |
| MTS_主题_ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_MTS_SUBJECT_ID |
| 新订阅自动添加 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NEW_SUBS_GET_AUTO_ADD |
| 新闻提要信息 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NEWSFEED_INFO |
| 新闻组组件 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NEWSGROUP_COMPONENT |
| 新闻组根文件夹_入口ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NEWSGROUP_ROOT_FOLDER_ENTRYID |
| NNTP_文章文件夹_入口ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NNTP_ARTICLE_FOLDER_ENTRYID |
| NNTP_控制文件夹_入口ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NNTP_CONTROL_FOLDER_ENTRYID |
| 非IPM子树_入口ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NON_IPM_SUBTREE_ENTRYID |
| 普通消息大小 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NORMAL_MESSAGE_SIZE |
| 正常消息大小扩展 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NORMAL_MESSAGE_SIZE_EXTENDED |
| 正常消息带附件计数 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NORMAL_MSG_W_ATTACH_COUNT |
| NT用户名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_NT_USER_NAME |
| 离线地址簿条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OFFLINE_ADDRBOOK_ENTRYID |
| 离线标志 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OFFLINE_FLAGS |
| 离线消息条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OFFLINE_MESSAGE_ENTRYID |
| 最早删除时间 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OLDEST_DELETED_ON |
| 发件人地址 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_ORIGINATOR_ADDR |
| 发件人地址类型 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_ORIGINATOR_ADDRTYPE |
| 发件人条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_ORIGINATOR_ENTRYID |
| 发件人名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_ORIGINATOR_NAME |
| OST加密 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OST_ENCRYPTION |
| 出站新闻提要DN | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OUTBOUND_NEWSFEED_DN |
| 总体年龄限制 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OVERALL_AGE_LIMIT |
| 整体消息年龄限制 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OVERALL_MSG_AGE_LIMIT |
| OWA_URL | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OWA_URL |
| 所有者计数 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_OWNER_COUNT |
| P1_内容 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_P1_CONTENT |
| P1_内容类型 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_P1_CONTENT_TYPE |
| 阻止消息创建 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PREVENT_MSG_CREATE |
| 预览 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PREVIEW |
| 预览未读 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PREVIEW_UNREAD |
| 个人资料AB文件路径 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_AB_FILES_PATH |
| 个人资料地址信息 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_ADDR_INFO |
| 个人资料全部发布评论 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_ALLPUB_COMMENT |
| 个人资料全部发布显示名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_ALLPUB_DISPLAY_NAME |
| 配置_绑定_顺序 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_BINDING_ORDER |
| 配置_配置标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_CONFIG_FLAGS |
| 配置_连接标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_CONNECT_FLAGS |
| 配置_收藏文件夹_注释 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_FAVFLD_COMMENT |
| 配置_收藏文件夹_显示名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_FAVFLD_DISPLAY_NAME |
| 配置_主页服务器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_HOME_SERVER |
| 配置_主页服务器_地址列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_HOME_SERVER_ADDRS |
| 配置_主页服务器_可辨识名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_HOME_SERVER_DN |
| 配置_邮箱 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_MAILBOX |
| 配置_最大_限制 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_MAX_RESTRICT |
| 配置_MOAB | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_MOAB |
| 配置文件_MOAB_GUID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_MOAB_GUID |
| 配置文件_MOAB_SEQ | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_MOAB_SEQ |
| 配置文件_离线信息 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_OFFLINE_INFO |
| 配置文件_离线存储路径 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_OFFLINE_STORE_PATH |
| 配置文件_打开标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_OPEN_FLAGS |
| 配置文件_选项数据 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_OPTIONS_DATA |
| 配置文件_安全邮箱 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_SECURE_MAILBOX |
| 配置文件_服务器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_SERVER |
| 配置文件_服务器_DN | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_SERVER_DN |
| 配置文件_传输标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_TRANSPORT_FLAGS |
| 配置文件_类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_TYPE |
| 配置文件_UI_状态 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_UI_STATE |
| 配置文件_未解析名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_UNRESOLVED_NAME |
| 配置文件_未解析_服务器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_UNRESOLVED_SERVER |
| 配置文件_用户 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_USER |
| 配置文件_版本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PROFILE_VERSION |
| PST_加密 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PST_ENCRYPTION |
| PST_路径 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PST_PATH |
| PST_密码_大小_旧 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PST_PW_SZ_OLD |
| PST_记住_密码 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PST_REMEMBER_PW |
| 公共_文件夹_入口ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PUBLIC_FOLDER_ENTRYID |
| 在_地址簿_发布 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_PUBLISH_IN_ADDRESS_BOOK |
| 收件人_号码 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_RECIPIENT_NUMBER |
| 收件人_关联_消息_计数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_RECIPIENT_ON_ASSOC_MSG_COUNT |
| 收件人_普通_消息_计数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_RECIPIENT_ON_NORMAL_MSG_COUNT |
| 副本_列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICA_LIST |
| 副本_服务器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICA_SERVER |
| 副本_版本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICA_VERSION |
| 复制_始终_间隔 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICATION_ALWAYS_INTERVAL |
| 复制_消息_优先级 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICATION_MESSAGE_PRIORITY |
| 复制_消息_大小 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICATION_MSG_SIZE |
| 复制_计划 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICATION_SCHEDULE |
| 复制_样式 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_REPLICATION_STYLE |
| 回复_收件人_SMTP_代理 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_REPLY_RECIPIENT_SMTP_PROXIES |
| 报告_目标_入口ID | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_REPORT_DESTINATION_ENTRYID |
| 报告_目标_名称 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_REPORT_DESTINATION_NAME |
| 限制_计数 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_RESTRICTION_COUNT |
| 保留_年龄_限制 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_RETENTION_AGE_LIMIT |
| RULE_TRIGGER_HISTORY | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_RULE_TRIGGER_HISTORY |
| RULES_DATA | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_RULES_DATA |
| RULES_TABLE | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_RULES_TABLE |
| SCHEDULE_FOLDER_ENTRYID | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SCHEDULE_FOLDER_ENTRYID |
| SECURE_IN_SITE | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SECURE_IN_SITE |
| SECURE_ORIGINATION | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SECURE_ORIGINATION |
| STORAGE_LIMIT_INFORMATION | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_STORAGE_LIMIT_INFORMATION |
| STORAGE_QUOTA_LIMIT | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_STORAGE_QUOTA_LIMIT |
| STORE_OFFLINE | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_STORE_OFFLINE |
| STORE_SLOWLINK | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_STORE_SLOWLINK |
| SUBJECT_TRACE_INFO | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SUBJECT_TRACE_INFO |
| SVR_GENERATING_QUOTA_MSG | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SVR_GENERATING_QUOTA_MSG |
| SYNCHRONIZE_FLAGS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SYNCHRONIZE_FLAGS |
| SYS_CONFIG_FOLDER_ENTRYID | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_SYS_CONFIG_FOLDER_ENTRYID |
| TEST_LINE_SPEED | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_TEST_LINE_SPEED |
| TRACE_INFO | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_TRACE_INFO |
| TRANSFER_ENABLED | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_TRANSFER_ENABLED |
| USER_NAME | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_USER_NAME |
| X400_ENVELOPE_TYPE | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_X400_ENVELOPE_TYPE |
| AB_DEFAULT_DIR | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            正式名称: <br/>            替代名称: PR_AB_DEFAULT_DIR |
| AB_DEFAULT_PAB | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_AB_DEFAULT_PAB |
| AB_PROVIDER_ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_AB_PROVIDER_ID |
| AB_PROVIDERS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_AB_PROVIDERS |
| AB_SEARCH_PATH | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_AB_SEARCH_PATH |
| AB_SEARCH_PATH_UPDATE | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_AB_SEARCH_PATH_UPDATE |
| ALTERNATE_RECIPIENT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_ALTERNATE_RECIPIENT |
| ASSOC_CONTENT_COUNT | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_ASSOC_CONTENT_COUNT |
| 附件_X400_参数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_ATTACHMENT_X400_PARAMETERS |
| 授权_用户 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_AUTHORIZING_USERS |
| 正文_CRC | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_BODY_CRC |
| 常用视图_入口ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_COMMON_VIEWS_ENTRYID |
| 联系人地址类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTACT_ADDRTYPES |
| 联系人默认地址索引 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTACT_DEFAULT_ADDRESS_INDEX |
| 联系人电子邮件地址 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTACT_EMAIL_ADDRESSES |
| 联系人条目ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTACT_ENTRYIDS |
| 联系人版本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTACT_VERSION |
| 容器修改版本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTAINER_MODIFY_VERSION |
| 内容保密算法标识 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_CONFIDENTIALITY_ALGORITHM_ID |
| 内容关联器 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_CORRELATOR |
| 内容标识符 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_IDENTIFIER |
| 内容完整性检查 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_INTEGRITY_CHECK |
| 内容长度 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_LENGTH |
| 请求返回内容 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENT_RETURN_REQUESTED |
| 内容排序顺序 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTENTS_SORT_ORDER |
| 控制标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_CONTROL_FLAGS |
| 控制标识 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONTROL_ID |
| 控制结构 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONTROL_STRUCTURE |
| 控制类型 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONTROL_TYPE |
| 对话键 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONVERSATION_KEY |
| 转换_EITS | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONVERSION_EITS |
| 禁止转换 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONVERSION_PROHIBITED |
| 禁止有损转换 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONVERSION_WITH_LOSS_PROHIBITED |
| 已转换_EITS | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CONVERTED_EITS |
| 关联 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CORRELATE |
| 关联_MTSID | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CORRELATE_MTSID |
| 创建模板 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CREATE_TEMPLATES |
| 创建版本 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CREATION_VERSION |
| EX_CURRENT_VERSION | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_CURRENT_VERSION |
| 默认创建DL | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DEF_CREATE_DL |
| 默认创建邮件用户 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DEF_CREATE_MAILUSER |
| 默认配置文件 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DEFAULT_PROFILE |
| 默认存储 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DEFAULT_STORE |
| 默认视图入口ID | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DEFAULT_VIEW_ENTRYID |
| 授权 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DELEGATION |
| 投递点 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DELIVERY_POINT |
| ΔX | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DELTAX |
| ΔY | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DELTAY |
| 详细信息表 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DETAILS_TABLE |
| 磁盘值 | Microsoft� Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DISC_VAL |
| 丢弃原因 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DISCARD_REASON |
| 披露收件人 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DISCLOSE_RECIPIENTS |
| 收件人披露 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DISCLOSURE_OF_RECIPIENTS |
| 离散值 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DISCRETE_VALUES |
| 分发列表展开历史 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DL_EXPANSION_HISTORY |
| 禁止分发列表展开 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_DL_EXPANSION_PROHIBITED |
| 显式转换 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_EXPLICIT_CONVERSION |
| 过滤钩子 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FILTERING_HOOKS |
| 查找器条目ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FINDER_ENTRYID |
| 表单类别 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_CATEGORY |
| 表单子类别 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_CATEGORY_SUB |
| 表单CLSID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_CLSID |
| 表单联系人名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_CONTACT_NAME |
| 表单设计器GUID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_DESIGNER_GUID |
| 表单设计师名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_DESIGNER_NAME |
| 表单隐藏 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_HIDDEN |
| 表单主机映射 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_HOST_MAP |
| 表单消息行为 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_MESSAGE_BEHAVIOR |
| 表单版本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_FORM_VERSION |
| 标头文件夹条目ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_HEADER_FOLDER_ENTRYID |
| 图标 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_ICON |
| 身份显示 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IDENTITY_DISPLAY |
| 身份条目ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IDENTITY_ENTRYID |
| 身份搜索键 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IDENTITY_SEARCH_KEY |
| 隐式转换被禁止 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_IMPLICIT_CONVERSION_PROHIBITED |
| 不完整复制 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INCOMPLETE_COPY |
| 互联网批准 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_APPROVED |
| 互联网文章编号 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_ARTICLE_NUMBER |
| 互联网控制 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_CONTROL |
| 互联网分发 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_DISTRIBUTION |
| 互联网跟进至 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_FOLLOWUP_TO |
| 互联网行 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_LINES |
| 互联网新闻组 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_NEWSGROUPS |
| 互联网NNTP路径 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_NNTP_PATH |
| 互联网组织 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_ORGANIZATION |
| 互联网优先级 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_INTERNET_PRECEDENCE |
| IPM标识 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_ID |
| IPM发件箱条目标识 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_OUTBOX_ENTRYID |
| IPM发件箱搜索键 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_OUTBOX_SEARCH_KEY |
| IPM请求返回 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_RETURN_REQUESTED |
| IPM已发送邮件条目标识 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_SENTMAIL_ENTRYID |
| IPM已发送邮件搜索键 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_SENTMAIL_SEARCH_KEY |
| IPM子树条目标识 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_SUBTREE_ENTRYID |
| IPM_子树_搜索_键 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_SUBTREE_SEARCH_KEY |
| IPM_废纸篓_条目ID | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_WASTEBASKET_ENTRYID |
| IPM_废纸篓_搜索_键 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_IPM_WASTEBASKET_SEARCH_KEY |
| 语言列表 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_LANGUAGES |
| 最近交付时间 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_LATEST_DELIVERY_TIME |
| 邮件权限 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_MAIL_PERMISSION |
| MDB提供者 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            Canonical name: <br/>            Alternate names: PR_MDB_PROVIDER |
| 消息投递ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_MESSAGE_DELIVERY_ID |
| 消息下载时间 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_MESSAGE_DOWNLOAD_TIME |
| 消息安全标签 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_MESSAGE_SECURITY_LABEL |
| 消息令牌 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_MESSAGE_TOKEN |
| 小图标 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_MINI_ICON |
| 修改版本 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_MODIFY_VERSION |
| 新闻组名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_NEWSGROUP_NAME |
| NNTP交叉引用 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_NNTP_XREF |
| 非收据原因 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_NON_RECEIPT_REASON |
| 已废弃的IPMS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_OBSOLETED_IPMS |
| 来源检查 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGIN_CHECK |
| 原始作者地址类型 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINAL_AUTHOR_ADDRTYPE |
| 原始作者电子邮件地址 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINAL_AUTHOR_EMAIL_ADDRESS |
| 原始_作者_搜索_键 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINAL_AUTHOR_SEARCH_KEY |
| 原始_显示_名称 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINAL_DISPLAY_NAME |
| 原始_EITS | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINAL_EITS |
| 原始_搜索_键 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINAL_SEARCH_KEY |
| 原本意图收件人地址类型 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINALLY_INTENDED_RECIP_ADDRTYPE |
| 原本意图收件人电子邮件地址 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINALLY_INTENDED_RECIP_EMAIL_ADDRESS |
| 最初意图的收件人条目ID | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINALLY_INTENDED_RECIP_ENTRYID |
| 最初意图的收件人姓名 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINALLY_INTENDED_RECIPIENT_NAME |
| 发起的MTA证书 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINATING_MTA_CERTIFICATE |
| 发件人及分发列表扩展历史 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINATOR_AND_DL_EXPANSION_HISTORY |
| 发件人证书 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINATOR_CERTIFICATE |
| 发件人请求的备用收件人 | Microsoft� Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。<br/>            规范名称：<br/>            别名：PR_ORIGINATOR_REQUESTED_ALTERNATE_RECIPIENT |
| 发件人返回地址 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_ORIGINATOR_RETURN_ADDRESS |
| 拥有_存储_条目ID | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_OWN_STORE_ENTRYID |
| 父项_显示 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PARENT_DISPLAY |
| 实体_递送_局部_传真_递送 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_DELIVERY_BUREAU_FAX_DELIVERY |
| 实体_递送_模式 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_DELIVERY_MODE |
| 实体_递送_报告_请求 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_DELIVERY_REPORT_REQUEST |
| 实体_转发_地址 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_FORWARDING_ADDRESS |
| 实体_转发_地址_已请求 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_FORWARDING_ADDRESS_REQUESTED |
| 实体_转发_禁止 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_FORWARDING_PROHIBITED |
| 实体_呈现_属性 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PHYSICAL_RENDITION_ATTRIBUTES |
| 发布文件夹条目 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_POST_FOLDER_ENTRIES |
| 发布文件夹名称 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_POST_FOLDER_NAMES |
| 发布回复被拒绝 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_POST_REPLY_DENIED |
| 发布回复文件夹条目 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_POST_REPLY_FOLDER_ENTRIES |
| 发布回复文件夹名称 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_POST_REPLY_FOLDER_NAMES |
| 预处理 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PREPROCESS |
| 主要能力 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PRIMARY_CAPABILITY |
| 个人资料名称 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROFILE_NAME |
| 交付凭证 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROOF_OF_DELIVERY |
| 请求交付凭证 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROOF_OF_DELIVERY_REQUESTED |
| 提交凭证 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROOF_OF_SUBMISSION |
| 请求提交凭证 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROOF_OF_SUBMISSION_REQUESTED |
| 提供程序显示 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROVIDER_DISPLAY |
| 提供程序DLL名称 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROVIDER_DLL_NAME |
| 提供程序序号 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            别名: PR_PROVIDER_ORDINAL |
| 提供程序提交时间 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_PROVIDER_SUBMIT_TIME |
| 提供程序唯一标识 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_PROVIDER_UID |
| RECEIVE_FOLDER_SETTINGS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RECEIVE_FOLDER_SETTINGS |
| 收件人证书 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RECIPIENT_CERTIFICATE |
| 建议收件人编号 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RECIPIENT_NUMBER_FOR_ADVICE |
| 收件人状态 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RECIPIENT_STATUS |
| 重定向历史 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REDIRECTION_HISTORY |
| 挂号邮件类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REGISTERED_MAIL_TYPE |
| 相关IPMS | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RELATED_IPMS |
| 远程进度 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REMOTE_PROGRESS |
| 远程进度文本 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REMOTE_PROGRESS_TEXT |
| 远程验证成功 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REMOTE_VALIDATE_OK |
| 报告分发列表名称 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REPORTING_DL_NAME |
| 报告MTA证书 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REPORTING_MTA_CERTIFICATE |
| 请求的投递方式 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_REQUESTED_DELIVERY_METHOD |
| 资源标志 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RESOURCE_FLAGS |
| 资源方法 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RESOURCE_METHODS |
| 资源路径 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RESOURCE_PATH |
| 资源类型 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RESOURCE_TYPE |
| 返回的_IPM | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RETURNED_IPM |
| RTF_同步主体计数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RTF_SYNC_BODY_COUNT |
| RTF_同步主体CRC | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RTF_SYNC_BODY_CRC |
| RTF_同步主体标签 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RTF_SYNC_BODY_TAG |
| RTF_同步前缀计数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RTF_SYNC_PREFIX_COUNT |
| RTF_同步尾随计数 | Microsoft� Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称： <br/>            备用名称： PR_RTF_SYNC_TRAILING_COUNT |
| SEARCH | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SEARCH |
| EX_SECURITY | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SECURITY |
| SENTMAIL_ENTRYID | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SENTMAIL_ENTRYID |
| SERVICE_DELETE_FILES | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_DELETE_FILES |
| SERVICE_DLL_NAME | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_DLL_NAME |
| SERVICE_ENTRY_NAME | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_ENTRY_NAME |
| SERVICE_EXTRA_UIDS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_EXTRA_UIDS |
| SERVICE_NAME | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_NAME |
| SERVICE_SUPPORT_FILES | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_SUPPORT_FILES |
| SERVICE_UID | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICE_UID |
| SERVICES | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SERVICES |
| SPOOLER_STATUS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SPOOLER_STATUS |
| STATUS | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_STATUS |
| STATUS_CODE | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_STATUS_CODE |
| STATUS_STRING | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_STATUS_STRING |
| 存储提供者 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_STORE_PROVIDERS |
| 存储记录键 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_STORE_RECORD_KEY |
| 主题_IPM | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SUBJECT_IPM |
| 提交标志 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SUBMIT_FLAGS |
| 取代 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_SUPERSEDES |
| 传输键 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_TRANSPORT_KEY |
| 传输提供程序 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_TRANSPORT_PROVIDERS |
| 传输状态 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_TRANSPORT_STATUS |
| MTS用户类型 | Microsoft� Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            备用名称: PR_TYPE_OF_MTS_USER |
| 有效文件夹掩码 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_VALID_FOLDER_MASK |
| 视图入口ID | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_VIEWS_ENTRYID |
| X400_内容类型 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_X400_CONTENT_TYPE |
| X400_延迟投递取消 | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_X400_DEFERRED_DELIVERY_CANCEL |
| XPOS | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_XPOS |
| YPOS | Microsoft� Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。<br/>            规范名称: <br/>            替代名称: PR_YPOS |
## 方法
| 名称 | 描述 |
| :- | :- |
| find(property_sets) |  |
| find(name) |  |
| find(id, type) |  |
| find(id) |  |
| find(tag) |  |
| find(name, type, property_set) |  |
| find(name, property_set) |  |
| find(lid, type, property_set) |  |
| find(lid, property_set) |  |
| get_values() |  |
| index_of(name) |  |
| find_or_get_current(item) |  |

### 另请参阅

* namespace [aspose.email.mapi](/email/python-net/aspose.email.mapi/)
* assembly [Aspose.Email](/email/python-net/)

