---
title: "KnownPropertyList"
second_title: "Aspose.Email for Java API 参考"
description: "只读的主属性列表为实现者提供了一个关于所有属性的单一信息来源，这些属性由构成 Exchange Server 协议文档 MS-OXPROPS 的规范描述。"
type: docs
weight: 362
url: /zh/java/com.aspose.email/knownpropertylist/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Iterable
```
public final class KnownPropertyList implements Iterable<PropertyDescriptor>
```

只读的主属性列表为实现者提供了一个关于所有属性的单一信息来源，这些属性由构成 Exchange Server 协议文档 (MS-OXPROPS) 的规范描述。对应 MS-OXPROPS 2014 年 7 月 31 日的第 16.2 版修订。
## 字段

| 字段 | 描述 |
| --- | --- |
| [ABSTRACT](#ABSTRACT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AB_DEFAULT_DIR](#AB-DEFAULT-DIR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AB_DEFAULT_PAB](#AB-DEFAULT-PAB) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AB_PROVIDERS](#AB-PROVIDERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AB_PROVIDER_ID](#AB-PROVIDER-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AB_SEARCH_PATH](#AB-SEARCH-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AB_SEARCH_PATH_UPDATE](#AB-SEARCH-PATH-UPDATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ACCEPT_LANGUAGE](#ACCEPT-LANGUAGE) | 包含 MIME Accept-Language 标头的值。 |
| [ACCESS](#ACCESS) | 指示客户端对该对象可用的操作。 |
| [ACCESS_CONTROL_LIST_DATA](#ACCESS-CONTROL-LIST-DATA) | 包含文件夹的权限列表。 |
| [ACCESS_LEVEL](#ACCESS-LEVEL) | 指示客户端对该对象的访问级别。 |
| [ACCOUNT](#ACCOUNT) | 包含地址簿对象的别名，这是用于标识该对象的备用名称。 |
| [ACTIVE_USER_ENTRYID](#ACTIVE-USER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ADDITIONAL_REN_ENTRY_IDS](#ADDITIONAL-REN-ENTRY-IDS) | 包含与冲突、同步问题、本地故障、服务器故障、垃圾邮件和垃圾邮件相关的多个特殊文件夹的索引条目 ID。 |
| [ADDITIONAL_REN_ENTRY_IDS_EX](#ADDITIONAL-REN-ENTRY-IDS-EX) | 包含一个块数组，指定多个特殊文件夹的 EntryID。 |
| [ADDRBOOK_FOR_LOCAL_SITE_ENTRYID](#ADDRBOOK-FOR-LOCAL-SITE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ADDRESS_BOOK_AUTHORIZED_SENDERS](#ADDRESS-BOOK-AUTHORIZED-SENDERS) | 指示收件人是否存在投递限制。 |
| [ADDRESS_BOOK_CONTAINER_ID](#ADDRESS-BOOK-CONTAINER-ID) | 包含 NSPI 服务器上容器的 ID。 |
| [ADDRESS_BOOK_DELIVERY_CONTENT_LENGTH](#ADDRESS-BOOK-DELIVERY-CONTENT-LENGTH) | 指定收件人可以接收的消息的最大大小（字节）。 |
| [ADDRESS_BOOK_DISPLAY_NAME](#ADDRESS-BOOK-DISPLAY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ADDRESS_BOOK_DISPLAY_NAME_PRINTABLE](#ADDRESS-BOOK-DISPLAY-NAME-PRINTABLE) | 包含显示名称的可打印字符串版本。 |
| [ADDRESS_BOOK_DISPLAY_TYPE_EXTENDED](#ADDRESS-BOOK-DISPLAY-TYPE-EXTENDED) | 包含一个值，指示如何在表格中或在消息的收件人中显示 Address Book 对象。 |
| [ADDRESS_BOOK_DISTRIBUTION_LIST_EXTERNAL_MEMBER_COUNT](#ADDRESS-BOOK-DISTRIBUTION-LIST-EXTERNAL-MEMBER-COUNT) | 包含分发列表中外部收件人的数量。 |
| [ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_COUNT](#ADDRESS-BOOK-DISTRIBUTION-LIST-MEMBER-COUNT) | 包含分发列表中收件人的总数。 |
| [ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_ACCEPTED](#ADDRESS-BOOK-DISTRIBUTION-LIST-MEMBER-SUBMIT-ACCEPTED) | 指示收件人存在投递限制。 |
| [ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_REJECTED](#ADDRESS-BOOK-DISTRIBUTION-LIST-MEMBER-SUBMIT-REJECTED) | 指示收件人存在投递限制。 |
| [ADDRESS_BOOK_DISTRIBUTION_LIST_REJECT_MESSAGES_FROM_DL_MEMBERS](#ADDRESS-BOOK-DISTRIBUTION-LIST-REJECT-MESSAGES-FROM-DL-MEMBERS) | 指示收件人存在投递限制。 |
| [ADDRESS_BOOK_ENTRY_ID](#ADDRESS-BOOK-ENTRY-ID) | 包含指向公共文件夹的目录对象的名称服务 EntryID。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_1](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-1) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_10](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-10) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_11](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-11) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_12](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-12) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_13](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-13) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_14](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-14) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_15](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-15) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_2](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-2) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_3](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-3) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_4](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-4) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_5](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-5) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_6](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-6) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_7](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-7) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_8](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-8) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_EXTENSION_ATTRIBUTE_9](#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-9) | 包含由修改显示模板的组织定义并填充的自定义值。 |
| [ADDRESS_BOOK_FOLDER_PATHNAME](#ADDRESS-BOOK-FOLDER-PATHNAME) | 此属性已弃用，应予以忽略。 |
| [ADDRESS_BOOK_HIERARCHICAL_CHILD_DEPARTMENTS](#ADDRESS-BOOK-HIERARCHICAL-CHILD-DEPARTMENTS) | 包含部门层级中的子部门。 |
| [ADDRESS_BOOK_HIERARCHICAL_DEPARTMENT_MEMBERS](#ADDRESS-BOOK-HIERARCHICAL-DEPARTMENT-MEMBERS) | 包含属于此部门的所有邮件用户。 |
| [ADDRESS_BOOK_HIERARCHICAL_IS_HIERARCHICAL_GROUP](#ADDRESS-BOOK-HIERARCHICAL-IS-HIERARCHICAL-GROUP) | 指示分发列表是否代表部门组。 |
| [ADDRESS_BOOK_HIERARCHICAL_PARENT_DEPARTMENT](#ADDRESS-BOOK-HIERARCHICAL-PARENT-DEPARTMENT) | 包含此部门所属的所有上级部门。 |
| [ADDRESS_BOOK_HIERARCHICAL_ROOT_DEPARTMENT](#ADDRESS-BOOK-HIERARCHICAL-ROOT-DEPARTMENT) | 包含组织部门层级中根 Department 对象或根部门组的可分辨名称 (DN)。 |
| [ADDRESS_BOOK_HIERARCHICAL_SHOW_IN_DEPARTMENTS](#ADDRESS-BOOK-HIERARCHICAL-SHOW-IN-DEPARTMENTS) | 列出邮件用户所属的所有 Department 对象。 |
| [ADDRESS_BOOK_HOME_MESSAGE_DATABASE](#ADDRESS-BOOK-HOME-MESSAGE-DATABASE) | 包含以 X500 DN 格式表示的 DN。 |
| [ADDRESS_BOOK_IS_MASTER](#ADDRESS-BOOK-IS-MASTER) | 如果可以在该容器中创建 Address Book 对象，则包含布尔值 TRUE；否则为 FALSE。 |
| [ADDRESS_BOOK_IS_MEMBER_OF_DISTRIBUTION_LIST](#ADDRESS-BOOK-IS-MEMBER-OF-DISTRIBUTION-LIST) | 列出对象所属的所有分发列表。 |
| [ADDRESS_BOOK_MANAGER](#ADDRESS-BOOK-MANAGER) | 包含引用邮件用户经理的一行记录。 |
| [ADDRESS_BOOK_MANAGER_DISTINGUISHED_NAME](#ADDRESS-BOOK-MANAGER-DISTINGUISHED-NAME) | 包含邮件用户经理的 DN。 |
| [ADDRESS_BOOK_MANAGE_DISTRIBUTION_LIST](#ADDRESS-BOOK-MANAGE-DISTRIBUTION-LIST) | 包含用于分发列表显示模板的信息。 |
| [ADDRESS_BOOK_MEMBER](#ADDRESS-BOOK-MEMBER) | 包含分发列表的成员。 |
| [ADDRESS_BOOK_MESSAGE_ID](#ADDRESS-BOOK-MESSAGE-ID) | 包含本地站点离线地址簿公共文件夹中第一条消息的短期消息 ID (MID)（[MS-OXCDATA] 第 2.2.1.2 节）。 |
| [ADDRESS_BOOK_MODERATION_ENABLED](#ADDRESS-BOOK-MODERATION-ENABLED) | 指示是否为邮件用户或分发列表启用了审核。 |
| [ADDRESS_BOOK_NETWORK_ADDRESS](#ADDRESS-BOOK-NETWORK-ADDRESS) | 包含服务器在网络使用的各种传输协议中已知的名称列表。 |
| [ADDRESS_BOOK_OBJECT_DISTINGUISHED_NAME](#ADDRESS-BOOK-OBJECT-DISTINGUISHED-NAME) | 包含 Address Book 对象的 DN。 |
| [ADDRESS_BOOK_OBJECT_GUID](#ADDRESS-BOOK-OBJECT-GUID) | 包含用于标识地址簿对象的 GUID。 |
| [ADDRESS_BOOK_ORGANIZATIONAL_UNIT_ROOT_DISTINGUISHED_NAME](#ADDRESS-BOOK-ORGANIZATIONAL-UNIT-ROOT-DISTINGUISHED-NAME) | 包含邮件用户组织的组织对象的 DN。 |
| [ADDRESS_BOOK_OWNER](#ADDRESS-BOOK-OWNER) | 包含引用分发列表所有者的一行。 |
| [ADDRESS_BOOK_OWNER_BACK_LINK](#ADDRESS-BOOK-OWNER-BACK-LINK) | 包含邮件用户拥有的分发列表列表。 |
| [ADDRESS_BOOK_PARENT_ENTRY_ID](#ADDRESS-BOOK-PARENT-ENTRY-ID) | 包含地址簿容器层次结构中父容器的 EntryID。 |
| [ADDRESS_BOOK_PHONETIC_COMPANY_NAME](#ADDRESS-BOOK-PHONETIC-COMPANY-NAME) | 包含 PidTagCompanyName 属性的音标表示（第 2.630 节）。 |
| [ADDRESS_BOOK_PHONETIC_DEPARTMENT_NAME](#ADDRESS-BOOK-PHONETIC-DEPARTMENT-NAME) | 包含 PidTagDepartmentName 属性的音标表示（第 2.663 节）。 |
| [ADDRESS_BOOK_PHONETIC_DISPLAY_NAME](#ADDRESS-BOOK-PHONETIC-DISPLAY-NAME) | 包含 PidTagDisplayName 属性的音标表示（第 2.667 节）。 |
| [ADDRESS_BOOK_PHONETIC_GIVEN_NAME](#ADDRESS-BOOK-PHONETIC-GIVEN-NAME) | 包含 PidTagGivenName 属性的音标表示（第 2.705 节）。 |
| [ADDRESS_BOOK_PHONETIC_SURNAME](#ADDRESS-BOOK-PHONETIC-SURNAME) | 包含 PidTagSurname 属性的音标表示（第 2.1026 节）。 |
| [ADDRESS_BOOK_PROVIDER_ARRAY_TYPE](#ADDRESS-BOOK-PROVIDER-ARRAY-TYPE) | 指定联系人的电子地址状态，并表示一组位标志。 |
| [ADDRESS_BOOK_PROVIDER_EMAIL_LIST](#ADDRESS-BOOK-PROVIDER-EMAIL-LIST) | 指定在 Contact 对象上设置了哪些电子地址属性。 |
| [ADDRESS_BOOK_PROXY_ADDRESSES](#ADDRESS-BOOK-PROXY-ADDRESSES) | 包含地址簿对象的备用电子邮件地址。 |
| [ADDRESS_BOOK_PUBLIC_DELEGATES](#ADDRESS-BOOK-PUBLIC-DELEGATES) | 包含被允许代表邮箱所有者发送电子邮件的邮件用户列表。 |
| [ADDRESS_BOOK_REPORTS](#ADDRESS-BOOK-REPORTS) | 列出所有 mail user\\ufffds 的直接下属。 |
| [ADDRESS_BOOK_ROOM_CAPACITY](#ADDRESS-BOOK-ROOM-CAPACITY) | 包含房间的最大容纳人数。 |
| [ADDRESS_BOOK_ROOM_CONTAINERS](#ADDRESS-BOOK-ROOM-CONTAINERS) | 包含表示包含资源对象（如会议室和设备）的地址簿容器的 DN 列表。 |
| [ADDRESS_BOOK_ROOM_DESCRIPTION](#ADDRESS-BOOK-ROOM-DESCRIPTION) | 包含资源对象的描述。 |
| [ADDRESS_BOOK_SENDER_HINT_TRANSLATIONS](#ADDRESS-BOOK-SENDER-HINT-TRANSLATIONS) | 包含默认邮件提示的区域标识符和翻译。 |
| [ADDRESS_BOOK_SENIORITY_INDEX](#ADDRESS-BOOK-SENIORITY-INDEX) | 包含一个有符号整数，指定地址簿对象分组的资历顺序，值越大表示成员资历越高。 |
| [ADDRESS_BOOK_TARGET_ADDRESS](#ADDRESS-BOOK-TARGET-ADDRESS) | 包含地址簿对象的外部系统电子邮件地址。 |
| [ADDRESS_BOOK_UNAUTHORIZED_SENDERS](#ADDRESS-BOOK-UNAUTHORIZED-SENDERS) | 指示收件人是否存在投递限制。 |
| [ADDRESS_BOOK_X_509_CERTIFICATE](#ADDRESS-BOOK-X-509-CERTIFICATE) | 包含邮件用户的 ASN\_1 DER 编码 X.509 证书。 |
| [ADDRESS_COUNTRY_CODE](#ADDRESS-COUNTRY-CODE) | 指定联系人的邮寄地址中的国家代码部分。 |
| [ADDRESS_TYPE](#ADDRESS-TYPE) | 包含 Message 对象的电子邮件地址类型。 |
| [AGING_DONT_AGE_ME](#AGING-DONT-AGE-ME) | 指定是否自动归档该消息。 |
| [ALLOW_EXTERNAL_CHECK](#ALLOW-EXTERNAL-CHECK) | 此属性设置为 TRUE。 |
| [ALL_ATTENDEES_STRING](#ALL-ATTENDEES-STRING) | 指定除组织者之外的所有与会者列表，包括资源和不可发送的与会者。 |
| [ALTERNATE_RECIPIENT](#ALTERNATE-RECIPIENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ALTERNATE_RECIPIENT_ALLOWED](#ALTERNATE-RECIPIENT-ALLOWED) | 指定发送者是否允许自动转发该消息。 |
| [ANNIVERSARY_EVENT_ENTRY_ID](#ANNIVERSARY-EVENT-ENTRY-ID) | 指定表示联系人周年纪念的 Appointment 对象的 EntryID。 |
| [ANR](#ANR) | 包含在模糊名称解析中使用的过滤器值。 |
| [APPLICATION_NAME](#APPLICATION-NAME) | 指定用于打开附加到 Document 对象的文件的应用程序。 |
| [APPOINTMENT_AUXILIARY_FLAGS](#APPOINTMENT-AUXILIARY-FLAGS) | 指定描述对象辅助状态的位字段。 |
| [APPOINTMENT_COLOR](#APPOINTMENT-COLOR) | 指定在显示 Calendar 对象时使用的颜色。 |
| [APPOINTMENT_COUNTER_PROPOSAL](#APPOINTMENT-COUNTER-PROPOSAL) | 指示 Meeting Response 对象是否为反建议。 |
| [APPOINTMENT_DURATION](#APPOINTMENT-DURATION) | 指定事件的时长（以分钟为单位）。 |
| [APPOINTMENT_END_DATE](#APPOINTMENT-END-DATE) | 指示约会结束的日期。 |
| [APPOINTMENT_END_TIME](#APPOINTMENT-END-TIME) | 指示约会结束的时间。 |
| [APPOINTMENT_END_WHOLE](#APPOINTMENT-END-WHOLE) | 指定事件的结束日期和时间。 |
| [APPOINTMENT_LAST_SEQUENCE](#APPOINTMENT-LAST-SEQUENCE) | 向组织者指示已发送给任何与会者的最后序列号。 |
| [APPOINTMENT_MESSAGE_CLASS](#APPOINTMENT-MESSAGE-CLASS) | 指示从 Meeting Request 对象生成的 Meeting 对象的消息类。 |
| [APPOINTMENT_NOT_ALLOW_PROPOSE](#APPOINTMENT-NOT-ALLOW-PROPOSE) | 指示是否不允许与会者为会议提出新的日期和/或时间。 |
| [APPOINTMENT_PROPOSAL_NUMBER](#APPOINTMENT-PROPOSAL-NUMBER) | 指定已发送反建议且尚未被组织者接受或拒绝的与会者数量。 |
| [APPOINTMENT_PROPOSED_DURATION](#APPOINTMENT-PROPOSED-DURATION) | 指示针对反建议的 PidLidAppointmentDuration 属性（第 2.11 节）的建议值。 |
| [APPOINTMENT_PROPOSED_END_WHOLE](#APPOINTMENT-PROPOSED-END-WHOLE) | 指定针对反建议的 PidLidAppointmentEndWhole 属性（第 2.14 节）的建议值。 |
| [APPOINTMENT_PROPOSED_START_WHOLE](#APPOINTMENT-PROPOSED-START-WHOLE) | 指定针对反建议的 PidLidAppointmentStartWhole 属性（第 2.29 节）的建议值。 |
| [APPOINTMENT_RECUR](#APPOINTMENT-RECUR) | 指定循环系列发生的日期和时间。 |
| [APPOINTMENT_REPLY_NAME](#APPOINTMENT-REPLY-NAME) | 指定最后回复会议请求或会议更新的用户。 |
| [APPOINTMENT_REPLY_TIME](#APPOINTMENT-REPLY-TIME) | 指定与会者对收到的会议请求或 Meeting Update 对象作出响应的日期和时间。 |
| [APPOINTMENT_SEQUENCE](#APPOINTMENT-SEQUENCE) | 指定 Meeting 对象的序列号。 |
| [APPOINTMENT_SEQUENCE_TIME](#APPOINTMENT-SEQUENCE-TIME) | 指示 PidLidAppointmentSequence 属性（第 2.25 节）上次修改的日期和时间。 |
| [APPOINTMENT_START_DATE](#APPOINTMENT-START-DATE) | 标识约会开始的日期。 |
| [APPOINTMENT_START_TIME](#APPOINTMENT-START-TIME) | 标识约会开始的时间。 |
| [APPOINTMENT_START_WHOLE](#APPOINTMENT-START-WHOLE) | 指定约会的开始日期和时间。 |
| [APPOINTMENT_STATE_FLAGS](#APPOINTMENT-STATE-FLAGS) | 指定描述对象状态的位字段。 |
| [APPOINTMENT_SUB_TYPE](#APPOINTMENT-SUB-TYPE) | 指定事件是否为全天事件。 |
| [APPOINTMENT_TIME_ZONE_DEFINITION_END_DISPLAY](#APPOINTMENT-TIME-ZONE-DEFINITION-END-DISPLAY) | 指定指示 PidLidAppointmentEndWhole 属性时区的时区信息（第 2.14 节）。 |
| [APPOINTMENT_TIME_ZONE_DEFINITION_RECUR](#APPOINTMENT-TIME-ZONE-DEFINITION-RECUR) | 指定描述如何在循环系列中将会议日期和时间转换为 UTC 以及从 UTC 转换的时区信息。 |
| [APPOINTMENT_TIME_ZONE_DEFINITION_START_DISPLAY](#APPOINTMENT-TIME-ZONE-DEFINITION-START-DISPLAY) | 指定指示 PidLidAppointmentStartWhole 属性时区的时区信息（第 2.29 节）。 |
| [APPOINTMENT_UNSENDABLE_RECIPIENTS](#APPOINTMENT-UNSENDABLE-RECIPIENTS) | 包含不可发送的与会者列表。 |
| [APPOINTMENT_UPDATE_TIME](#APPOINTMENT-UPDATE-TIME) | 指示约会上次更新的时间。 |
| [ARCHIVE_DATE](#ARCHIVE-DATE) | 指定以 UTC 为单位的日期，服务器将在此日期之后归档 Message 对象。 |
| [ARCHIVE_PERIOD](#ARCHIVE-PERIOD) | 指定 Message 对象可以保持未归档的天数。 |
| [ARCHIVE_TAG](#ARCHIVE-TAG) | 指定归档标签的 GUID。 |
| [ARRIVAL_TIME](#ARRIVAL-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ASSISTANT](#ASSISTANT) | 包含邮件用户行政助理的姓名。 |
| [ASSISTANT_TELEPHONE_NUMBER](#ASSISTANT-TELEPHONE-NUMBER) | 包含邮件用户行政助理的电话号码。 |
| [ASSOCIATED](#ASSOCIATED) | 指定正在同步的消息是否为 FAI 消息。 |
| [ASSOC_CONTENT_COUNT](#ASSOC-CONTENT-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ASSOC_MESSAGE_SIZE](#ASSOC-MESSAGE-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ASSOC_MESSAGE_SIZE_EXTENDED](#ASSOC-MESSAGE-SIZE-EXTENDED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ASSOC_MSG_W_ATTACH_COUNT](#ASSOC-MSG-W-ATTACH-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ATTACHMENT_CONTACT_PHOTO](#ATTACHMENT-CONTACT-PHOTO) | 指示联系人照片附件已附加到 Contact 对象。 |
| [ATTACHMENT_FLAGS](#ATTACHMENT-FLAGS) | 指示对 Attachment 对象的特殊处理。 |
| [ATTACHMENT_HIDDEN](#ATTACHMENT-HIDDEN) | 指示 Attachment 对象是否对最终用户隐藏。 |
| [ATTACHMENT_IS_FOLDER](#ATTACHMENT-IS-FOLDER) | 指示附件是否指向文件夹的值。 |
| [ATTACHMENT_LINK_ID](#ATTACHMENT-LINK-ID) | 包含附件链接的 Message 对象的类型。 |
| [ATTACHMENT_MAC_CONTENT_TYPE](#ATTACHMENT-MAC-CONTENT-TYPE) | 包含 Mac 附件的 Content-Type。 |
| [ATTACHMENT_MAC_INFO](#ATTACHMENT-MAC-INFO) | 包含与 Mac 附件关联的标头和资源分叉数据。 |
| [ATTACHMENT_ORIGINAL_PERMISSION_TYPE](#ATTACHMENT-ORIGINAL-PERMISSION-TYPE) | 附件的原始权限。 |
| [ATTACHMENT_ORIGINAL_URL](#ATTACHMENT-ORIGINAL-URL) | 附件的原始 URL。 |
| [ATTACHMENT_PERMISSION_TYPE](#ATTACHMENT-PERMISSION-TYPE) | 附件的权限。 |
| [ATTACHMENT_PREVIEW_URL](#ATTACHMENT-PREVIEW-URL) | 附件预览的 URL。 |
| [ATTACHMENT_PROVIDER_ENDPOINT_URL](#ATTACHMENT-PROVIDER-ENDPOINT-URL) | 附件提供程序的 URL。 |
| [ATTACHMENT_PROVIDER_TYPE](#ATTACHMENT-PROVIDER-TYPE) | 附件提供程序的类型。 |
| [ATTACHMENT_THUMBNAIL_URL](#ATTACHMENT-THUMBNAIL-URL) | 附件缩略图的 URL。 |
| [ATTACHMENT_X_400_PARAMETERS](#ATTACHMENT-X-400-PARAMETERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ATTACH_ADDITIONAL_INFORMATION](#ATTACH-ADDITIONAL-INFORMATION) | 包含附件编码信息。 |
| [ATTACH_CONTENT_BASE](#ATTACH-CONTENT-BASE) | 包含相对 URI 的基准。 |
| [ATTACH_CONTENT_ID](#ATTACH-CONTENT-ID) | 包含唯一对应于 Message 对象的内容标识符，该标识符匹配相应的区域：Message Attachment Properties 正式名称：PidTagAttachContentId 替代名称：PR\\_ATTACH\\_CONTENT\\_ID, PR\\_ATTACH\\_CONTENT\\_ID\\_A, PR\\_ATTACH\\_CONTENT\\_ID\\_W。 |
| [ATTACH_CONTENT_LOCATION](#ATTACH-CONTENT-LOCATION) | 包含相对或完整的 URI，该 URI 与 Message 对象的 HTML 正文中的相应引用匹配。 |
| [ATTACH_DATA_BINARY](#ATTACH-DATA-BINARY) | 包含要附加的文件内容。 |
| [ATTACH_DATA_OBJECT](#ATTACH-DATA-OBJECT) | 包含以特定应用程序格式表示的 Attachment 对象的二进制表示。 |
| [ATTACH_ENCODING](#ATTACH-ENCODING) | 包含关于 Attachment 对象的编码信息。 |
| [ATTACH_EXTENSION](#ATTACH-EXTENSION) | 包含指示附件文档类型的文件扩展名。 |
| [ATTACH_FILENAME](#ATTACH-FILENAME) | 包含 PidTagAttachLongFilename 属性的 8.3 名称（第 2.586 节）。 |
| [ATTACH_FLAGS](#ATTACH-FLAGS) | 指示在渲染数据时可能引用此附件的正文格式。 |
| [ATTACH_LONG_FILENAME](#ATTACH-LONG-FILENAME) | 包含 Attachment 对象的完整文件名及扩展名。 |
| [ATTACH_LONG_PATHNAME](#ATTACH-LONG-PATHNAME) | 包含完整限定路径和带扩展名的文件名。 |
| [ATTACH_METHOD](#ATTACH-METHOD) | 表示访问附件内容的方式。 |
| [ATTACH_MIME_TAG](#ATTACH-MIME-TAG) | 包含 content-type MIME 头。 |
| [ATTACH_NUMBER](#ATTACH-NUMBER) | 标识其所在 Message 对象中的 Attachment 对象。 |
| [ATTACH_ON_ASSOC_MSG_COUNT](#ATTACH-ON-ASSOC-MSG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ATTACH_ON_NORMAL_MSG_COUNT](#ATTACH-ON-NORMAL-MSG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ATTACH_PATHNAME](#ATTACH-PATHNAME) | 包含 PidTagAttachLongPathname 属性的 8.3 名称（第 2.587 节）。 |
| [ATTACH_PAYLOAD_CLASS](#ATTACH-PAYLOAD-CLASS) | 包含能够显示消息内容的对象的类名。 |
| [ATTACH_PAYLOAD_PROVIDER_GUID_STRING](#ATTACH-PAYLOAD-PROVIDER-GUID-STRING) | 包含能够显示消息内容的软件组件的 GUID。 |
| [ATTACH_RENDERING](#ATTACH-RENDERING) | 包含针对 Attachment 对象的 Windows Metafile，按照 [MS-WMF] 的规定。 |
| [ATTACH_SIZE](#ATTACH-SIZE) | 包含服务器上 Attachment 对象占用的大小（字节）。 |
| [ATTACH_TAG](#ATTACH-TAG) | 包含提供 Attachment 对象数据的应用程序的标识信息。 |
| [ATTACH_TRANSPORT_NAME](#ATTACH-TRANSPORT-NAME) | 包含附件文件的名称，已修改以便能够与 TNEF 消息关联。 |
| [ATTENDEE_CRITICAL_CHANGE](#ATTENDEE-CRITICAL-CHANGE) | 指定会议相关对象发送的日期和时间。 |
| [ATTRIBUTE_HIDDEN](#ATTRIBUTE-HIDDEN) | 指定文件夹的隐藏或显示状态。 |
| [ATTRIBUTE_READ_ONLY](#ATTRIBUTE-READ-ONLY) | 指示项目是否可以被修改或删除。 |
| [AUDIO_NOTES](#AUDIO-NOTES) | 包含在语音邮件递送到用户邮箱后对其的文本注释。 |
| [AUTHOR](#AUTHOR) | 指定附加到 Document 对象的文件的作者。 |
| [AUTHORIZING_USERS](#AUTHORIZING-USERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AUTOMATIC_SPEECH_RECOGNITION_DATA](#AUTOMATIC-SPEECH-RECOGNITION-DATA) | 包含未加密的语音邮件。 |
| [AUTO_ADD_NEW_SUBS](#AUTO-ADD-NEW-SUBS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [AUTO_FILL_LOCATION](#AUTO-FILL-LOCATION) | 指示 PidLidLocation 属性（第 2.159 节）的值是否设置为 PidTagDisplayName 属性（第 2.667 节）。 |
| [AUTO_FORWARDED](#AUTO-FORWARDED) | 指示 Message 对象已被自动生成或自动转发。 |
| [AUTO_FORWARD_COMMENT](#AUTO-FORWARD-COMMENT) | 包含自动生成的消息中包含的文本。 |
| [AUTO_LOG](#AUTO-LOG) | 指定应用程序是否为与此 Contact 对象关联的每个操作创建 Journal 对象。 |
| [AUTO_PROCESS_STATE](#AUTO-PROCESS-STATE) | 指定在电子邮件消息自动处理时使用的选项。 |
| [AUTO_RESPONSE_SUPPRESS](#AUTO-RESPONSE-SUPPRESS) | 指定客户端或服务器应用程序是否应放弃对该消息发送自动回复。 |
| [AUTO_START_CHECK](#AUTO-START-CHECK) | 指定在执行会议开始提醒时是否自动启动会议应用程序。 |
| [BILATERAL_INFO](#BILATERAL-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [BILLING](#BILLING) | 指定联系人的账单信息。 |
| [BIRTHDAY](#BIRTHDAY) | 包含邮件用户生日的日期（午夜时分）。 |
| [BIRTHDAY_EVENT_ENTRY_ID](#BIRTHDAY-EVENT-ENTRY-ID) | 指定表示联系人的生日的可选 Appointment 对象的 EntryID。 |
| [BIRTHDAY_LOCAL](#BIRTHDAY-LOCAL) | 指定联系人的生日。 |
| [BLOCK_STATUS](#BLOCK-STATUS) | 指示用户在消息正文中查看外部内容（例如 HTTP 服务器上图像的链接）的偏好。 |
| [BODY](#BODY) | 包含纯文本格式的消息正文文本。 |
| [BODY_CONTENT_ID](#BODY-CONTENT-ID) | 包含对应当前消息正文的 GUID。 |
| [BODY_CONTENT_LOCATION](#BODY-CONTENT-LOCATION) | 包含全局唯一的统一资源标识符（URI），用作当前消息正文的标签。 |
| [BODY_CRC](#BODY-CRC) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [BODY_HTML](#BODY-HTML) | 包含 Message 对象的 HTML 正文。 |
| [BUSINESS_2_TELEPHONE_NUMBER](#BUSINESS-2-TELEPHONE-NUMBER) | 包含邮件用户工作地点的第二电话号码。 |
| [BUSINESS_2_TELEPHONE_NUMBERS](#BUSINESS-2-TELEPHONE-NUMBERS) | 包含邮件用户工作地点的次要电话号码。 |
| [BUSINESS_CARD_CARD_PICTURE](#BUSINESS-CARD-CARD-PICTURE) | 包含用于名片的图像。 |
| [BUSINESS_CARD_DISPLAY_DEFINITION](#BUSINESS-CARD-DISPLAY-DEFINITION) | 包含用于将联系人显示为名片的用户自定义详细信息。 |
| [BUSINESS_FAX_NUMBER](#BUSINESS-FAX-NUMBER) | 包含邮件用户商务传真机的电话号码。 |
| [BUSINESS_HOME_PAGE](#BUSINESS-HOME-PAGE) | 包含邮件用户商务主页的 URL。 |
| [BUSINESS_TELEPHONE_NUMBER](#BUSINESS-TELEPHONE-NUMBER) | 包含邮件用户工作地点的主要电话号码。 |
| [BUSY_STATUS](#BUSY-STATUS) | 指定用户对对象描述的事件的可用性。 |
| [BYTE_COUNT](#BYTE-COUNT) | 指定附加到 Document 对象的文件的大小（以字节为单位）。 |
| [CACHED_COLUMN_COUNT](#CACHED-COLUMN-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CALENDAR_ATTENDEE_ROLE](#CALENDAR-ATTENDEE-ROLE) | 指定与会者的角色。 |
| [CALENDAR_BUSYSTATUS](#CALENDAR-BUSYSTATUS) | 指定与会者在其日历中约会时是否忙碌。 |
| [CALENDAR_CONTACT](#CALENDAR-CONTACT) | 标识会议与会者联系人的姓名。 |
| [CALENDAR_CONTACT_URL](#CALENDAR-CONTACT-URL) | 标识可通过 HTML 格式访问联系信息的 URL。 |
| [CALENDAR_CREATED](#CALENDAR-CREATED) | 标识组织者创建约会或会议的日期和时间（UTC）。 |
| [CALENDAR_DESCRIPTION_URL](#CALENDAR-DESCRIPTION-URL) | 指定包含约会或会议描述的资源的 URL。 |
| [CALENDAR_DURATION](#CALENDAR-DURATION) | 标识约会或会议的持续时间（以秒为单位）。 |
| [CALENDAR_EXCEPTION_DATE](#CALENDAR-EXCEPTION-DATE) | 标识对循环约会的例外日期列表。 |
| [CALENDAR_EXCEPTION_RULE](#CALENDAR-EXCEPTION-RULE) | 指定循环约会的例外规则。 |
| [CALENDAR_GEO_LATITUDE](#CALENDAR-GEO-LATITUDE) | 指定约会地点的地理纬度。 |
| [CALENDAR_GEO_LONGITUDE](#CALENDAR-GEO-LONGITUDE) | 指定约会地点的地理经度。 |
| [CALENDAR_INSTANCE_TYPE](#CALENDAR-INSTANCE-TYPE) | 指定约会的类型。 |
| [CALENDAR_IS_ORGANIZER](#CALENDAR-IS-ORGANIZER) | 指定与会者是否为约会或会议的组织者。 |
| [CALENDAR_LAST_MODIFIED](#CALENDAR-LAST-MODIFIED) | 指定约会上次修改的日期和时间（UTC）。 |
| [CALENDAR_LOCATION_URL](#CALENDAR-LOCATION-URL) | 指定包含位置信息的 HTML 格式 URL。 |
| [CALENDAR_MEETING_STATUS](#CALENDAR-MEETING-STATUS) | 指定约会或会议的状态。 |
| [CALENDAR_METHOD](#CALENDAR-METHOD) | 指定与 Appointment 对象关联的 iCalendar 方法。 |
| [CALENDAR_PRODUCT_ID](#CALENDAR-PRODUCT-ID) | 标识创建 iCalendar 格式流的产品。 |
| [CALENDAR_RECURRENCE_ID_RANGE](#CALENDAR-RECURRENCE-ID-RANGE) | 指定正在引用的循环约会的哪些实例。 |
| [CALENDAR_REMINDER_OFFSET](#CALENDAR-REMINDER-OFFSET) | 标识在约会开始前多少秒显示提醒。 |
| [CALENDAR_RESOURCES](#CALENDAR-RESOURCES) | 标识约会可用的资源列表，例如房间和视频设备。 |
| [CALENDAR_RSVP](#CALENDAR-RSVP) | 指定约会或会议的组织者是否请求响应。 |
| [CALENDAR_SEQUENCE](#CALENDAR-SEQUENCE) | 指定约会版本的序列号。 |
| [CALENDAR_TIME_ZONE](#CALENDAR-TIME-ZONE) | 指定约会或会议的时区。 |
| [CALENDAR_TIME_ZONE_ID](#CALENDAR-TIME-ZONE-ID) | 指定约会或会议的时区标识符。 |
| [CALENDAR_TRANSPARENT](#CALENDAR-TRANSPARENT) | 指定约会或会议是否对忙碌时间搜索可见。 |
| [CALENDAR_TYPE](#CALENDAR-TYPE) | 包含来自 PidLidAppointmentRecur 属性（第 2.22 节）的 CalendarType 字段值。 |
| [CALENDAR_UID](#CALENDAR-UID) | 指定约会或会议的唯一标识符。 |
| [CALENDAR_VERSION](#CALENDAR-VERSION) | 标识 iCalendar 规范的版本（如 [MS-OXCICAL] 第 2.1.3.1.1.3 节所指定），该版本是正确解释 iCalendar 对象所必需的。 |
| [CALLBACK_TELEPHONE_NUMBER](#CALLBACK-TELEPHONE-NUMBER) | 包含用于联系邮件用户的电话号码。 |
| [CALL_ID](#CALL-ID) | 包含与电话呼叫关联的唯一标识符。 |
| [CAR_TELEPHONE_NUMBER](#CAR-TELEPHONE-NUMBER) | 包含邮件用户的车载电话号码。 |
| [CATEGORIES](#CATEGORIES) | 包含分配给此 Message 对象的文本标签数组。 |
| [CATEGORY](#CATEGORY) | 指定附加到 Document 对象的文件类别。 |
| [CATEG_COUNT](#CATEG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CC_ATTENDEES_STRING](#CC-ATTENDEES-STRING) | 包含所有可发送的与会者（也是可选与会者）的列表。 |
| [CDO_RECURRENCEID](#CDO-RECURRENCEID) | 标识循环约会的特定实例。 |
| [CHANGE_ADVISOR](#CHANGE-ADVISOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CHANGE_HIGHLIGHT](#CHANGE-HIGHLIGHT) | 指定一个位字段，指示 Meeting 对象的更改方式。 |
| [CHANGE_KEY](#CHANGE-KEY) | 包含标识对象最近更改的结构。 |
| [CHANGE_NOTIFICATION_GUID](#CHANGE-NOTIFICATION-GUID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CHANGE_NUMBER](#CHANGE-NUMBER) | 包含标识当前正在同步的消息或文件夹最近更改的结构。 |
| [CHARACTER_COUNT](#CHARACTER-COUNT) | 指定附加到 Document 对象的文件的字符数。 |
| [CHILDRENS_NAMES](#CHILDRENS-NAMES) | 指定联系人的子项名称。 |
| [CLASSIFICATION](#CLASSIFICATION) | 包含已分配给关联 Message 对象的分类类别列表。 |
| [CLASSIFICATION_DESCRIPTION](#CLASSIFICATION-DESCRIPTION) | 包含对 PidLidClassification 属性（第 2.53 节）中包含的每个分类类别的可读摘要。 |
| [CLASSIFICATION_GUID](#CLASSIFICATION-GUID) | 包含用于标识 Message 对象使用的电子邮件分类类别列表的 GUID。 |
| [CLASSIFICATION_KEEP](#CLASSIFICATION-KEEP) | 指示该消息是否使用任何分类类别。 |
| [CLASSIFIED](#CLASSIFIED) | 指示此消息的内容是否被视为机密信息。 |
| [CLEAN_GLOBAL_OBJECT_ID](#CLEAN-GLOBAL-OBJECT-ID) | 包含对象全为零时的 PidLidGlobalObjectId 属性（第 2.142 节）的值。 |
| [CLIENT_ACTIONS](#CLIENT-ACTIONS) | 指定客户端在该消息上需要执行的操作。 |
| [CLIENT_INTENT](#CLIENT-INTENT) | 指示用户对该 Meeting 对象已执行的操作。 |
| [CLIENT_SUBMIT_TIME](#CLIENT-SUBMIT-TIME) | 包含电子邮件消息提交时的当前 UTC 时间。 |
| [CLIP_END](#CLIP-END) | 指定事件的结束日期和时间（UTC）。 |
| [CLIP_START](#CLIP-START) | 指定事件的开始日期和时间（UTC）。 |
| [CODE_PAGE_ID](#CODE-PAGE-ID) | 包含用于 Unicode 到双字节字符集（DBCS）字符串转换的客户端代码页标识符。 |
| [COLLABORATE_DOC](#COLLABORATE-DOC) | 指定用户加入会议时要启动的文档。 |
| [COLLECTOR](#COLLECTOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [COMMENT](#COMMENT) | 包含关于地址簿对象的用途或内容的注释。 |
| [COMMENTS](#COMMENTS) | 指定附加到 Document 对象的文件的注释。 |
| [COMMON_END](#COMMON-END) | 指示 Message 对象的结束时间。 |
| [COMMON_START](#COMMON-START) | 指示 Message 对象的开始时间。 |
| [COMMON_VIEWS_ENTRYID](#COMMON-VIEWS-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [COMPANIES](#COMPANIES) | 包含公司名称列表，每个名称均与在 PidLidContacts 属性中指定的联系人关联（[MS-OXCMSG] 第 2.2.1.57.2 节）。 |
| [COMPANY](#COMPANY) | 指定创建该文件的公司。 |
| [COMPANY_MAIN_TELEPHONE_NUMBER](#COMPANY-MAIN-TELEPHONE-NUMBER) | 包含邮件用户公司主电话号码。 |
| [COMPANY_NAME](#COMPANY-NAME) | 包含邮件用户的公司名称。 |
| [COMPUTER_NETWORK_NAME](#COMPUTER-NETWORK-NAME) | 包含邮件用户计算机网络的名称。 |
| [CONFERENCING_CHECK](#CONFERENCING-CHECK) | 区域：Conferencing 规范名称：PidLidConferencingCheck 别名：dispidConfCheck |
| [CONFERENCING_TYPE](#CONFERENCING-TYPE) | 指定会议的类型。 |
| [CONFLICT_ENTRY_ID](#CONFLICT-ENTRY-ID) | 包含冲突解决消息的 EntryID。 |
| [CONTACTS](#CONTACTS) | 包含在 PidLidContactLinkEntry 属性值中引用的每个地址簿 EntryID 的 PidTagDisplayName 属性（第 2.667 节）（第 2.70 节）。 |
| [CONTACT_ADDRTYPES](#CONTACT-ADDRTYPES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTACT_CHARACTER_SET](#CONTACT-CHARACTER-SET) | 指定用于联系人对象的字符集。 |
| [CONTACT_COUNT](#CONTACT-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTACT_DEFAULT_ADDRESS_INDEX](#CONTACT-DEFAULT-ADDRESS-INDEX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTACT_EMAIL_ADDRESSES](#CONTACT-EMAIL-ADDRESSES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTACT_ENTRYIDS](#CONTACT-ENTRYIDS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTACT_ITEM_DATA](#CONTACT-ITEM-DATA) | 指定应用程序用户界面中用于帮助显示联系人信息的可见字段。 |
| [CONTACT_LINKED_GLOBAL_ADDRESS_LIST_ENTRY_ID](#CONTACT-LINKED-GLOBAL-ADDRESS-LIST-ENTRY-ID) | 指定重复联系人链接的 GAL 联系人的 EntryID。 |
| [CONTACT_LINK_ENTRY](#CONTACT-LINK-ENTRY) | 包含 PidLidContacts 属性的元素（第 2.77 节）。 |
| [CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_ID](#CONTACT-LINK-GLOBAL-ADDRESS-LIST-LINK-ID) | 指定重复联系人链接的 GAL 联系人的 GUID。 |
| [CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_STATE](#CONTACT-LINK-GLOBAL-ADDRESS-LIST-LINK-STATE) | 指定 GAL 联系人与重复联系人之间链接的状态。 |
| [CONTACT_LINK_LINK_REJECT_HISTORY](#CONTACT-LINK-LINK-REJECT-HISTORY) | 包含先前因链接到重复联系人而被拒绝的 GAL 联系人列表。 |
| [CONTACT_LINK_NAME](#CONTACT-LINK-NAME) | 区域：联系人属性 标准名称：PidLidContactLinkName 替代名称：dispidContactLinkName |
| [CONTACT_LINK_SEARCH_KEY](#CONTACT-LINK-SEARCH-KEY) | 包含由消息对象链接的联系人对象的 SearchKeys 列表。 |
| [CONTACT_LINK_SMTP_ADDRESS_CACHE](#CONTACT-LINK-SMTP-ADDRESS-CACHE) | 包含该联系人的 SMTP 地址列表。 |
| [CONTACT_USER_FIELD_1](#CONTACT-USER-FIELD-1) | 包含用于向联系人对象的名片表示添加自定义文本的文字。 |
| [CONTACT_USER_FIELD_2](#CONTACT-USER-FIELD-2) | 包含用于向联系人对象的名片表示添加自定义文本的文字。 |
| [CONTACT_USER_FIELD_3](#CONTACT-USER-FIELD-3) | 包含用于向联系人对象的名片表示添加自定义文本的文字。 |
| [CONTACT_USER_FIELD_4](#CONTACT-USER-FIELD-4) | 包含用于向联系人对象的名片表示添加自定义文本的文字。 |
| [CONTACT_VERSION](#CONTACT-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTAINER_CLASS](#CONTAINER-CLASS) | 包含描述文件夹中消息对象类型的字符串值。 |
| [CONTAINER_CONTENTS](#CONTAINER-CONTENTS) | 始终为空。 |
| [CONTAINER_FLAGS](#CONTAINER-FLAGS) | 包含描述地址簿容器功能的标志位掩码。 |
| [CONTAINER_HIERARCHY](#CONTAINER-HIERARCHY) | 标识当前文件夹的所有子文件夹。 |
| [CONTAINER_MODIFY_VERSION](#CONTAINER-MODIFY-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENTS_SORT_ORDER](#CONTENTS-SORT-ORDER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENTS_SYNCHRONIZER](#CONTENTS-SYNCHRONIZER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_BASE](#CONTENT-BASE) | 指定 MIME Content-Base 头的值，该值定义用于解析消息正文中相对 URL 的基础 URI。 |
| [CONTENT_CLASS](#CONTENT-CLASS) | 包含标识消息对象内容类型的字符串。 |
| [CONTENT_CONFIDENTIALITY_ALGORITHM_ID](#CONTENT-CONFIDENTIALITY-ALGORITHM-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_CORRELATOR](#CONTENT-CORRELATOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_COUNT](#CONTENT-COUNT) | 指定标题行下方的行数。 |
| [CONTENT_FILTER_SPAM_CONFIDENCE_LEVEL](#CONTENT-FILTER-SPAM-CONFIDENCE-LEVEL) | 指示消息为垃圾邮件的置信度水平。 |
| [CONTENT_IDENTIFIER](#CONTENT-IDENTIFIER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_INTEGRITY_CHECK](#CONTENT-INTEGRITY-CHECK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_LENGTH](#CONTENT-LENGTH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_RETURN_REQUESTED](#CONTENT-RETURN-REQUESTED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_SEARCH_KEY](#CONTENT-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTENT_TYPE](#CONTENT-TYPE) | 指定正文部分内容的类型。 |
| [CONTENT_UNREAD_COUNT](#CONTENT-UNREAD-COUNT) | 指定标题行下方且 PidTagRead 属性（第 2.869 节）设置为 FALSE 的行数。 |
| [CONTROL_FLAGS](#CONTROL-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTROL_ID](#CONTROL-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTROL_STRUCTURE](#CONTROL-STRUCTURE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONTROL_TYPE](#CONTROL-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONVERSATION_ACTION_LAST_APPLIED_TIME](#CONVERSATION-ACTION-LAST-APPLIED-TIME) | 包含电子邮件对象在对话中最后一次收到的 UTC 时间，或用户最后一次修改对话操作的时间，以较晚者为准。 |
| [CONVERSATION_ACTION_MAX_DELIVERY_TIME](#CONVERSATION-ACTION-MAX-DELIVERY-TIME) | 包含 PidTagMessageDeliveryTime 属性的最大值 (section conversation action on the client. |
| [CONVERSATION_ACTION_MOVE_FOLDER_EID](#CONVERSATION-ACTION-MOVE-FOLDER-EID) | 包含目标文件夹的 EntryID。 |
| [CONVERSATION_ACTION_MOVE_STORE_EID](#CONVERSATION-ACTION-MOVE-STORE-EID) | 包含移动到不同消息存储中某文件夹的 EntryID。 |
| [CONVERSATION_ACTION_VERSION](#CONVERSATION-ACTION-VERSION) | 包含对话操作 FAI 消息的版本。 |
| [CONVERSATION_ID](#CONVERSATION-ID) | 包含从其他与对话相关的属性派生的计算值。 |
| [CONVERSATION_INDEX](#CONVERSATION-INDEX) | 指示此消息在对话线程中的相对位置。 |
| [CONVERSATION_INDEX_TRACKING](#CONVERSATION-INDEX-TRACKING) | 指示是否应使用 PidTagConversationIndex 属性（第 2.641 节）中的 GUID 部分来计算 PidTagConversationId 属性（第 2.640 节）。 |
| [CONVERSATION_KEY](#CONVERSATION-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONVERSATION_PROCESSED](#CONVERSATION-PROCESSED) | 指定在处理对话操作时使用的顺序号。 |
| [CONVERSATION_TOPIC](#CONVERSATION-TOPIC) | 包含原始主题的不变副本。 |
| [CONVERSION_EITS](#CONVERSION-EITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONVERSION_PROHIBITED](#CONVERSION-PROHIBITED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONVERSION_WITH_LOSS_PROHIBITED](#CONVERSION-WITH-LOSS-PROHIBITED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CONVERTED_EITS](#CONVERTED-EITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CORRELATE](#CORRELATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CORRELATE_MTSID](#CORRELATE-MTSID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [COUNTRY](#COUNTRY) | 包含邮件用户的国家/地区名称。 |
| [CREATE_DATE_TIME_READ_ONLY](#CREATE-DATE-TIME-READ-ONLY) | 指定文件首次创建的时间（UTC）。 |
| [CREATE_TEMPLATES](#CREATE-TEMPLATES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CREATION_TIME](#CREATION-TIME) | 包含对象创建的时间（UTC）。 |
| [CREATION_VERSION](#CREATION-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [CREATOR_ENTRY_ID](#CREATOR-ENTRY-ID) | 指定根据其通讯录 EntryID 的消息原始作者。 |
| [CREATOR_NAME](#CREATOR-NAME) | 包含 Message 对象创建者的名称。 |
| [CROSS_REFERENCE](#CROSS-REFERENCE) | 包含主机名（省略域）以及以空格分隔、冒号分隔的新闻组名称和消息编号对列表。 |
| [CURRENT_VERSION](#CURRENT-VERSION) | 指定发送该消息的客户端应用程序的构建号。 |
| [CURRENT_VERSION_NAME](#CURRENT-VERSION-NAME) | 指定发送该消息的客户端应用程序的名称。 |
| [CUSTOMER_ID](#CUSTOMER-ID) | 包含邮件用户的客户识别号。 |
| [DAM_BACK_PATCHED](#DAM-BACK-PATCHED) | 指示服务器是否更新了延迟操作消息（DAM）。 |
| [DAM_ORIGINAL_ENTRY_ID](#DAM-ORIGINAL-ENTRY-ID) | 包含客户端必须处理的已投递消息的 EntryID。 |
| [DAV_ID](#DAV-ID) | 指定日历项的唯一 ID。 |
| [DAV_IS_COLLECTION](#DAV-IS-COLLECTION) | 指示 Calendar 对象是否为集合。 |
| [DAV_IS_STRUCTURED_DOCUMENT](#DAV-IS-STRUCTURED-DOCUMENT) | 指示 Calendar 对象是否为结构化文档。 |
| [DAV_PARENT_NAME](#DAV-PARENT-NAME) | 指定包含 Calendar 对象的 Folder 对象的名称。 |
| [DAV_UID](#DAV-UID) | 指定项目的唯一标识符。 |
| [DAY_INTERVAL](#DAY-INTERVAL) | 标识重复模式的天间隔。 |
| [DAY_OF_MONTH](#DAY-OF-MONTH) | 标识约会或会议的月份中的天数。 |
| [DEFAULT_POST_MESSAGE_CLASS](#DEFAULT-POST-MESSAGE-CLASS) | 包含对象的消息类。 |
| [DEFAULT_PROFILE](#DEFAULT-PROFILE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DEFAULT_STORE](#DEFAULT-STORE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DEFAULT_VIEW_ENTRYID](#DEFAULT-VIEW-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DEFERRED_ACTION_MESSAGE_ORIGINAL_ENTRY_ID](#DEFERRED-ACTION-MESSAGE-ORIGINAL-ENTRY-ID) | 包含 DAM 的服务器 EntryID。 |
| [DEFERRED_DELIVERY_TIME](#DEFERRED-DELIVERY-TIME) | 包含发送方希望消息送达的日期和时间（UTC）。 |
| [DEFERRED_SEND_NUMBER](#DEFERRED-SEND-NUMBER) | 包含用于计算延迟发送消息时长的数字。 |
| [DEFERRED_SEND_TIME](#DEFERRED-SEND-TIME) | 包含客户端希望延迟发送消息的时间量。 |
| [DEFERRED_SEND_UNITS](#DEFERRED-SEND-UNITS) | 指定与 PidTagDeferredSendNumber 属性（第 2.654 节）值一起使用的时间单位乘数。 |
| [DEF_CREATE_DL](#DEF-CREATE-DL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DEF_CREATE_MAILUSER](#DEF-CREATE-MAILUSER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELEGATED_BY_RULE](#DELEGATED-BY-RULE) | 指定消息是否因触发委托转发规则而被转发。 |
| [DELEGATE_FLAGS](#DELEGATE-FLAGS) | 指示委托是否可以查看标记为私有的 Message 对象。 |
| [DELEGATE_MAIL](#DELEGATE-MAIL) | 指示委托是否对会议请求作出响应。 |
| [DELEGATION](#DELEGATION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_ASSOC_MESSAGE_SIZE_EXTENDED](#DELETED-ASSOC-MESSAGE-SIZE-EXTENDED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_ASSOC_MSG_COUNT](#DELETED-ASSOC-MSG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_COUNT_TOTAL](#DELETED-COUNT-TOTAL) | 包含已从文件夹中删除的消息总数，不包括在子文件夹中删除的消息。 |
| [DELETED_FOLDER_COUNT](#DELETED-FOLDER-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_MESSAGE_SIZE_EXTENDED](#DELETED-MESSAGE-SIZE-EXTENDED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_MSG_COUNT](#DELETED-MSG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_NORMAL_MESSAGE_SIZE_EXTENDED](#DELETED-NORMAL-MESSAGE-SIZE-EXTENDED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELETED_ON](#DELETED-ON) | 指定项目或文件夹以软删除的时间（UTC）。 |
| [DELETE_AFTER_SUBMIT](#DELETE-AFTER-SUBMIT) | 指示原始消息在发送后将被删除。 |
| [DELIVERY_POINT](#DELIVERY-POINT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELIVER_TIME](#DELIVER-TIME) | 包含送达状态通知（如 [RFC3464] 所指定）的送达时间，或消息处置通知（如 [RFC3798] 所指定）的送达时间。 |
| [DELTAX](#DELTAX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DELTAY](#DELTAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DEPARTMENT](#DEPARTMENT) | 服务器忽略此属性，客户端将其设置为空字符串。 |
| [DEPARTMENT_NAME](#DEPARTMENT-NAME) | 包含邮件用户所在部门的名称。 |
| [DEPTH](#DEPTH) | 指定给定行所在的嵌套类别数量。 |
| [DESIGN_IN_PROGRESS](#DESIGN-IN-PROGRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DETAILS_TABLE](#DETAILS-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DIRECTORY](#DIRECTORY) | 指定要使用的目录服务器。 |
| [DISABLE_FULL_FIDELITY](#DISABLE-FULL-FIDELITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISABLE_WINSOCK](#DISABLE-WINSOCK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISCARD_REASON](#DISCARD-REASON) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISCLOSE_RECIPIENTS](#DISCLOSE-RECIPIENTS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISCLOSURE_OF_RECIPIENTS](#DISCLOSURE-OF-RECIPIENTS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISCRETE_VALUES](#DISCRETE-VALUES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISC_VAL](#DISC-VAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DISPLAY_BCC](#DISPLAY-BCC) | 包含盲目抄送 (Bcc) 收件人的显示名称列表。 |
| [DISPLAY_CC](#DISPLAY-CC) | 包含抄送 (Cc) 收件人的显示名称列表。 |
| [DISPLAY_NAME](#DISPLAY-NAME) | 包含文件夹的显示名称。 |
| [DISPLAY_NAME_PREFIX](#DISPLAY-NAME-PREFIX) | 包含邮件用户的敬称。 |
| [DISPLAY_TO](#DISPLAY-TO) | 当电子邮件有主要收件人时，包含主要收件人显示名称的列表，使用分号分隔。 |
| [DISPLAY_TYPE](#DISPLAY-TYPE) | 包含一个整数值，指示如何在表格中或作为消息收件人显示地址簿对象。 |
| [DISPLAY_TYPE_EX](#DISPLAY-TYPE-EX) | 包含一个整数值，指示如何在表格中或作为消息收件人显示地址簿对象。 |
| [DISTRIBUTION_LIST_CHECKSUM](#DISTRIBUTION-LIST-CHECKSUM) | 指定 32 位循环冗余校验 (CRC) 多项式校验和，作为属性（第 2.96 节）。 |
| [DISTRIBUTION_LIST_MEMBERS](#DISTRIBUTION-LIST-MEMBERS) | 指定对应个人分发列表成员的对象 EntryID 列表。 |
| [DISTRIBUTION_LIST_NAME](#DISTRIBUTION-LIST-NAME) | 指定个人分发列表的名称。 |
| [DISTRIBUTION_LIST_ONE_OFF_MEMBERS](#DISTRIBUTION-LIST-ONE-OFF-MEMBERS) | 指定对应于个人分发列表成员的一次性 EntryID 列表。 |
| [DISTRIBUTION_LIST_STREAM](#DISTRIBUTION-LIST-STREAM) | 指定对应于个人分发列表成员的 EntryID 和一次性 EntryID 列表。 |
| [DL_EXPANSION_HISTORY](#DL-EXPANSION-HISTORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DL_EXPANSION_PROHIBITED](#DL-EXPANSION-PROHIBITED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DL_REPORT_FLAGS](#DL-REPORT-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [DOCUMENT_PARTS](#DOCUMENT-PARTS) | 指定文档每个部分的标题。 |
| [EDIT_TIME](#EDIT-TIME) | 指定文件最后编辑的时间。 |
| [EFORMS_FOR_LOCALE_ENTRYID](#EFORMS-FOR-LOCALE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EFORMS_LOCALE_ID](#EFORMS-LOCALE-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EFORMS_REGISTRY_ENTRYID](#EFORMS-REGISTRY-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMAIL_1_ADDRESS_TYPE](#EMAIL-1-ADDRESS-TYPE) | 指定电子地址的地址类型。 |
| [EMAIL_1_DISPLAY_NAME](#EMAIL-1-DISPLAY-NAME) | 指定电子邮件地址的用户可读显示名称。 |
| [EMAIL_1_EMAIL_ADDRESS](#EMAIL-1-EMAIL-ADDRESS) | 指定联系人的电子邮件地址。 |
| [EMAIL_1_ORIGINAL_DISPLAY_NAME](#EMAIL-1-ORIGINAL-DISPLAY-NAME) | 指定对应于 Contact 对象的电子邮件地址的 SMTP 邮件地址。 |
| [EMAIL_1_ORIGINAL_ENTRY_ID](#EMAIL-1-ORIGINAL-ENTRY-ID) | 指定对应于此电子地址的对象的 EntryID。 |
| [EMAIL_2_ADDRESS_TYPE](#EMAIL-2-ADDRESS-TYPE) | 指定电子地址的地址类型。 |
| [EMAIL_2_DISPLAY_NAME](#EMAIL-2-DISPLAY-NAME) | 指定电子邮件地址的用户可读显示名称。 |
| [EMAIL_2_EMAIL_ADDRESS](#EMAIL-2-EMAIL-ADDRESS) | 指定联系人的电子邮件地址。 |
| [EMAIL_2_ORIGINAL_DISPLAY_NAME](#EMAIL-2-ORIGINAL-DISPLAY-NAME) | 指定对应于 Contact 对象的电子邮件地址的 SMTP 邮件地址。 |
| [EMAIL_2_ORIGINAL_ENTRY_ID](#EMAIL-2-ORIGINAL-ENTRY-ID) | 指定对应于此电子地址的对象的 EntryID。 |
| [EMAIL_3_ADDRESS_TYPE](#EMAIL-3-ADDRESS-TYPE) | 指定电子地址的地址类型。 |
| [EMAIL_3_DISPLAY_NAME](#EMAIL-3-DISPLAY-NAME) | 指定电子邮件地址的用户可读显示名称。 |
| [EMAIL_3_EMAIL_ADDRESS](#EMAIL-3-EMAIL-ADDRESS) | 指定联系人的电子邮件地址。 |
| [EMAIL_3_ORIGINAL_DISPLAY_NAME](#EMAIL-3-ORIGINAL-DISPLAY-NAME) | 指定对应于 Contact 对象的电子邮件地址的 SMTP 邮件地址。 |
| [EMAIL_3_ORIGINAL_ENTRY_ID](#EMAIL-3-ORIGINAL-ENTRY-ID) | 指定对应于此电子地址的对象的 EntryID。 |
| [EMAIL_ADDRESS](#EMAIL-ADDRESS) | 包含 Message 对象的电子邮件地址。 |
| [EMS_AB_ACCESS_CATEGORY](#EMS-AB-ACCESS-CATEGORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ACTIVATION_SCHEDULE](#EMS-AB-ACTIVATION-SCHEDULE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ACTIVATION_STYLE](#EMS-AB-ACTIVATION-STYLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE](#EMS-AB-ADDRESS-ENTRY-DISPLAY-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE_MSDOS](#EMS-AB-ADDRESS-ENTRY-DISPLAY-TABLE-MSDOS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADDRESS_SYNTAX](#EMS-AB-ADDRESS-SYNTAX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADDRESS_TYPE](#EMS-AB-ADDRESS-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADMD](#EMS-AB-ADMD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADMIN_DESCRIPTION](#EMS-AB-ADMIN-DESCRIPTION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADMIN_DISPLAY_NAME](#EMS-AB-ADMIN-DISPLAY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ADMIN_EXTENSION_DLL](#EMS-AB-ADMIN-EXTENSION-DLL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ALIASED_OBJECT_NAME](#EMS-AB-ALIASED-OBJECT-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ALIASED_OBJECT_NAME_O](#EMS-AB-ALIASED-OBJECT-NAME-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ALT_RECIPIENT](#EMS-AB-ALT-RECIPIENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ALT_RECIPIENT_BL](#EMS-AB-ALT-RECIPIENT-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ALT_RECIPIENT_BL_O](#EMS-AB-ALT-RECIPIENT-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ALT_RECIPIENT_O](#EMS-AB-ALT-RECIPIENT-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ANCESTOR_ID](#EMS-AB-ANCESTOR-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ANONYMOUS_ACCESS](#EMS-AB-ANONYMOUS-ACCESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ANONYMOUS_ACCOUNT](#EMS-AB-ANONYMOUS-ACCOUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ASSOCIATION_LIFETIME](#EMS-AB-ASSOCIATION-LIFETIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ASSOC_NT_ACCOUNT](#EMS-AB-ASSOC-NT-ACCOUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ASSOC_PROTOCOL_CFG_NNTP](#EMS-AB-ASSOC-PROTOCOL-CFG-NNTP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ASSOC_PROTOCOL_CFG_NNTP_O](#EMS-AB-ASSOC-PROTOCOL-CFG-NNTP-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ASSOC_REMOTE_DXA](#EMS-AB-ASSOC-REMOTE-DXA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ASSOC_REMOTE_DXA_O](#EMS-AB-ASSOC-REMOTE-DXA-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ATTRIBUTE_CERTIFICATE](#EMS-AB-ATTRIBUTE-CERTIFICATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTHENTICATION_TO_USE](#EMS-AB-AUTHENTICATION-TO-USE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTHORITY_REVOCATION_LIST](#EMS-AB-AUTHORITY-REVOCATION-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTHORIZED_DOMAIN](#EMS-AB-AUTHORIZED-DOMAIN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTHORIZED_PASSWORD](#EMS-AB-AUTHORIZED-PASSWORD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTHORIZED_PASSWORD_CONFIRM](#EMS-AB-AUTHORIZED-PASSWORD-CONFIRM) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTHORIZED_USER](#EMS-AB-AUTHORIZED-USER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTH_ORIG_BL](#EMS-AB-AUTH-ORIG-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTH_ORIG_BL_O](#EMS-AB-AUTH-ORIG-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTOREPLY](#EMS-AB-AUTOREPLY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTOREPLY_MESSAGE](#EMS-AB-AUTOREPLY-MESSAGE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AUTOREPLY_SUBJECT](#EMS-AB-AUTOREPLY-SUBJECT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AVAILABLE_AUTHORIZATION_PACKAGES](#EMS-AB-AVAILABLE-AUTHORIZATION-PACKAGES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_AVAILABLE_DISTRIBUTIONS](#EMS-AB-AVAILABLE-DISTRIBUTIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_BRIDGEHEAD_SERVERS](#EMS-AB-BRIDGEHEAD-SERVERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_BRIDGEHEAD_SERVERS_O](#EMS-AB-BRIDGEHEAD-SERVERS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_BUSINESS_CATEGORY](#EMS-AB-BUSINESS-CATEGORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_BUSINESS_ROLES](#EMS-AB-BUSINESS-ROLES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF](#EMS-AB-CAN-CREATE-PF) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_BL](#EMS-AB-CAN-CREATE-PF-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_BL_O](#EMS-AB-CAN-CREATE-PF-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_DL](#EMS-AB-CAN-CREATE-PF-DL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_DL_BL](#EMS-AB-CAN-CREATE-PF-DL-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_DL_BL_O](#EMS-AB-CAN-CREATE-PF-DL-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_DL_O](#EMS-AB-CAN-CREATE-PF-DL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_CREATE_PF_O](#EMS-AB-CAN-CREATE-PF-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF](#EMS-AB-CAN-NOT-CREATE-PF) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_BL](#EMS-AB-CAN-NOT-CREATE-PF-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_BL_O](#EMS-AB-CAN-NOT-CREATE-PF-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_DL](#EMS-AB-CAN-NOT-CREATE-PF-DL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_DL_BL](#EMS-AB-CAN-NOT-CREATE-PF-DL-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_DL_BL_O](#EMS-AB-CAN-NOT-CREATE-PF-DL-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_DL_O](#EMS-AB-CAN-NOT-CREATE-PF-DL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_NOT_CREATE_PF_O](#EMS-AB-CAN-NOT-CREATE-PF-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CAN_PRESERVE_DNS](#EMS-AB-CAN-PRESERVE-DNS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CA_CERTIFICATE](#EMS-AB-CA-CERTIFICATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CERTIFICATE_CHAIN_V_3](#EMS-AB-CERTIFICATE-CHAIN-V-3) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CERTIFICATE_REVOCATION_LIST](#EMS-AB-CERTIFICATE-REVOCATION-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CERTIFICATE_REVOCATION_LIST_V_1](#EMS-AB-CERTIFICATE-REVOCATION-LIST-V-1) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CERTIFICATE_REVOCATION_LIST_V_3](#EMS-AB-CERTIFICATE-REVOCATION-LIST-V-3) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CHARACTER_SET](#EMS-AB-CHARACTER-SET) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CHARACTER_SET_LIST](#EMS-AB-CHARACTER-SET-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CHILD_RDNS](#EMS-AB-CHILD-RDNS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CLIENT_ACCESS_ENABLED](#EMS-AB-CLIENT-ACCESS-ENABLED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CLOCK_ALERT_OFFSET](#EMS-AB-CLOCK-ALERT-OFFSET) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CLOCK_ALERT_REPAIR](#EMS-AB-CLOCK-ALERT-REPAIR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CLOCK_WARNING_OFFSET](#EMS-AB-CLOCK-WARNING-OFFSET) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CLOCK_WARNING_REPAIR](#EMS-AB-CLOCK-WARNING-REPAIR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_COMPROMISED_KEY_LIST](#EMS-AB-COMPROMISED-KEY-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_COMPUTER_NAME](#EMS-AB-COMPUTER-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONNECTED_DOMAINS](#EMS-AB-CONNECTED-DOMAINS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONNECTION_LIST_FILTER](#EMS-AB-CONNECTION-LIST-FILTER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONNECTION_LIST_FILTER_TYPE](#EMS-AB-CONNECTION-LIST-FILTER-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONNECTION_TYPE](#EMS-AB-CONNECTION-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONTAINER_INFO](#EMS-AB-CONTAINER-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONTENT_TYPE](#EMS-AB-CONTENT-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONTROL_MSG_FOLDER_ID](#EMS-AB-CONTROL-MSG-FOLDER-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CONTROL_MSG_RULES](#EMS-AB-CONTROL-MSG-RULES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_COST](#EMS-AB-COST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_COUNTRY_NAME](#EMS-AB-COUNTRY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CROSS_CERTIFICATE_CRL](#EMS-AB-CROSS-CERTIFICATE-CRL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_CROSS_CERTIFICATE_PAIR](#EMS-AB-CROSS-CERTIFICATE-PAIR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DEFAULT_MESSAGE_FORMAT](#EMS-AB-DEFAULT-MESSAGE-FORMAT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DELEGATE_USER](#EMS-AB-DELEGATE-USER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DELIVERY_MECHANISM](#EMS-AB-DELIVERY-MECHANISM) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DELIVER_AND_REDIRECT](#EMS-AB-DELIVER-AND-REDIRECT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DELIV_EITS](#EMS-AB-DELIV-EITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DELIV_EXT_CONT_TYPES](#EMS-AB-DELIV-EXT-CONT-TYPES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DELTA_REVOCATION_LIST](#EMS-AB-DELTA-REVOCATION-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DESCRIPTION](#EMS-AB-DESCRIPTION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DESTINATION_INDICATOR](#EMS-AB-DESTINATION-INDICATOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DIAGNOSTIC_REG_KEY](#EMS-AB-DIAGNOSTIC-REG-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DISABLED_GATEWAY_PROXY](#EMS-AB-DISABLED-GATEWAY-PROXY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DISABLE_DEFERRED_COMMIT](#EMS-AB-DISABLE-DEFERRED-COMMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DISPLAY_NAME_OVERRIDE](#EMS-AB-DISPLAY-NAME-OVERRIDE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DISPLAY_NAME_SUFFIX](#EMS-AB-DISPLAY-NAME-SUFFIX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DL_MEMBER_RULE](#EMS-AB-DL-MEMBER-RULE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DL_MEM_REJECT_PERMS_BL](#EMS-AB-DL-MEM-REJECT-PERMS-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DL_MEM_REJECT_PERMS_BL_O](#EMS-AB-DL-MEM-REJECT-PERMS-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DMD_NAME](#EMS-AB-DMD-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DOMAIN_DEF_ALT_RECIP](#EMS-AB-DOMAIN-DEF-ALT-RECIP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DOMAIN_DEF_ALT_RECIP_O](#EMS-AB-DOMAIN-DEF-ALT-RECIP-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DOMAIN_NAME](#EMS-AB-DOMAIN-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DO_OAB_VERSION](#EMS-AB-DO-OAB-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DSA_SIGNATURE](#EMS-AB-DSA-SIGNATURE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_ADMIN_COPY](#EMS-AB-DXA-ADMIN-COPY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_ADMIN_FORWARD](#EMS-AB-DXA-ADMIN-FORWARD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_ADMIN_UPDATE](#EMS-AB-DXA-ADMIN-UPDATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_APPEND_REQCN](#EMS-AB-DXA-APPEND-REQCN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_CONF_CONTAINER_LIST](#EMS-AB-DXA-CONF-CONTAINER-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_CONF_CONTAINER_LIST_O](#EMS-AB-DXA-CONF-CONTAINER-LIST-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_CONF_REQ_TIME](#EMS-AB-DXA-CONF-REQ-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_CONF_SEQ](#EMS-AB-DXA-CONF-SEQ) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_CONF_SEQ_USN](#EMS-AB-DXA-CONF-SEQ-USN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_EXCHANGE_OPTIONS](#EMS-AB-DXA-EXCHANGE-OPTIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_EXPORT_NOW](#EMS-AB-DXA-EXPORT-NOW) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_FLAGS](#EMS-AB-DXA-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_IMPORT_NOW](#EMS-AB-DXA-IMPORT-NOW) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_IMP_SEQ](#EMS-AB-DXA-IMP-SEQ) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_IMP_SEQ_TIME](#EMS-AB-DXA-IMP-SEQ-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_IMP_SEQ_USN](#EMS-AB-DXA-IMP-SEQ-USN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_IN_TEMPLATE_MAP](#EMS-AB-DXA-IN-TEMPLATE-MAP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_LOCAL_ADMIN](#EMS-AB-DXA-LOCAL-ADMIN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_LOCAL_ADMIN_O](#EMS-AB-DXA-LOCAL-ADMIN-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_LOGGING_LEVEL](#EMS-AB-DXA-LOGGING-LEVEL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_NATIVE_ADDRESS_TYPE](#EMS-AB-DXA-NATIVE-ADDRESS-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_OUT_TEMPLATE_MAP](#EMS-AB-DXA-OUT-TEMPLATE-MAP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PASSWORD](#EMS-AB-DXA-PASSWORD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_EXCHANGE_OPTIONS](#EMS-AB-DXA-PREV-EXCHANGE-OPTIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_EXPORT_NATIVE_ONLY](#EMS-AB-DXA-PREV-EXPORT-NATIVE-ONLY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_IN_EXCHANGE_SENSITIVITY](#EMS-AB-DXA-PREV-IN-EXCHANGE-SENSITIVITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_REMOTE_ENTRIES](#EMS-AB-DXA-PREV-REMOTE-ENTRIES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_REMOTE_ENTRIES_O](#EMS-AB-DXA-PREV-REMOTE-ENTRIES-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_REPLICATION_SENSITIVITY](#EMS-AB-DXA-PREV-REPLICATION-SENSITIVITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_TEMPLATE_OPTIONS](#EMS-AB-DXA-PREV-TEMPLATE-OPTIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_PREV_TYPES](#EMS-AB-DXA-PREV-TYPES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_RECIPIENT_CP](#EMS-AB-DXA-RECIPIENT-CP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_REMOTE_CLIENT](#EMS-AB-DXA-REMOTE-CLIENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_REMOTE_CLIENT_O](#EMS-AB-DXA-REMOTE-CLIENT-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_REQNAME](#EMS-AB-DXA-REQNAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_REQ_SEQ](#EMS-AB-DXA-REQ-SEQ) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_REQ_SEQ_TIME](#EMS-AB-DXA-REQ-SEQ-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_REQ_SEQ_USN](#EMS-AB-DXA-REQ-SEQ-USN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_SVR_SEQ](#EMS-AB-DXA-SVR-SEQ) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_SVR_SEQ_TIME](#EMS-AB-DXA-SVR-SEQ-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_SVR_SEQ_USN](#EMS-AB-DXA-SVR-SEQ-USN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_TASK](#EMS-AB-DXA-TASK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_TEMPLATE_OPTIONS](#EMS-AB-DXA-TEMPLATE-OPTIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_TEMPLATE_TIMESTAMP](#EMS-AB-DXA-TEMPLATE-TIMESTAMP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_TYPES](#EMS-AB-DXA-TYPES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_UNCONF_CONTAINER_LIST](#EMS-AB-DXA-UNCONF-CONTAINER-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_DXA_UNCONF_CONTAINER_LIST_O](#EMS-AB-DXA-UNCONF-CONTAINER-LIST-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EMPLOYEE_NUMBER](#EMS-AB-EMPLOYEE-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EMPLOYEE_TYPE](#EMS-AB-EMPLOYEE-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENABLED](#EMS-AB-ENABLED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENABLED_AUTHORIZATION_PACKAGES](#EMS-AB-ENABLED-AUTHORIZATION-PACKAGES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENABLED_PROTOCOLS](#EMS-AB-ENABLED-PROTOCOLS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENABLED_PROTOCOL_CFG](#EMS-AB-ENABLED-PROTOCOL-CFG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENABLE_COMPATIBILITY](#EMS-AB-ENABLE-COMPATIBILITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENCAPSULATION_METHOD](#EMS-AB-ENCAPSULATION-METHOD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENCRYPT](#EMS-AB-ENCRYPT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENCRYPT_ALG_LIST_NA](#EMS-AB-ENCRYPT-ALG-LIST-NA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENCRYPT_ALG_LIST_OTHER](#EMS-AB-ENCRYPT-ALG-LIST-OTHER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENCRYPT_ALG_SELECTED_NA](#EMS-AB-ENCRYPT-ALG-SELECTED-NA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ENCRYPT_ALG_SELECTED_OTHER](#EMS-AB-ENCRYPT-ALG-SELECTED-OTHER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXPAND_DLS_LOCALLY](#EMS-AB-EXPAND-DLS-LOCALLY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXPIRATION_TIME](#EMS-AB-EXPIRATION-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXPORT_CONTAINERS](#EMS-AB-EXPORT-CONTAINERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXPORT_CONTAINERS_O](#EMS-AB-EXPORT-CONTAINERS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXPORT_CUSTOM_RECIPIENTS](#EMS-AB-EXPORT-CUSTOM-RECIPIENTS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXTENDED_CHARS_ALLOWED](#EMS-AB-EXTENDED-CHARS-ALLOWED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXTENSION_DATA](#EMS-AB-EXTENSION-DATA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXTENSION_NAME](#EMS-AB-EXTENSION-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_EXTENSION_NAME_INHERITED](#EMS-AB-EXTENSION-NAME-INHERITED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FACSIMILE_TELEPHONE_NUMBER](#EMS-AB-FACSIMILE-TELEPHONE-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FILE_VERSION](#EMS-AB-FILE-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FILTER_LOCAL_ADDRESSES](#EMS-AB-FILTER-LOCAL-ADDRESSES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FOLDERS_CONTAINER](#EMS-AB-FOLDERS-CONTAINER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FOLDERS_CONTAINER_O](#EMS-AB-FOLDERS-CONTAINER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FORM_DATA](#EMS-AB-FORM-DATA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_FORWARDING_ADDRESS](#EMS-AB-FORWARDING-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GARBAGE_COLL_PERIOD](#EMS-AB-GARBAGE-COLL-PERIOD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GATEWAY_LOCAL_CRED](#EMS-AB-GATEWAY-LOCAL-CRED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GATEWAY_LOCAL_DESIG](#EMS-AB-GATEWAY-LOCAL-DESIG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GATEWAY_PROXY](#EMS-AB-GATEWAY-PROXY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GATEWAY_ROUTING_TREE](#EMS-AB-GATEWAY-ROUTING-TREE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GENERATION_QUALIFIER](#EMS-AB-GENERATION-QUALIFIER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_1](#EMS-AB-GROUP-BY-ATTR-1) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_2](#EMS-AB-GROUP-BY-ATTR-2) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_3](#EMS-AB-GROUP-BY-ATTR-3) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_4](#EMS-AB-GROUP-BY-ATTR-4) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_VALUE_DN](#EMS-AB-GROUP-BY-ATTR-VALUE-DN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_VALUE_DN_O](#EMS-AB-GROUP-BY-ATTR-VALUE-DN-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GROUP_BY_ATTR_VALUE_STR](#EMS-AB-GROUP-BY-ATTR-VALUE-STR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_GWART_LAST_MODIFIED](#EMS-AB-GWART-LAST-MODIFIED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HAS_FULL_REPLICA_NCS](#EMS-AB-HAS-FULL-REPLICA-NCS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HAS_FULL_REPLICA_NCS_O](#EMS-AB-HAS-FULL-REPLICA-NCS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HAS_MASTER_NCS](#EMS-AB-HAS-MASTER-NCS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HAS_MASTER_NCS_O](#EMS-AB-HAS-MASTER-NCS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HELP_DATA_16](#EMS-AB-HELP-DATA-16) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HELP_DATA_32](#EMS-AB-HELP-DATA-32) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HELP_FILE_NAME](#EMS-AB-HELP-FILE-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HEURISTICS](#EMS-AB-HEURISTICS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HIDE_DL_MEMBERSHIP](#EMS-AB-HIDE-DL-MEMBERSHIP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HIDE_FROM_ADDRESS_BOOK](#EMS-AB-HIDE-FROM-ADDRESS-BOOK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HIERARCHY_PATH](#EMS-AB-HIERARCHY-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOME_MDB_BL](#EMS-AB-HOME-MDB-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOME_MDB_BL_O](#EMS-AB-HOME-MDB-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOME_MTA](#EMS-AB-HOME-MTA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOME_MTA_O](#EMS-AB-HOME-MTA-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOME_PUBLIC_SERVER](#EMS-AB-HOME-PUBLIC-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOME_PUBLIC_SERVER_O](#EMS-AB-HOME-PUBLIC-SERVER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HOUSE_IDENTIFIER](#EMS-AB-HOUSE-IDENTIFIER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HTTP_PUB_AB_ATTRIBUTES](#EMS-AB-HTTP-PUB-AB-ATTRIBUTES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HTTP_PUB_GAL](#EMS-AB-HTTP-PUB-GAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HTTP_PUB_GAL_LIMIT](#EMS-AB-HTTP-PUB-GAL-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HTTP_PUB_PF](#EMS-AB-HTTP-PUB-PF) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_HTTP_SERVERS](#EMS-AB-HTTP-SERVERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_IMPORTED_FROM](#EMS-AB-IMPORTED-FROM) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_IMPORT_CONTAINER](#EMS-AB-IMPORT-CONTAINER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_IMPORT_CONTAINER_O](#EMS-AB-IMPORT-CONTAINER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_IMPORT_SENSITIVITY](#EMS-AB-IMPORT-SENSITIVITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_ACCEPT_ALL](#EMS-AB-INBOUND-ACCEPT-ALL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_DN](#EMS-AB-INBOUND-DN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_DN_O](#EMS-AB-INBOUND-DN-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_HOST](#EMS-AB-INBOUND-HOST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_NEWSFEED](#EMS-AB-INBOUND-NEWSFEED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_NEWSFEED_TYPE](#EMS-AB-INBOUND-NEWSFEED-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_SITES](#EMS-AB-INBOUND-SITES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INBOUND_SITES_O](#EMS-AB-INBOUND-SITES-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INCOMING_MSG_SIZE_LIMIT](#EMS-AB-INCOMING-MSG-SIZE-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INCOMING_PASSWORD](#EMS-AB-INCOMING-PASSWORD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INSADMIN](#EMS-AB-INSADMIN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INSADMIN_O](#EMS-AB-INSADMIN-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INSTANCE_TYPE](#EMS-AB-INSTANCE-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INTERNATIONAL_ISDN_NUMBER](#EMS-AB-INTERNATIONAL-ISDN-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_INVOCATION_ID](#EMS-AB-INVOCATION-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_IS_DELETED](#EMS-AB-IS-DELETED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_IS_SINGLE_VALUED](#EMS-AB-IS-SINGLE-VALUED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_KCC_STATUS](#EMS-AB-KCC-STATUS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_KM_SERVER](#EMS-AB-KM-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_KM_SERVER_O](#EMS-AB-KM-SERVER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_KNOWLEDGE_INFORMATION](#EMS-AB-KNOWLEDGE-INFORMATION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LABELEDURI](#EMS-AB-LABELEDURI) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LANGUAGE](#EMS-AB-LANGUAGE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LANGUAGE_ISO_639](#EMS-AB-LANGUAGE-ISO-639) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LDAP_DISPLAY_NAME](#EMS-AB-LDAP-DISPLAY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LDAP_SEARCH_CFG](#EMS-AB-LDAP-SEARCH-CFG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LINE_WRAP](#EMS-AB-LINE-WRAP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LINK_ID](#EMS-AB-LINK-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LIST_PUBLIC_FOLDERS](#EMS-AB-LIST-PUBLIC-FOLDERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOCAL_BRIDGE_HEAD](#EMS-AB-LOCAL-BRIDGE-HEAD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOCAL_BRIDGE_HEAD_ADDRESS](#EMS-AB-LOCAL-BRIDGE-HEAD-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOCAL_INITIAL_TURN](#EMS-AB-LOCAL-INITIAL-TURN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOCAL_SCOPE](#EMS-AB-LOCAL-SCOPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOCAL_SCOPE_O](#EMS-AB-LOCAL-SCOPE-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOG_FILENAME](#EMS-AB-LOG-FILENAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_LOG_ROLLOVER_INTERVAL](#EMS-AB-LOG-ROLLOVER-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MAIL_DROP](#EMS-AB-MAIL-DROP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MAINTAIN_AUTOREPLY_HISTORY](#EMS-AB-MAINTAIN-AUTOREPLY-HISTORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MAPI_DISPLAY_TYPE](#EMS-AB-MAPI-DISPLAY-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MAPI_ID](#EMS-AB-MAPI-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MAXIMUM_OBJECT_ID](#EMS-AB-MAXIMUM-OBJECT-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MDB_BACKOFF_INTERVAL](#EMS-AB-MDB-BACKOFF-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MDB_MSG_TIME_OUT_PERIOD](#EMS-AB-MDB-MSG-TIME-OUT-PERIOD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MDB_OVER_QUOTA_LIMIT](#EMS-AB-MDB-OVER-QUOTA-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MDB_STORAGE_QUOTA](#EMS-AB-MDB-STORAGE-QUOTA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MDB_UNREAD_LIMIT](#EMS-AB-MDB-UNREAD-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MDB_USE_DEFAULTS](#EMS-AB-MDB-USE-DEFAULTS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MESSAGE_TRACKING_ENABLED](#EMS-AB-MESSAGE-TRACKING-ENABLED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MIME_TYPES](#EMS-AB-MIME-TYPES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MODERATED](#EMS-AB-MODERATED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MODERATOR](#EMS-AB-MODERATOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORED_CONFIGURATIONS](#EMS-AB-MONITORED-CONFIGURATIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORED_CONFIGURATIONS_O](#EMS-AB-MONITORED-CONFIGURATIONS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORED_SERVERS](#EMS-AB-MONITORED-SERVERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORED_SERVERS_O](#EMS-AB-MONITORED-SERVERS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORED_SERVICES](#EMS-AB-MONITORED-SERVICES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_ALERT_DELAY](#EMS-AB-MONITORING-ALERT-DELAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_ALERT_UNITS](#EMS-AB-MONITORING-ALERT-UNITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_AVAILABILITY_STYLE](#EMS-AB-MONITORING-AVAILABILITY-STYLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_AVAILABILITY_WINDOW](#EMS-AB-MONITORING-AVAILABILITY-WINDOW) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_CACHED_VIA_MAIL](#EMS-AB-MONITORING-CACHED-VIA-MAIL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_CACHED_VIA_MAIL_O](#EMS-AB-MONITORING-CACHED-VIA-MAIL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_CACHED_VIA_RPC](#EMS-AB-MONITORING-CACHED-VIA-RPC) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_CACHED_VIA_RPC_O](#EMS-AB-MONITORING-CACHED-VIA-RPC-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_ESCALATION_PROCEDURE](#EMS-AB-MONITORING-ESCALATION-PROCEDURE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_HOTSITE_POLL_INTERVAL](#EMS-AB-MONITORING-HOTSITE-POLL-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_HOTSITE_POLL_UNITS](#EMS-AB-MONITORING-HOTSITE-POLL-UNITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_MAIL_UPDATE_INTERVAL](#EMS-AB-MONITORING-MAIL-UPDATE-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_MAIL_UPDATE_UNITS](#EMS-AB-MONITORING-MAIL-UPDATE-UNITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_NORMAL_POLL_INTERVAL](#EMS-AB-MONITORING-NORMAL-POLL-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_NORMAL_POLL_UNITS](#EMS-AB-MONITORING-NORMAL-POLL-UNITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_RECIPIENTS](#EMS-AB-MONITORING-RECIPIENTS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_RECIPIENTS_NDR](#EMS-AB-MONITORING-RECIPIENTS-NDR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_RECIPIENTS_NDR_O](#EMS-AB-MONITORING-RECIPIENTS-NDR-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_RECIPIENTS_O](#EMS-AB-MONITORING-RECIPIENTS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_RPC_UPDATE_INTERVAL](#EMS-AB-MONITORING-RPC-UPDATE-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_RPC_UPDATE_UNITS](#EMS-AB-MONITORING-RPC-UPDATE-UNITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_WARNING_DELAY](#EMS-AB-MONITORING-WARNING-DELAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITORING_WARNING_UNITS](#EMS-AB-MONITORING-WARNING-UNITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITOR_CLOCK](#EMS-AB-MONITOR-CLOCK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITOR_SERVERS](#EMS-AB-MONITOR-SERVERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MONITOR_SERVICES](#EMS-AB-MONITOR-SERVICES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MTA_LOCAL_CRED](#EMS-AB-MTA-LOCAL-CRED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_MTA_LOCAL_DESIG](#EMS-AB-MTA-LOCAL-DESIG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NEWSFEED_TYPE](#EMS-AB-NEWSFEED-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NEWSGROUP](#EMS-AB-NEWSGROUP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NEWSGROUP_LIST](#EMS-AB-NEWSGROUP-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NNTP_CHARACTER_SET](#EMS-AB-NNTP-CHARACTER-SET) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NNTP_CONTENT_FORMAT](#EMS-AB-NNTP-CONTENT-FORMAT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NNTP_DISTRIBUTIONS](#EMS-AB-NNTP-DISTRIBUTIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NNTP_DISTRIBUTIONS_FLAG](#EMS-AB-NNTP-DISTRIBUTIONS-FLAG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NNTP_NEWSFEEDS](#EMS-AB-NNTP-NEWSFEEDS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NNTP_NEWSFEEDS_O](#EMS-AB-NNTP-NEWSFEEDS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NT_MACHINE_NAME](#EMS-AB-NT-MACHINE-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NT_SECURITY_DESCRIPTOR](#EMS-AB-NT-SECURITY-DESCRIPTOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NUM_OF_OPEN_RETRIES](#EMS-AB-NUM-OF-OPEN-RETRIES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_NUM_OF_TRANSFER_RETRIES](#EMS-AB-NUM-OF-TRANSFER-RETRIES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_N_ADDRESS](#EMS-AB-N-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_N_ADDRESS_TYPE](#EMS-AB-N-ADDRESS-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OBJECT_CLASS_CATEGORY](#EMS-AB-OBJECT-CLASS-CATEGORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OBJECT_OID](#EMS-AB-OBJECT-OID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OBJECT_VERSION](#EMS-AB-OBJECT-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OBJ_VIEW_CONTAINERS](#EMS-AB-OBJ-VIEW-CONTAINERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OBJ_VIEW_CONTAINERS_O](#EMS-AB-OBJ-VIEW-CONTAINERS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OFF_LINE_AB_CONTAINERS](#EMS-AB-OFF-LINE-AB-CONTAINERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OFF_LINE_AB_CONTAINERS_O](#EMS-AB-OFF-LINE-AB-CONTAINERS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OFF_LINE_AB_SCHEDULE](#EMS-AB-OFF-LINE-AB-SCHEDULE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OFF_LINE_AB_SERVER](#EMS-AB-OFF-LINE-AB-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OFF_LINE_AB_SERVER_O](#EMS-AB-OFF-LINE-AB-SERVER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OFF_LINE_AB_STYLE](#EMS-AB-OFF-LINE-AB-STYLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OID_TYPE](#EMS-AB-OID-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OM_OBJECT_CLASS](#EMS-AB-OM-OBJECT-CLASS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OM_SYNTAX](#EMS-AB-OM-SYNTAX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OOF_REPLY_TO_ORIGINATOR](#EMS-AB-OOF-REPLY-TO-ORIGINATOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OPEN_RETRY_INTERVAL](#EMS-AB-OPEN-RETRY-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ORGANIZATIONAL_UNIT_NAME](#EMS-AB-ORGANIZATIONAL-UNIT-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ORGANIZATION_NAME](#EMS-AB-ORGANIZATION-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ORIGINAL_DISPLAY_TABLE](#EMS-AB-ORIGINAL-DISPLAY-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ORIGINAL_DISPLAY_TABLE_MSDOS](#EMS-AB-ORIGINAL-DISPLAY-TABLE-MSDOS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OTHER_RECIPS](#EMS-AB-OTHER-RECIPS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OUTBOUND_HOST](#EMS-AB-OUTBOUND-HOST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OUTBOUND_HOST_TYPE](#EMS-AB-OUTBOUND-HOST-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OUTBOUND_NEWSFEED](#EMS-AB-OUTBOUND-NEWSFEED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OUTBOUND_SITES](#EMS-AB-OUTBOUND-SITES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OUTBOUND_SITES_O](#EMS-AB-OUTBOUND-SITES-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OUTGOING_MSG_SIZE_LIMIT](#EMS-AB-OUTGOING-MSG-SIZE-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OVERRIDE_NNTP_CONTENT_FORMAT](#EMS-AB-OVERRIDE-NNTP-CONTENT-FORMAT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_OWA_SERVER](#EMS-AB-OWA-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PERIOD_REPL_STAGGER](#EMS-AB-PERIOD-REPL-STAGGER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PERIOD_REP_SYNC_TIMES](#EMS-AB-PERIOD-REP-SYNC-TIMES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PERSONAL_TITLE](#EMS-AB-PERSONAL-TITLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PER_MSG_DIALOG_DISPLAY_TABLE](#EMS-AB-PER-MSG-DIALOG-DISPLAY-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PER_RECIP_DIALOG_DISPLAY_TABLE](#EMS-AB-PER-RECIP-DIALOG-DISPLAY-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PF_CONTACTS](#EMS-AB-PF-CONTACTS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PF_CONTACTS_O](#EMS-AB-PF-CONTACTS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_POP_CHARACTER_SET](#EMS-AB-POP-CHARACTER-SET) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_POP_CONTENT_FORMAT](#EMS-AB-POP-CONTENT-FORMAT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PORT_NUMBER](#EMS-AB-PORT-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_POSTAL_ADDRESS](#EMS-AB-POSTAL-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PREFERRED_DELIVERY_METHOD](#EMS-AB-PREFERRED-DELIVERY-METHOD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PRESERVE_INTERNET_CONTENT](#EMS-AB-PRESERVE-INTERNET-CONTENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PRMD](#EMS-AB-PRMD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PROMO_EXPIRATION](#EMS-AB-PROMO-EXPIRATION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PROTOCOL_SETTINGS](#EMS-AB-PROTOCOL-SETTINGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PROXY_GENERATION_ENABLED](#EMS-AB-PROXY-GENERATION-ENABLED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PROXY_GENERATOR_DLL](#EMS-AB-PROXY-GENERATOR-DLL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PUBLIC_DELEGATES_BL](#EMS-AB-PUBLIC-DELEGATES-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_PUBLIC_DELEGATES_BL_O](#EMS-AB-PUBLIC-DELEGATES-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_P_SELECTOR](#EMS-AB-P-SELECTOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_P_SELECTOR_INBOUND](#EMS-AB-P-SELECTOR-INBOUND) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_QUOTA_NOTIFICATION_SCHEDULE](#EMS-AB-QUOTA-NOTIFICATION-SCHEDULE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_QUOTA_NOTIFICATION_STYLE](#EMS-AB-QUOTA-NOTIFICATION-STYLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RANGE_LOWER](#EMS-AB-RANGE-LOWER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RANGE_UPPER](#EMS-AB-RANGE-UPPER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RAS_ACCOUNT](#EMS-AB-RAS-ACCOUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RAS_CALLBACK_NUMBER](#EMS-AB-RAS-CALLBACK-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RAS_PASSWORD](#EMS-AB-RAS-PASSWORD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RAS_PHONEBOOK_ENTRY_NAME](#EMS-AB-RAS-PHONEBOOK-ENTRY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RAS_PHONE_NUMBER](#EMS-AB-RAS-PHONE-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RAS_REMOTE_SRVR_NAME](#EMS-AB-RAS-REMOTE-SRVR-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REFERRAL_LIST](#EMS-AB-REFERRAL-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REGISTERED_ADDRESS](#EMS-AB-REGISTERED-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REMOTE_BRIDGE_HEAD](#EMS-AB-REMOTE-BRIDGE-HEAD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REMOTE_BRIDGE_HEAD_ADDRESS](#EMS-AB-REMOTE-BRIDGE-HEAD-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REMOTE_OUT_BH_SERVER](#EMS-AB-REMOTE-OUT-BH-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REMOTE_OUT_BH_SERVER_O](#EMS-AB-REMOTE-OUT-BH-SERVER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REMOTE_SITE](#EMS-AB-REMOTE-SITE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REMOTE_SITE_O](#EMS-AB-REMOTE-SITE-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REPLICATED_OBJECT_VERSION](#EMS-AB-REPLICATED-OBJECT-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REPLICATION_MAIL_MSG_SIZE](#EMS-AB-REPLICATION-MAIL-MSG-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REPLICATION_SENSITIVITY](#EMS-AB-REPLICATION-SENSITIVITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REPLICATION_STAGGER](#EMS-AB-REPLICATION-STAGGER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REPORT_TO_ORIGINATOR](#EMS-AB-REPORT-TO-ORIGINATOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REPORT_TO_OWNER](#EMS-AB-REPORT-TO-OWNER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REQUIRE_SSL](#EMS-AB-REQUIRE-SSL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_REQ_SEQ](#EMS-AB-REQ-SEQ) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RESPONSIBLE_LOCAL_DXA](#EMS-AB-RESPONSIBLE-LOCAL-DXA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RESPONSIBLE_LOCAL_DXA_O](#EMS-AB-RESPONSIBLE-LOCAL-DXA-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RETURN_EXACT_MSG_SIZE](#EMS-AB-RETURN-EXACT-MSG-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RID_SERVER](#EMS-AB-RID-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RID_SERVER_O](#EMS-AB-RID-SERVER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ROLE_OCCUPANT](#EMS-AB-ROLE-OCCUPANT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ROLE_OCCUPANT_O](#EMS-AB-ROLE-OCCUPANT-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ROOT_NEWSGROUPS_FOLDER_ID](#EMS-AB-ROOT-NEWSGROUPS-FOLDER-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_ROUTING_LIST](#EMS-AB-ROUTING-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RTS_CHECKPOINT_SIZE](#EMS-AB-RTS-CHECKPOINT-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RTS_RECOVERY_TIMEOUT](#EMS-AB-RTS-RECOVERY-TIMEOUT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RTS_WINDOW_SIZE](#EMS-AB-RTS-WINDOW-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RUNS_ON](#EMS-AB-RUNS-ON) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_RUNS_ON_O](#EMS-AB-RUNS-ON-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SCHEMA_FLAGS](#EMS-AB-SCHEMA-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SCHEMA_VERSION](#EMS-AB-SCHEMA-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SEARCH_FLAGS](#EMS-AB-SEARCH-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SEARCH_GUIDE](#EMS-AB-SEARCH-GUIDE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SECURITY_POLICY](#EMS-AB-SECURITY-POLICY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SECURITY_PROTOCOL](#EMS-AB-SECURITY-PROTOCOL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SEE_ALSO](#EMS-AB-SEE-ALSO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SEE_ALSO_O](#EMS-AB-SEE-ALSO-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SEND_EMAIL_MESSAGE](#EMS-AB-SEND-EMAIL-MESSAGE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SEND_TNEF](#EMS-AB-SEND-TNEF) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERIAL_NUMBER](#EMS-AB-SERIAL-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERVER](#EMS-AB-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERVICE_ACTION_FIRST](#EMS-AB-SERVICE-ACTION-FIRST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERVICE_ACTION_OTHER](#EMS-AB-SERVICE-ACTION-OTHER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERVICE_ACTION_SECOND](#EMS-AB-SERVICE-ACTION-SECOND) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERVICE_RESTART_DELAY](#EMS-AB-SERVICE-RESTART-DELAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SERVICE_RESTART_MESSAGE](#EMS-AB-SERVICE-RESTART-MESSAGE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SESSION_DISCONNECT_TIMER](#EMS-AB-SESSION-DISCONNECT-TIMER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SITE_AFFINITY](#EMS-AB-SITE-AFFINITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SITE_FOLDER_GUID](#EMS-AB-SITE-FOLDER-GUID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SITE_FOLDER_SERVER](#EMS-AB-SITE-FOLDER-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SITE_FOLDER_SERVER_O](#EMS-AB-SITE-FOLDER-SERVER-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SITE_PROXY_SPACE](#EMS-AB-SITE-PROXY-SPACE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SMIME_ALG_LIST_NA](#EMS-AB-SMIME-ALG-LIST-NA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SMIME_ALG_LIST_OTHER](#EMS-AB-SMIME-ALG-LIST-OTHER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SMIME_ALG_SELECTED_NA](#EMS-AB-SMIME-ALG-SELECTED-NA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SMIME_ALG_SELECTED_OTHER](#EMS-AB-SMIME-ALG-SELECTED-OTHER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SPACE_LAST_COMPUTED](#EMS-AB-SPACE-LAST-COMPUTED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_STREET_ADDRESS](#EMS-AB-STREET-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUBMISSION_CONT_LENGTH](#EMS-AB-SUBMISSION-CONT-LENGTH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUB_REFS](#EMS-AB-SUB-REFS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUB_REFS_O](#EMS-AB-SUB-REFS-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUB_SITE](#EMS-AB-SUB-SITE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORTED_ALGORITHMS](#EMS-AB-SUPPORTED-ALGORITHMS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORTED_APPLICATION_CONTEXT](#EMS-AB-SUPPORTED-APPLICATION-CONTEXT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORTING_STACK](#EMS-AB-SUPPORTING-STACK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORTING_STACK_BL](#EMS-AB-SUPPORTING-STACK-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORTING_STACK_BL_O](#EMS-AB-SUPPORTING-STACK-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORTING_STACK_O](#EMS-AB-SUPPORTING-STACK-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_SUPPORT_SMIME_SIGNATURES](#EMS-AB-SUPPORT-SMIME-SIGNATURES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_S_SELECTOR](#EMS-AB-S-SELECTOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_S_SELECTOR_INBOUND](#EMS-AB-S-SELECTOR-INBOUND) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TARGET_MTAS](#EMS-AB-TARGET-MTAS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TELEPHONE_NUMBER](#EMS-AB-TELEPHONE-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TELEPHONE_PERSONAL_PAGER](#EMS-AB-TELEPHONE-PERSONAL-PAGER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TELETEX_TERMINAL_IDENTIFIER](#EMS-AB-TELETEX-TERMINAL-IDENTIFIER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TEMP_ASSOC_THRESHOLD](#EMS-AB-TEMP-ASSOC-THRESHOLD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TOMBSTONE_LIFETIME](#EMS-AB-TOMBSTONE-LIFETIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRACKING_LOG_PATH_NAME](#EMS-AB-TRACKING-LOG-PATH-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANSFER_RETRY_INTERVAL](#EMS-AB-TRANSFER-RETRY-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANSFER_TIMEOUT_NON_URGENT](#EMS-AB-TRANSFER-TIMEOUT-NON-URGENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANSFER_TIMEOUT_NORMAL](#EMS-AB-TRANSFER-TIMEOUT-NORMAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANSFER_TIMEOUT_URGENT](#EMS-AB-TRANSFER-TIMEOUT-URGENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANSLATION_TABLE_USED](#EMS-AB-TRANSLATION-TABLE-USED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANSPORT_EXPEDITED_DATA](#EMS-AB-TRANSPORT-EXPEDITED-DATA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANS_RETRY_MINS](#EMS-AB-TRANS-RETRY-MINS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRANS_TIMEOUT_MINS](#EMS-AB-TRANS-TIMEOUT-MINS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TRUST_LEVEL](#EMS-AB-TRUST-LEVEL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TURN_REQUEST_THRESHOLD](#EMS-AB-TURN-REQUEST-THRESHOLD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TWO_WAY_ALTERNATE_FACILITY](#EMS-AB-TWO-WAY-ALTERNATE-FACILITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_TYPE](#EMS-AB-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_T_SELECTOR](#EMS-AB-T-SELECTOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_T_SELECTOR_INBOUND](#EMS-AB-T-SELECTOR-INBOUND) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_UNAUTH_ORIG_BL](#EMS-AB-UNAUTH-ORIG-BL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_UNAUTH_ORIG_BL_O](#EMS-AB-UNAUTH-ORIG-BL-O) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USENET_SITE_NAME](#EMS-AB-USENET-SITE-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USER_PASSWORD](#EMS-AB-USER-PASSWORD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USE_SERVER_VALUES](#EMS-AB-USE-SERVER-VALUES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USE_SITE_VALUES](#EMS-AB-USE-SITE-VALUES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USN_CHANGED](#EMS-AB-USN-CHANGED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USN_CREATED](#EMS-AB-USN-CREATED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USN_DSA_LAST_OBJ_REMOVED](#EMS-AB-USN-DSA-LAST-OBJ-REMOVED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USN_INTERSITE](#EMS-AB-USN-INTERSITE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USN_LAST_OBJ_REM](#EMS-AB-USN-LAST-OBJ-REM) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_USN_SOURCE](#EMS-AB-USN-SOURCE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VIEW_CONTAINER_1](#EMS-AB-VIEW-CONTAINER-1) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VIEW_CONTAINER_2](#EMS-AB-VIEW-CONTAINER-2) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VIEW_CONTAINER_3](#EMS-AB-VIEW-CONTAINER-3) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VIEW_DEFINITION](#EMS-AB-VIEW-DEFINITION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VIEW_FLAGS](#EMS-AB-VIEW-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VIEW_SITE](#EMS-AB-VIEW-SITE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_FLAGS](#EMS-AB-VOICE-MAIL-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_GREETINGS](#EMS-AB-VOICE-MAIL-GREETINGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_PASSWORD](#EMS-AB-VOICE-MAIL-PASSWORD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_RECORDED_NAME](#EMS-AB-VOICE-MAIL-RECORDED-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_RECORDING_LENGTH](#EMS-AB-VOICE-MAIL-RECORDING-LENGTH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_SPEED](#EMS-AB-VOICE-MAIL-SPEED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_SYSTEM_GUID](#EMS-AB-VOICE-MAIL-SYSTEM-GUID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_USER_ID](#EMS-AB-VOICE-MAIL-USER-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_VOICE_MAIL_VOLUME](#EMS-AB-VOICE-MAIL-VOLUME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_WWW_HOME_PAGE](#EMS-AB-WWW-HOME-PAGE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_XMIT_TIMEOUT_NON_URGENT](#EMS-AB-XMIT-TIMEOUT-NON-URGENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_XMIT_TIMEOUT_NORMAL](#EMS-AB-XMIT-TIMEOUT-NORMAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_XMIT_TIMEOUT_URGENT](#EMS-AB-XMIT-TIMEOUT-URGENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_121_ADDRESS](#EMS-AB-X-121-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_CALL_USER_DATA_INCOMING](#EMS-AB-X-25-CALL-USER-DATA-INCOMING) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_CALL_USER_DATA_OUTGOING](#EMS-AB-X-25-CALL-USER-DATA-OUTGOING) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_FACILITIES_DATA_INCOMING](#EMS-AB-X-25-FACILITIES-DATA-INCOMING) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_FACILITIES_DATA_OUTGOING](#EMS-AB-X-25-FACILITIES-DATA-OUTGOING) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_LEASED_LINE_PORT](#EMS-AB-X-25-LEASED-LINE-PORT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_LEASED_OR_SWITCHED](#EMS-AB-X-25-LEASED-OR-SWITCHED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_25_REMOTE_MTA_PHONE](#EMS-AB-X-25-REMOTE-MTA-PHONE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_400_ATTACHMENT_TYPE](#EMS-AB-X-400-ATTACHMENT-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_400_SELECTOR_SYNTAX](#EMS-AB-X-400-SELECTOR-SYNTAX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_500_ACCESS_CONTROL_LIST](#EMS-AB-X-500-ACCESS-CONTROL-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_500_NC](#EMS-AB-X-500-NC) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EMS_AB_X_500_RDN](#EMS-AB-X-500-RDN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [END_DATE](#END-DATE) | 包含 PidLidAppointmentEndWhole 属性的值（第 2.14 节）。 |
| [END_RECURRENCE_DATE](#END-RECURRENCE-DATE) | 标识重复范围的结束日期。 |
| [END_RECURRENCE_TIME](#END-RECURRENCE-TIME) | 标识重复范围的结束时间。 |
| [ENTRY_ID](#ENTRY-ID) | 包含用于识别多种不同类型消息对象的信息。 |
| [EVENTS_ROOT_FOLDER_ENTRYID](#EVENTS-ROOT-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EXCEPTION_END_TIME](#EXCEPTION-END-TIME) | 包含异常创建时计算机本地时区的异常结束日期和时间。 |
| [EXCEPTION_REPLACE_TIME](#EXCEPTION-REPLACE-TIME) | 指定在 UTC 中的日期和时间，位于重复模式中将被异常替代的点。 |
| [EXCEPTION_START_TIME](#EXCEPTION-START-TIME) | 包含异常创建时计算机本地时区的异常开始日期和时间。 |
| [EXCESS_STORAGE_USED](#EXCESS-STORAGE-USED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EXCHANGE_INTENDED_BUSY_STATUS](#EXCHANGE-INTENDED-BUSY-STATUS) | 指定会议请求中会议的预期空闲/忙碌状态。 |
| [EXCHANGE_JUNK_EMAIL_MOVE_STAMP](#EXCHANGE-JUNK-EMAIL-MOVE-STAMP) | 指示该消息不应被垃圾邮件过滤器处理。 |
| [EXCHANGE_MODIFY_EXCEPTION_STRUCTURE](#EXCHANGE-MODIFY-EXCEPTION-STRUCTURE) | 指定用于修改重复异常的结构。 |
| [EXCHANGE_NO_MODIFY_EXCEPTIONS](#EXCHANGE-NO-MODIFY-EXCEPTIONS) | 指示是否可以修改对重复约会的异常。 |
| [EXCHANGE_NT_SECURITY_DESCRIPTOR](#EXCHANGE-NT-SECURITY-DESCRIPTOR) | 包含该项目的计算安全描述符。 |
| [EXCHANGE_PATTERN_END](#EXCHANGE-PATTERN-END) | 标识重复约会实例结束的最晚时间。 |
| [EXCHANGE_PATTERN_START](#EXCHANGE-PATTERN-START) | 标识重复约会实例开始的最早时间。 |
| [EXCHANGE_REMINDER_INTERVAL](#EXCHANGE-REMINDER-INTERVAL) | 标识提醒之间的时间（以秒为单位）。 |
| [EXCH_DATABASE_SCHEMA](#EXCH-DATABASE-SCHEMA) | 指定一个 URL 数组，用于标识同一消息存储中包含模式定义项的其他文件夹。 |
| [EXCH_DATA_EXPECTED_CONTENT_CLASS](#EXCH-DATA-EXPECTED-CONTENT-CLASS) | 指定一个名称数组，指示文件夹中项目的预期内容类。 |
| [EXCH_DATA_SCHEMA_COLLECTION_REFERENCE](#EXCH-DATA-SCHEMA-COLLECTION-REFERENCE) | 指定一个名称数组，指示文件夹中项目的预期内容类。 |
| [EXPIRY_NUMBER](#EXPIRY-NUMBER) | 包含一个整数值，该值与 PidTagExpiryUnits 属性（第 2.681 节）一起用于定义过期发送时间。 |
| [EXPIRY_TIME](#EXPIRY-TIME) | 包含 UTC 时间，客户端在此时间之后希望在消息迟到时接收过期事件。 |
| [EXPIRY_UNITS](#EXPIRY-UNITS) | 包含时间单位，该单位用于乘以 PidTagExpiryNumber 属性（第 2.679 节）的值。 |
| [EXPLICIT_CONVERSION](#EXPLICIT-CONVERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EXTENDED_ACL_DATA](#EXTENDED-ACL-DATA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EXTENDED_FOLDER_FLAGS](#EXTENDED-FOLDER-FLAGS) | 包含文件夹的编码子属性。 |
| [EXTENDED_RULE_MESSAGE_ACTIONS](#EXTENDED-RULE-MESSAGE-ACTIONS) | 包含有关规则中使用的已命名属性的操作信息。 |
| [EXTENDED_RULE_MESSAGE_CONDITION](#EXTENDED-RULE-MESSAGE-CONDITION) | 包含有关规则中使用的已命名属性的条件信息。 |
| [EXTENDED_RULE_SIZE_LIMIT](#EXTENDED-RULE-SIZE-LIMIT) | 包含用户允许为单个扩展规则累计的最大大小（以字节为单位）。 |
| [EXTRACTED_ADDRESSES](#EXTRACTED-ADDRESSES) | 包含一个仅有 AddressSet 元素的 XML 文档。 |
| [EXTRACTED_CONTACTS](#EXTRACTED-CONTACTS) | 包含一个仅有 ContactSet 元素的 XML 文档。 |
| [EXTRACTED_EMAILS](#EXTRACTED-EMAILS) | 包含一个仅有 EmailSet 元素的 XML 文档。 |
| [EXTRACTED_MEETINGS](#EXTRACTED-MEETINGS) | 包含一个仅有 MeetingSet 元素的 XML 文档。 |
| [EXTRACTED_PHONES](#EXTRACTED-PHONES) | 包含一个仅有 PhoneSet 元素的 XML 文档。 |
| [EXTRACTED_TASKS](#EXTRACTED-TASKS) | 包含一个仅有 TaskSet 元素的 XML 文档。 |
| [EXTRACTED_URLS](#EXTRACTED-URLS) | 包含一个仅有 UrlSet 元素的 XML 文档。 |
| [EX_CURRENT_VERSION](#EX-CURRENT-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [EX_SECURITY](#EX-SECURITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FAST_TRANSFER](#FAST-TRANSFER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FAVORITES_DEFAULT_NAME](#FAVORITES-DEFAULT-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FAX_1_ADDRESS_TYPE](#FAX-1-ADDRESS-TYPE) | 包含字符串值 \"FAX\"。 |
| [FAX_1_EMAIL_ADDRESS](#FAX-1-EMAIL-ADDRESS) | 包含用户可读的显示名称，后跟 \"@\" 字符，再后跟传真号码。 |
| [FAX_1_ORIGINAL_DISPLAY_NAME](#FAX-1-ORIGINAL-DISPLAY-NAME) | 包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。 |
| [FAX_1_ORIGINAL_ENTRY_ID](#FAX-1-ORIGINAL-ENTRY-ID) | 指定一个一次性 EntryID，对应此传真地址。 |
| [FAX_2_ADDRESS_TYPE](#FAX-2-ADDRESS-TYPE) | 包含字符串值 \"FAX\"。 |
| [FAX_2_EMAIL_ADDRESS](#FAX-2-EMAIL-ADDRESS) | 包含用户可读的显示名称，后跟 \"@\" 字符，再后跟传真号码。 |
| [FAX_2_ORIGINAL_DISPLAY_NAME](#FAX-2-ORIGINAL-DISPLAY-NAME) | 包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。 |
| [FAX_2_ORIGINAL_ENTRY_ID](#FAX-2-ORIGINAL-ENTRY-ID) | 指定一个一次性 EntryID，对应此传真地址。 |
| [FAX_3_ADDRESS_TYPE](#FAX-3-ADDRESS-TYPE) | 包含字符串值 \"FAX\"。 |
| [FAX_3_EMAIL_ADDRESS](#FAX-3-EMAIL-ADDRESS) | 包含用户可读的显示名称，后跟 \"@\" 字符，再后跟传真号码。 |
| [FAX_3_ORIGINAL_DISPLAY_NAME](#FAX-3-ORIGINAL-DISPLAY-NAME) | 包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。 |
| [FAX_3_ORIGINAL_ENTRY_ID](#FAX-3-ORIGINAL-ENTRY-ID) | 指定一个一次性 EntryID，对应此传真地址。 |
| [FAX_NUMBER_OF_PAGES](#FAX-NUMBER-OF-PAGES) | 包含 Fax 对象的页数。 |
| [FILE_UNDER](#FILE-UNDER) | 指定在显示联系人列表时用于归档联系人的名称。 |
| [FILE_UNDER_ID](#FILE-UNDER-ID) | 指定在其他联系人名称属性更改时如何生成和重新计算 PidLidFileUnder 属性（第 2.132 节）的值。 |
| [FILE_UNDER_LIST](#FILE-UNDER-LIST) | 指定 PidLidFileUnderId 属性的可能取值列表（第 2.133 节）。 |
| [FILTERING_HOOKS](#FILTERING-HOOKS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FINDER_ENTRYID](#FINDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FLAG_COMPLETE_TIME](#FLAG-COMPLETE-TIME) | 指定以 UTC 为单位的日期和时间，即 Message 对象被标记为完成的时间。 |
| [FLAG_REQUEST](#FLAG-REQUEST) | 包含用户可指定的文本，用于与标记关联。 |
| [FLAG_STATUS](#FLAG-STATUS) | 指定 Message 对象的标记状态。 |
| [FLAG_STRING](#FLAG-STRING) | 包含一个索引，用于标识预定义文本字符串集合中与标记关联的其中一个。 |
| [FLAT_URL_NAME](#FLAT-URL-NAME) | 包含跨消息存储的项的唯一标识符。 |
| [FOLDER_ASSOCIATED_CONTENTS](#FOLDER-ASSOCIATED-CONTENTS) | 标识当前文件夹中的所有 FAI 消息。 |
| [FOLDER_CHILD_COUNT](#FOLDER-CHILD-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FOLDER_DESIGN_FLAGS](#FOLDER-DESIGN-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FOLDER_FLAGS](#FOLDER-FLAGS) | 包含用于指定文件夹类型或状态的计算值。 |
| [FOLDER_ID](#FOLDER-ID) | 包含文件夹的文件夹 ID（FID）（[MS-OXCDATA] 第 2.2.1.1 节）。 |
| [FOLDER_PATHNAME](#FOLDER-PATHNAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FOLDER_TYPE](#FOLDER-TYPE) | 指定文件夹的类型，包括根文件夹、通用文件夹和搜索文件夹。 |
| [FOLLOWUP_ICON](#FOLLOWUP-ICON) | 指定 Message 对象的标记颜色。 |
| [FOREIGN_ID](#FOREIGN-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FOREIGN_REPORT_ID](#FOREIGN-REPORT-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FOREIGN_SUBJECT_ID](#FOREIGN-SUBJECT-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_CATEGORY](#FORM-CATEGORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_CATEGORY_SUB](#FORM-CATEGORY-SUB) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_CLSID](#FORM-CLSID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_CONTACT_NAME](#FORM-CONTACT-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_DESIGNER_GUID](#FORM-DESIGNER-GUID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_DESIGNER_NAME](#FORM-DESIGNER-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_HIDDEN](#FORM-HIDDEN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_HOST_MAP](#FORM-HOST-MAP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_MESSAGE_BEHAVIOR](#FORM-MESSAGE-BEHAVIOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORM_VERSION](#FORM-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FORWARD_INSTANCE](#FORWARD-INSTANCE) | 指示 Meeting Request 对象是否表示组织者发送的循环邀请的例外。 |
| [FORWARD_NOTIFICATION_RECIPIENTS](#FORWARD-NOTIFICATION-RECIPIENTS) | 包含一系列 RecipientRow 结构（如 [MS-OXCDATA] 第 2.8.3 节所述），指示会议转发的收件人。 |
| [FREE_BUSY_COUNT_MONTHS](#FREE-BUSY-COUNT-MONTHS) | 包含用于计算要发布到公共文件夹的空闲/忙碌数据范围的开始和结束日期的整数值。 |
| [FREE_BUSY_ENTRY_IDS](#FREE-BUSY-ENTRY-IDS) | 包含委派信息对象的 EntryIDs，即 “Freebusy Data” 的空闲/忙碌消息。 |
| [FREE_BUSY_FOR_LOCAL_SITE_ENTRYID](#FREE-BUSY-FOR-LOCAL-SITE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [FREE_BUSY_LOCATION](#FREE-BUSY-LOCATION) | 指定客户端可检索联系人空闲/忙碌状态信息的 URL 路径。 |
| [FREE_BUSY_MESSAGE_EMAIL_ADDRESS](#FREE-BUSY-MESSAGE-EMAIL-ADDRESS) | 指定此空闲/忙碌消息适用的用户或资源的电子邮件地址。 |
| [FREE_BUSY_PUBLISH_END](#FREE-BUSY-PUBLISH-END) | 指定以 UTC 为单位的发布范围结束时间。 |
| [FREE_BUSY_PUBLISH_START](#FREE-BUSY-PUBLISH-START) | 指定以 UTC 为单位的发布范围开始时间。 |
| [FREE_BUSY_RANGE_TIMESTAMP](#FREE-BUSY-RANGE-TIMESTAMP) | 指定数据发布的时间（UTC）。 |
| [FROM](#FROM) | 指定约会或会议组织者的 SMTP 邮件别名。 |
| [FTP_SITE](#FTP-SITE) | 包含邮件用户的文件传输协议（FTP）站点地址。 |
| [F_EXCEPTIONAL_ATTENDEES](#F-EXCEPTIONAL-ATTENDEES) | 指示该对象是具有一个或多个例外的循环日历对象，其结构如 [MS-OXCDATA] 第 2.8.3 节所述。 |
| [F_EXCEPTIONAL_BODY](#F-EXCEPTIONAL-BODY) | 指示例外嵌入消息对象的正文与循环日历对象不同。 |
| [F_INVITED](#F-INVITED) | 指示此 Meeting 对象所代表的会议是否已发送邀请。 |
| [F_OTHERS_APPOINTMENT](#F-OTHERS-APPOINTMENT) | 指示打开会议的 Calendar 文件夹是否为其他用户的日历。 |
| [GATEWAY_NEEDS_TO_REFRESH](#GATEWAY-NEEDS-TO-REFRESH) | 此属性已弃用，且不应使用。 |
| [GDATA_CONTACT_VERSION](#GDATA-CONTACT-VERSION) | 包含 GData 联系人版本 (ETag)。 |
| [GDATA_PHOTO_VERSION](#GDATA-PHOTO-VERSION) | 包含 GData 照片版本 (ETag)。 |
| [GENDER](#GENDER) | 包含表示邮件用户性别的值。 |
| [GENERATION](#GENERATION) | 包含在邮件用户全名之后的世代缩写。 |
| [GIVEN_NAME](#GIVEN-NAME) | 包含邮件用户的名。 |
| [GLOBAL_OBJECT_ID](#GLOBAL-OBJECT-ID) | 包含表示循环系列例外的对象的 ID。 |
| [GOVERNMENT_ID_NUMBER](#GOVERNMENT-ID-NUMBER) | 包含邮件用户的政府标识符。 |
| [GW_ADMIN_OPERATIONS](#GW-ADMIN-OPERATIONS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [GW_MTSIN_ENTRYID](#GW-MTSIN-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [GW_MTSOUT_ENTRYID](#GW-MTSOUT-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [HAS_ATTACHMENTS](#HAS-ATTACHMENTS) | 指示 Message 对象是否包含至少一个附件。 |
| [HAS_DEFERRED_ACTION_MESSAGES](#HAS-DEFERRED-ACTION-MESSAGES) | 指示 Message 对象是否关联了延迟操作消息。 |
| [HAS_MODERATOR_RULES](#HAS-MODERATOR-RULES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [HAS_NAMED_PROPERTIES](#HAS-NAMED-PROPERTIES) | 指示 Message 对象是否具有命名属性。 |
| [HAS_PICTURE](#HAS-PICTURE) | 指定附件是否包含图片。 |
| [HAS_RULES](#HAS-RULES) | 指示 Folder 对象是否具有规则。 |
| [HEADER_FOLDER_ENTRYID](#HEADER-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [HEADING_PAIRS](#HEADING-PAIRS) | 指定文档中哪组标题进行缩进。 |
| [HIDDEN_COUNT](#HIDDEN-COUNT) | 指定附加到 Document 对象的文件的隐藏值。 |
| [HIERARCHY_CHANGE_NUMBER](#HIERARCHY-CHANGE-NUMBER) | 包含一个数字，每次向此文件夹添加或删除子文件夹时该数字单调递增。 |
| [HIERARCHY_SERVER](#HIERARCHY-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [HIERARCHY_SYNCHRONIZER](#HIERARCHY-SYNCHRONIZER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [HIER_REV](#HIER-REV) | 指定以 UTC 为单位的时间，以触发缓存模式下的客户端同步文件夹层次结构。 |
| [HOBBIES](#HOBBIES) | 包含邮件用户爱好的名称。 |
| [HOME_2_TELEPHONE_NUMBER](#HOME-2-TELEPHONE-NUMBER) | 包含邮件用户家庭的次要电话号码。 |
| [HOME_2_TELEPHONE_NUMBERS](#HOME-2-TELEPHONE-NUMBERS) | 包含邮件用户家庭的次要电话号码。 |
| [HOME_ADDRESS](#HOME-ADDRESS) | 指定联系人的家庭完整地址。 |
| [HOME_ADDRESS_CITY](#HOME-ADDRESS-CITY) | 包含邮件用户家庭所在地区的名称，例如城镇或城市。 |
| [HOME_ADDRESS_COUNTRY](#HOME-ADDRESS-COUNTRY) | 包含邮件用户家庭所在国家/地区的名称。 |
| [HOME_ADDRESS_COUNTRY_CODE](#HOME-ADDRESS-COUNTRY-CODE) | 指定联系人的家庭地址的国家代码部分。 |
| [HOME_ADDRESS_POSTAL_CODE](#HOME-ADDRESS-POSTAL-CODE) | 包含邮件用户家庭邮政地址的邮政编码。 |
| [HOME_ADDRESS_POST_OFFICE_BOX](#HOME-ADDRESS-POST-OFFICE-BOX) | 包含邮件用户家庭邮政信箱的号码或标识符。 |
| [HOME_ADDRESS_STATE_OR_PROVINCE](#HOME-ADDRESS-STATE-OR-PROVINCE) | 包含邮件用户家庭所在州或省的名称。 |
| [HOME_ADDRESS_STREET](#HOME-ADDRESS-STREET) | 包含邮件用户家庭的街道地址。 |
| [HOME_FAX_NUMBER](#HOME-FAX-NUMBER) | 包含邮件用户家庭传真机的电话号码。 |
| [HOME_TELEPHONE_NUMBER](#HOME-TELEPHONE-NUMBER) | 包含邮件用户家庭的主要电话号码。 |
| [HTML](#HTML) | 指定联系人的商务网页 URL。 |
| [HTTPMAIL_CALENDAR](#HTTPMAIL-CALENDAR) | 指定特定用户的日历文件夹的 URL。 |
| [HTTPMAIL_HTML_DESCRIPTION](#HTTPMAIL-HTML-DESCRIPTION) | 指定消息的 HTML 内容。 |
| [HTTPMAIL_SEND_MESSAGE](#HTTPMAIL-SEND-MESSAGE) | 指定用于提交外发邮件的电子邮件提交 URI。 |
| [ICON](#ICON) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ICON_INDEX](#ICON-INDEX) | 指定用户界面在显示一组 Message 对象时使用的图标。 |
| [IDENTITY_DISPLAY](#IDENTITY-DISPLAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IDENTITY_ENTRYID](#IDENTITY-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IDENTITY_SEARCH_KEY](#IDENTITY-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IMAP_INTERNAL_DATE](#IMAP-INTERNAL-DATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IMPLICIT_CONVERSION_PROHIBITED](#IMPLICIT-CONVERSION-PROHIBITED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IMPORTANCE](#IMPORTANCE) | 指示最终用户分配给 Message 对象的重要性级别。 |
| [INBOUND_I_CAL_STREAM](#INBOUND-I-CAL-STREAM) | 包含原始 MIME 消息的 iCalendar MIME 部分的内容。 |
| [INBOUND_NEWSFEED_DN](#INBOUND-NEWSFEED-DN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INCOMPLETE_COPY](#INCOMPLETE-COPY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INFO_PATH_FORM_NAME](#INFO-PATH-FORM-NAME) | 包含与此消息关联的表单名称。 |
| [INITIALS](#INITIALS) | 包含邮件用户全名各部分的首字母。 |
| [INITIAL_DETAILS_PANE](#INITIAL-DETAILS-PANE) | 指示显示模板的哪一页首先显示。 |
| [INSTANCE_KEY](#INSTANCE-KEY) | 包含 NSPI 服务器上的对象。 |
| [INSTANCE_NUM](#INSTANCE-NUM) | 包含表中单行实例的标识符。 |
| [INSTANT_MESSAGING_ADDRESS](#INSTANT-MESSAGING-ADDRESS) | 指定联系人的即时通讯地址。 |
| [INST_ID](#INST-ID) | 包含表中所有行实例的标识符。 |
| [INTENDED_BUSY_STATUS](#INTENDED-BUSY-STATUS) | 包含在已发送的 Meeting 对象上 PidLidBusyStatus 属性（第 2.47 节）的值。 |
| [INTERNET_ACCOUNT_NAME](#INTERNET-ACCOUNT-NAME) | 指定用户可见的发送电子邮件的电子邮件账户名称。 |
| [INTERNET_ACCOUNT_STAMP](#INTERNET-ACCOUNT-STAMP) | 指定发送电子邮件时使用的电子邮件账户 ID。 |
| [INTERNET_APPROVED](#INTERNET-APPROVED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_ARTICLE_NUMBER](#INTERNET-ARTICLE-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_CHARSET](#INTERNET-CHARSET) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_CODEPAGE](#INTERNET-CODEPAGE) | 指示用于 PidTagBody 属性（第 2.609 节）或 PidTagBodyHtml 属性（第 2.612 节）的代码页。 |
| [INTERNET_CONTROL](#INTERNET-CONTROL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_DISTRIBUTION](#INTERNET-DISTRIBUTION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_FOLLOWUP_TO](#INTERNET-FOLLOWUP-TO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_LINES](#INTERNET-LINES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_MAIL_OVERRIDE_FORMAT](#INTERNET-MAIL-OVERRIDE-FORMAT) | 指示附件的编码方式和 HTML 包含方式。 |
| [INTERNET_MESSAGE_ID](#INTERNET-MESSAGE-ID) | 对应于 message-id 字段。 |
| [INTERNET_NEWSGROUPS](#INTERNET-NEWSGROUPS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_NEWSGROUP_NAME](#INTERNET-NEWSGROUP-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_NNTP_PATH](#INTERNET-NNTP-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_ORGANIZATION](#INTERNET-ORGANIZATION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_PRECEDENCE](#INTERNET-PRECEDENCE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [INTERNET_REFERENCES](#INTERNET-REFERENCES) | 包含一列指定此回复相关的消息 ID。 |
| [INTERNET_SUBJECT](#INTERNET-SUBJECT) | 指定消息的主题。 |
| [IN_CONFLICT](#IN-CONFLICT) | 指定附件是否代表备用副本。 |
| [IN_REPLY_TO_ID](#IN-REPLY-TO-ID) | 包含原始消息的 PidTagInternetMessageId 属性（第 2.739 节）的值。 |
| [IN_TRANSIT](#IN-TRANSIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_APPOINTMENT_ENTRY_ID](#IPM-APPOINTMENT-ENTRY-ID) | 包含日历文件夹的 EntryID。 |
| [IPM_CONTACT_ENTRY_ID](#IPM-CONTACT-ENTRY-ID) | 包含联系人文件夹的 EntryID。 |
| [IPM_DAF_ENTRYID](#IPM-DAF-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_DRAFTS_ENTRY_ID](#IPM-DRAFTS-ENTRY-ID) | 包含草稿文件夹的 EntryID。 |
| [IPM_FAVORITES_ENTRYID](#IPM-FAVORITES-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_ID](#IPM-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_JOURNAL_ENTRY_ID](#IPM-JOURNAL-ENTRY-ID) | 包含日志文件夹的 EntryID。 |
| [IPM_NOTE_ENTRY_ID](#IPM-NOTE-ENTRY-ID) | 包含笔记文件夹的 EntryID。 |
| [IPM_OUTBOX_ENTRYID](#IPM-OUTBOX-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_OUTBOX_SEARCH_KEY](#IPM-OUTBOX-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_PUBLIC_FOLDERS_ENTRYID](#IPM-PUBLIC-FOLDERS-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_RETURN_REQUESTED](#IPM-RETURN-REQUESTED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_SENTMAIL_ENTRYID](#IPM-SENTMAIL-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_SENTMAIL_SEARCH_KEY](#IPM-SENTMAIL-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_SUBTREE_ENTRYID](#IPM-SUBTREE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_SUBTREE_SEARCH_KEY](#IPM-SUBTREE-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_TASK_ENTRY_ID](#IPM-TASK-ENTRY-ID) | 包含任务文件夹的 EntryID。 |
| [IPM_WASTEBASKET_ENTRYID](#IPM-WASTEBASKET-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IPM_WASTEBASKET_SEARCH_KEY](#IPM-WASTEBASKET-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ISDN_NUMBER](#ISDN-NUMBER) | 包含邮件用户的集成服务数字网络 (ISDN) 电话号码。 |
| [IS_CONTACT_LINKED](#IS-CONTACT-LINKED) | 指定联系人是否链接到其他联系人。 |
| [IS_EXCEPTION](#IS-EXCEPTION) | 指示对象是否表示例外（包括孤立实例）。 |
| [IS_NEWSGROUP](#IS-NEWSGROUP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IS_NEWSGROUP_ANCHOR](#IS-NEWSGROUP-ANCHOR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [IS_RECURRING](#IS-RECURRING) | 指定对象是否与循环系列关联。 |
| [IS_SILENT](#IS-SILENT) | 指示用户是否未在会议响应对象的正文中包含任何文本。 |
| [I_CALENDAR_DAY_OF_WEEK_MASK](#I-CALENDAR-DAY-OF-WEEK-MASK) | 标识约会或会议的星期几。 |
| [I_CALENDAR_END_TIME](#I-CALENDAR-END-TIME) | 包含约会或会议结束的 UTC 日期和时间。 |
| [I_CALENDAR_RECURRENCE_DATE](#I-CALENDAR-RECURRENCE-DATE) | 标识循环约会的实例数组。 |
| [I_CALENDAR_RECURRENCE_RULE](#I-CALENDAR-RECURRENCE-RULE) | 指定定义循环约会的模式规则。 |
| [I_CALENDAR_REMINDER_NEXT_TIME](#I-CALENDAR-REMINDER-NEXT-TIME) | 包含下一次提醒激活的 UTC 日期和时间。 |
| [I_CALENDAR_START_TIME](#I-CALENDAR-START-TIME) | 包含约会或会议开始的 UTC 日期和时间。 |
| [JUNK_ADD_RECIPIENTS_TO_SAFE_SENDERS_LIST](#JUNK-ADD-RECIPIENTS-TO-SAFE-SENDERS-LIST) | 指示是否将电子邮件收件人添加到安全发件人列表。 |
| [JUNK_INCLUDE_CONTACTS](#JUNK-INCLUDE-CONTACTS) | 指示是否对联系人文件夹中联系人的电子邮件地址在垃圾邮件过滤器中进行特殊处理。 |
| [JUNK_PERMANENTLY_DELETE](#JUNK-PERMANENTLY-DELETE) | 指示是否可以永久删除被标识为垃圾邮件的消息。 |
| [JUNK_PHISHING_ENABLE_LINKS](#JUNK-PHISHING-ENABLE-LINKS) | 指示是否应忽略消息上的网络钓鱼标记。 |
| [JUNK_THRESHOLD](#JUNK-THRESHOLD) | 指示传入电子邮件被发送到垃圾邮件文件夹的积极程度。 |
| [KEYWORD](#KEYWORD) | 包含一个关键字，用于向邮件用户的系统管理员标识该邮件用户。 |
| [KEYWORDS](#KEYWORDS) | 包含消息对象的关键字或类别。 |
| [LANGUAGE](#LANGUAGE) | 包含一个值，指示消息用户撰写消息时使用的语言。 |
| [LANGUAGES](#LANGUAGES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [LAST_ACCESS_TIME](#LAST-ACCESS-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [LAST_AUTHOR](#LAST-AUTHOR) | 指定附加到文档对象的文件的最新作者。 |
| [LAST_FULL_BACKUP](#LAST-FULL-BACKUP) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [LAST_LOGOFF_TIME](#LAST-LOGOFF-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [LAST_LOGON_TIME](#LAST-LOGON-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [LAST_MODIFICATION_TIME](#LAST-MODIFICATION-TIME) | 包含对象上一次修改的时间（UTC）。 |
| [LAST_MODIFIER_ENTRY_ID](#LAST-MODIFIER-ENTRY-ID) | 指定最后修改消息内容的用户的通讯簿 EntryID。 |
| [LAST_MODIFIER_NAME](#LAST-MODIFIER-NAME) | 包含最后更改消息对象的邮件用户的名称。 |
| [LAST_PRINTED](#LAST-PRINTED) | 指定文件上一次打印的时间（UTC）。 |
| [LAST_SAVE_DATE_TIME](#LAST-SAVE-DATE-TIME) | 指定文件上一次保存的时间（UTC）。 |
| [LAST_VERB_EXECUTED](#LAST-VERB-EXECUTED) | 指定与之关联的消息项执行的最后一个动词。 |
| [LAST_VERB_EXECUTION_TIME](#LAST-VERB-EXECUTION-TIME) | 包含在 PidTagLastVerbExecuted 属性（第 2.758 节）中表示的操作发生的日期和时间（UTC）。 |
| [LATEST_DELIVERY_TIME](#LATEST-DELIVERY-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [LINE_COUNT](#LINE-COUNT) | 指定附加到文档对象的文件的行数。 |
| [LINKED_TASK_ITEMS](#LINKED-TASK-ITEMS) | 指示用户是否未在会议响应对象的正文中包含任何文本。 |
| [LINKS_DIRTY](#LINKS-DIRTY) | 指示文档中的链接是否是最新的。 |
| [LIST_HELP](#LIST-HELP) | 包含一个 URI，提供发送电子邮件的邮件列表的详细帮助信息。 |
| [LIST_SUBSCRIBE](#LIST-SUBSCRIBE) | 包含用于将收件人订阅到与消息\\ufffds 关联的邮件列表的 URI。 |
| [LIST_UNSUBSCRIBE](#LIST-UNSUBSCRIBE) | 包含用于将收件人从与消息\\ufffds 关联的邮件列表取消订阅的 URI。 |
| [LOCALE_ID](#LOCALE-ID) | 包含登录对象的 LocaleID。 |
| [LOCALITY](#LOCALITY) | 包含邮件用户所在地区的名称，例如城镇或城市。 |
| [LOCAL_COMMIT_TIME](#LOCAL-COMMIT-TIME) | 指定消息对象或文件夹对象上一次更改的时间（UTC）。 |
| [LOCAL_COMMIT_TIME_MAX](#LOCAL-COMMIT-TIME-MAX) | 包含文件夹容器内最近一次消息更改的时间，不包括子文件夹中更改的消息。 |
| [LOCATION](#LOCATION) | 指定事件的位置。 |
| [LOCATION_URL](#LOCATION-URL) | 区域：日历 标准名称：PidNameLocationUrl 替代名称：urn:schemas:calendar:locationurl, LocationUrl |
| [LOG_DOCUMENT_POSTED](#LOG-DOCUMENT-POSTED) | 指示文档是在日志记录期间通过电子邮件发送还是发布到服务器文件夹。 |
| [LOG_DOCUMENT_PRINTED](#LOG-DOCUMENT-PRINTED) | 指示在日志记录期间文档是否已打印。 |
| [LOG_DOCUMENT_ROUTED](#LOG-DOCUMENT-ROUTED) | 指示在日志记录期间文档是否已发送给路由收件人。 |
| [LOG_DOCUMENT_SAVED](#LOG-DOCUMENT-SAVED) | 指示在日志记录期间文档是否已保存。 |
| [LOG_DURATION](#LOG-DURATION) | 包含活动的持续时间（以分钟为单位）。 |
| [LOG_END](#LOG-END) | 包含活动结束的时间（UTC）。 |
| [LOG_FLAGS](#LOG-FLAGS) | 包含关于 Journal 对象的元数据。 |
| [LOG_START](#LOG-START) | 包含活动开始的时间（UTC）。 |
| [LOG_TYPE](#LOG-TYPE) | 简要描述正在记录的日志活动。 |
| [LOG_TYPE_DESC](#LOG-TYPE-DESC) | 包含对正在记录的日志活动的扩展描述。 |
| [LONGTERM_ENTRYID_FROM_TABLE](#LONGTERM-ENTRYID-FROM-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MAILBOX_OWNER_ENTRY_ID](#MAILBOX-OWNER-ENTRY-ID) | 包含邮箱所有者在全局地址列表 (GAL) 中的 EntryID。 |
| [MAILBOX_OWNER_NAME](#MAILBOX-OWNER-NAME) | 包含邮箱所有者的显示名称。 |
| [MAIL_PERMISSION](#MAIL-PERMISSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MANAGER](#MANAGER) | 指定附加到 Document 对象的文件的管理者。 |
| [MANAGER_NAME](#MANAGER-NAME) | 包含邮件用户管理者的姓名。 |
| [MAPPING_SIGNATURE](#MAPPING-SIGNATURE) | 一个 16 字节的常量，存在于所有地址簿对象中，但在离线地址簿对象中不存在。 |
| [MAXIMUM_SUBMIT_MESSAGE_SIZE](#MAXIMUM-SUBMIT-MESSAGE-SIZE) | 用户允许提交以传输给其他用户的消息的最大大小（以千字节为单位）。 |
| [MDB_PROVIDER](#MDB-PROVIDER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MEETING_TYPE](#MEETING-TYPE) | 指示会议请求对象或会议更新对象的类型。 |
| [MEETING_WORKSPACE_URL](#MEETING-WORKSPACE-URL) | 指定与 Calendar 对象关联的会议工作区的 URL。 |
| [MEMBER_ID](#MEMBER-ID) | 包含消息服务器为每个用户生成的唯一标识符。 |
| [MEMBER_NAME](#MEMBER-NAME) | 包含用户可读的用户名。 |
| [MEMBER_RIGHTS](#MEMBER-RIGHTS) | 包含指定用户的权限。 |
| [MESSAGE_ATTACHMENTS](#MESSAGE-ATTACHMENTS) | 标识当前消息的所有附件。 |
| [MESSAGE_CC_ME](#MESSAGE-CC-ME) | 区域：通用消息属性 规范名称：PidTagMessageCcMe 替代名称：PR\\_MESSAGE\\_CC\\_ME, ptagMessageCcMe |
| [MESSAGE_CLASS](#MESSAGE-CLASS) | 表示 Message 对象的特定类型。 |
| [MESSAGE_CODEPAGE](#MESSAGE-CODEPAGE) | 指定用于对该 Message 对象上的非 Unicode 字符串属性进行编码的代码页。 |
| [MESSAGE_DELIVERY_ID](#MESSAGE-DELIVERY-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MESSAGE_DELIVERY_TIME](#MESSAGE-DELIVERY-TIME) | 指定服务器接收消息的时间（UTC）。 |
| [MESSAGE_DOWNLOAD_TIME](#MESSAGE-DOWNLOAD-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MESSAGE_EDITOR_FORMAT](#MESSAGE-EDITOR-FORMAT) | 指定电子邮件编辑器可用于编辑消息正文的格式。 |
| [MESSAGE_FLAGS](#MESSAGE-FLAGS) | 指定 Message 对象的状态。 |
| [MESSAGE_HANDLING_SYSTEM_COMMON_NAME](#MESSAGE-HANDLING-SYSTEM-COMMON-NAME) | 包含用于消息标头的消息用户的通用名称。 |
| [MESSAGE_LOCALE_ID](#MESSAGE-LOCALE-ID) | 包含创建此消息的最终用户的 Windows 区域设置标识符 (Locale ID)。 |
| [MESSAGE_PROCESSED](#MESSAGE-PROCESSED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MESSAGE_RECIPIENTS](#MESSAGE-RECIPIENTS) | 标识当前消息的所有收件人。 |
| [MESSAGE_RECIPIENT_ME](#MESSAGE-RECIPIENT-ME) | 指示接收邮箱所有者是此电子邮件的主要收件人或抄送 (Cc) 收件人。 |
| [MESSAGE_SECURITY_LABEL](#MESSAGE-SECURITY-LABEL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MESSAGE_SITE_NAME](#MESSAGE-SITE-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MESSAGE_SIZE](#MESSAGE-SIZE) | 包含服务器上 Message 对象占用的大小（字节）。 |
| [MESSAGE_SIZE_EXTENDED](#MESSAGE-SIZE-EXTENDED) | 指定 PidTagMessageSize 属性的 64 位版本（第 2.787 节）。 |
| [MESSAGE_STATUS](#MESSAGE-STATUS) | 指定内容表中消息的状态。 |
| [MESSAGE_SUBMISSION_ID](#MESSAGE-SUBMISSION-ID) | 包含由消息传输代理分配的消息标识符。 |
| [MESSAGE_TOKEN](#MESSAGE-TOKEN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MESSAGE_TO_ME](#MESSAGE-TO-ME) | 指示接收邮箱所有者是此电子邮件的主要收件人之一。 |
| [MID](#MID) | 包含当前正在同步的消息的 MID 值。 |
| [MIDDLE_NAME](#MIDDLE-NAME) | 指定联系人的中间名（们）。 |
| [MILEAGE](#MILEAGE) | 包含与项关联的里程信息。 |
| [MIME_SKELETON](#MIME-SKELETON) | 包含顶层 MIME 消息头、所有 MIME 消息正文部分头以及附件。 |
| [MINI_ICON](#MINI-ICON) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MOBILE_TELEPHONE_NUMBER](#MOBILE-TELEPHONE-NUMBER) | 包含邮件用户的手机号码。 |
| [MODIFY_VERSION](#MODIFY-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MONTH_INTERVAL](#MONTH-INTERVAL) | 指示约会或会议的月间隔。 |
| [MONTH_OF_YEAR](#MONTH-OF-YEAR) | 指示约会或会议发生的月份。 |
| [MONTH_OF_YEAR_MASK](#MONTH-OF-YEAR-MASK) | 指示约会或会议发生的计算月份。 |
| [MOVE_TO_FOLDER_ENTRYID](#MOVE-TO-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MOVE_TO_STORE_ENTRYID](#MOVE-TO-STORE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MSG_BODY_ID](#MSG-BODY-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MTS_SUBJECT_ID](#MTS-SUBJECT-ID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [MULTIMEDIA_CLIP_COUNT](#MULTIMEDIA-CLIP-COUNT) | 指定附加到 Document 对象的文件中的多媒体剪辑数量。 |
| [NATIVE_BODY](#NATIVE-BODY) | 指示用于存储消息正文的最佳可用格式。 |
| [NET_SHOW_URL](#NET-SHOW-URL) | 指定用户加入会议时要启动的 URL。 |
| [NEWSFEED_INFO](#NEWSFEED-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NEWSGROUP_COMPONENT](#NEWSGROUP-COMPONENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NEWSGROUP_NAME](#NEWSGROUP-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NEWSGROUP_ROOT_FOLDER_ENTRYID](#NEWSGROUP-ROOT-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NEW_SUBS_GET_AUTO_ADD](#NEW-SUBS-GET-AUTO-ADD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NEXT_SEND_ACCT](#NEXT-SEND-ACCT) | 指定客户端当前尝试使用的发送电子邮件的服务器。 |
| [NICKNAME](#NICKNAME) | 包含邮件用户的昵称。 |
| [NNTP_ARTICLE_FOLDER_ENTRYID](#NNTP-ARTICLE-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NNTP_CONTROL_FOLDER_ENTRYID](#NNTP-CONTROL-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NNTP_XREF](#NNTP-XREF) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NON_DELIVERY_REPORT_DIAG_CODE](#NON-DELIVERY-REPORT-DIAG-CODE) | 包含交付状态通知的诊断代码，如 [RFC3464] 中所指定。 |
| [NON_DELIVERY_REPORT_REASON_CODE](#NON-DELIVERY-REPORT-REASON-CODE) | 包含指示交付失败原因的整数值。 |
| [NON_DELIVERY_REPORT_STATUS_CODE](#NON-DELIVERY-REPORT-STATUS-CODE) | 包含交付状态通知的 Status 字段值，如 [RFC3464] 中所指定。 |
| [NON_IPM_SUBTREE_ENTRYID](#NON-IPM-SUBTREE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NON_RECEIPT_NOTIFICATION_REQUESTED](#NON-RECEIPT-NOTIFICATION-REQUESTED) | 指定客户端是否发送未读回执。 |
| [NON_RECEIPT_REASON](#NON-RECEIPT-REASON) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NON_SENDABLE_BCC](#NON-SENDABLE-BCC) | 包含所有不可发送的与会者（也是资源）的列表。 |
| [NON_SENDABLE_CC](#NON-SENDABLE-CC) | 包含所有不可发送的与会者（也是可选与会者）的列表。 |
| [NON_SENDABLE_TO](#NON-SENDABLE-TO) | 包含所有不可发送的与会者（也是必需与会者）的列表。 |
| [NON_SEND_BCC_TRACK_STATUS](#NON-SEND-BCC-TRACK-STATUS) | 包含来自响应表的值。 |
| [NON_SEND_CC_TRACK_STATUS](#NON-SEND-CC-TRACK-STATUS) | 包含来自响应表的值。 |
| [NON_SEND_TO_TRACK_STATUS](#NON-SEND-TO-TRACK-STATUS) | 包含来自响应表的值。 |
| [NORMALIZED_SUBJECT](#NORMALIZED-SUBJECT) | 包含消息的规范化主题。 |
| [NORMAL_MESSAGE_SIZE](#NORMAL-MESSAGE-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NORMAL_MESSAGE_SIZE_EXTENDED](#NORMAL-MESSAGE-SIZE-EXTENDED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NORMAL_MSG_W_ATTACH_COUNT](#NORMAL-MSG-W-ATTACH-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [NOTE_COLOR](#NOTE-COLOR) | 指定 Note 对象的建议背景颜色。 |
| [NOTE_COUNT](#NOTE-COUNT) | 指定附加到 Document 对象的文件中的笔记数量。 |
| [NOTE_HEIGHT](#NOTE-HEIGHT) | 指定可见消息窗口的高度（像素）。 |
| [NOTE_WIDTH](#NOTE-WIDTH) | 指定可见消息窗口的宽度（像素）。 |
| [NOTE_X](#NOTE-X) | 指定用户界面在屏幕左边缘显示 Note 对象的距离（像素）。 |
| [NOTE_Y](#NOTE-Y) | 指定用户界面在屏幕顶部边缘显示 Note 对象的距离（像素）。 |
| [NO_END_DATE_FLAG](#NO-END-DATE-FLAG) | 指示重复模式是否具有结束日期。 |
| [NT_USER_NAME](#NT-USER-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OBJECT_TYPE](#OBJECT-TYPE) | 指示 Server 对象的类型。 |
| [OBJECT_URI](#OBJECT-URI) | 包含 Exchange 任务 URI。 |
| [OBSOLETED_IPMS](#OBSOLETED-IPMS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OCCURRENCES](#OCCURRENCES) | 指示循环约会或会议的出现次数。 |
| [OFFICE_LOCATION](#OFFICE-LOCATION) | 包含邮件用户的办公地点。 |
| [OFFLINE_ADDRBOOK_ENTRYID](#OFFLINE-ADDRBOOK-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OFFLINE_ADDRESS_BOOK_CONTAINER_GUID](#OFFLINE-ADDRESS-BOOK-CONTAINER-GUID) | 表示地址列表容器对象的字符串格式 GUID。 |
| [OFFLINE_ADDRESS_BOOK_DISTINGUISHED_NAME](#OFFLINE-ADDRESS-BOOK-DISTINGUISHED-NAME) | 包含 OAB 消息中包含的地址列表的 DN。 |
| [OFFLINE_ADDRESS_BOOK_MESSAGE_CLASS](#OFFLINE-ADDRESS-BOOK-MESSAGE-CLASS) | 包含完整 OAB 消息的消息类。 |
| [OFFLINE_ADDRESS_BOOK_NAME](#OFFLINE-ADDRESS-BOOK-NAME) | 包含地址列表的显示名称。 |
| [OFFLINE_ADDRESS_BOOK_SEQUENCE](#OFFLINE-ADDRESS-BOOK-SEQUENCE) | 包含 OAB 的序列号。 |
| [OFFLINE_ADDRESS_BOOK_TRUNCATED_PROPERTIES](#OFFLINE-ADDRESS-BOOK-TRUNCATED-PROPERTIES) | 包含已被服务器截断或限制的属性标签列表。 |
| [OFFLINE_FLAGS](#OFFLINE-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OFFLINE_MESSAGE_ENTRYID](#OFFLINE-MESSAGE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OLDEST_DELETED_ON](#OLDEST-DELETED-ON) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OLD_LOCATION](#OLD-LOCATION) | 指示会议更新前 PidLidLocation 属性（第 2.159 节）的原始值。 |
| [OLD_RECURRENCE_TYPE](#OLD-RECURRENCE-TYPE) | 指示约会或会议的重复模式。 |
| [OLD_WHEN_END_WHOLE](#OLD-WHEN-END-WHOLE) | 指示会议更新前 PidLidAppointmentEndWhole 属性（第 2.14 节）的原始值。 |
| [OLD_WHEN_START_WHOLE](#OLD-WHEN-START-WHOLE) | 指示在会议更新之前 PidLidAppointmentStartWhole 属性（第 2.29 节）的原始值。 |
| [OMS_ACCOUNT_GUID](#OMS-ACCOUNT-GUID) | 包含用于发送消息的 SMS 帐户的 GUID。 |
| [OMS_MOBILE_MODEL](#OMS-MOBILE-MODEL) | 指示用于发送 SMS 或 MMS 消息的移动设备型号。 |
| [OMS_SCHEDULE_TIME](#OMS-SCHEDULE-TIME) | 包含客户端请求服务提供商发送 SMS 或 MMS 消息的 UTC 时间。 |
| [OMS_SERVICE_TYPE](#OMS-SERVICE-TYPE) | 包含用于发送 SMS 或 MMS 消息的服务类型。 |
| [OMS_SOURCE_TYPE](#OMS-SOURCE-TYPE) | 包含 SMS 或 MMS 消息的来源。 |
| [ONLINE_PASSWORD](#ONLINE-PASSWORD) | 指定在 PidLidConferencingType 属性（第 2.66 节）值为 0x00000002 的会议的密码。 |
| [OPTIONAL_ATTENDEES](#OPTIONAL-ATTENDEES) | 指定可选与会者。 |
| [ORDINAL_MOST](#ORDINAL-MOST) | 包含一个正数，其负值小于或等于文件夹中所有 Task 对象的 PidLidTaskOrdinal 属性（第 2.327 节）的值。 |
| [ORGANIZATIONAL_ID_NUMBER](#ORGANIZATIONAL-ID-NUMBER) | 包含在邮件用户组织内部使用的邮件用户标识符。 |
| [ORGANIZER_ALIAS](#ORGANIZER-ALIAS) | 指定组织者的电子邮件地址。 |
| [ORIGINALLY_INTENDED_RECIPIENT_NAME](#ORIGINALLY-INTENDED-RECIPIENT-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINALLY_INTENDED_RECIP_ADDRTYPE](#ORIGINALLY-INTENDED-RECIP-ADDRTYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINALLY_INTENDED_RECIP_EMAIL_ADDRESS](#ORIGINALLY-INTENDED-RECIP-EMAIL-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINALLY_INTENDED_RECIP_ENTRYID](#ORIGINALLY-INTENDED-RECIP-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_AUTHOR_ADDRTYPE](#ORIGINAL-AUTHOR-ADDRTYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_AUTHOR_EMAIL_ADDRESS](#ORIGINAL-AUTHOR-EMAIL-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_AUTHOR_ENTRY_ID](#ORIGINAL-AUTHOR-ENTRY-ID) | 包含地址簿 EntryID 结构（[MS-OXCDATA] 第 2.2.5.2 节），并在报告消息中定义以标识发送原始消息的用户。 |
| [ORIGINAL_AUTHOR_NAME](#ORIGINAL-AUTHOR-NAME) | 包含报告消息引用的原始消息发送者的显示名称。 |
| [ORIGINAL_AUTHOR_SEARCH_KEY](#ORIGINAL-AUTHOR-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_DELIVERY_TIME](#ORIGINAL-DELIVERY-TIME) | 包含原始消息的交付时间（UTC）。 |
| [ORIGINAL_DISPLAY_BCC](#ORIGINAL-DISPLAY-BCC) | 包含原始消息中 PidTagDisplayBcc 属性（第 2.665 节）的值。 |
| [ORIGINAL_DISPLAY_CC](#ORIGINAL-DISPLAY-CC) | 包含原始消息中 PidTagDisplayCc 属性（第 2.666 节）的值。 |
| [ORIGINAL_DISPLAY_NAME](#ORIGINAL-DISPLAY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_DISPLAY_TO](#ORIGINAL-DISPLAY-TO) | 包含原始消息中 PidTagDisplayTo 属性（第 2.669 节）的值。 |
| [ORIGINAL_EITS](#ORIGINAL-EITS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_ENTRY_ID](#ORIGINAL-ENTRY-ID) | 包含对象的原始 EntryID。 |
| [ORIGINAL_MESSAGE_CLASS](#ORIGINAL-MESSAGE-CLASS) | 指定原始消息中的 PidTagMessageClass 属性（[MS-OXCMSG] 第 2.2.1.3 节）。 |
| [ORIGINAL_MESSAGE_ID](#ORIGINAL-MESSAGE-ID) | 包含在回复或重新发送的消息中原始消息的消息 ID。 |
| [ORIGINAL_SEARCH_KEY](#ORIGINAL-SEARCH-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINAL_SENDER_ADDRESS_TYPE](#ORIGINAL-SENDER-ADDRESS-TYPE) | 包含原始消息发送者的 PidTagSenderAddressType 属性（第 2.991 节）的值。 |
| [ORIGINAL_SENDER_EMAIL_ADDRESS](#ORIGINAL-SENDER-EMAIL-ADDRESS) | 包含原始消息发送者的 PidTagSenderEmailAddress 属性（第 2.992 节）的值。 |
| [ORIGINAL_SENDER_ENTRY_ID](#ORIGINAL-SENDER-ENTRY-ID) | 包含在投递报告消息上设置的地址簿 EntryID。 |
| [ORIGINAL_SENDER_NAME](#ORIGINAL-SENDER-NAME) | 包含原始消息发送者的 PidTagSenderName 属性（第 2.995 节）的值，并在投递报告消息上设置。 |
| [ORIGINAL_SENDER_SEARCH_KEY](#ORIGINAL-SENDER-SEARCH-KEY) | 包含在原始电子邮件消息上设置的地址簿搜索键。 |
| [ORIGINAL_SENSITIVITY](#ORIGINAL-SENSITIVITY) | 包含原始电子邮件消息的敏感度值。 |
| [ORIGINAL_SENT_REPRESENTING_ADDRESS_TYPE](#ORIGINAL-SENT-REPRESENTING-ADDRESS-TYPE) | 包含原始电子邮件消息发送者所代表的最终用户的地址类型。 |
| [ORIGINAL_SENT_REPRESENTING_EMAIL_ADDRESS](#ORIGINAL-SENT-REPRESENTING-EMAIL-ADDRESS) | 包含原始电子邮件消息发送者所代表的最终用户的电子邮件地址。 |
| [ORIGINAL_SENT_REPRESENTING_ENTRY_ID](#ORIGINAL-SENT-REPRESENTING-ENTRY-ID) | 标识包含原始消息发送者所代表的最终用户条目标识符的地址簿 EntryID。 |
| [ORIGINAL_SENT_REPRESENTING_NAME](#ORIGINAL-SENT-REPRESENTING-NAME) | 包含原始电子邮件消息发送者所代表的最终用户的显示名称。 |
| [ORIGINAL_SENT_REPRESENTING_SEARCH_KEY](#ORIGINAL-SENT-REPRESENTING-SEARCH-KEY) | 标识包含原始消息发送者所代表的最终用户 SearchKey 的地址簿搜索键。 |
| [ORIGINAL_STORE_ENTRY_ID](#ORIGINAL-STORE-ENTRY-ID) | 指定委托者\ufffds 消息存储的 EntryID。 |
| [ORIGINAL_SUBJECT](#ORIGINAL-SUBJECT) | 指定原始消息的主题。 |
| [ORIGINAL_SUBMIT_TIME](#ORIGINAL-SUBMIT-TIME) | 指定原始电子邮件消息的提交日期和时间（UTC）。 |
| [ORIGINATING_MTA_CERTIFICATE](#ORIGINATING-MTA-CERTIFICATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_ADDR](#ORIGINATOR-ADDR) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_ADDRTYPE](#ORIGINATOR-ADDRTYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_AND_DL_EXPANSION_HISTORY](#ORIGINATOR-AND-DL-EXPANSION-HISTORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_CERTIFICATE](#ORIGINATOR-CERTIFICATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_DELIVERY_REPORT_REQUESTED](#ORIGINATOR-DELIVERY-REPORT-REQUESTED) | 指示电子邮件发送者是否请求从消息系统获取邮件送达回执。 |
| [ORIGINATOR_ENTRYID](#ORIGINATOR-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_NAME](#ORIGINATOR-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_NON_DELIVERY_REPORT_REQUESTED](#ORIGINATOR-NON-DELIVERY-REPORT-REQUESTED) | 指定电子邮件发送者是否请求抑制未送达回执。 |
| [ORIGINATOR_REQUESTED_ALTERNATE_RECIPIENT](#ORIGINATOR-REQUESTED-ALTERNATE-RECIPIENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGINATOR_RETURN_ADDRESS](#ORIGINATOR-RETURN-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [ORIGIN_CHECK](#ORIGIN-CHECK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OSC_SYNC_ENABLED](#OSC-SYNC-ENABLED) | 指定是否由服务器处理与外部来源的联系人同步。 |
| [OST_ENCRYPTION](#OST-ENCRYPTION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OTHER_ADDRESS](#OTHER-ADDRESS) | 指定联系人的其他地址的完整地址。 |
| [OTHER_ADDRESS_CITY](#OTHER-ADDRESS-CITY) | 包含邮件用户其他地区的名称，例如镇或城市。 |
| [OTHER_ADDRESS_COUNTRY](#OTHER-ADDRESS-COUNTRY) | 包含邮件用户其他国家/地区的名称。 |
| [OTHER_ADDRESS_COUNTRY_CODE](#OTHER-ADDRESS-COUNTRY-CODE) | 指定联系人的其他地址的国家代码部分。 |
| [OTHER_ADDRESS_POSTAL_CODE](#OTHER-ADDRESS-POSTAL-CODE) | 包含邮件用户其他邮政地址的邮政编码。 |
| [OTHER_ADDRESS_POST_OFFICE_BOX](#OTHER-ADDRESS-POST-OFFICE-BOX) | 包含邮件用户其他邮政信箱的号码或标识符。 |
| [OTHER_ADDRESS_STATE_OR_PROVINCE](#OTHER-ADDRESS-STATE-OR-PROVINCE) | 包含邮件用户其他州或省的名称。 |
| [OTHER_ADDRESS_STREET](#OTHER-ADDRESS-STREET) | 包含邮件用户其他街道地址。 |
| [OTHER_TELEPHONE_NUMBER](#OTHER-TELEPHONE-NUMBER) | 包含邮件用户的备用电话号码。 |
| [OUTBOUND_NEWSFEED_DN](#OUTBOUND-NEWSFEED-DN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OUT_OF_OFFICE_STATE](#OUT-OF-OFFICE-STATE) | 指示用户是否处于离开办公室（OOF）状态。 |
| [OVERALL_AGE_LIMIT](#OVERALL-AGE-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OVERALL_MSG_AGE_LIMIT](#OVERALL-MSG-AGE-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OWA_URL](#OWA-URL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OWNER_APPOINTMENT_ID](#OWNER-APPOINTMENT-ID) | 指定用户邮箱中所有日历对象之间的准唯一值。 |
| [OWNER_COUNT](#OWNER-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [OWNER_CRITICAL_CHANGE](#OWNER-CRITICAL-CHANGE) | 指定会议请求对象由组织者发送的日期和时间。 |
| [OWNER_NAME](#OWNER-NAME) | 指示邮箱所有者的名称。 |
| [OWN_STORE_ENTRYID](#OWN-STORE-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [P1_CONTENT](#P1-CONTENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [P1_CONTENT_TYPE](#P1-CONTENT-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PAGER_TELEPHONE_NUMBER](#PAGER-TELEPHONE-NUMBER) | 包含邮件用户的传呼电话号码。 |
| [PAGE_COUNT](#PAGE-COUNT) | 指定附加到 Document 对象的文件的页数。 |
| [PARAGRAPH_COUNT](#PARAGRAPH-COUNT) | 指定附加到 Document 对象的文件中的段落数。 |
| [PARENT_DISPLAY](#PARENT-DISPLAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PARENT_ENTRY_ID](#PARENT-ENTRY-ID) | 包含消息或子文件夹所在文件夹的 EntryID。 |
| [PARENT_FOLDER_ID](#PARENT-FOLDER-ID) | 包含一个值，该值包含文件夹 ID（FID），如 [MS-OXCDATA] 第 2.2.1.1 节所指定，用于标识正在同步的消息对象的父文件夹。 |
| [PARENT_KEY](#PARENT-KEY) | 包含用于关联原始消息及其报告的搜索键。 |
| [PARENT_SOURCE_KEY](#PARENT-SOURCE-KEY) | 包含文件夹上的一个值，该值包含父文件夹的 PidTagSourceKey 属性（第 2.1012 节）。 |
| [PENDING_STATE_FOR_SITE_MAILBOX_DOCUMENT](#PENDING-STATE-FOR-SITE-MAILBOX-DOCUMENT) | 指定位于站点邮箱的 Document Libraries 文件夹中的 Document 对象的同步状态。 |
| [PERCENT_COMPLETE](#PERCENT-COMPLETE) | 指示时间标记的 Message 对象是否已完成。 |
| [PERSONAL_HOME_PAGE](#PERSONAL-HOME-PAGE) | 包含邮件用户个人主页的 URL。 |
| [PHISHING_STAMP](#PHISHING-STAMP) | 指示一条消息是否可能是网络钓鱼。 |
| [PHYSICAL_DELIVERY_BUREAU_FAX_DELIVERY](#PHYSICAL-DELIVERY-BUREAU-FAX-DELIVERY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PHYSICAL_DELIVERY_MODE](#PHYSICAL-DELIVERY-MODE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PHYSICAL_DELIVERY_REPORT_REQUEST](#PHYSICAL-DELIVERY-REPORT-REQUEST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PHYSICAL_FORWARDING_ADDRESS](#PHYSICAL-FORWARDING-ADDRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PHYSICAL_FORWARDING_ADDRESS_REQUESTED](#PHYSICAL-FORWARDING-ADDRESS-REQUESTED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PHYSICAL_FORWARDING_PROHIBITED](#PHYSICAL-FORWARDING-PROHIBITED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PHYSICAL_RENDITION_ATTRIBUTES](#PHYSICAL-RENDITION-ATTRIBUTES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [POLICY_TAG](#POLICY-TAG) | 指定保留标签的 GUID。 |
| [POSTAL_ADDRESS](#POSTAL-ADDRESS) | 包含邮件用户的邮政地址。 |
| [POSTAL_ADDRESS_ID](#POSTAL-ADDRESS-ID) | 指定哪个实际地址是此联系人的邮寄地址。 |
| [POSTAL_CODE](#POSTAL-CODE) | 包含邮件用户邮政地址的邮政编码。 |
| [POST_FOLDER_ENTRIES](#POST-FOLDER-ENTRIES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [POST_FOLDER_NAMES](#POST-FOLDER-NAMES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [POST_OFFICE_BOX](#POST-OFFICE-BOX) | 包含邮件用户邮政信箱的号码或标识符。 |
| [POST_REPLY_DENIED](#POST-REPLY-DENIED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [POST_REPLY_FOLDER_ENTRIES](#POST-REPLY-FOLDER-ENTRIES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [POST_REPLY_FOLDER_NAMES](#POST-REPLY-FOLDER-NAMES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [POST_RSS_CHANNEL](#POST-RSS-CHANNEL) | 包含来自 Atom 提要或 RSS 频道 XML 的 title 字段内容。 |
| [POST_RSS_CHANNEL_LINK](#POST-RSS-CHANNEL-LINK) | 包含 XML 文件来源的 RSS 或 Atom 提要的 URL。 |
| [POST_RSS_ITEM_GUID](#POST-RSS-ITEM-GUID) | 包含 RSS 对象的唯一标识符。 |
| [POST_RSS_ITEM_HASH](#POST-RSS-ITEM-HASH) | 包含使用实现依赖算法计算的提要 XML 的哈希值。 |
| [POST_RSS_ITEM_LINK](#POST-RSS-ITEM-LINK) | 包含 RSS 或 Atom 项目中链接的 URL。 |
| [POST_RSS_ITEM_XML](#POST-RSS-ITEM-XML) | 包含来自 RSS 提要的 item 元素及其所有子元素，或来自 Atom 提要的 entry 元素及其所有子元素。 |
| [POST_RSS_SUBSCRIPTION](#POST-RSS-SUBSCRIPTION) | 包含用户对 RSS 或 Atom 订阅的首选名称。 |
| [PREDECESSOR_CHANGE_LIST](#PREDECESSOR-CHANGE-LIST) | 包含一个值，该值包含 PredecessorChangeList 结构的序列化表示。 |
| [PREPROCESS](#PREPROCESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PRESENTATION_FORMAT](#PRESENTATION-FORMAT) | 指定附加到 Document 对象的文件的呈现格式。 |
| [PREVENT_MSG_CREATE](#PREVENT-MSG-CREATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PREVIEW](#PREVIEW) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PREVIEW_UNREAD](#PREVIEW-UNREAD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PRIMARY_CAPABILITY](#PRIMARY-CAPABILITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PRIMARY_FAX_NUMBER](#PRIMARY-FAX-NUMBER) | 包含邮件用户主要传真机的电话号码。 |
| [PRIMARY_SEND_ACCOUNT](#PRIMARY-SEND-ACCOUNT) | 指定客户端用于发送电子邮件的首个服务器。 |
| [PRIMARY_TELEPHONE_NUMBER](#PRIMARY-TELEPHONE-NUMBER) | 包含邮件用户的主要电话号码。 |
| [PRIORITY](#PRIORITY) | 指示客户端请求的消息在消息系统中发送的优先级。 |
| [PRIVATE](#PRIVATE) | 指示最终用户是否希望此 Message 对象对其他有访问权限的用户隐藏。 |
| [PROCESSED](#PROCESSED) | 指示客户端是否已处理收到的任务通信。 |
| [PROFESSION](#PROFESSION) | 包含邮件用户业务线的名称。 |
| [PROFILE_AB_FILES_PATH](#PROFILE-AB-FILES-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_ADDR_INFO](#PROFILE-ADDR-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_ALLPUB_COMMENT](#PROFILE-ALLPUB-COMMENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_ALLPUB_DISPLAY_NAME](#PROFILE-ALLPUB-DISPLAY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_BINDING_ORDER](#PROFILE-BINDING-ORDER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_CONFIG_FLAGS](#PROFILE-CONFIG-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_CONNECT_FLAGS](#PROFILE-CONNECT-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_FAVFLD_COMMENT](#PROFILE-FAVFLD-COMMENT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_FAVFLD_DISPLAY_NAME](#PROFILE-FAVFLD-DISPLAY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_HOME_SERVER](#PROFILE-HOME-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_HOME_SERVER_ADDRS](#PROFILE-HOME-SERVER-ADDRS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_HOME_SERVER_DN](#PROFILE-HOME-SERVER-DN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_MAILBOX](#PROFILE-MAILBOX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_MAX_RESTRICT](#PROFILE-MAX-RESTRICT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_MOAB](#PROFILE-MOAB) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_MOAB_GUID](#PROFILE-MOAB-GUID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_MOAB_SEQ](#PROFILE-MOAB-SEQ) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_NAME](#PROFILE-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_OFFLINE_INFO](#PROFILE-OFFLINE-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_OFFLINE_STORE_PATH](#PROFILE-OFFLINE-STORE-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_OPEN_FLAGS](#PROFILE-OPEN-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_OPTIONS_DATA](#PROFILE-OPTIONS-DATA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_SECURE_MAILBOX](#PROFILE-SECURE-MAILBOX) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_SERVER](#PROFILE-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_SERVER_DN](#PROFILE-SERVER-DN) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_TRANSPORT_FLAGS](#PROFILE-TRANSPORT-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_TYPE](#PROFILE-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_UI_STATE](#PROFILE-UI-STATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_UNRESOLVED_NAME](#PROFILE-UNRESOLVED-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_UNRESOLVED_SERVER](#PROFILE-UNRESOLVED-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_USER](#PROFILE-USER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROFILE_VERSION](#PROFILE-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROHIBIT_RECEIVE_QUOTA](#PROHIBIT-RECEIVE-QUOTA) | 用户的邮箱在不再接收新邮件之前，允许累计的最大大小（千字节）。 |
| [PROHIBIT_SEND_QUOTA](#PROHIBIT-SEND-QUOTA) | 用户的邮箱在无法再发送邮件之前，允许累计的最大大小（千字节）。 |
| [PROMPT_SEND_UPDATE](#PROMPT-SEND-UPDATE) | 指示收到时会议响应对象已过期。 |
| [PROOF_OF_DELIVERY](#PROOF-OF-DELIVERY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROOF_OF_DELIVERY_REQUESTED](#PROOF-OF-DELIVERY-REQUESTED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROOF_OF_SUBMISSION](#PROOF-OF-SUBMISSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROOF_OF_SUBMISSION_REQUESTED](#PROOF-OF-SUBMISSION-REQUESTED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROVIDER_DISPLAY](#PROVIDER-DISPLAY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROVIDER_DLL_NAME](#PROVIDER-DLL-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROVIDER_ORDINAL](#PROVIDER-ORDINAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROVIDER_SUBMIT_TIME](#PROVIDER-SUBMIT-TIME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PROVIDER_UID](#PROVIDER-UID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PST_ENCRYPTION](#PST-ENCRYPTION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PST_PATH](#PST-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PST_PW_SZ_OLD](#PST-PW-SZ-OLD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PST_REMEMBER_PW](#PST-REMEMBER-PW) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PUBLIC_FOLDER_ENTRYID](#PUBLIC-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PUBLISH_IN_ADDRESS_BOOK](#PUBLISH-IN-ADDRESS-BOOK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [PURPORTED_SENDER_DOMAIN](#PURPORTED-SENDER-DOMAIN) | 包含负责传输当前消息的域。 |
| [QUARANTINE_ORIGINAL_SENDER](#QUARANTINE-ORIGINAL-SENDER) | 指定消息的原始发送者。 |
| [RADIO_TELEPHONE_NUMBER](#RADIO-TELEPHONE-NUMBER) | 包含邮件用户的无线电话号码。 |
| [READ](#READ) | 指示消息是否已被读取。 |
| [READ_RECEIPT_ADDRESS_TYPE](#READ-RECEIPT-ADDRESS-TYPE) | 包含收取已读回执的最终用户的地址类型。 |
| [READ_RECEIPT_EMAIL_ADDRESS](#READ-RECEIPT-EMAIL-ADDRESS) | 包含收取已读回执的最终用户的电子邮件地址。 |
| [READ_RECEIPT_ENTRY_ID](#READ-RECEIPT-ENTRY-ID) | 包含地址簿的 EntryID。 |
| [READ_RECEIPT_NAME](#READ-RECEIPT-NAME) | 包含收取已读回执的最终用户的显示名称。 |
| [READ_RECEIPT_REQUESTED](#READ-RECEIPT-REQUESTED) | 指定电子邮件发送者在此邮件被读取或打开时是否请求所有收件人发送已读回执。 |
| [READ_RECEIPT_SEARCH_KEY](#READ-RECEIPT-SEARCH-KEY) | 包含地址簿搜索键。 |
| [READ_RECEIPT_SMTP_ADDRESS](#READ-RECEIPT-SMTP-ADDRESS) | 包含收取已读回执的用户的 SMTP 电子邮件地址。 |
| [RECEIPT_TIME](#RECEIPT-TIME) | 包含消息处置通知的发送时间，依据 [RFC3798]。 |
| [RECEIVED_BY_ADDRESS_TYPE](#RECEIVED-BY-ADDRESS-TYPE) | 包含电子邮件接收者的电子邮件地址类型。 |
| [RECEIVED_BY_EMAIL_ADDRESS](#RECEIVED-BY-EMAIL-ADDRESS) | 包含电子邮件接收者的电子邮件地址。 |
| [RECEIVED_BY_ENTRY_ID](#RECEIVED-BY-ENTRY-ID) | 包含接收 Email 对象的邮箱的地址簿 EntryID。 |
| [RECEIVED_BY_NAME](#RECEIVED-BY-NAME) | 包含电子邮件接收者的显示名称。 |
| [RECEIVED_BY_SEARCH_KEY](#RECEIVED-BY-SEARCH-KEY) | 标识包含二进制可比较键的地址簿搜索键，该键用于在搜索中识别相关对象。 |
| [RECEIVED_BY_SMTP_ADDRESS](#RECEIVED-BY-SMTP-ADDRESS) | 包含电子邮件接收者的 SMTP 电子邮件地址。 |
| [RECEIVED_REPRESENTING_ADDRESS_TYPE](#RECEIVED-REPRESENTING-ADDRESS-TYPE) | 包含由接收邮箱所有者代表的最终用户的电子邮件地址类型。 |
| [RECEIVED_REPRESENTING_EMAIL_ADDRESS](#RECEIVED-REPRESENTING-EMAIL-ADDRESS) | 包含由接收邮箱所有者代表的最终用户的电子邮件地址。 |
| [RECEIVED_REPRESENTING_ENTRY_ID](#RECEIVED-REPRESENTING-ENTRY-ID) | 包含一个地址簿 EntryID，用于标识由接收邮箱所有者代表的最终用户。 |
| [RECEIVED_REPRESENTING_NAME](#RECEIVED-REPRESENTING-NAME) | 包含由接收邮箱所有者代表的最终用户的显示名称。 |
| [RECEIVED_REPRESENTING_SEARCH_KEY](#RECEIVED-REPRESENTING-SEARCH-KEY) | 标识包含由接收邮箱所有者代表的最终用户的二进制可比较键的地址簿搜索键。 |
| [RECEIVED_REPRESENTING_SMTP_ADDRESS](#RECEIVED-REPRESENTING-SMTP-ADDRESS) | 包含由接收邮箱所有者代表的用户的 SMTP 电子邮件地址。 |
| [RECEIVE_FOLDER_SETTINGS](#RECEIVE-FOLDER-SETTINGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_CERTIFICATE](#RECIPIENT-CERTIFICATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_DISPLAY_NAME](#RECIPIENT-DISPLAY-NAME) | 指定收件人的显示名称。 |
| [RECIPIENT_ENTRY_ID](#RECIPIENT-ENTRY-ID) | 标识指定收件人的地址簿对象。 |
| [RECIPIENT_FLAGS](#RECIPIENT-FLAGS) | 指定描述收件人状态的位字段。 |
| [RECIPIENT_NUMBER](#RECIPIENT-NUMBER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_NUMBER_FOR_ADVICE](#RECIPIENT-NUMBER-FOR-ADVICE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_ON_ASSOC_MSG_COUNT](#RECIPIENT-ON-ASSOC-MSG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_ON_NORMAL_MSG_COUNT](#RECIPIENT-ON-NORMAL-MSG-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_ORDER](#RECIPIENT-ORDER) | 指定当前收件人在收件人表中的位置。 |
| [RECIPIENT_PROPOSED](#RECIPIENT-PROPOSED) | 指示与会者提出了新的日期和/或时间。 |
| [RECIPIENT_PROPOSED_END_TIME](#RECIPIENT-PROPOSED-END-TIME) | 指示与会者在反提案中请求的会议结束时间。 |
| [RECIPIENT_PROPOSED_START_TIME](#RECIPIENT-PROPOSED-START-TIME) | 指示与会者在反提案中请求的会议开始时间。 |
| [RECIPIENT_REASSIGNMENT_PROHIBITED](#RECIPIENT-REASSIGNMENT-PROHIBITED) | 指定在转发电子邮件时是否禁止为该电子邮件添加其他或不同的收件人。 |
| [RECIPIENT_STATUS](#RECIPIENT-STATUS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RECIPIENT_TRACK_STATUS](#RECIPIENT-TRACK-STATUS) | 指示与会者返回的响应状态。 |
| [RECIPIENT_TRACK_STATUS_TIME](#RECIPIENT-TRACK-STATUS-TIME) | 指示与会者作出响应的日期和时间。 |
| [RECIPIENT_TYPE](#RECIPIENT-TYPE) | 表示消息中收件人的收件人类型。 |
| [RECORD_KEY](#RECORD-KEY) | 包含特定对象的唯一二进制可比较标识符。 |
| [RECURRENCE_DURATION](#RECURRENCE-DURATION) | 标识约会或会议的时长（以分钟为单位）。 |
| [RECURRENCE_PATTERN](#RECURRENCE-PATTERN) | 指定日历对象的重复模式描述。 |
| [RECURRENCE_TYPE](#RECURRENCE-TYPE) | 指定循环系列的重复类型。 |
| [RECURRING](#RECURRING) | 指定对象是否表示循环系列。 |
| [REDIRECTION_HISTORY](#REDIRECTION-HISTORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REFERENCE_ENTRY_ID](#REFERENCE-ENTRY-ID) | 指定联系人对象的 EntryID 值，除非该联系人对象是早期原件的副本。 |
| [REFERRED_BY_NAME](#REFERRED-BY-NAME) | 包含邮件用户推荐人的名称。 |
| [REGISTERED_MAIL_TYPE](#REGISTERED-MAIL-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RELATED_IPMS](#RELATED-IPMS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REMINDERS_ONLINE_ENTRY_ID](#REMINDERS-ONLINE-ENTRY-ID) | 包含提醒文件夹的 EntryID。 |
| [REMINDER_DELTA](#REMINDER-DELTA) | 指定提醒首次逾期时间与日历对象开始时间之间的间隔（以分钟为单位）。 |
| [REMINDER_FILE_PARAMETER](#REMINDER-FILE-PARAMETER) | 指定当该对象的提醒逾期时客户端要播放的声音文件名。 |
| [REMINDER_OVERRIDE](#REMINDER-OVERRIDE) | 指定客户端是遵循属性的当前值（第 2.219 节），还是使用这些属性的默认值。 |
| [REMINDER_PLAY_SOUND](#REMINDER-PLAY-SOUND) | 指定当提醒逾期时客户端是否播放声音。 |
| [REMINDER_SET](#REMINDER-SET) | 指定对象上是否设置了提醒。 |
| [REMINDER_SIGNAL_TIME](#REMINDER-SIGNAL-TIME) | 指定提醒从待处理转换为逾期的时间点。 |
| [REMINDER_TIME](#REMINDER-TIME) | 指定非日历对象的初始信号时间。 |
| [REMINDER_TIME_DATE](#REMINDER-TIME-DATE) | 指示约会或会议提醒的时间和日期。 |
| [REMINDER_TIME_TIME](#REMINDER-TIME-TIME) | 指示约会或会议提醒的时间。 |
| [REMINDER_TYPE](#REMINDER-TYPE) | 此属性未设置，即使设置也会被忽略。 |
| [REMOTE_MESSAGE_TRANSFER_AGENT](#REMOTE-MESSAGE-TRANSFER-AGENT) | 包含交付状态通知中 Remote-MTA 字段的值，依据 [RFC3464]。 |
| [REMOTE_PROGRESS](#REMOTE-PROGRESS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REMOTE_PROGRESS_TEXT](#REMOTE-PROGRESS-TEXT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REMOTE_STATUS](#REMOTE-STATUS) | 指示日历项的远程状态。 |
| [REMOTE_VALIDATE_OK](#REMOTE-VALIDATE-OK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RENDERING_POSITION](#RENDERING-POSITION) | 表示在主消息文本中渲染附件时使用的偏移量（以渲染字符计）。 |
| [REPLICATION_ALWAYS_INTERVAL](#REPLICATION-ALWAYS-INTERVAL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICATION_MESSAGE_PRIORITY](#REPLICATION-MESSAGE-PRIORITY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICATION_MSG_SIZE](#REPLICATION-MSG-SIZE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICATION_SCHEDULE](#REPLICATION-SCHEDULE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICATION_STYLE](#REPLICATION-STYLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICA_LIST](#REPLICA-LIST) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICA_SERVER](#REPLICA-SERVER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLICA_VERSION](#REPLICA-VERSION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLY_RECIPIENT_ENTRIES](#REPLY-RECIPIENT-ENTRIES) | 标识用于接收回复的收件人的地址簿 EntryID 的 FlatEntryList 结构（[MS-OXCDATA] 第 2.3.3 节）。 |
| [REPLY_RECIPIENT_NAMES](#REPLY-RECIPIENT-NAMES) | 包含接收回复的收件人的显示名称列表。 |
| [REPLY_RECIPIENT_SMTP_PROXIES](#REPLY-RECIPIENT-SMTP-PROXIES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPLY_REQUESTED](#REPLY-REQUESTED) | 指示是否请求对 Message 对象进行回复。 |
| [REPLY_TEMPLATE_ID](#REPLY-TEMPLATE-ID) | 包含指向回复模板的 GUID 值。 |
| [REPLY_TIME](#REPLY-TIME) | 指定发送者为关联工作项设定的到期时间（UTC）。 |
| [REPORTING_DL_NAME](#REPORTING-DL-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPORTING_MESSAGE_TRANSFER_AGENT](#REPORTING-MESSAGE-TRANSFER-AGENT) | 包含交付状态通知中 Reporting-MTA 字段的值，依据 [RFC3464]。 |
| [REPORTING_MTA_CERTIFICATE](#REPORTING-MTA-CERTIFICATE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPORT_DESTINATION_ENTRYID](#REPORT-DESTINATION-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPORT_DESTINATION_NAME](#REPORT-DESTINATION-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REPORT_DISPOSITION](#REPORT-DISPOSITION) | 包含一个字符串，指示原始消息是已显示给用户还是已删除（仅限报告消息）。 |
| [REPORT_DISPOSITION_MODE](#REPORT-DISPOSITION-MODE) | 包含客户端代表用户执行的操作描述（仅限报告消息）。 |
| [REPORT_ENTRY_ID](#REPORT-ENTRY-ID) | 指定标识生成报告消息的应用程序的 EntryID。 |
| [REPORT_NAME](#REPORT-NAME) | 包含生成报告消息的实体（通常是服务器代理）的显示名称。 |
| [REPORT_SEARCH_KEY](#REPORT-SEARCH-KEY) | 包含表示生成报告消息的实体（通常是服务器代理）的地址簿搜索键。 |
| [REPORT_TAG](#REPORT-TAG) | 包含用于关联报告和原始消息的数据。 |
| [REPORT_TEXT](#REPORT-TEXT) | 包含报告消息的可选文本。 |
| [REPORT_TIME](#REPORT-TIME) | 指示由 PidTagJunkIncludeContacts 属性（第 2.749 节）控制的联系人列表上次更新时间。 |
| [REQUESTED_DELIVERY_METHOD](#REQUESTED-DELIVERY-METHOD) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REQUIRED_ATTENDEES](#REQUIRED-ATTENDEES) | 标识约会或会议的必需与会者。 |
| [RESOLVE_METHOD](#RESOLVE-METHOD) | 指定如何解决与该消息的冲突。 |
| [RESOURCE_ATTENDEES](#RESOURCE-ATTENDEES) | 标识约会或会议的资源与会者。 |
| [RESOURCE_FLAGS](#RESOURCE-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RESOURCE_METHODS](#RESOURCE-METHODS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RESOURCE_PATH](#RESOURCE-PATH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RESOURCE_TYPE](#RESOURCE-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RESPONSE_REQUESTED](#RESPONSE-REQUESTED) | 指示是否对 Message 对象请求响应。 |
| [RESPONSE_STATUS](#RESPONSE-STATUS) | 指定与会者的响应状态。 |
| [RESPONSIBILITY](#RESPONSIBILITY) | 指定是否有其他邮件代理确保该消息将被投递。 |
| [RESTRICTION_COUNT](#RESTRICTION-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RETENTION_AGE_LIMIT](#RETENTION-AGE-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RETENTION_DATE](#RETENTION-DATE) | 指定以 UTC 为单位的日期，服务器在此日期之后使 Message 对象过期。 |
| [RETENTION_FLAGS](#RETENTION-FLAGS) | 包含指定项目保留标签或归档标签状态或性质的标志。 |
| [RETENTION_PERIOD](#RETENTION-PERIOD) | 指定 Message 对象可以保持未归档的天数。 |
| [RETURNED_IPM](#RETURNED-IPM) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [REVISION_NUMBER](#REVISION-NUMBER) | 指定附加到 Document 对象的文件的修订号。 |
| [RIGHTS](#RIGHTS) | 指定用户的文件夹权限。 |
| [RIGHTS_MANAGEMENT_LICENSE](#RIGHTS-MANAGEMENT-LICENSE) | 指定用于缓存受版权管理的电子邮件消息使用许可证的值。 |
| [ROAMING_DATATYPES](#ROAMING-DATATYPES) | 包含指示消息上存在哪些流属性的位掩码。 |
| [ROAMING_DICTIONARY](#ROAMING-DICTIONARY) | 包含字典流，按照 [MS-OXOCFG] 第 2.2.5.1 节的规定。 |
| [ROAMING_XML_STREAM](#ROAMING-XML-STREAM) | 包含 XML 流，按照 [MS-OXOCFG] 第 2.2.5.2 节的规定。 |
| [ROWID](#ROWID) | 包含消息收件人表中收件人的唯一标识符。 |
| [ROW_TYPE](#ROW-TYPE) | 标识行的类型。 |
| [RTF_COMPRESSED](#RTF-COMPRESSED) | 包含压缩 RTF 格式的消息正文文本。 |
| [RTF_IN_SYNC](#RTF-IN-SYNC) | 指示 PidTagBody 属性（第 2.609 节）和 PidTagRtfCompressed 属性（第 2.932 节）是否包含相同的文本（忽略格式）。 |
| [RTF_SYNC_BODY_COUNT](#RTF-SYNC-BODY-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RTF_SYNC_BODY_CRC](#RTF-SYNC-BODY-CRC) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RTF_SYNC_BODY_TAG](#RTF-SYNC-BODY-TAG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RTF_SYNC_PREFIX_COUNT](#RTF-SYNC-PREFIX-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RTF_SYNC_TRAILING_COUNT](#RTF-SYNC-TRAILING-COUNT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RULES_DATA](#RULES-DATA) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RULES_TABLE](#RULES-TABLE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RULE_ACTIONS](#RULE-ACTIONS) | 包含与规则关联的一组操作。 |
| [RULE_ACTION_NUMBER](#RULE-ACTION-NUMBER) | 包含失败的规则操作的索引。 |
| [RULE_ACTION_TYPE](#RULE-ACTION-TYPE) | 包含失败规则的 ActionType 字段（[MS-OXORULE] 第 2.2.5.1 节）。 |
| [RULE_CONDITION](#RULE-CONDITION) | 定义执行规则操作的条件。 |
| [RULE_ERROR](#RULE-ERROR) | 包含指示在规则执行期间遇到的错误原因的错误代码。 |
| [RULE_FOLDER_ENTRY_ID](#RULE-FOLDER-ENTRY-ID) | 包含触发生成 DAM 的规则所存储的文件夹的 EntryID。 |
| [RULE_ID](#RULE-ID) | 指定在规则首次创建时由消息服务器为每个规则生成的唯一标识符。 |
| [RULE_IDS](#RULE-IDS) | 包含通过连接 PidTagRuleId 属性（第 2.625 节）获得的缓冲区。 |
| [RULE_LEVEL](#RULE-LEVEL) | 包含 0x00000000。 |
| [RULE_MESSAGE_LEVEL](#RULE-MESSAGE-LEVEL) | 包含 0x00000000。 |
| [RULE_MESSAGE_NAME](#RULE-MESSAGE-NAME) | 指定规则的名称。 |
| [RULE_MESSAGE_PROVIDER](#RULE-MESSAGE-PROVIDER) | 标识拥有该规则的客户端应用程序。 |
| [RULE_MESSAGE_PROVIDER_DATA](#RULE-MESSAGE-PROVIDER-DATA) | 包含由客户端设置供其专用的不透明数据。 |
| [RULE_MESSAGE_SEQUENCE](#RULE-MESSAGE-SEQUENCE) | 包含用于确定规则评估和执行顺序的值。 |
| [RULE_MESSAGE_STATE](#RULE-MESSAGE-STATE) | 包含指定规则状态的标志。 |
| [RULE_MESSAGE_USER_FLAGS](#RULE-MESSAGE-USER-FLAGS) | 包含客户端为其专用而设置的不透明属性。 |
| [RULE_NAME](#RULE-NAME) | 指定规则的名称。 |
| [RULE_PROVIDER](#RULE-PROVIDER) | 标识拥有规则的客户端应用程序的字符串。 |
| [RULE_PROVIDER_DATA](#RULE-PROVIDER-DATA) | 包含由客户端设置供其专用的不透明数据。 |
| [RULE_SEQUENCE](#RULE-SEQUENCE) | 包含用于确定规则评估和执行顺序的值。 |
| [RULE_STATE](#RULE-STATE) | 包含指定规则状态的标志。 |
| [RULE_TRIGGER_HISTORY](#RULE-TRIGGER-HISTORY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [RULE_USER_FLAGS](#RULE-USER-FLAGS) | 包含客户端为其专用而设置的不透明属性。 |
| [RW_RULES_STREAM](#RW-RULES-STREAM) | 包含关于 Rule FAI 消息的附加规则数据。 |
| [SCALE](#SCALE) | 指示图像是否应进行缩放或裁剪。 |
| [SCHEDULE_FOLDER_ENTRYID](#SCHEDULE-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SCHEDULE_INFO_APPOINTMENT_TOMBSTONE](#SCHEDULE-INFO-APPOINTMENT-TOMBSTONE) | 包含墓碑列表，每个墓碑代表一个已被拒绝的会议对象。 |
| [SCHEDULE_INFO_AUTO_ACCEPT_APPOINTMENTS](#SCHEDULE-INFO-AUTO-ACCEPT-APPOINTMENTS) | 指示客户端或服务器是否应自动响应与会者或资源的所有会议请求。 |
| [SCHEDULE_INFO_DELEGATE_ENTRY_IDS](#SCHEDULE-INFO-DELEGATE-ENTRY-IDS) | 指定委托人的 EntryID。 |
| [SCHEDULE_INFO_DELEGATE_NAMES](#SCHEDULE-INFO-DELEGATE-NAMES) | 指定委托人的名称。 |
| [SCHEDULE_INFO_DELEGATE_NAMES_W](#SCHEDULE-INFO-DELEGATE-NAMES-W) | 指定委托人的 Unicode 名称。 |
| [SCHEDULE_INFO_DELEGATOR_WANTS_COPY](#SCHEDULE-INFO-DELEGATOR-WANTS-COPY) | 指示委托人是否希望接收发送给委托人的与会议相关的对象副本。 |
| [SCHEDULE_INFO_DELEGATOR_WANTS_INFO](#SCHEDULE-INFO-DELEGATOR-WANTS-INFO) | 指示委托人是否希望接收信息更新。 |
| [SCHEDULE_INFO_DISALLOW_OVERLAPPING_APPTS](#SCHEDULE-INFO-DISALLOW-OVERLAPPING-APPTS) | 指示在自动响应会议请求时，客户端或服务器是否应拒绝与先前已安排事件重叠的会议请求对象。 |
| [SCHEDULE_INFO_DISALLOW_RECURRING_APPTS](#SCHEDULE-INFO-DISALLOW-RECURRING-APPTS) | 指示在自动响应会议请求时，客户端或服务器是否应拒绝表示循环系列的会议请求对象。 |
| [SCHEDULE_INFO_DONT_MAIL_DELEGATES](#SCHEDULE-INFO-DONT-MAIL-DELEGATES) | 包含客户端设置为 TRUE 的值，无论用户输入如何。 |
| [SCHEDULE_INFO_FREE_BUSY](#SCHEDULE-INFO-FREE-BUSY) | 此属性已弃用，不应使用。 |
| [SCHEDULE_INFO_FREE_BUSY_AWAY](#SCHEDULE-INFO-FREE-BUSY-AWAY) | 指定将空闲/忙碌状态设置为 OOF 值的时间。 |
| [SCHEDULE_INFO_FREE_BUSY_BUSY](#SCHEDULE-INFO-FREE-BUSY-BUSY) | 指定将空闲/忙碌状态设置为 busy 值的时间段。 |
| [SCHEDULE_INFO_FREE_BUSY_MERGED](#SCHEDULE-INFO-FREE-BUSY-MERGED) | 指定在空闲/忙碌消息中存在 busy 或 OOF 类型的空闲/忙碌数据的时间块。 |
| [SCHEDULE_INFO_FREE_BUSY_TENTATIVE](#SCHEDULE-INFO-FREE-BUSY-TENTATIVE) | 指定将空闲/忙碌状态设置为 tentative 值的时间段。 |
| [SCHEDULE_INFO_MONTHS_AWAY](#SCHEDULE-INFO-MONTHS-AWAY) | 指定在空闲/忙碌消息中存在 OOF 类型的空闲/忙碌数据的月份。 |
| [SCHEDULE_INFO_MONTHS_BUSY](#SCHEDULE-INFO-MONTHS-BUSY) | 指定在空闲/忙碌消息中存在 busy 类型的空闲/忙碌数据的月份。 |
| [SCHEDULE_INFO_MONTHS_MERGED](#SCHEDULE-INFO-MONTHS-MERGED) | 指定在空闲/忙碌消息中存在 busy 或 OOF 类型的空闲/忙碌数据的月份。 |
| [SCHEDULE_INFO_MONTHS_TENTATIVE](#SCHEDULE-INFO-MONTHS-TENTATIVE) | 指定在空闲/忙碌消息中存在 tentative 类型的空闲/忙碌数据的月份。 |
| [SCHEDULE_INFO_RESOURCE_TYPE](#SCHEDULE-INFO-RESOURCE-TYPE) | 发送时设置为 0x00000000，接收时会被忽略。 |
| [SCHEDULE_PLUS_FREE_BUSY_ENTRY_ID](#SCHEDULE-PLUS-FREE-BUSY-ENTRY-ID) | 包含公共文件夹消息存储的非 IPM 子树下名为 "SCHEDULE+ FREE BUSY" 文件夹的 EntryID。 |
| [SCRIPT_DATA](#SCRIPT-DATA) | 包含一系列可执行以格式化地址的指令以及执行这些指令所需的数据。 |
| [SEARCH](#SEARCH) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SEARCH_FOLDER_DEFINITION](#SEARCH-FOLDER-DEFINITION) | 指定搜索条件和搜索选项。 |
| [SEARCH_FOLDER_EFP_FLAGS](#SEARCH-FOLDER-EFP-FLAGS) | 指定控制文件夹显示方式的标志。 |
| [SEARCH_FOLDER_EXPIRATION](#SEARCH-FOLDER-EXPIRATION) | 包含搜索文件夹容器在 UTC 时间下变为陈旧并需要更新或重新创建的时间。 |
| [SEARCH_FOLDER_ID](#SEARCH-FOLDER-ID) | 包含标识搜索文件夹的 GUID。 |
| [SEARCH_FOLDER_LAST_USED](#SEARCH-FOLDER-LAST-USED) | 包含文件夹上一次在 UTC 时间下被访问的时间。 |
| [SEARCH_FOLDER_RECREATE_INFO](#SEARCH-FOLDER-RECREATE-INFO) | 此属性不应使用。 |
| [SEARCH_FOLDER_STORAGE_TYPE](#SEARCH-FOLDER-STORAGE-TYPE) | 包含指定在 PidTagSearchFolderDefinition（第 2.979 节）属性中出现的二进制大对象 (BLOB) 数据的标志。 |
| [SEARCH_FOLDER_TAG](#SEARCH-FOLDER-TAG) | 包含搜索文件夹容器的 PidTagExtendedFolderFlags（第 2.682 节）属性的 SearchFolderTag 子属性的值。 |
| [SEARCH_FOLDER_TEMPLATE_ID](#SEARCH-FOLDER-TEMPLATE-ID) | 包含用于搜索的模板 ID。 |
| [SEARCH_KEY](#SEARCH-KEY) | 包含用于标识搜索对象的唯一二进制可比较键。 |
| [SECURE_IN_SITE](#SECURE-IN-SITE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SECURE_ORIGINATION](#SECURE-ORIGINATION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SECURITY](#SECURITY) | 指定附加到 Document 对象的文件的安全级别。 |
| [SECURITY_DESCRIPTOR_AS_XML](#SECURITY-DESCRIPTOR-AS-XML) | 包含 XML 格式的安全属性。 |
| [SELECTABLE](#SELECTABLE) | 此属性未设置，即使设置也会被忽略。 |
| [SENDER_ADDRESS_TYPE](#SENDER-ADDRESS-TYPE) | 包含发送邮箱所有者的电子邮件地址类型。 |
| [SENDER_EMAIL_ADDRESS](#SENDER-EMAIL-ADDRESS) | 包含发送邮箱所有者的电子邮件地址。 |
| [SENDER_ENTRY_ID](#SENDER-ENTRY-ID) | 标识一个地址簿 EntryID，其中包含发送邮箱所有者的地址簿 EntryID。 |
| [SENDER_ID_STATUS](#SENDER-ID-STATUS) | 报告 Sender-ID 检查的结果。 |
| [SENDER_NAME](#SENDER-NAME) | 包含发送邮箱所有者的显示名称。 |
| [SENDER_SEARCH_KEY](#SENDER-SEARCH-KEY) | 标识一个地址簿搜索键。 |
| [SENDER_SMTP_ADDRESS](#SENDER-SMTP-ADDRESS) | 包含发送邮箱所有者的 e\\ufffdmail 地址的 SMTP 电子邮件地址格式。 |
| [SENDER_TELEPHONE_NUMBER](#SENDER-TELEPHONE-NUMBER) | 包含与语音邮件关联的呼叫者的电话号码。 |
| [SEND_INTERNET_ENCODING](#SEND-INTERNET-ENCODING) | 包含发送给由此地址簿对象表示的电子邮件启用实体的电子邮件的消息编码首选项位掩码。 |
| [SEND_RICH_INFO](#SEND-RICH-INFO) | 指示由地址簿对象表示的电子邮件启用实体是否能够接收所有消息内容，包括富文本格式 (RTF) 和其他嵌入对象。 |
| [SENSITIVITY](#SENSITIVITY) | 指示发送者对 Message 对象敏感性的评估。 |
| [SENTMAIL_ENTRYID](#SENTMAIL-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SENT_MAIL_SVR_EID](#SENT-MAIL-SVR-EID) | 包含表示该消息已发送项目文件夹的 EntryID。 |
| [SENT_REPRESENTING_ADDRESS_TYPE](#SENT-REPRESENTING-ADDRESS-TYPE) | 包含电子邮件地址类型。 |
| [SENT_REPRESENTING_EMAIL_ADDRESS](#SENT-REPRESENTING-EMAIL-ADDRESS) | 包含由发送邮箱所有者代表的最终用户的电子邮件地址。 |
| [SENT_REPRESENTING_ENTRY_ID](#SENT-REPRESENTING-ENTRY-ID) | 包含由发送邮箱所有者代表的最终用户的标识符。 |
| [SENT_REPRESENTING_FLAGS](#SENT-REPRESENTING-FLAGS) | 区域：杂项属性 标准名称：PidTagSentRepresentingFlags 替代名称：ptagSentRepresentingFlags |
| [SENT_REPRESENTING_NAME](#SENT-REPRESENTING-NAME) | 包含由发送邮箱所有者代表的最终用户的显示名称。 |
| [SENT_REPRESENTING_SEARCH_KEY](#SENT-REPRESENTING-SEARCH-KEY) | 包含表示由发送邮箱所有者代表的最终用户的二进制可比较键。 |
| [SENT_REPRESENTING_SMTP_ADDRESS](#SENT-REPRESENTING-SMTP-ADDRESS) | 包含由发送邮箱所有者代表的最终用户的 SMTP 电子邮件地址。 |
| [SERVER_PROCESSED](#SERVER-PROCESSED) | 指示会议请求对象或会议更新对象是否已被处理。 |
| [SERVER_PROCESSING_ACTIONS](#SERVER-PROCESSING-ACTIONS) | 指示已对该会议请求对象或会议更新对象执行了哪些处理操作。 |
| [SERVICES](#SERVICES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_DELETE_FILES](#SERVICE-DELETE-FILES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_DLL_NAME](#SERVICE-DLL-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_ENTRY_NAME](#SERVICE-ENTRY-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_EXTRA_UIDS](#SERVICE-EXTRA-UIDS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_NAME](#SERVICE-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_SUPPORT_FILES](#SERVICE-SUPPORT-FILES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SERVICE_UID](#SERVICE-UID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SHARING_ANONYMITY](#SHARING-ANONYMITY) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_BINDING_ENTRY_ID](#SHARING-BINDING-ENTRY-ID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_BROWSE_URL](#SHARING-BROWSE-URL) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_CAPABILITIES](#SHARING-CAPABILITIES) | 指示 Message 对象与特殊文件夹相关。 |
| [SHARING_CONFIGURATION_URL](#SHARING-CONFIGURATION-URL) | 包含一个零长度字符串。 |
| [SHARING_DATA_RANGE_END](#SHARING-DATA-RANGE-END) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_DATA_RANGE_START](#SHARING-DATA-RANGE-START) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_DETAIL](#SHARING-DETAIL) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_EXTENSION_XML](#SHARING-EXTENSION-XML) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_FILTER](#SHARING-FILTER) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_FLAGS](#SHARING-FLAGS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_FLAVOR](#SHARING-FLAVOR) | 指示共享 Message 对象的类型。 |
| [SHARING_FOLDER_ENTRY_ID](#SHARING-FOLDER-ENTRY-ID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_INDEX_ENTRY_ID](#SHARING-INDEX-ENTRY-ID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_INITIATOR_ENTRY_ID](#SHARING-INITIATOR-ENTRY-ID) | 包含当前登录用户的地址簿对象的 PidTagEntryId 属性（第 2.674 节）的值。 |
| [SHARING_INITIATOR_NAME](#SHARING-INITIATOR-NAME) | 包含由 PidLidSharingInitiatorEntryId 属性（第 2.248 节）标识的地址簿对象的 PidTagDisplayName 属性（第 2.667 节）的值。 |
| [SHARING_INITIATOR_SMTP](#SHARING-INITIATOR-SMTP) | 包含由 PidLidSharingInitiatorEntryId 属性 (section 2.248) 标识的地址簿对象中 PidTagSmtpAddress 属性 (section 2.1010) 的值。 |
| [SHARING_INSTANCE_GUID](#SHARING-INSTANCE-GUID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LAST_AUTO_SYNC_TIME](#SHARING-LAST-AUTO-SYNC-TIME) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LAST_SYNC_TIME](#SHARING-LAST-SYNC-TIME) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LOCAL_COMMENT](#SHARING-LOCAL-COMMENT) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LOCAL_LAST_MODIFICATION_TIME](#SHARING-LOCAL-LAST-MODIFICATION-TIME) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LOCAL_NAME](#SHARING-LOCAL-NAME) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LOCAL_PATH](#SHARING-LOCAL-PATH) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LOCAL_STORE_UID](#SHARING-LOCAL-STORE-UID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_LOCAL_TYPE](#SHARING-LOCAL-TYPE) | 包含正在共享的文件夹的 PidTagContainerClass 属性 (section 2.633) 的值。 |
| [SHARING_LOCAL_UID](#SHARING-LOCAL-UID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_ORIGINAL_MESSAGE_ENTRY_ID](#SHARING-ORIGINAL-MESSAGE-ENTRY-ID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_PARENT_BINDING_ENTRY_ID](#SHARING-PARENT-BINDING-ENTRY-ID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_PARTICIPANTS](#SHARING-PARTICIPANTS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_PERMISSIONS](#SHARING-PERMISSIONS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_PROVIDER_EXTENSION](#SHARING-PROVIDER-EXTENSION) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_PROVIDER_GUID](#SHARING-PROVIDER-GUID) | 包含值 "%xAE.F0.06.00.00.00.00.00.C0.00.00.00.00.00.00.46"。 |
| [SHARING_PROVIDER_NAME](#SHARING-PROVIDER-NAME) | 包含由 PidLidSharingProviderGuid 属性 (section 2.266) 标识的共享提供程序的用户可显示名称。 |
| [SHARING_PROVIDER_URL](#SHARING-PROVIDER-URL) | 包含与由 PidLidSharingProviderGuid 属性 (section 2.266) 标识的共享提供程序相关的 URL。 |
| [SHARING_RANGE_END](#SHARING-RANGE-END) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_RANGE_START](#SHARING-RANGE-START) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_RECIPROCATION](#SHARING-RECIPROCATION) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_BYTE_SIZE](#SHARING-REMOTE-BYTE-SIZE) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_COMMENT](#SHARING-REMOTE-COMMENT) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_CRC](#SHARING-REMOTE-CRC) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_LAST_MODIFICATION_TIME](#SHARING-REMOTE-LAST-MODIFICATION-TIME) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_MESSAGE_COUNT](#SHARING-REMOTE-MESSAGE-COUNT) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_NAME](#SHARING-REMOTE-NAME) | 包含正在共享的文件夹上 PidTagDisplayName 属性 (section 2.667) 的值。 |
| [SHARING_REMOTE_PASS](#SHARING-REMOTE-PASS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_PATH](#SHARING-REMOTE-PATH) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_STORE_UID](#SHARING-REMOTE-STORE-UID) | 包含正在共享的文件夹上 PidTagStoreEntryId 属性 (section 2.1018) 的值的十六进制字符串表示。 |
| [SHARING_REMOTE_TYPE](#SHARING-REMOTE-TYPE) | 包含与 PidLidSharingLocalType 属性 (section 2.259) 相同的值。 |
| [SHARING_REMOTE_UID](#SHARING-REMOTE-UID) | 包含正在共享的文件夹的 EntryID。 |
| [SHARING_REMOTE_USER](#SHARING-REMOTE-USER) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_REMOTE_VERSION](#SHARING-REMOTE-VERSION) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_RESPONSE_TIME](#SHARING-RESPONSE-TIME) | 包含共享请求的收件人发送共享响应的时间。 |
| [SHARING_RESPONSE_TYPE](#SHARING-RESPONSE-TYPE) | 包含共享请求的收件人所作响应的类型。 |
| [SHARING_ROAM_LOG](#SHARING-ROAM-LOG) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_START](#SHARING-START) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_STATUS](#SHARING-STATUS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_STOP](#SHARING-STOP) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_SYNC_FLAGS](#SHARING-SYNC-FLAGS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_SYNC_INTERVAL](#SHARING-SYNC-INTERVAL) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_TIME_TO_LIVE](#SHARING-TIME-TO-LIVE) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_TIME_TO_LIVE_AUTO](#SHARING-TIME-TO-LIVE-AUTO) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_WORKING_HOURS_DAYS](#SHARING-WORKING-HOURS-DAYS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_WORKING_HOURS_END](#SHARING-WORKING-HOURS-END) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_WORKING_HOURS_START](#SHARING-WORKING-HOURS-START) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SHARING_WORKING_HOURS_TIME_ZONE](#SHARING-WORKING-HOURS-TIME-ZONE) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [SIDE_EFFECTS](#SIDE-EFFECTS) | 指定客户端在用户执行某些用户界面操作（如删除消息）时如何处理 Message 对象。 |
| [SINGLE_BODY_I_CAL](#SINGLE-BODY-I-CAL) | 指示原始 MIME 消息仅包含单个 MIME 部分。 |
| [SLIDE_COUNT](#SLIDE-COUNT) | 指定附加到 Document 对象的文件中的幻灯片数量。 |
| [SMART_NO_ATTACH](#SMART-NO-ATTACH) | 指示 Message 对象是否没有面向最终用户可见的附件。 |
| [SMTP_ADDRESS](#SMTP-ADDRESS) | 包含 Message 对象的 SMTP 地址。 |
| [SORT_LOCALE_ID](#SORT-LOCALE-ID) | 包含区域标识符。 |
| [SOURCE_KEY](#SOURCE-KEY) | 包含一个值，该值包含此文件夹或消息的内部全局标识符 (GID)。 |
| [SPAM_ORIGINAL_FOLDER](#SPAM-ORIGINAL-FOLDER) | 指定消息在被过滤到垃圾邮件文件夹之前所在的文件夹。 |
| [SPOKEN_NAME](#SPOKEN-NAME) | 包含邮件用户姓名发音的录音。 |
| [SPOOLER_STATUS](#SPOOLER-STATUS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SPOUSE_NAME](#SPOUSE-NAME) | 包含邮件用户配偶/伴侣的姓名。 |
| [START_DATE](#START-DATE) | 包含 PidLidAppointmentStartWhole 属性 (section 2.29) 的值。 |
| [START_DATE_ETC](#START-DATE-ETC) | 包含默认保留期限以及用于计算 Message 对象年龄的起始日期。 |
| [START_RECURRENCE_DATE](#START-RECURRENCE-DATE) | 标识循环模式的开始日期。 |
| [START_RECURRENCE_TIME](#START-RECURRENCE-TIME) | 标识循环模式的开始时间。 |
| [STATE_OR_PROVINCE](#STATE-OR-PROVINCE) | 包含邮件用户的州或省的名称。 |
| [STATUS](#STATUS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STATUS_CODE](#STATUS-CODE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STATUS_STRING](#STATUS-STRING) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORAGE_LIMIT_INFORMATION](#STORAGE-LIMIT-INFORMATION) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORAGE_QUOTA_LIMIT](#STORAGE-QUOTA-LIMIT) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORE_ENTRY_ID](#STORE-ENTRY-ID) | 包含对象所在的邮件存储的唯一 EntryID。 |
| [STORE_OFFLINE](#STORE-OFFLINE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORE_PROVIDERS](#STORE-PROVIDERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORE_RECORD_KEY](#STORE-RECORD-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORE_SLOWLINK](#STORE-SLOWLINK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [STORE_STATE](#STORE-STATE) | 指示邮箱是否具有任何活动的搜索文件夹。 |
| [STORE_SUPPORT_MASK](#STORE-SUPPORT-MASK) | 指示 .msg 文件中的字符串属性是否为 Unicode 编码。 |
| [STREET_ADDRESS](#STREET-ADDRESS) | 包含邮件用户的街道地址。 |
| [SUBFOLDERS](#SUBFOLDERS) | 指定文件夹是否有子文件夹。 |
| [SUBJECT](#SUBJECT) | 指定附加到 Document 对象的文件的主题。 |
| [SUBJECT_IPM](#SUBJECT-IPM) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SUBJECT_PREFIX](#SUBJECT-PREFIX) | 包含消息主题的前缀。 |
| [SUBJECT_TRACE_INFO](#SUBJECT-TRACE-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SUBMIT_FLAGS](#SUBMIT-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SUPERSEDES](#SUPERSEDES) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SUPPLEMENTARY_INFO](#SUPPLEMENTARY-INFO) | 包含关于投递状态通知的补充信息，如 [RFC3464] 中所指定。 |
| [SURNAME](#SURNAME) | 包含邮件用户的姓氏。 |
| [SVR_GENERATING_QUOTA_MSG](#SVR-GENERATING-QUOTA-MSG) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SWAPPED_TO_DO_DATA](#SWAPPED-TO-DO-DATA) | 在支持发件人标记或发件人提醒时，包含标记的二级存储位置。 |
| [SWAPPED_TO_DO_STORE](#SWAPPED-TO-DO-STORE) | 当设置 PidTagSwappedToDoData 属性（第 2.1027 节）的值时，包含消息的 PidTagStoreEntryId 属性（第 2.1018 节）的值。 |
| [SYNCHRONIZE_FLAGS](#SYNCHRONIZE-FLAGS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [SYS_CONFIG_FOLDER_ENTRYID](#SYS-CONFIG-FOLDER-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TAG_EXCEPTION_REPLACE_TIME](#TAG-EXCEPTION-REPLACE-TIME) | 指示原始的日期和时间（UTC），即如果不是异常，循环模式中的实例本应发生的时间。 |
| [TAG_HTML](#TAG-HTML) | 包含 HTML 格式的邮件正文文本。 |
| [TAG_LOCATION](#TAG-LOCATION) | 包含邮件用户的位置。 |
| [TAG_SUBJECT](#TAG-SUBJECT) | 包含电子邮件的主题。 |
| [TAG_TITLE](#TAG-TITLE) | 包含邮件用户的职务。 |
| [TARGET_ENTRY_ID](#TARGET-ENTRY-ID) | 包含正在提交优化的 Message 对象的消息 ID（[MS- OXOMSG] 第 3.2.4.4 节）。 |
| [TASK_ACCEPTANCE_STATE](#TASK-ACCEPTANCE-STATE) | 指示任务的接受状态。 |
| [TASK_ACCEPTED](#TASK-ACCEPTED) | 指示任务受让人是否已回复此 Task 对象的任务请求。 |
| [TASK_ACTUAL_EFFORT](#TASK-ACTUAL-EFFORT) | 指示用户实际在任务上花费的分钟数。 |
| [TASK_ASSIGNER](#TASK-ASSIGNER) | 指定最后分配任务的用户的名称。 |
| [TASK_ASSIGNERS](#TASK-ASSIGNERS) | 包含一系列条目，每个条目代表一个任务分配者。 |
| [TASK_COMPLETE](#TASK-COMPLETE) | 指示任务已完成。 |
| [TASK_CUSTOM_FLAGS](#TASK-CUSTOM-FLAGS) | 客户端可以设置此属性，但它对任务相关对象协议没有影响，服务器会忽略它。 |
| [TASK_DATE_COMPLETED](#TASK-DATE-COMPLETED) | 指定用户完成任务工作的日期。 |
| [TASK_DEAD_OCCURRENCE](#TASK-DEAD-OCCURRENCE) | 指示是否仍有新实例待生成。 |
| [TASK_DUE_DATE](#TASK-DUE-DATE) | 指定用户期望任务工作完成的日期。 |
| [TASK_ESTIMATED_EFFORT](#TASK-ESTIMATED-EFFORT) | 指示用户期望在任务上工作的分钟数。 |
| [TASK_F_CREATOR](#TASK-F-CREATOR) | 指示该 Task 对象最初是由当前用户或用户代理的操作创建的，而不是通过任务请求的处理创建的。 |
| [TASK_F_FIX_OFFLINE](#TASK-F-FIX-OFFLINE) | 指示 PidLidTaskOwner 属性（第 2.328 节）的准确性。 |
| [TASK_F_RECURRING](#TASK-F-RECURRING) | 指示任务是否包含重复模式。 |
| [TASK_GLOBAL_ID](#TASK-GLOBAL-ID) | 包含此任务的唯一 GUID，用于在收到任务响应或任务更新时定位现有任务。 |
| [TASK_HISTORY](#TASK-HISTORY) | 指示对 Task 对象最近所做更改的类型。 |
| [TASK_LAST_DELEGATE](#TASK-LAST-DELEGATE) | 包含最近一次分配任务的用户名称，或最近一次被分配任务的用户名称。 |
| [TASK_LAST_UPDATE](#TASK-LAST-UPDATE) | 包含对 Task 对象所做的最近一次更改的日期和时间。 |
| [TASK_LAST_USER](#TASK-LAST-USER) | 包含最近一次成为任务所有者的用户名称。 |
| [TASK_MODE](#TASK-MODE) | 指定嵌入的 Task 对象的分配状态。 |
| [TASK_MULTIPLE_RECIPIENTS](#TASK-MULTIPLE-RECIPIENTS) | 提供有关 Task 对象收件人的优化提示。 |
| [TASK_NO_COMPUTE](#TASK-NO-COMPUTE) | 未使用。 |
| [TASK_ORDINAL](#TASK-ORDINAL) | 提供对 Task 对象自定义排序的辅助。 |
| [TASK_OWNER](#TASK-OWNER) | 包含任务所有者的名称。 |
| [TASK_OWNERSHIP](#TASK-OWNERSHIP) | 指示当前用户相对于 Task 对象的角色。 |
| [TASK_RECURRENCE](#TASK-RECURRENCE) | 包含提供关于循环任务信息的 RecurrencePattern 结构。 |
| [TASK_RESET_REMINDER](#TASK-RESET-REMINDER) | 指示即使 PidLidReminderSet 属性（第 2.222 节）的值为 0x00，循环任务的未来实例是否需要提醒。 |
| [TASK_ROLE](#TASK-ROLE) | 未使用。 |
| [TASK_START_DATE](#TASK-START-DATE) | 指定用户期望任务工作开始的日期。 |
| [TASK_STATE](#TASK-STATE) | 指示 Task 对象当前的分配状态。 |
| [TASK_STATUS](#TASK-STATUS) | 指定任务的状态。 |
| [TASK_STATUS_ON_COMPLETE](#TASK-STATUS-ON-COMPLETE) | 指示是否已请求任务受让人在完成分配的任务后发送电子邮件更新。 |
| [TASK_UPDATES](#TASK-UPDATES) | 指示是否已请求任务受让人在分配的 Task 对象更改时发送任务更新。 |
| [TASK_VERSION](#TASK-VERSION) | 指示哪个副本是 Task 对象的最新更新。 |
| [TEAM_TASK](#TEAM-TASK) | 此属性由客户端设置，但服务器会忽略。 |
| [TELECOMMUNICATIONS_DEVICE_FOR_DEAF_TELEPHONE_NUMBER](#TELECOMMUNICATIONS-DEVICE-FOR-DEAF-TELEPHONE-NUMBER) | 包含邮件用户的聋人电信设备（TTY/TDD）电话号码。 |
| [TELEX_NUMBER](#TELEX-NUMBER) | 包含邮件用户的电传号码。 |
| [TEMPLATE](#TEMPLATE) | 指定附加到 Document 对象的文件模板。 |
| [TEMPLATEID](#TEMPLATEID) | 包含 PidTagEntryId 属性（第 2.674 节）的值，以永久条目 ID 格式表示。 |
| [TEMPLATE_DATA](#TEMPLATE-DATA) | 描述用于检索通讯簿信息的模板中使用的控件。 |
| [TEST_LINE_SPEED](#TEST-LINE-SPEED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TEXT_ATTACHMENT_CHARSET](#TEXT-ATTACHMENT-CHARSET) | 指定通过 MIME 接收的内容类型为 text 的附件的字符集。 |
| [THUMBNAIL](#THUMBNAIL) | 指定表示文档缩略图的数据信息。 |
| [THUMBNAIL_PHOTO](#THUMBNAIL-PHOTO) | 包含邮件用户的 .jpg 格式照片。 |
| [TIME_ZONE](#TIME-ZONE) | 指定关于循环会议时区的信息。 |
| [TIME_ZONE_DESCRIPTION](#TIME-ZONE-DESCRIPTION) | 指定由 PidLidTimeZoneStruct 属性（第 2.342 节）中的数据表示的时区的人类可读描述。 |
| [TIME_ZONE_STRUCT](#TIME-ZONE-STRUCT) | 指定循环会议的时区信息。 |
| [TITLE](#TITLE) | 指定附加到 Document 对象的文件标题。 |
| [TNEF_CORRELATION_KEY](#TNEF-CORRELATION-KEY) | 包含将传输中性封装格式 (TNEF) 附件与消息关联的值。 |
| [TO_ATTENDEES_STRING](#TO-ATTENDEES-STRING) | 包含所有可发送且也是必需与会者的列表。 |
| [TO_DO_ITEM_FLAGS](#TO-DO-ITEM-FLAGS) | 包含与对象关联的标志。 |
| [TO_DO_ORDINAL_DATE](#TO-DO-ORDINAL-DATE) | 包含以 UTC 为单位的当前时间，用于确定合并待办事项列表中对象的排序顺序。 |
| [TO_DO_SUB_ORDINAL](#TO-DO-SUB-ORDINAL) | 包含在使用 PidLidToDoOrdinalDate 属性（第 2.344 节）对对象进行排序时用于打破平局的数字 0 到 9。 |
| [TO_DO_TITLE](#TO-DO-TITLE) | 包含用户可指定的文本，用于在合并待办事项列表中标识此 Message 对象。 |
| [TRACE_INFO](#TRACE-INFO) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TRANSFER_ENABLED](#TRANSFER-ENABLED) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TRANSMITTABLE_DISPLAY_NAME](#TRANSMITTABLE-DISPLAY-NAME) | 包含随消息传输的地址簿对象的显示名称。 |
| [TRANSPORT_KEY](#TRANSPORT-KEY) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TRANSPORT_MESSAGE_HEADERS](#TRANSPORT-MESSAGE-HEADERS) | 包含电子邮件的传输特定消息信封信息。 |
| [TRANSPORT_PROVIDERS](#TRANSPORT-PROVIDERS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TRANSPORT_STATUS](#TRANSPORT-STATUS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [TRUST_SENDER](#TRUST-SENDER) | 指定关联的消息是否通过受信任的传输通道递送。 |
| [TYPE_OF_MTS_USER](#TYPE-OF-MTS-USER) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [USER_CERTIFICATE](#USER-CERTIFICATE) | 包含用于消息用户的 ASN.1 身份验证证书。 |
| [USER_ENTRY_ID](#USER-ENTRY-ID) | 已登录公共文件夹的用户的地址簿 EntryID。 |
| [USER_NAME](#USER-NAME) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [USER_X_509_CERTIFICATE](#USER-X-509-CERTIFICATE) | 包含邮件用户的证书列表。 |
| [USE_TNEF](#USE-TNEF) | 指定在将消息从 TNEF 转换为 MIME 或 SMTP 格式时，是否在消息中包含传输中性封装格式 (TNEF)。 |
| [VALID_FLAG_STRING_PROOF](#VALID-FLAG-STRING-PROOF) | 在修改 PidLidFlagRequest 属性（第 2.136 节）时，包含 PidTagMessageDeliveryTime 属性（第 2.780 节）的值。 |
| [VALID_FOLDER_MASK](#VALID-FOLDER-MASK) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [VERB_RESPONSE](#VERB-RESPONSE) | 指定受访者已选择的投票选项。 |
| [VERB_STREAM](#VERB-STREAM) | 指定用户可以对该消息作出的投票响应。 |
| [VIEWS_ENTRYID](#VIEWS-ENTRYID) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [VIEW_DESCRIPTOR_BINARY](#VIEW-DESCRIPTOR-BINARY) | 包含视图定义。 |
| [VIEW_DESCRIPTOR_NAME](#VIEW-DESCRIPTOR-NAME) | 区域：MessageClassDefinedTransmittable 标准名称：PidTagViewDescriptorName 替代名称：PR\_VD\_NAME, PR\_VD\_NAME\_W |
| [VIEW_DESCRIPTOR_STRINGS](#VIEW-DESCRIPTOR-STRINGS) | 以字符串格式包含视图定义。 |
| [VIEW_DESCRIPTOR_VERSION](#VIEW-DESCRIPTOR-VERSION) | 包含视图描述符版本。 |
| [VOICE_MESSAGE_ATTACHMENT_ORDER](#VOICE-MESSAGE-ATTACHMENT-ORDER) | 包含音频文件附件的文件名列表，这些附件将在消息中播放。 |
| [VOICE_MESSAGE_DURATION](#VOICE-MESSAGE-DURATION) | 指定附件音频消息的长度（秒）。 |
| [VOICE_MESSAGE_SENDER_NAME](#VOICE-MESSAGE-SENDER-NAME) | 指定留下附件语音消息的来电者姓名，由语音网络的来电显示系统提供。 |
| [WEDDING_ANNIVERSARY](#WEDDING-ANNIVERSARY) | 包含邮件用户的结婚纪念日期。 |
| [WEDDING_ANNIVERSARY_LOCAL](#WEDDING-ANNIVERSARY-LOCAL) | 指定联系人的结婚纪念日，时间为客户端本地时区的午夜，并且保存时不进行任何时区转换。 |
| [WEEK_INTERVAL](#WEEK-INTERVAL) | 标识每次会议之间的周数。 |
| [WHERE](#WHERE) | 包含关联会议对象的 PidLidLocation 属性（第 2.159 节）的值。 |
| [WLINK_ADDRESS_BOOK_EID](#WLINK-ADDRESS-BOOK-EID) | 指定文件夹所属用户的 PidTagEntryId 属性（第 2.674 节）的值。 |
| [WLINK_ADDRESS_BOOK_STORE_EID](#WLINK-ADDRESS-BOOK-STORE-EID) | 指定当前用户（非文件夹所有者）的 PidTagStoreEntryId 属性（第 2.1018 节）的值。 |
| [WLINK_CALENDAR_COLOR](#WLINK-CALENDAR-COLOR) | 指定日历的背景颜色。 |
| [WLINK_CLIENT_ID](#WLINK-CLIENT-ID) | 指定客户端 ID，允许客户端通过相等性测试判断快捷方式是否在当前机器/用户上创建。 |
| [WLINK_ENTRY_ID](#WLINK-ENTRY-ID) | 指定快捷方式指向的文件夹的 EntryID。 |
| [WLINK_FLAGS](#WLINK-FLAGS) | 指定与快捷方式关联的条件。 |
| [WLINK_FOLDER_TYPE](#WLINK-FOLDER-TYPE) | 指定快捷方式指向的文件夹类型。 |
| [WLINK_GROUP_CLSID](#WLINK-GROUP-CLSID) | 指定与快捷方式关联的组标题的 PidTagWlinkGroupHeaderID 属性（第 2.1060 节）的值。 |
| [WLINK_GROUP_HEADER_ID](#WLINK-GROUP-HEADER-ID) | 指定用于分组其他导航快捷方式的导航快捷方式的 ID。 |
| [WLINK_GROUP_NAME](#WLINK-GROUP-NAME) | 指定与快捷方式关联的组标题的 PidTagNormalizedSubject（第 2.803 节）的值。 |
| [WLINK_ORDINAL](#WLINK-ORDINAL) | 指定用于按字典顺序对快捷方式进行排序的可变长度二进制属性。 |
| [WLINK_RECORD_KEY](#WLINK-RECORD-KEY) | 指定快捷方式指向的文件夹的 PidTagRecordKey 属性（第 2.901 节）的值。 |
| [WLINK_RO_GROUP_TYPE](#WLINK-RO-GROUP-TYPE) | 指定组标题的类型。 |
| [WLINK_SAVE_STAMP](#WLINK-SAVE-STAMP) | 指定一个整数，使客户端能够高度概率地判断导航快捷方式是否由当前客户端会话保存。 |
| [WLINK_SECTION](#WLINK-SECTION) | 指定快捷方式应被分组的章节。 |
| [WLINK_STORE_ENTRY_ID](#WLINK-STORE-ENTRY-ID) | 指定快捷方式指向的文件夹的 PidTagStoreEntryId 属性（第 2.1018 节）的值。 |
| [WLINK_TYPE](#WLINK-TYPE) | 指定导航快捷方式的类型。 |
| [WORD_COUNT](#WORD-COUNT) | 指定附加到 Document 对象的文件的字数。 |
| [WORK_ADDRESS](#WORK-ADDRESS) | 指定联系人的工作地址的完整地址。 |
| [WORK_ADDRESS_CITY](#WORK-ADDRESS-CITY) | 指定联系人的工作地址的城市或地区部分。 |
| [WORK_ADDRESS_COUNTRY](#WORK-ADDRESS-COUNTRY) | 指定联系人的工作地址的国家或地区部分。 |
| [WORK_ADDRESS_COUNTRY_CODE](#WORK-ADDRESS-COUNTRY-CODE) | 指定联系人的工作地址的国家代码部分。 |
| [WORK_ADDRESS_POSTAL_CODE](#WORK-ADDRESS-POSTAL-CODE) | 指定联系人的工作地址的邮政编码（ZIP 码）部分。 |
| [WORK_ADDRESS_POST_OFFICE_BOX](#WORK-ADDRESS-POST-OFFICE-BOX) | 指定联系人的工作地址的邮政信箱部分。 |
| [WORK_ADDRESS_STATE](#WORK-ADDRESS-STATE) | 指定联系人的工作地址的州或省份部分。 |
| [WORK_ADDRESS_STREET](#WORK-ADDRESS-STREET) | 指定联系人的工作地址的街道部分。 |
| [X4_00_CONTENT_TYPE](#X4-00-CONTENT-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [X4_00_DEFERRED_DELIVERY_CANCEL](#X4-00-DEFERRED-DELIVERY-CANCEL) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [X4_00_ENVELOPE_TYPE](#X4-00-ENVELOPE-TYPE) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [XPOS](#XPOS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
| [X_CALL_ID](#X-CALL-ID) | 包含与电话呼叫关联的唯一标识符。 |
| [X_FAX_NUMBER_OF_PAGES](#X-FAX-NUMBER-OF-PAGES) | 指定作为传真消息的附件中包含的离散页数。 |
| [X_REQUIRE_PROTECTED_PLAY_ON_PHONE](#X-REQUIRE-PROTECTED-PLAY-ON-PHONE) | 指示客户端仅在手机上呈现该消息。 |
| [X_SENDER_TELEPHONE_NUMBER](#X-SENDER-TELEPHONE-NUMBER) | 包含与语音邮件关联的呼叫者的电话号码。 |
| [X_SHARING_BROWSE_URL](#X-SHARING-BROWSE-URL) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [X_SHARING_CAPABILITIES](#X-SHARING-CAPABILITIES) | 包含 PidLidSharingCapabilities 属性值的字符串表示（第 2.237 节）。 |
| [X_SHARING_CONFIG_URL](#X-SHARING-CONFIG-URL) | 包含与 PidLidSharingConfigurationUrl 属性相同的值（第 2.238 节）。 |
| [X_SHARING_EXENDED_CAPS](#X-SHARING-EXENDED-CAPS) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [X_SHARING_FLAVOR](#X-SHARING-FLAVOR) | 包含 PidLidSharingFlavor 属性值的十六进制字符串表示（第 2.245 节）。 |
| [X_SHARING_INSTANCE_GUID](#X-SHARING-INSTANCE-GUID) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [X_SHARING_LOCAL_TYPE](#X-SHARING-LOCAL-TYPE) | 包含与 PidLidSharingLocalType 属性 (section 2.259) 相同的值。 |
| [X_SHARING_PROVIDER_GUID](#X-SHARING-PROVIDER-GUID) | 包含 PidLidSharingProviderGuid 属性值的十六进制字符串表示（第 2.266 节）。 |
| [X_SHARING_PROVIDER_NAME](#X-SHARING-PROVIDER-NAME) | 包含与 PidLidSharingProviderName 属性相同的值（第 2.267 节）。 |
| [X_SHARING_PROVIDER_URL](#X-SHARING-PROVIDER-URL) | 包含与 PidLidSharingProviderUrl 属性相同的值（第 2.268 节）。 |
| [X_SHARING_REMOTE_NAME](#X-SHARING-REMOTE-NAME) | 包含与 PidLidSharingRemoteName 属性相同的值（第 2.277 节）。 |
| [X_SHARING_REMOTE_PATH](#X-SHARING-REMOTE-PATH) | 包含一个无论客户端生成何种值服务器都会忽略的值。 |
| [X_SHARING_REMOTE_STORE_UID](#X-SHARING-REMOTE-STORE-UID) | 包含与 PidLidSharingRemoteStoreUid 属性相同的值（第 2.282 节）。 |
| [X_SHARING_REMOTE_TYPE](#X-SHARING-REMOTE-TYPE) | 包含与 PidLidSharingRemoteType 属性相同的值（第 2.281 节）。 |
| [X_SHARING_REMOTE_UID](#X-SHARING-REMOTE-UID) | 包含与 PidLidSharingRemoteUid 属性相同的值（第 2.282 节）。 |
| [X_VOICE_MESSAGE_ATTACHMENT_ORDER](#X-VOICE-MESSAGE-ATTACHMENT-ORDER) | 包含音频文件附件名称的列表，这些附件将在消息中播放，顺序为相反顺序。 |
| [X_VOICE_MESSAGE_DURATION](#X-VOICE-MESSAGE-DURATION) | 指定附件音频消息的长度（秒）。 |
| [X_VOICE_MESSAGE_SENDER_NAME](#X-VOICE-MESSAGE-SENDER-NAME) | 包含留下附加语音邮件的来电者姓名，由语音网络的来电显示系统提供。 |
| [YEAR_INTERVAL](#YEAR-INTERVAL) | 指示约会或会议的年度间隔。 |
| [YOMI_COMPANY_NAME](#YOMI-COMPANY-NAME) | 指定联系人的公司名称的音标发音。 |
| [YOMI_FIRST_NAME](#YOMI-FIRST-NAME) | 指定联系人名字的音标发音。 |
| [YOMI_LAST_NAME](#YOMI-LAST-NAME) | 指定联系人姓氏的音标发音。 |
| [YPOS](#YPOS) | Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [add(PropertyDescriptor item)](#add-com.aspose.email.PropertyDescriptor-) | 列表为只读。 |
| [clear()](#clear--) | 列表为只读。 |
| [contains(PropertyDescriptor item)](#contains-com.aspose.email.PropertyDescriptor-) | 确定 System.Collections.Generic.ICollection 是否包含特定值。 |
| [copyTo(PropertyDescriptor[] array, int arrayIndex)](#copyTo-com.aspose.email.PropertyDescriptor---int-) | 列表为只读。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [find(System.Guid[] propertySets)](#find-com.aspose.ms.System.Guid...-) | 根据其 PropertySet 在列表中查找属性 |
| [find(int id)](#find-int-) | 在列表中查找 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 属性 |
| [find(int id, int type)](#find-int-int-) | 在列表中查找 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 属性 |
| [find(String name)](#find-java.lang.String-) | 在列表中查找具有指定名称的属性 |
| [find(String name, int type, UUID propertySet)](#find-java.lang.String-int-java.util.UUID-) | 根据所需参数在列表中查找 [PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) 属性 |
| [find(String name, UUID propertySet)](#find-java.lang.String-java.util.UUID-) | 根据所需参数在列表中查找 [PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) 属性。这是一个简化的搜索操作，不进行数据类型比较。 |
| [find(long tag)](#find-long-) | 在列表中查找 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 属性 |
| [find(long lid, int type, UUID propertySet)](#find-long-int-java.util.UUID-) | 根据所需参数在列表中查找 [PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) 属性 |
| [find(long lid, UUID propertySet)](#find-long-java.util.UUID-) | 根据所需参数在列表中查找 [PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) 属性。这是一个简化的搜索操作，不进行数据类型比较。 |
| [findOrGetCurrent(PropertyDescriptor item)](#findOrGetCurrent-com.aspose.email.PropertyDescriptor-) | 在列表中查找具有规范名称的属性 |
| [getClass()](#getClass--) |  |
| [getDefaultValues()](#getDefaultValues--) | 获取包含所有属性的 PropertyList。 |
| [getValues()](#getValues--) | 获取包含所有属性的 PropertyList。 |
| [get_Item(int index)](#get-Item-int-) | 获取指定索引处的元素。 |
| [hashCode()](#hashCode--) |  |
| [indexOf(PropertyDescriptor item)](#indexOf-com.aspose.email.PropertyDescriptor-) | 确定 System.Collections.Generic.IList 中特定项的索引。 |
| [indexOf(String name)](#indexOf-java.lang.String-) | 确定 System.Collections.Generic.IList 中特定项的索引。 |
| [insert(int index, PropertyDescriptor item)](#insert-int-com.aspose.email.PropertyDescriptor-) | 列表为只读。 |
| [isReadOnly()](#isReadOnly--) | 如果 System.Collections.Generic.ICollection 为只读，则为 true；否则为 false。 |
| [iterator()](#iterator--) | 返回一个遍历集合的枚举器。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [remove(PropertyDescriptor item)](#remove-com.aspose.email.PropertyDescriptor-) | 列表为只读。 |
| [removeAt(int index)](#removeAt-int-) | 列表为只读。 |
| [set_Item(int index, PropertyDescriptor value)](#set-Item-int-com.aspose.email.PropertyDescriptor-) | 获取指定索引处的元素。 |
| [size()](#size--) | 获取 System.Collections.Generic.ICollection 中包含的元素数量。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ABSTRACT {#ABSTRACT}
```
public static final PidTagPropertyDescriptor ABSTRACT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ABSTRACT

### AB_DEFAULT_DIR {#AB-DEFAULT-DIR}
```
public static final PidTagPropertyDescriptor AB_DEFAULT_DIR
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_AB\_DEFAULT\_DIR

### AB_DEFAULT_PAB {#AB-DEFAULT-PAB}
```
public static final PidTagPropertyDescriptor AB_DEFAULT_PAB
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_AB\_DEFAULT\_PAB

### AB_PROVIDERS {#AB-PROVIDERS}
```
public static final PidTagPropertyDescriptor AB_PROVIDERS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_AB\_PROVIDERS

### AB_PROVIDER_ID {#AB-PROVIDER-ID}
```
public static final PidTagPropertyDescriptor AB_PROVIDER_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_AB\_PROVIDER\_ID

### AB_SEARCH_PATH {#AB-SEARCH-PATH}
```
public static final PidTagPropertyDescriptor AB_SEARCH_PATH
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_AB\_SEARCH\_PATH

### AB_SEARCH_PATH_UPDATE {#AB-SEARCH-PATH-UPDATE}
```
public static final PidTagPropertyDescriptor AB_SEARCH_PATH_UPDATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_AB\_SEARCH\_PATH\_UPDATE

### ACCEPT_LANGUAGE {#ACCEPT-LANGUAGE}
```
public static final PidNamePropertyDescriptor ACCEPT_LANGUAGE
```


包含 MIME Accept-Language 标头的值。区域: Email 标准名称: PidNameAcceptLanguage 替代名称: AcceptLanguage

### ACCESS {#ACCESS}
```
public static final PidTagPropertyDescriptor ACCESS
```


指示对象对客户端可用的操作。区域: Access Control Properties 标准名称: PidTagAccess 替代名称: PR\_ACCESS, ptagAccess

### ACCESS_CONTROL_LIST_DATA {#ACCESS-CONTROL-LIST-DATA}
```
public static final PidTagPropertyDescriptor ACCESS_CONTROL_LIST_DATA
```


包含文件夹的权限列表。区域: Access Control Properties 标准名称: PidTagAccessControlListData 替代名称: PR\_ACL\_DATA, ptagACLData

### ACCESS_LEVEL {#ACCESS-LEVEL}
```
public static final PidTagPropertyDescriptor ACCESS_LEVEL
```


指示客户端对对象的访问级别。区域: Access Control Properties 标准名称: PidTagAccessLevel 替代名称: PR\_ACCESS\_LEVEL, ptagAccessLevel

### ACCOUNT {#ACCOUNT}
```
public static final PidTagPropertyDescriptor ACCOUNT
```


包含地址簿对象的别名，即可用于标识该对象的替代名称。区域: Address Book 标准名称: PidTagAccount 替代名称: PR\_ACCOUNT, PR\_ACCOUNT\_A, PR\_ACCOUNT\_W, urn:schemas:contacts:account

### ACTIVE_USER_ENTRYID {#ACTIVE-USER-ENTRYID}
```
public static final PidTagPropertyDescriptor ACTIVE_USER_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称: 替代名称: PR\_ACTIVE\_USER\_ENTRYID

### ADDITIONAL_REN_ENTRY_IDS {#ADDITIONAL-REN-ENTRY-IDS}
```
public static final PidTagPropertyDescriptor ADDITIONAL_REN_ENTRY_IDS
```


包含与冲突、同步问题、本地故障、服务器故障、垃圾邮件和垃圾信息相关的多个特殊文件夹的索引条目 ID。区域: Outlook Application 标准名称: PidTagAdditionalRenEntryIds 替代名称: PR\_ADDITIONAL\_REN\_ENTRYIDS, ptagAdditionalRenEntryIds

### ADDITIONAL_REN_ENTRY_IDS_EX {#ADDITIONAL-REN-ENTRY-IDS-EX}
```
public static final PidTagPropertyDescriptor ADDITIONAL_REN_ENTRY_IDS_EX
```


包含指定多个特殊文件夹 EntryID 的块数组。区域: Outlook Application 标准名称: PidTagAdditionalRenEntryIdsEx 替代名称: PR\_ADDITIONAL\_REN\_ENTRYIDS\_EX, ptagAdditionalRenEntryIdsEx

### ADDRBOOK_FOR_LOCAL_SITE_ENTRYID {#ADDRBOOK-FOR-LOCAL-SITE-ENTRYID}
```
public static final PidTagPropertyDescriptor ADDRBOOK_FOR_LOCAL_SITE_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称: 替代名称: PR\_ADDRBOOK\_FOR\_LOCAL\_SITE\_ENTRYID

### ADDRESS_BOOK_AUTHORIZED_SENDERS {#ADDRESS-BOOK-AUTHORIZED-SENDERS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_AUTHORIZED_SENDERS
```


指示收件人是否存在投递限制。区域: Address Book 标准名称: PidTagAddressBookAuthorizedSenders 替代名称: PR\_EMS\_AB\_AUTH\_ORIG

### ADDRESS_BOOK_CONTAINER_ID {#ADDRESS-BOOK-CONTAINER-ID}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_CONTAINER_ID
```


包含 NSPI 服务器上容器的 ID。区域: Address Book 标准名称: PidTagAddressBookContainerId 替代名称: PR\_EMS\_AB\_CONTAINERID

### ADDRESS_BOOK_DELIVERY_CONTENT_LENGTH {#ADDRESS-BOOK-DELIVERY-CONTENT-LENGTH}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DELIVERY_CONTENT_LENGTH
```


指定收件人可接收的消息的最大大小（字节）。区域: Address Book 标准名称: PidTagAddressBookDeliveryContentLength 替代名称: PR\_EMS\_AB\_DELIV\_CONT\_LENGTH

### ADDRESS_BOOK_DISPLAY_NAME {#ADDRESS-BOOK-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISPLAY_NAME
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称: 替代名称: PR\_ADDRESS\_BOOK\_DISPLAY\_NAME

### ADDRESS_BOOK_DISPLAY_NAME_PRINTABLE {#ADDRESS-BOOK-DISPLAY-NAME-PRINTABLE}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISPLAY_NAME_PRINTABLE
```


包含显示名称的可打印字符串版本。区域: Address Book 标准名称: PidTagAddressBookDisplayNamePrintable 替代名称: PR\_EMS\_AB\_DISPLAY\_NAME\_PRINTABLE, ptagSimpleDisplayName

### ADDRESS_BOOK_DISPLAY_TYPE_EXTENDED {#ADDRESS-BOOK-DISPLAY-TYPE-EXTENDED}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISPLAY_TYPE_EXTENDED
```


包含指示如何在表格中或在消息的收件人列表中显示地址簿对象的值。区域: Address Book 标准名称: PidTagAddressBookDisplayTypeExtended 替代名称: PR\_EMS\_AB\_DISPLAY\_TYPE\_EX

### ADDRESS_BOOK_DISTRIBUTION_LIST_EXTERNAL_MEMBER_COUNT {#ADDRESS-BOOK-DISTRIBUTION-LIST-EXTERNAL-MEMBER-COUNT}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISTRIBUTION_LIST_EXTERNAL_MEMBER_COUNT
```


包含分发列表中外部收件人的数量。区域: Address Book 标准名称: PidTagAddressBookDistributionListExternalMemberCount 替代名称: PR\_EMS\_AB\_DL\_EXTERNAL\_MEMBER\_COUNT

### ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_COUNT {#ADDRESS-BOOK-DISTRIBUTION-LIST-MEMBER-COUNT}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_COUNT
```


包含分发列表中收件人的总数。区域: Address Book 标准名称: PidTagAddressBookDistributionListMemberCount 替代名称: PR\_EMS\_AB\_DL\_TOTAL\_MEMBER\_COUNT

### ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_ACCEPTED {#ADDRESS-BOOK-DISTRIBUTION-LIST-MEMBER-SUBMIT-ACCEPTED}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_ACCEPTED
```


指示收件人存在投递限制。区域: Address Book 标准名称: PidTagAddressBookDistributionListMemberSubmitAccepted 替代名称: PR\_EMS\_AB\_DL\_MEM\_SUBMIT\_PERMS\_BL\_O

### ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_REJECTED {#ADDRESS-BOOK-DISTRIBUTION-LIST-MEMBER-SUBMIT-REJECTED}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISTRIBUTION_LIST_MEMBER_SUBMIT_REJECTED
```


指示收件人存在投递限制。区域: Address Book 标准名称: PidTagAddressBookDistributionListMemberSubmitRejected 替代名称: PR\_EMS\_AB\_DL\_MEM\_SUBMIT\_PERMS

### ADDRESS_BOOK_DISTRIBUTION_LIST_REJECT_MESSAGES_FROM_DL_MEMBERS {#ADDRESS-BOOK-DISTRIBUTION-LIST-REJECT-MESSAGES-FROM-DL-MEMBERS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_DISTRIBUTION_LIST_REJECT_MESSAGES_FROM_DL_MEMBERS
```


指示收件人存在投递限制。区域: Address book 标准名称: PidTagAddressBookDistributionListRejectMessagesFromDLMembers 替代名称: PR\_EMS\_AB\_DL\_MEM\_REJECT\_PERMS

### ADDRESS_BOOK_ENTRY_ID {#ADDRESS-BOOK-ENTRY-ID}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_ENTRY_ID
```


包含指向公共文件夹的目录对象的名称服务 EntryID。区域: Address Book 标准名称: PidTagAddressBookEntryId 替代名称: PR\_ADDRESS\_BOOK\_ENTRYID, ptagAddressBookEntryId

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_1 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-1}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_1
```


包含由修改显示模板的组织定义并填充的自定义值。区域: Address Book 标准名称: PidTagAddressBookExtensionAttribute1 替代名称: PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_1, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_1\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_1\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_10 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-10}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_10
```


包含由修改显示模板的组织定义并填充的自定义值。区域: Address Book 标准名称: PidTagAddressBookExtensionAttribute10 替代名称: PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_10, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_10\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_10\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_11 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-11}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_11
```


包含由修改显示模板的组织定义并填充的自定义值。区域: Address Book 标准名称: PidTagAddressBookExtensionAttribute11 替代名称: PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_11, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_11\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_11\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_12 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-12}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_12
```


包含由修改显示模板的组织定义并填充的自定义值。区域: Address Book 标准名称: PidTagAddressBookExtensionAttribute12 替代名称: PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_12, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_12\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_12\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_13 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-13}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_13
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute13 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_13, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_13\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_13\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_14 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-14}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_14
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute14 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_14, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_14\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_14\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_15 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-15}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_15
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute15 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_15, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_15\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_15\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_2 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-2}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_2
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute2 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_2, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_2\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_2\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_3 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-3}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_3
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute3 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_3, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_3\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_3\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_4 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-4}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_4
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute4 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_4, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_4\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_4\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_5 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-5}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_5
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute5 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_5, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_5\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_5\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_6 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-6}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_6
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute6 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_6, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_6\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_6\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_7 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-7}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_7
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute7 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_7, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_7\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_7\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_8 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-8}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_8
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute8 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_8, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_8\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_8\_W

### ADDRESS_BOOK_EXTENSION_ATTRIBUTE_9 {#ADDRESS-BOOK-EXTENSION-ATTRIBUTE-9}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_EXTENSION_ATTRIBUTE_9
```


包含由修改显示模板的组织定义并填充的自定义值。区域：地址簿 标准名称：PidTagAddressBookExtensionAttribute9 替代名称：PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_9, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_9\_A, PR\_EMS\_AB\_EXTENSION\_ATTRIBUTE\_9\_W

### ADDRESS_BOOK_FOLDER_PATHNAME {#ADDRESS-BOOK-FOLDER-PATHNAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_FOLDER_PATHNAME
```


此属性已弃用，应予以忽略。区域：地址簿 标准名称：PidTagAddressBookFolderPathname 替代名称：PR\_EMS\_AB\_FOLDER\_PATHNAME, PR\_EMS\_AB\_FOLDER\_PATHNAME\_A, PR\_EMS\_AB\_FOLDER\_PATHNAME\_W

### ADDRESS_BOOK_HIERARCHICAL_CHILD_DEPARTMENTS {#ADDRESS-BOOK-HIERARCHICAL-CHILD-DEPARTMENTS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HIERARCHICAL_CHILD_DEPARTMENTS
```


包含部门层级结构中的子部门。区域：地址簿 标准名称：PidTagAddressBookHierarchicalChildDepartments 替代名称：PR\_EMS\_AB\_HAB\_CHILD\_DEPARTMENTS

### ADDRESS_BOOK_HIERARCHICAL_DEPARTMENT_MEMBERS {#ADDRESS-BOOK-HIERARCHICAL-DEPARTMENT-MEMBERS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HIERARCHICAL_DEPARTMENT_MEMBERS
```


包含属于此部门的所有邮件用户。区域：地址簿 标准名称：PidTagAddressBookHierarchicalDepartmentMembers 替代名称：PR\_EMS\_AB\_HAB\_DEPARTMENT\_MEMBERS

### ADDRESS_BOOK_HIERARCHICAL_IS_HIERARCHICAL_GROUP {#ADDRESS-BOOK-HIERARCHICAL-IS-HIERARCHICAL-GROUP}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HIERARCHICAL_IS_HIERARCHICAL_GROUP
```


指示该分发列表是否代表部门组。区域：地址簿 标准名称：PidTagAddressBookHierarchicalIsHierarchicalGroup 替代名称：PR\_EMS\_AB\_HAB\_IS\_HIERARCHICAL\_GROUP, PR\_EMS\_AB\_IS\_ORGANIZATIONAL

### ADDRESS_BOOK_HIERARCHICAL_PARENT_DEPARTMENT {#ADDRESS-BOOK-HIERARCHICAL-PARENT-DEPARTMENT}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HIERARCHICAL_PARENT_DEPARTMENT
```


包含此部门所属的所有上级部门。区域：地址簿 标准名称：PidTagAddressBookHierarchicalParentDepartment 替代名称：PR\_EMS\_AB\_HAB\_PARENT\_DEPARTMENT

### ADDRESS_BOOK_HIERARCHICAL_ROOT_DEPARTMENT {#ADDRESS-BOOK-HIERARCHICAL-ROOT-DEPARTMENT}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HIERARCHICAL_ROOT_DEPARTMENT
```


包含组织部门层级中根部门对象或根部门组的可分辨名称（DN）。区域：地址簿 标准名称：PidTagAddressBookHierarchicalRootDepartment 替代名称：PR\_EMS\_AB\_HAB\_ROOT\_DEPARTMENT

### ADDRESS_BOOK_HIERARCHICAL_SHOW_IN_DEPARTMENTS {#ADDRESS-BOOK-HIERARCHICAL-SHOW-IN-DEPARTMENTS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HIERARCHICAL_SHOW_IN_DEPARTMENTS
```


列出邮件用户所属的所有部门对象。区域：地址簿 标准名称：PidTagAddressBookHierarchicalShowInDepartments 替代名称：PR\_EMS\_AB\_HAB\_SHOW\_IN\_DEPARTMENTS

### ADDRESS_BOOK_HOME_MESSAGE_DATABASE {#ADDRESS-BOOK-HOME-MESSAGE-DATABASE}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_HOME_MESSAGE_DATABASE
```


包含以 X500 DN 格式表示的 DN。此属性从 PtypString8 返回。区域：地址簿 标准名称：PidTagAddressBookHomeMessageDatabase 替代名称：PR\_EMS\_AB\_HOME\_MDB, PR\_EMS\_AB\_HOME\_MDB\_A, PR\_EMS\_AB\_HOME\_MDB\_W

### ADDRESS_BOOK_IS_MASTER {#ADDRESS-BOOK-IS-MASTER}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_IS_MASTER
```


如果可以在该容器中创建地址簿对象，则包含布尔值 TRUE；否则为 FALSE。区域：地址簿 标准名称：PidTagAddressBookIsMaster 替代名称：PR\_EMS\_AB\_IS\_MASTER

### ADDRESS_BOOK_IS_MEMBER_OF_DISTRIBUTION_LIST {#ADDRESS-BOOK-IS-MEMBER-OF-DISTRIBUTION-LIST}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_IS_MEMBER_OF_DISTRIBUTION_LIST
```


列出对象所属的所有分发列表。此属性从 NSPI 服务器作为 PtypEmbeddedTable 返回。否则，数据类型为 PtypString8。区域：地址簿 标准名称：PidTagAddressBookIsMemberOfDistributionList 替代名称：PR\_EMS\_AB\_IS\_MEMBER\_OF\_DL, PR\_EMS\_AB\_IS\_MEMBER\_OF\_DL\_A, PR\_EMS\_AB\_IS\_MEMBER\_OF\_DL\_W

### ADDRESS_BOOK_MANAGER {#ADDRESS-BOOK-MANAGER}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_MANAGER
```


包含一行引用邮件用户的管理员。区域：地址簿 标准名称：PidTagAddressBookManager 替代名称：PR\_EMS\_AB\_MANAGER, PR\_EMS\_AB\_MANAGER\_A, PR\_EMS\_AB\_MANAGER\_W

### ADDRESS_BOOK_MANAGER_DISTINGUISHED_NAME {#ADDRESS-BOOK-MANAGER-DISTINGUISHED-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_MANAGER_DISTINGUISHED_NAME
```


包含邮件用户管理员的 DN。区域：地址簿 标准名称：PidTagAddressBookManagerDistinguishedName 替代名称：PR\_EMS\_AB\_MANAGER\_T

### ADDRESS_BOOK_MANAGE_DISTRIBUTION_LIST {#ADDRESS-BOOK-MANAGE-DISTRIBUTION-LIST}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_MANAGE_DISTRIBUTION_LIST
```


包含用于分发列表显示模板的信息。区域：地址簿 标准名称：PidTagAddressBookManageDistributionList 替代名称：PR\_EMS\_AB\_MANAGE\_DL

### ADDRESS_BOOK_MEMBER {#ADDRESS-BOOK-MEMBER}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_MEMBER
```


包含分发列表的成员。区域：地址簿 标准名称：PidTagAddressBookMember 替代名称：PR\_EMS\_AB\_MEMBER, PR\_EMS\_AB\_MEMBER\_A, PR\_EMS\_AB\_MEMBER\_W

### ADDRESS_BOOK_MESSAGE_ID {#ADDRESS-BOOK-MESSAGE-ID}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_MESSAGE_ID
```


包含本地站点离线地址簿公共文件夹中第一条消息的短期消息 ID (MID)（[MS-OXCDATA] 第 2.2.1.2 节）。区域：ProviderDefinedNonTransmittable 标准名称：PidTagAddressBookMessageId 替代名称：ptagAddrbookMID

### ADDRESS_BOOK_MODERATION_ENABLED {#ADDRESS-BOOK-MODERATION-ENABLED}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_MODERATION_ENABLED
```


指示是否为邮件用户或分发列表启用了审核。区域：地址簿 标准名称：PidTagAddressBookModerationEnabled 替代名称：PR\_EMS\_AB\_ENABLE\_MODERATION

### ADDRESS_BOOK_NETWORK_ADDRESS {#ADDRESS-BOOK-NETWORK-ADDRESS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_NETWORK_ADDRESS
```


包含网络中各种传输使用的服务器已知名称列表。区域：地址簿 标准名称：PidTagAddressBookNetworkAddress 替代名称：PR\_EMS\_AB\_NETWORK\_ADDRESS, PR\_EMS\_AB\_NETWORK\_ADDRESS\_A, PR\_EMS\_AB\_NETWORK\_ADDRESS\_W

### ADDRESS_BOOK_OBJECT_DISTINGUISHED_NAME {#ADDRESS-BOOK-OBJECT-DISTINGUISHED-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_OBJECT_DISTINGUISHED_NAME
```


包含地址簿对象的 DN。区域：地址簿 标准名称：PidTagAddressBookObjectDistinguishedName 替代名称：PR\_EMS\_AB\_OBJ\_DIST\_NAME, PR\_EMS\_AB\_OBJ\_DIST\_NAME\_A, PR\_EMS\_AB\_OBJ\_DIST\_NAME\_W

### ADDRESS_BOOK_OBJECT_GUID {#ADDRESS-BOOK-OBJECT-GUID}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_OBJECT_GUID
```


包含标识地址簿对象的 GUID。区域：地址簿 标准名称：PidTagAddressBookObjectGuid 替代名称：PR\_EMS\_AB\_OBJECT\_GUID

### ADDRESS_BOOK_ORGANIZATIONAL_UNIT_ROOT_DISTINGUISHED_NAME {#ADDRESS-BOOK-ORGANIZATIONAL-UNIT-ROOT-DISTINGUISHED-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_ORGANIZATIONAL_UNIT_ROOT_DISTINGUISHED_NAME
```


包含邮件用户组织的组织对象 DN。区域：地址簿 标准名称：PidTagAddressBookOrganizationalUnitRootDistinguishedName 替代名称：PR\_EMS\_AB\_ORG\_UNIT\_ROOT\_DN, msExchOURoot

### ADDRESS_BOOK_OWNER {#ADDRESS-BOOK-OWNER}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_OWNER
```


包含一行引用分发列表所有者。区域：地址簿 标准名称：PidTagAddressBookOwner 替代名称：PR\_EMS\_AB\_OWNER\_O

### ADDRESS_BOOK_OWNER_BACK_LINK {#ADDRESS-BOOK-OWNER-BACK-LINK}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_OWNER_BACK_LINK
```


包含邮件用户拥有的分发列表列表。区域：地址簿 标准名称：PidTagAddressBookOwnerBackLink 替代名称：PR\_EMS\_AB\_OWNER\_BL\_O

### ADDRESS_BOOK_PARENT_ENTRY_ID {#ADDRESS-BOOK-PARENT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PARENT_ENTRY_ID
```


包含地址簿容器层次结构中父容器的 EntryID。区域：地址簿 标准名称：PidTagAddressBookParentEntryId 替代名称：PR\_EMS\_AB\_PARENT\_ENTRYID

### ADDRESS_BOOK_PHONETIC_COMPANY_NAME {#ADDRESS-BOOK-PHONETIC-COMPANY-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PHONETIC_COMPANY_NAME
```


包含 PidTagCompanyName 属性（第 2.630 节）的音标表示。区域：地址簿 标准名称：PidTagAddressBookPhoneticCompanyName 替代名称：PR\_EMS\_AB\_PHONETIC\_COMPANY\_NAME, PR\_EMS\_AB\_PHONETIC\_COMPANY\_NAME\_A, PR\_EMS\_AB\_PHONETIC\_COMPANY\_NAME\_W

### ADDRESS_BOOK_PHONETIC_DEPARTMENT_NAME {#ADDRESS-BOOK-PHONETIC-DEPARTMENT-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PHONETIC_DEPARTMENT_NAME
```


包含 PidTagDepartmentName 属性（第 2.663 节）的音标表示。区域：地址簿 标准名称：PidTagAddressBookPhoneticDepartmentName 替代名称：PR\_EMS\_AB\_PHONETIC\_DEPARTMENT\_NAME, PR\_EMS\_AB\_PHONETIC\_DEPARTMENT\_NAME\_A, PR\_EMS\_AB\_PHONETIC\_DEPARTMENT\_NAME\_W

### ADDRESS_BOOK_PHONETIC_DISPLAY_NAME {#ADDRESS-BOOK-PHONETIC-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PHONETIC_DISPLAY_NAME
```


包含 PidTagDisplayName 属性（第 2.667 节）的音标表示。区域：地址簿 标准名称：PidTagAddressBookPhoneticDisplayName 替代名称：PR\_EMS\_AB\_PHONETIC\_DISPLAY\_NAME, PR\_EMS\_AB\_PHONETIC\_DISPLAY\_NAME\_A, PR\_EMS\_AB\_PHONETIC\_DISPLAY\_NAME\_W

### ADDRESS_BOOK_PHONETIC_GIVEN_NAME {#ADDRESS-BOOK-PHONETIC-GIVEN-NAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PHONETIC_GIVEN_NAME
```


包含 PidTagGivenName 属性（第 2.705 节）的音标表示。区域：地址簿 标准名称：PidTagAddressBookPhoneticGivenName 替代名称：PR\_EMS\_AB\_PHONETIC\_GIVEN\_NAME, PR\_EMS\_AB\_PHONETIC\_GIVEN\_NAME\_A, PR\_EMS\_AB\_PHONETIC\_GIVEN\_NAME\_W

### ADDRESS_BOOK_PHONETIC_SURNAME {#ADDRESS-BOOK-PHONETIC-SURNAME}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PHONETIC_SURNAME
```


包含 PidTagSurname 属性（第 2.1026 节）的音标表示。区域：地址簿 标准名称：PidTagAddressBookPhoneticSurname 替代名称：PR\_EMS\_AB\_PHONETIC\_SURNAME, PR\_EMS\_AB\_PHONETIC\_SURNAME\_A, PR\_EMS\_AB\_PHONETIC\_SURNAME\_W

### ADDRESS_BOOK_PROVIDER_ARRAY_TYPE {#ADDRESS-BOOK-PROVIDER-ARRAY-TYPE}
```
public static final PidLidPropertyDescriptor ADDRESS_BOOK_PROVIDER_ARRAY_TYPE
```


指定联系人的电子地址状态，并表示一组位标志。区域：联系人属性 标准名称：PidLidAddressBookProviderArrayType 替代名称：dispidABPArrayType

### ADDRESS_BOOK_PROVIDER_EMAIL_LIST {#ADDRESS-BOOK-PROVIDER-EMAIL-LIST}
```
public static final PidLidPropertyDescriptor ADDRESS_BOOK_PROVIDER_EMAIL_LIST
```


指定在联系人对象上设置了哪些电子地址属性。区域：联系人属性 标准名称：PidLidAddressBookProviderEmailList 替代名称：dispidABPEmailList

### ADDRESS_BOOK_PROXY_ADDRESSES {#ADDRESS-BOOK-PROXY-ADDRESSES}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PROXY_ADDRESSES
```


包含地址簿对象的备用电子邮件地址。区域：地址簿 标准名称：PidTagAddressBookProxyAddresses 替代名称：PR\_EMS\_AB\_PROXY\_ADDRESSES, PR\_EMS\_AB\_PROXY\_ADDRESSES\_A, PR\_EMS\_AB\_PROXY\_ADDRESSES\_W

### ADDRESS_BOOK_PUBLIC_DELEGATES {#ADDRESS-BOOK-PUBLIC-DELEGATES}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_PUBLIC_DELEGATES
```


包含被允许代表邮箱所有者发送电子邮件的邮件用户列表。区域：地址簿 标准名称：PidTagAddressBookPublicDelegates 替代名称：PR\_EMS\_AB\_PUBLIC\_DELEGATES, PR\_EMS\_AB\_PUBLIC\_DELEGATES\_A, PR\_EMS\_AB\_PUBLIC\_DELEGATES\_W

### ADDRESS_BOOK_REPORTS {#ADDRESS-BOOK-REPORTS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_REPORTS
```


列出所有邮件用户的直接下属。区域：地址簿 标准名称：PidTagAddressBookReports 替代名称：PR\_EMS\_AB\_REPORTS, PR\_EMS\_AB\_REPORTS\_A, PR\_EMS\_AB\_REPORTS\_W

### ADDRESS_BOOK_ROOM_CAPACITY {#ADDRESS-BOOK-ROOM-CAPACITY}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_ROOM_CAPACITY
```


包含房间的最大容纳人数。区域：地址簿 标准名称：PidTagAddressBookRoomCapacity 替代名称：PR\_EMS\_AB\_ROOM\_CAPACITY

### ADDRESS_BOOK_ROOM_CONTAINERS {#ADDRESS-BOOK-ROOM-CONTAINERS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_ROOM_CONTAINERS
```


包含表示包含资源对象（如会议室和设备）的地址簿容器的 DN 列表。区域：地址簿 标准名称：PidTagAddressBookRoomContainers 替代名称：PR\_EMS\_AB\_ROOM\_CONTAINERS, PR\_EMS\_AB\_ROOM\_CONTAINERS\_A, PR\_EMS\_AB\_ROOM\_CONTAINERS\_W

### ADDRESS_BOOK_ROOM_DESCRIPTION {#ADDRESS-BOOK-ROOM-DESCRIPTION}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_ROOM_DESCRIPTION
```


包含 Resource 对象的描述。区域：地址簿 标准名称：PidTagAddressBookRoomDescription 替代名称：PR\_EMS\_AB\_ROOM\_DESCRIPTION, PR\_EMS\_AB\_ROOM\_DESCRIPTION\_A, PR\_EMS\_AB\_ROOM\_DESCRIPTION\_W

### ADDRESS_BOOK_SENDER_HINT_TRANSLATIONS {#ADDRESS-BOOK-SENDER-HINT-TRANSLATIONS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_SENDER_HINT_TRANSLATIONS
```


包含默认邮件提示的区域标识符和翻译。区域：地址簿 标准名称：PidTagAddressBookSenderHintTranslations 替代名称：PR\_EMS\_AB\_DL\_SENDER\_HINT\_TRANSLATIONS\_W

### ADDRESS_BOOK_SENIORITY_INDEX {#ADDRESS-BOOK-SENIORITY-INDEX}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_SENIORITY_INDEX
```


包含一个有符号整数，用于指定地址簿对象分组的资历顺序，较大的值表示成员资历更高。区域：地址簿 标准名称：PidTagAddressBookSeniorityIndex 替代名称：

### ADDRESS_BOOK_TARGET_ADDRESS {#ADDRESS-BOOK-TARGET-ADDRESS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_TARGET_ADDRESS
```


包含地址簿对象的外部系统电子邮件地址。区域：地址簿 标准名称：PidTagAddressBookTargetAddress 替代名称：PR\_EMS\_AB\_TARGET\_ADDRESS, PR\_EMS\_AB\_TARGET\_ADDRESS\_A, PR\_EMS\_AB\_TARGET\_ADDRESS\_W

### ADDRESS_BOOK_UNAUTHORIZED_SENDERS {#ADDRESS-BOOK-UNAUTHORIZED-SENDERS}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_UNAUTHORIZED_SENDERS
```


指示收件人是否存在投递限制。区域：地址簿 标准名称：PidTagAddressBookUnauthorizedSenders 替代名称：PR\_EMS\_AB\_UNAUTH\_ORIG

### ADDRESS_BOOK_X_509_CERTIFICATE {#ADDRESS-BOOK-X-509-CERTIFICATE}
```
public static final PidTagPropertyDescriptor ADDRESS_BOOK_X_509_CERTIFICATE
```


包含邮件用户的 ASN\_1 DER 编码 X.509 证书。区域：地址簿 标准名称：PidTagAddressBookX509Certificate 替代名称：PR\_EMS\_AB\_X509\_CERT

### ADDRESS_COUNTRY_CODE {#ADDRESS-COUNTRY-CODE}
```
public static final PidLidPropertyDescriptor ADDRESS_COUNTRY_CODE
```


指定联系人的邮寄地址中的国家代码部分。区域：联系人属性 标准名称：PidLidAddressCountryCode 替代名称：dispidAddressCountryCode

### ADDRESS_TYPE {#ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor ADDRESS_TYPE
```


包含消息对象的电子邮件地址类型。区域：地址属性 标准名称：PidTagAddressType 替代名称：PR\_ADDRTYPE, PR\_ADDRTYPE\_A, ptagAddrType, PR\_ADDRTYPE\_W

### AGING_DONT_AGE_ME {#AGING-DONT-AGE-ME}
```
public static final PidLidPropertyDescriptor AGING_DONT_AGE_ME
```


指定是否自动归档该消息。区域：通用 标准名称：PidLidAgingDontAgeMe 替代名称：dispidAgingDontAgeMe

### ALLOW_EXTERNAL_CHECK {#ALLOW-EXTERNAL-CHECK}
```
public static final PidLidPropertyDescriptor ALLOW_EXTERNAL_CHECK
```


此属性设置为 TRUE。区域：会议 标准名称：PidLidAllowExternalCheck 替代名称：dispidAllowExternCheck

### ALL_ATTENDEES_STRING {#ALL-ATTENDEES-STRING}
```
public static final PidLidPropertyDescriptor ALL_ATTENDEES_STRING
```


指定除组织者之外的所有与会者列表，包括资源和不可发送的与会者。区域：会议 标准名称：PidLidAllAttendeesString 替代名称：dispidAllAttendeesString

### ALTERNATE_RECIPIENT {#ALTERNATE-RECIPIENT}
```
public static final PidTagPropertyDescriptor ALTERNATE_RECIPIENT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_ALTERNATE\_RECIPIENT

### ALTERNATE_RECIPIENT_ALLOWED {#ALTERNATE-RECIPIENT-ALLOWED}
```
public static final PidTagPropertyDescriptor ALTERNATE_RECIPIENT_ALLOWED
```


指定发送者是否允许自动转发该消息。区域：地址属性 标准名称：PidTagAlternateRecipientAllowed 替代名称：PR\_ALTERNATE\_RECIPIENT\_ALLOWED, ptagAlternateRecipientAllowed

### ANNIVERSARY_EVENT_ENTRY_ID {#ANNIVERSARY-EVENT-ENTRY-ID}
```
public static final PidLidPropertyDescriptor ANNIVERSARY_EVENT_ENTRY_ID
```


指定表示联系人的周年纪念的约会对象的 EntryID。区域：联系人属性 标准名称：PidLidAnniversaryEventEntryId 替代名称：dispidAnniversaryEventEID

### ANR {#ANR}
```
public static final PidTagPropertyDescriptor ANR
```


包含在模糊名称解析中使用的过滤值。区域：地址簿 标准名称：PidTagAnr 替代名称：PR\_ANR, PR\_ANR\_A, PR\_ANR\_W

### APPLICATION_NAME {#APPLICATION-NAME}
```
public static final PidNamePropertyDescriptor APPLICATION_NAME
```


指定用于打开附加到 Document 对象的文件的应用程序。区域：通用 标准名称：PidNameApplicationName 替代名称：urn:schemas-microsoft-com:office:office\#NameOfApplication

### APPOINTMENT_AUXILIARY_FLAGS {#APPOINTMENT-AUXILIARY-FLAGS}
```
public static final PidLidPropertyDescriptor APPOINTMENT_AUXILIARY_FLAGS
```


指定描述对象辅助状态的位字段。区域：会议 标准名称：PidLidAppointmentAuxiliaryFlags 替代名称：dispidApptAuxFlags

### APPOINTMENT_COLOR {#APPOINTMENT-COLOR}
```
public static final PidLidPropertyDescriptor APPOINTMENT_COLOR
```


指定在显示 Calendar 对象时使用的颜色。区域：日历 标准名称：PidLidAppointmentColor 替代名称：dispidApptColor

### APPOINTMENT_COUNTER_PROPOSAL {#APPOINTMENT-COUNTER-PROPOSAL}
```
public static final PidLidPropertyDescriptor APPOINTMENT_COUNTER_PROPOSAL
```


指示会议响应对象是否为反提议。区域：会议 标准名称：PidLidAppointmentCounterProposal 替代名称：dispidApptCounterProposal

### APPOINTMENT_DURATION {#APPOINTMENT-DURATION}
```
public static final PidLidPropertyDescriptor APPOINTMENT_DURATION
```


指定事件的时长（分钟）。区域：日历 标准名称：PidLidAppointmentDuration 替代名称：dispidApptDuration

### APPOINTMENT_END_DATE {#APPOINTMENT-END-DATE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_END_DATE
```


指示约会结束的日期。区域：日历 标准名称：PidLidAppointmentEndDate 替代名称：dispidApptEndDate

### APPOINTMENT_END_TIME {#APPOINTMENT-END-TIME}
```
public static final PidLidPropertyDescriptor APPOINTMENT_END_TIME
```


指示约会结束的时间。区域：日历 标准名称：PidLidAppointmentEndTime 替代名称：dispidApptEndTime

### APPOINTMENT_END_WHOLE {#APPOINTMENT-END-WHOLE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_END_WHOLE
```


指定事件的结束日期和时间。区域：日历 标准名称：PidLidAppointmentEndWhole 替代名称：dispidApptEndWhole

### APPOINTMENT_LAST_SEQUENCE {#APPOINTMENT-LAST-SEQUENCE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_LAST_SEQUENCE
```


向组织者指示已发送给任何与会者的最后一个序列号。区域：会议 标准名称：PidLidAppointmentLastSequence 替代名称：dispidApptLastSequence

### APPOINTMENT_MESSAGE_CLASS {#APPOINTMENT-MESSAGE-CLASS}
```
public static final PidLidPropertyDescriptor APPOINTMENT_MESSAGE_CLASS
```


指示将从会议请求对象生成的会议对象的消息类。区域：会议 标准名称：PidLidAppointmentMessageClass 替代名称：dispidApptMessageClass

### APPOINTMENT_NOT_ALLOW_PROPOSE {#APPOINTMENT-NOT-ALLOW-PROPOSE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_NOT_ALLOW_PROPOSE
```


指示是否不允许与会者为会议提出新的日期和/或时间。 区域：会议 规范名称：PidLidAppointmentNotAllowPropose 别名：dispidApptNotAllowPropose

### APPOINTMENT_PROPOSAL_NUMBER {#APPOINTMENT-PROPOSAL-NUMBER}
```
public static final PidLidPropertyDescriptor APPOINTMENT_PROPOSAL_NUMBER
```


指定已发送反提案但未被组织者接受或拒绝的与会者数量。 区域：会议 规范名称：PidLidAppointmentProposalNumber 别名：dispidApptProposalNum

### APPOINTMENT_PROPOSED_DURATION {#APPOINTMENT-PROPOSED-DURATION}
```
public static final PidLidPropertyDescriptor APPOINTMENT_PROPOSED_DURATION
```


指示针对反提案的 PidLidAppointmentDuration 属性（第 2.11 节）的建议值。 区域：会议 规范名称：PidLidAppointmentProposedDuration 别名：dispidApptProposedDuration

### APPOINTMENT_PROPOSED_END_WHOLE {#APPOINTMENT-PROPOSED-END-WHOLE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_PROPOSED_END_WHOLE
```


指定针对反提案的 PidLidAppointmentEndWhole 属性（第 2.14 节）的建议值。 区域：会议 规范名称：PidLidAppointmentProposedEndWhole 别名：dispidApptProposedEndWhole

### APPOINTMENT_PROPOSED_START_WHOLE {#APPOINTMENT-PROPOSED-START-WHOLE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_PROPOSED_START_WHOLE
```


指定针对反提案的 PidLidAppointmentStartWhole 属性（第 2.29 节）的建议值。 区域：会议 规范名称：PidLidAppointmentProposedStartWhole 别名：dispidApptProposedStartWhole

### APPOINTMENT_RECUR {#APPOINTMENT-RECUR}
```
public static final PidLidPropertyDescriptor APPOINTMENT_RECUR
```


指定循环系列发生的日期和时间。 区域：日历 规范名称：PidLidAppointmentRecur 别名：dispidApptRecur

### APPOINTMENT_REPLY_NAME {#APPOINTMENT-REPLY-NAME}
```
public static final PidLidPropertyDescriptor APPOINTMENT_REPLY_NAME
```


指定最后回复会议请求或会议更新的用户。 区域：会议 规范名称：PidLidAppointmentReplyName 别名：dispidApptReplyName, http://schemas.microsoft.com/mapi/apptreplyname

### APPOINTMENT_REPLY_TIME {#APPOINTMENT-REPLY-TIME}
```
public static final PidLidPropertyDescriptor APPOINTMENT_REPLY_TIME
```


指定与会者对收到的会议请求或会议更新对象作出响应的日期和时间。 区域：会议 规范名称：PidLidAppointmentReplyTime 别名：dispidApptReplyTime

### APPOINTMENT_SEQUENCE {#APPOINTMENT-SEQUENCE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_SEQUENCE
```


指定会议对象的序列号。 区域：会议 规范名称：PidLidAppointmentSequence 别名：dispidApptSequence

### APPOINTMENT_SEQUENCE_TIME {#APPOINTMENT-SEQUENCE-TIME}
```
public static final PidLidPropertyDescriptor APPOINTMENT_SEQUENCE_TIME
```


指示 PidLidAppointmentSequence 属性（第 2.25 节）上次修改的日期和时间。 区域：会议 规范名称：PidLidAppointmentSequenceTime 别名：dispidApptSeqTime

### APPOINTMENT_START_DATE {#APPOINTMENT-START-DATE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_START_DATE
```


标识约会开始的日期。 区域：日历 规范名称：PidLidAppointmentStartDate 别名：dispidApptStartDate

### APPOINTMENT_START_TIME {#APPOINTMENT-START-TIME}
```
public static final PidLidPropertyDescriptor APPOINTMENT_START_TIME
```


标识约会开始的时间。 区域：日历 规范名称：PidLidAppointmentStartTime 别名：dispidApptStartTime

### APPOINTMENT_START_WHOLE {#APPOINTMENT-START-WHOLE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_START_WHOLE
```


指定约会的开始日期和时间。 区域：日历 规范名称：PidLidAppointmentStartWhole 别名：dispidApptStartWhole

### APPOINTMENT_STATE_FLAGS {#APPOINTMENT-STATE-FLAGS}
```
public static final PidLidPropertyDescriptor APPOINTMENT_STATE_FLAGS
```


指定描述对象状态的位字段。 区域：会议 规范名称：PidLidAppointmentStateFlags 别名：dispidApptStateFlags

### APPOINTMENT_SUB_TYPE {#APPOINTMENT-SUB-TYPE}
```
public static final PidLidPropertyDescriptor APPOINTMENT_SUB_TYPE
```


指定事件是否为全天事件。 区域：日历 规范名称：PidLidAppointmentSubType 别名：dispidApptSubType

### APPOINTMENT_TIME_ZONE_DEFINITION_END_DISPLAY {#APPOINTMENT-TIME-ZONE-DEFINITION-END-DISPLAY}
```
public static final PidLidPropertyDescriptor APPOINTMENT_TIME_ZONE_DEFINITION_END_DISPLAY
```


指定指示 PidLidAppointmentEndWhole 属性（第 2.14 节）时区的时区信息。 区域：日历 规范名称：PidLidAppointmentTimeZoneDefinitionEndDisplay 别名：dispidApptTZDefEndDisplay

### APPOINTMENT_TIME_ZONE_DEFINITION_RECUR {#APPOINTMENT-TIME-ZONE-DEFINITION-RECUR}
```
public static final PidLidPropertyDescriptor APPOINTMENT_TIME_ZONE_DEFINITION_RECUR
```


指定描述如何在循环系列上将会议日期和时间与 UTC 相互转换的时区信息。 区域：日历 规范名称：PidLidAppointmentTimeZoneDefinitionRecur 别名：dispidApptTZDefRecur

### APPOINTMENT_TIME_ZONE_DEFINITION_START_DISPLAY {#APPOINTMENT-TIME-ZONE-DEFINITION-START-DISPLAY}
```
public static final PidLidPropertyDescriptor APPOINTMENT_TIME_ZONE_DEFINITION_START_DISPLAY
```


指定指示 PidLidAppointmentStartWhole 属性（第 2.29 节）时区的时区信息。 区域：日历 规范名称：PidLidAppointmentTimeZoneDefinitionStartDisplay 别名：dispidApptTZDefStartDisplay

### APPOINTMENT_UNSENDABLE_RECIPIENTS {#APPOINTMENT-UNSENDABLE-RECIPIENTS}
```
public static final PidLidPropertyDescriptor APPOINTMENT_UNSENDABLE_RECIPIENTS
```


包含不可发送的与会者列表。 区域：会议 规范名称：PidLidAppointmentUnsendableRecipients 别名：dispidApptUnsendableRecips

### APPOINTMENT_UPDATE_TIME {#APPOINTMENT-UPDATE-TIME}
```
public static final PidLidPropertyDescriptor APPOINTMENT_UPDATE_TIME
```


指示约会上次更新的时间。 区域：会议 规范名称：PidLidAppointmentUpdateTime 别名：dispidApptUpdateTime

### ARCHIVE_DATE {#ARCHIVE-DATE}
```
public static final PidTagPropertyDescriptor ARCHIVE_DATE
```


指定服务器在 UTC 时间中对消息对象进行归档的日期之后的时间。 区域：存档 规范名称：PidTagArchiveDate 别名：PR\_ARCHIVE\_DATE, ptagArchiveDate

### ARCHIVE_PERIOD {#ARCHIVE-PERIOD}
```
public static final PidTagPropertyDescriptor ARCHIVE_PERIOD
```


指定消息对象可以保持未归档的天数。 区域：存档 规范名称：PidTagArchivePeriod 别名：PR\_ARCHIVE\_PERIOD, ptagArchivePeriod

### ARCHIVE_TAG {#ARCHIVE-TAG}
```
public static final PidTagPropertyDescriptor ARCHIVE_TAG
```


指定存档标签的 GUID。 区域：存档 规范名称：PidTagArchiveTag 别名：PR\_ARCHIVE\_TAG, ptagArchiveTag

### ARRIVAL_TIME {#ARRIVAL-TIME}
```
public static final PidTagPropertyDescriptor ARRIVAL_TIME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_ARRIVAL\_TIME

### ASSISTANT {#ASSISTANT}
```
public static final PidTagPropertyDescriptor ASSISTANT
```


包含邮件用户的行政助理名称。 区域：地址属性 规范名称：PidTagAssistant 别名：PR\_ASSISTANT, PR\_ASSISTANT\_A, PR\_ASSISTANT\_W,

### ASSISTANT_TELEPHONE_NUMBER {#ASSISTANT-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor ASSISTANT_TELEPHONE_NUMBER
```


包含邮件用户行政助理的电话号码。 区域：地址属性 规范名称：PidTagAssistantTelephoneNumber 别名：PR\_ASSISTANT\_TELEPHONE\_NUMBER, PR\_ASSISTANT\_TELEPHONE\_NUMBER\_A,

### ASSOCIATED {#ASSOCIATED}
```
public static final PidTagPropertyDescriptor ASSOCIATED
```


指定正在同步的消息是否为 FAI 消息。 区域：同步 规范名称：PidTagAssociated 别名：ptagAssociated

### ASSOC_CONTENT_COUNT {#ASSOC-CONTENT-COUNT}
```
public static final PidTagPropertyDescriptor ASSOC_CONTENT_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_ASSOC\_CONTENT\_COUNT

### ASSOC_MESSAGE_SIZE {#ASSOC-MESSAGE-SIZE}
```
public static final PidTagPropertyDescriptor ASSOC_MESSAGE_SIZE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_ASSOC\_MESSAGE\_SIZE

### ASSOC_MESSAGE_SIZE_EXTENDED {#ASSOC-MESSAGE-SIZE-EXTENDED}
```
public static final PidTagPropertyDescriptor ASSOC_MESSAGE_SIZE_EXTENDED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_ASSOC\_MESSAGE\_SIZE\_EXTENDED

### ASSOC_MSG_W_ATTACH_COUNT {#ASSOC-MSG-W-ATTACH-COUNT}
```
public static final PidTagPropertyDescriptor ASSOC_MSG_W_ATTACH_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_ASSOC\_MSG\_W\_ATTACH\_COUNT

### ATTACHMENT_CONTACT_PHOTO {#ATTACHMENT-CONTACT-PHOTO}
```
public static final PidTagPropertyDescriptor ATTACHMENT_CONTACT_PHOTO
```


指示联系人对象附加了联系人照片附件。 区域：消息附件属性 规范名称：PidTagAttachmentContactPhoto 别名：PR\_ATTACHMENT\_CONTACTPHOTO

### ATTACHMENT_FLAGS {#ATTACHMENT-FLAGS}
```
public static final PidTagPropertyDescriptor ATTACHMENT_FLAGS
```


指示对附件对象的特殊处理。 区域：消息附件属性 规范名称：PidTagAttachmentFlags 别名：PR\_ATTACHMENT\_FLAGS, ptagAttachmentFlags

### ATTACHMENT_HIDDEN {#ATTACHMENT-HIDDEN}
```
public static final PidTagPropertyDescriptor ATTACHMENT_HIDDEN
```


指示附件对象是否对最终用户隐藏。 区域：消息附件属性 规范名称：PidTagAttachmentHidden 别名：PR\_ATTACHMENT\_HIDDEN

### ATTACHMENT_IS_FOLDER {#ATTACHMENT-IS-FOLDER}
```
public static final PidNamePropertyDescriptor ATTACHMENT_IS_FOLDER
```


指示附件是否指向文件夹的值。

### ATTACHMENT_LINK_ID {#ATTACHMENT-LINK-ID}
```
public static final PidTagPropertyDescriptor ATTACHMENT_LINK_ID
```


包含附件链接的消息对象的类型。 区域：消息附件属性 规范名称：PidTagAttachmentLinkId 别名：PR\_ATTACHMENT\_LINKID, ptagAttachmentLinkId

### ATTACHMENT_MAC_CONTENT_TYPE {#ATTACHMENT-MAC-CONTENT-TYPE}
```
public static final PidNamePropertyDescriptor ATTACHMENT_MAC_CONTENT_TYPE
```


包含 Mac 附件的 Content-Type。 区域：消息附件属性 规范名称：PidNameAttachmentMacContentType 别名：

### ATTACHMENT_MAC_INFO {#ATTACHMENT-MAC-INFO}
```
public static final PidNamePropertyDescriptor ATTACHMENT_MAC_INFO
```


包含与 Mac 附件关联的标头和资源分叉数据。 区域：消息附件属性 规范名称：PidNameAttachmentMacInfo 别名：

### ATTACHMENT_ORIGINAL_PERMISSION_TYPE {#ATTACHMENT-ORIGINAL-PERMISSION-TYPE}
```
public static final PidNamePropertyDescriptor ATTACHMENT_ORIGINAL_PERMISSION_TYPE
```


附件的原始权限。

### ATTACHMENT_ORIGINAL_URL {#ATTACHMENT-ORIGINAL-URL}
```
public static final PidNamePropertyDescriptor ATTACHMENT_ORIGINAL_URL
```


附件的原始 URL。

### ATTACHMENT_PERMISSION_TYPE {#ATTACHMENT-PERMISSION-TYPE}
```
public static final PidNamePropertyDescriptor ATTACHMENT_PERMISSION_TYPE
```


附件的权限。

### ATTACHMENT_PREVIEW_URL {#ATTACHMENT-PREVIEW-URL}
```
public static final PidNamePropertyDescriptor ATTACHMENT_PREVIEW_URL
```


附件预览的 URL。

### ATTACHMENT_PROVIDER_ENDPOINT_URL {#ATTACHMENT-PROVIDER-ENDPOINT-URL}
```
public static final PidNamePropertyDescriptor ATTACHMENT_PROVIDER_ENDPOINT_URL
```


附件提供程序的 URL。

### ATTACHMENT_PROVIDER_TYPE {#ATTACHMENT-PROVIDER-TYPE}
```
public static final PidNamePropertyDescriptor ATTACHMENT_PROVIDER_TYPE
```


附件提供程序的类型。

### ATTACHMENT_THUMBNAIL_URL {#ATTACHMENT-THUMBNAIL-URL}
```
public static final PidNamePropertyDescriptor ATTACHMENT_THUMBNAIL_URL
```


附件缩略图的 URL。

### ATTACHMENT_X_400_PARAMETERS {#ATTACHMENT-X-400-PARAMETERS}
```
public static final PidTagPropertyDescriptor ATTACHMENT_X_400_PARAMETERS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_ATTACHMENT\_X400\_PARAMETERS

### ATTACH_ADDITIONAL_INFORMATION {#ATTACH-ADDITIONAL-INFORMATION}
```
public static final PidTagPropertyDescriptor ATTACH_ADDITIONAL_INFORMATION
```


包含附件编码信息。 区域：消息附件属性 规范名称：PidTagAttachAdditionalInformation 别名：PR\_ATTACH\_ADDITIONAL\_INFO

### ATTACH_CONTENT_BASE {#ATTACH-CONTENT-BASE}
```
public static final PidTagPropertyDescriptor ATTACH_CONTENT_BASE
```


包含相对 URI 的基准。 区域：消息附件属性 规范名称：PidTagAttachContentBase 别名：

### ATTACH_CONTENT_ID {#ATTACH-CONTENT-ID}
```
public static final PidTagPropertyDescriptor ATTACH_CONTENT_ID
```


包含唯一对应于 Message 对象的内容标识符，该标识符匹配相应的区域：Message Attachment Properties 正式名称：PidTagAttachContentId 替代名称：PR\\_ATTACH\\_CONTENT\\_ID, PR\\_ATTACH\\_CONTENT\\_ID\\_A, PR\\_ATTACH\\_CONTENT\\_ID\\_W。

### ATTACH_CONTENT_LOCATION {#ATTACH-CONTENT-LOCATION}
```
public static final PidTagPropertyDescriptor ATTACH_CONTENT_LOCATION
```


包含与消息对象 HTML 正文中相应引用匹配的相对或完整 URI。 区域：消息附件属性 规范名称：PidTagAttachContentLocation 别名：PR\_ATTACH\_CONTENT\_LOCATION, PR\_ATTACH\_CONTENT\_LOCATION\_A, PR\_ATTACH\_CONTENT\_LOCATION\_W

### ATTACH_DATA_BINARY {#ATTACH-DATA-BINARY}
```
public static final PidTagPropertyDescriptor ATTACH_DATA_BINARY
```


包含要附加的文件内容。 区域：消息附件属性 规范名称：PidTagAttachDataBinary 别名：PR\_ATTACH\_DATA\_BIN, ptagAttachDataBin

### ATTACH_DATA_OBJECT {#ATTACH-DATA-OBJECT}
```
public static final PidTagPropertyDescriptor ATTACH_DATA_OBJECT
```


包含以特定应用程序格式的附件对象的二进制表示。 区域：消息附件属性 规范名称：PidTagAttachDataObject 别名：PR\_ATTACH\_DATA\_OBJ, ptagAttachDataObj

### ATTACH_ENCODING {#ATTACH-ENCODING}
```
public static final PidTagPropertyDescriptor ATTACH_ENCODING
```


包含关于附件对象的编码信息。 区域：消息附件属性 规范名称：PidTagAttachEncoding 别名：PR\_ATTACH\_ENCODING

### ATTACH_EXTENSION {#ATTACH-EXTENSION}
```
public static final PidTagPropertyDescriptor ATTACH_EXTENSION
```


包含指示附件文档类型的文件扩展名。 区域：消息附件属性 规范名称：PidTagAttachExtension 别名：PR\_ATTACH\_EXTENSION, PR\_ATTACH\_EXTENSION\_A, PR\_ATTACH\_EXTENSION\_W

### ATTACH_FILENAME {#ATTACH-FILENAME}
```
public static final PidTagPropertyDescriptor ATTACH_FILENAME
```


包含 PidTagAttachLongFilename 属性的 8.3 名称（第 2.586 节）。 区域：消息附件属性 规范名称：PidTagAttachFilename 别名：PR\_ATTACH\_FILENAME, PR\_ATTACH\_FILENAME\_A, ptagAttachFilename, PR\_ATTACH\_FILENAME\_W

### ATTACH_FLAGS {#ATTACH-FLAGS}
```
public static final PidTagPropertyDescriptor ATTACH_FLAGS
```


指示在渲染数据时哪些正文格式可能引用此附件。 区域：消息附件属性 规范名称：PidTagAttachFlags 别名：PR\_ATTACH\_FLAGS

### ATTACH_LONG_FILENAME {#ATTACH-LONG-FILENAME}
```
public static final PidTagPropertyDescriptor ATTACH_LONG_FILENAME
```


包含附件对象的完整文件名和扩展名。 区域：消息附件属性 规范名称：PidTagAttachLongFilename 别名：PR\_ATTACH\_LONG\_FILENAME, PR\_ATTACH\_LONG\_FILENAME\_A,

### ATTACH_LONG_PATHNAME {#ATTACH-LONG-PATHNAME}
```
public static final PidTagPropertyDescriptor ATTACH_LONG_PATHNAME
```


包含带扩展名的完整限定路径和文件名。 区域：消息附件属性 规范名称：PidTagAttachLongPathname 别名：PR\_ATTACH\_LONG\_PATHNAME, PR\_ATTACH\_LONG\_PATHNAME\_A, ptagAttachLongPathname, PR\_ATTACH\_LONG\_PATHNAME\_W

### ATTACH_METHOD {#ATTACH-METHOD}
```
public static final PidTagPropertyDescriptor ATTACH_METHOD
```


表示访问附件内容的方式。 区域：消息附件属性 规范名称：PidTagAttachMethod 别名：PR\_ATTACH\_METHOD, ptagAttachMethod

### ATTACH_MIME_TAG {#ATTACH-MIME-TAG}
```
public static final PidTagPropertyDescriptor ATTACH_MIME_TAG
```


包含一个 content-type MIME 头。区域：Message Attachment Properties 标准名称：PidTagAttachMimeTag 替代名称：PR\_ATTACH\_MIME\_TAG, PR\_ATTACH\_MIME\_TAG\_A, PR\_ATTACH\_MIME\_TAG\_W

### ATTACH_NUMBER {#ATTACH-NUMBER}
```
public static final PidTagPropertyDescriptor ATTACH_NUMBER
```


标识其 Message 对象中的 Attachment 对象。区域：Message Attachment Properties 标准名称：PidTagAttachNumber 替代名称：PR\_ATTACH\_NUM, ptagAttachNum

### ATTACH_ON_ASSOC_MSG_COUNT {#ATTACH-ON-ASSOC-MSG-COUNT}
```
public static final PidTagPropertyDescriptor ATTACH_ON_ASSOC_MSG_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_ATTACH\_ON\_ASSOC\_MSG\_COUNT

### ATTACH_ON_NORMAL_MSG_COUNT {#ATTACH-ON-NORMAL-MSG-COUNT}
```
public static final PidTagPropertyDescriptor ATTACH_ON_NORMAL_MSG_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_ATTACH\_ON\_NORMAL\_MSG\_COUNT

### ATTACH_PATHNAME {#ATTACH-PATHNAME}
```
public static final PidTagPropertyDescriptor ATTACH_PATHNAME
```


包含 PidTagAttachLongPathname 属性（第 2.587 节）的 8.3 名称。区域：Message Attachment Properties 标准名称：PidTagAttachPathname 替代名称：PR\_ATTACH\_PATHNAME, PR\_ATTACH\_PATHNAME\_A, ptagAttachPathname, PR\_ATTACH\_PATHNAME\_W

### ATTACH_PAYLOAD_CLASS {#ATTACH-PAYLOAD-CLASS}
```
public static final PidTagPropertyDescriptor ATTACH_PAYLOAD_CLASS
```


包含可显示消息内容的对象的类名。区域：Outlook Application 标准名称：PidTagAttachPayloadClass 替代名称：PR\_ATTACH\_PAYLOAD\_CLASS, PR\_ATTACH\_PAYLOAD\_CLASS\_A, PR\_ATTACH\_PAYLOAD\_CLASS\_W, ptagAttachPayloadClass

### ATTACH_PAYLOAD_PROVIDER_GUID_STRING {#ATTACH-PAYLOAD-PROVIDER-GUID-STRING}
```
public static final PidTagPropertyDescriptor ATTACH_PAYLOAD_PROVIDER_GUID_STRING
```


包含可显示消息内容的软件组件的 GUID。区域：Outlook Application 标准名称：PidTagAttachPayloadProviderGuidString 替代名称：PR\_ATTACH\_PAYLOAD\_PROV\_GUID\_STR, PR\_ATTACH\_PAYLOAD\_PROV\_GUID\_STR\_A, PR\_ATTACH\_PAYLOAD\_PROV\_GUID\_STR\_W

### ATTACH_RENDERING {#ATTACH-RENDERING}
```
public static final PidTagPropertyDescriptor ATTACH_RENDERING
```


包含针对 Attachment 对象的 Windows Metafile（如 [MS-WMF] 所指定）。区域：Message Attachment Properties 标准名称：PidTagAttachRendering 替代名称：PR\_ATTACH\_RENDERING, ptagAttachRendering

### ATTACH_SIZE {#ATTACH-SIZE}
```
public static final PidTagPropertyDescriptor ATTACH_SIZE
```


包含服务器上 Attachment 对象占用的大小（以字节为单位）。区域：Message Attachment Properties 标准名称：PidTagAttachSize 替代名称：PR\_ATTACH\_SIZE, ptagAttachSize

### ATTACH_TAG {#ATTACH-TAG}
```
public static final PidTagPropertyDescriptor ATTACH_TAG
```


包含提供 Attachment 对象数据的应用程序的标识信息。区域：Message Attachment Properties 标准名称：PidTagAttachTag 替代名称：PR\_ATTACH\_TAG

### ATTACH_TRANSPORT_NAME {#ATTACH-TRANSPORT-NAME}
```
public static final PidTagPropertyDescriptor ATTACH_TRANSPORT_NAME
```


包含附件文件的名称，已修改以便与 TNEF 消息关联。区域：Message Attachment Properties 标准名称：PidTagAttachTransportName 替代名称：PR\_ATTACH\_TRANSPORT\_NAME, PR\_ATTACH\_TRANSPORT\_NAME\_A, PR\_ATTACH\_TRANSPORT\_NAME\_W

### ATTENDEE_CRITICAL_CHANGE {#ATTENDEE-CRITICAL-CHANGE}
```
public static final PidLidPropertyDescriptor ATTENDEE_CRITICAL_CHANGE
```


指定会议相关对象发送的日期和时间。区域：Meetings 标准名称：PidLidAttendeeCriticalChange 替代名称：LID\_ATTENDEE\_CRITICAL\_CHANGE

### ATTRIBUTE_HIDDEN {#ATTRIBUTE-HIDDEN}
```
public static final PidTagPropertyDescriptor ATTRIBUTE_HIDDEN
```


指定文件夹的隐藏或显示状态。区域：Access Control Properties 标准名称：PidTagAttributeHidden 替代名称：PR\_ATTR\_HIDDEN, ptagAttrHidden, DAV:ishidden

### ATTRIBUTE_READ_ONLY {#ATTRIBUTE-READ-ONLY}
```
public static final PidTagPropertyDescriptor ATTRIBUTE_READ_ONLY
```


指示项目是否可以被修改或删除。区域：Access Control Properties 标准名称：PidTagAttributeReadOnly 替代名称：PR\_ATTR\_READONLY, ptagAttrReadonly, DAV:isreadonly

### AUDIO_NOTES {#AUDIO-NOTES}
```
public static final PidNamePropertyDescriptor AUDIO_NOTES
```


包含语音邮件在投递到用户邮箱后对其的文字注释。区域：Unified Messaging 标准名称：PidNameAudioNotes 替代名称：UMAudioNotes

### AUTHOR {#AUTHOR}
```
public static final PidNamePropertyDescriptor AUTHOR
```


指定附加到 Document 对象的文件的作者。区域：Common 标准名称：PidNameAuthor 替代名称：urn:schemas-microsoft-com:office:office\#Author

### AUTHORIZING_USERS {#AUTHORIZING-USERS}
```
public static final PidTagPropertyDescriptor AUTHORIZING_USERS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_AUTHORIZING\_USERS

### AUTOMATIC_SPEECH_RECOGNITION_DATA {#AUTOMATIC-SPEECH-RECOGNITION-DATA}
```
public static final PidNamePropertyDescriptor AUTOMATIC_SPEECH_RECOGNITION_DATA
```


包含未受保护的语音消息。区域：Unified Messaging 标准名称：PidNameAutomaticSpeechRecognitionData 替代名称：

### AUTO_ADD_NEW_SUBS {#AUTO-ADD-NEW-SUBS}
```
public static final PidTagPropertyDescriptor AUTO_ADD_NEW_SUBS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_AUTO\_ADD\_NEW\_SUBS

### AUTO_FILL_LOCATION {#AUTO-FILL-LOCATION}
```
public static final PidLidPropertyDescriptor AUTO_FILL_LOCATION
```


指示 PidLidLocation 属性（第 2.159 节）的值是否设置为 PidTagDisplayName 属性（第 2.667 节）。区域：Meetings 标准名称：PidLidAutoFillLocation 替代名称：dispidAutoFillLocation

### AUTO_FORWARDED {#AUTO-FORWARDED}
```
public static final PidTagPropertyDescriptor AUTO_FORWARDED
```


指示 Message 对象已被自动生成或自动转发。区域：General Report Properties 标准名称：PidTagAutoForwarded 替代名称：PR\_AUTO\_FORWARDED, ptagAutoForwarded

### AUTO_FORWARD_COMMENT {#AUTO-FORWARD-COMMENT}
```
public static final PidTagPropertyDescriptor AUTO_FORWARD_COMMENT
```


包含自动生成的消息中包含的文本。区域：General Report Properties 标准名称：PidTagAutoForwardComment 替代名称：PR\_AUTO\_FORWARD\_COMMENT, PR\_AUTO\_FORWARD\_COMMENT\_A, PR\_AUTO\_FORWARD\_COMMENT\_W

### AUTO_LOG {#AUTO-LOG}
```
public static final PidLidPropertyDescriptor AUTO_LOG
```


指定应用程序是否为与此 Contact 对象关联的每个操作创建 Journal 对象。区域：Contact Properties 标准名称：PidLidAutoLog 替代名称：dispidAutoLog

### AUTO_PROCESS_STATE {#AUTO-PROCESS-STATE}
```
public static final PidLidPropertyDescriptor AUTO_PROCESS_STATE
```


指定在电子邮件消息的自动处理过程中使用的选项。区域：General Message Properties 标准名称：PidLidAutoProcessState 替代名称：dispidSniffState

### AUTO_RESPONSE_SUPPRESS {#AUTO-RESPONSE-SUPPRESS}
```
public static final PidTagPropertyDescriptor AUTO_RESPONSE_SUPPRESS
```


指定客户端或服务器应用程序是否应放弃对该消息发送自动回复。区域：Email 标准名称：PidTagAutoResponseSuppress 替代名称：PR\_AUTO\_RESPONSE\_SUPPRESS, ptagAutoResponseSuppress

### AUTO_START_CHECK {#AUTO-START-CHECK}
```
public static final PidLidPropertyDescriptor AUTO_START_CHECK
```


指定是否在执行会议开始提醒时自动启动会议应用程序。区域：会议 规范名称：PidLidAutoStartCheck 替代名称：dispidAutoStartCheck

### BILATERAL_INFO {#BILATERAL-INFO}
```
public static final PidTagPropertyDescriptor BILATERAL_INFO
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_BILATERAL\_INFO

### BILLING {#BILLING}
```
public static final PidLidPropertyDescriptor BILLING
```


指定联系人的计费信息。区域：常规邮件属性 规范名称：PidLidBilling 替代名称：dispidBilling

### BIRTHDAY {#BIRTHDAY}
```
public static final PidTagPropertyDescriptor BIRTHDAY
```


包含邮件用户生日的日期（午夜时分）。区域：联系人属性 规范名称：PidTagBirthday 替代名称：PR\_BIRTHDAY, urn:schemas:contacts:bday

### BIRTHDAY_EVENT_ENTRY_ID {#BIRTHDAY-EVENT-ENTRY-ID}
```
public static final PidLidPropertyDescriptor BIRTHDAY_EVENT_ENTRY_ID
```


指定表示联系人工生日的可选约会对象的 EntryID。区域：联系人属性 规范名称：PidLidBirthdayEventEntryId 替代名称：dispidBirthdayEventEID

### BIRTHDAY_LOCAL {#BIRTHDAY-LOCAL}
```
public static final PidLidPropertyDescriptor BIRTHDAY_LOCAL
```


指定联系人的生日。区域：联系人属性 规范名称：PidLidBirthdayLocal 替代名称：dispidApptBirthdayLocal

### BLOCK_STATUS {#BLOCK-STATUS}
```
public static final PidTagPropertyDescriptor BLOCK_STATUS
```


指示用户在邮件正文中查看外部内容（例如 HTTP 服务器上的图像链接）的偏好设置。区域：安全消息属性 规范名称：PidTagBlockStatus 替代名称：PR\_BLOCK\_STATUS, ptagBlockStatus

### BODY {#BODY}
```
public static final PidTagPropertyDescriptor BODY
```


包含纯文本格式的邮件正文文本。区域：常规邮件属性 规范名称：PidTagBody 替代名称：PR\_BODY, PR\_BODY\_A, ptagBody, PR\_BODY\_W,

### BODY_CONTENT_ID {#BODY-CONTENT-ID}
```
public static final PidTagPropertyDescriptor BODY_CONTENT_ID
```


包含与当前邮件正文对应的 GUID。区域：Exchange 规范名称：PidTagBodyContentId 替代名称：PR\_BODY\_CONTENT\_ID, PR\_BODY\_CONTENT\_ID\_A, PR\_BODY\_CONTENT\_ID\_W

### BODY_CONTENT_LOCATION {#BODY-CONTENT-LOCATION}
```
public static final PidTagPropertyDescriptor BODY_CONTENT_LOCATION
```


包含一个全局唯一的统一资源标识符（URI），用作当前邮件正文的标签。区域：MIME 属性 规范名称：PidTagBodyContentLocation 替代名称：PR\_BODY\_CONTENT\_LOCATION, PR\_BODY\_CONTENT\_LOCATION\_A, PR\_BODY\_CONTENT\_LOCATION\_W

### BODY_CRC {#BODY-CRC}
```
public static final PidTagPropertyDescriptor BODY_CRC
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_BODY\_CRC

### BODY_HTML {#BODY-HTML}
```
public static final PidTagPropertyDescriptor BODY_HTML
```


包含 Message 对象的 HTML 正文。区域：常规邮件属性 规范名称：PidTagBodyHtml 替代名称：PR\_BODY\_HTML, PR\_BODY\_HTML\_A, ptagBodyHtml, PR\_BODY\_HTML\_W

### BUSINESS_2_TELEPHONE_NUMBER {#BUSINESS-2-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor BUSINESS_2_TELEPHONE_NUMBER
```


包含邮件用户工作地点的第二电话号码。区域：联系人属性 规范名称：PidTagBusiness2TelephoneNumber 替代名称：\"PR\_BUSINESS2\_TELEPHONE\_NUMBER, PR\_BUSINESS2\_TELEPHONE\_NUMBER\_A, PR\_BUSINESS2\_TELEPHONE\_NUMBER\_W, PR\_OFFICE2\_TELEPHONE\_NUMBER,

### BUSINESS_2_TELEPHONE_NUMBERS {#BUSINESS-2-TELEPHONE-NUMBERS}
```
public static final PidTagPropertyDescriptor BUSINESS_2_TELEPHONE_NUMBERS
```


包含邮件用户工作地点的第二电话号码列表。区域：联系人属性 规范名称：PidTagBusiness2TelephoneNumbers 替代名称：PR\_BUSINESS2\_TELEPHONE\_NUMBER\_A\_MV

### BUSINESS_CARD_CARD_PICTURE {#BUSINESS-CARD-CARD-PICTURE}
```
public static final PidLidPropertyDescriptor BUSINESS_CARD_CARD_PICTURE
```


包含用于名片的图像。区域：联系人属性 规范名称：PidLidBusinessCardCardPicture 替代名称：dispidBCCardPicture

### BUSINESS_CARD_DISPLAY_DEFINITION {#BUSINESS-CARD-DISPLAY-DEFINITION}
```
public static final PidLidPropertyDescriptor BUSINESS_CARD_DISPLAY_DEFINITION
```


包含用户自定义的联系人名片显示细节。区域：联系人属性 规范名称：PidLidBusinessCardDisplayDefinition 替代名称：dispidBCDisplayDefinition

### BUSINESS_FAX_NUMBER {#BUSINESS-FAX-NUMBER}
```
public static final PidTagPropertyDescriptor BUSINESS_FAX_NUMBER
```


包含邮件用户商务传真机的电话号码。区域：联系人属性 规范名称：PidTagBusinessFaxNumber 替代名称：PR\_BUSINESS\_FAX\_NUMBER, PR\_BUSINESS\_FAX\_NUMBER\_A,

### BUSINESS_HOME_PAGE {#BUSINESS-HOME-PAGE}
```
public static final PidTagPropertyDescriptor BUSINESS_HOME_PAGE
```


包含邮件用户商务主页的 URL。区域：联系人属性 规范名称：PidTagBusinessHomePage 替代名称：PR\_BUSINESS\_HOME\_PAGE, PR\_BUSINESS\_HOME\_PAGE\_A, PR\_BUSINESS\_HOME\_PAGE\_W,

### BUSINESS_TELEPHONE_NUMBER {#BUSINESS-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor BUSINESS_TELEPHONE_NUMBER
```


包含邮件用户工作地点的主要电话号码。区域：联系人属性 规范名称：PidTagBusinessTelephoneNumber 替代名称：PR\_BUSINESS\_TELEPHONE\_NUMBER, PR\_BUSINESS\_TELEPHONE\_NUMBER\_A, PR\_BUSINESS\_TELEPHONE\_NUMBER\_W, PR\_OFFICE\_TELEPHONE\_NUMBER,

### BUSY_STATUS {#BUSY-STATUS}
```
public static final PidLidPropertyDescriptor BUSY_STATUS
```


指定用户对该对象描述的事件的可用性。区域：日历 规范名称：PidLidBusyStatus 替代名称：dispidBusyStatus

### BYTE_COUNT {#BYTE-COUNT}
```
public static final PidNamePropertyDescriptor BYTE_COUNT
```


指定附加到 Document 对象的文件的大小（字节）。区域：通用 规范名称：PidNameByteCount 替代名称：urn:schemas-microsoft-com:office:office\#Bytes

### CACHED_COLUMN_COUNT {#CACHED-COLUMN-COUNT}
```
public static final PidTagPropertyDescriptor CACHED_COLUMN_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_CACHED\_COLUMN\_COUNT

### CALENDAR_ATTENDEE_ROLE {#CALENDAR-ATTENDEE-ROLE}
```
public static final PidNamePropertyDescriptor CALENDAR_ATTENDEE_ROLE
```


指定与会者的角色。区域：通用 规范名称：PidNameCalendarAttendeeRole 替代名称：urn:schemas:calendar:attendeerole

### CALENDAR_BUSYSTATUS {#CALENDAR-BUSYSTATUS}
```
public static final PidNamePropertyDescriptor CALENDAR_BUSYSTATUS
```


指定与会者在其日历约会时是否忙碌。区域：通用 规范名称：PidNameCalendarBusystatus 替代名称：urn:schemas:calendar:busystatus

### CALENDAR_CONTACT {#CALENDAR-CONTACT}
```
public static final PidNamePropertyDescriptor CALENDAR_CONTACT
```


标识作为会议与会者的联系人的姓名。区域：通用 规范名称：PidNameCalendarContact 替代名称：urn:schemas:calendar:contact

### CALENDAR_CONTACT_URL {#CALENDAR-CONTACT-URL}
```
public static final PidNamePropertyDescriptor CALENDAR_CONTACT_URL
```


标识可在 HTML 格式中访问联系信息的 URL。区域：Common 标准名称：PidNameCalendarContactUrl 替代名称：urn:schemas:calendar:contacturl

### CALENDAR_CREATED {#CALENDAR-CREATED}
```
public static final PidNamePropertyDescriptor CALENDAR_CREATED
```


标识组织者在 UTC 时间创建约会或会议的日期和时间。区域：Common 标准名称：PidNameCalendarCreated 替代名称：urn:schemas:calendar:created

### CALENDAR_DESCRIPTION_URL {#CALENDAR-DESCRIPTION-URL}
```
public static final PidNamePropertyDescriptor CALENDAR_DESCRIPTION_URL
```


指定包含约会或会议描述的资源的 URL。区域：Common 标准名称：PidNameCalendarDescriptionUrl 替代名称：urn:schemas:calendar:descriptionurl

### CALENDAR_DURATION {#CALENDAR-DURATION}
```
public static final PidNamePropertyDescriptor CALENDAR_DURATION
```


标识约会或会议的持续时间（秒）。区域：Common 标准名称：PidNameCalendarDuration 替代名称：urn:schemas:calendar:duration

### CALENDAR_EXCEPTION_DATE {#CALENDAR-EXCEPTION-DATE}
```
public static final PidNamePropertyDescriptor CALENDAR_EXCEPTION_DATE
```


标识对重复约会的例外日期列表。区域：Common 标准名称：PidNameCalendarExceptionDate 替代名称：urn:schemas:calendar:exdate

### CALENDAR_EXCEPTION_RULE {#CALENDAR-EXCEPTION-RULE}
```
public static final PidNamePropertyDescriptor CALENDAR_EXCEPTION_RULE
```


指定对重复约会的例外规则。区域：Common 标准名称：PidNameCalendarExceptionRule 替代名称：urn:schemas:calendar:exrule

### CALENDAR_GEO_LATITUDE {#CALENDAR-GEO-LATITUDE}
```
public static final PidNamePropertyDescriptor CALENDAR_GEO_LATITUDE
```


指定约会地点的地理纬度。区域：Common 标准名称：PidNameCalendarGeoLatitude 替代名称：urn:schemas:calendar:geolatitude

### CALENDAR_GEO_LONGITUDE {#CALENDAR-GEO-LONGITUDE}
```
public static final PidNamePropertyDescriptor CALENDAR_GEO_LONGITUDE
```


指定约会地点的地理经度。区域：Common 标准名称：PidNameCalendarGeoLongitude 替代名称：urn:schemas:calendar:geolongitude

### CALENDAR_INSTANCE_TYPE {#CALENDAR-INSTANCE-TYPE}
```
public static final PidNamePropertyDescriptor CALENDAR_INSTANCE_TYPE
```


指定约会的类型。区域：Common 标准名称：PidNameCalendarInstanceType 替代名称：urn:schemas:calendar:instancetype

### CALENDAR_IS_ORGANIZER {#CALENDAR-IS-ORGANIZER}
```
public static final PidNamePropertyDescriptor CALENDAR_IS_ORGANIZER
```


指定与会者是否为约会或会议的组织者。区域：Common 标准名称：PidNameCalendarIsOrganizer 替代名称：urn:schemas:calendar:isorganizer

### CALENDAR_LAST_MODIFIED {#CALENDAR-LAST-MODIFIED}
```
public static final PidNamePropertyDescriptor CALENDAR_LAST_MODIFIED
```


指定约会最后一次修改的日期和时间（UTC）。区域：Common 标准名称：PidNameCalendarLastModified 替代名称：urn:schemas:calendar:lastmodified

### CALENDAR_LOCATION_URL {#CALENDAR-LOCATION-URL}
```
public static final PidNamePropertyDescriptor CALENDAR_LOCATION_URL
```


指定包含位置信息的 HTML 格式 URL。区域：Common 标准名称：PidNameCalendarLocationUrl 替代名称：urn:schemas:calendar:locationurl

### CALENDAR_MEETING_STATUS {#CALENDAR-MEETING-STATUS}
```
public static final PidNamePropertyDescriptor CALENDAR_MEETING_STATUS
```


指定约会或会议的状态。区域：Common 标准名称：PidNameCalendarMeetingStatus 替代名称：urn:schemas:calendar:meetingstatus

### CALENDAR_METHOD {#CALENDAR-METHOD}
```
public static final PidNamePropertyDescriptor CALENDAR_METHOD
```


指定与 Appointment 对象关联的 iCalendar 方法。区域：Common 标准名称：PidNameCalendarMethod 替代名称：urn:schemas:calendar:method

### CALENDAR_PRODUCT_ID {#CALENDAR-PRODUCT-ID}
```
public static final PidNamePropertyDescriptor CALENDAR_PRODUCT_ID
```


标识创建 iCalendar 格式流的产品。区域：Common 标准名称：PidNameCalendarProductId 替代名称：urn:schemas:calendar:prodid

### CALENDAR_RECURRENCE_ID_RANGE {#CALENDAR-RECURRENCE-ID-RANGE}
```
public static final PidNamePropertyDescriptor CALENDAR_RECURRENCE_ID_RANGE
```


指定所指的重复约会的哪些实例。区域：Common 标准名称：PidNameCalendarRecurrenceIdRange 替代名称：urn:schemas:calendar:recurrenceidrange

### CALENDAR_REMINDER_OFFSET {#CALENDAR-REMINDER-OFFSET}
```
public static final PidNamePropertyDescriptor CALENDAR_REMINDER_OFFSET
```


标识约会开始前提醒显示的秒数。区域：Common 标准名称：PidNameCalendarReminderOffset 替代名称：urn:schemas:calendar:reminderoffset

### CALENDAR_RESOURCES {#CALENDAR-RESOURCES}
```
public static final PidNamePropertyDescriptor CALENDAR_RESOURCES
```


标识约会可用的资源列表，例如会议室和视频设备。区域：Common 标准名称：PidNameCalendarResources 替代名称：urn:schemas:calendar:resources

### CALENDAR_RSVP {#CALENDAR-RSVP}
```
public static final PidNamePropertyDescriptor CALENDAR_RSVP
```


指定约会或会议的组织者是否请求响应。区域：Common 标准名称：PidNameCalendarRsvp 替代名称：urn:schemas:calendar:rsvp

### CALENDAR_SEQUENCE {#CALENDAR-SEQUENCE}
```
public static final PidNamePropertyDescriptor CALENDAR_SEQUENCE
```


指定约会版本的序列号。区域：Common 标准名称：PidNameCalendarSequence 替代名称：urn:schemas:calendar:sequence

### CALENDAR_TIME_ZONE {#CALENDAR-TIME-ZONE}
```
public static final PidNamePropertyDescriptor CALENDAR_TIME_ZONE
```


指定约会或会议的时区。区域：Common 标准名称：PidNameCalendarTimeZone 替代名称：urn:schemas:calendar:timezone

### CALENDAR_TIME_ZONE_ID {#CALENDAR-TIME-ZONE-ID}
```
public static final PidNamePropertyDescriptor CALENDAR_TIME_ZONE_ID
```


指定约会或会议的时区标识符。区域：Common 标准名称：PidNameCalendarTimeZoneId 替代名称：urn:schemas:calendar:timezoneid

### CALENDAR_TRANSPARENT {#CALENDAR-TRANSPARENT}
```
public static final PidNamePropertyDescriptor CALENDAR_TRANSPARENT
```


指定约会或会议是否对忙碌时间搜索可见。区域：Common 标准名称：PidNameCalendarTransparent 替代名称：urn:schemas:calendar:transparent

### CALENDAR_TYPE {#CALENDAR-TYPE}
```
public static final PidLidPropertyDescriptor CALENDAR_TYPE
```


包含来自 PidLidAppointmentRecur 属性（第 2.22 节）的 CalendarType 字段的值。区域：Meetings 标准名称：PidLidCalendarType 替代名称：LID\\_CALENDAR\\_TYPE

### CALENDAR_UID {#CALENDAR-UID}
```
public static final PidNamePropertyDescriptor CALENDAR_UID
```


指定约会或会议的唯一标识符。区域：Common 标准名称：PidNameCalendarUid 替代名称：urn:schemas:calendar:uid

### CALENDAR_VERSION {#CALENDAR-VERSION}
```
public static final PidNamePropertyDescriptor CALENDAR_VERSION
```


标识 iCalendar 规范的版本（如 [MS-OXCICAL] 第 2.1.3.1.1.3 节所指定），该版本是正确解释 iCalendar 对象所必需的。区域：通用 标准名称：PidNameCalendarVersion 替代名称：urn:schemas:calendar:version

### CALLBACK_TELEPHONE_NUMBER {#CALLBACK-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor CALLBACK_TELEPHONE_NUMBER
```


包含用于联系邮件用户的电话号码。区域：联系人属性 标准名称：PidTagCallbackTelephoneNumber 替代名称：PR\_CALLBACK\_TELEPHONE\_NUMBER, PR\_CALLBACK\_TELEPHONE\_NUMBER\_A,

### CALL_ID {#CALL-ID}
```
public static final PidTagPropertyDescriptor CALL_ID
```


包含与电话呼叫关联的唯一标识符。区域：统一消息 标准名称：PidTagCallId 替代名称：InternalSchemaCallID

### CAR_TELEPHONE_NUMBER {#CAR-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor CAR_TELEPHONE_NUMBER
```


包含邮件用户的汽车电话号码。区域：联系人属性 标准名称：PidTagCarTelephoneNumber 替代名称：PR\_CAR\_TELEPHONE\_NUMBER, PR\_CAR\_TELEPHONE\_NUMBER\_A,

### CATEGORIES {#CATEGORIES}
```
public static final PidLidPropertyDescriptor CATEGORIES
```


包含分配给此 Message 对象的文本标签数组。区域：通用 标准名称：PidLidCategories 替代名称：dispidCategories

### CATEGORY {#CATEGORY}
```
public static final PidNamePropertyDescriptor CATEGORY
```


指定附加到 Document 对象的文件的类别。区域：通用 标准名称：PidNameCategory 替代名称：urn:schemas-microsoft-com:office:office\#Category

### CATEG_COUNT {#CATEG-COUNT}
```
public static final PidTagPropertyDescriptor CATEG_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CATEG\_COUNT

### CC_ATTENDEES_STRING {#CC-ATTENDEES-STRING}
```
public static final PidLidPropertyDescriptor CC_ATTENDEES_STRING
```


包含所有可发送的与会者（也是可选与会者）的列表。区域：会议 标准名称：PidLidCcAttendeesString 替代名称：dispidCCAttendeesString

### CDO_RECURRENCEID {#CDO-RECURRENCEID}
```
public static final PidTagPropertyDescriptor CDO_RECURRENCEID
```


标识循环约会的特定实例。区域：Exchange 标准名称：PidTagCdoRecurrenceid 替代名称：PR\_CDO\_RECURRENCEID, urn:schemas:calendar:recurrenceid

### CHANGE_ADVISOR {#CHANGE-ADVISOR}
```
public static final PidTagPropertyDescriptor CHANGE_ADVISOR
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CHANGE\_ADVISOR

### CHANGE_HIGHLIGHT {#CHANGE-HIGHLIGHT}
```
public static final PidLidPropertyDescriptor CHANGE_HIGHLIGHT
```


指定一个位字段，指示 Meeting 对象的更改方式。区域：会议 标准名称：PidLidChangeHighlight 替代名称：dispidChangeHighlight

### CHANGE_KEY {#CHANGE-KEY}
```
public static final PidTagPropertyDescriptor CHANGE_KEY
```


包含一个结构，标识对象的最近一次更改。区域：历史属性 标准名称：PidTagChangeKey 替代名称：PR\_CHANGE\_KEY

### CHANGE_NOTIFICATION_GUID {#CHANGE-NOTIFICATION-GUID}
```
public static final PidTagPropertyDescriptor CHANGE_NOTIFICATION_GUID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CHANGE\_NOTIFICATION\_GUID

### CHANGE_NUMBER {#CHANGE-NUMBER}
```
public static final PidTagPropertyDescriptor CHANGE_NUMBER
```


包含一个结构，标识当前正在同步的消息或文件夹的最近一次更改。区域：同步 标准名称：PidTagChangeNumber 替代名称：ptagCn

### CHARACTER_COUNT {#CHARACTER-COUNT}
```
public static final PidNamePropertyDescriptor CHARACTER_COUNT
```


指定附加到 Document 对象的文件的字符数。区域：通用 标准名称：PidNameCharacterCount 替代名称：urn:schemas-microsoft-com:office:office\#Characters

### CHILDRENS_NAMES {#CHILDRENS-NAMES}
```
public static final PidTagPropertyDescriptor CHILDRENS_NAMES
```


指定联系人的子女姓名。区域：联系人属性 标准名称：PidTagChildrensNames 替代名称：PR\_CHILDRENS\_NAMES, PR\_CHILDRENS\_NAMES\_A, PR\_CHILDRENS\_NAMES\_W,

### CLASSIFICATION {#CLASSIFICATION}
```
public static final PidLidPropertyDescriptor CLASSIFICATION
```


包含已分配给关联 Message 对象的分类类别列表。区域：通用消息属性 标准名称：PidLidClassification 替代名称：dispidClassification

### CLASSIFICATION_DESCRIPTION {#CLASSIFICATION-DESCRIPTION}
```
public static final PidLidPropertyDescriptor CLASSIFICATION_DESCRIPTION
```


包含对 PidLidClassification 属性中包含的每个分类类别的可读摘要（第 2.53 节）。区域：通用消息属性 标准名称：PidLidClassificationDescription 替代名称：dispidClassDesc

### CLASSIFICATION_GUID {#CLASSIFICATION-GUID}
```
public static final PidLidPropertyDescriptor CLASSIFICATION_GUID
```


包含标识 Message 对象使用的电子邮件分类类别列表的 GUID。区域：通用消息属性 标准名称：PidLidClassificationGuid 替代名称：dispidClassGuid

### CLASSIFICATION_KEEP {#CLASSIFICATION-KEEP}
```
public static final PidLidPropertyDescriptor CLASSIFICATION_KEEP
```


指示该消息是否使用任何分类类别。区域：通用消息属性 标准名称：PidLidClassificationKeep 替代名称：dispidClassKeep

### CLASSIFIED {#CLASSIFIED}
```
public static final PidLidPropertyDescriptor CLASSIFIED
```


指示此消息的内容是否被视为机密信息。区域：通用消息属性 标准名称：PidLidClassified 替代名称：dispidClassified

### CLEAN_GLOBAL_OBJECT_ID {#CLEAN-GLOBAL-OBJECT-ID}
```
public static final PidLidPropertyDescriptor CLEAN_GLOBAL_OBJECT_ID
```


包含对象全为零的 PidLidGlobalObjectId 属性（第 2.142 节）的值。区域：会议 标准名称：PidLidCleanGlobalObjectId 替代名称：dispidCleanGlobalObjId

### CLIENT_ACTIONS {#CLIENT-ACTIONS}
```
public static final PidTagPropertyDescriptor CLIENT_ACTIONS
```


指定客户端在消息上需要执行的操作。区域：服务器端规则属性 标准名称：PidTagClientActions 替代名称：PR\_CLIENT\_ACTIONS, ptagClientActions

### CLIENT_INTENT {#CLIENT-INTENT}
```
public static final PidLidPropertyDescriptor CLIENT_INTENT
```


指示用户对该 Meeting 对象采取了哪些操作。区域：日历 标准名称：PidLidClientIntent 替代名称：dispidClientIntent

### CLIENT_SUBMIT_TIME {#CLIENT-SUBMIT-TIME}
```
public static final PidTagPropertyDescriptor CLIENT_SUBMIT_TIME
```


包含电子邮件消息提交时的当前 UTC 时间。区域：消息时间属性 标准名称：PidTagClientSubmitTime 替代名称：PR\_CLIENT\_SUBMIT\_TIME, urn:schemas:httpmail:date,

### CLIP_END {#CLIP-END}
```
public static final PidLidPropertyDescriptor CLIP_END
```


指定事件在 UTC 的结束日期和时间。区域：日历 标准名称：PidLidClipEnd 替代名称：dispidClipEnd

### CLIP_START {#CLIP-START}
```
public static final PidLidPropertyDescriptor CLIP_START
```


指定事件在 UTC 的开始日期和时间。区域：日历 标准名称：PidLidClipStart 替代名称：dispidClipStart

### CODE_PAGE_ID {#CODE-PAGE-ID}
```
public static final PidTagPropertyDescriptor CODE_PAGE_ID
```


包含用于 Unicode 到双字节字符集 (DBCS) 字符串转换的客户端代码页标识符。区域：Exchange 配置文件 标准名称：PidTagCodePageId 替代名称：PR\_CODE\_PAGE\_ID, ptagCodePageId

### COLLABORATE_DOC {#COLLABORATE-DOC}
```
public static final PidLidPropertyDescriptor COLLABORATE_DOC
```


指定用户加入会议时要启动的文档。区域：会议 标准名称：PidLidCollaborateDoc 替代名称：dispidCollaborateDoc

### COLLECTOR {#COLLECTOR}
```
public static final PidTagPropertyDescriptor COLLECTOR
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_COLLECTOR

### COMMENT {#COMMENT}
```
public static final PidTagPropertyDescriptor COMMENT
```


包含关于地址簿对象的目的或内容的注释。区域：通用 标准名称：PidTagComment 替代名称：PR\_COMMENT, PR\_COMMENT\_A, ptagComment, PR\_COMMENT\_W, DAV:comment,

### COMMENTS {#COMMENTS}
```
public static final PidNamePropertyDescriptor COMMENTS
```


指定附加到文档对象的文件的注释。区域：通用 标准名称：PidNameComments 替代名称：urn:schemas-microsoft-com:office:office\#Comments

### COMMON_END {#COMMON-END}
```
public static final PidLidPropertyDescriptor COMMON_END
```


指示消息对象的结束时间。区域：通用消息属性 标准名称：PidLidCommonEnd 替代名称：dispidCommonEnd

### COMMON_START {#COMMON-START}
```
public static final PidLidPropertyDescriptor COMMON_START
```


指示消息对象的开始时间。区域：通用消息属性 标准名称：PidLidCommonStart 替代名称：dispidCommonStart

### COMMON_VIEWS_ENTRYID {#COMMON-VIEWS-ENTRYID}
```
public static final PidTagPropertyDescriptor COMMON_VIEWS_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_COMMON\_VIEWS\_ENTRYID

### COMPANIES {#COMPANIES}
```
public static final PidLidPropertyDescriptor COMPANIES
```


包含公司名称列表，每个名称都与在 PidLidContacts 属性中指定的联系人关联（[MS-OXCMSG] 第 2.2.1.57.2 节）。区域：通用消息属性 标准名称：PidLidCompanies 替代名称：dispidCompanies, http://schemas.microsoft.com/exchange/companies

### COMPANY {#COMPANY}
```
public static final PidNamePropertyDescriptor COMPANY
```


指定创建该文件的公司。区域：通用 标准名称：PidNameCompany 替代名称：urn:schemas-microsoft-com:office:office\#Company

### COMPANY_MAIN_TELEPHONE_NUMBER {#COMPANY-MAIN-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor COMPANY_MAIN_TELEPHONE_NUMBER
```


包含邮件用户公司主电话号码。区域：联系人属性 标准名称：PidTagCompanyMainTelephoneNumber 替代名称：PR\_COMPANY\_MAIN\_PHONE\_NUMBER, PR\_COMPANY\_MAIN\_PHONE\_NUMBER\_A,

### COMPANY_NAME {#COMPANY-NAME}
```
public static final PidTagPropertyDescriptor COMPANY_NAME
```


包含邮件用户的公司名称。区域：联系人属性 标准名称：PidTagCompanyName 替代名称：PR\_COMPANY\_NAME, PR\_COMPANY\_NAME\_A, PR\_COMPANY\_NAME\_W,

### COMPUTER_NETWORK_NAME {#COMPUTER-NETWORK-NAME}
```
public static final PidTagPropertyDescriptor COMPUTER_NETWORK_NAME
```


包含邮件用户的计算机网络名称。区域：联系人属性 标准名称：PidTagComputerNetworkName 替代名称：PR\_COMPUTER\_NETWORK\_NAME, PR\_COMPUTER\_NETWORK\_NAME\_A,

### CONFERENCING_CHECK {#CONFERENCING-CHECK}
```
public static final PidLidPropertyDescriptor CONFERENCING_CHECK
```


区域：Conferencing 规范名称：PidLidConferencingCheck 别名：dispidConfCheck

### CONFERENCING_TYPE {#CONFERENCING-TYPE}
```
public static final PidLidPropertyDescriptor CONFERENCING_TYPE
```


指定会议的类型。区域：会议 标准名称：PidLidConferencingType 替代名称：dispidConfType

### CONFLICT_ENTRY_ID {#CONFLICT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor CONFLICT_ENTRY_ID
```


包含冲突解决消息的 EntryID。区域：ICS 标准名称：PidTagConflictEntryId 替代名称：PR\_CONFLICT\_ENTRYID, ptagConflictEntryId

### CONTACTS {#CONTACTS}
```
public static final PidLidPropertyDescriptor CONTACTS
```


包含在 PidLidContactLinkEntry 属性值中引用的每个地址簿 EntryID 的 PidTagDisplayName 属性（第 2.667 节）。区域：通用消息属性 标准名称：PidLidContacts 替代名称：dispidContacts

### CONTACT_ADDRTYPES {#CONTACT-ADDRTYPES}
```
public static final PidTagPropertyDescriptor CONTACT_ADDRTYPES
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTACT\_ADDRTYPES

### CONTACT_CHARACTER_SET {#CONTACT-CHARACTER-SET}
```
public static final PidLidPropertyDescriptor CONTACT_CHARACTER_SET
```


指定用于联系人对象的字符集。区域：联系人属性 标准名称：PidLidContactCharacterSet 替代名称：dispidContactCharSet

### CONTACT_COUNT {#CONTACT-COUNT}
```
public static final PidTagPropertyDescriptor CONTACT_COUNT
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTACT\_COUNT

### CONTACT_DEFAULT_ADDRESS_INDEX {#CONTACT-DEFAULT-ADDRESS-INDEX}
```
public static final PidTagPropertyDescriptor CONTACT_DEFAULT_ADDRESS_INDEX
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTACT\_DEFAULT\_ADDRESS\_INDEX

### CONTACT_EMAIL_ADDRESSES {#CONTACT-EMAIL-ADDRESSES}
```
public static final PidTagPropertyDescriptor CONTACT_EMAIL_ADDRESSES
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTACT\_EMAIL\_ADDRESSES

### CONTACT_ENTRYIDS {#CONTACT-ENTRYIDS}
```
public static final PidTagPropertyDescriptor CONTACT_ENTRYIDS
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTACT\_ENTRYIDS

### CONTACT_ITEM_DATA {#CONTACT-ITEM-DATA}
```
public static final PidLidPropertyDescriptor CONTACT_ITEM_DATA
```


指定应用程序用户界面中用于帮助显示联系信息的可见字段。区域：联系人属性 标准名称：PidLidContactItemData 替代名称：dispidContactItemData

### CONTACT_LINKED_GLOBAL_ADDRESS_LIST_ENTRY_ID {#CONTACT-LINKED-GLOBAL-ADDRESS-LIST-ENTRY-ID}
```
public static final PidLidPropertyDescriptor CONTACT_LINKED_GLOBAL_ADDRESS_LIST_ENTRY_ID
```


指定重复联系人链接的 GAL 联系人的 EntryID。区域：联系人属性 标准名称：PidLidContactLinkedGlobalAddressListEntryId 替代名称：dispidContactLinkedGALEntryID

### CONTACT_LINK_ENTRY {#CONTACT-LINK-ENTRY}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_ENTRY
```


包含 PidLidContacts 属性的元素（第 2.77 节）。区域：联系人属性 标准名称：PidLidContactLinkEntry 替代名称：dispidContactLinkEntry

### CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_ID {#CONTACT-LINK-GLOBAL-ADDRESS-LIST-LINK-ID}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_ID
```


指定重复联系人链接的 GAL 联系人的 GUID。区域：联系人属性 标准名称：PidLidContactLinkGlobalAddressListLinkId 替代名称：dispidContactLinkGALLinkID

### CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_STATE {#CONTACT-LINK-GLOBAL-ADDRESS-LIST-LINK-STATE}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_GLOBAL_ADDRESS_LIST_LINK_STATE
```


指定 GAL 联系人与重复联系人之间链接的状态。区域：联系人属性 标准名称：PidLidContactLinkGlobalAddressListLinkState 替代名称：dispidContactLinkGALLinkState

### CONTACT_LINK_LINK_REJECT_HISTORY {#CONTACT-LINK-LINK-REJECT-HISTORY}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_LINK_REJECT_HISTORY
```


包含先前因链接重复联系人而被拒绝的 GAL 联系人列表。区域：联系人属性 标准名称：PidLidContactLinkLinkRejectHistory 替代名称：dispidContactLinkLinkRejectHistory

### CONTACT_LINK_NAME {#CONTACT-LINK-NAME}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_NAME
```


区域：联系人属性 标准名称：PidLidContactLinkName 替代名称：dispidContactLinkName

### CONTACT_LINK_SEARCH_KEY {#CONTACT-LINK-SEARCH-KEY}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_SEARCH_KEY
```


包含由 Message 对象链接的 Contact 对象的 SearchKey 列表。区域：联系人属性 标准名称：PidLidContactLinkSearchKey 替代名称：dispidContactLinkSearchKey

### CONTACT_LINK_SMTP_ADDRESS_CACHE {#CONTACT-LINK-SMTP-ADDRESS-CACHE}
```
public static final PidLidPropertyDescriptor CONTACT_LINK_SMTP_ADDRESS_CACHE
```


包含联系人使用的 SMTP 地址列表。区域：联系人属性 标准名称：PidLidContactLinkSMTPAddressCache 替代名称：dispidContactLinkSMTPAddressCache

### CONTACT_USER_FIELD_1 {#CONTACT-USER-FIELD-1}
```
public static final PidLidPropertyDescriptor CONTACT_USER_FIELD_1
```


包含用于向 Contact 对象的名片表示添加自定义文本的文字。区域：联系人属性 标准名称：PidLidContactUserField1 替代名称：dispidContactUserField1

### CONTACT_USER_FIELD_2 {#CONTACT-USER-FIELD-2}
```
public static final PidLidPropertyDescriptor CONTACT_USER_FIELD_2
```


包含用于向 Contact 对象的名片表示添加自定义文本的文字。区域：联系人属性 标准名称：PidLidContactUserField2 替代名称：dispidContactUserField2

### CONTACT_USER_FIELD_3 {#CONTACT-USER-FIELD-3}
```
public static final PidLidPropertyDescriptor CONTACT_USER_FIELD_3
```


包含用于向 Contact 对象的名片表示添加自定义文本的文字。区域：联系人属性 标准名称：PidLidContactUserField3 替代名称：dispidContactUserField3

### CONTACT_USER_FIELD_4 {#CONTACT-USER-FIELD-4}
```
public static final PidLidPropertyDescriptor CONTACT_USER_FIELD_4
```


包含用于向 Contact 对象的名片表示添加自定义文本的文字。区域：联系人属性 标准名称：PidLidContactUserField4 替代名称：dispidContactUserField4

### CONTACT_VERSION {#CONTACT-VERSION}
```
public static final PidTagPropertyDescriptor CONTACT_VERSION
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTACT\_VERSION

### CONTAINER_CLASS {#CONTAINER-CLASS}
```
public static final PidTagPropertyDescriptor CONTAINER_CLASS
```


包含描述文件夹中 Message 对象类型的字符串值。区域：容器属性 标准名称：PidTagContainerClass 替代名称：PR\_CONTAINER\_CLASS, PR\_CONTAINER\_CLASS\_A, ptagContainerClass, PR\_CONTAINER\_CLASS\_W,

### CONTAINER_CONTENTS {#CONTAINER-CONTENTS}
```
public static final PidTagPropertyDescriptor CONTAINER_CONTENTS
```


始终为空。NSPI 服务器为分发列表定义此值，其他对象不存在此值。区域：容器属性 标准名称：PidTagContainerContents 替代名称：PR\_CONTAINER\_CONTENTS, ptagContainerContents

### CONTAINER_FLAGS {#CONTAINER-FLAGS}
```
public static final PidTagPropertyDescriptor CONTAINER_FLAGS
```


包含描述地址簿容器功能的标志位掩码。区域：地址簿 标准名称：PidTagContainerFlags 替代名称：PR\_CONTAINER\_FLAGS

### CONTAINER_HIERARCHY {#CONTAINER-HIERARCHY}
```
public static final PidTagPropertyDescriptor CONTAINER_HIERARCHY
```


标识当前文件夹的所有子文件夹。区域：容器属性 标准名称：PidTagContainerHierarchy 替代名称：PR\_CONTAINER\_HIERARCHY, ptagContainerHierarchy

### CONTAINER_MODIFY_VERSION {#CONTAINER-MODIFY-VERSION}
```
public static final PidTagPropertyDescriptor CONTAINER_MODIFY_VERSION
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTAINER\_MODIFY\_VERSION

### CONTENTS_SORT_ORDER {#CONTENTS-SORT-ORDER}
```
public static final PidTagPropertyDescriptor CONTENTS_SORT_ORDER
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTENTS\_SORT\_ORDER

### CONTENTS_SYNCHRONIZER {#CONTENTS-SYNCHRONIZER}
```
public static final PidTagPropertyDescriptor CONTENTS_SYNCHRONIZER
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTENTS\_SYNCHRONIZER

### CONTENT_BASE {#CONTENT-BASE}
```
public static final PidNamePropertyDescriptor CONTENT_BASE
```


指定 MIME Content-Base 头的值，该头定义用于解析邮件正文中相对 URL 的基础 URI。区域：电子邮件 标准名称：PidNameContentBase 替代名称：BodyContentBase

### CONTENT_CLASS {#CONTENT-CLASS}
```
public static final PidNamePropertyDescriptor CONTENT_CLASS
```


包含标识 Message 对象内容类型的字符串。区域：电子邮件 标准名称：PidNameContentClass 替代名称：DAV:contentclass, urn:schemas:mailheader:content-class

### CONTENT_CONFIDENTIALITY_ALGORITHM_ID {#CONTENT-CONFIDENTIALITY-ALGORITHM-ID}
```
public static final PidTagPropertyDescriptor CONTENT_CONFIDENTIALITY_ALGORITHM_ID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTENT\_CONFIDENTIALITY\_ALGORITHM\_ID

### CONTENT_CORRELATOR {#CONTENT-CORRELATOR}
```
public static final PidTagPropertyDescriptor CONTENT_CORRELATOR
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_CONTENT\_CORRELATOR

### CONTENT_COUNT {#CONTENT-COUNT}
```
public static final PidTagPropertyDescriptor CONTENT_COUNT
```


指定标题行下方的行数。区域：文件夹属性 标准名称：PidTagContentCount 替代名称：PR\_CONTENT\_COUNT, ptagContentCount, DAV:visiblecount

### CONTENT_FILTER_SPAM_CONFIDENCE_LEVEL {#CONTENT-FILTER-SPAM-CONFIDENCE-LEVEL}
```
public static final PidTagPropertyDescriptor CONTENT_FILTER_SPAM_CONFIDENCE_LEVEL
```


指示消息为垃圾邮件的置信度级别。区域：安全消息属性 标准名称：PidTagContentFilterSpamConfidenceLevel 替代名称：PR\_CONTENT\_FILTER\_SCL, ptagContentFilterSCL

### CONTENT_IDENTIFIER {#CONTENT-IDENTIFIER}
```
public static final PidTagPropertyDescriptor CONTENT_IDENTIFIER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTENT\_IDENTIFIER

### CONTENT_INTEGRITY_CHECK {#CONTENT-INTEGRITY-CHECK}
```
public static final PidTagPropertyDescriptor CONTENT_INTEGRITY_CHECK
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTENT\_INTEGRITY\_CHECK

### CONTENT_LENGTH {#CONTENT-LENGTH}
```
public static final PidTagPropertyDescriptor CONTENT_LENGTH
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTENT\_LENGTH

### CONTENT_RETURN_REQUESTED {#CONTENT-RETURN-REQUESTED}
```
public static final PidTagPropertyDescriptor CONTENT_RETURN_REQUESTED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTENT\_RETURN\_REQUESTED

### CONTENT_SEARCH_KEY {#CONTENT-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor CONTENT_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTENT\_SEARCH\_KEY

### CONTENT_TYPE {#CONTENT-TYPE}
```
public static final PidNamePropertyDescriptor CONTENT_TYPE
```


指定正文部分内容的类型。区域：电子邮件 规范名称：PidNameContentType 备用名称：urn:schemas:mailheader:content-type

### CONTENT_UNREAD_COUNT {#CONTENT-UNREAD-COUNT}
```
public static final PidTagPropertyDescriptor CONTENT_UNREAD_COUNT
```


指定在标题行下方、PidTagRead 属性（第 2.869 节）设置为 FALSE 的行数。区域：文件夹属性 规范名称：PidTagContentUnreadCount 备用名称：PR\_CONTENT\_UNREAD, ptagContentUnread, urn:schemas:httpmail:unreadcount

### CONTROL_FLAGS {#CONTROL-FLAGS}
```
public static final PidTagPropertyDescriptor CONTROL_FLAGS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTROL\_FLAGS

### CONTROL_ID {#CONTROL-ID}
```
public static final PidTagPropertyDescriptor CONTROL_ID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTROL\_ID

### CONTROL_STRUCTURE {#CONTROL-STRUCTURE}
```
public static final PidTagPropertyDescriptor CONTROL_STRUCTURE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTROL\_STRUCTURE

### CONTROL_TYPE {#CONTROL-TYPE}
```
public static final PidTagPropertyDescriptor CONTROL_TYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONTROL\_TYPE

### CONVERSATION_ACTION_LAST_APPLIED_TIME {#CONVERSATION-ACTION-LAST-APPLIED-TIME}
```
public static final PidLidPropertyDescriptor CONVERSATION_ACTION_LAST_APPLIED_TIME
```


包含以 UTC 为单位的时间，即 Email 对象在会话中最后一次收到的时间，或用户最后一次修改会话操作的时间，以较晚者为准。区域：会话操作 规范名称：PidLidConversationActionLastAppliedTime 备用名称：dispidConvActionLastAppliedTime

### CONVERSATION_ACTION_MAX_DELIVERY_TIME {#CONVERSATION-ACTION-MAX-DELIVERY-TIME}
```
public static final PidLidPropertyDescriptor CONVERSATION_ACTION_MAX_DELIVERY_TIME
```


包含 PidTagMessageDeliveryTime 属性（客户端会话操作章节）的最大值。区域：会话操作 规范名称：PidLidConversationActionMaxDeliveryTime 备用名称：dispidConvActionMaxDeliveryTime

### CONVERSATION_ACTION_MOVE_FOLDER_EID {#CONVERSATION-ACTION-MOVE-FOLDER-EID}
```
public static final PidLidPropertyDescriptor CONVERSATION_ACTION_MOVE_FOLDER_EID
```


包含目标文件夹的 EntryID。区域：会话操作 规范名称：PidLidConversationActionMoveFolderEid 备用名称：dispidConvActionMoveFolderEid

### CONVERSATION_ACTION_MOVE_STORE_EID {#CONVERSATION-ACTION-MOVE-STORE-EID}
```
public static final PidLidPropertyDescriptor CONVERSATION_ACTION_MOVE_STORE_EID
```


包含移动到不同邮件存储中某文件夹的 EntryID。区域：会话操作 规范名称：PidLidConversationActionMoveStoreEid 备用名称：dispidConvActionMoveStoreEid

### CONVERSATION_ACTION_VERSION {#CONVERSATION-ACTION-VERSION}
```
public static final PidLidPropertyDescriptor CONVERSATION_ACTION_VERSION
```


包含会话操作 FAI 消息的版本。区域：会话操作 规范名称：PidLidConversationActionVersion 备用名称：dispidConvActionVersion

### CONVERSATION_ID {#CONVERSATION-ID}
```
public static final PidTagPropertyDescriptor CONVERSATION_ID
```


包含从其他会话相关属性派生的计算值。区域：会话 规范名称：PidTagConversationId 备用名称：PR\_CONVERSATION\_ID

### CONVERSATION_INDEX {#CONVERSATION-INDEX}
```
public static final PidTagPropertyDescriptor CONVERSATION_INDEX
```


指示此邮件在会话线程中的相对位置。区域：常规邮件属性 规范名称：PidTagConversationIndex 备用名称：PR\_CONVERSATION\_INDEX, ptagConversationIndex

### CONVERSATION_INDEX_TRACKING {#CONVERSATION-INDEX-TRACKING}
```
public static final PidTagPropertyDescriptor CONVERSATION_INDEX_TRACKING
```


指示是否使用 PidTagConversationIndex 属性（第 2.641 节）的 GUID 部分来计算 PidTagConversationId 属性（第 2.640 节）。区域：会话 规范名称：PidTagConversationIndexTracking 备用名称：PR\_CONVERSATION\_INDEX\_TRACKING

### CONVERSATION_KEY {#CONVERSATION-KEY}
```
public static final PidTagPropertyDescriptor CONVERSATION_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONVERSATION\_KEY

### CONVERSATION_PROCESSED {#CONVERSATION-PROCESSED}
```
public static final PidLidPropertyDescriptor CONVERSATION_PROCESSED
```


指定在会话操作处理中使用的顺序号。区域：会话操作 规范名称：PidLidConversationProcessed 备用名称：dispidConvExLegacyProcessedRand

### CONVERSATION_TOPIC {#CONVERSATION-TOPIC}
```
public static final PidTagPropertyDescriptor CONVERSATION_TOPIC
```


包含原始主题的不变副本。区域：常规邮件属性 规范名称：PidTagConversationTopic 备用名称：PR\_CONVERSATION\_TOPIC, PR\_CONVERSATION\_TOPIC\_A,

### CONVERSION_EITS {#CONVERSION-EITS}
```
public static final PidTagPropertyDescriptor CONVERSION_EITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONVERSION\_EITS

### CONVERSION_PROHIBITED {#CONVERSION-PROHIBITED}
```
public static final PidTagPropertyDescriptor CONVERSION_PROHIBITED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONVERSION\_PROHIBITED

### CONVERSION_WITH_LOSS_PROHIBITED {#CONVERSION-WITH-LOSS-PROHIBITED}
```
public static final PidTagPropertyDescriptor CONVERSION_WITH_LOSS_PROHIBITED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_CONVERSION\_WITH\_LOSS\_PROHIBITED

### CONVERTED_EITS {#CONVERTED-EITS}
```
public static final PidTagPropertyDescriptor CONVERTED_EITS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_CONVERTED\_EITS

### CORRELATE {#CORRELATE}
```
public static final PidTagPropertyDescriptor CORRELATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_CORRELATE

### CORRELATE_MTSID {#CORRELATE-MTSID}
```
public static final PidTagPropertyDescriptor CORRELATE_MTSID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_CORRELATE\_MTSID

### COUNTRY {#COUNTRY}
```
public static final PidTagPropertyDescriptor COUNTRY
```


包含邮件用户的国家/地区名称。区域：联系人属性 规范名称： PidTagCountry 备用名称： PR\_COUNTRY, PR\_COUNTRY\_A, PR\_COUNTRY\_W, PR\_BUSINESS\_ADDRESS\_COUNTRY, PR\_BUSINESS\_ADDRESS\_COUNTRY\_A,

### CREATE_DATE_TIME_READ_ONLY {#CREATE-DATE-TIME-READ-ONLY}
```
public static final PidNamePropertyDescriptor CREATE_DATE_TIME_READ_ONLY
```


指定文件首次创建的时间（UTC）。区域：通用 规范名称： PidNameCreateDateTimeReadOnly 备用名称： urn:schemas-microsoft-com:office:office\#Created

### CREATE_TEMPLATES {#CREATE-TEMPLATES}
```
public static final PidTagPropertyDescriptor CREATE_TEMPLATES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_CREATE\_TEMPLATES

### CREATION_TIME {#CREATION-TIME}
```
public static final PidTagPropertyDescriptor CREATION_TIME
```


包含对象创建的时间（UTC）。区域：消息时间属性 规范名称： PidTagCreationTime 备用名称： PR\_CREATION\_TIME, ptagCreationTime, DAV:creationdate

### CREATION_VERSION {#CREATION-VERSION}
```
public static final PidTagPropertyDescriptor CREATION_VERSION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_CREATION\_VERSION

### CREATOR_ENTRY_ID {#CREATOR-ENTRY-ID}
```
public static final PidTagPropertyDescriptor CREATOR_ENTRY_ID
```


指定消息的原始作者（根据其通讯簿 EntryID）。区域：标识属性 规范名称： PidTagCreatorEntryId 备用名称： PR\_CREATOR\_ENTRYID, ptagCreatorEntryId

### CREATOR_NAME {#CREATOR-NAME}
```
public static final PidTagPropertyDescriptor CREATOR_NAME
```


包含消息对象创建者的名称。区域：常规消息属性 规范名称： PidTagCreatorName 备用名称： PR\_CREATOR\_NAME, PR\_CREATOR\_NAME\_A, ptagCreatorName, PR\_CREATOR\_NAME\_W

### CROSS_REFERENCE {#CROSS-REFERENCE}
```
public static final PidNamePropertyDescriptor CROSS_REFERENCE
```


包含主机名（省略域）以及以空格分隔的冒号分隔的新闻组名称和消息编号对列表。区域：电子邮件 规范名称： PidNameCrossReference 备用名称： urn:schemas:mailheader:xref

### CURRENT_VERSION {#CURRENT-VERSION}
```
public static final PidLidPropertyDescriptor CURRENT_VERSION
```


指定发送消息的客户端应用程序的构建号。区域：常规消息属性 规范名称： PidLidCurrentVersion 备用名称： dispidCurrentVersion

### CURRENT_VERSION_NAME {#CURRENT-VERSION-NAME}
```
public static final PidLidPropertyDescriptor CURRENT_VERSION_NAME
```


指定发送消息的客户端应用程序的名称。区域：常规消息属性 规范名称： PidLidCurrentVersionName 备用名称： dispidCurrentVersionName

### CUSTOMER_ID {#CUSTOMER-ID}
```
public static final PidTagPropertyDescriptor CUSTOMER_ID
```


包含邮件用户的客户识别号。区域：联系人属性 规范名称： PidTagCustomerId 备用名称： PR\_CUSTOMER\_ID, PR\_CUSTOMER\_ID\_A, PR\_CUSTOMER\_ID\_W,

### DAM_BACK_PATCHED {#DAM-BACK-PATCHED}
```
public static final PidTagPropertyDescriptor DAM_BACK_PATCHED
```


指示服务器是否已更新延迟操作消息（DAM）。区域：服务器端规则属性 规范名称： PidTagDamBackPatched 备用名称： PR\_DAM\_BACK\_PATCHED, ptagDamBackPatched

### DAM_ORIGINAL_ENTRY_ID {#DAM-ORIGINAL-ENTRY-ID}
```
public static final PidTagPropertyDescriptor DAM_ORIGINAL_ENTRY_ID
```


包含客户端需要处理的已投递消息的 EntryID。区域：服务器端规则属性 规范名称： PidTagDamOriginalEntryId 备用名称： PR\_DAM\_ORIGINAL\_ENTRYID

### DAV_ID {#DAV-ID}
```
public static final PidNamePropertyDescriptor DAV_ID
```


指定日历项的唯一 ID。区域：通用 规范名称： PidNameDavId 备用名称： DAV:id

### DAV_IS_COLLECTION {#DAV-IS-COLLECTION}
```
public static final PidNamePropertyDescriptor DAV_IS_COLLECTION
```


指示日历对象是否为集合。区域：通用 规范名称： PidNameDavIsCollection 备用名称： DAV:iscollection

### DAV_IS_STRUCTURED_DOCUMENT {#DAV-IS-STRUCTURED-DOCUMENT}
```
public static final PidNamePropertyDescriptor DAV_IS_STRUCTURED_DOCUMENT
```


指示日历对象是否为结构化文档。区域：通用 规范名称： PidNameDavIsStructuredDocument 备用名称： DAV:isstructureddocument

### DAV_PARENT_NAME {#DAV-PARENT-NAME}
```
public static final PidNamePropertyDescriptor DAV_PARENT_NAME
```


指定包含日历对象的文件夹对象的名称。区域：通用 规范名称： PidNameDavParentName 备用名称： DAV:parentname

### DAV_UID {#DAV-UID}
```
public static final PidNamePropertyDescriptor DAV_UID
```


指定项目的唯一标识符。区域：通用 规范名称： PidNameDavUid 备用名称： DAV:uid

### DAY_INTERVAL {#DAY-INTERVAL}
```
public static final PidLidPropertyDescriptor DAY_INTERVAL
```


标识重复模式的天间隔。区域：会议 规范名称： PidLidDayInterval 备用名称： LID\_DAY\_INTERVAL

### DAY_OF_MONTH {#DAY-OF-MONTH}
```
public static final PidLidPropertyDescriptor DAY_OF_MONTH
```


标识约会或会议的月份中的天数。区域：日历 规范名称： PidLidDayOfMonth 备用名称：

### DEFAULT_POST_MESSAGE_CLASS {#DEFAULT-POST-MESSAGE-CLASS}
```
public static final PidTagPropertyDescriptor DEFAULT_POST_MESSAGE_CLASS
```


包含对象的消息类。区域：MapiContainer 规范名称： PidTagDefaultPostMessageClass 备用名称： PR\_DEF\_POST\_MSGCLASS

### DEFAULT_PROFILE {#DEFAULT-PROFILE}
```
public static final PidTagPropertyDescriptor DEFAULT_PROFILE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DEFAULT\_PROFILE

### DEFAULT_STORE {#DEFAULT-STORE}
```
public static final PidTagPropertyDescriptor DEFAULT_STORE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DEFAULT\_STORE

### DEFAULT_VIEW_ENTRYID {#DEFAULT-VIEW-ENTRYID}
```
public static final PidTagPropertyDescriptor DEFAULT_VIEW_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DEFAULT\_VIEW\_ENTRYID

### DEFERRED_ACTION_MESSAGE_ORIGINAL_ENTRY_ID {#DEFERRED-ACTION-MESSAGE-ORIGINAL-ENTRY-ID}
```
public static final PidTagPropertyDescriptor DEFERRED_ACTION_MESSAGE_ORIGINAL_ENTRY_ID
```


包含 DAM 的服务器 EntryID。区域： Server-side Rules Properties 规范名称： PidTagDeferredActionMessageOriginalEntryId 备用名称： PR\_DAM\_ORIG\_MSG\_SVREID, ptagDamOrgMsgSvrEID

### DEFERRED_DELIVERY_TIME {#DEFERRED-DELIVERY-TIME}
```
public static final PidTagPropertyDescriptor DEFERRED_DELIVERY_TIME
```


包含发送方希望交付消息的日期和时间（UTC）。区域： MapiEnvelope 规范名称： PidTagDeferredDeliveryTime 备用名称： PR\_DEFERRED\_DELIVERY\_TIME, ptagDeferredDeliveryTime,

### DEFERRED_SEND_NUMBER {#DEFERRED-SEND-NUMBER}
```
public static final PidTagPropertyDescriptor DEFERRED_SEND_NUMBER
```


包含用于计算延迟发送消息时长的数字。区域： MapiStatus 规范名称： PidTagDeferredSendNumber 备用名称： PR\_DEFERRED\_SEND\_NUMBER

### DEFERRED_SEND_TIME {#DEFERRED-SEND-TIME}
```
public static final PidTagPropertyDescriptor DEFERRED_SEND_TIME
```


包含客户端希望延迟发送消息的时间量。区域： MapiStatus 规范名称： PidTagDeferredSendTime 备用名称： PR\_DEFERRED\_SEND\_TIME, ptagDeferredSendTime

### DEFERRED_SEND_UNITS {#DEFERRED-SEND-UNITS}
```
public static final PidTagPropertyDescriptor DEFERRED_SEND_UNITS
```


指定与 PidTagDeferredSendNumber 属性（第 2.654 节）值一起使用的时间单位乘数。区域： MapiStatus 规范名称： PidTagDeferredSendUnits 备用名称： PR\_DEFERRED\_SEND\_UNITS

### DEF_CREATE_DL {#DEF-CREATE-DL}
```
public static final PidTagPropertyDescriptor DEF_CREATE_DL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DEF\_CREATE\_DL

### DEF_CREATE_MAILUSER {#DEF-CREATE-MAILUSER}
```
public static final PidTagPropertyDescriptor DEF_CREATE_MAILUSER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DEF\_CREATE\_MAILUSER

### DELEGATED_BY_RULE {#DELEGATED-BY-RULE}
```
public static final PidTagPropertyDescriptor DELEGATED_BY_RULE
```


指定消息是否因触发委托转发规则而被转发。区域： MapiStatus 规范名称： PidTagDelegatedByRule 备用名称： PR\_DELEGATED\_BY\_RULE

### DELEGATE_FLAGS {#DELEGATE-FLAGS}
```
public static final PidTagPropertyDescriptor DELEGATE_FLAGS
```


指示委托人是否可以查看标记为私有的 Message 对象。区域： MessageClassDefinedTransmittable 规范名称： PidTagDelegateFlags 备用名称： PR\_DELEGATE\_FLAGS, ptagDelegateFlags

### DELEGATE_MAIL {#DELEGATE-MAIL}
```
public static final PidLidPropertyDescriptor DELEGATE_MAIL
```


指示委托人是否对会议请求作出响应。区域： Meetings 规范名称： PidLidDelegateMail 备用名称： LID\_DELEGATE\_MAIL

### DELEGATION {#DELEGATION}
```
public static final PidTagPropertyDescriptor DELEGATION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELEGATION

### DELETED_ASSOC_MESSAGE_SIZE_EXTENDED {#DELETED-ASSOC-MESSAGE-SIZE-EXTENDED}
```
public static final PidTagPropertyDescriptor DELETED_ASSOC_MESSAGE_SIZE_EXTENDED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELETED\_ASSOC\_MESSAGE\_SIZE\_EXTENDED

### DELETED_ASSOC_MSG_COUNT {#DELETED-ASSOC-MSG-COUNT}
```
public static final PidTagPropertyDescriptor DELETED_ASSOC_MSG_COUNT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELETED\_ASSOC\_MSG\_COUNT

### DELETED_COUNT_TOTAL {#DELETED-COUNT-TOTAL}
```
public static final PidTagPropertyDescriptor DELETED_COUNT_TOTAL
```


包含已从文件夹删除的消息总数，不包括子文件夹中删除的消息。区域： Server 规范名称： PidTagDeletedCountTotal 备用名称： PR\_DELETED\_COUNT\_TOTAL, ptagDeleteCountTotal

### DELETED_FOLDER_COUNT {#DELETED-FOLDER-COUNT}
```
public static final PidTagPropertyDescriptor DELETED_FOLDER_COUNT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELETED\_FOLDER\_COUNT

### DELETED_MESSAGE_SIZE_EXTENDED {#DELETED-MESSAGE-SIZE-EXTENDED}
```
public static final PidTagPropertyDescriptor DELETED_MESSAGE_SIZE_EXTENDED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELETED\_MESSAGE\_SIZE\_EXTENDED

### DELETED_MSG_COUNT {#DELETED-MSG-COUNT}
```
public static final PidTagPropertyDescriptor DELETED_MSG_COUNT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELETED\_MSG\_COUNT

### DELETED_NORMAL_MESSAGE_SIZE_EXTENDED {#DELETED-NORMAL-MESSAGE-SIZE-EXTENDED}
```
public static final PidTagPropertyDescriptor DELETED_NORMAL_MESSAGE_SIZE_EXTENDED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELETED\_NORMAL\_MESSAGE\_SIZE\_EXTENDED

### DELETED_ON {#DELETED-ON}
```
public static final PidTagPropertyDescriptor DELETED_ON
```


指定项目或文件夹在 UTC 时间下被软删除的时间。区域： ExchangeFolder 规范名称： PidTagDeletedOn 备用名称： PR\_DELETED\_ON, ptagDeletedOn, urn:schemas:httpmail:deletedon

### DELETE_AFTER_SUBMIT {#DELETE-AFTER-SUBMIT}
```
public static final PidTagPropertyDescriptor DELETE_AFTER_SUBMIT
```


指示原始消息在发送后将被删除。区域： MapiNonTransmittable 规范名称： PidTagDeleteAfterSubmit 备用名称： PR\_DELETE\_AFTER\_SUBMIT, ptagDeleteAfterSubmit

### DELIVERY_POINT {#DELIVERY-POINT}
```
public static final PidTagPropertyDescriptor DELIVERY_POINT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELIVERY\_POINT

### DELIVER_TIME {#DELIVER-TIME}
```
public static final PidTagPropertyDescriptor DELIVER_TIME
```


包含送达状态通知（如 [RFC3464] 所指定）或消息处置通知（如 [RFC3798] 所指定）的送达时间。区域： Email 规范名称： PidTagDeliverTime 备用名称： PR\_DELIVER\_TIME, ptagDeliverTime

### DELTAX {#DELTAX}
```
public static final PidTagPropertyDescriptor DELTAX
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELTAX

### DELTAY {#DELTAY}
```
public static final PidTagPropertyDescriptor DELTAY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DELTAY

### DEPARTMENT {#DEPARTMENT}
```
public static final PidLidPropertyDescriptor DEPARTMENT
```


服务器会忽略此属性，客户端将其设置为空字符串。区域：联系人属性 规范名称： PidLidDepartment 备用名称： dispidDepartment

### DEPARTMENT_NAME {#DEPARTMENT-NAME}
```
public static final PidTagPropertyDescriptor DEPARTMENT_NAME
```


包含邮件用户所在部门的名称。区域：MapiMailUser 规范名称： PidTagDepartmentName 备用名称： PR\_DEPARTMENT\_NAME, PR\_DEPARTMENT\_NAME\_A, PR\_DEPARTMENT\_NAME\_W,

### DEPTH {#DEPTH}
```
public static final PidTagPropertyDescriptor DEPTH
```


指定给定行所在的嵌套类别数量。区域：MapiCommon 规范名称： PidTagDepth 备用名称： PR\_DEPTH, ptagDepth

### DESIGN_IN_PROGRESS {#DESIGN-IN-PROGRESS}
```
public static final PidTagPropertyDescriptor DESIGN_IN_PROGRESS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DESIGN\_IN\_PROGRESS

### DETAILS_TABLE {#DETAILS-TABLE}
```
public static final PidTagPropertyDescriptor DETAILS_TABLE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DETAILS\_TABLE

### DIRECTORY {#DIRECTORY}
```
public static final PidLidPropertyDescriptor DIRECTORY
```


指定要使用的目录服务器。区域：会议 规范名称： PidLidDirectory 备用名称： dispidDirectory

### DISABLE_FULL_FIDELITY {#DISABLE-FULL-FIDELITY}
```
public static final PidTagPropertyDescriptor DISABLE_FULL_FIDELITY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISABLE\_FULL\_FIDELITY

### DISABLE_WINSOCK {#DISABLE-WINSOCK}
```
public static final PidTagPropertyDescriptor DISABLE_WINSOCK
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISABLE\_WINSOCK

### DISCARD_REASON {#DISCARD-REASON}
```
public static final PidTagPropertyDescriptor DISCARD_REASON
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISCARD\_REASON

### DISCLOSE_RECIPIENTS {#DISCLOSE-RECIPIENTS}
```
public static final PidTagPropertyDescriptor DISCLOSE_RECIPIENTS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISCLOSE\_RECIPIENTS

### DISCLOSURE_OF_RECIPIENTS {#DISCLOSURE-OF-RECIPIENTS}
```
public static final PidTagPropertyDescriptor DISCLOSURE_OF_RECIPIENTS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISCLOSURE\_OF\_RECIPIENTS

### DISCRETE_VALUES {#DISCRETE-VALUES}
```
public static final PidTagPropertyDescriptor DISCRETE_VALUES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISCRETE\_VALUES

### DISC_VAL {#DISC-VAL}
```
public static final PidTagPropertyDescriptor DISC_VAL
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_DISC\_VAL

### DISPLAY_BCC {#DISPLAY-BCC}
```
public static final PidTagPropertyDescriptor DISPLAY_BCC
```


包含盲碳抄送 (Bcc) 收件人的显示名称列表。区域：消息属性 规范名称： PidTagDisplayBcc 备用名称： PR\_DISPLAY\_BCC, PR\_DISPLAY\_BCC\_A, ptagDisplayBcc, PR\_DISPLAY\_BCC\_W,

### DISPLAY_CC {#DISPLAY-CC}
```
public static final PidTagPropertyDescriptor DISPLAY_CC
```


包含抄送 (Cc) 收件人的显示名称列表。区域：消息属性 规范名称： PidTagDisplayCc 备用名称： PR\_DISPLAY\_CC, PR\_DISPLAY\_CC\_A, ptagDisplayCc, PR\_DISPLAY\_CC\_W,

### DISPLAY_NAME {#DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor DISPLAY_NAME
```


包含文件夹的显示名称。区域：MapiCommon 规范名称： PidTagDisplayName 备用名称： PR\_DISPLAY\_NAME, PR\_DISPLAY\_NAME\_A, ptagDisplayName,

### DISPLAY_NAME_PREFIX {#DISPLAY-NAME-PREFIX}
```
public static final PidTagPropertyDescriptor DISPLAY_NAME_PREFIX
```


包含邮件用户的尊称。区域：MapiMailUser 规范名称： PidTagDisplayNamePrefix 备用名称： PR\_DISPLAY\_NAME\_PREFIX, PR\_DISPLAY\_NAME\_PREFIX\_A,

### DISPLAY_TO {#DISPLAY-TO}
```
public static final PidTagPropertyDescriptor DISPLAY_TO
```


当电子邮件有主要收件人时，包含主要收件人显示名称的列表，名称之间用分号分隔。区域：消息属性 规范名称： PidTagDisplayTo 备用名称： PR\_DISPLAY\_TO, PR\_DISPLAY\_TO\_A, ptagDisplayTo, PR\_DISPLAY\_TO\_W

### DISPLAY_TYPE {#DISPLAY-TYPE}
```
public static final PidTagPropertyDescriptor DISPLAY_TYPE
```


包含一个整数值，指示在表格中或在消息中作为收件人显示地址簿对象的方式。区域：MapiAddressBook 规范名称： PidTagDisplayType 备用名称： PR\_DISPLAY\_TYPE, ptagDisplayType

### DISPLAY_TYPE_EX {#DISPLAY-TYPE-EX}
```
public static final PidTagPropertyDescriptor DISPLAY_TYPE_EX
```


包含一个整数值，指示在表格中或在消息中作为收件人显示地址簿对象的方式。区域：MapiAddressBook 规范名称： PidTagDisplayTypeEx 备用名称： PR\_DISPLAY\_TYPE\_EX

### DISTRIBUTION_LIST_CHECKSUM {#DISTRIBUTION-LIST-CHECKSUM}
```
public static final PidLidPropertyDescriptor DISTRIBUTION_LIST_CHECKSUM
```


指定 32 位循环冗余校验 (CRC) 多项式校验和，作为属性（第 2.96 节）。区域：联系人属性 规范名称： PidLidDistributionListChecksum 备用名称： dispidDLChecksum

### DISTRIBUTION_LIST_MEMBERS {#DISTRIBUTION-LIST-MEMBERS}
```
public static final PidLidPropertyDescriptor DISTRIBUTION_LIST_MEMBERS
```


指定个人分发列表成员对应对象的 EntryID 列表。区域：联系人属性 规范名称： PidLidDistributionListMembers 备用名称： dispidDLMembers

### DISTRIBUTION_LIST_NAME {#DISTRIBUTION-LIST-NAME}
```
public static final PidLidPropertyDescriptor DISTRIBUTION_LIST_NAME
```


指定个人分发列表的名称。区域：联系人属性 规范名称： PidLidDistributionListName 备用名称： dispidDLName

### DISTRIBUTION_LIST_ONE_OFF_MEMBERS {#DISTRIBUTION-LIST-ONE-OFF-MEMBERS}
```
public static final PidLidPropertyDescriptor DISTRIBUTION_LIST_ONE_OFF_MEMBERS
```


指定个人分发列表成员对应的一次性 EntryID 列表。区域：联系人属性 规范名称： PidLidDistributionListOneOffMembers 备用名称： dispidDLOneOffMembers

### DISTRIBUTION_LIST_STREAM {#DISTRIBUTION-LIST-STREAM}
```
public static final PidLidPropertyDescriptor DISTRIBUTION_LIST_STREAM
```


指定个人分发列表成员对应的 EntryIDs 和一次性 EntryIDs 列表。区域：Contact Properties 标准名称：PidLidDistributionListStream 替代名称：dispidDLStream

### DL_EXPANSION_HISTORY {#DL-EXPANSION-HISTORY}
```
public static final PidTagPropertyDescriptor DL_EXPANSION_HISTORY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_DL\_EXPANSION\_HISTORY

### DL_EXPANSION_PROHIBITED {#DL-EXPANSION-PROHIBITED}
```
public static final PidTagPropertyDescriptor DL_EXPANSION_PROHIBITED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_DL\_EXPANSION\_PROHIBITED

### DL_REPORT_FLAGS {#DL-REPORT-FLAGS}
```
public static final PidTagPropertyDescriptor DL_REPORT_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_DL\_REPORT\_FLAGS

### DOCUMENT_PARTS {#DOCUMENT-PARTS}
```
public static final PidNamePropertyDescriptor DOCUMENT_PARTS
```


指定文档每个部分的标题。区域：Common 标准名称：PidNameDocumentParts 替代名称：urn:schemas-microsoft-com:office:office\#PartTitles

### EDIT_TIME {#EDIT-TIME}
```
public static final PidNamePropertyDescriptor EDIT_TIME
```


指定文件上次编辑的时间。区域：Common 标准名称：PidNameEditTime 替代名称：urn:schemas-microsoft-com:office:office\#TotalTime

### EFORMS_FOR_LOCALE_ENTRYID {#EFORMS-FOR-LOCALE-ENTRYID}
```
public static final PidTagPropertyDescriptor EFORMS_FOR_LOCALE_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_EFORMS\_FOR\_LOCALE\_ENTRYID

### EFORMS_LOCALE_ID {#EFORMS-LOCALE-ID}
```
public static final PidTagPropertyDescriptor EFORMS_LOCALE_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_EFORMS\_LOCALE\_ID

### EFORMS_REGISTRY_ENTRYID {#EFORMS-REGISTRY-ENTRYID}
```
public static final PidTagPropertyDescriptor EFORMS_REGISTRY_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_EFORMS\_REGISTRY\_ENTRYID

### EMAIL_1_ADDRESS_TYPE {#EMAIL-1-ADDRESS-TYPE}
```
public static final PidLidPropertyDescriptor EMAIL_1_ADDRESS_TYPE
```


指定电子地址的地址类型。区域：Contact Properties 标准名称：PidLidEmail1AddressType 替代名称：dispidEmail1AddrType

### EMAIL_1_DISPLAY_NAME {#EMAIL-1-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor EMAIL_1_DISPLAY_NAME
```


指定电子邮件地址的用户可读显示名称。区域：Contact Properties 标准名称：PidLidEmail1DisplayName 替代名称：dispidEmail1DisplayName

### EMAIL_1_EMAIL_ADDRESS {#EMAIL-1-EMAIL-ADDRESS}
```
public static final PidLidPropertyDescriptor EMAIL_1_EMAIL_ADDRESS
```


指定联系人的电子邮件地址。区域：Contact Properties 标准名称：PidLidEmail1EmailAddress 替代名称：dispidEmail1EmailAddress

### EMAIL_1_ORIGINAL_DISPLAY_NAME {#EMAIL-1-ORIGINAL-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor EMAIL_1_ORIGINAL_DISPLAY_NAME
```


指定对应于 Contact 对象的电子邮件地址的 SMTP 邮件地址。区域：Contact Properties 标准名称：PidLidEmail1OriginalDisplayName 替代名称：dispidEmail1OriginalDisplayName, Email1OriginalDisplayName, EXSCHEMA\_MAPI\_EMAIL1ORIGINALDISPLAYNAME

### EMAIL_1_ORIGINAL_ENTRY_ID {#EMAIL-1-ORIGINAL-ENTRY-ID}
```
public static final PidLidPropertyDescriptor EMAIL_1_ORIGINAL_ENTRY_ID
```


指定对应于此电子地址的对象的 EntryID。区域：Contact Properties 标准名称：PidLidEmail1OriginalEntryId 替代名称：dispidEmail1OriginalEntryID

### EMAIL_2_ADDRESS_TYPE {#EMAIL-2-ADDRESS-TYPE}
```
public static final PidLidPropertyDescriptor EMAIL_2_ADDRESS_TYPE
```


指定电子地址的地址类型。区域：Contact Properties 标准名称：PidLidEmail2AddressType 替代名称：dispidEmail2AddrType

### EMAIL_2_DISPLAY_NAME {#EMAIL-2-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor EMAIL_2_DISPLAY_NAME
```


指定电子邮件地址的用户可读显示名称。区域：Contact Properties 标准名称：PidLidEmail2DisplayName 替代名称：dispidEmail2DisplayName

### EMAIL_2_EMAIL_ADDRESS {#EMAIL-2-EMAIL-ADDRESS}
```
public static final PidLidPropertyDescriptor EMAIL_2_EMAIL_ADDRESS
```


指定联系人的电子邮件地址。区域：Contact Properties 标准名称：PidLidEmail2EmailAddress 替代名称：dispidEmail2EmailAddress

### EMAIL_2_ORIGINAL_DISPLAY_NAME {#EMAIL-2-ORIGINAL-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor EMAIL_2_ORIGINAL_DISPLAY_NAME
```


指定对应于 Contact 对象的电子邮件地址的 SMTP 邮件地址。区域：Contact Properties 标准名称：PidLidEmail2OriginalDisplayName 替代名称：dispidEmail2OriginalDisplayName

### EMAIL_2_ORIGINAL_ENTRY_ID {#EMAIL-2-ORIGINAL-ENTRY-ID}
```
public static final PidLidPropertyDescriptor EMAIL_2_ORIGINAL_ENTRY_ID
```


指定对应于此电子地址的对象的 EntryID。区域：Contact Properties 标准名称：PidLidEmail2OriginalEntryId 替代名称：dispidEmail2OriginalEntryID

### EMAIL_3_ADDRESS_TYPE {#EMAIL-3-ADDRESS-TYPE}
```
public static final PidLidPropertyDescriptor EMAIL_3_ADDRESS_TYPE
```


指定电子地址的地址类型。区域：Contact Properties 标准名称：PidLidEmail3AddressType 替代名称：dispidEmail3AddrType

### EMAIL_3_DISPLAY_NAME {#EMAIL-3-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor EMAIL_3_DISPLAY_NAME
```


指定电子邮件地址的用户可读显示名称。区域：Contact Properties 标准名称：PidLidEmail3DisplayName 替代名称：dispidEmail3DisplayName

### EMAIL_3_EMAIL_ADDRESS {#EMAIL-3-EMAIL-ADDRESS}
```
public static final PidLidPropertyDescriptor EMAIL_3_EMAIL_ADDRESS
```


指定联系人的电子邮件地址。区域：Contact Properties 标准名称：PidLidEmail3EmailAddress 替代名称：dispidEmail3EmailAddress

### EMAIL_3_ORIGINAL_DISPLAY_NAME {#EMAIL-3-ORIGINAL-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor EMAIL_3_ORIGINAL_DISPLAY_NAME
```


指定对应于 Contact 对象的电子邮件地址的 SMTP 邮件地址。区域：Contact Properties 标准名称：PidLidEmail3OriginalDisplayName 替代名称：dispidEmail3OriginalDisplayName

### EMAIL_3_ORIGINAL_ENTRY_ID {#EMAIL-3-ORIGINAL-ENTRY-ID}
```
public static final PidLidPropertyDescriptor EMAIL_3_ORIGINAL_ENTRY_ID
```


指定对应于此电子地址的对象的 EntryID。区域：Contact Properties 标准名称：PidLidEmail3OriginalEntryId 替代名称：dispidEmail3OriginalEntryID

### EMAIL_ADDRESS {#EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor EMAIL_ADDRESS
```


包含 Message 对象的电子邮件地址。区域：MapiCommon 标准名称：PidTagEmailAddress 替代名称：PR\_EMAIL\_ADDRESS, PR\_EMAIL\_ADDRESS\_A, PR\_EMAIL\_ADDRESS\_W

### EMS_AB_ACCESS_CATEGORY {#EMS-AB-ACCESS-CATEGORY}
```
public static final PidTagPropertyDescriptor EMS_AB_ACCESS_CATEGORY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ACCESS\_CATEGORY

### EMS_AB_ACTIVATION_SCHEDULE {#EMS-AB-ACTIVATION-SCHEDULE}
```
public static final PidTagPropertyDescriptor EMS_AB_ACTIVATION_SCHEDULE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ACTIVATION\_SCHEDULE

### EMS_AB_ACTIVATION_STYLE {#EMS-AB-ACTIVATION-STYLE}
```
public static final PidTagPropertyDescriptor EMS_AB_ACTIVATION_STYLE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ACTIVATION\_STYLE

### EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE {#EMS-AB-ADDRESS-ENTRY-DISPLAY-TABLE}
```
public static final PidTagPropertyDescriptor EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADDRESS\_ENTRY\_DISPLAY\_TABLE

### EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE_MSDOS {#EMS-AB-ADDRESS-ENTRY-DISPLAY-TABLE-MSDOS}
```
public static final PidTagPropertyDescriptor EMS_AB_ADDRESS_ENTRY_DISPLAY_TABLE_MSDOS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADDRESS\_ENTRY\_DISPLAY\_TABLE\_MSDOS

### EMS_AB_ADDRESS_SYNTAX {#EMS-AB-ADDRESS-SYNTAX}
```
public static final PidTagPropertyDescriptor EMS_AB_ADDRESS_SYNTAX
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADDRESS\_SYNTAX

### EMS_AB_ADDRESS_TYPE {#EMS-AB-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_ADDRESS_TYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADDRESS\_TYPE

### EMS_AB_ADMD {#EMS-AB-ADMD}
```
public static final PidTagPropertyDescriptor EMS_AB_ADMD
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADMD

### EMS_AB_ADMIN_DESCRIPTION {#EMS-AB-ADMIN-DESCRIPTION}
```
public static final PidTagPropertyDescriptor EMS_AB_ADMIN_DESCRIPTION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADMIN\_DESCRIPTION

### EMS_AB_ADMIN_DISPLAY_NAME {#EMS-AB-ADMIN-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_ADMIN_DISPLAY_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADMIN\_DISPLAY\_NAME

### EMS_AB_ADMIN_EXTENSION_DLL {#EMS-AB-ADMIN-EXTENSION-DLL}
```
public static final PidTagPropertyDescriptor EMS_AB_ADMIN_EXTENSION_DLL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ADMIN\_EXTENSION\_DLL

### EMS_AB_ALIASED_OBJECT_NAME {#EMS-AB-ALIASED-OBJECT-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_ALIASED_OBJECT_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ALIASED\_OBJECT\_NAME

### EMS_AB_ALIASED_OBJECT_NAME_O {#EMS-AB-ALIASED-OBJECT-NAME-O}
```
public static final PidTagPropertyDescriptor EMS_AB_ALIASED_OBJECT_NAME_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ALIASED\_OBJECT\_NAME\_O

### EMS_AB_ALT_RECIPIENT {#EMS-AB-ALT-RECIPIENT}
```
public static final PidTagPropertyDescriptor EMS_AB_ALT_RECIPIENT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ALT\_RECIPIENT

### EMS_AB_ALT_RECIPIENT_BL {#EMS-AB-ALT-RECIPIENT-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_ALT_RECIPIENT_BL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ALT\_RECIPIENT\_BL

### EMS_AB_ALT_RECIPIENT_BL_O {#EMS-AB-ALT-RECIPIENT-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_ALT_RECIPIENT_BL_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ALT\_RECIPIENT\_BL\_O

### EMS_AB_ALT_RECIPIENT_O {#EMS-AB-ALT-RECIPIENT-O}
```
public static final PidTagPropertyDescriptor EMS_AB_ALT_RECIPIENT_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ALT\_RECIPIENT\_O

### EMS_AB_ANCESTOR_ID {#EMS-AB-ANCESTOR-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_ANCESTOR_ID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ANCESTOR\_ID

### EMS_AB_ANONYMOUS_ACCESS {#EMS-AB-ANONYMOUS-ACCESS}
```
public static final PidTagPropertyDescriptor EMS_AB_ANONYMOUS_ACCESS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ANONYMOUS\_ACCESS

### EMS_AB_ANONYMOUS_ACCOUNT {#EMS-AB-ANONYMOUS-ACCOUNT}
```
public static final PidTagPropertyDescriptor EMS_AB_ANONYMOUS_ACCOUNT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ANONYMOUS\_ACCOUNT

### EMS_AB_ASSOCIATION_LIFETIME {#EMS-AB-ASSOCIATION-LIFETIME}
```
public static final PidTagPropertyDescriptor EMS_AB_ASSOCIATION_LIFETIME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ASSOCIATION\_LIFETIME

### EMS_AB_ASSOC_NT_ACCOUNT {#EMS-AB-ASSOC-NT-ACCOUNT}
```
public static final PidTagPropertyDescriptor EMS_AB_ASSOC_NT_ACCOUNT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ASSOC\_NT\_ACCOUNT

### EMS_AB_ASSOC_PROTOCOL_CFG_NNTP {#EMS-AB-ASSOC-PROTOCOL-CFG-NNTP}
```
public static final PidTagPropertyDescriptor EMS_AB_ASSOC_PROTOCOL_CFG_NNTP
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ASSOC\_PROTOCOL\_CFG\_NNTP

### EMS_AB_ASSOC_PROTOCOL_CFG_NNTP_O {#EMS-AB-ASSOC-PROTOCOL-CFG-NNTP-O}
```
public static final PidTagPropertyDescriptor EMS_AB_ASSOC_PROTOCOL_CFG_NNTP_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ASSOC\_PROTOCOL\_CFG\_NNTP\_O

### EMS_AB_ASSOC_REMOTE_DXA {#EMS-AB-ASSOC-REMOTE-DXA}
```
public static final PidTagPropertyDescriptor EMS_AB_ASSOC_REMOTE_DXA
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_ASSOC\_REMOTE\_DXA

### EMS_AB_ASSOC_REMOTE_DXA_O {#EMS-AB-ASSOC-REMOTE-DXA-O}
```
public static final PidTagPropertyDescriptor EMS_AB_ASSOC_REMOTE_DXA_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_ASSOC\_REMOTE\_DXA\_O

### EMS_AB_ATTRIBUTE_CERTIFICATE {#EMS-AB-ATTRIBUTE-CERTIFICATE}
```
public static final PidTagPropertyDescriptor EMS_AB_ATTRIBUTE_CERTIFICATE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_ATTRIBUTE\_CERTIFICATE

### EMS_AB_AUTHENTICATION_TO_USE {#EMS-AB-AUTHENTICATION-TO-USE}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTHENTICATION_TO_USE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTHENTICATION\_TO\_USE

### EMS_AB_AUTHORITY_REVOCATION_LIST {#EMS-AB-AUTHORITY-REVOCATION-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTHORITY_REVOCATION_LIST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTHORITY\_REVOCATION\_LIST

### EMS_AB_AUTHORIZED_DOMAIN {#EMS-AB-AUTHORIZED-DOMAIN}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTHORIZED_DOMAIN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTHORIZED\_DOMAIN

### EMS_AB_AUTHORIZED_PASSWORD {#EMS-AB-AUTHORIZED-PASSWORD}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTHORIZED_PASSWORD
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTHORIZED\_PASSWORD

### EMS_AB_AUTHORIZED_PASSWORD_CONFIRM {#EMS-AB-AUTHORIZED-PASSWORD-CONFIRM}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTHORIZED_PASSWORD_CONFIRM
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTHORIZED\_PASSWORD\_CONFIRM

### EMS_AB_AUTHORIZED_USER {#EMS-AB-AUTHORIZED-USER}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTHORIZED_USER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTHORIZED\_USER

### EMS_AB_AUTH_ORIG_BL {#EMS-AB-AUTH-ORIG-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTH_ORIG_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTH\_ORIG\_BL

### EMS_AB_AUTH_ORIG_BL_O {#EMS-AB-AUTH-ORIG-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTH_ORIG_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTH\_ORIG\_BL\_O

### EMS_AB_AUTOREPLY {#EMS-AB-AUTOREPLY}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTOREPLY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTOREPLY

### EMS_AB_AUTOREPLY_MESSAGE {#EMS-AB-AUTOREPLY-MESSAGE}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTOREPLY_MESSAGE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTOREPLY\_MESSAGE

### EMS_AB_AUTOREPLY_SUBJECT {#EMS-AB-AUTOREPLY-SUBJECT}
```
public static final PidTagPropertyDescriptor EMS_AB_AUTOREPLY_SUBJECT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AUTOREPLY\_SUBJECT

### EMS_AB_AVAILABLE_AUTHORIZATION_PACKAGES {#EMS-AB-AVAILABLE-AUTHORIZATION-PACKAGES}
```
public static final PidTagPropertyDescriptor EMS_AB_AVAILABLE_AUTHORIZATION_PACKAGES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AVAILABLE\_AUTHORIZATION\_PACKAGES

### EMS_AB_AVAILABLE_DISTRIBUTIONS {#EMS-AB-AVAILABLE-DISTRIBUTIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_AVAILABLE_DISTRIBUTIONS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_AVAILABLE\_DISTRIBUTIONS

### EMS_AB_BRIDGEHEAD_SERVERS {#EMS-AB-BRIDGEHEAD-SERVERS}
```
public static final PidTagPropertyDescriptor EMS_AB_BRIDGEHEAD_SERVERS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_BRIDGEHEAD\_SERVERS

### EMS_AB_BRIDGEHEAD_SERVERS_O {#EMS-AB-BRIDGEHEAD-SERVERS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_BRIDGEHEAD_SERVERS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_BRIDGEHEAD\_SERVERS\_O

### EMS_AB_BUSINESS_CATEGORY {#EMS-AB-BUSINESS-CATEGORY}
```
public static final PidTagPropertyDescriptor EMS_AB_BUSINESS_CATEGORY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_BUSINESS\_CATEGORY

### EMS_AB_BUSINESS_ROLES {#EMS-AB-BUSINESS-ROLES}
```
public static final PidTagPropertyDescriptor EMS_AB_BUSINESS_ROLES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_BUSINESS\_ROLES

### EMS_AB_CAN_CREATE_PF {#EMS-AB-CAN-CREATE-PF}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF

### EMS_AB_CAN_CREATE_PF_BL {#EMS-AB-CAN-CREATE-PF-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_BL

### EMS_AB_CAN_CREATE_PF_BL_O {#EMS-AB-CAN-CREATE-PF-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_BL\_O

### EMS_AB_CAN_CREATE_PF_DL {#EMS-AB-CAN-CREATE-PF-DL}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_DL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_DL

### EMS_AB_CAN_CREATE_PF_DL_BL {#EMS-AB-CAN-CREATE-PF-DL-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_DL_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_DL\_BL

### EMS_AB_CAN_CREATE_PF_DL_BL_O {#EMS-AB-CAN-CREATE-PF-DL-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_DL_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_DL\_BL\_O

### EMS_AB_CAN_CREATE_PF_DL_O {#EMS-AB-CAN-CREATE-PF-DL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_DL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_DL\_O

### EMS_AB_CAN_CREATE_PF_O {#EMS-AB-CAN-CREATE-PF-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_CREATE_PF_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_CREATE\_PF\_O

### EMS_AB_CAN_NOT_CREATE_PF {#EMS-AB-CAN-NOT-CREATE-PF}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF

### EMS_AB_CAN_NOT_CREATE_PF_BL {#EMS-AB-CAN-NOT-CREATE-PF-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_BL

### EMS_AB_CAN_NOT_CREATE_PF_BL_O {#EMS-AB-CAN-NOT-CREATE-PF-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_BL\_O

### EMS_AB_CAN_NOT_CREATE_PF_DL {#EMS-AB-CAN-NOT-CREATE-PF-DL}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_DL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_DL

### EMS_AB_CAN_NOT_CREATE_PF_DL_BL {#EMS-AB-CAN-NOT-CREATE-PF-DL-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_DL_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_DL\_BL

### EMS_AB_CAN_NOT_CREATE_PF_DL_BL_O {#EMS-AB-CAN-NOT-CREATE-PF-DL-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_DL_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_DL\_BL\_O

### EMS_AB_CAN_NOT_CREATE_PF_DL_O {#EMS-AB-CAN-NOT-CREATE-PF-DL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_DL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_DL\_O

### EMS_AB_CAN_NOT_CREATE_PF_O {#EMS-AB-CAN-NOT-CREATE-PF-O}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_NOT_CREATE_PF_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_NOT\_CREATE\_PF\_O

### EMS_AB_CAN_PRESERVE_DNS {#EMS-AB-CAN-PRESERVE-DNS}
```
public static final PidTagPropertyDescriptor EMS_AB_CAN_PRESERVE_DNS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CAN\_PRESERVE\_DNS

### EMS_AB_CA_CERTIFICATE {#EMS-AB-CA-CERTIFICATE}
```
public static final PidTagPropertyDescriptor EMS_AB_CA_CERTIFICATE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CA\_CERTIFICATE

### EMS_AB_CERTIFICATE_CHAIN_V_3 {#EMS-AB-CERTIFICATE-CHAIN-V-3}
```
public static final PidTagPropertyDescriptor EMS_AB_CERTIFICATE_CHAIN_V_3
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CERTIFICATE\_CHAIN\_V3

### EMS_AB_CERTIFICATE_REVOCATION_LIST {#EMS-AB-CERTIFICATE-REVOCATION-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_CERTIFICATE_REVOCATION_LIST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CERTIFICATE\_REVOCATION\_LIST

### EMS_AB_CERTIFICATE_REVOCATION_LIST_V_1 {#EMS-AB-CERTIFICATE-REVOCATION-LIST-V-1}
```
public static final PidTagPropertyDescriptor EMS_AB_CERTIFICATE_REVOCATION_LIST_V_1
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CERTIFICATE\_REVOCATION\_LIST\_V1

### EMS_AB_CERTIFICATE_REVOCATION_LIST_V_3 {#EMS-AB-CERTIFICATE-REVOCATION-LIST-V-3}
```
public static final PidTagPropertyDescriptor EMS_AB_CERTIFICATE_REVOCATION_LIST_V_3
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CERTIFICATE\_REVOCATION\_LIST\_V3

### EMS_AB_CHARACTER_SET {#EMS-AB-CHARACTER-SET}
```
public static final PidTagPropertyDescriptor EMS_AB_CHARACTER_SET
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CHARACTER\_SET

### EMS_AB_CHARACTER_SET_LIST {#EMS-AB-CHARACTER-SET-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_CHARACTER_SET_LIST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CHARACTER\_SET\_LIST

### EMS_AB_CHILD_RDNS {#EMS-AB-CHILD-RDNS}
```
public static final PidTagPropertyDescriptor EMS_AB_CHILD_RDNS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CHILD\_RDNS

### EMS_AB_CLIENT_ACCESS_ENABLED {#EMS-AB-CLIENT-ACCESS-ENABLED}
```
public static final PidTagPropertyDescriptor EMS_AB_CLIENT_ACCESS_ENABLED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CLIENT\_ACCESS\_ENABLED

### EMS_AB_CLOCK_ALERT_OFFSET {#EMS-AB-CLOCK-ALERT-OFFSET}
```
public static final PidTagPropertyDescriptor EMS_AB_CLOCK_ALERT_OFFSET
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CLOCK\_ALERT\_OFFSET

### EMS_AB_CLOCK_ALERT_REPAIR {#EMS-AB-CLOCK-ALERT-REPAIR}
```
public static final PidTagPropertyDescriptor EMS_AB_CLOCK_ALERT_REPAIR
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CLOCK\_ALERT\_REPAIR

### EMS_AB_CLOCK_WARNING_OFFSET {#EMS-AB-CLOCK-WARNING-OFFSET}
```
public static final PidTagPropertyDescriptor EMS_AB_CLOCK_WARNING_OFFSET
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CLOCK\_WARNING\_OFFSET

### EMS_AB_CLOCK_WARNING_REPAIR {#EMS-AB-CLOCK-WARNING-REPAIR}
```
public static final PidTagPropertyDescriptor EMS_AB_CLOCK_WARNING_REPAIR
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_CLOCK\_WARNING\_REPAIR

### EMS_AB_COMPROMISED_KEY_LIST {#EMS-AB-COMPROMISED-KEY-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_COMPROMISED_KEY_LIST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_COMPROMISED\_KEY\_LIST

### EMS_AB_COMPUTER_NAME {#EMS-AB-COMPUTER-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_COMPUTER_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_COMPUTER\_NAME

### EMS_AB_CONNECTED_DOMAINS {#EMS-AB-CONNECTED-DOMAINS}
```
public static final PidTagPropertyDescriptor EMS_AB_CONNECTED_DOMAINS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONNECTED\_DOMAINS

### EMS_AB_CONNECTION_LIST_FILTER {#EMS-AB-CONNECTION-LIST-FILTER}
```
public static final PidTagPropertyDescriptor EMS_AB_CONNECTION_LIST_FILTER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONNECTION\_LIST\_FILTER

### EMS_AB_CONNECTION_LIST_FILTER_TYPE {#EMS-AB-CONNECTION-LIST-FILTER-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_CONNECTION_LIST_FILTER_TYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONNECTION\_LIST\_FILTER\_TYPE

### EMS_AB_CONNECTION_TYPE {#EMS-AB-CONNECTION-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_CONNECTION_TYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONNECTION\_TYPE

### EMS_AB_CONTAINER_INFO {#EMS-AB-CONTAINER-INFO}
```
public static final PidTagPropertyDescriptor EMS_AB_CONTAINER_INFO
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONTAINER\_INFO

### EMS_AB_CONTENT_TYPE {#EMS-AB-CONTENT-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_CONTENT_TYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONTENT\_TYPE

### EMS_AB_CONTROL_MSG_FOLDER_ID {#EMS-AB-CONTROL-MSG-FOLDER-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_CONTROL_MSG_FOLDER_ID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONTROL\_MSG\_FOLDER\_ID

### EMS_AB_CONTROL_MSG_RULES {#EMS-AB-CONTROL-MSG-RULES}
```
public static final PidTagPropertyDescriptor EMS_AB_CONTROL_MSG_RULES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CONTROL\_MSG\_RULES

### EMS_AB_COST {#EMS-AB-COST}
```
public static final PidTagPropertyDescriptor EMS_AB_COST
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_COST

### EMS_AB_COUNTRY_NAME {#EMS-AB-COUNTRY-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_COUNTRY_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_COUNTRY\_NAME

### EMS_AB_CROSS_CERTIFICATE_CRL {#EMS-AB-CROSS-CERTIFICATE-CRL}
```
public static final PidTagPropertyDescriptor EMS_AB_CROSS_CERTIFICATE_CRL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CROSS\_CERTIFICATE\_CRL

### EMS_AB_CROSS_CERTIFICATE_PAIR {#EMS-AB-CROSS-CERTIFICATE-PAIR}
```
public static final PidTagPropertyDescriptor EMS_AB_CROSS_CERTIFICATE_PAIR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_CROSS\_CERTIFICATE\_PAIR

### EMS_AB_DEFAULT_MESSAGE_FORMAT {#EMS-AB-DEFAULT-MESSAGE-FORMAT}
```
public static final PidTagPropertyDescriptor EMS_AB_DEFAULT_MESSAGE_FORMAT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DEFAULT\_MESSAGE\_FORMAT

### EMS_AB_DELEGATE_USER {#EMS-AB-DELEGATE-USER}
```
public static final PidTagPropertyDescriptor EMS_AB_DELEGATE_USER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DELEGATE\_USER

### EMS_AB_DELIVERY_MECHANISM {#EMS-AB-DELIVERY-MECHANISM}
```
public static final PidTagPropertyDescriptor EMS_AB_DELIVERY_MECHANISM
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DELIVERY\_MECHANISM

### EMS_AB_DELIVER_AND_REDIRECT {#EMS-AB-DELIVER-AND-REDIRECT}
```
public static final PidTagPropertyDescriptor EMS_AB_DELIVER_AND_REDIRECT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DELIVER\_AND\_REDIRECT

### EMS_AB_DELIV_EITS {#EMS-AB-DELIV-EITS}
```
public static final PidTagPropertyDescriptor EMS_AB_DELIV_EITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DELIV\_EITS

### EMS_AB_DELIV_EXT_CONT_TYPES {#EMS-AB-DELIV-EXT-CONT-TYPES}
```
public static final PidTagPropertyDescriptor EMS_AB_DELIV_EXT_CONT_TYPES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DELIV\_EXT\_CONT\_TYPES

### EMS_AB_DELTA_REVOCATION_LIST {#EMS-AB-DELTA-REVOCATION-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_DELTA_REVOCATION_LIST
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DELTA\_REVOCATION\_LIST

### EMS_AB_DESCRIPTION {#EMS-AB-DESCRIPTION}
```
public static final PidTagPropertyDescriptor EMS_AB_DESCRIPTION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DESCRIPTION

### EMS_AB_DESTINATION_INDICATOR {#EMS-AB-DESTINATION-INDICATOR}
```
public static final PidTagPropertyDescriptor EMS_AB_DESTINATION_INDICATOR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DESTINATION\_INDICATOR

### EMS_AB_DIAGNOSTIC_REG_KEY {#EMS-AB-DIAGNOSTIC-REG-KEY}
```
public static final PidTagPropertyDescriptor EMS_AB_DIAGNOSTIC_REG_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DIAGNOSTIC\_REG\_KEY

### EMS_AB_DISABLED_GATEWAY_PROXY {#EMS-AB-DISABLED-GATEWAY-PROXY}
```
public static final PidTagPropertyDescriptor EMS_AB_DISABLED_GATEWAY_PROXY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DISABLED\_GATEWAY\_PROXY

### EMS_AB_DISABLE_DEFERRED_COMMIT {#EMS-AB-DISABLE-DEFERRED-COMMIT}
```
public static final PidTagPropertyDescriptor EMS_AB_DISABLE_DEFERRED_COMMIT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_DISABLE\_DEFERRED\_COMMIT

### EMS_AB_DISPLAY_NAME_OVERRIDE {#EMS-AB-DISPLAY-NAME-OVERRIDE}
```
public static final PidTagPropertyDescriptor EMS_AB_DISPLAY_NAME_OVERRIDE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DISPLAY\_NAME\_OVERRIDE

### EMS_AB_DISPLAY_NAME_SUFFIX {#EMS-AB-DISPLAY-NAME-SUFFIX}
```
public static final PidTagPropertyDescriptor EMS_AB_DISPLAY_NAME_SUFFIX
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DISPLAY\_NAME\_SUFFIX

### EMS_AB_DL_MEMBER_RULE {#EMS-AB-DL-MEMBER-RULE}
```
public static final PidTagPropertyDescriptor EMS_AB_DL_MEMBER_RULE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DL\_MEMBER\_RULE

### EMS_AB_DL_MEM_REJECT_PERMS_BL {#EMS-AB-DL-MEM-REJECT-PERMS-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_DL_MEM_REJECT_PERMS_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DL\_MEM\_REJECT\_PERMS\_BL

### EMS_AB_DL_MEM_REJECT_PERMS_BL_O {#EMS-AB-DL-MEM-REJECT-PERMS-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DL_MEM_REJECT_PERMS_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DL\_MEM\_REJECT\_PERMS\_BL\_O

### EMS_AB_DMD_NAME {#EMS-AB-DMD-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_DMD_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DMD\_NAME

### EMS_AB_DOMAIN_DEF_ALT_RECIP {#EMS-AB-DOMAIN-DEF-ALT-RECIP}
```
public static final PidTagPropertyDescriptor EMS_AB_DOMAIN_DEF_ALT_RECIP
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DOMAIN\_DEF\_ALT\_RECIP

### EMS_AB_DOMAIN_DEF_ALT_RECIP_O {#EMS-AB-DOMAIN-DEF-ALT-RECIP-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DOMAIN_DEF_ALT_RECIP_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DOMAIN\_DEF\_ALT\_RECIP\_O

### EMS_AB_DOMAIN_NAME {#EMS-AB-DOMAIN-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_DOMAIN_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DOMAIN\_NAME

### EMS_AB_DO_OAB_VERSION {#EMS-AB-DO-OAB-VERSION}
```
public static final PidTagPropertyDescriptor EMS_AB_DO_OAB_VERSION
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DO\_OAB\_VERSION

### EMS_AB_DSA_SIGNATURE {#EMS-AB-DSA-SIGNATURE}
```
public static final PidTagPropertyDescriptor EMS_AB_DSA_SIGNATURE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DSA\_SIGNATURE

### EMS_AB_DXA_ADMIN_COPY {#EMS-AB-DXA-ADMIN-COPY}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_ADMIN_COPY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_ADMIN\_COPY

### EMS_AB_DXA_ADMIN_FORWARD {#EMS-AB-DXA-ADMIN-FORWARD}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_ADMIN_FORWARD
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_ADMIN\_FORWARD

### EMS_AB_DXA_ADMIN_UPDATE {#EMS-AB-DXA-ADMIN-UPDATE}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_ADMIN_UPDATE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_ADMIN\_UPDATE

### EMS_AB_DXA_APPEND_REQCN {#EMS-AB-DXA-APPEND-REQCN}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_APPEND_REQCN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_APPEND\_REQCN

### EMS_AB_DXA_CONF_CONTAINER_LIST {#EMS-AB-DXA-CONF-CONTAINER-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_CONF_CONTAINER_LIST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_CONF\_CONTAINER\_LIST

### EMS_AB_DXA_CONF_CONTAINER_LIST_O {#EMS-AB-DXA-CONF-CONTAINER-LIST-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_CONF_CONTAINER_LIST_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_CONF\_CONTAINER\_LIST\_O

### EMS_AB_DXA_CONF_REQ_TIME {#EMS-AB-DXA-CONF-REQ-TIME}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_CONF_REQ_TIME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_CONF\_REQ\_TIME

### EMS_AB_DXA_CONF_SEQ {#EMS-AB-DXA-CONF-SEQ}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_CONF_SEQ
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_CONF\_SEQ

### EMS_AB_DXA_CONF_SEQ_USN {#EMS-AB-DXA-CONF-SEQ-USN}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_CONF_SEQ_USN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_CONF\_SEQ\_USN

### EMS_AB_DXA_EXCHANGE_OPTIONS {#EMS-AB-DXA-EXCHANGE-OPTIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_EXCHANGE_OPTIONS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_EXCHANGE\_OPTIONS

### EMS_AB_DXA_EXPORT_NOW {#EMS-AB-DXA-EXPORT-NOW}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_EXPORT_NOW
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_EXPORT\_NOW

### EMS_AB_DXA_FLAGS {#EMS-AB-DXA-FLAGS}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_FLAGS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_FLAGS

### EMS_AB_DXA_IMPORT_NOW {#EMS-AB-DXA-IMPORT-NOW}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_IMPORT_NOW
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_IMPORT\_NOW

### EMS_AB_DXA_IMP_SEQ {#EMS-AB-DXA-IMP-SEQ}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_IMP_SEQ
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_DXA\_IMP\_SEQ

### EMS_AB_DXA_IMP_SEQ_TIME {#EMS-AB-DXA-IMP-SEQ-TIME}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_IMP_SEQ_TIME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_IMP\_SEQ\_TIME

### EMS_AB_DXA_IMP_SEQ_USN {#EMS-AB-DXA-IMP-SEQ-USN}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_IMP_SEQ_USN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_IMP\_SEQ\_USN

### EMS_AB_DXA_IN_TEMPLATE_MAP {#EMS-AB-DXA-IN-TEMPLATE-MAP}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_IN_TEMPLATE_MAP
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_IN\_TEMPLATE\_MAP

### EMS_AB_DXA_LOCAL_ADMIN {#EMS-AB-DXA-LOCAL-ADMIN}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_LOCAL_ADMIN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_LOCAL\_ADMIN

### EMS_AB_DXA_LOCAL_ADMIN_O {#EMS-AB-DXA-LOCAL-ADMIN-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_LOCAL_ADMIN_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_LOCAL\_ADMIN\_O

### EMS_AB_DXA_LOGGING_LEVEL {#EMS-AB-DXA-LOGGING-LEVEL}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_LOGGING_LEVEL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_LOGGING\_LEVEL

### EMS_AB_DXA_NATIVE_ADDRESS_TYPE {#EMS-AB-DXA-NATIVE-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_NATIVE_ADDRESS_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_NATIVE\_ADDRESS\_TYPE

### EMS_AB_DXA_OUT_TEMPLATE_MAP {#EMS-AB-DXA-OUT-TEMPLATE-MAP}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_OUT_TEMPLATE_MAP
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_OUT\_TEMPLATE\_MAP

### EMS_AB_DXA_PASSWORD {#EMS-AB-DXA-PASSWORD}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PASSWORD
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PASSWORD

### EMS_AB_DXA_PREV_EXCHANGE_OPTIONS {#EMS-AB-DXA-PREV-EXCHANGE-OPTIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_EXCHANGE_OPTIONS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_EXCHANGE\_OPTIONS

### EMS_AB_DXA_PREV_EXPORT_NATIVE_ONLY {#EMS-AB-DXA-PREV-EXPORT-NATIVE-ONLY}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_EXPORT_NATIVE_ONLY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_EXPORT\_NATIVE\_ONLY

### EMS_AB_DXA_PREV_IN_EXCHANGE_SENSITIVITY {#EMS-AB-DXA-PREV-IN-EXCHANGE-SENSITIVITY}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_IN_EXCHANGE_SENSITIVITY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_IN\_EXCHANGE\_SENSITIVITY

### EMS_AB_DXA_PREV_REMOTE_ENTRIES {#EMS-AB-DXA-PREV-REMOTE-ENTRIES}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_REMOTE_ENTRIES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_REMOTE\_ENTRIES

### EMS_AB_DXA_PREV_REMOTE_ENTRIES_O {#EMS-AB-DXA-PREV-REMOTE-ENTRIES-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_REMOTE_ENTRIES_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_REMOTE\_ENTRIES\_O

### EMS_AB_DXA_PREV_REPLICATION_SENSITIVITY {#EMS-AB-DXA-PREV-REPLICATION-SENSITIVITY}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_REPLICATION_SENSITIVITY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_REPLICATION\_SENSITIVITY

### EMS_AB_DXA_PREV_TEMPLATE_OPTIONS {#EMS-AB-DXA-PREV-TEMPLATE-OPTIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_TEMPLATE_OPTIONS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_TEMPLATE\_OPTIONS

### EMS_AB_DXA_PREV_TYPES {#EMS-AB-DXA-PREV-TYPES}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_PREV_TYPES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_PREV\_TYPES

### EMS_AB_DXA_RECIPIENT_CP {#EMS-AB-DXA-RECIPIENT-CP}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_RECIPIENT_CP
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_RECIPIENT\_CP

### EMS_AB_DXA_REMOTE_CLIENT {#EMS-AB-DXA-REMOTE-CLIENT}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_REMOTE_CLIENT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_REMOTE\_CLIENT

### EMS_AB_DXA_REMOTE_CLIENT_O {#EMS-AB-DXA-REMOTE-CLIENT-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_REMOTE_CLIENT_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_REMOTE\_CLIENT\_O

### EMS_AB_DXA_REQNAME {#EMS-AB-DXA-REQNAME}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_REQNAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_REQNAME

### EMS_AB_DXA_REQ_SEQ {#EMS-AB-DXA-REQ-SEQ}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_REQ_SEQ
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_REQ\_SEQ

### EMS_AB_DXA_REQ_SEQ_TIME {#EMS-AB-DXA-REQ-SEQ-TIME}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_REQ_SEQ_TIME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_REQ\_SEQ\_TIME

### EMS_AB_DXA_REQ_SEQ_USN {#EMS-AB-DXA-REQ-SEQ-USN}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_REQ_SEQ_USN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_REQ\_SEQ\_USN

### EMS_AB_DXA_SVR_SEQ {#EMS-AB-DXA-SVR-SEQ}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_SVR_SEQ
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_DXA\_SVR\_SEQ

### EMS_AB_DXA_SVR_SEQ_TIME {#EMS-AB-DXA-SVR-SEQ-TIME}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_SVR_SEQ_TIME
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_SVR\_SEQ\_TIME

### EMS_AB_DXA_SVR_SEQ_USN {#EMS-AB-DXA-SVR-SEQ-USN}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_SVR_SEQ_USN
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_SVR\_SEQ\_USN

### EMS_AB_DXA_TASK {#EMS-AB-DXA-TASK}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_TASK
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_TASK

### EMS_AB_DXA_TEMPLATE_OPTIONS {#EMS-AB-DXA-TEMPLATE-OPTIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_TEMPLATE_OPTIONS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_TEMPLATE\_OPTIONS

### EMS_AB_DXA_TEMPLATE_TIMESTAMP {#EMS-AB-DXA-TEMPLATE-TIMESTAMP}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_TEMPLATE_TIMESTAMP
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_TEMPLATE\_TIMESTAMP

### EMS_AB_DXA_TYPES {#EMS-AB-DXA-TYPES}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_TYPES
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_TYPES

### EMS_AB_DXA_UNCONF_CONTAINER_LIST {#EMS-AB-DXA-UNCONF-CONTAINER-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_UNCONF_CONTAINER_LIST
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_UNCONF\_CONTAINER\_LIST

### EMS_AB_DXA_UNCONF_CONTAINER_LIST_O {#EMS-AB-DXA-UNCONF-CONTAINER-LIST-O}
```
public static final PidTagPropertyDescriptor EMS_AB_DXA_UNCONF_CONTAINER_LIST_O
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_DXA\_UNCONF\_CONTAINER\_LIST\_O

### EMS_AB_EMPLOYEE_NUMBER {#EMS-AB-EMPLOYEE-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_EMPLOYEE_NUMBER
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_EMPLOYEE\_NUMBER

### EMS_AB_EMPLOYEE_TYPE {#EMS-AB-EMPLOYEE-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_EMPLOYEE_TYPE
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_EMPLOYEE\_TYPE

### EMS_AB_ENABLED {#EMS-AB-ENABLED}
```
public static final PidTagPropertyDescriptor EMS_AB_ENABLED
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENABLED

### EMS_AB_ENABLED_AUTHORIZATION_PACKAGES {#EMS-AB-ENABLED-AUTHORIZATION-PACKAGES}
```
public static final PidTagPropertyDescriptor EMS_AB_ENABLED_AUTHORIZATION_PACKAGES
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENABLED\_AUTHORIZATION\_PACKAGES

### EMS_AB_ENABLED_PROTOCOLS {#EMS-AB-ENABLED-PROTOCOLS}
```
public static final PidTagPropertyDescriptor EMS_AB_ENABLED_PROTOCOLS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENABLED\_PROTOCOLS

### EMS_AB_ENABLED_PROTOCOL_CFG {#EMS-AB-ENABLED-PROTOCOL-CFG}
```
public static final PidTagPropertyDescriptor EMS_AB_ENABLED_PROTOCOL_CFG
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENABLED\_PROTOCOL\_CFG

### EMS_AB_ENABLE_COMPATIBILITY {#EMS-AB-ENABLE-COMPATIBILITY}
```
public static final PidTagPropertyDescriptor EMS_AB_ENABLE_COMPATIBILITY
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENABLE\_COMPATIBILITY

### EMS_AB_ENCAPSULATION_METHOD {#EMS-AB-ENCAPSULATION-METHOD}
```
public static final PidTagPropertyDescriptor EMS_AB_ENCAPSULATION_METHOD
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENCAPSULATION\_METHOD

### EMS_AB_ENCRYPT {#EMS-AB-ENCRYPT}
```
public static final PidTagPropertyDescriptor EMS_AB_ENCRYPT
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENCRYPT

### EMS_AB_ENCRYPT_ALG_LIST_NA {#EMS-AB-ENCRYPT-ALG-LIST-NA}
```
public static final PidTagPropertyDescriptor EMS_AB_ENCRYPT_ALG_LIST_NA
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENCRYPT\_ALG\_LIST\_NA

### EMS_AB_ENCRYPT_ALG_LIST_OTHER {#EMS-AB-ENCRYPT-ALG-LIST-OTHER}
```
public static final PidTagPropertyDescriptor EMS_AB_ENCRYPT_ALG_LIST_OTHER
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENCRYPT\_ALG\_LIST\_OTHER

### EMS_AB_ENCRYPT_ALG_SELECTED_NA {#EMS-AB-ENCRYPT-ALG-SELECTED-NA}
```
public static final PidTagPropertyDescriptor EMS_AB_ENCRYPT_ALG_SELECTED_NA
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENCRYPT\_ALG\_SELECTED\_NA

### EMS_AB_ENCRYPT_ALG_SELECTED_OTHER {#EMS-AB-ENCRYPT-ALG-SELECTED-OTHER}
```
public static final PidTagPropertyDescriptor EMS_AB_ENCRYPT_ALG_SELECTED_OTHER
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_ENCRYPT\_ALG\_SELECTED\_OTHER

### EMS_AB_EXPAND_DLS_LOCALLY {#EMS-AB-EXPAND-DLS-LOCALLY}
```
public static final PidTagPropertyDescriptor EMS_AB_EXPAND_DLS_LOCALLY
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_EXPAND\_DLS\_LOCALLY

### EMS_AB_EXPIRATION_TIME {#EMS-AB-EXPIRATION-TIME}
```
public static final PidTagPropertyDescriptor EMS_AB_EXPIRATION_TIME
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_EXPIRATION\_TIME

### EMS_AB_EXPORT_CONTAINERS {#EMS-AB-EXPORT-CONTAINERS}
```
public static final PidTagPropertyDescriptor EMS_AB_EXPORT_CONTAINERS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_EXPORT\_CONTAINERS

### EMS_AB_EXPORT_CONTAINERS_O {#EMS-AB-EXPORT-CONTAINERS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_EXPORT_CONTAINERS_O
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_EXPORT\_CONTAINERS\_O

### EMS_AB_EXPORT_CUSTOM_RECIPIENTS {#EMS-AB-EXPORT-CUSTOM-RECIPIENTS}
```
public static final PidTagPropertyDescriptor EMS_AB_EXPORT_CUSTOM_RECIPIENTS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_EXPORT\_CUSTOM\_RECIPIENTS

### EMS_AB_EXTENDED_CHARS_ALLOWED {#EMS-AB-EXTENDED-CHARS-ALLOWED}
```
public static final PidTagPropertyDescriptor EMS_AB_EXTENDED_CHARS_ALLOWED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_EXTENDED\_CHARS\_ALLOWED

### EMS_AB_EXTENSION_DATA {#EMS-AB-EXTENSION-DATA}
```
public static final PidTagPropertyDescriptor EMS_AB_EXTENSION_DATA
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_EXTENSION\_DATA

### EMS_AB_EXTENSION_NAME {#EMS-AB-EXTENSION-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_EXTENSION_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_EXTENSION\_NAME

### EMS_AB_EXTENSION_NAME_INHERITED {#EMS-AB-EXTENSION-NAME-INHERITED}
```
public static final PidTagPropertyDescriptor EMS_AB_EXTENSION_NAME_INHERITED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_EXTENSION\_NAME\_INHERITED

### EMS_AB_FACSIMILE_TELEPHONE_NUMBER {#EMS-AB-FACSIMILE-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_FACSIMILE_TELEPHONE_NUMBER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FACSIMILE\_TELEPHONE\_NUMBER

### EMS_AB_FILE_VERSION {#EMS-AB-FILE-VERSION}
```
public static final PidTagPropertyDescriptor EMS_AB_FILE_VERSION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FILE\_VERSION

### EMS_AB_FILTER_LOCAL_ADDRESSES {#EMS-AB-FILTER-LOCAL-ADDRESSES}
```
public static final PidTagPropertyDescriptor EMS_AB_FILTER_LOCAL_ADDRESSES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FILTER\_LOCAL\_ADDRESSES

### EMS_AB_FOLDERS_CONTAINER {#EMS-AB-FOLDERS-CONTAINER}
```
public static final PidTagPropertyDescriptor EMS_AB_FOLDERS_CONTAINER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FOLDERS\_CONTAINER

### EMS_AB_FOLDERS_CONTAINER_O {#EMS-AB-FOLDERS-CONTAINER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_FOLDERS_CONTAINER_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FOLDERS\_CONTAINER\_O

### EMS_AB_FORM_DATA {#EMS-AB-FORM-DATA}
```
public static final PidTagPropertyDescriptor EMS_AB_FORM_DATA
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FORM\_DATA

### EMS_AB_FORWARDING_ADDRESS {#EMS-AB-FORWARDING-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_FORWARDING_ADDRESS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_FORWARDING\_ADDRESS

### EMS_AB_GARBAGE_COLL_PERIOD {#EMS-AB-GARBAGE-COLL-PERIOD}
```
public static final PidTagPropertyDescriptor EMS_AB_GARBAGE_COLL_PERIOD
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GARBAGE\_COLL\_PERIOD

### EMS_AB_GATEWAY_LOCAL_CRED {#EMS-AB-GATEWAY-LOCAL-CRED}
```
public static final PidTagPropertyDescriptor EMS_AB_GATEWAY_LOCAL_CRED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GATEWAY\_LOCAL\_CRED

### EMS_AB_GATEWAY_LOCAL_DESIG {#EMS-AB-GATEWAY-LOCAL-DESIG}
```
public static final PidTagPropertyDescriptor EMS_AB_GATEWAY_LOCAL_DESIG
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GATEWAY\_LOCAL\_DESIG

### EMS_AB_GATEWAY_PROXY {#EMS-AB-GATEWAY-PROXY}
```
public static final PidTagPropertyDescriptor EMS_AB_GATEWAY_PROXY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GATEWAY\_PROXY

### EMS_AB_GATEWAY_ROUTING_TREE {#EMS-AB-GATEWAY-ROUTING-TREE}
```
public static final PidTagPropertyDescriptor EMS_AB_GATEWAY_ROUTING_TREE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GATEWAY\_ROUTING\_TREE

### EMS_AB_GENERATION_QUALIFIER {#EMS-AB-GENERATION-QUALIFIER}
```
public static final PidTagPropertyDescriptor EMS_AB_GENERATION_QUALIFIER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GENERATION\_QUALIFIER

### EMS_AB_GROUP_BY_ATTR_1 {#EMS-AB-GROUP-BY-ATTR-1}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_1
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_1

### EMS_AB_GROUP_BY_ATTR_2 {#EMS-AB-GROUP-BY-ATTR-2}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_2
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_2

### EMS_AB_GROUP_BY_ATTR_3 {#EMS-AB-GROUP-BY-ATTR-3}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_3
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_3

### EMS_AB_GROUP_BY_ATTR_4 {#EMS-AB-GROUP-BY-ATTR-4}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_4
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_4

### EMS_AB_GROUP_BY_ATTR_VALUE_DN {#EMS-AB-GROUP-BY-ATTR-VALUE-DN}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_VALUE_DN
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_VALUE\_DN

### EMS_AB_GROUP_BY_ATTR_VALUE_DN_O {#EMS-AB-GROUP-BY-ATTR-VALUE-DN-O}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_VALUE_DN_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_VALUE\_DN\_O

### EMS_AB_GROUP_BY_ATTR_VALUE_STR {#EMS-AB-GROUP-BY-ATTR-VALUE-STR}
```
public static final PidTagPropertyDescriptor EMS_AB_GROUP_BY_ATTR_VALUE_STR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_GROUP\_BY\_ATTR\_VALUE\_STR

### EMS_AB_GWART_LAST_MODIFIED {#EMS-AB-GWART-LAST-MODIFIED}
```
public static final PidTagPropertyDescriptor EMS_AB_GWART_LAST_MODIFIED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_GWART\_LAST\_MODIFIED

### EMS_AB_HAS_FULL_REPLICA_NCS {#EMS-AB-HAS-FULL-REPLICA-NCS}
```
public static final PidTagPropertyDescriptor EMS_AB_HAS_FULL_REPLICA_NCS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HAS\_FULL\_REPLICA\_NCS

### EMS_AB_HAS_FULL_REPLICA_NCS_O {#EMS-AB-HAS-FULL-REPLICA-NCS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_HAS_FULL_REPLICA_NCS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HAS\_FULL\_REPLICA\_NCS\_O

### EMS_AB_HAS_MASTER_NCS {#EMS-AB-HAS-MASTER-NCS}
```
public static final PidTagPropertyDescriptor EMS_AB_HAS_MASTER_NCS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HAS\_MASTER\_NCS

### EMS_AB_HAS_MASTER_NCS_O {#EMS-AB-HAS-MASTER-NCS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_HAS_MASTER_NCS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HAS\_MASTER\_NCS\_O

### EMS_AB_HELP_DATA_16 {#EMS-AB-HELP-DATA-16}
```
public static final PidTagPropertyDescriptor EMS_AB_HELP_DATA_16
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HELP\_DATA16

### EMS_AB_HELP_DATA_32 {#EMS-AB-HELP-DATA-32}
```
public static final PidTagPropertyDescriptor EMS_AB_HELP_DATA_32
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HELP\_DATA32

### EMS_AB_HELP_FILE_NAME {#EMS-AB-HELP-FILE-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_HELP_FILE_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HELP\_FILE\_NAME

### EMS_AB_HEURISTICS {#EMS-AB-HEURISTICS}
```
public static final PidTagPropertyDescriptor EMS_AB_HEURISTICS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HEURISTICS

### EMS_AB_HIDE_DL_MEMBERSHIP {#EMS-AB-HIDE-DL-MEMBERSHIP}
```
public static final PidTagPropertyDescriptor EMS_AB_HIDE_DL_MEMBERSHIP
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HIDE\_DL\_MEMBERSHIP

### EMS_AB_HIDE_FROM_ADDRESS_BOOK {#EMS-AB-HIDE-FROM-ADDRESS-BOOK}
```
public static final PidTagPropertyDescriptor EMS_AB_HIDE_FROM_ADDRESS_BOOK
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HIDE\_FROM\_ADDRESS\_BOOK

### EMS_AB_HIERARCHY_PATH {#EMS-AB-HIERARCHY-PATH}
```
public static final PidTagPropertyDescriptor EMS_AB_HIERARCHY_PATH
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HIERARCHY\_PATH

### EMS_AB_HOME_MDB_BL {#EMS-AB-HOME-MDB-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_HOME_MDB_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOME\_MDB\_BL

### EMS_AB_HOME_MDB_BL_O {#EMS-AB-HOME-MDB-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_HOME_MDB_BL_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOME\_MDB\_BL\_O

### EMS_AB_HOME_MTA {#EMS-AB-HOME-MTA}
```
public static final PidTagPropertyDescriptor EMS_AB_HOME_MTA
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOME\_MTA

### EMS_AB_HOME_MTA_O {#EMS-AB-HOME-MTA-O}
```
public static final PidTagPropertyDescriptor EMS_AB_HOME_MTA_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOME\_MTA\_O

### EMS_AB_HOME_PUBLIC_SERVER {#EMS-AB-HOME-PUBLIC-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_HOME_PUBLIC_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOME\_PUBLIC\_SERVER

### EMS_AB_HOME_PUBLIC_SERVER_O {#EMS-AB-HOME-PUBLIC-SERVER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_HOME_PUBLIC_SERVER_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOME\_PUBLIC\_SERVER\_O

### EMS_AB_HOUSE_IDENTIFIER {#EMS-AB-HOUSE-IDENTIFIER}
```
public static final PidTagPropertyDescriptor EMS_AB_HOUSE_IDENTIFIER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HOUSE\_IDENTIFIER

### EMS_AB_HTTP_PUB_AB_ATTRIBUTES {#EMS-AB-HTTP-PUB-AB-ATTRIBUTES}
```
public static final PidTagPropertyDescriptor EMS_AB_HTTP_PUB_AB_ATTRIBUTES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HTTP\_PUB\_AB\_ATTRIBUTES

### EMS_AB_HTTP_PUB_GAL {#EMS-AB-HTTP-PUB-GAL}
```
public static final PidTagPropertyDescriptor EMS_AB_HTTP_PUB_GAL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HTTP\_PUB\_GAL

### EMS_AB_HTTP_PUB_GAL_LIMIT {#EMS-AB-HTTP-PUB-GAL-LIMIT}
```
public static final PidTagPropertyDescriptor EMS_AB_HTTP_PUB_GAL_LIMIT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HTTP\_PUB\_GAL\_LIMIT

### EMS_AB_HTTP_PUB_PF {#EMS-AB-HTTP-PUB-PF}
```
public static final PidTagPropertyDescriptor EMS_AB_HTTP_PUB_PF
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HTTP\_PUB\_PF

### EMS_AB_HTTP_SERVERS {#EMS-AB-HTTP-SERVERS}
```
public static final PidTagPropertyDescriptor EMS_AB_HTTP_SERVERS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_HTTP\_SERVERS

### EMS_AB_IMPORTED_FROM {#EMS-AB-IMPORTED-FROM}
```
public static final PidTagPropertyDescriptor EMS_AB_IMPORTED_FROM
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_EMS\_AB\_IMPORTED\_FROM

### EMS_AB_IMPORT_CONTAINER {#EMS-AB-IMPORT-CONTAINER}
```
public static final PidTagPropertyDescriptor EMS_AB_IMPORT_CONTAINER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_IMPORT\_CONTAINER

### EMS_AB_IMPORT_CONTAINER_O {#EMS-AB-IMPORT-CONTAINER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_IMPORT_CONTAINER_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_IMPORT\_CONTAINER\_O

### EMS_AB_IMPORT_SENSITIVITY {#EMS-AB-IMPORT-SENSITIVITY}
```
public static final PidTagPropertyDescriptor EMS_AB_IMPORT_SENSITIVITY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_IMPORT\_SENSITIVITY

### EMS_AB_INBOUND_ACCEPT_ALL {#EMS-AB-INBOUND-ACCEPT-ALL}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_ACCEPT_ALL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_ACCEPT\_ALL

### EMS_AB_INBOUND_DN {#EMS-AB-INBOUND-DN}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_DN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_DN

### EMS_AB_INBOUND_DN_O {#EMS-AB-INBOUND-DN-O}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_DN_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_DN\_O

### EMS_AB_INBOUND_HOST {#EMS-AB-INBOUND-HOST}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_HOST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_HOST

### EMS_AB_INBOUND_NEWSFEED {#EMS-AB-INBOUND-NEWSFEED}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_NEWSFEED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_NEWSFEED

### EMS_AB_INBOUND_NEWSFEED_TYPE {#EMS-AB-INBOUND-NEWSFEED-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_NEWSFEED_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_NEWSFEED\_TYPE

### EMS_AB_INBOUND_SITES {#EMS-AB-INBOUND-SITES}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_SITES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_SITES

### EMS_AB_INBOUND_SITES_O {#EMS-AB-INBOUND-SITES-O}
```
public static final PidTagPropertyDescriptor EMS_AB_INBOUND_SITES_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INBOUND\_SITES\_O

### EMS_AB_INCOMING_MSG_SIZE_LIMIT {#EMS-AB-INCOMING-MSG-SIZE-LIMIT}
```
public static final PidTagPropertyDescriptor EMS_AB_INCOMING_MSG_SIZE_LIMIT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INCOMING\_MSG\_SIZE\_LIMIT

### EMS_AB_INCOMING_PASSWORD {#EMS-AB-INCOMING-PASSWORD}
```
public static final PidTagPropertyDescriptor EMS_AB_INCOMING_PASSWORD
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INCOMING\_PASSWORD

### EMS_AB_INSADMIN {#EMS-AB-INSADMIN}
```
public static final PidTagPropertyDescriptor EMS_AB_INSADMIN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INSADMIN

### EMS_AB_INSADMIN_O {#EMS-AB-INSADMIN-O}
```
public static final PidTagPropertyDescriptor EMS_AB_INSADMIN_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INSADMIN\_O

### EMS_AB_INSTANCE_TYPE {#EMS-AB-INSTANCE-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_INSTANCE_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INSTANCE\_TYPE

### EMS_AB_INTERNATIONAL_ISDN_NUMBER {#EMS-AB-INTERNATIONAL-ISDN-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_INTERNATIONAL_ISDN_NUMBER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INTERNATIONAL\_ISDN\_NUMBER

### EMS_AB_INVOCATION_ID {#EMS-AB-INVOCATION-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_INVOCATION_ID
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_INVOCATION\_ID

### EMS_AB_IS_DELETED {#EMS-AB-IS-DELETED}
```
public static final PidTagPropertyDescriptor EMS_AB_IS_DELETED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_IS\_DELETED

### EMS_AB_IS_SINGLE_VALUED {#EMS-AB-IS-SINGLE-VALUED}
```
public static final PidTagPropertyDescriptor EMS_AB_IS_SINGLE_VALUED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_IS\_SINGLE\_VALUED

### EMS_AB_KCC_STATUS {#EMS-AB-KCC-STATUS}
```
public static final PidTagPropertyDescriptor EMS_AB_KCC_STATUS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_KCC\_STATUS

### EMS_AB_KM_SERVER {#EMS-AB-KM-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_KM_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_KM\_SERVER

### EMS_AB_KM_SERVER_O {#EMS-AB-KM-SERVER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_KM_SERVER_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_KM\_SERVER\_O

### EMS_AB_KNOWLEDGE_INFORMATION {#EMS-AB-KNOWLEDGE-INFORMATION}
```
public static final PidTagPropertyDescriptor EMS_AB_KNOWLEDGE_INFORMATION
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_KNOWLEDGE\_INFORMATION

### EMS_AB_LABELEDURI {#EMS-AB-LABELEDURI}
```
public static final PidTagPropertyDescriptor EMS_AB_LABELEDURI
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_LABELEDURI

### EMS_AB_LANGUAGE {#EMS-AB-LANGUAGE}
```
public static final PidTagPropertyDescriptor EMS_AB_LANGUAGE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LANGUAGE

### EMS_AB_LANGUAGE_ISO_639 {#EMS-AB-LANGUAGE-ISO-639}
```
public static final PidTagPropertyDescriptor EMS_AB_LANGUAGE_ISO_639
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LANGUAGE\_ISO639

### EMS_AB_LDAP_DISPLAY_NAME {#EMS-AB-LDAP-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_LDAP_DISPLAY_NAME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LDAP\_DISPLAY\_NAME

### EMS_AB_LDAP_SEARCH_CFG {#EMS-AB-LDAP-SEARCH-CFG}
```
public static final PidTagPropertyDescriptor EMS_AB_LDAP_SEARCH_CFG
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LDAP\_SEARCH\_CFG

### EMS_AB_LINE_WRAP {#EMS-AB-LINE-WRAP}
```
public static final PidTagPropertyDescriptor EMS_AB_LINE_WRAP
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LINE\_WRAP

### EMS_AB_LINK_ID {#EMS-AB-LINK-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_LINK_ID
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LINK\_ID

### EMS_AB_LIST_PUBLIC_FOLDERS {#EMS-AB-LIST-PUBLIC-FOLDERS}
```
public static final PidTagPropertyDescriptor EMS_AB_LIST_PUBLIC_FOLDERS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LIST\_PUBLIC\_FOLDERS

### EMS_AB_LOCAL_BRIDGE_HEAD {#EMS-AB-LOCAL-BRIDGE-HEAD}
```
public static final PidTagPropertyDescriptor EMS_AB_LOCAL_BRIDGE_HEAD
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOCAL\_BRIDGE\_HEAD

### EMS_AB_LOCAL_BRIDGE_HEAD_ADDRESS {#EMS-AB-LOCAL-BRIDGE-HEAD-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_LOCAL_BRIDGE_HEAD_ADDRESS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOCAL\_BRIDGE\_HEAD\_ADDRESS

### EMS_AB_LOCAL_INITIAL_TURN {#EMS-AB-LOCAL-INITIAL-TURN}
```
public static final PidTagPropertyDescriptor EMS_AB_LOCAL_INITIAL_TURN
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOCAL\_INITIAL\_TURN

### EMS_AB_LOCAL_SCOPE {#EMS-AB-LOCAL-SCOPE}
```
public static final PidTagPropertyDescriptor EMS_AB_LOCAL_SCOPE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOCAL\_SCOPE

### EMS_AB_LOCAL_SCOPE_O {#EMS-AB-LOCAL-SCOPE-O}
```
public static final PidTagPropertyDescriptor EMS_AB_LOCAL_SCOPE_O
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOCAL\_SCOPE\_O

### EMS_AB_LOG_FILENAME {#EMS-AB-LOG-FILENAME}
```
public static final PidTagPropertyDescriptor EMS_AB_LOG_FILENAME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOG\_FILENAME

### EMS_AB_LOG_ROLLOVER_INTERVAL {#EMS-AB-LOG-ROLLOVER-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_LOG_ROLLOVER_INTERVAL
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_LOG\_ROLLOVER\_INTERVAL

### EMS_AB_MAIL_DROP {#EMS-AB-MAIL-DROP}
```
public static final PidTagPropertyDescriptor EMS_AB_MAIL_DROP
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MAIL\_DROP

### EMS_AB_MAINTAIN_AUTOREPLY_HISTORY {#EMS-AB-MAINTAIN-AUTOREPLY-HISTORY}
```
public static final PidTagPropertyDescriptor EMS_AB_MAINTAIN_AUTOREPLY_HISTORY
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MAINTAIN\_AUTOREPLY\_HISTORY

### EMS_AB_MAPI_DISPLAY_TYPE {#EMS-AB-MAPI-DISPLAY-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_MAPI_DISPLAY_TYPE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MAPI\_DISPLAY\_TYPE

### EMS_AB_MAPI_ID {#EMS-AB-MAPI-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_MAPI_ID
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MAPI\_ID

### EMS_AB_MAXIMUM_OBJECT_ID {#EMS-AB-MAXIMUM-OBJECT-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_MAXIMUM_OBJECT_ID
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MAXIMUM\_OBJECT\_ID

### EMS_AB_MDB_BACKOFF_INTERVAL {#EMS-AB-MDB-BACKOFF-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_MDB_BACKOFF_INTERVAL
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MDB\_BACKOFF\_INTERVAL

### EMS_AB_MDB_MSG_TIME_OUT_PERIOD {#EMS-AB-MDB-MSG-TIME-OUT-PERIOD}
```
public static final PidTagPropertyDescriptor EMS_AB_MDB_MSG_TIME_OUT_PERIOD
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MDB\_MSG\_TIME\_OUT\_PERIOD

### EMS_AB_MDB_OVER_QUOTA_LIMIT {#EMS-AB-MDB-OVER-QUOTA-LIMIT}
```
public static final PidTagPropertyDescriptor EMS_AB_MDB_OVER_QUOTA_LIMIT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MDB\_OVER\_QUOTA\_LIMIT

### EMS_AB_MDB_STORAGE_QUOTA {#EMS-AB-MDB-STORAGE-QUOTA}
```
public static final PidTagPropertyDescriptor EMS_AB_MDB_STORAGE_QUOTA
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MDB\_STORAGE\_QUOTA

### EMS_AB_MDB_UNREAD_LIMIT {#EMS-AB-MDB-UNREAD-LIMIT}
```
public static final PidTagPropertyDescriptor EMS_AB_MDB_UNREAD_LIMIT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MDB\_UNREAD\_LIMIT

### EMS_AB_MDB_USE_DEFAULTS {#EMS-AB-MDB-USE-DEFAULTS}
```
public static final PidTagPropertyDescriptor EMS_AB_MDB_USE_DEFAULTS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MDB\_USE\_DEFAULTS

### EMS_AB_MESSAGE_TRACKING_ENABLED {#EMS-AB-MESSAGE-TRACKING-ENABLED}
```
public static final PidTagPropertyDescriptor EMS_AB_MESSAGE_TRACKING_ENABLED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MESSAGE\_TRACKING\_ENABLED

### EMS_AB_MIME_TYPES {#EMS-AB-MIME-TYPES}
```
public static final PidTagPropertyDescriptor EMS_AB_MIME_TYPES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MIME\_TYPES

### EMS_AB_MODERATED {#EMS-AB-MODERATED}
```
public static final PidTagPropertyDescriptor EMS_AB_MODERATED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MODERATED

### EMS_AB_MODERATOR {#EMS-AB-MODERATOR}
```
public static final PidTagPropertyDescriptor EMS_AB_MODERATOR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MODERATOR

### EMS_AB_MONITORED_CONFIGURATIONS {#EMS-AB-MONITORED-CONFIGURATIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORED_CONFIGURATIONS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORED\_CONFIGURATIONS

### EMS_AB_MONITORED_CONFIGURATIONS_O {#EMS-AB-MONITORED-CONFIGURATIONS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORED_CONFIGURATIONS_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORED\_CONFIGURATIONS\_O

### EMS_AB_MONITORED_SERVERS {#EMS-AB-MONITORED-SERVERS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORED_SERVERS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORED\_SERVERS

### EMS_AB_MONITORED_SERVERS_O {#EMS-AB-MONITORED-SERVERS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORED_SERVERS_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORED\_SERVERS\_O

### EMS_AB_MONITORED_SERVICES {#EMS-AB-MONITORED-SERVICES}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORED_SERVICES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORED\_SERVICES

### EMS_AB_MONITORING_ALERT_DELAY {#EMS-AB-MONITORING-ALERT-DELAY}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_ALERT_DELAY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_ALERT\_DELAY

### EMS_AB_MONITORING_ALERT_UNITS {#EMS-AB-MONITORING-ALERT-UNITS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_ALERT_UNITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_ALERT\_UNITS

### EMS_AB_MONITORING_AVAILABILITY_STYLE {#EMS-AB-MONITORING-AVAILABILITY-STYLE}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_AVAILABILITY_STYLE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_AVAILABILITY\_STYLE

### EMS_AB_MONITORING_AVAILABILITY_WINDOW {#EMS-AB-MONITORING-AVAILABILITY-WINDOW}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_AVAILABILITY_WINDOW
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_AVAILABILITY\_WINDOW

### EMS_AB_MONITORING_CACHED_VIA_MAIL {#EMS-AB-MONITORING-CACHED-VIA-MAIL}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_CACHED_VIA_MAIL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_CACHED\_VIA\_MAIL

### EMS_AB_MONITORING_CACHED_VIA_MAIL_O {#EMS-AB-MONITORING-CACHED-VIA-MAIL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_CACHED_VIA_MAIL_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_CACHED\_VIA\_MAIL\_O

### EMS_AB_MONITORING_CACHED_VIA_RPC {#EMS-AB-MONITORING-CACHED-VIA-RPC}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_CACHED_VIA_RPC
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_CACHED\_VIA\_RPC

### EMS_AB_MONITORING_CACHED_VIA_RPC_O {#EMS-AB-MONITORING-CACHED-VIA-RPC-O}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_CACHED_VIA_RPC_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_CACHED\_VIA\_RPC\_O

### EMS_AB_MONITORING_ESCALATION_PROCEDURE {#EMS-AB-MONITORING-ESCALATION-PROCEDURE}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_ESCALATION_PROCEDURE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_ESCALATION\_PROCEDURE

### EMS_AB_MONITORING_HOTSITE_POLL_INTERVAL {#EMS-AB-MONITORING-HOTSITE-POLL-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_HOTSITE_POLL_INTERVAL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_HOTSITE\_POLL\_INTERVAL

### EMS_AB_MONITORING_HOTSITE_POLL_UNITS {#EMS-AB-MONITORING-HOTSITE-POLL-UNITS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_HOTSITE_POLL_UNITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_HOTSITE\_POLL\_UNITS

### EMS_AB_MONITORING_MAIL_UPDATE_INTERVAL {#EMS-AB-MONITORING-MAIL-UPDATE-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_MAIL_UPDATE_INTERVAL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_MAIL\_UPDATE\_INTERVAL

### EMS_AB_MONITORING_MAIL_UPDATE_UNITS {#EMS-AB-MONITORING-MAIL-UPDATE-UNITS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_MAIL_UPDATE_UNITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_MAIL\_UPDATE\_UNITS

### EMS_AB_MONITORING_NORMAL_POLL_INTERVAL {#EMS-AB-MONITORING-NORMAL-POLL-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_NORMAL_POLL_INTERVAL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_NORMAL\_POLL\_INTERVAL

### EMS_AB_MONITORING_NORMAL_POLL_UNITS {#EMS-AB-MONITORING-NORMAL-POLL-UNITS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_NORMAL_POLL_UNITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_NORMAL\_POLL\_UNITS

### EMS_AB_MONITORING_RECIPIENTS {#EMS-AB-MONITORING-RECIPIENTS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_RECIPIENTS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_MONITORING\_RECIPIENTS

### EMS_AB_MONITORING_RECIPIENTS_NDR {#EMS-AB-MONITORING-RECIPIENTS-NDR}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_RECIPIENTS_NDR
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_RECIPIENTS\_NDR

### EMS_AB_MONITORING_RECIPIENTS_NDR_O {#EMS-AB-MONITORING-RECIPIENTS-NDR-O}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_RECIPIENTS_NDR_O
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_RECIPIENTS\_NDR\_O

### EMS_AB_MONITORING_RECIPIENTS_O {#EMS-AB-MONITORING-RECIPIENTS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_RECIPIENTS_O
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_RECIPIENTS\_O

### EMS_AB_MONITORING_RPC_UPDATE_INTERVAL {#EMS-AB-MONITORING-RPC-UPDATE-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_RPC_UPDATE_INTERVAL
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_RPC\_UPDATE\_INTERVAL

### EMS_AB_MONITORING_RPC_UPDATE_UNITS {#EMS-AB-MONITORING-RPC-UPDATE-UNITS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_RPC_UPDATE_UNITS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_RPC\_UPDATE\_UNITS

### EMS_AB_MONITORING_WARNING_DELAY {#EMS-AB-MONITORING-WARNING-DELAY}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_WARNING_DELAY
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_WARNING\_DELAY

### EMS_AB_MONITORING_WARNING_UNITS {#EMS-AB-MONITORING-WARNING-UNITS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITORING_WARNING_UNITS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITORING\_WARNING\_UNITS

### EMS_AB_MONITOR_CLOCK {#EMS-AB-MONITOR-CLOCK}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITOR_CLOCK
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITOR\_CLOCK

### EMS_AB_MONITOR_SERVERS {#EMS-AB-MONITOR-SERVERS}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITOR_SERVERS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITOR\_SERVERS

### EMS_AB_MONITOR_SERVICES {#EMS-AB-MONITOR-SERVICES}
```
public static final PidTagPropertyDescriptor EMS_AB_MONITOR_SERVICES
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MONITOR\_SERVICES

### EMS_AB_MTA_LOCAL_CRED {#EMS-AB-MTA-LOCAL-CRED}
```
public static final PidTagPropertyDescriptor EMS_AB_MTA_LOCAL_CRED
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MTA\_LOCAL\_CRED

### EMS_AB_MTA_LOCAL_DESIG {#EMS-AB-MTA-LOCAL-DESIG}
```
public static final PidTagPropertyDescriptor EMS_AB_MTA_LOCAL_DESIG
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_MTA\_LOCAL\_DESIG

### EMS_AB_NEWSFEED_TYPE {#EMS-AB-NEWSFEED-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_NEWSFEED_TYPE
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NEWSFEED\_TYPE

### EMS_AB_NEWSGROUP {#EMS-AB-NEWSGROUP}
```
public static final PidTagPropertyDescriptor EMS_AB_NEWSGROUP
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NEWSGROUP

### EMS_AB_NEWSGROUP_LIST {#EMS-AB-NEWSGROUP-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_NEWSGROUP_LIST
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NEWSGROUP\_LIST

### EMS_AB_NNTP_CHARACTER_SET {#EMS-AB-NNTP-CHARACTER-SET}
```
public static final PidTagPropertyDescriptor EMS_AB_NNTP_CHARACTER_SET
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NNTP\_CHARACTER\_SET

### EMS_AB_NNTP_CONTENT_FORMAT {#EMS-AB-NNTP-CONTENT-FORMAT}
```
public static final PidTagPropertyDescriptor EMS_AB_NNTP_CONTENT_FORMAT
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NNTP\_CONTENT\_FORMAT

### EMS_AB_NNTP_DISTRIBUTIONS {#EMS-AB-NNTP-DISTRIBUTIONS}
```
public static final PidTagPropertyDescriptor EMS_AB_NNTP_DISTRIBUTIONS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NNTP\_DISTRIBUTIONS

### EMS_AB_NNTP_DISTRIBUTIONS_FLAG {#EMS-AB-NNTP-DISTRIBUTIONS-FLAG}
```
public static final PidTagPropertyDescriptor EMS_AB_NNTP_DISTRIBUTIONS_FLAG
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NNTP\_DISTRIBUTIONS\_FLAG

### EMS_AB_NNTP_NEWSFEEDS {#EMS-AB-NNTP-NEWSFEEDS}
```
public static final PidTagPropertyDescriptor EMS_AB_NNTP_NEWSFEEDS
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NNTP\_NEWSFEEDS

### EMS_AB_NNTP_NEWSFEEDS_O {#EMS-AB-NNTP-NEWSFEEDS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_NNTP_NEWSFEEDS_O
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NNTP\_NEWSFEEDS\_O

### EMS_AB_NT_MACHINE_NAME {#EMS-AB-NT-MACHINE-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_NT_MACHINE_NAME
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NT\_MACHINE\_NAME

### EMS_AB_NT_SECURITY_DESCRIPTOR {#EMS-AB-NT-SECURITY-DESCRIPTOR}
```
public static final PidTagPropertyDescriptor EMS_AB_NT_SECURITY_DESCRIPTOR
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NT\_SECURITY\_DESCRIPTOR

### EMS_AB_NUM_OF_OPEN_RETRIES {#EMS-AB-NUM-OF-OPEN-RETRIES}
```
public static final PidTagPropertyDescriptor EMS_AB_NUM_OF_OPEN_RETRIES
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NUM\_OF\_OPEN\_RETRIES

### EMS_AB_NUM_OF_TRANSFER_RETRIES {#EMS-AB-NUM-OF-TRANSFER-RETRIES}
```
public static final PidTagPropertyDescriptor EMS_AB_NUM_OF_TRANSFER_RETRIES
```


Microsoft® Exchange 定义此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_NUM\_OF\_TRANSFER\_RETRIES

### EMS_AB_N_ADDRESS {#EMS-AB-N-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_N_ADDRESS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_N\_ADDRESS

### EMS_AB_N_ADDRESS_TYPE {#EMS-AB-N-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_N_ADDRESS_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_N\_ADDRESS\_TYPE

### EMS_AB_OBJECT_CLASS_CATEGORY {#EMS-AB-OBJECT-CLASS-CATEGORY}
```
public static final PidTagPropertyDescriptor EMS_AB_OBJECT_CLASS_CATEGORY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OBJECT\_CLASS\_CATEGORY

### EMS_AB_OBJECT_OID {#EMS-AB-OBJECT-OID}
```
public static final PidTagPropertyDescriptor EMS_AB_OBJECT_OID
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OBJECT\_OID

### EMS_AB_OBJECT_VERSION {#EMS-AB-OBJECT-VERSION}
```
public static final PidTagPropertyDescriptor EMS_AB_OBJECT_VERSION
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OBJECT\_VERSION

### EMS_AB_OBJ_VIEW_CONTAINERS {#EMS-AB-OBJ-VIEW-CONTAINERS}
```
public static final PidTagPropertyDescriptor EMS_AB_OBJ_VIEW_CONTAINERS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OBJ\_VIEW\_CONTAINERS

### EMS_AB_OBJ_VIEW_CONTAINERS_O {#EMS-AB-OBJ-VIEW-CONTAINERS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_OBJ_VIEW_CONTAINERS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OBJ\_VIEW\_CONTAINERS\_O

### EMS_AB_OFF_LINE_AB_CONTAINERS {#EMS-AB-OFF-LINE-AB-CONTAINERS}
```
public static final PidTagPropertyDescriptor EMS_AB_OFF_LINE_AB_CONTAINERS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OFF\_LINE\_AB\_CONTAINERS

### EMS_AB_OFF_LINE_AB_CONTAINERS_O {#EMS-AB-OFF-LINE-AB-CONTAINERS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_OFF_LINE_AB_CONTAINERS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OFF\_LINE\_AB\_CONTAINERS\_O

### EMS_AB_OFF_LINE_AB_SCHEDULE {#EMS-AB-OFF-LINE-AB-SCHEDULE}
```
public static final PidTagPropertyDescriptor EMS_AB_OFF_LINE_AB_SCHEDULE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OFF\_LINE\_AB\_SCHEDULE

### EMS_AB_OFF_LINE_AB_SERVER {#EMS-AB-OFF-LINE-AB-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_OFF_LINE_AB_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OFF\_LINE\_AB\_SERVER

### EMS_AB_OFF_LINE_AB_SERVER_O {#EMS-AB-OFF-LINE-AB-SERVER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_OFF_LINE_AB_SERVER_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OFF\_LINE\_AB\_SERVER\_O

### EMS_AB_OFF_LINE_AB_STYLE {#EMS-AB-OFF-LINE-AB-STYLE}
```
public static final PidTagPropertyDescriptor EMS_AB_OFF_LINE_AB_STYLE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OFF\_LINE\_AB\_STYLE

### EMS_AB_OID_TYPE {#EMS-AB-OID-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_OID_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OID\_TYPE

### EMS_AB_OM_OBJECT_CLASS {#EMS-AB-OM-OBJECT-CLASS}
```
public static final PidTagPropertyDescriptor EMS_AB_OM_OBJECT_CLASS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OM\_OBJECT\_CLASS

### EMS_AB_OM_SYNTAX {#EMS-AB-OM-SYNTAX}
```
public static final PidTagPropertyDescriptor EMS_AB_OM_SYNTAX
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OM\_SYNTAX

### EMS_AB_OOF_REPLY_TO_ORIGINATOR {#EMS-AB-OOF-REPLY-TO-ORIGINATOR}
```
public static final PidTagPropertyDescriptor EMS_AB_OOF_REPLY_TO_ORIGINATOR
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OOF\_REPLY\_TO\_ORIGINATOR

### EMS_AB_OPEN_RETRY_INTERVAL {#EMS-AB-OPEN-RETRY-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_OPEN_RETRY_INTERVAL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OPEN\_RETRY\_INTERVAL

### EMS_AB_ORGANIZATIONAL_UNIT_NAME {#EMS-AB-ORGANIZATIONAL-UNIT-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_ORGANIZATIONAL_UNIT_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ORGANIZATIONAL\_UNIT\_NAME

### EMS_AB_ORGANIZATION_NAME {#EMS-AB-ORGANIZATION-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_ORGANIZATION_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ORGANIZATION\_NAME

### EMS_AB_ORIGINAL_DISPLAY_TABLE {#EMS-AB-ORIGINAL-DISPLAY-TABLE}
```
public static final PidTagPropertyDescriptor EMS_AB_ORIGINAL_DISPLAY_TABLE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ORIGINAL\_DISPLAY\_TABLE

### EMS_AB_ORIGINAL_DISPLAY_TABLE_MSDOS {#EMS-AB-ORIGINAL-DISPLAY-TABLE-MSDOS}
```
public static final PidTagPropertyDescriptor EMS_AB_ORIGINAL_DISPLAY_TABLE_MSDOS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ORIGINAL\_DISPLAY\_TABLE\_MSDOS

### EMS_AB_OTHER_RECIPS {#EMS-AB-OTHER-RECIPS}
```
public static final PidTagPropertyDescriptor EMS_AB_OTHER_RECIPS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OTHER\_RECIPS

### EMS_AB_OUTBOUND_HOST {#EMS-AB-OUTBOUND-HOST}
```
public static final PidTagPropertyDescriptor EMS_AB_OUTBOUND_HOST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OUTBOUND\_HOST

### EMS_AB_OUTBOUND_HOST_TYPE {#EMS-AB-OUTBOUND-HOST-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_OUTBOUND_HOST_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_OUTBOUND\_HOST\_TYPE

### EMS_AB_OUTBOUND_NEWSFEED {#EMS-AB-OUTBOUND-NEWSFEED}
```
public static final PidTagPropertyDescriptor EMS_AB_OUTBOUND_NEWSFEED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_OUTBOUND\_NEWSFEED

### EMS_AB_OUTBOUND_SITES {#EMS-AB-OUTBOUND-SITES}
```
public static final PidTagPropertyDescriptor EMS_AB_OUTBOUND_SITES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_OUTBOUND\_SITES

### EMS_AB_OUTBOUND_SITES_O {#EMS-AB-OUTBOUND-SITES-O}
```
public static final PidTagPropertyDescriptor EMS_AB_OUTBOUND_SITES_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_OUTBOUND\_SITES\_O

### EMS_AB_OUTGOING_MSG_SIZE_LIMIT {#EMS-AB-OUTGOING-MSG-SIZE-LIMIT}
```
public static final PidTagPropertyDescriptor EMS_AB_OUTGOING_MSG_SIZE_LIMIT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_OUTGOING\_MSG\_SIZE\_LIMIT

### EMS_AB_OVERRIDE_NNTP_CONTENT_FORMAT {#EMS-AB-OVERRIDE-NNTP-CONTENT-FORMAT}
```
public static final PidTagPropertyDescriptor EMS_AB_OVERRIDE_NNTP_CONTENT_FORMAT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_OVERRIDE\_NNTP\_CONTENT\_FORMAT

### EMS_AB_OWA_SERVER {#EMS-AB-OWA-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_OWA_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_OWA\_SERVER

### EMS_AB_PERIOD_REPL_STAGGER {#EMS-AB-PERIOD-REPL-STAGGER}
```
public static final PidTagPropertyDescriptor EMS_AB_PERIOD_REPL_STAGGER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PERIOD\_REPL\_STAGGER

### EMS_AB_PERIOD_REP_SYNC_TIMES {#EMS-AB-PERIOD-REP-SYNC-TIMES}
```
public static final PidTagPropertyDescriptor EMS_AB_PERIOD_REP_SYNC_TIMES
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PERIOD\_REP\_SYNC\_TIMES

### EMS_AB_PERSONAL_TITLE {#EMS-AB-PERSONAL-TITLE}
```
public static final PidTagPropertyDescriptor EMS_AB_PERSONAL_TITLE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PERSONAL\_TITLE

### EMS_AB_PER_MSG_DIALOG_DISPLAY_TABLE {#EMS-AB-PER-MSG-DIALOG-DISPLAY-TABLE}
```
public static final PidTagPropertyDescriptor EMS_AB_PER_MSG_DIALOG_DISPLAY_TABLE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PER\_MSG\_DIALOG\_DISPLAY\_TABLE

### EMS_AB_PER_RECIP_DIALOG_DISPLAY_TABLE {#EMS-AB-PER-RECIP-DIALOG-DISPLAY-TABLE}
```
public static final PidTagPropertyDescriptor EMS_AB_PER_RECIP_DIALOG_DISPLAY_TABLE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PER\_RECIP\_DIALOG\_DISPLAY\_TABLE

### EMS_AB_PF_CONTACTS {#EMS-AB-PF-CONTACTS}
```
public static final PidTagPropertyDescriptor EMS_AB_PF_CONTACTS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PF\_CONTACTS

### EMS_AB_PF_CONTACTS_O {#EMS-AB-PF-CONTACTS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_PF_CONTACTS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PF\_CONTACTS\_O

### EMS_AB_POP_CHARACTER_SET {#EMS-AB-POP-CHARACTER-SET}
```
public static final PidTagPropertyDescriptor EMS_AB_POP_CHARACTER_SET
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_POP\_CHARACTER\_SET

### EMS_AB_POP_CONTENT_FORMAT {#EMS-AB-POP-CONTENT-FORMAT}
```
public static final PidTagPropertyDescriptor EMS_AB_POP_CONTENT_FORMAT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_POP\_CONTENT\_FORMAT

### EMS_AB_PORT_NUMBER {#EMS-AB-PORT-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_PORT_NUMBER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PORT\_NUMBER

### EMS_AB_POSTAL_ADDRESS {#EMS-AB-POSTAL-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_POSTAL_ADDRESS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_POSTAL\_ADDRESS

### EMS_AB_PREFERRED_DELIVERY_METHOD {#EMS-AB-PREFERRED-DELIVERY-METHOD}
```
public static final PidTagPropertyDescriptor EMS_AB_PREFERRED_DELIVERY_METHOD
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PREFERRED\_DELIVERY\_METHOD

### EMS_AB_PRESERVE_INTERNET_CONTENT {#EMS-AB-PRESERVE-INTERNET-CONTENT}
```
public static final PidTagPropertyDescriptor EMS_AB_PRESERVE_INTERNET_CONTENT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PRESERVE\_INTERNET\_CONTENT

### EMS_AB_PRMD {#EMS-AB-PRMD}
```
public static final PidTagPropertyDescriptor EMS_AB_PRMD
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PRMD

### EMS_AB_PROMO_EXPIRATION {#EMS-AB-PROMO-EXPIRATION}
```
public static final PidTagPropertyDescriptor EMS_AB_PROMO_EXPIRATION
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PROMO\_EXPIRATION

### EMS_AB_PROTOCOL_SETTINGS {#EMS-AB-PROTOCOL-SETTINGS}
```
public static final PidTagPropertyDescriptor EMS_AB_PROTOCOL_SETTINGS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PROTOCOL\_SETTINGS

### EMS_AB_PROXY_GENERATION_ENABLED {#EMS-AB-PROXY-GENERATION-ENABLED}
```
public static final PidTagPropertyDescriptor EMS_AB_PROXY_GENERATION_ENABLED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PROXY\_GENERATION\_ENABLED

### EMS_AB_PROXY_GENERATOR_DLL {#EMS-AB-PROXY-GENERATOR-DLL}
```
public static final PidTagPropertyDescriptor EMS_AB_PROXY_GENERATOR_DLL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PROXY\_GENERATOR\_DLL

### EMS_AB_PUBLIC_DELEGATES_BL {#EMS-AB-PUBLIC-DELEGATES-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_PUBLIC_DELEGATES_BL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名： PR\_EMS\_AB\_PUBLIC\_DELEGATES\_BL

### EMS_AB_PUBLIC_DELEGATES_BL_O {#EMS-AB-PUBLIC-DELEGATES-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_PUBLIC_DELEGATES_BL_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_PUBLIC\_DELEGATES\_BL\_O

### EMS_AB_P_SELECTOR {#EMS-AB-P-SELECTOR}
```
public static final PidTagPropertyDescriptor EMS_AB_P_SELECTOR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_P\_SELECTOR

### EMS_AB_P_SELECTOR_INBOUND {#EMS-AB-P-SELECTOR-INBOUND}
```
public static final PidTagPropertyDescriptor EMS_AB_P_SELECTOR_INBOUND
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_P\_SELECTOR\_INBOUND

### EMS_AB_QUOTA_NOTIFICATION_SCHEDULE {#EMS-AB-QUOTA-NOTIFICATION-SCHEDULE}
```
public static final PidTagPropertyDescriptor EMS_AB_QUOTA_NOTIFICATION_SCHEDULE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_QUOTA\_NOTIFICATION\_SCHEDULE

### EMS_AB_QUOTA_NOTIFICATION_STYLE {#EMS-AB-QUOTA-NOTIFICATION-STYLE}
```
public static final PidTagPropertyDescriptor EMS_AB_QUOTA_NOTIFICATION_STYLE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_QUOTA\_NOTIFICATION\_STYLE

### EMS_AB_RANGE_LOWER {#EMS-AB-RANGE-LOWER}
```
public static final PidTagPropertyDescriptor EMS_AB_RANGE_LOWER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RANGE\_LOWER

### EMS_AB_RANGE_UPPER {#EMS-AB-RANGE-UPPER}
```
public static final PidTagPropertyDescriptor EMS_AB_RANGE_UPPER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RANGE\_UPPER

### EMS_AB_RAS_ACCOUNT {#EMS-AB-RAS-ACCOUNT}
```
public static final PidTagPropertyDescriptor EMS_AB_RAS_ACCOUNT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RAS\_ACCOUNT

### EMS_AB_RAS_CALLBACK_NUMBER {#EMS-AB-RAS-CALLBACK-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_RAS_CALLBACK_NUMBER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RAS\_CALLBACK\_NUMBER

### EMS_AB_RAS_PASSWORD {#EMS-AB-RAS-PASSWORD}
```
public static final PidTagPropertyDescriptor EMS_AB_RAS_PASSWORD
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RAS\_PASSWORD

### EMS_AB_RAS_PHONEBOOK_ENTRY_NAME {#EMS-AB-RAS-PHONEBOOK-ENTRY-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_RAS_PHONEBOOK_ENTRY_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RAS\_PHONEBOOK\_ENTRY\_NAME

### EMS_AB_RAS_PHONE_NUMBER {#EMS-AB-RAS-PHONE-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_RAS_PHONE_NUMBER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RAS\_PHONE\_NUMBER

### EMS_AB_RAS_REMOTE_SRVR_NAME {#EMS-AB-RAS-REMOTE-SRVR-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_RAS_REMOTE_SRVR_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_RAS\_REMOTE\_SRVR\_NAME

### EMS_AB_REFERRAL_LIST {#EMS-AB-REFERRAL-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_REFERRAL_LIST
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REFERRAL\_LIST

### EMS_AB_REGISTERED_ADDRESS {#EMS-AB-REGISTERED-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_REGISTERED_ADDRESS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REGISTERED\_ADDRESS

### EMS_AB_REMOTE_BRIDGE_HEAD {#EMS-AB-REMOTE-BRIDGE-HEAD}
```
public static final PidTagPropertyDescriptor EMS_AB_REMOTE_BRIDGE_HEAD
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REMOTE\_BRIDGE\_HEAD

### EMS_AB_REMOTE_BRIDGE_HEAD_ADDRESS {#EMS-AB-REMOTE-BRIDGE-HEAD-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_REMOTE_BRIDGE_HEAD_ADDRESS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REMOTE\_BRIDGE\_HEAD\_ADDRESS

### EMS_AB_REMOTE_OUT_BH_SERVER {#EMS-AB-REMOTE-OUT-BH-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_REMOTE_OUT_BH_SERVER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REMOTE\_OUT\_BH\_SERVER

### EMS_AB_REMOTE_OUT_BH_SERVER_O {#EMS-AB-REMOTE-OUT-BH-SERVER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_REMOTE_OUT_BH_SERVER_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REMOTE\_OUT\_BH\_SERVER\_O

### EMS_AB_REMOTE_SITE {#EMS-AB-REMOTE-SITE}
```
public static final PidTagPropertyDescriptor EMS_AB_REMOTE_SITE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REMOTE\_SITE

### EMS_AB_REMOTE_SITE_O {#EMS-AB-REMOTE-SITE-O}
```
public static final PidTagPropertyDescriptor EMS_AB_REMOTE_SITE_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REMOTE\_SITE\_O

### EMS_AB_REPLICATED_OBJECT_VERSION {#EMS-AB-REPLICATED-OBJECT-VERSION}
```
public static final PidTagPropertyDescriptor EMS_AB_REPLICATED_OBJECT_VERSION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REPLICATED\_OBJECT\_VERSION

### EMS_AB_REPLICATION_MAIL_MSG_SIZE {#EMS-AB-REPLICATION-MAIL-MSG-SIZE}
```
public static final PidTagPropertyDescriptor EMS_AB_REPLICATION_MAIL_MSG_SIZE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REPLICATION\_MAIL\_MSG\_SIZE

### EMS_AB_REPLICATION_SENSITIVITY {#EMS-AB-REPLICATION-SENSITIVITY}
```
public static final PidTagPropertyDescriptor EMS_AB_REPLICATION_SENSITIVITY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REPLICATION\_SENSITIVITY

### EMS_AB_REPLICATION_STAGGER {#EMS-AB-REPLICATION-STAGGER}
```
public static final PidTagPropertyDescriptor EMS_AB_REPLICATION_STAGGER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名： PR\_EMS\_AB\_REPLICATION\_STAGGER

### EMS_AB_REPORT_TO_ORIGINATOR {#EMS-AB-REPORT-TO-ORIGINATOR}
```
public static final PidTagPropertyDescriptor EMS_AB_REPORT_TO_ORIGINATOR
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_REPORT\_TO\_ORIGINATOR

### EMS_AB_REPORT_TO_OWNER {#EMS-AB-REPORT-TO-OWNER}
```
public static final PidTagPropertyDescriptor EMS_AB_REPORT_TO_OWNER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_REPORT\_TO\_OWNER

### EMS_AB_REQUIRE_SSL {#EMS-AB-REQUIRE-SSL}
```
public static final PidTagPropertyDescriptor EMS_AB_REQUIRE_SSL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_REQUIRE\_SSL

### EMS_AB_REQ_SEQ {#EMS-AB-REQ-SEQ}
```
public static final PidTagPropertyDescriptor EMS_AB_REQ_SEQ
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_REQ\_SEQ

### EMS_AB_RESPONSIBLE_LOCAL_DXA {#EMS-AB-RESPONSIBLE-LOCAL-DXA}
```
public static final PidTagPropertyDescriptor EMS_AB_RESPONSIBLE_LOCAL_DXA
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RESPONSIBLE\_LOCAL\_DXA

### EMS_AB_RESPONSIBLE_LOCAL_DXA_O {#EMS-AB-RESPONSIBLE-LOCAL-DXA-O}
```
public static final PidTagPropertyDescriptor EMS_AB_RESPONSIBLE_LOCAL_DXA_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RESPONSIBLE\_LOCAL\_DXA\_O

### EMS_AB_RETURN_EXACT_MSG_SIZE {#EMS-AB-RETURN-EXACT-MSG-SIZE}
```
public static final PidTagPropertyDescriptor EMS_AB_RETURN_EXACT_MSG_SIZE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RETURN\_EXACT\_MSG\_SIZE

### EMS_AB_RID_SERVER {#EMS-AB-RID-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_RID_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RID\_SERVER

### EMS_AB_RID_SERVER_O {#EMS-AB-RID-SERVER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_RID_SERVER_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RID\_SERVER\_O

### EMS_AB_ROLE_OCCUPANT {#EMS-AB-ROLE-OCCUPANT}
```
public static final PidTagPropertyDescriptor EMS_AB_ROLE_OCCUPANT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ROLE\_OCCUPANT

### EMS_AB_ROLE_OCCUPANT_O {#EMS-AB-ROLE-OCCUPANT-O}
```
public static final PidTagPropertyDescriptor EMS_AB_ROLE_OCCUPANT_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ROLE\_OCCUPANT\_O

### EMS_AB_ROOT_NEWSGROUPS_FOLDER_ID {#EMS-AB-ROOT-NEWSGROUPS-FOLDER-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_ROOT_NEWSGROUPS_FOLDER_ID
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ROOT\_NEWSGROUPS\_FOLDER\_ID

### EMS_AB_ROUTING_LIST {#EMS-AB-ROUTING-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_ROUTING_LIST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_ROUTING\_LIST

### EMS_AB_RTS_CHECKPOINT_SIZE {#EMS-AB-RTS-CHECKPOINT-SIZE}
```
public static final PidTagPropertyDescriptor EMS_AB_RTS_CHECKPOINT_SIZE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RTS\_CHECKPOINT\_SIZE

### EMS_AB_RTS_RECOVERY_TIMEOUT {#EMS-AB-RTS-RECOVERY-TIMEOUT}
```
public static final PidTagPropertyDescriptor EMS_AB_RTS_RECOVERY_TIMEOUT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RTS\_RECOVERY\_TIMEOUT

### EMS_AB_RTS_WINDOW_SIZE {#EMS-AB-RTS-WINDOW-SIZE}
```
public static final PidTagPropertyDescriptor EMS_AB_RTS_WINDOW_SIZE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RTS\_WINDOW\_SIZE

### EMS_AB_RUNS_ON {#EMS-AB-RUNS-ON}
```
public static final PidTagPropertyDescriptor EMS_AB_RUNS_ON
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RUNS\_ON

### EMS_AB_RUNS_ON_O {#EMS-AB-RUNS-ON-O}
```
public static final PidTagPropertyDescriptor EMS_AB_RUNS_ON_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_RUNS\_ON\_O

### EMS_AB_SCHEMA_FLAGS {#EMS-AB-SCHEMA-FLAGS}
```
public static final PidTagPropertyDescriptor EMS_AB_SCHEMA_FLAGS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SCHEMA\_FLAGS

### EMS_AB_SCHEMA_VERSION {#EMS-AB-SCHEMA-VERSION}
```
public static final PidTagPropertyDescriptor EMS_AB_SCHEMA_VERSION
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SCHEMA\_VERSION

### EMS_AB_SEARCH_FLAGS {#EMS-AB-SEARCH-FLAGS}
```
public static final PidTagPropertyDescriptor EMS_AB_SEARCH_FLAGS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SEARCH\_FLAGS

### EMS_AB_SEARCH_GUIDE {#EMS-AB-SEARCH-GUIDE}
```
public static final PidTagPropertyDescriptor EMS_AB_SEARCH_GUIDE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SEARCH\_GUIDE

### EMS_AB_SECURITY_POLICY {#EMS-AB-SECURITY-POLICY}
```
public static final PidTagPropertyDescriptor EMS_AB_SECURITY_POLICY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SECURITY\_POLICY

### EMS_AB_SECURITY_PROTOCOL {#EMS-AB-SECURITY-PROTOCOL}
```
public static final PidTagPropertyDescriptor EMS_AB_SECURITY_PROTOCOL
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SECURITY\_PROTOCOL

### EMS_AB_SEE_ALSO {#EMS-AB-SEE-ALSO}
```
public static final PidTagPropertyDescriptor EMS_AB_SEE_ALSO
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\_EMS\_AB\_SEE\_ALSO

### EMS_AB_SEE_ALSO_O {#EMS-AB-SEE-ALSO-O}
```
public static final PidTagPropertyDescriptor EMS_AB_SEE_ALSO_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SEE\_ALSO\_O

### EMS_AB_SEND_EMAIL_MESSAGE {#EMS-AB-SEND-EMAIL-MESSAGE}
```
public static final PidTagPropertyDescriptor EMS_AB_SEND_EMAIL_MESSAGE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SEND\_EMAIL\_MESSAGE

### EMS_AB_SEND_TNEF {#EMS-AB-SEND-TNEF}
```
public static final PidTagPropertyDescriptor EMS_AB_SEND_TNEF
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SEND\_TNEF

### EMS_AB_SERIAL_NUMBER {#EMS-AB-SERIAL-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_SERIAL_NUMBER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERIAL\_NUMBER

### EMS_AB_SERVER {#EMS-AB-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERVER

### EMS_AB_SERVICE_ACTION_FIRST {#EMS-AB-SERVICE-ACTION-FIRST}
```
public static final PidTagPropertyDescriptor EMS_AB_SERVICE_ACTION_FIRST
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERVICE\_ACTION\_FIRST

### EMS_AB_SERVICE_ACTION_OTHER {#EMS-AB-SERVICE-ACTION-OTHER}
```
public static final PidTagPropertyDescriptor EMS_AB_SERVICE_ACTION_OTHER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERVICE\_ACTION\_OTHER

### EMS_AB_SERVICE_ACTION_SECOND {#EMS-AB-SERVICE-ACTION-SECOND}
```
public static final PidTagPropertyDescriptor EMS_AB_SERVICE_ACTION_SECOND
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERVICE\_ACTION\_SECOND

### EMS_AB_SERVICE_RESTART_DELAY {#EMS-AB-SERVICE-RESTART-DELAY}
```
public static final PidTagPropertyDescriptor EMS_AB_SERVICE_RESTART_DELAY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERVICE\_RESTART\_DELAY

### EMS_AB_SERVICE_RESTART_MESSAGE {#EMS-AB-SERVICE-RESTART-MESSAGE}
```
public static final PidTagPropertyDescriptor EMS_AB_SERVICE_RESTART_MESSAGE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SERVICE\_RESTART\_MESSAGE

### EMS_AB_SESSION_DISCONNECT_TIMER {#EMS-AB-SESSION-DISCONNECT-TIMER}
```
public static final PidTagPropertyDescriptor EMS_AB_SESSION_DISCONNECT_TIMER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SESSION\_DISCONNECT\_TIMER

### EMS_AB_SITE_AFFINITY {#EMS-AB-SITE-AFFINITY}
```
public static final PidTagPropertyDescriptor EMS_AB_SITE_AFFINITY
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SITE\_AFFINITY

### EMS_AB_SITE_FOLDER_GUID {#EMS-AB-SITE-FOLDER-GUID}
```
public static final PidTagPropertyDescriptor EMS_AB_SITE_FOLDER_GUID
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SITE\_FOLDER\_GUID

### EMS_AB_SITE_FOLDER_SERVER {#EMS-AB-SITE-FOLDER-SERVER}
```
public static final PidTagPropertyDescriptor EMS_AB_SITE_FOLDER_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SITE\_FOLDER\_SERVER

### EMS_AB_SITE_FOLDER_SERVER_O {#EMS-AB-SITE-FOLDER-SERVER-O}
```
public static final PidTagPropertyDescriptor EMS_AB_SITE_FOLDER_SERVER_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SITE\_FOLDER\_SERVER\_O

### EMS_AB_SITE_PROXY_SPACE {#EMS-AB-SITE-PROXY-SPACE}
```
public static final PidTagPropertyDescriptor EMS_AB_SITE_PROXY_SPACE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SITE\_PROXY\_SPACE

### EMS_AB_SMIME_ALG_LIST_NA {#EMS-AB-SMIME-ALG-LIST-NA}
```
public static final PidTagPropertyDescriptor EMS_AB_SMIME_ALG_LIST_NA
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SMIME\_ALG\_LIST\_NA

### EMS_AB_SMIME_ALG_LIST_OTHER {#EMS-AB-SMIME-ALG-LIST-OTHER}
```
public static final PidTagPropertyDescriptor EMS_AB_SMIME_ALG_LIST_OTHER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SMIME\_ALG\_LIST\_OTHER

### EMS_AB_SMIME_ALG_SELECTED_NA {#EMS-AB-SMIME-ALG-SELECTED-NA}
```
public static final PidTagPropertyDescriptor EMS_AB_SMIME_ALG_SELECTED_NA
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SMIME\_ALG\_SELECTED\_NA

### EMS_AB_SMIME_ALG_SELECTED_OTHER {#EMS-AB-SMIME-ALG-SELECTED-OTHER}
```
public static final PidTagPropertyDescriptor EMS_AB_SMIME_ALG_SELECTED_OTHER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SMIME\_ALG\_SELECTED\_OTHER

### EMS_AB_SPACE_LAST_COMPUTED {#EMS-AB-SPACE-LAST-COMPUTED}
```
public static final PidTagPropertyDescriptor EMS_AB_SPACE_LAST_COMPUTED
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SPACE\_LAST\_COMPUTED

### EMS_AB_STREET_ADDRESS {#EMS-AB-STREET-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_STREET_ADDRESS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_STREET\_ADDRESS

### EMS_AB_SUBMISSION_CONT_LENGTH {#EMS-AB-SUBMISSION-CONT-LENGTH}
```
public static final PidTagPropertyDescriptor EMS_AB_SUBMISSION_CONT_LENGTH
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SUBMISSION\_CONT\_LENGTH

### EMS_AB_SUB_REFS {#EMS-AB-SUB-REFS}
```
public static final PidTagPropertyDescriptor EMS_AB_SUB_REFS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SUB\_REFS

### EMS_AB_SUB_REFS_O {#EMS-AB-SUB-REFS-O}
```
public static final PidTagPropertyDescriptor EMS_AB_SUB_REFS_O
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称： PR\_EMS\_AB\_SUB\_REFS\_O

### EMS_AB_SUB_SITE {#EMS-AB-SUB-SITE}
```
public static final PidTagPropertyDescriptor EMS_AB_SUB_SITE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUB\_SITE

### EMS_AB_SUPPORTED_ALGORITHMS {#EMS-AB-SUPPORTED-ALGORITHMS}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORTED_ALGORITHMS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORTED\_ALGORITHMS

### EMS_AB_SUPPORTED_APPLICATION_CONTEXT {#EMS-AB-SUPPORTED-APPLICATION-CONTEXT}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORTED_APPLICATION_CONTEXT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORTED\_APPLICATION\_CONTEXT

### EMS_AB_SUPPORTING_STACK {#EMS-AB-SUPPORTING-STACK}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORTING_STACK
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORTING\_STACK

### EMS_AB_SUPPORTING_STACK_BL {#EMS-AB-SUPPORTING-STACK-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORTING_STACK_BL
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORTING\_STACK\_BL

### EMS_AB_SUPPORTING_STACK_BL_O {#EMS-AB-SUPPORTING-STACK-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORTING_STACK_BL_O
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORTING\_STACK\_BL\_O

### EMS_AB_SUPPORTING_STACK_O {#EMS-AB-SUPPORTING-STACK-O}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORTING_STACK_O
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORTING\_STACK\_O

### EMS_AB_SUPPORT_SMIME_SIGNATURES {#EMS-AB-SUPPORT-SMIME-SIGNATURES}
```
public static final PidTagPropertyDescriptor EMS_AB_SUPPORT_SMIME_SIGNATURES
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_SUPPORT\_SMIME\_SIGNATURES

### EMS_AB_S_SELECTOR {#EMS-AB-S-SELECTOR}
```
public static final PidTagPropertyDescriptor EMS_AB_S_SELECTOR
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_S\_SELECTOR

### EMS_AB_S_SELECTOR_INBOUND {#EMS-AB-S-SELECTOR-INBOUND}
```
public static final PidTagPropertyDescriptor EMS_AB_S_SELECTOR_INBOUND
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_S\_SELECTOR\_INBOUND

### EMS_AB_TARGET_MTAS {#EMS-AB-TARGET-MTAS}
```
public static final PidTagPropertyDescriptor EMS_AB_TARGET_MTAS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TARGET\_MTAS

### EMS_AB_TELEPHONE_NUMBER {#EMS-AB-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor EMS_AB_TELEPHONE_NUMBER
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TELEPHONE\_NUMBER

### EMS_AB_TELEPHONE_PERSONAL_PAGER {#EMS-AB-TELEPHONE-PERSONAL-PAGER}
```
public static final PidTagPropertyDescriptor EMS_AB_TELEPHONE_PERSONAL_PAGER
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TELEPHONE\_PERSONAL\_PAGER

### EMS_AB_TELETEX_TERMINAL_IDENTIFIER {#EMS-AB-TELETEX-TERMINAL-IDENTIFIER}
```
public static final PidTagPropertyDescriptor EMS_AB_TELETEX_TERMINAL_IDENTIFIER
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TELETEX\_TERMINAL\_IDENTIFIER

### EMS_AB_TEMP_ASSOC_THRESHOLD {#EMS-AB-TEMP-ASSOC-THRESHOLD}
```
public static final PidTagPropertyDescriptor EMS_AB_TEMP_ASSOC_THRESHOLD
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TEMP\_ASSOC\_THRESHOLD

### EMS_AB_TOMBSTONE_LIFETIME {#EMS-AB-TOMBSTONE-LIFETIME}
```
public static final PidTagPropertyDescriptor EMS_AB_TOMBSTONE_LIFETIME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TOMBSTONE\_LIFETIME

### EMS_AB_TRACKING_LOG_PATH_NAME {#EMS-AB-TRACKING-LOG-PATH-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_TRACKING_LOG_PATH_NAME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRACKING\_LOG\_PATH\_NAME

### EMS_AB_TRANSFER_RETRY_INTERVAL {#EMS-AB-TRANSFER-RETRY-INTERVAL}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANSFER_RETRY_INTERVAL
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANSFER\_RETRY\_INTERVAL

### EMS_AB_TRANSFER_TIMEOUT_NON_URGENT {#EMS-AB-TRANSFER-TIMEOUT-NON-URGENT}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANSFER_TIMEOUT_NON_URGENT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANSFER\_TIMEOUT\_NON\_URGENT

### EMS_AB_TRANSFER_TIMEOUT_NORMAL {#EMS-AB-TRANSFER-TIMEOUT-NORMAL}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANSFER_TIMEOUT_NORMAL
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANSFER\_TIMEOUT\_NORMAL

### EMS_AB_TRANSFER_TIMEOUT_URGENT {#EMS-AB-TRANSFER-TIMEOUT-URGENT}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANSFER_TIMEOUT_URGENT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANSFER\_TIMEOUT\_URGENT

### EMS_AB_TRANSLATION_TABLE_USED {#EMS-AB-TRANSLATION-TABLE-USED}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANSLATION_TABLE_USED
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANSLATION\_TABLE\_USED

### EMS_AB_TRANSPORT_EXPEDITED_DATA {#EMS-AB-TRANSPORT-EXPEDITED-DATA}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANSPORT_EXPEDITED_DATA
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANSPORT\_EXPEDITED\_DATA

### EMS_AB_TRANS_RETRY_MINS {#EMS-AB-TRANS-RETRY-MINS}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANS_RETRY_MINS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANS\_RETRY\_MINS

### EMS_AB_TRANS_TIMEOUT_MINS {#EMS-AB-TRANS-TIMEOUT-MINS}
```
public static final PidTagPropertyDescriptor EMS_AB_TRANS_TIMEOUT_MINS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：备用名称：PR\_EMS\_AB\_TRANS\_TIMEOUT\_MINS

### EMS_AB_TRUST_LEVEL {#EMS-AB-TRUST-LEVEL}
```
public static final PidTagPropertyDescriptor EMS_AB_TRUST_LEVEL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_TRUST\_LEVEL

### EMS_AB_TURN_REQUEST_THRESHOLD {#EMS-AB-TURN-REQUEST-THRESHOLD}
```
public static final PidTagPropertyDescriptor EMS_AB_TURN_REQUEST_THRESHOLD
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_TURN\_REQUEST\_THRESHOLD

### EMS_AB_TWO_WAY_ALTERNATE_FACILITY {#EMS-AB-TWO-WAY-ALTERNATE-FACILITY}
```
public static final PidTagPropertyDescriptor EMS_AB_TWO_WAY_ALTERNATE_FACILITY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_TWO\_WAY\_ALTERNATE\_FACILITY

### EMS_AB_TYPE {#EMS-AB-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_TYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_TYPE

### EMS_AB_T_SELECTOR {#EMS-AB-T-SELECTOR}
```
public static final PidTagPropertyDescriptor EMS_AB_T_SELECTOR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_T\_SELECTOR

### EMS_AB_T_SELECTOR_INBOUND {#EMS-AB-T-SELECTOR-INBOUND}
```
public static final PidTagPropertyDescriptor EMS_AB_T_SELECTOR_INBOUND
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_T\_SELECTOR\_INBOUND

### EMS_AB_UNAUTH_ORIG_BL {#EMS-AB-UNAUTH-ORIG-BL}
```
public static final PidTagPropertyDescriptor EMS_AB_UNAUTH_ORIG_BL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_UNAUTH\_ORIG\_BL

### EMS_AB_UNAUTH_ORIG_BL_O {#EMS-AB-UNAUTH-ORIG-BL-O}
```
public static final PidTagPropertyDescriptor EMS_AB_UNAUTH_ORIG_BL_O
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_UNAUTH\_ORIG\_BL\_O

### EMS_AB_USENET_SITE_NAME {#EMS-AB-USENET-SITE-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_USENET_SITE_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USENET\_SITE\_NAME

### EMS_AB_USER_PASSWORD {#EMS-AB-USER-PASSWORD}
```
public static final PidTagPropertyDescriptor EMS_AB_USER_PASSWORD
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USER\_PASSWORD

### EMS_AB_USE_SERVER_VALUES {#EMS-AB-USE-SERVER-VALUES}
```
public static final PidTagPropertyDescriptor EMS_AB_USE_SERVER_VALUES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USE\_SERVER\_VALUES

### EMS_AB_USE_SITE_VALUES {#EMS-AB-USE-SITE-VALUES}
```
public static final PidTagPropertyDescriptor EMS_AB_USE_SITE_VALUES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USE\_SITE\_VALUES

### EMS_AB_USN_CHANGED {#EMS-AB-USN-CHANGED}
```
public static final PidTagPropertyDescriptor EMS_AB_USN_CHANGED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USN\_CHANGED

### EMS_AB_USN_CREATED {#EMS-AB-USN-CREATED}
```
public static final PidTagPropertyDescriptor EMS_AB_USN_CREATED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USN\_CREATED

### EMS_AB_USN_DSA_LAST_OBJ_REMOVED {#EMS-AB-USN-DSA-LAST-OBJ-REMOVED}
```
public static final PidTagPropertyDescriptor EMS_AB_USN_DSA_LAST_OBJ_REMOVED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USN\_DSA\_LAST\_OBJ\_REMOVED

### EMS_AB_USN_INTERSITE {#EMS-AB-USN-INTERSITE}
```
public static final PidTagPropertyDescriptor EMS_AB_USN_INTERSITE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USN\_INTERSITE

### EMS_AB_USN_LAST_OBJ_REM {#EMS-AB-USN-LAST-OBJ-REM}
```
public static final PidTagPropertyDescriptor EMS_AB_USN_LAST_OBJ_REM
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USN\_LAST\_OBJ\_REM

### EMS_AB_USN_SOURCE {#EMS-AB-USN-SOURCE}
```
public static final PidTagPropertyDescriptor EMS_AB_USN_SOURCE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_USN\_SOURCE

### EMS_AB_VIEW_CONTAINER_1 {#EMS-AB-VIEW-CONTAINER-1}
```
public static final PidTagPropertyDescriptor EMS_AB_VIEW_CONTAINER_1
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VIEW\_CONTAINER\_1

### EMS_AB_VIEW_CONTAINER_2 {#EMS-AB-VIEW-CONTAINER-2}
```
public static final PidTagPropertyDescriptor EMS_AB_VIEW_CONTAINER_2
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VIEW\_CONTAINER\_2

### EMS_AB_VIEW_CONTAINER_3 {#EMS-AB-VIEW-CONTAINER-3}
```
public static final PidTagPropertyDescriptor EMS_AB_VIEW_CONTAINER_3
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VIEW\_CONTAINER\_3

### EMS_AB_VIEW_DEFINITION {#EMS-AB-VIEW-DEFINITION}
```
public static final PidTagPropertyDescriptor EMS_AB_VIEW_DEFINITION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VIEW\_DEFINITION

### EMS_AB_VIEW_FLAGS {#EMS-AB-VIEW-FLAGS}
```
public static final PidTagPropertyDescriptor EMS_AB_VIEW_FLAGS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VIEW\_FLAGS

### EMS_AB_VIEW_SITE {#EMS-AB-VIEW-SITE}
```
public static final PidTagPropertyDescriptor EMS_AB_VIEW_SITE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VIEW\_SITE

### EMS_AB_VOICE_MAIL_FLAGS {#EMS-AB-VOICE-MAIL-FLAGS}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_FLAGS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_EMS\_AB\_VOICE\_MAIL\_FLAGS

### EMS_AB_VOICE_MAIL_GREETINGS {#EMS-AB-VOICE-MAIL-GREETINGS}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_GREETINGS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_GREETINGS

### EMS_AB_VOICE_MAIL_PASSWORD {#EMS-AB-VOICE-MAIL-PASSWORD}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_PASSWORD
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_PASSWORD

### EMS_AB_VOICE_MAIL_RECORDED_NAME {#EMS-AB-VOICE-MAIL-RECORDED-NAME}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_RECORDED_NAME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_RECORDED\_NAME

### EMS_AB_VOICE_MAIL_RECORDING_LENGTH {#EMS-AB-VOICE-MAIL-RECORDING-LENGTH}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_RECORDING_LENGTH
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_RECORDING\_LENGTH

### EMS_AB_VOICE_MAIL_SPEED {#EMS-AB-VOICE-MAIL-SPEED}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_SPEED
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_SPEED

### EMS_AB_VOICE_MAIL_SYSTEM_GUID {#EMS-AB-VOICE-MAIL-SYSTEM-GUID}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_SYSTEM_GUID
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_SYSTEM\_GUID

### EMS_AB_VOICE_MAIL_USER_ID {#EMS-AB-VOICE-MAIL-USER-ID}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_USER_ID
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_USER\_ID

### EMS_AB_VOICE_MAIL_VOLUME {#EMS-AB-VOICE-MAIL-VOLUME}
```
public static final PidTagPropertyDescriptor EMS_AB_VOICE_MAIL_VOLUME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_VOICE\_MAIL\_VOLUME

### EMS_AB_WWW_HOME_PAGE {#EMS-AB-WWW-HOME-PAGE}
```
public static final PidTagPropertyDescriptor EMS_AB_WWW_HOME_PAGE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_WWW\_HOME\_PAGE

### EMS_AB_XMIT_TIMEOUT_NON_URGENT {#EMS-AB-XMIT-TIMEOUT-NON-URGENT}
```
public static final PidTagPropertyDescriptor EMS_AB_XMIT_TIMEOUT_NON_URGENT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_XMIT\_TIMEOUT\_NON\_URGENT

### EMS_AB_XMIT_TIMEOUT_NORMAL {#EMS-AB-XMIT-TIMEOUT-NORMAL}
```
public static final PidTagPropertyDescriptor EMS_AB_XMIT_TIMEOUT_NORMAL
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_XMIT\_TIMEOUT\_NORMAL

### EMS_AB_XMIT_TIMEOUT_URGENT {#EMS-AB-XMIT-TIMEOUT-URGENT}
```
public static final PidTagPropertyDescriptor EMS_AB_XMIT_TIMEOUT_URGENT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_XMIT\_TIMEOUT\_URGENT

### EMS_AB_X_121_ADDRESS {#EMS-AB-X-121-ADDRESS}
```
public static final PidTagPropertyDescriptor EMS_AB_X_121_ADDRESS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X121\_ADDRESS

### EMS_AB_X_25_CALL_USER_DATA_INCOMING {#EMS-AB-X-25-CALL-USER-DATA-INCOMING}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_CALL_USER_DATA_INCOMING
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_CALL\_USER\_DATA\_INCOMING

### EMS_AB_X_25_CALL_USER_DATA_OUTGOING {#EMS-AB-X-25-CALL-USER-DATA-OUTGOING}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_CALL_USER_DATA_OUTGOING
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_CALL\_USER\_DATA\_OUTGOING

### EMS_AB_X_25_FACILITIES_DATA_INCOMING {#EMS-AB-X-25-FACILITIES-DATA-INCOMING}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_FACILITIES_DATA_INCOMING
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_FACILITIES\_DATA\_INCOMING

### EMS_AB_X_25_FACILITIES_DATA_OUTGOING {#EMS-AB-X-25-FACILITIES-DATA-OUTGOING}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_FACILITIES_DATA_OUTGOING
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_FACILITIES\_DATA\_OUTGOING

### EMS_AB_X_25_LEASED_LINE_PORT {#EMS-AB-X-25-LEASED-LINE-PORT}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_LEASED_LINE_PORT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_LEASED\_LINE\_PORT

### EMS_AB_X_25_LEASED_OR_SWITCHED {#EMS-AB-X-25-LEASED-OR-SWITCHED}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_LEASED_OR_SWITCHED
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_LEASED\_OR\_SWITCHED

### EMS_AB_X_25_REMOTE_MTA_PHONE {#EMS-AB-X-25-REMOTE-MTA-PHONE}
```
public static final PidTagPropertyDescriptor EMS_AB_X_25_REMOTE_MTA_PHONE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X25\_REMOTE\_MTA\_PHONE

### EMS_AB_X_400_ATTACHMENT_TYPE {#EMS-AB-X-400-ATTACHMENT-TYPE}
```
public static final PidTagPropertyDescriptor EMS_AB_X_400_ATTACHMENT_TYPE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X400\_ATTACHMENT\_TYPE

### EMS_AB_X_400_SELECTOR_SYNTAX {#EMS-AB-X-400-SELECTOR-SYNTAX}
```
public static final PidTagPropertyDescriptor EMS_AB_X_400_SELECTOR_SYNTAX
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X400\_SELECTOR\_SYNTAX

### EMS_AB_X_500_ACCESS_CONTROL_LIST {#EMS-AB-X-500-ACCESS-CONTROL-LIST}
```
public static final PidTagPropertyDescriptor EMS_AB_X_500_ACCESS_CONTROL_LIST
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X500\_ACCESS\_CONTROL\_LIST

### EMS_AB_X_500_NC {#EMS-AB-X-500-NC}
```
public static final PidTagPropertyDescriptor EMS_AB_X_500_NC
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X500\_NC

### EMS_AB_X_500_RDN {#EMS-AB-X-500-RDN}
```
public static final PidTagPropertyDescriptor EMS_AB_X_500_RDN
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称: 备用名称: PR\_EMS\_AB\_X500\_RDN

### END_DATE {#END-DATE}
```
public static final PidTagPropertyDescriptor END_DATE
```


包含 PidLidAppointmentEndWhole 属性的值（第 2.14 节）。区域：MapiEnvelope 属性集 规范名称：PidTagEndDate 替代名称：PR\_END\_DATE, http://schemas.microsoft.com/mapi/end\_date

### END_RECURRENCE_DATE {#END-RECURRENCE-DATE}
```
public static final PidLidPropertyDescriptor END_RECURRENCE_DATE
```


标识重复范围的结束日期。区域：Meetings 规范名称：PidLidEndRecurrenceDate 替代名称：LID\_END\_RECUR\_DATE

### END_RECURRENCE_TIME {#END-RECURRENCE-TIME}
```
public static final PidLidPropertyDescriptor END_RECURRENCE_TIME
```


标识重复范围的结束时间。区域：Meetings 规范名称：PidLidEndRecurrenceTime 替代名称：LID\_END\_RECUR\_TIME

### ENTRY_ID {#ENTRY-ID}
```
public static final PidTagPropertyDescriptor ENTRY_ID
```


包含用于识别多种不同类型消息对象的信息。区域：ID Properties 规范名称：PidTagEntryId 替代名称：PR\_ENTRYID, ptagEntryId

### EVENTS_ROOT_FOLDER_ENTRYID {#EVENTS-ROOT-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor EVENTS_ROOT_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_EVENTS\_ROOT\_FOLDER\_ENTRYID

### EXCEPTION_END_TIME {#EXCEPTION-END-TIME}
```
public static final PidTagPropertyDescriptor EXCEPTION_END_TIME
```


包含在创建异常时，计算机本地时区中异常的结束日期和时间。区域：MessageClassDefinedNonTransmittable 规范名称：PidTagExceptionEndTime 替代名称：PR\_EXCEPTION\_ENDTIME, ptagExceptionEndTime

### EXCEPTION_REPLACE_TIME {#EXCEPTION-REPLACE-TIME}
```
public static final PidLidPropertyDescriptor EXCEPTION_REPLACE_TIME
```


指定在 UTC 中的日期和时间，位于重复模式中将被异常替换的时间点。区域：Calendar 规范名称：PidLidExceptionReplaceTime 替代名称：dispidExceptionReplaceTime

### EXCEPTION_START_TIME {#EXCEPTION-START-TIME}
```
public static final PidTagPropertyDescriptor EXCEPTION_START_TIME
```


包含在创建异常时，计算机本地时区中异常的开始日期和时间。区域：MessageClassDefinedNonTransmittable 规范名称：PidTagExceptionStartTime 替代名称：PR\_EXCEPTION\_STARTTIME, ptagExceptionStartTime

### EXCESS_STORAGE_USED {#EXCESS-STORAGE-USED}
```
public static final PidTagPropertyDescriptor EXCESS_STORAGE_USED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_EXCESS\_STORAGE\_USED

### EXCHANGE_INTENDED_BUSY_STATUS {#EXCHANGE-INTENDED-BUSY-STATUS}
```
public static final PidNamePropertyDescriptor EXCHANGE_INTENDED_BUSY_STATUS
```


指定会议请求中会议的预期空闲/忙碌状态。区域：Common 规范名称：PidNameExchangeIntendedBusyStatus 替代名称：http://schemas.microsoft.com/exchange/intendedbusystatus

### EXCHANGE_JUNK_EMAIL_MOVE_STAMP {#EXCHANGE-JUNK-EMAIL-MOVE-STAMP}
```
public static final PidNamePropertyDescriptor EXCHANGE_JUNK_EMAIL_MOVE_STAMP
```


指示该消息不应被垃圾邮件过滤器处理。区域：Secure Messaging Properties 规范名称：PidNameExchangeJunkEmailMoveStamp 替代名称：http://schemas.microsoft.com/exchange/junkemailmovestamp

### EXCHANGE_MODIFY_EXCEPTION_STRUCTURE {#EXCHANGE-MODIFY-EXCEPTION-STRUCTURE}
```
public static final PidNamePropertyDescriptor EXCHANGE_MODIFY_EXCEPTION_STRUCTURE
```


指定用于修改重复异常的结构。区域：Common 规范名称：PidNameExchangeModifyExceptionStructure 替代名称：http://schemas.microsoft.com/exchange/modifyexceptionstruct

### EXCHANGE_NO_MODIFY_EXCEPTIONS {#EXCHANGE-NO-MODIFY-EXCEPTIONS}
```
public static final PidNamePropertyDescriptor EXCHANGE_NO_MODIFY_EXCEPTIONS
```


指示是否可以修改对重复约会的异常。区域：Common 规范名称：PidNameExchangeNoModifyExceptions 替代名称：http://schemas.microsoft.com/exchange/nomodifyexceptions

### EXCHANGE_NT_SECURITY_DESCRIPTOR {#EXCHANGE-NT-SECURITY-DESCRIPTOR}
```
public static final PidTagPropertyDescriptor EXCHANGE_NT_SECURITY_DESCRIPTOR
```


包含该项的已计算安全描述符。区域：Calendar Document 规范名称：PidTagExchangeNTSecurityDescriptor 替代名称：http://schemas.microsoft.com/exchange/ntsecuritydescriptor,

### EXCHANGE_PATTERN_END {#EXCHANGE-PATTERN-END}
```
public static final PidNamePropertyDescriptor EXCHANGE_PATTERN_END
```


标识重复约会实例结束的最晚时间。区域：Common 规范名称：PidNameExchangePatternEnd 替代名称：http://schemas.microsoft.com/exchange/patternend

### EXCHANGE_PATTERN_START {#EXCHANGE-PATTERN-START}
```
public static final PidNamePropertyDescriptor EXCHANGE_PATTERN_START
```


标识重复约会实例开始的最早时间。区域：Common 规范名称：PidNameExchangePatternStart 替代名称：http://schemas.microsoft.com/exchange/patternstart

### EXCHANGE_REMINDER_INTERVAL {#EXCHANGE-REMINDER-INTERVAL}
```
public static final PidNamePropertyDescriptor EXCHANGE_REMINDER_INTERVAL
```


标识提醒之间的时间（秒）。区域：Common 规范名称：PidNameExchangeReminderInterval 替代名称：http://schemas.microsoft.com/exchange/reminderinterval

### EXCH_DATABASE_SCHEMA {#EXCH-DATABASE-SCHEMA}
```
public static final PidNamePropertyDescriptor EXCH_DATABASE_SCHEMA
```


指定一组 URL，用于标识同一消息存储中包含模式定义项的其他文件夹。区域：Common 规范名称：PidNameExchDatabaseSchema 替代名称：urn:schemas-microsoft-com:exch-data:baseschema

### EXCH_DATA_EXPECTED_CONTENT_CLASS {#EXCH-DATA-EXPECTED-CONTENT-CLASS}
```
public static final PidNamePropertyDescriptor EXCH_DATA_EXPECTED_CONTENT_CLASS
```


指定一组名称，指示文件夹内项目的预期内容类。区域：Common 规范名称：PidNameExchDataExpectedContentClass 替代名称：urn:schemas-microsoft-com:exch-data:expected-content-class

### EXCH_DATA_SCHEMA_COLLECTION_REFERENCE {#EXCH-DATA-SCHEMA-COLLECTION-REFERENCE}
```
public static final PidNamePropertyDescriptor EXCH_DATA_SCHEMA_COLLECTION_REFERENCE
```


指定一组名称，指示文件夹内项目的预期内容类。区域：Common 规范名称：PidNameExchDataSchemaCollectionReference 替代名称：urn:schemas-microsoft-com:exch-data:schema-collection-ref

### EXPIRY_NUMBER {#EXPIRY-NUMBER}
```
public static final PidTagPropertyDescriptor EXPIRY_NUMBER
```


包含一个整数值，该值与 PidTagExpiryUnits 属性（第 2.681 节）一起用于定义过期发送时间。区域：MapiStatus 规范名称：PidTagExpiryNumber 替代名称：PR\_EXPIRY\_NUMBER

### EXPIRY_TIME {#EXPIRY-TIME}
```
public static final PidTagPropertyDescriptor EXPIRY_TIME
```


包含以 UTC 为单位的时间，在此之后如果消息延迟到达，客户端希望接收过期事件。区域：MapiEnvelope 规范名称：PidTagExpiryTime 替代名称：PR\_EXPIRY\_TIME, ptagExpiryTime, urn:schemas:httpmail:expiry-date,

### EXPIRY_UNITS {#EXPIRY-UNITS}
```
public static final PidTagPropertyDescriptor EXPIRY_UNITS
```


包含 PidTagExpiryNumber 属性（第 2.679 节）值的时间单位。区域：MapiStatus 规范名称：PidTagExpiryUnits 替代名称：PR\_EXPIRY\_UNITS

### EXPLICIT_CONVERSION {#EXPLICIT-CONVERSION}
```
public static final PidTagPropertyDescriptor EXPLICIT_CONVERSION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_EXPLICIT\_CONVERSION

### EXTENDED_ACL_DATA {#EXTENDED-ACL-DATA}
```
public static final PidTagPropertyDescriptor EXTENDED_ACL_DATA
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 替代名称：PR\_EXTENDED\_ACL\_DATA

### EXTENDED_FOLDER_FLAGS {#EXTENDED-FOLDER-FLAGS}
```
public static final PidTagPropertyDescriptor EXTENDED_FOLDER_FLAGS
```


包含文件夹的编码子属性。区域：MapiContainer 标准名称：PidTagExtendedFolderFlags 替代名称：PR\_EXTENDED\_FOLDER\_FLAGS, ptagExtendedFolderFlags

### EXTENDED_RULE_MESSAGE_ACTIONS {#EXTENDED-RULE-MESSAGE-ACTIONS}
```
public static final PidTagPropertyDescriptor EXTENDED_RULE_MESSAGE_ACTIONS
```


包含关于规则中使用的已命名属性的操作信息。区域：Rules 标准名称：PidTagExtendedRuleMessageActions 替代名称：PR\_EXTENDED\_RULE\_MSG\_ACTIONS

### EXTENDED_RULE_MESSAGE_CONDITION {#EXTENDED-RULE-MESSAGE-CONDITION}
```
public static final PidTagPropertyDescriptor EXTENDED_RULE_MESSAGE_CONDITION
```


包含关于规则中使用的已命名属性的条件信息。区域：Rules 标准名称：PidTagExtendedRuleMessageCondition 替代名称：PR\_EXTENDED\_RULE\_MSG\_CONDITION

### EXTENDED_RULE_SIZE_LIMIT {#EXTENDED-RULE-SIZE-LIMIT}
```
public static final PidTagPropertyDescriptor EXTENDED_RULE_SIZE_LIMIT
```


包含用户在单个扩展规则中允许累计的最大大小（字节）。区域：Rules 标准名称：PidTagExtendedRuleSizeLimit 替代名称：PR\_EXTENDED\_RULE\_SIZE\_LIMIT

### EXTRACTED_ADDRESSES {#EXTRACTED-ADDRESSES}
```
public static final PidNamePropertyDescriptor EXTRACTED_ADDRESSES
```


包含一个包含单个 AddressSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedAddresses 替代名称：dispidXmlExtractedAddresses

### EXTRACTED_CONTACTS {#EXTRACTED-CONTACTS}
```
public static final PidNamePropertyDescriptor EXTRACTED_CONTACTS
```


包含一个包含单个 ContactSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedContacts 替代名称：dispidXmlExtractedContacts

### EXTRACTED_EMAILS {#EXTRACTED-EMAILS}
```
public static final PidNamePropertyDescriptor EXTRACTED_EMAILS
```


包含一个包含单个 EmailSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedEmails 替代名称：dispidXmlExtractedEmails

### EXTRACTED_MEETINGS {#EXTRACTED-MEETINGS}
```
public static final PidNamePropertyDescriptor EXTRACTED_MEETINGS
```


包含一个包含单个 MeetingSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedMeetings 替代名称：dispidXmlExtractedMeetings

### EXTRACTED_PHONES {#EXTRACTED-PHONES}
```
public static final PidNamePropertyDescriptor EXTRACTED_PHONES
```


包含一个包含单个 PhoneSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedPhones 替代名称：dispidXmlExtractedPhones

### EXTRACTED_TASKS {#EXTRACTED-TASKS}
```
public static final PidNamePropertyDescriptor EXTRACTED_TASKS
```


包含一个包含单个 TaskSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedTasks 替代名称：dispidXmlExtractedTasks

### EXTRACTED_URLS {#EXTRACTED-URLS}
```
public static final PidNamePropertyDescriptor EXTRACTED_URLS
```


包含一个包含单个 UrlSet 元素的 XML 文档。区域：Extracted Entities 标准名称：PidNameExtractedUrls 替代名称：dispidXmlExtractedUrls

### EX_CURRENT_VERSION {#EX-CURRENT-VERSION}
```
public static final PidTagPropertyDescriptor EX_CURRENT_VERSION
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_CURRENT\_VERSION

### EX_SECURITY {#EX-SECURITY}
```
public static final PidTagPropertyDescriptor EX_SECURITY
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_SECURITY

### FAST_TRANSFER {#FAST-TRANSFER}
```
public static final PidTagPropertyDescriptor FAST_TRANSFER
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_FAST\_TRANSFER

### FAVORITES_DEFAULT_NAME {#FAVORITES-DEFAULT-NAME}
```
public static final PidTagPropertyDescriptor FAVORITES_DEFAULT_NAME
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_FAVORITES\_DEFAULT\_NAME

### FAX_1_ADDRESS_TYPE {#FAX-1-ADDRESS-TYPE}
```
public static final PidLidPropertyDescriptor FAX_1_ADDRESS_TYPE
```


包含字符串值 "FAX"。区域：Contact Properties 标准名称：PidLidFax1AddressType 替代名称：dispidFax1AddrType

### FAX_1_EMAIL_ADDRESS {#FAX-1-EMAIL-ADDRESS}
```
public static final PidLidPropertyDescriptor FAX_1_EMAIL_ADDRESS
```


包含用户可读的显示名称，后跟 "@" 字符，再后跟传真号码。区域：Contact Properties 标准名称：PidLidFax1EmailAddress 替代名称：dispidFax1EmailAddress

### FAX_1_ORIGINAL_DISPLAY_NAME {#FAX-1-ORIGINAL-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor FAX_1_ORIGINAL_DISPLAY_NAME
```


包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。区域：Contact Properties 标准名称：PidLidFax1OriginalDisplayName 替代名称：dispidFax1OriginalDisplayName

### FAX_1_ORIGINAL_ENTRY_ID {#FAX-1-ORIGINAL-ENTRY-ID}
```
public static final PidLidPropertyDescriptor FAX_1_ORIGINAL_ENTRY_ID
```


指定与此传真地址对应的一次性 EntryID。区域：Contact Properties 标准名称：PidLidFax1OriginalEntryId 替代名称：dispidFax1OriginalEntryID

### FAX_2_ADDRESS_TYPE {#FAX-2-ADDRESS-TYPE}
```
public static final PidLidPropertyDescriptor FAX_2_ADDRESS_TYPE
```


包含字符串值 "FAX"。区域：Contact Properties 标准名称：PidLidFax2AddressType 替代名称：dispidFax2AddrType

### FAX_2_EMAIL_ADDRESS {#FAX-2-EMAIL-ADDRESS}
```
public static final PidLidPropertyDescriptor FAX_2_EMAIL_ADDRESS
```


包含用户可读的显示名称，后跟 "@" 字符，再后跟传真号码。区域：Contact Properties 标准名称：PidLidFax2EmailAddress 替代名称：dispidFax2EmailAddress

### FAX_2_ORIGINAL_DISPLAY_NAME {#FAX-2-ORIGINAL-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor FAX_2_ORIGINAL_DISPLAY_NAME
```


包含与 PidTagNormalizedSubject 属性（第 2.803 节）相同的值。区域：Contact Properties 标准名称：PidLidFax2OriginalDisplayName 替代名称：dispidFax2OriginalDisplayName

### FAX_2_ORIGINAL_ENTRY_ID {#FAX-2-ORIGINAL-ENTRY-ID}
```
public static final PidLidPropertyDescriptor FAX_2_ORIGINAL_ENTRY_ID
```


指定对应此传真地址的一次性 EntryID。区域：Contact Properties 标准名称：PidLidFax2OriginalEntryId 替代名称：dispidFax2OriginalEntryID

### FAX_3_ADDRESS_TYPE {#FAX-3-ADDRESS-TYPE}
```
public static final PidLidPropertyDescriptor FAX_3_ADDRESS_TYPE
```


包含字符串值 "FAX"。区域：Contact Properties 标准名称：PidLidFax3AddressType 替代名称：dispidFax3AddrType

### FAX_3_EMAIL_ADDRESS {#FAX-3-EMAIL-ADDRESS}
```
public static final PidLidPropertyDescriptor FAX_3_EMAIL_ADDRESS
```


包含用户可读的显示名称，后跟 "@" 字符，再后跟传真号码。区域：Contact Properties 标准名称：PidLidFax3EmailAddress 替代名称：dispidFax3EmailAddress

### FAX_3_ORIGINAL_DISPLAY_NAME {#FAX-3-ORIGINAL-DISPLAY-NAME}
```
public static final PidLidPropertyDescriptor FAX_3_ORIGINAL_DISPLAY_NAME
```


包含与 PidTagNormalizedSubject 属性相同的值（第 2.803 节）。区域：联系人属性 标准名称：PidLidFax3OriginalDisplayName 替代名称：dispidFax3OriginalDisplayName

### FAX_3_ORIGINAL_ENTRY_ID {#FAX-3-ORIGINAL-ENTRY-ID}
```
public static final PidLidPropertyDescriptor FAX_3_ORIGINAL_ENTRY_ID
```


指定与此传真地址对应的一次性 EntryID。区域：联系人属性 标准名称：PidLidFax3OriginalEntryId 替代名称：dispidFax3OriginalEntryID

### FAX_NUMBER_OF_PAGES {#FAX-NUMBER-OF-PAGES}
```
public static final PidTagPropertyDescriptor FAX_NUMBER_OF_PAGES
```


包含 Fax 对象的页数。区域：统一消息 标准名称：PidTagFaxNumberOfPages 替代名称：InternalSchemaFaxNumberOfPages

### FILE_UNDER {#FILE-UNDER}
```
public static final PidLidPropertyDescriptor FILE_UNDER
```


指定在显示联系人列表时用于归档联系人的名称。区域：联系人属性 标准名称：PidLidFileUnder 替代名称：dispidFileUnder

### FILE_UNDER_ID {#FILE-UNDER-ID}
```
public static final PidLidPropertyDescriptor FILE_UNDER_ID
```


指定当其他联系人名称属性更改时，如何生成和重新计算 PidLidFileUnder 属性的值（第 2.132 节）。区域：联系人属性 标准名称：PidLidFileUnderId 替代名称：dispidFileUnderId

### FILE_UNDER_LIST {#FILE-UNDER-LIST}
```
public static final PidLidPropertyDescriptor FILE_UNDER_LIST
```


指定 PidLidFileUnderId 属性的可能取值列表（第 2.133 节）。区域：联系人属性 标准名称：PidLidFileUnderList 替代名称：dispidFileUnderList

### FILTERING_HOOKS {#FILTERING-HOOKS}
```
public static final PidTagPropertyDescriptor FILTERING_HOOKS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FILTERING\_HOOKS

### FINDER_ENTRYID {#FINDER-ENTRYID}
```
public static final PidTagPropertyDescriptor FINDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FINDER\_ENTRYID

### FLAG_COMPLETE_TIME {#FLAG-COMPLETE-TIME}
```
public static final PidTagPropertyDescriptor FLAG_COMPLETE_TIME
```


指定 Message 对象被标记为完成的 UTC 日期和时间。区域：杂项属性 标准名称：PidTagFlagCompleteTime 替代名称：PR\_FLAG\_COMPLETE\_TIME, ptagFlagCompleteTime,

### FLAG_REQUEST {#FLAG-REQUEST}
```
public static final PidLidPropertyDescriptor FLAG_REQUEST
```


包含用户可指定的与标记关联的文本。区域：标记 标准名称：PidLidFlagRequest 替代名称：dispidRequest

### FLAG_STATUS {#FLAG-STATUS}
```
public static final PidTagPropertyDescriptor FLAG_STATUS
```


指定 Message 对象的标记状态。区域：杂项属性 标准名称：PidTagFlagStatus 替代名称：PR\_FLAG\_STATUS, ptagFlagStatus

### FLAG_STRING {#FLAG-STRING}
```
public static final PidLidPropertyDescriptor FLAG_STRING
```


包含一个索引，用于标识预定义文本字符串集合中与标记关联的一个。区域：任务 标准名称：PidLidFlagString 替代名称：dispidFlagStringEnum

### FLAT_URL_NAME {#FLAT-URL-NAME}
```
public static final PidTagPropertyDescriptor FLAT_URL_NAME
```


包含跨消息存储的项的唯一标识符。区域：Exchange 管理 标准名称：PidTagFlatUrlName 替代名称：PR\_FLAT\_URL\_NAME, PR\_FLAT\_URL\_NAME\_A, PR\_FLAT\_URL\_NAME\_W,

### FOLDER_ASSOCIATED_CONTENTS {#FOLDER-ASSOCIATED-CONTENTS}
```
public static final PidTagPropertyDescriptor FOLDER_ASSOCIATED_CONTENTS
```


标识当前文件夹中的所有 FAI 消息。区域：MapiContainer 标准名称：PidTagFolderAssociatedContents 替代名称：PR\_FOLDER\_ASSOCIATED\_CONTENTS

### FOLDER_CHILD_COUNT {#FOLDER-CHILD-COUNT}
```
public static final PidTagPropertyDescriptor FOLDER_CHILD_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FOLDER\_CHILD\_COUNT

### FOLDER_DESIGN_FLAGS {#FOLDER-DESIGN-FLAGS}
```
public static final PidTagPropertyDescriptor FOLDER_DESIGN_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FOLDER\_DESIGN\_FLAGS

### FOLDER_FLAGS {#FOLDER-FLAGS}
```
public static final PidTagPropertyDescriptor FOLDER_FLAGS
```


包含用于指定文件夹类型或状态的计算值。区域：Exchange 管理 标准名称：PidTagFolderFlags 替代名称：PR\_FOLDER\_FLAGS

### FOLDER_ID {#FOLDER-ID}
```
public static final PidTagPropertyDescriptor FOLDER_ID
```


包含文件夹的文件夹 ID（FID）（[MS-OXCDATA] 第 2.2.1.1 节）。区域：ID 属性 标准名称：PidTagFolderId 替代名称：ptagFID

### FOLDER_PATHNAME {#FOLDER-PATHNAME}
```
public static final PidTagPropertyDescriptor FOLDER_PATHNAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FOLDER\_PATHNAME

### FOLDER_TYPE {#FOLDER-TYPE}
```
public static final PidTagPropertyDescriptor FOLDER_TYPE
```


指定文件夹的类型，包括根文件夹、通用文件夹和搜索文件夹。区域：MapiContainer 标准名称：PidTagFolderType 替代名称：PR\_FOLDER\_TYPE, ptagFolderType

### FOLLOWUP_ICON {#FOLLOWUP-ICON}
```
public static final PidTagPropertyDescriptor FOLLOWUP_ICON
```


指定 Message 对象的标记颜色。区域：RenMessageFolder 标准名称：PidTagFollowupIcon 替代名称：PR\_FOLLOWUP\_ICON, ptagFollowupIcon

### FOREIGN_ID {#FOREIGN-ID}
```
public static final PidTagPropertyDescriptor FOREIGN_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FOREIGN\_ID

### FOREIGN_REPORT_ID {#FOREIGN-REPORT-ID}
```
public static final PidTagPropertyDescriptor FOREIGN_REPORT_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FOREIGN\_REPORT\_ID

### FOREIGN_SUBJECT_ID {#FOREIGN-SUBJECT-ID}
```
public static final PidTagPropertyDescriptor FOREIGN_SUBJECT_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FOREIGN\_SUBJECT\_ID

### FORM_CATEGORY {#FORM-CATEGORY}
```
public static final PidTagPropertyDescriptor FORM_CATEGORY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_FORM\_CATEGORY

### FORM_CATEGORY_SUB {#FORM-CATEGORY-SUB}
```
public static final PidTagPropertyDescriptor FORM_CATEGORY_SUB
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_CATEGORY\\_SUB

### FORM_CLSID {#FORM-CLSID}
```
public static final PidTagPropertyDescriptor FORM_CLSID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_CLSID

### FORM_CONTACT_NAME {#FORM-CONTACT-NAME}
```
public static final PidTagPropertyDescriptor FORM_CONTACT_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_CONTACT\\_NAME

### FORM_DESIGNER_GUID {#FORM-DESIGNER-GUID}
```
public static final PidTagPropertyDescriptor FORM_DESIGNER_GUID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_DESIGNER\\_GUID

### FORM_DESIGNER_NAME {#FORM-DESIGNER-NAME}
```
public static final PidTagPropertyDescriptor FORM_DESIGNER_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_DESIGNER\\_NAME

### FORM_HIDDEN {#FORM-HIDDEN}
```
public static final PidTagPropertyDescriptor FORM_HIDDEN
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_HIDDEN

### FORM_HOST_MAP {#FORM-HOST-MAP}
```
public static final PidTagPropertyDescriptor FORM_HOST_MAP
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_HOST\\_MAP

### FORM_MESSAGE_BEHAVIOR {#FORM-MESSAGE-BEHAVIOR}
```
public static final PidTagPropertyDescriptor FORM_MESSAGE_BEHAVIOR
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_MESSAGE\\_BEHAVIOR

### FORM_VERSION {#FORM-VERSION}
```
public static final PidTagPropertyDescriptor FORM_VERSION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FORM\\_VERSION

### FORWARD_INSTANCE {#FORWARD-INSTANCE}
```
public static final PidLidPropertyDescriptor FORWARD_INSTANCE
```


指示 Meeting Request 对象是否表示组织者发送的循环邀请的例外。区域：Meetings 规范名称：PidLidForwardInstance 别名：dispidFwrdInstance

### FORWARD_NOTIFICATION_RECIPIENTS {#FORWARD-NOTIFICATION-RECIPIENTS}
```
public static final PidLidPropertyDescriptor FORWARD_NOTIFICATION_RECIPIENTS
```


包含一系列 RecipientRow 结构，如 [MS-OXCDATA] 第 2.8.3 节所述，指示会议转发的收件人。区域：Meetings 规范名称：PidLidForwardNotificationRecipients 别名：dispidForwardNotificationRecipients

### FREE_BUSY_COUNT_MONTHS {#FREE-BUSY-COUNT-MONTHS}
```
public static final PidTagPropertyDescriptor FREE_BUSY_COUNT_MONTHS
```


包含用于计算发布到公共文件夹的空闲/忙碌数据范围的起止日期的整数值。区域：MessageClassDefinedTransmittable 规范名称：PidTagFreeBusyCountMonths 别名：PR\\_FREEBUSY\\_COUNT\\_MONTHS

### FREE_BUSY_ENTRY_IDS {#FREE-BUSY-ENTRY-IDS}
```
public static final PidTagPropertyDescriptor FREE_BUSY_ENTRY_IDS
```


包含委派信息对象的 EntryIDs，即 “Freebusy Data” 的空闲/忙碌消息。区域：MapiContainer 规范名称：PidTagFreeBusyEntryIds 别名：PR\\_FREEBUSY\\_ENTRYIDS, ptagFreeBusyEntryIds

### FREE_BUSY_FOR_LOCAL_SITE_ENTRYID {#FREE-BUSY-FOR-LOCAL-SITE-ENTRYID}
```
public static final PidTagPropertyDescriptor FREE_BUSY_FOR_LOCAL_SITE_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称：别名：PR\\_FREE\\_BUSY\\_FOR\\_LOCAL\\_SITE\\_ENTRYID

### FREE_BUSY_LOCATION {#FREE-BUSY-LOCATION}
```
public static final PidLidPropertyDescriptor FREE_BUSY_LOCATION
```


指定客户端可从中检索联系人空闲/忙碌状态信息的 URL 路径。区域：Contact Properties 规范名称：PidLidFreeBusyLocation 别名：dispidFreeBusyLocation

### FREE_BUSY_MESSAGE_EMAIL_ADDRESS {#FREE-BUSY-MESSAGE-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor FREE_BUSY_MESSAGE_EMAIL_ADDRESS
```


指定此空闲/忙碌消息适用的用户或资源的电子邮件地址。区域：MessageClassDefinedTransmittable 规范名称：PidTagFreeBusyMessageEmailAddress 别名：PR\\_FREEBUSY\\_EMA

### FREE_BUSY_PUBLISH_END {#FREE-BUSY-PUBLISH-END}
```
public static final PidTagPropertyDescriptor FREE_BUSY_PUBLISH_END
```


指定发布范围的结束时间（UTC）。区域：Free/Busy Properties 规范名称：PidTagFreeBusyPublishEnd 别名：PR\\_FREEBUSY\\_PUBLISH\\_END

### FREE_BUSY_PUBLISH_START {#FREE-BUSY-PUBLISH-START}
```
public static final PidTagPropertyDescriptor FREE_BUSY_PUBLISH_START
```


指定发布范围的开始时间（UTC）。区域：Free/Busy Properties 规范名称：PidTagFreeBusyPublishStart 别名：PR\\_FREEBUSY\\_PUBLISH\\_START

### FREE_BUSY_RANGE_TIMESTAMP {#FREE-BUSY-RANGE-TIMESTAMP}
```
public static final PidTagPropertyDescriptor FREE_BUSY_RANGE_TIMESTAMP
```


指定数据发布的时间（UTC）。区域：Free/Busy Properties 规范名称：PidTagFreeBusyRangeTimestamp 别名：PR\\_FREEBUSY\\_RANGE\\_TIMESTAMP

### FROM {#FROM}
```
public static final PidNamePropertyDescriptor FROM
```


指定约会或会议组织者的 SMTP 电子邮件别名。区域：Email 规范名称：PidNameFrom 别名：urn:schemas:calendar:organizer

### FTP_SITE {#FTP-SITE}
```
public static final PidTagPropertyDescriptor FTP_SITE
```


包含邮件用户的文件传输协议 (FTP) 站点地址。区域：MapiMailUser 规范名称：PidTagFtpSite 别名：PR\\_FTP\\_SITE, PR\\_FTP\\_SITE\\_A, PR\\_FTP\\_SITE\\_W, urn:schemas:contacts:ftpsite

### F_EXCEPTIONAL_ATTENDEES {#F-EXCEPTIONAL-ATTENDEES}
```
public static final PidLidPropertyDescriptor F_EXCEPTIONAL_ATTENDEES
```


指示该对象是具有一个或多个例外的循环日历对象，其结构如 [MS-OXCDATA] 第 2.8.3 节所述。区域：Meetings 规范名称：PidLidFExceptionalAttendees 别名：dispidFExceptionalAttendees

### F_EXCEPTIONAL_BODY {#F-EXCEPTIONAL-BODY}
```
public static final PidLidPropertyDescriptor F_EXCEPTIONAL_BODY
```


指示例外嵌入消息对象的正文与循环日历对象不同。区域：Meetings 规范名称：PidLidFExceptionalBody 别名：dispidFExceptionalBody

### F_INVITED {#F-INVITED}
```
public static final PidLidPropertyDescriptor F_INVITED
```


指示是否已发送此 Meeting 对象所代表的会议邀请。区域：Meetings 规范名称：PidLidFInvited 别名：dispidFInvited

### F_OTHERS_APPOINTMENT {#F-OTHERS-APPOINTMENT}
```
public static final PidLidPropertyDescriptor F_OTHERS_APPOINTMENT
```


指示打开会议的日历文件夹是否为其他用户的日历。区域：Meetings 规范名称：PidLidFOthersAppointment 别名：dispidFOthersAppt, http://schemas.microsoft.com/mapi/fothersappt

### GATEWAY_NEEDS_TO_REFRESH {#GATEWAY-NEEDS-TO-REFRESH}
```
public static final PidTagPropertyDescriptor GATEWAY_NEEDS_TO_REFRESH
```


此属性已弃用，且不应使用。 Area: MessageClassDefinedTransmittable Canonical name: PidTagGatewayNeedsToRefresh Alternate names: PR\_GATEWAY\_NEEDS\_TO\_REFRESH

### GDATA_CONTACT_VERSION {#GDATA-CONTACT-VERSION}
```
public static final PidTagPropertyDescriptor GDATA_CONTACT_VERSION
```


包含 GData 联系人版本 (ETag)。 https://developers.google.com/contacts/v3/ https://developers.google.com/gdata/docs/2.0/reference?csw=1\#ResourceVersioning 此属性不通过传输协议发送。 Area: User-defined Aspose 指定的属性

### GDATA_PHOTO_VERSION {#GDATA-PHOTO-VERSION}
```
public static final PidTagPropertyDescriptor GDATA_PHOTO_VERSION
```


包含 GData 照片版本 (ETag)。 https://developers.google.com/contacts/v3/ https://developers.google.com/gdata/docs/2.0/reference?csw=1\#ResourceVersioning 此属性不通过传输协议发送。 Area: User-defined Aspose 指定的属性

### GENDER {#GENDER}
```
public static final PidTagPropertyDescriptor GENDER
```


包含表示邮件用户性别的值。 Area: MapiMailUser Canonical name: PidTagGender Alternate names: PR\_GENDER, urn:schemas:contacts:gender

### GENERATION {#GENERATION}
```
public static final PidTagPropertyDescriptor GENERATION
```


包含跟随邮件用户全名的世代缩写。 Area: MapiMailUser Canonical name: PidTagGeneration Alternate names: PR\_GENERATION, PR\_GENERATION\_A, PR\_GENERATION\_W,

### GIVEN_NAME {#GIVEN-NAME}
```
public static final PidTagPropertyDescriptor GIVEN_NAME
```


包含邮件用户的名。 Area: MapiMailUser Canonical name: PidTagGivenName Alternate names: PR\_GIVEN\_NAME, PR\_GIVEN\_NAME\_A, PR\_GIVEN\_NAME\_W,

### GLOBAL_OBJECT_ID {#GLOBAL-OBJECT-ID}
```
public static final PidLidPropertyDescriptor GLOBAL_OBJECT_ID
```


包含表示循环系列例外的对象的 ID。 Area: Meetings Canonical name: PidLidGlobalObjectId Alternate names: LID\_GLOBAL\_OBJID

### GOVERNMENT_ID_NUMBER {#GOVERNMENT-ID-NUMBER}
```
public static final PidTagPropertyDescriptor GOVERNMENT_ID_NUMBER
```


包含邮件用户的政府标识符。 Area: MapiMailUser Canonical name: PidTagGovernmentIdNumber Alternate names: PR\_GOVERNMENT\_ID\_NUMBER, PR\_GOVERNMENT\_ID\_NUMBER\_A,

### GW_ADMIN_OPERATIONS {#GW-ADMIN-OPERATIONS}
```
public static final PidTagPropertyDescriptor GW_ADMIN_OPERATIONS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_GW\_ADMIN\_OPERATIONS

### GW_MTSIN_ENTRYID {#GW-MTSIN-ENTRYID}
```
public static final PidTagPropertyDescriptor GW_MTSIN_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_GW\_MTSIN\_ENTRYID

### GW_MTSOUT_ENTRYID {#GW-MTSOUT-ENTRYID}
```
public static final PidTagPropertyDescriptor GW_MTSOUT_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_GW\_MTSOUT\_ENTRYID

### HAS_ATTACHMENTS {#HAS-ATTACHMENTS}
```
public static final PidTagPropertyDescriptor HAS_ATTACHMENTS
```


指示 Message 对象是否至少包含一个附件。 Area: Message Attachment Properties Property set Canonical name: PidTagHasAttachments Alternate names: PR\_HASATTACH, ptagHasAttach, urn:schemas:httpmail:hasattachment

### HAS_DEFERRED_ACTION_MESSAGES {#HAS-DEFERRED-ACTION-MESSAGES}
```
public static final PidTagPropertyDescriptor HAS_DEFERRED_ACTION_MESSAGES
```


指示 Message 对象是否具有关联的延迟操作消息。 Area: Rules Canonical name: PidTagHasDeferredActionMessages Alternate names: PR\_HAS\_DAMS, ptagHasDAMs

### HAS_MODERATOR_RULES {#HAS-MODERATOR-RULES}
```
public static final PidTagPropertyDescriptor HAS_MODERATOR_RULES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_HAS\_MODERATOR\_RULES

### HAS_NAMED_PROPERTIES {#HAS-NAMED-PROPERTIES}
```
public static final PidTagPropertyDescriptor HAS_NAMED_PROPERTIES
```


指示 Message 对象是否具有命名属性。 Area: ExchangeMessageReadOnly Canonical name: PidTagHasNamedProperties Alternate names: PR\_HAS\_NAMED\_PROPERTIES, ptagHasNamedProperties

### HAS_PICTURE {#HAS-PICTURE}
```
public static final PidLidPropertyDescriptor HAS_PICTURE
```


指定附件是否包含图片。 Area: Contact Properties Canonical name: PidLidHasPicture Alternate names: dispidHasPicture

### HAS_RULES {#HAS-RULES}
```
public static final PidTagPropertyDescriptor HAS_RULES
```


指示 Folder 对象是否具有规则。 Area: ExchangeFolder Canonical name: PidTagHasRules Alternate names: PR\_HAS\_RULES, ptagHasRules

### HEADER_FOLDER_ENTRYID {#HEADER-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor HEADER_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_HEADER\_FOLDER\_ENTRYID

### HEADING_PAIRS {#HEADING-PAIRS}
```
public static final PidNamePropertyDescriptor HEADING_PAIRS
```


指定文档中哪些标题组被缩进。 Area: Common Canonical name: PidNameHeadingPairs Alternate names: urn:schemas-microsoft-com:office:office\#HeadingPairs

### HIDDEN_COUNT {#HIDDEN-COUNT}
```
public static final PidNamePropertyDescriptor HIDDEN_COUNT
```


指定附加到 Document 对象的文件的隐藏值。 Area: Common Canonical name: PidNameHiddenCount Alternate names: urn:schemas-microsoft-com:office:office\#HiddenSlides

### HIERARCHY_CHANGE_NUMBER {#HIERARCHY-CHANGE-NUMBER}
```
public static final PidTagPropertyDescriptor HIERARCHY_CHANGE_NUMBER
```


包含一个数字，每次向此文件夹添加或删除子文件夹时单调递增。 Area: ExchangeFolder Canonical name: PidTagHierarchyChangeNumber Alternate names: PR\_HIERARCHY\_CHANGE\_NUM

### HIERARCHY_SERVER {#HIERARCHY-SERVER}
```
public static final PidTagPropertyDescriptor HIERARCHY_SERVER
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_HIERARCHY\_SERVER

### HIERARCHY_SYNCHRONIZER {#HIERARCHY-SYNCHRONIZER}
```
public static final PidTagPropertyDescriptor HIERARCHY_SYNCHRONIZER
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_HIERARCHY\_SYNCHRONIZER

### HIER_REV {#HIER-REV}
```
public static final PidTagPropertyDescriptor HIER_REV
```


指定以 UTC 为单位的时间，以触发缓存模式下的客户端同步文件夹层次结构。 Area: TransportEnvelope Canonical name: PidTagHierRev Alternate names: PR\_HIER\_REV, ptagHierRev

### HOBBIES {#HOBBIES}
```
public static final PidTagPropertyDescriptor HOBBIES
```


包含邮件用户爱好的名称。 Area: MapiMailUser Canonical name: PidTagHobbies Alternate names: PR\_HOBBIES, PR\_HOBBIES\_A, PR\_HOBBIES\_W, urn:schemas:contacts:hobbies

### HOME_2_TELEPHONE_NUMBER {#HOME-2-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor HOME_2_TELEPHONE_NUMBER
```


包含邮件用户家庭的第二个电话号码。 Area: MapiMailUser Canonical name: PidTagHome2TelephoneNumber Alternate names: PR\_HOME2\_TELEPHONE\_NUMBER, PR\_HOME2\_TELEPHONE\_NUMBER\_A,

### HOME_2_TELEPHONE_NUMBERS {#HOME-2-TELEPHONE-NUMBERS}
```
public static final PidTagPropertyDescriptor HOME_2_TELEPHONE_NUMBERS
```


包含邮件用户家庭的多个第二电话号码。 Area: MapiMailUser Canonical name: PidTagHome2TelephoneNumbers Alternate names: PR\_HOME2\_TELEPHONE\_NUMBER\_A\_MV

### HOME_ADDRESS {#HOME-ADDRESS}
```
public static final PidLidPropertyDescriptor HOME_ADDRESS
```


指定联系人的完整家庭地址。 Area: Contact Properties Canonical name: PidLidHomeAddress Alternate names: dispidHomeAddress

### HOME_ADDRESS_CITY {#HOME-ADDRESS-CITY}
```
public static final PidTagPropertyDescriptor HOME_ADDRESS_CITY
```


包含邮件用户家庭所在地区的名称，例如城镇或城市。 Area: MapiMailUser Canonical name: PidTagHomeAddressCity Alternate names: PR\_HOME\_ADDRESS\_CITY, PR\_HOME\_ADDRESS\_CITY\_A,

### HOME_ADDRESS_COUNTRY {#HOME-ADDRESS-COUNTRY}
```
public static final PidTagPropertyDescriptor HOME_ADDRESS_COUNTRY
```


包含邮件用户家庭所在国家/地区的名称。 Area: MapiMailUser Canonical name: PidTagHomeAddressCountry Alternate names: PR\_HOME\_ADDRESS\_COUNTRY, PR\_HOME\_ADDRESS\_COUNTRY\_A,

### HOME_ADDRESS_COUNTRY_CODE {#HOME-ADDRESS-COUNTRY-CODE}
```
public static final PidLidPropertyDescriptor HOME_ADDRESS_COUNTRY_CODE
```


指定联系人的家庭地址的国家代码部分。 Area: Contact Properties Canonical name: PidLidHomeAddressCountryCode Alternate names: dispidHomeAddressCountryCode

### HOME_ADDRESS_POSTAL_CODE {#HOME-ADDRESS-POSTAL-CODE}
```
public static final PidTagPropertyDescriptor HOME_ADDRESS_POSTAL_CODE
```


包含邮件用户家庭邮政地址的邮政编码。 Area: MapiMailUser Canonical name: PidTagHomeAddressPostalCode Alternate names: PR\_HOME\_ADDRESS\_POSTAL\_CODE, PR\_HOME\_ADDRESS\_POSTAL\_CODE\_A,

### HOME_ADDRESS_POST_OFFICE_BOX {#HOME-ADDRESS-POST-OFFICE-BOX}
```
public static final PidTagPropertyDescriptor HOME_ADDRESS_POST_OFFICE_BOX
```


包含邮件用户家庭邮局信箱的号码或标识。 Area: MapiMailUser Canonical name: PidTagHomeAddressPostOfficeBox Alternate names: PR\_HOME\_ADDRESS\_POST\_OFFICE\_BOX, PR\_HOME\_ADDRESS\_POST\_OFFICE\_BOX\_A, PR\_HOME\_ADDRESS\_POST\_OFFICE\_BOX\_W,

### HOME_ADDRESS_STATE_OR_PROVINCE {#HOME-ADDRESS-STATE-OR-PROVINCE}
```
public static final PidTagPropertyDescriptor HOME_ADDRESS_STATE_OR_PROVINCE
```


包含邮件用户家庭所在州或省的名称。 Area: MapiMailUser Canonical name: PidTagHomeAddressStateOrProvince Alternate names: PR\_HOME\_ADDRESS\_STATE\_OR\_PROVINCE, PR\_HOME\_ADDRESS\_STATE\_OR\_PROVINCE\_A, PR\_HOME\_ADDRESS\_STATE\_OR\_PROVINCE\_W,

### HOME_ADDRESS_STREET {#HOME-ADDRESS-STREET}
```
public static final PidTagPropertyDescriptor HOME_ADDRESS_STREET
```


包含邮件用户家庭的街道地址。 Area: MapiMailUser Canonical name: PidTagHomeAddressStreet Alternate names: PR\_HOME\_ADDRESS\_STREET, PR\_HOME\_ADDRESS\_STREET\_A,

### HOME_FAX_NUMBER {#HOME-FAX-NUMBER}
```
public static final PidTagPropertyDescriptor HOME_FAX_NUMBER
```


包含邮件用户家庭传真机的电话号码。 Area: MapiMailUser Canonical name: PidTagHomeFaxNumber Alternate names: PR\_HOME\_FAX\_NUMBER, PR\_HOME\_FAX\_NUMBER\_A,

### HOME_TELEPHONE_NUMBER {#HOME-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor HOME_TELEPHONE_NUMBER
```


包含邮件用户家庭的主要电话号码。 Area: MapiMailUser Canonical name: PidTagHomeTelephoneNumber Alternate names: PR\_HOME\_TELEPHONE\_NUMBER, PR\_HOME\_TELEPHONE\_NUMBER\_A,

### HTML {#HTML}
```
public static final PidLidPropertyDescriptor HTML
```


指定联系人的商务网页 URL。 Area: Contact Properties Canonical name: PidLidHtml Alternate names: dispidHTML

### HTTPMAIL_CALENDAR {#HTTPMAIL-CALENDAR}
```
public static final PidNamePropertyDescriptor HTTPMAIL_CALENDAR
```


指定特定用户的日历文件夹的 URL。 Area: Common Canonical name: PidNameHttpmailCalendar Alternate names: urn:schemas:httpmail:calendar

### HTTPMAIL_HTML_DESCRIPTION {#HTTPMAIL-HTML-DESCRIPTION}
```
public static final PidNamePropertyDescriptor HTTPMAIL_HTML_DESCRIPTION
```


指定消息的 HTML 内容。 Area: Common Canonical name: PidNameHttpmailHtmlDescription Alternate names: urn:schemas:httpmail:htmldescription

### HTTPMAIL_SEND_MESSAGE {#HTTPMAIL-SEND-MESSAGE}
```
public static final PidNamePropertyDescriptor HTTPMAIL_SEND_MESSAGE
```


指定用于提交外发电子邮件的电子邮件提交 URI。 Area: Common Canonical name: PidNameHttpmailSendMessage Alternate names: urn:schemas:httpmail:sendmsg

### ICON {#ICON}
```
public static final PidTagPropertyDescriptor ICON
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_ICON

### ICON_INDEX {#ICON-INDEX}
```
public static final PidTagPropertyDescriptor ICON_INDEX
```


指定在用户界面显示一组 Message 对象时使用的图标。 Area: General Message Properties Canonical name: PidTagIconIndex Alternate names: PR\_ICON\_INDEX, ptagIconIndex

### IDENTITY_DISPLAY {#IDENTITY-DISPLAY}
```
public static final PidTagPropertyDescriptor IDENTITY_DISPLAY
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_IDENTITY\_DISPLAY

### IDENTITY_ENTRYID {#IDENTITY-ENTRYID}
```
public static final PidTagPropertyDescriptor IDENTITY_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_IDENTITY\_ENTRYID

### IDENTITY_SEARCH_KEY {#IDENTITY-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor IDENTITY_SEARCH_KEY
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_IDENTITY\_SEARCH\_KEY

### IMAP_INTERNAL_DATE {#IMAP-INTERNAL-DATE}
```
public static final PidTagPropertyDescriptor IMAP_INTERNAL_DATE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_IMAP\_INTERNAL\_DATE

### IMPLICIT_CONVERSION_PROHIBITED {#IMPLICIT-CONVERSION-PROHIBITED}
```
public static final PidTagPropertyDescriptor IMPLICIT_CONVERSION_PROHIBITED
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_IMPLICIT\_CONVERSION\_PROHIBITED

### IMPORTANCE {#IMPORTANCE}
```
public static final PidTagPropertyDescriptor IMPORTANCE
```


指示最终用户对 Message 对象分配的重要性级别。 Area: General Message Properties Canonical name: PidTagImportance Alternate names: PR\_IMPORTANCE, ptagImportance, urn:schemas:httpmail:importance,

### INBOUND_I_CAL_STREAM {#INBOUND-I-CAL-STREAM}
```
public static final PidLidPropertyDescriptor INBOUND_I_CAL_STREAM
```


包含原始 MIME 消息的 iCalendar MIME 部分的内容。 Area: Calendar Canonical name: PidLidInboundICalStream Alternate names: InboundICalStream, dispidInboundICalStream

### INBOUND_NEWSFEED_DN {#INBOUND-NEWSFEED-DN}
```
public static final PidTagPropertyDescriptor INBOUND_NEWSFEED_DN
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INBOUND_NEWSFEED_DN

### INCOMPLETE_COPY {#INCOMPLETE-COPY}
```
public static final PidTagPropertyDescriptor INCOMPLETE_COPY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INCOMPLETE_COPY

### INFO_PATH_FORM_NAME {#INFO-PATH-FORM-NAME}
```
public static final PidLidPropertyDescriptor INFO_PATH_FORM_NAME
```


包含与此消息关联的表单名称。区域：Common 规范名称：PidLidInfoPathFormName 备用名称：

### INITIALS {#INITIALS}
```
public static final PidTagPropertyDescriptor INITIALS
```


包含邮件用户全名各部分的首字母。区域：Address Properties 规范名称：PidTagInitials 备用名称：PR_INITIALS, PR_INITIALS_A, PR_INITIALS_W, urn:schemas:contacts:initials

### INITIAL_DETAILS_PANE {#INITIAL-DETAILS-PANE}
```
public static final PidTagPropertyDescriptor INITIAL_DETAILS_PANE
```


指示显示模板的哪一页首先显示。区域：MAPI Display Tables 规范名称：PidTagInitialDetailsPane 备用名称：PR_INITIAL_DETAILS_PANE

### INSTANCE_KEY {#INSTANCE-KEY}
```
public static final PidTagPropertyDescriptor INSTANCE_KEY
```


包含 NSPI 服务器上的对象。区域：Table Properties 规范名称：PidTagInstanceKey 备用名称：PR_INSTANCE_KEY, ptagInstanceKey

### INSTANCE_NUM {#INSTANCE-NUM}
```
public static final PidTagPropertyDescriptor INSTANCE_NUM
```


包含表中行的单个实例的标识符。区域：ProviderDefinedNonTransmittable 规范名称：PidTagInstanceNum 备用名称：ptagInstanceNum

### INSTANT_MESSAGING_ADDRESS {#INSTANT-MESSAGING-ADDRESS}
```
public static final PidLidPropertyDescriptor INSTANT_MESSAGING_ADDRESS
```


指定联系人的即时通讯地址。区域：Contact Properties 规范名称：PidLidInstantMessagingAddress 备用名称：dispidInstMsg

### INST_ID {#INST-ID}
```
public static final PidTagPropertyDescriptor INST_ID
```


包含表中行的所有实例的标识符。区域：ProviderDefinedNonTransmittable 规范名称：PidTagInstID 备用名称：ptagInstID

### INTENDED_BUSY_STATUS {#INTENDED-BUSY-STATUS}
```
public static final PidLidPropertyDescriptor INTENDED_BUSY_STATUS
```


包含在会议对象上发送的 PidLidBusyStatus 属性（第 2.47 节）的值。区域：Meetings 规范名称：PidLidIntendedBusyStatus 备用名称：dispidIntendedBusyStatus

### INTERNET_ACCOUNT_NAME {#INTERNET-ACCOUNT-NAME}
```
public static final PidLidPropertyDescriptor INTERNET_ACCOUNT_NAME
```


指定用户可见的电子邮件账户名称，通过该账户发送电子邮件。区域：General Message Properties 规范名称：PidLidInternetAccountName 备用名称：dispidInetAcctName

### INTERNET_ACCOUNT_STAMP {#INTERNET-ACCOUNT-STAMP}
```
public static final PidLidPropertyDescriptor INTERNET_ACCOUNT_STAMP
```


指定用于发送电子邮件的电子邮件账户 ID。区域：General Message Properties 规范名称：PidLidInternetAccountStamp 备用名称：dispidInetAcctStamp

### INTERNET_APPROVED {#INTERNET-APPROVED}
```
public static final PidTagPropertyDescriptor INTERNET_APPROVED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_APPROVED

### INTERNET_ARTICLE_NUMBER {#INTERNET-ARTICLE-NUMBER}
```
public static final PidTagPropertyDescriptor INTERNET_ARTICLE_NUMBER
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_ARTICLE_NUMBER

### INTERNET_CHARSET {#INTERNET-CHARSET}
```
public static final PidTagPropertyDescriptor INTERNET_CHARSET
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_CHARSET

### INTERNET_CODEPAGE {#INTERNET-CODEPAGE}
```
public static final PidTagPropertyDescriptor INTERNET_CODEPAGE
```


指示用于 PidTagBody 属性（第 2.609 节）或 PidTagBodyHtml 属性（第 2.612 节）的代码页。区域：Miscellaneous Properties 规范名称：PidTagInternetCodepage 备用名称：PR_INTERNET_CPID, ptagInternetCpid

### INTERNET_CONTROL {#INTERNET-CONTROL}
```
public static final PidTagPropertyDescriptor INTERNET_CONTROL
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_CONTROL

### INTERNET_DISTRIBUTION {#INTERNET-DISTRIBUTION}
```
public static final PidTagPropertyDescriptor INTERNET_DISTRIBUTION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_DISTRIBUTION

### INTERNET_FOLLOWUP_TO {#INTERNET-FOLLOWUP-TO}
```
public static final PidTagPropertyDescriptor INTERNET_FOLLOWUP_TO
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_FOLLOWUP_TO

### INTERNET_LINES {#INTERNET-LINES}
```
public static final PidTagPropertyDescriptor INTERNET_LINES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_LINES

### INTERNET_MAIL_OVERRIDE_FORMAT {#INTERNET-MAIL-OVERRIDE-FORMAT}
```
public static final PidTagPropertyDescriptor INTERNET_MAIL_OVERRIDE_FORMAT
```


指示附件的编码方式和 HTML 包含方式。区域：MIME Properties 规范名称：PidTagInternetMailOverrideFormat 备用名称：PR_INETMAIL_OVERRIDE_FORMAT, ptagInetMailOverrideFormat

### INTERNET_MESSAGE_ID {#INTERNET-MESSAGE-ID}
```
public static final PidTagPropertyDescriptor INTERNET_MESSAGE_ID
```


对应于 message-id 字段。区域：MIME Properties 规范名称：PidTagInternetMessageId 备用名称：PR_INTERNET_MESSAGE_ID, PR_INTERNET_MESSAGE_ID_A, PR_INTERNET_MESSAGE_ID_W

### INTERNET_NEWSGROUPS {#INTERNET-NEWSGROUPS}
```
public static final PidTagPropertyDescriptor INTERNET_NEWSGROUPS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_NEWGROUPS

### INTERNET_NEWSGROUP_NAME {#INTERNET-NEWSGROUP-NAME}
```
public static final PidTagPropertyDescriptor INTERNET_NEWSGROUP_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_NEWGROUP_NAME

### INTERNET_NNTP_PATH {#INTERNET-NNTP-PATH}
```
public static final PidTagPropertyDescriptor INTERNET_NNTP_PATH
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR_INTERNET_NNTP_PATH

### INTERNET_ORGANIZATION {#INTERNET-ORGANIZATION}
```
public static final PidTagPropertyDescriptor INTERNET_ORGANIZATION
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_INTERNET\_ORGANIZATION

### INTERNET_PRECEDENCE {#INTERNET-PRECEDENCE}
```
public static final PidTagPropertyDescriptor INTERNET_PRECEDENCE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_INTERNET\_PRECEDENCE

### INTERNET_REFERENCES {#INTERNET-REFERENCES}
```
public static final PidTagPropertyDescriptor INTERNET_REFERENCES
```


包含一系列消息 ID，用于指定此回复相关的消息。区域： MIME 属性 规范名称： PidTagInternetReferences 备用名称： PR\_INTERNET\_REFERENCES, PR\_INTERNET\_REFERENCES\_A, PR\_INTERNET\_REFERENCES\_W

### INTERNET_SUBJECT {#INTERNET-SUBJECT}
```
public static final PidNamePropertyDescriptor INTERNET_SUBJECT
```


指定消息的主题。区域： 电子邮件 规范名称： PidNameInternetSubject 备用名称： urn:schemas:mailheader:subject

### IN_CONFLICT {#IN-CONFLICT}
```
public static final PidTagPropertyDescriptor IN_CONFLICT
```


指定附件是否表示备用副本。区域： 冲突注释 规范名称： PidTagInConflict 备用名称： PR\_IN\_CONFLICT, ptagInConflict

### IN_REPLY_TO_ID {#IN-REPLY-TO-ID}
```
public static final PidTagPropertyDescriptor IN_REPLY_TO_ID
```


包含原始消息的 PidTagInternetMessageId 属性的值（第 2.739 节）。区域： 常规消息属性 规范名称： PidTagInReplyToId 备用名称： PR\_IN\_REPLY\_TO\_ID, PR\_IN\_REPLY\_TO\_ID\_A, PR\_IN\_REPLY\_TO\_ID\_W

### IN_TRANSIT {#IN-TRANSIT}
```
public static final PidTagPropertyDescriptor IN_TRANSIT
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IN\_TRANSIT

### IPM_APPOINTMENT_ENTRY_ID {#IPM-APPOINTMENT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor IPM_APPOINTMENT_ENTRY_ID
```


包含日历文件夹的 EntryID。区域： 文件夹属性 规范名称： PidTagIpmAppointmentEntryId 备用名称： PR\_IPM\_APPOINTMENT\_ENTRYID

### IPM_CONTACT_ENTRY_ID {#IPM-CONTACT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor IPM_CONTACT_ENTRY_ID
```


包含联系人文件夹的 EntryID。区域： 文件夹属性 规范名称： PidTagIpmContactEntryId 备用名称： PR\_IPM\_CONTACT\_ENTRYID

### IPM_DAF_ENTRYID {#IPM-DAF-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_DAF_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_DAF\_ENTRYID

### IPM_DRAFTS_ENTRY_ID {#IPM-DRAFTS-ENTRY-ID}
```
public static final PidTagPropertyDescriptor IPM_DRAFTS_ENTRY_ID
```


包含草稿文件夹的 EntryID。区域： 文件夹属性 规范名称： PidTagIpmDraftsEntryId 备用名称： PR\_IPM\_DRAFTS\_ENTRYID

### IPM_FAVORITES_ENTRYID {#IPM-FAVORITES-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_FAVORITES_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_FAVORITES\_ENTRYID

### IPM_ID {#IPM-ID}
```
public static final PidTagPropertyDescriptor IPM_ID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_ID

### IPM_JOURNAL_ENTRY_ID {#IPM-JOURNAL-ENTRY-ID}
```
public static final PidTagPropertyDescriptor IPM_JOURNAL_ENTRY_ID
```


包含日志文件夹的 EntryID。区域： 文件夹属性 规范名称： PidTagIpmJournalEntryId 备用名称： PR\_IPM\_JOURNAL\_ENTRYID

### IPM_NOTE_ENTRY_ID {#IPM-NOTE-ENTRY-ID}
```
public static final PidTagPropertyDescriptor IPM_NOTE_ENTRY_ID
```


包含笔记文件夹的 EntryID。区域： 文件夹属性 规范名称： PidTagIpmNoteEntryId 备用名称： PR\_IPM\_NOTE\_ENTRYID

### IPM_OUTBOX_ENTRYID {#IPM-OUTBOX-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_OUTBOX_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_OUTBOX\_ENTRYID

### IPM_OUTBOX_SEARCH_KEY {#IPM-OUTBOX-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor IPM_OUTBOX_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_OUTBOX\_SEARCH\_KEY

### IPM_PUBLIC_FOLDERS_ENTRYID {#IPM-PUBLIC-FOLDERS-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_PUBLIC_FOLDERS_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_PUBLIC\_FOLDERS\_ENTRYID

### IPM_RETURN_REQUESTED {#IPM-RETURN-REQUESTED}
```
public static final PidTagPropertyDescriptor IPM_RETURN_REQUESTED
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_RETURN\_REQUESTED

### IPM_SENTMAIL_ENTRYID {#IPM-SENTMAIL-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_SENTMAIL_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_SENTMAIL\_ENTRYID

### IPM_SENTMAIL_SEARCH_KEY {#IPM-SENTMAIL-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor IPM_SENTMAIL_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_SENTMAIL\_SEARCH\_KEY

### IPM_SUBTREE_ENTRYID {#IPM-SUBTREE-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_SUBTREE_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_SUBTREE\_ENTRYID

### IPM_SUBTREE_SEARCH_KEY {#IPM-SUBTREE-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor IPM_SUBTREE_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_SUBTREE\_SEARCH\_KEY

### IPM_TASK_ENTRY_ID {#IPM-TASK-ENTRY-ID}
```
public static final PidTagPropertyDescriptor IPM_TASK_ENTRY_ID
```


包含任务文件夹的 EntryID。区域： 文件夹属性 规范名称： PidTagIpmTaskEntryId 备用名称： PR\_IPM\_TASK\_ENTRYID

### IPM_WASTEBASKET_ENTRYID {#IPM-WASTEBASKET-ENTRYID}
```
public static final PidTagPropertyDescriptor IPM_WASTEBASKET_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_WASTEBASKET\_ENTRYID

### IPM_WASTEBASKET_SEARCH_KEY {#IPM-WASTEBASKET-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor IPM_WASTEBASKET_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IPM\_WASTEBASKET\_SEARCH\_KEY

### ISDN_NUMBER {#ISDN-NUMBER}
```
public static final PidTagPropertyDescriptor ISDN_NUMBER
```


包含邮件用户的综合业务数字网 (ISDN) 电话号码。区域： 地址属性 规范名称： PidTagIsdnNumber 备用名称： PR\_ISDN\_NUMBER, PR\_ISDN\_NUMBER\_A, PR\_ISDN\_NUMBER\_W,

### IS_CONTACT_LINKED {#IS-CONTACT-LINKED}
```
public static final PidLidPropertyDescriptor IS_CONTACT_LINKED
```


指定联系人是否链接到其他联系人。区域： 联系人属性 规范名称： PidLidIsContactLinked 备用名称： dispidIsContactLinked

### IS_EXCEPTION {#IS-EXCEPTION}
```
public static final PidLidPropertyDescriptor IS_EXCEPTION
```


指示对象是否表示异常（包括孤立实例）。区域： 会议 规范名称： PidLidIsException 备用名称： LID\_IS\_EXCEPTION

### IS_NEWSGROUP {#IS-NEWSGROUP}
```
public static final PidTagPropertyDescriptor IS_NEWSGROUP
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IS\_NEWSGROUP

### IS_NEWSGROUP_ANCHOR {#IS-NEWSGROUP-ANCHOR}
```
public static final PidTagPropertyDescriptor IS_NEWSGROUP_ANCHOR
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_IS\_NEWSGROUP\_ANCHOR

### IS_RECURRING {#IS-RECURRING}
```
public static final PidLidPropertyDescriptor IS_RECURRING
```


指定对象是否与循环系列关联。区域： 会议 规范名称： PidLidIsRecurring 备用名称： LID\_IS\_RECURRING

### IS_SILENT {#IS-SILENT}
```
public static final PidLidPropertyDescriptor IS_SILENT
```


指示用户是否未在会议响应对象的正文中包含任何文本。区域： 会议 规范名称： PidLidIsSilent 备用名称： LID\_IS\_SILENT

### I_CALENDAR_DAY_OF_WEEK_MASK {#I-CALENDAR-DAY-OF-WEEK-MASK}
```
public static final PidLidPropertyDescriptor I_CALENDAR_DAY_OF_WEEK_MASK
```


标识约会或会议的星期几。区域： 日历 规范名称： PidLidICalendarDayOfWeekMask 备用名称： http://schemas.microsoft.com/mapi/dayofweekmask

### I_CALENDAR_END_TIME {#I-CALENDAR-END-TIME}
```
public static final PidTagPropertyDescriptor I_CALENDAR_END_TIME
```


包含约会或会议结束的日期和时间（UTC）。区域： 日历 规范名称： PidTagICalendarEndTime 备用名称： urn:schemas:calendar:dtend

### I_CALENDAR_RECURRENCE_DATE {#I-CALENDAR-RECURRENCE-DATE}
```
public static final PidNamePropertyDescriptor I_CALENDAR_RECURRENCE_DATE
```


标识循环约会的实例数组。区域： 通用 规范名称： PidNameICalendarRecurrenceDate 备用名称： urn:schemas:calendar:rdate

### I_CALENDAR_RECURRENCE_RULE {#I-CALENDAR-RECURRENCE-RULE}
```
public static final PidNamePropertyDescriptor I_CALENDAR_RECURRENCE_RULE
```


指定定义循环约会的模式规则。区域： 通用 规范名称： PidNameICalendarRecurrenceRule 备用名称： urn:schemas:calendar:rrule

### I_CALENDAR_REMINDER_NEXT_TIME {#I-CALENDAR-REMINDER-NEXT-TIME}
```
public static final PidTagPropertyDescriptor I_CALENDAR_REMINDER_NEXT_TIME
```


包含下一个提醒激活的日期和时间（UTC）。区域： 日历 规范名称： PidTagICalendarReminderNextTime 备用名称： urn:schemas:calendar:remindernexttime

### I_CALENDAR_START_TIME {#I-CALENDAR-START-TIME}
```
public static final PidTagPropertyDescriptor I_CALENDAR_START_TIME
```


包含约会或会议开始的日期和时间（UTC）。区域： 日历 属性集 规范名称： PidTagICalendarStartTime 备用名称： urn:schemas:calendar:dtstart

### JUNK_ADD_RECIPIENTS_TO_SAFE_SENDERS_LIST {#JUNK-ADD-RECIPIENTS-TO-SAFE-SENDERS-LIST}
```
public static final PidTagPropertyDescriptor JUNK_ADD_RECIPIENTS_TO_SAFE_SENDERS_LIST
```


指示是否将电子邮件收件人添加到安全发件人列表。区域： 垃圾邮件 规范名称： PidTagJunkAddRecipientsToSafeSendersList 备用名称： PR\_JUNK\_ADD\_RECIPS\_TO\_SSL

### JUNK_INCLUDE_CONTACTS {#JUNK-INCLUDE-CONTACTS}
```
public static final PidTagPropertyDescriptor JUNK_INCLUDE_CONTACTS
```


指示联系人文件夹中的联系人电子邮件地址在垃圾邮件过滤器中是否以特殊方式处理。区域： 垃圾邮件 规范名称： PidTagJunkIncludeContacts 备用名称： PR\_JUNK\_INCLUDE\_CONTACTS

### JUNK_PERMANENTLY_DELETE {#JUNK-PERMANENTLY-DELETE}
```
public static final PidTagPropertyDescriptor JUNK_PERMANENTLY_DELETE
```


指示被标识为垃圾邮件的消息是否可以永久删除。区域： 垃圾邮件 规范名称： PidTagJunkPermanentlyDelete 备用名称： PR\_JUNK\_PERMANENTLY\_DELETE

### JUNK_PHISHING_ENABLE_LINKS {#JUNK-PHISHING-ENABLE-LINKS}
```
public static final PidTagPropertyDescriptor JUNK_PHISHING_ENABLE_LINKS
```


指示是否忽略消息上的网络钓鱼标记。区域： 垃圾邮件 规范名称： PidTagJunkPhishingEnableLinks 备用名称： PR\_JUNK\_PHISHING\_ENABLE\_LINKS

### JUNK_THRESHOLD {#JUNK-THRESHOLD}
```
public static final PidTagPropertyDescriptor JUNK_THRESHOLD
```


指示传入电子邮件被发送到垃圾邮件文件夹的强度。区域： 垃圾邮件 规范名称： PidTagJunkThreshold 备用名称： PR\_JUNK\_THRESHOLD

### KEYWORD {#KEYWORD}
```
public static final PidTagPropertyDescriptor KEYWORD
```


包含用于向邮件用户的系统管理员标识该邮件用户的关键字。区域： 地址属性 规范名称： PidTagKeyword 备用名称： PR\_KEYWORD, PR\_KEYWORD\_A, PR\_KEYWORD\_W

### KEYWORDS {#KEYWORDS}
```
public static final PidNamePropertyDescriptor KEYWORDS
```


包含消息对象的关键字或类别。区域： 常规消息属性 规范名称： PidNameKeywords 备用名称： urn:schemas-microsoft-com:office:office\#Keywords,

### LANGUAGE {#LANGUAGE}
```
public static final PidTagPropertyDescriptor LANGUAGE
```


包含指示消息用户撰写消息所使用语言的值。区域： 地址属性 规范名称： PidTagLanguage 备用名称： PR\_LANGUAGE, PR\_LANGUAGE\_A, PR\_LANGUAGE\_W,

### LANGUAGES {#LANGUAGES}
```
public static final PidTagPropertyDescriptor LANGUAGES
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_LANGUAGES

### LAST_ACCESS_TIME {#LAST-ACCESS-TIME}
```
public static final PidTagPropertyDescriptor LAST_ACCESS_TIME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_LAST\_ACCESS\_TIME

### LAST_AUTHOR {#LAST-AUTHOR}
```
public static final PidNamePropertyDescriptor LAST_AUTHOR
```


指定附加到文档对象的文件的最新作者。区域： 通用 规范名称： PidNameLastAuthor 备用名称： urn:schemas-microsoft-com:office:office\#LastAuthor

### LAST_FULL_BACKUP {#LAST-FULL-BACKUP}
```
public static final PidTagPropertyDescriptor LAST_FULL_BACKUP
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_LAST\_FULL\_BACKUP

### LAST_LOGOFF_TIME {#LAST-LOGOFF-TIME}
```
public static final PidTagPropertyDescriptor LAST_LOGOFF_TIME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_LAST\_LOGOFF\_TIME

### LAST_LOGON_TIME {#LAST-LOGON-TIME}
```
public static final PidTagPropertyDescriptor LAST_LOGON_TIME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_LAST\_LOGON\_TIME

### LAST_MODIFICATION_TIME {#LAST-MODIFICATION-TIME}
```
public static final PidTagPropertyDescriptor LAST_MODIFICATION_TIME
```


包含对象最近一次修改的时间（UTC）。区域：Message Time Properties 规范名称： PidTagLastModificationTime 备用名称： PR\_LAST\_MODIFICATION\_TIME, ptagLastModificationTime,

### LAST_MODIFIER_ENTRY_ID {#LAST-MODIFIER-ENTRY-ID}
```
public static final PidTagPropertyDescriptor LAST_MODIFIER_ENTRY_ID
```


指定最后修改消息内容的用户的地址簿 EntryID。区域：History Properties 规范名称： PidTagLastModifierEntryId 备用名称： PR\_LAST\_MODIFIER\_ENTRYID, ptagLastModifierEntryId

### LAST_MODIFIER_NAME {#LAST-MODIFIER-NAME}
```
public static final PidTagPropertyDescriptor LAST_MODIFIER_NAME
```


包含最后更改 Message 对象的邮件用户的名称。区域：History Properties 规范名称： PidTagLastModifierName 备用名称： PR\_LAST\_MODIFIER\_NAME, PR\_LAST\_MODIFIER\_NAME\_A, ptagLastModifierName, PR\_LAST\_MODIFIER\_NAME\_W

### LAST_PRINTED {#LAST-PRINTED}
```
public static final PidNamePropertyDescriptor LAST_PRINTED
```


指定文件最近一次打印的时间（UTC）。区域：Common 规范名称： PidNameLastPrinted 备用名称： urn:schemas-microsoft-com:office:office\#LastPrinted

### LAST_SAVE_DATE_TIME {#LAST-SAVE-DATE-TIME}
```
public static final PidNamePropertyDescriptor LAST_SAVE_DATE_TIME
```


指定文件最近一次保存的时间（UTC）。区域：Common 规范名称： PidNameLastSaveDateTime 备用名称： urn:schemas-microsoft-com:office:office\#LastSaved

### LAST_VERB_EXECUTED {#LAST-VERB-EXECUTED}
```
public static final PidTagPropertyDescriptor LAST_VERB_EXECUTED
```


指定与其相关的消息项执行的最后一个动词。区域：History Properties 规范名称： PidTagLastVerbExecuted 备用名称： PR\_LAST\_VERB\_EXECUTED, ptagLastVerbExecuted

### LAST_VERB_EXECUTION_TIME {#LAST-VERB-EXECUTION-TIME}
```
public static final PidTagPropertyDescriptor LAST_VERB_EXECUTION_TIME
```


包含在 PidTagLastVerbExecuted 属性（第 2.758 节）中表示的操作发生的日期和时间（UTC）。区域：History Properties 规范名称： PidTagLastVerbExecutionTime 备用名称： PR\_LAST\_VERB\_EXECUTION\_TIME, ptagLastVerbExecutionTime

### LATEST_DELIVERY_TIME {#LATEST-DELIVERY-TIME}
```
public static final PidTagPropertyDescriptor LATEST_DELIVERY_TIME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_LATEST\_DELIVERY\_TIME

### LINE_COUNT {#LINE-COUNT}
```
public static final PidNamePropertyDescriptor LINE_COUNT
```


指定附加到 Document 对象的文件中的行数。区域：Common 规范名称： PidNameLineCount 备用名称： urn:schemas-microsoft-com:office:office\#Lines

### LINKED_TASK_ITEMS {#LINKED-TASK-ITEMS}
```
public static final PidLidPropertyDescriptor LINKED_TASK_ITEMS
```


指示用户是否未在 Meeting Response 对象的正文中包含任何文本。区域：Tasks 规范名称： PidLidLinkedTaskItems 备用名称： dispidLinkedTaskItems

### LINKS_DIRTY {#LINKS-DIRTY}
```
public static final PidNamePropertyDescriptor LINKS_DIRTY
```


指示文档中的链接是否为最新。区域：Common 规范名称： PidNameLinksDirty 备用名称： urn:schemas-microsoft-com:office:office\#LinksUpToDate

### LIST_HELP {#LIST-HELP}
```
public static final PidTagPropertyDescriptor LIST_HELP
```


包含一个 URI，提供发送电子邮件的邮件列表的详细帮助信息。区域：Miscellaneous Properties 规范名称： PidTagListHelp 备用名称： PR\_LIST\_HELP, PR\_LIST\_HELP\_A, PR\_LIST\_HELP\_W

### LIST_SUBSCRIBE {#LIST-SUBSCRIBE}
```
public static final PidTagPropertyDescriptor LIST_SUBSCRIBE
```


包含用于将收件人订阅到与消息关联的邮件列表的 URI。区域：Miscellaneous Properties 规范名称： PidTagListSubscribe 备用名称： PR\_LIST\_SUBSCRIBE, PR\_LIST\_SUBSCRIBE\_A, PR\_LIST\_SUBSCRIBE\_W

### LIST_UNSUBSCRIBE {#LIST-UNSUBSCRIBE}
```
public static final PidTagPropertyDescriptor LIST_UNSUBSCRIBE
```


包含用于将收件人从与消息关联的邮件列表取消订阅的 URI。区域：Miscellaneous Properties 规范名称： PidTagListUnsubscribe 备用名称： PR\_LIST\_UNSUBSCRIBE, PR\_LIST\_UNSUBSCRIBE\_A, PR\_LIST\_UNSUBSCRIBE\_W

### LOCALE_ID {#LOCALE-ID}
```
public static final PidTagPropertyDescriptor LOCALE_ID
```


包含登录对象的 LocaleID。区域：Miscellaneous Properties 规范名称： PidTagLocaleId 备用名称： PR\_LOCALE\_ID, ptagLocaleId

### LOCALITY {#LOCALITY}
```
public static final PidTagPropertyDescriptor LOCALITY
```


包含邮件用户所在地区的名称，例如镇或城市。区域：Address Properties 规范名称： PidTagLocality 备用名称： PR\_LOCALITY, PR\_LOCALITY\_A, PR\_LOCALITY\_W, PR\_BUSINESS\_ADDRESS\_LOCALITY, PR\_BUSINESS\_ADDRESS\_LOCALITY\_A,

### LOCAL_COMMIT_TIME {#LOCAL-COMMIT-TIME}
```
public static final PidTagPropertyDescriptor LOCAL_COMMIT_TIME
```


指定 Message 对象或 Folder 对象最近一次更改的时间（UTC）。区域：Server 规范名称： PidTagLocalCommitTime 备用名称： PR\_LOCAL\_COMMIT\_TIME, ptagLocalCommitTime

### LOCAL_COMMIT_TIME_MAX {#LOCAL-COMMIT-TIME-MAX}
```
public static final PidTagPropertyDescriptor LOCAL_COMMIT_TIME_MAX
```


包含文件夹容器内最近一次消息更改的时间，不包括子文件夹中更改的消息。区域：Server 规范名称： PidTagLocalCommitTimeMax 备用名称： PR\_LOCAL\_COMMIT\_TIME\_MAX, ptagLocalCommitTimeMax

### LOCATION {#LOCATION}
```
public static final PidLidPropertyDescriptor LOCATION
```


指定事件的位置。区域：Calendar 规范名称： PidLidLocation 备用名称： dispidLocation

### LOCATION_URL {#LOCATION-URL}
```
public static final PidNamePropertyDescriptor LOCATION_URL
```


区域：日历 标准名称：PidNameLocationUrl 替代名称：urn:schemas:calendar:locationurl, LocationUrl

### LOG_DOCUMENT_POSTED {#LOG-DOCUMENT-POSTED}
```
public static final PidLidPropertyDescriptor LOG_DOCUMENT_POSTED
```


指示在日志记录期间文档是通过电子邮件发送还是发布到服务器文件夹。区域：Journal 规范名称： PidLidLogDocumentPosted 备用名称： dispidLogDocPosted

### LOG_DOCUMENT_PRINTED {#LOG-DOCUMENT-PRINTED}
```
public static final PidLidPropertyDescriptor LOG_DOCUMENT_PRINTED
```


指示在日志记录期间文档是否已打印。区域：Journal 规范名称： PidLidLogDocumentPrinted 备用名称： dispidLogDocPrinted

### LOG_DOCUMENT_ROUTED {#LOG-DOCUMENT-ROUTED}
```
public static final PidLidPropertyDescriptor LOG_DOCUMENT_ROUTED
```


指示在日志记录期间文档是否已发送给路由收件人。区域：Journal 规范名称： PidLidLogDocumentRouted 备用名称： dispidLogDocRouted

### LOG_DOCUMENT_SAVED {#LOG-DOCUMENT-SAVED}
```
public static final PidLidPropertyDescriptor LOG_DOCUMENT_SAVED
```


指示文档在日志记录期间是否已保存。区域：Journal 标准名称：PidLidLogDocumentSaved 替代名称：dispidLogDocSaved

### LOG_DURATION {#LOG-DURATION}
```
public static final PidLidPropertyDescriptor LOG_DURATION
```


包含活动的持续时间（以分钟为单位）。区域：Journal 标准名称：PidLidLogDuration 替代名称：dispidLogDuration

### LOG_END {#LOG-END}
```
public static final PidLidPropertyDescriptor LOG_END
```


包含活动结束的时间（UTC）。区域：Journal 标准名称：PidLidLogEnd 替代名称：dispidLogEnd

### LOG_FLAGS {#LOG-FLAGS}
```
public static final PidLidPropertyDescriptor LOG_FLAGS
```


包含关于 Journal 对象的元数据。区域：Journal 标准名称：PidLidLogFlags 替代名称：dispidLogFlags

### LOG_START {#LOG-START}
```
public static final PidLidPropertyDescriptor LOG_START
```


包含活动开始的时间（UTC）。区域：Journal 标准名称：PidLidLogStart 替代名称：dispidLogStart

### LOG_TYPE {#LOG-TYPE}
```
public static final PidLidPropertyDescriptor LOG_TYPE
```


简要描述正在记录的日志活动。区域：Journal 标准名称：PidLidLogType 替代名称：dispidLogType

### LOG_TYPE_DESC {#LOG-TYPE-DESC}
```
public static final PidLidPropertyDescriptor LOG_TYPE_DESC
```


包含对正在记录的日志活动的扩展描述。区域：Journal 标准名称：PidLidLogTypeDesc 替代名称：dispidLogTypeDesc

### LONGTERM_ENTRYID_FROM_TABLE {#LONGTERM-ENTRYID-FROM-TABLE}
```
public static final PidTagPropertyDescriptor LONGTERM_ENTRYID_FROM_TABLE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_LONGTERM\_ENTRYID\_FROM\_TABLE

### MAILBOX_OWNER_ENTRY_ID {#MAILBOX-OWNER-ENTRY-ID}
```
public static final PidTagPropertyDescriptor MAILBOX_OWNER_ENTRY_ID
```


包含邮箱所有者在全局地址列表 (GAL) 中的 EntryID。区域：Message Store Properties 标准名称：PidTagMailboxOwnerEntryId 替代名称：PR\_MAILBOX\_OWNER\_ENTRYID, ptagMailboxOwnerEntryId

### MAILBOX_OWNER_NAME {#MAILBOX-OWNER-NAME}
```
public static final PidTagPropertyDescriptor MAILBOX_OWNER_NAME
```


包含邮箱所有者的显示名称。区域：Message Store Properties 标准名称：PidTagMailboxOwnerName 替代名称：PR\_MAILBOX\_OWNER\_NAME, PR\_MAILBOX\_OWNER\_NAME\_A, ptagMailboxOwnerName, PR\_MAILBOX\_OWNER\_NAME\_W

### MAIL_PERMISSION {#MAIL-PERMISSION}
```
public static final PidTagPropertyDescriptor MAIL_PERMISSION
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_MAIL\_PERMISSION

### MANAGER {#MANAGER}
```
public static final PidNamePropertyDescriptor MANAGER
```


指定附加到 Document 对象的文件的管理者。区域：Common 标准名称：PidNameManager 替代名称：urn:schemas-microsoft-com:office:office\#Manager

### MANAGER_NAME {#MANAGER-NAME}
```
public static final PidTagPropertyDescriptor MANAGER_NAME
```


包含邮件用户的管理者名称。区域：Address Properties 标准名称：PidTagManagerName 替代名称：PR\_MANAGER\_NAME, PR\_MANAGER\_NAME\_A, PR\_MANAGER\_NAME\_W,

### MAPPING_SIGNATURE {#MAPPING-SIGNATURE}
```
public static final PidTagPropertyDescriptor MAPPING_SIGNATURE
```


一个 16 字节的常量，存在于所有地址簿对象中，但在离线地址簿对象中不存在。区域：Miscellaneous Properties 标准名称：PidTagMappingSignature 替代名称：PR\_MAPPING\_SIGNATURE, ptagMappingSignature

### MAXIMUM_SUBMIT_MESSAGE_SIZE {#MAXIMUM-SUBMIT-MESSAGE-SIZE}
```
public static final PidTagPropertyDescriptor MAXIMUM_SUBMIT_MESSAGE_SIZE
```


允许用户提交给其他用户传输的消息的最大大小（以千字节为单位）。区域：Message Store Properties 标准名称：PidTagMaximumSubmitMessageSize 替代名称：PR\_MAX\_SUBMIT\_MESSAGE\_SIZE

### MDB_PROVIDER {#MDB-PROVIDER}
```
public static final PidTagPropertyDescriptor MDB_PROVIDER
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_MDB\_PROVIDER

### MEETING_TYPE {#MEETING-TYPE}
```
public static final PidLidPropertyDescriptor MEETING_TYPE
```


指示会议请求对象或会议更新对象的类型。区域：Meetings 标准名称：PidLidMeetingType 替代名称：dispidMeetingType

### MEETING_WORKSPACE_URL {#MEETING-WORKSPACE-URL}
```
public static final PidLidPropertyDescriptor MEETING_WORKSPACE_URL
```


指定与日历对象关联的会议工作区的 URL。区域：Meetings 标准名称：PidLidMeetingWorkspaceUrl 替代名称：dispidMWSURL

### MEMBER_ID {#MEMBER-ID}
```
public static final PidTagPropertyDescriptor MEMBER_ID
```


包含消息服务器为每个用户生成的唯一标识符。区域：Access Control Properties 标准名称：PidTagMemberId 替代名称：PR\_MEMBER\_ID, ptagMemberId

### MEMBER_NAME {#MEMBER-NAME}
```
public static final PidTagPropertyDescriptor MEMBER_NAME
```


包含用户可读的用户名。区域：Access Control Properties 标准名称：PidTagMemberName 替代名称：PR\_MEMBER\_NAME, PR\_MEMBER\_NAME\_A, ptagMemberName, PR\_MEMBER\_NAME\_W

### MEMBER_RIGHTS {#MEMBER-RIGHTS}
```
public static final PidTagPropertyDescriptor MEMBER_RIGHTS
```


包含指定用户的权限。区域：Access Control Properties 标准名称：PidTagMemberRights 替代名称：PR\_MEMBER\_RIGHTS, ptagMemberRights

### MESSAGE_ATTACHMENTS {#MESSAGE-ATTACHMENTS}
```
public static final PidTagPropertyDescriptor MESSAGE_ATTACHMENTS
```


标识当前消息的所有附件。区域：Message Attachment Properties 标准名称：PidTagMessageAttachments 替代名称：PR\_MESSAGE\_ATTACHMENTS, ptagMessageAttachments

### MESSAGE_CC_ME {#MESSAGE-CC-ME}
```
public static final PidTagPropertyDescriptor MESSAGE_CC_ME
```


区域：通用消息属性 规范名称：PidTagMessageCcMe 替代名称：PR\\_MESSAGE\\_CC\\_ME, ptagMessageCcMe

### MESSAGE_CLASS {#MESSAGE-CLASS}
```
public static final PidTagPropertyDescriptor MESSAGE_CLASS
```


表示 Message 对象的特定类型。区域：Common Property set 标准名称：PidTagMessageClass 替代名称：PR\_MESSAGE\_CLASS, PR\_MESSAGE\_CLASS\_A, ptagMessageClass, PR\_MESSAGE\_CLASS\_W,

### MESSAGE_CODEPAGE {#MESSAGE-CODEPAGE}
```
public static final PidTagPropertyDescriptor MESSAGE_CODEPAGE
```


指定用于对该 Message 对象上的非 Unicode 字符串属性进行编码的代码页。区域：Common 标准名称：PidTagMessageCodepage 替代名称：PR\_MESSAGE\_CODEPAGE

### MESSAGE_DELIVERY_ID {#MESSAGE-DELIVERY-ID}
```
public static final PidTagPropertyDescriptor MESSAGE_DELIVERY_ID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_MESSAGE\_DELIVERY\_ID

### MESSAGE_DELIVERY_TIME {#MESSAGE-DELIVERY-TIME}
```
public static final PidTagPropertyDescriptor MESSAGE_DELIVERY_TIME
```


指定服务器收到消息的时间（UTC）。区域：Message Time Properties 规范名称：PidTagMessageDeliveryTime 别名：PR\_MESSAGE\_DELIVERY\_TIME, urn:schemas:httpmail:datereceived

### MESSAGE_DOWNLOAD_TIME {#MESSAGE-DOWNLOAD-TIME}
```
public static final PidTagPropertyDescriptor MESSAGE_DOWNLOAD_TIME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_MESSAGE\_DOWNLOAD\_TIME

### MESSAGE_EDITOR_FORMAT {#MESSAGE-EDITOR-FORMAT}
```
public static final PidTagPropertyDescriptor MESSAGE_EDITOR_FORMAT
```


指定电子邮件编辑器可用于编辑消息正文的格式。区域：Miscellaneous Properties 规范名称：PidTagMessageEditorFormat 别名：PR\_MSG\_EDITOR\_FORMAT, ptagMsgEditorFormat

### MESSAGE_FLAGS {#MESSAGE-FLAGS}
```
public static final PidTagPropertyDescriptor MESSAGE_FLAGS
```


指定 Message 对象的状态。区域：General Message Properties 规范名称：PidTagMessageFlags 别名：PR\_MESSAGE\_FLAGS, ptagMessageFlags

### MESSAGE_HANDLING_SYSTEM_COMMON_NAME {#MESSAGE-HANDLING-SYSTEM-COMMON-NAME}
```
public static final PidTagPropertyDescriptor MESSAGE_HANDLING_SYSTEM_COMMON_NAME
```


包含用于消息标头的消息用户的通用名称。区域：Address Properties 规范名称：PidTagMessageHandlingSystemCommonName 别名：PR\_MHS\_COMMON\_NAME, PR\_MHS\_COMMON\_NAME\_A,

### MESSAGE_LOCALE_ID {#MESSAGE-LOCALE-ID}
```
public static final PidTagPropertyDescriptor MESSAGE_LOCALE_ID
```


包含创建此消息的最终用户的 Windows 区域设置标识符 (Locale ID)。区域：Miscellaneous Properties 规范名称：PidTagMessageLocaleId 别名：PR\_MESSAGE\_LOCALE\_ID

### MESSAGE_PROCESSED {#MESSAGE-PROCESSED}
```
public static final PidTagPropertyDescriptor MESSAGE_PROCESSED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_MESSAGE\_PROCESSED

### MESSAGE_RECIPIENTS {#MESSAGE-RECIPIENTS}
```
public static final PidTagPropertyDescriptor MESSAGE_RECIPIENTS
```


标识当前消息的所有收件人。区域：Address Properties 规范名称：PidTagMessageRecipients 别名：PR\_MESSAGE\_RECIPIENTS, ptagMessageRecipients

### MESSAGE_RECIPIENT_ME {#MESSAGE-RECIPIENT-ME}
```
public static final PidTagPropertyDescriptor MESSAGE_RECIPIENT_ME
```


指示接收邮箱的所有者是此电子邮件的主要收件人或抄送 (Cc) 收件人。区域：General Message Properties 规范名称：PidTagMessageRecipientMe 别名：PR\_MESSAGE\_RECIP\_ME, ptagMessageRecipMe

### MESSAGE_SECURITY_LABEL {#MESSAGE-SECURITY-LABEL}
```
public static final PidTagPropertyDescriptor MESSAGE_SECURITY_LABEL
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_MESSAGE\_SECURITY\_LABEL

### MESSAGE_SITE_NAME {#MESSAGE-SITE-NAME}
```
public static final PidTagPropertyDescriptor MESSAGE_SITE_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： �别名：PR\_MESSAGE\_SITE\_NAME

### MESSAGE_SIZE {#MESSAGE-SIZE}
```
public static final PidTagPropertyDescriptor MESSAGE_SIZE
```


包含服务器上 Message 对象占用的大小（字节）。区域：General Message Properties 规范名称：PidTagMessageSize 别名：PR\_MESSAGE\_SIZE, ptagMessageSize

### MESSAGE_SIZE_EXTENDED {#MESSAGE-SIZE-EXTENDED}
```
public static final PidTagPropertyDescriptor MESSAGE_SIZE_EXTENDED
```


指定 PidTagMessageSize 属性的 64 位版本（第 2.787 节）。区域：General Message Properties 规范名称：PidTagMessageSizeExtended 别名：PR\_MESSAGE\_SIZE\_EXTENDED, ptagMessageSizeExtended

### MESSAGE_STATUS {#MESSAGE-STATUS}
```
public static final PidTagPropertyDescriptor MESSAGE_STATUS
```


指定内容表中消息的状态。区域：General Message Properties 规范名称：PidTagMessageStatus 别名：PR\_MSG\_STATUS, ptagMsgStatus

### MESSAGE_SUBMISSION_ID {#MESSAGE-SUBMISSION-ID}
```
public static final PidTagPropertyDescriptor MESSAGE_SUBMISSION_ID
```


包含由消息传输代理分配的消息标识符。区域：Email 规范名称：PidTagMessageSubmissionId 别名：PR\_MESSAGE\_SUBMISSION\_ID, ptagMessageSubmissionId

### MESSAGE_TOKEN {#MESSAGE-TOKEN}
```
public static final PidTagPropertyDescriptor MESSAGE_TOKEN
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_MESSAGE\_TOKEN

### MESSAGE_TO_ME {#MESSAGE-TO-ME}
```
public static final PidTagPropertyDescriptor MESSAGE_TO_ME
```


指示接收邮箱的所有者是此电子邮件的主要收件人之一。区域：General Message Properties 规范名称：PidTagMessageToMe 别名：PR\_MESSAGE\_TO\_ME, ptagMessageToMe

### MID {#MID}
```
public static final PidTagPropertyDescriptor MID
```


包含当前正在同步的消息的 MID 值。区域：ID Properties 规范名称：PidTagMid 别名：ptagMID, http://schemas.microsoft.com/exchange/mid

### MIDDLE_NAME {#MIDDLE-NAME}
```
public static final PidTagPropertyDescriptor MIDDLE_NAME
```


指定联系人的中间名。区域：Address Properties 规范名称：PidTagMiddleName 别名：PR\_MIDDLE\_NAME, PR\_MIDDLE\_NAME\_A, PR\_MIDDLE\_NAME\_W,

### MILEAGE {#MILEAGE}
```
public static final PidLidPropertyDescriptor MILEAGE
```


包含与项目关联的里程信息。区域：General Message Properties 规范名称：PidLidMileage 别名：dispidMileage

### MIME_SKELETON {#MIME-SKELETON}
```
public static final PidTagPropertyDescriptor MIME_SKELETON
```


包含顶层 MIME 消息标头、所有 MIME 消息正文部分标头以及附件。区域：MIME properties 规范名称：PidTagMimeSkeleton 别名：ptagMimeSkeleton

### MINI_ICON {#MINI-ICON}
```
public static final PidTagPropertyDescriptor MINI_ICON
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_MINI\_ICON

### MOBILE_TELEPHONE_NUMBER {#MOBILE-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor MOBILE_TELEPHONE_NUMBER
```


包含邮件用户的手机号码。区域：Address Properties 规范名称：PidTagMobileTelephoneNumber 别名：PR\_MOBILE\_TELEPHONE\_NUMBER, PR\_MOBILE\_TELEPHONE\_NUMBER\_A,

### MODIFY_VERSION {#MODIFY-VERSION}
```
public static final PidTagPropertyDescriptor MODIFY_VERSION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 别名：PR\_MODIFY\_VERSION

### MONTH_INTERVAL {#MONTH-INTERVAL}
```
public static final PidLidPropertyDescriptor MONTH_INTERVAL
```


指示约会或会议的月间隔。区域：Meetings 规范名称：PidLidMonthInterval 别名：LID\_MONTH\_INTERVAL

### MONTH_OF_YEAR {#MONTH-OF-YEAR}
```
public static final PidLidPropertyDescriptor MONTH_OF_YEAR
```


指示约会或会议发生的月份。 区域：日历 规范名称：PidLidMonthOfYear 别名：

### MONTH_OF_YEAR_MASK {#MONTH-OF-YEAR-MASK}
```
public static final PidLidPropertyDescriptor MONTH_OF_YEAR_MASK
```


指示约会或会议发生的计算月份。 区域：会议 规范名称：PidLidMonthOfYearMask 别名：LID\_MOY\_MASK

### MOVE_TO_FOLDER_ENTRYID {#MOVE-TO-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor MOVE_TO_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_MOVE\_TO\_FOLDER\_ENTRYID

### MOVE_TO_STORE_ENTRYID {#MOVE-TO-STORE-ENTRYID}
```
public static final PidTagPropertyDescriptor MOVE_TO_STORE_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_MOVE\_TO\_STORE\_ENTRYID

### MSG_BODY_ID {#MSG-BODY-ID}
```
public static final PidTagPropertyDescriptor MSG_BODY_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_MSG\_BODY\_ID

### MTS_SUBJECT_ID {#MTS-SUBJECT-ID}
```
public static final PidTagPropertyDescriptor MTS_SUBJECT_ID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_MTS\_SUBJECT\_ID

### MULTIMEDIA_CLIP_COUNT {#MULTIMEDIA-CLIP-COUNT}
```
public static final PidNamePropertyDescriptor MULTIMEDIA_CLIP_COUNT
```


指定附加到 Document 对象的文件中的多媒体剪辑数量。 区域：通用 规范名称：PidNameMultimediaClipCount 别名：urn:schemas-microsoft-com:office:office\#MultimediaClips

### NATIVE_BODY {#NATIVE-BODY}
```
public static final PidTagPropertyDescriptor NATIVE_BODY
```


指示用于存储邮件正文的最佳可用格式。 区域：BestBody 规范名称：PidTagNativeBody 别名：PR\_NATIVE\_BODY\_INFO, ptagNativeBodyInfo

### NET_SHOW_URL {#NET-SHOW-URL}
```
public static final PidLidPropertyDescriptor NET_SHOW_URL
```


指定用户加入会议时要启动的 URL。 区域：会议系统 规范名称：PidLidNetShowUrl 别名：dispidNetShowURL

### NEWSFEED_INFO {#NEWSFEED-INFO}
```
public static final PidTagPropertyDescriptor NEWSFEED_INFO
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NEWSFEED\_INFO

### NEWSGROUP_COMPONENT {#NEWSGROUP-COMPONENT}
```
public static final PidTagPropertyDescriptor NEWSGROUP_COMPONENT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NEWSGROUP\_COMPONENT

### NEWSGROUP_NAME {#NEWSGROUP-NAME}
```
public static final PidTagPropertyDescriptor NEWSGROUP_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NEWSGROUP\_NAME

### NEWSGROUP_ROOT_FOLDER_ENTRYID {#NEWSGROUP-ROOT-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor NEWSGROUP_ROOT_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NEWSGROUP\_ROOT\_FOLDER\_ENTRYID

### NEW_SUBS_GET_AUTO_ADD {#NEW-SUBS-GET-AUTO-ADD}
```
public static final PidTagPropertyDescriptor NEW_SUBS_GET_AUTO_ADD
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NEW\_SUBS\_GET\_AUTO\_ADD

### NEXT_SEND_ACCT {#NEXT-SEND-ACCT}
```
public static final PidTagPropertyDescriptor NEXT_SEND_ACCT
```


指定客户端当前尝试用于发送电子邮件的服务器。 区域：Outlook 应用程序 规范名称：PidTagNextSendAcct 别名：PR\_NEXT\_SEND\_ACCT

### NICKNAME {#NICKNAME}
```
public static final PidTagPropertyDescriptor NICKNAME
```


包含邮件用户的昵称。 区域：地址属性 规范名称：PidTagNickname 别名：PR\_NICKNAME, PR\_NICKNAME\_A, PR\_NICKNAME\_W,

### NNTP_ARTICLE_FOLDER_ENTRYID {#NNTP-ARTICLE-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor NNTP_ARTICLE_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NNTP\_ARTICLE\_FOLDER\_ENTRYID

### NNTP_CONTROL_FOLDER_ENTRYID {#NNTP-CONTROL-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor NNTP_CONTROL_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NNTP\_CONTROL\_FOLDER\_ENTRYID

### NNTP_XREF {#NNTP-XREF}
```
public static final PidTagPropertyDescriptor NNTP_XREF
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NNTP\_XREF

### NON_DELIVERY_REPORT_DIAG_CODE {#NON-DELIVERY-REPORT-DIAG-CODE}
```
public static final PidTagPropertyDescriptor NON_DELIVERY_REPORT_DIAG_CODE
```


包含投递状态通知的诊断代码，依据 [RFC3464]。 区域：电子邮件 规范名称：PidTagNonDeliveryReportDiagCode 别名：PR\_NDR\_DIAG\_CODE, ptagNonDeliveryDiagCode

### NON_DELIVERY_REPORT_REASON_CODE {#NON-DELIVERY-REPORT-REASON-CODE}
```
public static final PidTagPropertyDescriptor NON_DELIVERY_REPORT_REASON_CODE
```


包含指示投递失败原因的整数值。 区域：电子邮件 规范名称：PidTagNonDeliveryReportReasonCode 别名：PR\_NDR\_REASON\_CODE, ptagNDRReasonCode

### NON_DELIVERY_REPORT_STATUS_CODE {#NON-DELIVERY-REPORT-STATUS-CODE}
```
public static final PidTagPropertyDescriptor NON_DELIVERY_REPORT_STATUS_CODE
```


包含投递状态通知中 Status 字段的值，依据 [RFC3464]。 区域：电子邮件 规范名称：PidTagNonDeliveryReportStatusCode �别名：PR\_NDR\_STATUS\_CODE, ptagNDRStatusCode

### NON_IPM_SUBTREE_ENTRYID {#NON-IPM-SUBTREE-ENTRYID}
```
public static final PidTagPropertyDescriptor NON_IPM_SUBTREE_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NON\_IPM\_SUBTREE\_ENTRYID

### NON_RECEIPT_NOTIFICATION_REQUESTED {#NON-RECEIPT-NOTIFICATION-REQUESTED}
```
public static final PidTagPropertyDescriptor NON_RECEIPT_NOTIFICATION_REQUESTED
```


指定客户端是否发送未读回执。 区域：电子邮件 规范名称：PidTagNonReceiptNotificationRequested 别名：PR\_NON\_RECEIPT\_NOTIFICATION\_REQUESTED

### NON_RECEIPT_REASON {#NON-RECEIPT-REASON}
```
public static final PidTagPropertyDescriptor NON_RECEIPT_REASON
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_NON\_RECEIPT\_REASON

### NON_SENDABLE_BCC {#NON-SENDABLE-BCC}
```
public static final PidLidPropertyDescriptor NON_SENDABLE_BCC
```


包含所有不可发送且也是资源的与会者列表。区域：会议 标准名称：PidLidNonSendableBcc 替代名称：dispidNonSendableBCC

### NON_SENDABLE_CC {#NON-SENDABLE-CC}
```
public static final PidLidPropertyDescriptor NON_SENDABLE_CC
```


包含所有不可发送且也是可选与会者的列表。区域：会议 标准名称：PidLidNonSendableCc 替代名称：dispidNonSendableCC

### NON_SENDABLE_TO {#NON-SENDABLE-TO}
```
public static final PidLidPropertyDescriptor NON_SENDABLE_TO
```


包含所有不可发送且也是必需与会者的列表。区域：会议 标准名称：PidLidNonSendableTo 替代名称：dispidNonSendableTo

### NON_SEND_BCC_TRACK_STATUS {#NON-SEND-BCC-TRACK-STATUS}
```
public static final PidLidPropertyDescriptor NON_SEND_BCC_TRACK_STATUS
```


包含来自响应表的值。区域：通用邮件属性 标准名称：PidLidNonSendBccTrackStatus 替代名称：dispidNonSendBccTrackStatus

### NON_SEND_CC_TRACK_STATUS {#NON-SEND-CC-TRACK-STATUS}
```
public static final PidLidPropertyDescriptor NON_SEND_CC_TRACK_STATUS
```


包含来自响应表的值。区域：通用邮件属性 标准名称：PidLidNonSendCcTrackStatus 替代名称：dispidNonSendCcTrackStatus

### NON_SEND_TO_TRACK_STATUS {#NON-SEND-TO-TRACK-STATUS}
```
public static final PidLidPropertyDescriptor NON_SEND_TO_TRACK_STATUS
```


包含来自响应表的值。区域：通用邮件属性 标准名称：PidLidNonSendToTrackStatus 替代名称：dispidNonSendToTrackStatus

### NORMALIZED_SUBJECT {#NORMALIZED-SUBJECT}
```
public static final PidTagPropertyDescriptor NORMALIZED_SUBJECT
```


包含邮件的规范化主题。区域：电子邮件 标准名称：PidTagNormalizedSubject 替代名称：PR\_NORMALIZED\_SUBJECT, PR\_NORMALIZED\_SUBJECT\_A,

### NORMAL_MESSAGE_SIZE {#NORMAL-MESSAGE-SIZE}
```
public static final PidTagPropertyDescriptor NORMAL_MESSAGE_SIZE
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_NORMAL\_MESSAGE\_SIZE

### NORMAL_MESSAGE_SIZE_EXTENDED {#NORMAL-MESSAGE-SIZE-EXTENDED}
```
public static final PidTagPropertyDescriptor NORMAL_MESSAGE_SIZE_EXTENDED
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_NORMAL\_MESSAGE\_SIZE\_EXTENDED

### NORMAL_MSG_W_ATTACH_COUNT {#NORMAL-MSG-W-ATTACH-COUNT}
```
public static final PidTagPropertyDescriptor NORMAL_MSG_W_ATTACH_COUNT
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_NORMAL\_MSG\_W\_ATTACH\_COUNT

### NOTE_COLOR {#NOTE-COLOR}
```
public static final PidLidPropertyDescriptor NOTE_COLOR
```


指定 Note 对象的建议背景颜色。区域：便签 标准名称：PidLidNoteColor 替代名称：dispidNoteColor

### NOTE_COUNT {#NOTE-COUNT}
```
public static final PidNamePropertyDescriptor NOTE_COUNT
```


指定附加到 Document 对象的文件中的便签数量。区域：通用 标准名称：PidNameNoteCount 替代名称：urn:schemas-microsoft-com:office:office\#Notes

### NOTE_HEIGHT {#NOTE-HEIGHT}
```
public static final PidLidPropertyDescriptor NOTE_HEIGHT
```


指定可见邮件窗口的高度（像素）。区域：便签 标准名称：PidLidNoteHeight 替代名称：dispidNoteHeight

### NOTE_WIDTH {#NOTE-WIDTH}
```
public static final PidLidPropertyDescriptor NOTE_WIDTH
```


指定可见邮件窗口的宽度（像素）。区域：便签 标准名称：PidLidNoteWidth 替代名称：dispidNoteWidth

### NOTE_X {#NOTE-X}
```
public static final PidLidPropertyDescriptor NOTE_X
```


指定用户界面在屏幕左边缘显示 Note 对象的距离（像素）。区域：便签 标准名称：PidLidNoteX 替代名称：dispidNoteX

### NOTE_Y {#NOTE-Y}
```
public static final PidLidPropertyDescriptor NOTE_Y
```


指定用户界面在屏幕上边缘显示 Note 对象的距离（像素）。区域：便签 标准名称：PidLidNoteY 替代名称：dispidNoteY

### NO_END_DATE_FLAG {#NO-END-DATE-FLAG}
```
public static final PidLidPropertyDescriptor NO_END_DATE_FLAG
```


指示重复模式是否具有结束日期。区域：日历 标准名称：PidLidNoEndDateFlag 替代名称：http://schemas.microsoft.com/mapi/fnoenddate

### NT_USER_NAME {#NT-USER-NAME}
```
public static final PidTagPropertyDescriptor NT_USER_NAME
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_NT\_USER\_NAME

### OBJECT_TYPE {#OBJECT-TYPE}
```
public static final PidTagPropertyDescriptor OBJECT_TYPE
```


指示 Server 对象的类型。区域：通用 标准名称：PidTagObjectType 替代名称：PR\_OBJECT\_TYPE, ptagObjectType

### OBJECT_URI {#OBJECT-URI}
```
public static final PidTagPropertyDescriptor OBJECT_URI
```


包含 Exchange 任务 URI。此属性不通过传输协议传输。区域：用户定义的 Aspose 指定属性 替代名称：ObjectUri

### OBSOLETED_IPMS {#OBSOLETED-IPMS}
```
public static final PidTagPropertyDescriptor OBSOLETED_IPMS
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_OBSOLETED\_IPMS

### OCCURRENCES {#OCCURRENCES}
```
public static final PidLidPropertyDescriptor OCCURRENCES
```


指示重复约会或会议的出现次数。区域：日历 标准名称：PidLidOccurrences 替代名称：

### OFFICE_LOCATION {#OFFICE-LOCATION}
```
public static final PidTagPropertyDescriptor OFFICE_LOCATION
```


包含邮件用户的办公地点。区域：地址属性 标准名称：PidTagOfficeLocation 替代名称：PR\_OFFICE\_LOCATION, PR\_OFFICE\_LOCATION\_A, PR\_OFFICE\_LOCATION\_W,

### OFFLINE_ADDRBOOK_ENTRYID {#OFFLINE-ADDRBOOK-ENTRYID}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRBOOK_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性由 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_OFFLINE\_ADDRBOOK\_ENTRYID

### OFFLINE_ADDRESS_BOOK_CONTAINER_GUID {#OFFLINE-ADDRESS-BOOK-CONTAINER-GUID}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRESS_BOOK_CONTAINER_GUID
```


表示地址列表容器对象的字符串格式 GUID。区域：离线地址簿属性 标准名称：PidTagOfflineAddressBookContainerGuid 替代名称：PR\_OAB\_CONTAINER\_GUID, PR\_OAB\_CONTAINER\_GUID\_W

### OFFLINE_ADDRESS_BOOK_DISTINGUISHED_NAME {#OFFLINE-ADDRESS-BOOK-DISTINGUISHED-NAME}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRESS_BOOK_DISTINGUISHED_NAME
```


包含 OAB 消息中地址列表的 DN。区域: Offline Address Book Properties 规范名称: PidTagOfflineAddressBookDistinguishedName 别名: PR\_OAB\_DN, PR\_OAB\_DN\_W

### OFFLINE_ADDRESS_BOOK_MESSAGE_CLASS {#OFFLINE-ADDRESS-BOOK-MESSAGE-CLASS}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRESS_BOOK_MESSAGE_CLASS
```


包含完整 OAB 消息的消息类。区域: Offline Address Book Properties 规范名称: PidTagOfflineAddressBookMessageClass 别名: PR\_OAB\_MESSAGE\_CLASS

### OFFLINE_ADDRESS_BOOK_NAME {#OFFLINE-ADDRESS-BOOK-NAME}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRESS_BOOK_NAME
```


包含地址列表的显示名称。区域: Offline Address Book Properties 规范名称: PidTagOfflineAddressBookName 别名: PR\_OAB\_NAME, PR\_OAB\_NAME\_W

### OFFLINE_ADDRESS_BOOK_SEQUENCE {#OFFLINE-ADDRESS-BOOK-SEQUENCE}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRESS_BOOK_SEQUENCE
```


包含 OAB 的序列号。区域: Offline Address Book Properties 规范名称: PidTagOfflineAddressBookSequence 别名: PR\_OAB\_SEQUENCE

### OFFLINE_ADDRESS_BOOK_TRUNCATED_PROPERTIES {#OFFLINE-ADDRESS-BOOK-TRUNCATED-PROPERTIES}
```
public static final PidTagPropertyDescriptor OFFLINE_ADDRESS_BOOK_TRUNCATED_PROPERTIES
```


包含服务器已截断或受限的属性标签列表。区域: Offline Address Book Properties 规范名称: PidTagOfflineAddressBookTruncatedProperties 别名: PR\_OAB\_TRUNCATED\_PROPS

### OFFLINE_FLAGS {#OFFLINE-FLAGS}
```
public static final PidTagPropertyDescriptor OFFLINE_FLAGS
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_OFFLINE\_FLAGS

### OFFLINE_MESSAGE_ENTRYID {#OFFLINE-MESSAGE-ENTRYID}
```
public static final PidTagPropertyDescriptor OFFLINE_MESSAGE_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_OFFLINE\_MESSAGE\_ENTRYID

### OLDEST_DELETED_ON {#OLDEST-DELETED-ON}
```
public static final PidTagPropertyDescriptor OLDEST_DELETED_ON
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_OLDEST\_DELETED\_ON

### OLD_LOCATION {#OLD-LOCATION}
```
public static final PidLidPropertyDescriptor OLD_LOCATION
```


指示在会议更新之前 PidLidLocation 属性（第 2.159 节）的原始值。区域: Meetings 规范名称: PidLidOldLocation 别名: dispidOldLocation

### OLD_RECURRENCE_TYPE {#OLD-RECURRENCE-TYPE}
```
public static final PidLidPropertyDescriptor OLD_RECURRENCE_TYPE
```


指示约会或会议的重复模式。区域: Meetings 规范名称: PidLidOldRecurrenceType 别名: LID\_RECUR\_TYPE

### OLD_WHEN_END_WHOLE {#OLD-WHEN-END-WHOLE}
```
public static final PidLidPropertyDescriptor OLD_WHEN_END_WHOLE
```


指示在会议更新之前 PidLidAppointmentEndWhole 属性（第 2.14 节）的原始值。区域: Meetings 规范名称: PidLidOldWhenEndWhole 别名: dispidOldWhenEndWhole

### OLD_WHEN_START_WHOLE {#OLD-WHEN-START-WHOLE}
```
public static final PidLidPropertyDescriptor OLD_WHEN_START_WHOLE
```


指示在会议更新之前 PidLidAppointmentStartWhole 属性（第 2.29 节）的原始值。区域: Meetings 规范名称: PidLidOldWhenStartWhole 别名: dispidOldWhenStartWhole

### OMS_ACCOUNT_GUID {#OMS-ACCOUNT-GUID}
```
public static final PidNamePropertyDescriptor OMS_ACCOUNT_GUID
```


包含用于发送消息的 SMS 账户的 GUID。区域: SMS 规范名称: PidNameOMSAccountGuid 别名:

### OMS_MOBILE_MODEL {#OMS-MOBILE-MODEL}
```
public static final PidNamePropertyDescriptor OMS_MOBILE_MODEL
```


指示用于发送 SMS 或 MMS 消息的移动设备型号。区域: SMS 规范名称: PidNameOMSMobileModel 别名:

### OMS_SCHEDULE_TIME {#OMS-SCHEDULE-TIME}
```
public static final PidNamePropertyDescriptor OMS_SCHEDULE_TIME
```


包含客户端请求服务提供商发送 SMS 或 MMS 消息的 UTC 时间。区域: SMS 规范名称: PidNameOMSScheduleTime 别名:

### OMS_SERVICE_TYPE {#OMS-SERVICE-TYPE}
```
public static final PidNamePropertyDescriptor OMS_SERVICE_TYPE
```


包含用于发送 SMS 或 MMS 消息的服务类型。区域: SMS 规范名称: PidNameOMSServiceType 别名:

### OMS_SOURCE_TYPE {#OMS-SOURCE-TYPE}
```
public static final PidNamePropertyDescriptor OMS_SOURCE_TYPE
```


包含 SMS 或 MMS 消息的来源。区域: SMS 规范名称: PidNameOMSSourceType 别名:

### ONLINE_PASSWORD {#ONLINE-PASSWORD}
```
public static final PidLidPropertyDescriptor ONLINE_PASSWORD
```


指定在 PidLidConferencingType 属性（第 2.66 节）值为 0x00000002 的会议的密码。区域: Conferencing 规范名称: PidLidOnlinePassword 别名: dispidOnlinePassword

### OPTIONAL_ATTENDEES {#OPTIONAL-ATTENDEES}
```
public static final PidLidPropertyDescriptor OPTIONAL_ATTENDEES
```


指定可选与会者。区域: Meetings 规范名称: PidLidOptionalAttendees 别名: LID\_OPTIONAL\_ATTENDEES

### ORDINAL_MOST {#ORDINAL-MOST}
```
public static final PidTagPropertyDescriptor ORDINAL_MOST
```


包含一个正数，其负数小于或等于文件夹中所有任务对象的 PidLidTaskOrdinal 属性（第 2.327 节）的值。区域: Tasks 规范名称: PidTagOrdinalMost 别名: PR\_ORDINAL\_MOST

### ORGANIZATIONAL_ID_NUMBER {#ORGANIZATIONAL-ID-NUMBER}
```
public static final PidTagPropertyDescriptor ORGANIZATIONAL_ID_NUMBER
```


包含在邮件用户组织内使用的邮件用户标识符。区域: Address Properties 规范名称: PidTagOrganizationalIdNumber 别名: PR\_ORGANIZATIONAL\_ID\_NUMBER, PR\_ORGANIZATIONAL\_ID\_NUMBER\_A,

### ORGANIZER_ALIAS {#ORGANIZER-ALIAS}
```
public static final PidLidPropertyDescriptor ORGANIZER_ALIAS
```


指定组织者的电子邮件地址。区域: Conferencing 规范名称: PidLidOrganizerAlias 别名: dispidOrgAlias

### ORIGINALLY_INTENDED_RECIPIENT_NAME {#ORIGINALLY-INTENDED-RECIPIENT-NAME}
```
public static final PidTagPropertyDescriptor ORIGINALLY_INTENDED_RECIPIENT_NAME
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_ORIGINALLY\_INTENDED\_RECIPIENT\_NAME

### ORIGINALLY_INTENDED_RECIP_ADDRTYPE {#ORIGINALLY-INTENDED-RECIP-ADDRTYPE}
```
public static final PidTagPropertyDescriptor ORIGINALLY_INTENDED_RECIP_ADDRTYPE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_ORIGINALLY\_INTENDED\_RECIP\_ADDRTYPE

### ORIGINALLY_INTENDED_RECIP_EMAIL_ADDRESS {#ORIGINALLY-INTENDED-RECIP-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor ORIGINALLY_INTENDED_RECIP_EMAIL_ADDRESS
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_ORIGINALLY\_INTENDED\_RECIP\_EMAIL\_ADDRESS

### ORIGINALLY_INTENDED_RECIP_ENTRYID {#ORIGINALLY-INTENDED-RECIP-ENTRYID}
```
public static final PidTagPropertyDescriptor ORIGINALLY_INTENDED_RECIP_ENTRYID
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINALLY\_INTENDED\_RECIP\_ENTRYID

### ORIGINAL_AUTHOR_ADDRTYPE {#ORIGINAL-AUTHOR-ADDRTYPE}
```
public static final PidTagPropertyDescriptor ORIGINAL_AUTHOR_ADDRTYPE
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINAL\_AUTHOR\_ADDRTYPE

### ORIGINAL_AUTHOR_EMAIL_ADDRESS {#ORIGINAL-AUTHOR-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor ORIGINAL_AUTHOR_EMAIL_ADDRESS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINAL\_AUTHOR\_EMAIL\_ADDRESS

### ORIGINAL_AUTHOR_ENTRY_ID {#ORIGINAL-AUTHOR-ENTRY-ID}
```
public static final PidTagPropertyDescriptor ORIGINAL_AUTHOR_ENTRY_ID
```


包含地址簿 EntryID 结构（[MS-OXCDATA] 第 2.2.5.2 节），并在报告消息中定义，用于标识发送原始消息的用户。区域：电子邮件 规范名称：PidTagOriginalAuthorEntryId 备用名称：PR\_ORIGINAL\_AUTHOR\_ENTRYID

### ORIGINAL_AUTHOR_NAME {#ORIGINAL-AUTHOR-NAME}
```
public static final PidTagPropertyDescriptor ORIGINAL_AUTHOR_NAME
```


包含报告消息引用的原始消息发送者的显示名称。区域：电子邮件 规范名称：PidTagOriginalAuthorName 备用名称：PR\_ORIGINAL\_AUTHOR\_NAME\_W

### ORIGINAL_AUTHOR_SEARCH_KEY {#ORIGINAL-AUTHOR-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor ORIGINAL_AUTHOR_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINAL\_AUTHOR\_SEARCH\_KEY

### ORIGINAL_DELIVERY_TIME {#ORIGINAL-DELIVERY-TIME}
```
public static final PidTagPropertyDescriptor ORIGINAL_DELIVERY_TIME
```


包含原始消息的投递时间（UTC）。区域：通用消息属性 规范名称：PidTagOriginalDeliveryTime 备用名称：PR\_ORIGINAL\_DELIVERY\_TIME, ptagOriginalDeliveryTime

### ORIGINAL_DISPLAY_BCC {#ORIGINAL-DISPLAY-BCC}
```
public static final PidTagPropertyDescriptor ORIGINAL_DISPLAY_BCC
```


包含原始消息中 PidTagDisplayBcc 属性（第 2.665 节）的值。区域：通用消息属性 规范名称：PidTagOriginalDisplayBcc 备用名称：PR\_ORIGINAL\_DISPLAY\_BCC, PR\_ORIGINAL\_DISPLAY\_BCC\_A, ptagOriginalDisplayBcc, PR\_ORIGINAL\_DISPLAY\_BCC\_W,

### ORIGINAL_DISPLAY_CC {#ORIGINAL-DISPLAY-CC}
```
public static final PidTagPropertyDescriptor ORIGINAL_DISPLAY_CC
```


包含原始消息中 PidTagDisplayCc 属性（第 2.666 节）的值。区域：通用消息属性 规范名称：PidTagOriginalDisplayCc 备用名称：PR\_ORIGINAL\_DISPLAY\_CC, PR\_ORIGINAL\_DISPLAY\_CC\_A, ptagOriginalDisplayCc, PR\_ORIGINAL\_DISPLAY\_CC\_W,

### ORIGINAL_DISPLAY_NAME {#ORIGINAL-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor ORIGINAL_DISPLAY_NAME
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINAL\_DISPLAY\_NAME

### ORIGINAL_DISPLAY_TO {#ORIGINAL-DISPLAY-TO}
```
public static final PidTagPropertyDescriptor ORIGINAL_DISPLAY_TO
```


包含原始消息中 PidTagDisplayTo 属性（第 2.669 节）的值。区域：通用消息属性 规范名称：PidTagOriginalDisplayTo 备用名称：PR\_ORIGINAL\_DISPLAY\_TO, PR\_ORIGINAL\_DISPLAY\_TO\_A, ptagOriginalDisplayTo, PR\_ORIGINAL\_DISPLAY\_TO\_W,

### ORIGINAL_EITS {#ORIGINAL-EITS}
```
public static final PidTagPropertyDescriptor ORIGINAL_EITS
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINAL\_EITS

### ORIGINAL_ENTRY_ID {#ORIGINAL-ENTRY-ID}
```
public static final PidTagPropertyDescriptor ORIGINAL_ENTRY_ID
```


包含对象的原始 EntryID。区域：通用消息属性 规范名称：PidTagOriginalEntryId 备用名称：PR\_ORIGINAL\_ENTRYID, ptagOriginalEntryId

### ORIGINAL_MESSAGE_CLASS {#ORIGINAL-MESSAGE-CLASS}
```
public static final PidTagPropertyDescriptor ORIGINAL_MESSAGE_CLASS
```


指定原始消息中的 PidTagMessageClass 属性（[MS-OXCMSG] 第 2.2.1.3 节）。区域：安全消息属性 规范名称：PidTagOriginalMessageClass 备用名称：PR\_ORIG\_MESSAGE\_CLASS, PR\_ORIG\_MESSAGE\_CLASS\_A, PR\_ORIG\_MESSAGE\_CLASS\_W

### ORIGINAL_MESSAGE_ID {#ORIGINAL-MESSAGE-ID}
```
public static final PidTagPropertyDescriptor ORIGINAL_MESSAGE_ID
```


包含在回复或重新发送的消息中包含的原始消息的消息 ID。区域：邮件 规范名称：PidTagOriginalMessageId 备用名称：ptagOriginalInternetMessageID, OriginalMessageId

### ORIGINAL_SEARCH_KEY {#ORIGINAL-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor ORIGINAL_SEARCH_KEY
```


Microsoft® Exchange 定义了此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_ORIGINAL\_SEARCH\_KEY

### ORIGINAL_SENDER_ADDRESS_TYPE {#ORIGINAL-SENDER-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENDER_ADDRESS_TYPE
```


包含原始消息发送者的 PidTagSenderAddressType 属性（第 2.991 节）的值。区域：通用消息属性 规范名称：PidTagOriginalSenderAddressType 备用名称：PR\_ORIGINAL\_SENDER\_ADDRTYPE, PR\_ORIGINAL\_SENDER\_ADDRTYPE\_A, ptagOriginalSenderAddrType, PR\_ORIGINAL\_SENDER\_ADDRTYPE\_W

### ORIGINAL_SENDER_EMAIL_ADDRESS {#ORIGINAL-SENDER-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENDER_EMAIL_ADDRESS
```


包含原始消息发送者的 PidTagSenderEmailAddress 属性（第 2.992 节）的值。区域：通用消息属性 规范名称：PidTagOriginalSenderEmailAddress 备用名称：PR\_ORIGINAL\_SENDER\_EMAIL\_ADDRESS, PR\_ORIGINAL\_SENDER\_EMAIL\_ADDRESS\_A, PR\_ORIGINAL\_SENDER\_EMAIL\_ADDRESS\_W

### ORIGINAL_SENDER_ENTRY_ID {#ORIGINAL-SENDER-ENTRY-ID}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENDER_ENTRY_ID
```


包含在投递报告消息上设置的地址簿 EntryID。区域：通用消息属性 规范名称：PidTagOriginalSenderEntryId 备用名称：PR\_ORIGINAL\_SENDER\_ENTRYID, ptagOriginalSenderEntryId

### ORIGINAL_SENDER_NAME {#ORIGINAL-SENDER-NAME}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENDER_NAME
```


包含原始消息发送者的 PidTagSenderName 属性（第 2.995 节）的值，并在投递报告消息上设置。区域：通用消息属性 规范名称：PidTagOriginalSenderName 备用名称：PR\_ORIGINAL\_SENDER\_NAME, PR\_ORIGINAL\_SENDER\_NAME\_A, ptagOriginalSenderName, PR\_ORIGINAL\_SENDER\_NAME\_W,

### ORIGINAL_SENDER_SEARCH_KEY {#ORIGINAL-SENDER-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENDER_SEARCH_KEY
```


包含在原始电子邮件消息上设置的地址簿搜索键。区域：通用消息属性 规范名称：PidTagOriginalSenderSearchKey 备用名称：PR\_ORIGINAL\_SENDER\_SEARCH\_KEY, ptagOriginalSenderSearchKey

### ORIGINAL_SENSITIVITY {#ORIGINAL-SENSITIVITY}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENSITIVITY
```


包含原始电子邮件消息的敏感度值。区域：通用消息属性 规范名称：PidTagOriginalSensitivity 备用名称：PR\_ORIGINAL\_SENSITIVITY, ptagOriginalSensitivity

### ORIGINAL_SENT_REPRESENTING_ADDRESS_TYPE {#ORIGINAL-SENT-REPRESENTING-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENT_REPRESENTING_ADDRESS_TYPE
```


包含原始电子邮件消息发送者所代表的最终用户的地址类型。区域：通用消息属性 规范名称：PidTagOriginalSentRepresentingAddressType 备用名称：PR\_ORIGINAL\_SENT\_REPRESENTING\_ADDRTYPE, PR\_ORIGINAL\_SENT\_REPRESENTING\_ADDRTYPE\_W

### ORIGINAL_SENT_REPRESENTING_EMAIL_ADDRESS {#ORIGINAL-SENT-REPRESENTING-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENT_REPRESENTING_EMAIL_ADDRESS
```


包含原始电子邮件消息发送者所代表的最终用户的电子邮件地址。区域：通用消息属性 规范名称：PidTagOriginalSentRepresentingEmailAddress 备用名称：PR\_ORIGINAL\_SENT\_REPRESENTING\_EMAIL\_ADDRESS, PR\_ORIGINAL\_SENT\_REPRESENTING\_EMAIL\_ADDRESS\_W

### ORIGINAL_SENT_REPRESENTING_ENTRY_ID {#ORIGINAL-SENT-REPRESENTING-ENTRY-ID}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENT_REPRESENTING_ENTRY_ID
```


标识一个地址簿 EntryID，其中包含由原始消息发送者代表的最终用户的条目标识符。区域：通用消息属性 规范名称：PidTagOriginalSentRepresentingEntryId 别名：PR\_ORIGINAL\_SENT\_REPRESENTING\_ENTRYID, ptagOriginalSentRepresentingEntryId

### ORIGINAL_SENT_REPRESENTING_NAME {#ORIGINAL-SENT-REPRESENTING-NAME}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENT_REPRESENTING_NAME
```


包含由原始电子邮件消息发送者代表的最终用户的显示名称。区域：通用消息属性 规范名称：PidTagOriginalSentRepresentingName 别名：PR\_ORIGINAL\_SENT\_REPRESENTING\_NAME, PR\_ORIGINAL\_SENT\_REPRESENTING\_NAME\_W

### ORIGINAL_SENT_REPRESENTING_SEARCH_KEY {#ORIGINAL-SENT-REPRESENTING-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor ORIGINAL_SENT_REPRESENTING_SEARCH_KEY
```


标识一个地址簿搜索键，其中包含由原始消息发送者代表的最终用户的 SearchKey。区域：通用消息属性 规范名称：PidTagOriginalSentRepresentingSearchKey 别名：PR\_ORIGINAL\_SENT\_REPRESENTING\_SEARCH\_KEY, ptagOriginalSentRepresentingSearchKey

### ORIGINAL_STORE_ENTRY_ID {#ORIGINAL-STORE-ENTRY-ID}
```
public static final PidLidPropertyDescriptor ORIGINAL_STORE_ENTRY_ID
```


指定委托人\ufffds 消息存储的 EntryID。区域：会议 规范名称：PidLidOriginalStoreEntryId 别名：dispidOrigStoreEid, http://schemas.microsoft.com/mapi/origstoreeid

### ORIGINAL_SUBJECT {#ORIGINAL-SUBJECT}
```
public static final PidTagPropertyDescriptor ORIGINAL_SUBJECT
```


指定原始消息的主题。区域：通用消息属性 规范名称：PidTagOriginalSubject 别名：PR\_ORIGINAL\_SUBJECT, PR\_ORIGINAL\_SUBJECT\_A, ptagOriginalSubject,

### ORIGINAL_SUBMIT_TIME {#ORIGINAL-SUBMIT-TIME}
```
public static final PidTagPropertyDescriptor ORIGINAL_SUBMIT_TIME
```


指定原始电子邮件消息的提交日期和时间（UTC）。区域：通用消息属性 规范名称：PidTagOriginalSubmitTime 别名：PR\_ORIGINAL\_SUBMIT\_TIME, ptagOriginalSubmitTime,

### ORIGINATING_MTA_CERTIFICATE {#ORIGINATING-MTA-CERTIFICATE}
```
public static final PidTagPropertyDescriptor ORIGINATING_MTA_CERTIFICATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATING\_MTA\_CERTIFICATE

### ORIGINATOR_ADDR {#ORIGINATOR-ADDR}
```
public static final PidTagPropertyDescriptor ORIGINATOR_ADDR
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_ADDR

### ORIGINATOR_ADDRTYPE {#ORIGINATOR-ADDRTYPE}
```
public static final PidTagPropertyDescriptor ORIGINATOR_ADDRTYPE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_ADDRTYPE

### ORIGINATOR_AND_DL_EXPANSION_HISTORY {#ORIGINATOR-AND-DL-EXPANSION-HISTORY}
```
public static final PidTagPropertyDescriptor ORIGINATOR_AND_DL_EXPANSION_HISTORY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_AND\_DL\_EXPANSION\_HISTORY

### ORIGINATOR_CERTIFICATE {#ORIGINATOR-CERTIFICATE}
```
public static final PidTagPropertyDescriptor ORIGINATOR_CERTIFICATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_CERTIFICATE

### ORIGINATOR_DELIVERY_REPORT_REQUESTED {#ORIGINATOR-DELIVERY-REPORT-REQUESTED}
```
public static final PidTagPropertyDescriptor ORIGINATOR_DELIVERY_REPORT_REQUESTED
```


指示电子邮件发送者是否请求从消息系统获取邮件送达回执。区域：MIME 属性 规范名称：PidTagOriginatorDeliveryReportRequested 别名：PR\_ORIGINATOR\_DELIVERY\_REPORT\_REQUESTED,

### ORIGINATOR_ENTRYID {#ORIGINATOR-ENTRYID}
```
public static final PidTagPropertyDescriptor ORIGINATOR_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_ENTRYID

### ORIGINATOR_NAME {#ORIGINATOR-NAME}
```
public static final PidTagPropertyDescriptor ORIGINATOR_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_NAME

### ORIGINATOR_NON_DELIVERY_REPORT_REQUESTED {#ORIGINATOR-NON-DELIVERY-REPORT-REQUESTED}
```
public static final PidTagPropertyDescriptor ORIGINATOR_NON_DELIVERY_REPORT_REQUESTED
```


指定电子邮件发送者是否请求抑制未送达回执。区域：MIME 属性 规范名称：PidTagOriginatorNonDeliveryReportRequested 别名：PR\_ORIGINATOR\_NON\_DELIVERY\_REPORT\_REQUESTED

### ORIGINATOR_REQUESTED_ALTERNATE_RECIPIENT {#ORIGINATOR-REQUESTED-ALTERNATE-RECIPIENT}
```
public static final PidTagPropertyDescriptor ORIGINATOR_REQUESTED_ALTERNATE_RECIPIENT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_REQUESTED\_ALTERNATE\_RECIPIENT

### ORIGINATOR_RETURN_ADDRESS {#ORIGINATOR-RETURN-ADDRESS}
```
public static final PidTagPropertyDescriptor ORIGINATOR_RETURN_ADDRESS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGINATOR\_RETURN\_ADDRESS

### ORIGIN_CHECK {#ORIGIN-CHECK}
```
public static final PidTagPropertyDescriptor ORIGIN_CHECK
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_ORIGIN\_CHECK

### OSC_SYNC_ENABLED {#OSC-SYNC-ENABLED}
```
public static final PidTagPropertyDescriptor OSC_SYNC_ENABLED
```


指定是否由服务器处理与外部源的联系人同步。区域：联系人属性 规范名称：PidTagOscSyncEnabled 别名：PR\_OSC\_SYNC\_ENABLEDONSERVER

### OST_ENCRYPTION {#OST-ENCRYPTION}
```
public static final PidTagPropertyDescriptor OST_ENCRYPTION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_OST\_ENCRYPTION

### OTHER_ADDRESS {#OTHER-ADDRESS}
```
public static final PidLidPropertyDescriptor OTHER_ADDRESS
```


指定联系人的其他地址的完整地址。区域：联系人属性 规范名称：PidLidOtherAddress 别名：dispidOtherAddress

### OTHER_ADDRESS_CITY {#OTHER-ADDRESS-CITY}
```
public static final PidTagPropertyDescriptor OTHER_ADDRESS_CITY
```


包含邮件用户的其他地区名称，例如城镇或城市。区域：地址属性 规范名称：PidTagOtherAddressCity 别名：PR\_OTHER\_ADDRESS\_CITY, PR\_OTHER\_ADDRESS\_CITY\_A,

### OTHER_ADDRESS_COUNTRY {#OTHER-ADDRESS-COUNTRY}
```
public static final PidTagPropertyDescriptor OTHER_ADDRESS_COUNTRY
```


包含邮件用户的其他国家/地区名称。区域：地址属性 规范名称：PidTagOtherAddressCountry 别名：PR\_OTHER\_ADDRESS\_COUNTRY, PR\_OTHER\_ADDRESS\_COUNTRY\_A,

### OTHER_ADDRESS_COUNTRY_CODE {#OTHER-ADDRESS-COUNTRY-CODE}
```
public static final PidLidPropertyDescriptor OTHER_ADDRESS_COUNTRY_CODE
```


指定联系人的其他地址的国家代码部分。区域：联系人属性 规范名称：PidLidOtherAddressCountryCode 别名：dispidOtherAddressCountryCode

### OTHER_ADDRESS_POSTAL_CODE {#OTHER-ADDRESS-POSTAL-CODE}
```
public static final PidTagPropertyDescriptor OTHER_ADDRESS_POSTAL_CODE
```


包含邮件用户的其他邮政地址的邮政编码。区域：地址属性 规范名称：PidTagOtherAddressPostalCode 别名：PR\_OTHER\_ADDRESS\_POSTAL\_CODE, PR\_OTHER\_ADDRESS\_POSTAL\_CODE\_A,

### OTHER_ADDRESS_POST_OFFICE_BOX {#OTHER-ADDRESS-POST-OFFICE-BOX}
```
public static final PidTagPropertyDescriptor OTHER_ADDRESS_POST_OFFICE_BOX
```


包含邮件用户的其他邮政信箱的号码或标识符。区域：地址属性 标准名称：PidTagOtherAddressPostOfficeBox 替代名称：PR\_OTHER\_ADDRESS\_POST\_OFFICE\_BOX, PR\_OTHER\_ADDRESS\_POST\_OFFICE\_BOX\_A, PR\_OTHER\_ADDRESS\_POST\_OFFICE\_BOX\_W,

### OTHER_ADDRESS_STATE_OR_PROVINCE {#OTHER-ADDRESS-STATE-OR-PROVINCE}
```
public static final PidTagPropertyDescriptor OTHER_ADDRESS_STATE_OR_PROVINCE
```


包含邮件用户的其他州或省的名称。区域：地址属性 标准名称：PidTagOtherAddressStateOrProvince 替代名称：PR\_OTHER\_ADDRESS\_STATE\_OR\_PROVINCE, PR\_OTHER\_ADDRESS\_STATE\_OR\_PROVINCE\_A, PR\_OTHER\_ADDRESS\_STATE\_OR\_PROVINCE\_W,

### OTHER_ADDRESS_STREET {#OTHER-ADDRESS-STREET}
```
public static final PidTagPropertyDescriptor OTHER_ADDRESS_STREET
```


包含邮件用户的其他街道地址。区域：地址属性 标准名称：PidTagOtherAddressStreet 替代名称：PR\_OTHER\_ADDRESS\_STREET, PR\_OTHER\_ADDRESS\_STREET\_A,

### OTHER_TELEPHONE_NUMBER {#OTHER-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor OTHER_TELEPHONE_NUMBER
```


包含邮件用户的备用电话号码。区域：地址属性 标准名称：PidTagOtherTelephoneNumber 替代名称：PR\_OTHER\_TELEPHONE\_NUMBER, PR\_OTHER\_TELEPHONE\_NUMBER\_A,

### OUTBOUND_NEWSFEED_DN {#OUTBOUND-NEWSFEED-DN}
```
public static final PidTagPropertyDescriptor OUTBOUND_NEWSFEED_DN
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_OUTBOUND\_NEWSFEED\_DN

### OUT_OF_OFFICE_STATE {#OUT-OF-OFFICE-STATE}
```
public static final PidTagPropertyDescriptor OUT_OF_OFFICE_STATE
```


指示用户是否处于 OOF（外出）状态。区域：消息存储属性 标准名称：PidTagOutOfOfficeState 替代名称：PR\_OOF\_STATE, ptagOOFState

### OVERALL_AGE_LIMIT {#OVERALL-AGE-LIMIT}
```
public static final PidTagPropertyDescriptor OVERALL_AGE_LIMIT
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_OVERALL\_AGE\_LIMIT

### OVERALL_MSG_AGE_LIMIT {#OVERALL-MSG-AGE-LIMIT}
```
public static final PidTagPropertyDescriptor OVERALL_MSG_AGE_LIMIT
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_OVERALL\_MSG\_AGE\_LIMIT

### OWA_URL {#OWA-URL}
```
public static final PidTagPropertyDescriptor OWA_URL
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_OWA\_URL

### OWNER_APPOINTMENT_ID {#OWNER-APPOINTMENT-ID}
```
public static final PidTagPropertyDescriptor OWNER_APPOINTMENT_ID
```


指定用户邮箱中所有日历对象之间的准唯一值。区域：约会 标准名称：PidTagOwnerAppointmentId 替代名称：PR\_OWNER\_APPT\_ID, http://schemas.microsoft.com/mapi/owner\_appt\_id

### OWNER_COUNT {#OWNER-COUNT}
```
public static final PidTagPropertyDescriptor OWNER_COUNT
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_OWNER\_COUNT

### OWNER_CRITICAL_CHANGE {#OWNER-CRITICAL-CHANGE}
```
public static final PidLidPropertyDescriptor OWNER_CRITICAL_CHANGE
```


指定会议请求对象由组织者发送的日期和时间。区域：会议 标准名称：PidLidOwnerCriticalChange 替代名称：LID\_OWNER\_CRITICAL\_CHANGE

### OWNER_NAME {#OWNER-NAME}
```
public static final PidLidPropertyDescriptor OWNER_NAME
```


指示邮箱所有者的名称。区域：会议 标准名称：PidLidOwnerName 替代名称：dispidOwnerName

### OWN_STORE_ENTRYID {#OWN-STORE-ENTRYID}
```
public static final PidTagPropertyDescriptor OWN_STORE_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_OWN\_STORE\_ENTRYID

### P1_CONTENT {#P1-CONTENT}
```
public static final PidTagPropertyDescriptor P1_CONTENT
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_P1\_CONTENT

### P1_CONTENT_TYPE {#P1-CONTENT-TYPE}
```
public static final PidTagPropertyDescriptor P1_CONTENT_TYPE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_P1\_CONTENT\_TYPE

### PAGER_TELEPHONE_NUMBER {#PAGER-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor PAGER_TELEPHONE_NUMBER
```


包含邮件用户的呼机电话号码。区域：地址属性 标准名称：PidTagPagerTelephoneNumber 替代名称：PR\_PAGER\_TELEPHONE\_NUMBER, PR\_PAGER\_TELEPHONE\_NUMBER\_A,

### PAGE_COUNT {#PAGE-COUNT}
```
public static final PidNamePropertyDescriptor PAGE_COUNT
```


指定附加到文档对象的文件的页数。区域：通用 标准名称：PidNamePageCount 替代名称：urn:schemas-microsoft-com:office:office\#Pages

### PARAGRAPH_COUNT {#PARAGRAPH-COUNT}
```
public static final PidNamePropertyDescriptor PARAGRAPH_COUNT
```


指定附加到文档对象的文件的段落数。区域：通用 标准名称：PidNameParagraphCount 替代名称：urn:schemas-microsoft-com:office:office\#Paragraphs

### PARENT_DISPLAY {#PARENT-DISPLAY}
```
public static final PidTagPropertyDescriptor PARENT_DISPLAY
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_PARENT\_DISPLAY

### PARENT_ENTRY_ID {#PARENT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor PARENT_ENTRY_ID
```


包含消息或子文件夹所在文件夹的 EntryID。区域：ID 属性 标准名称：PidTagParentEntryId 替代名称：PR\_PARENT\_ENTRYID, ptagParentEntryId

### PARENT_FOLDER_ID {#PARENT-FOLDER-ID}
```
public static final PidTagPropertyDescriptor PARENT_FOLDER_ID
```


包含一个值，其中包含文件夹 ID（FID），如 [MS-OXCDATA] 第 2.2.1.1 节所指定，用于标识正在同步的消息对象的父文件夹。区域：ID 属性 标准名称：PidTagParentFolderId 替代名称：ptagParentFID

### PARENT_KEY {#PARENT-KEY}
```
public static final PidTagPropertyDescriptor PARENT_KEY
```


包含用于关联原始消息及其报告的搜索键。区域：MapiEnvelope 标准名称：PidTagParentKey 替代名称：PR\_PARENT\_KEY, ptagParentKey

### PARENT_SOURCE_KEY {#PARENT-SOURCE-KEY}
```
public static final PidTagPropertyDescriptor PARENT_SOURCE_KEY
```


在文件夹上包含一个值，其中包含父文件夹的 PidTagSourceKey 属性（第 2.1012 节）。区域：ExchangeNonTransmittableReserved 标准名称：PidTagParentSourceKey 替代名称：PR\_PARENT\_SOURCE\_KEY

### PENDING_STATE_FOR_SITE_MAILBOX_DOCUMENT {#PENDING-STATE-FOR-SITE-MAILBOX-DOCUMENT}
```
public static final PidLidPropertyDescriptor PENDING_STATE_FOR_SITE_MAILBOX_DOCUMENT
```


指定站点邮箱的文档库文件夹中文档对象的同步状态。区域：站点邮箱 标准名称：PidLidPendingStateForSiteMailboxDocument 替代名称：dispidPendingStateforTMDocument

### PERCENT_COMPLETE {#PERCENT-COMPLETE}
```
public static final PidLidPropertyDescriptor PERCENT_COMPLETE
```


指示时间标记的 Message 对象是否已完成。 区域：Tasks 规范名称：PidLidPercentComplete 别名：dispidPercentComplete

### PERSONAL_HOME_PAGE {#PERSONAL-HOME-PAGE}
```
public static final PidTagPropertyDescriptor PERSONAL_HOME_PAGE
```


包含邮件用户个人主页的 URL。 区域：MapiMailUser 规范名称：PidTagPersonalHomePage 别名：PR\_PERSONAL\_HOME\_PAGE, PR\_PERSONAL\_HOME\_PAGE\_A,

### PHISHING_STAMP {#PHISHING-STAMP}
```
public static final PidNamePropertyDescriptor PHISHING_STAMP
```


指示消息是否可能是网络钓鱼。 区域：Secure Messaging Properties 规范名称：PidNamePhishingStamp 别名：

### PHYSICAL_DELIVERY_BUREAU_FAX_DELIVERY {#PHYSICAL-DELIVERY-BUREAU-FAX-DELIVERY}
```
public static final PidTagPropertyDescriptor PHYSICAL_DELIVERY_BUREAU_FAX_DELIVERY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_DELIVERY\_BUREAU\_FAX\_DELIVERY

### PHYSICAL_DELIVERY_MODE {#PHYSICAL-DELIVERY-MODE}
```
public static final PidTagPropertyDescriptor PHYSICAL_DELIVERY_MODE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_DELIVERY\_MODE

### PHYSICAL_DELIVERY_REPORT_REQUEST {#PHYSICAL-DELIVERY-REPORT-REQUEST}
```
public static final PidTagPropertyDescriptor PHYSICAL_DELIVERY_REPORT_REQUEST
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_DELIVERY\_REPORT\_REQUEST

### PHYSICAL_FORWARDING_ADDRESS {#PHYSICAL-FORWARDING-ADDRESS}
```
public static final PidTagPropertyDescriptor PHYSICAL_FORWARDING_ADDRESS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_FORWARDING\_ADDRESS

### PHYSICAL_FORWARDING_ADDRESS_REQUESTED {#PHYSICAL-FORWARDING-ADDRESS-REQUESTED}
```
public static final PidTagPropertyDescriptor PHYSICAL_FORWARDING_ADDRESS_REQUESTED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_FORWARDING\_ADDRESS\_REQUESTED

### PHYSICAL_FORWARDING_PROHIBITED {#PHYSICAL-FORWARDING-PROHIBITED}
```
public static final PidTagPropertyDescriptor PHYSICAL_FORWARDING_PROHIBITED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_FORWARDING\_PROHIBITED

### PHYSICAL_RENDITION_ATTRIBUTES {#PHYSICAL-RENDITION-ATTRIBUTES}
```
public static final PidTagPropertyDescriptor PHYSICAL_RENDITION_ATTRIBUTES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_PHYSICAL\_RENDITION\_ATTRIBUTES

### POLICY_TAG {#POLICY-TAG}
```
public static final PidTagPropertyDescriptor POLICY_TAG
```


指定保留标签的 GUID。 区域：Archive 规范名称：PidTagPolicyTag 别名：PR\_POLICY\_TAG, ptagPolicyTag

### POSTAL_ADDRESS {#POSTAL-ADDRESS}
```
public static final PidTagPropertyDescriptor POSTAL_ADDRESS
```


包含邮件用户的邮政地址。 区域：MapiMailUser 规范名称：PidTagPostalAddress 别名：PR\_POSTAL\_ADDRESS, PR\_POSTAL\_ADDRESS\_A, PR\_POSTAL\_ADDRESS\_W,

### POSTAL_ADDRESS_ID {#POSTAL-ADDRESS-ID}
```
public static final PidLidPropertyDescriptor POSTAL_ADDRESS_ID
```


指定哪个实体地址是此联系人的邮寄地址。 区域：Contact Properties 规范名称：PidLidPostalAddressId 别名：dispidPostalAddressId

### POSTAL_CODE {#POSTAL-CODE}
```
public static final PidTagPropertyDescriptor POSTAL_CODE
```


包含邮件用户邮政地址的邮政编码。 区域：MapiMailUser 规范名称：PidTagPostalCode 别名：PR\_POSTAL\_CODE, PR\_POSTAL\_CODE\_A, PR\_POSTAL\_CODE\_W, PR\_BUSINESS\_ADDRESS\_POSTAL\_CODE, PR\_BUSINESS\_ADDRESS\_POSTAL\_CODE\_A,

### POST_FOLDER_ENTRIES {#POST-FOLDER-ENTRIES}
```
public static final PidTagPropertyDescriptor POST_FOLDER_ENTRIES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_POST\_FOLDER\_ENTRIES

### POST_FOLDER_NAMES {#POST-FOLDER-NAMES}
```
public static final PidTagPropertyDescriptor POST_FOLDER_NAMES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_POST\_FOLDER\_NAMES

### POST_OFFICE_BOX {#POST-OFFICE-BOX}
```
public static final PidTagPropertyDescriptor POST_OFFICE_BOX
```


包含邮件用户邮政信箱的号码或标识符。 区域：MapiMailUser 规范名称：PidTagPostOfficeBox 别名：PR\_POST\_OFFICE\_BOX, PR\_POST\_OFFICE\_BOX\_A, PR\_POST\_OFFICE\_BOX\_W, PR\_BUSINESS\_ADDRESS\_POST\_OFFICE\_BOX, PR\_BUSINESS\_ADDRESS\_POST\_OFFICE\_BOX\_A,

### POST_REPLY_DENIED {#POST-REPLY-DENIED}
```
public static final PidTagPropertyDescriptor POST_REPLY_DENIED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_POST\_REPLY\_DENIED

### POST_REPLY_FOLDER_ENTRIES {#POST-REPLY-FOLDER-ENTRIES}
```
public static final PidTagPropertyDescriptor POST_REPLY_FOLDER_ENTRIES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_POST\_REPLY\_FOLDER\_ENTRIES

### POST_REPLY_FOLDER_NAMES {#POST-REPLY-FOLDER-NAMES}
```
public static final PidTagPropertyDescriptor POST_REPLY_FOLDER_NAMES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。 规范名称： 别名：PR\_POST\_REPLY\_FOLDER\_NAMES

### POST_RSS_CHANNEL {#POST-RSS-CHANNEL}
```
public static final PidLidPropertyDescriptor POST_RSS_CHANNEL
```


包含来自 Atom 提要或 RSS 频道的 XML 中 title 字段的内容。 区域：RSS 规范名称：PidLidPostRssChannel 别名：dispidPostRssChannel

### POST_RSS_CHANNEL_LINK {#POST-RSS-CHANNEL-LINK}
```
public static final PidLidPropertyDescriptor POST_RSS_CHANNEL_LINK
```


包含 RSS 或 Atom 提要的 URL（XML 文件来源）。 区域：RSS 规范名称：PidLidPostRssChannelLink 别名：dispidPostRssChannelLink

### POST_RSS_ITEM_GUID {#POST-RSS-ITEM-GUID}
```
public static final PidLidPropertyDescriptor POST_RSS_ITEM_GUID
```


包含 RSS 对象的唯一标识符。 区域：RSS 规范名称：PidLidPostRssItemGuid 别名：dispidPostRssItemGuid

### POST_RSS_ITEM_HASH {#POST-RSS-ITEM-HASH}
```
public static final PidLidPropertyDescriptor POST_RSS_ITEM_HASH
```


包含使用实现相关算法计算的提要 XML 的哈希值。 区域：RSS 规范名称：PidLidPostRssItemHash 别名：dispidPostRssItemHash

### POST_RSS_ITEM_LINK {#POST-RSS-ITEM-LINK}
```
public static final PidLidPropertyDescriptor POST_RSS_ITEM_LINK
```


包含 RSS 或 Atom 条目的链接 URL。 区域：RSS 规范名称：PidLidPostRssItemLink 别名：dispidPostRssItemLink

### POST_RSS_ITEM_XML {#POST-RSS-ITEM-XML}
```
public static final PidLidPropertyDescriptor POST_RSS_ITEM_XML
```


包含来自 RSS 提要的 item 元素及其所有子元素，或来自 Atom 提要的 entry 元素及其所有子元素。 Area: RSS Canonical name: PidLidPostRssItemXml Alternate names: dispidPostRssItemXml

### POST_RSS_SUBSCRIPTION {#POST-RSS-SUBSCRIPTION}
```
public static final PidLidPropertyDescriptor POST_RSS_SUBSCRIPTION
```


包含用户对 RSS 或 Atom 订阅的首选名称。 Area: RSS Canonical name: PidLidPostRssSubscription Alternate names: dispidPostRssSubscription

### PREDECESSOR_CHANGE_LIST {#PREDECESSOR-CHANGE-LIST}
```
public static final PidTagPropertyDescriptor PREDECESSOR_CHANGE_LIST
```


包含一个值，该值包含 PredecessorChangeList 结构的序列化表示。 Area: Sync Canonical name: PidTagPredecessorChangeList Alternate names: PR\_PREDECESSOR\_CHANGE\_LIST

### PREPROCESS {#PREPROCESS}
```
public static final PidTagPropertyDescriptor PREPROCESS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PREPROCESS

### PRESENTATION_FORMAT {#PRESENTATION-FORMAT}
```
public static final PidNamePropertyDescriptor PRESENTATION_FORMAT
```


指定附加到 Document 对象的文件的呈现格式。 Area: Common Canonical name: PidNamePresentationFormat Alternate names: urn:schemas-microsoft-com:office:office\#PresentationFormat

### PREVENT_MSG_CREATE {#PREVENT-MSG-CREATE}
```
public static final PidTagPropertyDescriptor PREVENT_MSG_CREATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PREVENT\_MSG\_CREATE

### PREVIEW {#PREVIEW}
```
public static final PidTagPropertyDescriptor PREVIEW
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PREVIEW

### PREVIEW_UNREAD {#PREVIEW-UNREAD}
```
public static final PidTagPropertyDescriptor PREVIEW_UNREAD
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PREVIEW\_UNREAD

### PRIMARY_CAPABILITY {#PRIMARY-CAPABILITY}
```
public static final PidTagPropertyDescriptor PRIMARY_CAPABILITY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PRIMARY\_CAPABILITY

### PRIMARY_FAX_NUMBER {#PRIMARY-FAX-NUMBER}
```
public static final PidTagPropertyDescriptor PRIMARY_FAX_NUMBER
```


包含邮件用户主要传真机的电话号码。 Area: MapiMailUser Canonical name: PidTagPrimaryFaxNumber Alternate names: PR\_PRIMARY\_FAX\_NUMBER, PR\_PRIMARY\_FAX\_NUMBER\_A,

### PRIMARY_SEND_ACCOUNT {#PRIMARY-SEND-ACCOUNT}
```
public static final PidTagPropertyDescriptor PRIMARY_SEND_ACCOUNT
```


指定客户端用于发送电子邮件的首个服务器。 Area: MapiNonTransmittable Canonical name: PidTagPrimarySendAccount Alternate names: PR\_PRIMARY\_SEND\_ACCT

### PRIMARY_TELEPHONE_NUMBER {#PRIMARY-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor PRIMARY_TELEPHONE_NUMBER
```


包含邮件用户的主要电话号码。 Area: MapiMailUser Canonical name: PidTagPrimaryTelephoneNumber Alternate names: PR\_PRIMARY\_TELEPHONE\_NUMBER, PR\_PRIMARY\_TELEPHONE\_NUMBER\_A, PR\_PRIMARY\_TELEPHONE\_NUMBER\_W

### PRIORITY {#PRIORITY}
```
public static final PidTagPropertyDescriptor PRIORITY
```


指示客户端请求的消息发送优先级。 Area: Email Canonical name: PidTagPriority Alternate names: PR\_PRIORITY, ptagPriority, urn:schemas:httpmail:priority,

### PRIVATE {#PRIVATE}
```
public static final PidLidPropertyDescriptor PRIVATE
```


指示最终用户是否希望此 Message 对象对其他有访问权限的用户隐藏。 Area: General Message Properties Canonical name: PidLidPrivate Alternate names: dispidPrivate

### PROCESSED {#PROCESSED}
```
public static final PidTagPropertyDescriptor PROCESSED
```


指示客户端是否已处理收到的任务通信。 Area: Calendar Canonical name: PidTagProcessed Alternate names: PR\_PROCESSED

### PROFESSION {#PROFESSION}
```
public static final PidTagPropertyDescriptor PROFESSION
```


包含邮件用户业务线的名称。 Area: MapiMailUser Canonical name: PidTagProfession Alternate names: PR\_PROFESSION, PR\_PROFESSION\_A, PR\_PROFESSION\_W,

### PROFILE_AB_FILES_PATH {#PROFILE-AB-FILES-PATH}
```
public static final PidTagPropertyDescriptor PROFILE_AB_FILES_PATH
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_AB\_FILES\_PATH

### PROFILE_ADDR_INFO {#PROFILE-ADDR-INFO}
```
public static final PidTagPropertyDescriptor PROFILE_ADDR_INFO
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_ADDR\_INFO

### PROFILE_ALLPUB_COMMENT {#PROFILE-ALLPUB-COMMENT}
```
public static final PidTagPropertyDescriptor PROFILE_ALLPUB_COMMENT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_ALLPUB\_COMMENT

### PROFILE_ALLPUB_DISPLAY_NAME {#PROFILE-ALLPUB-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor PROFILE_ALLPUB_DISPLAY_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_ALLPUB\_DISPLAY\_NAME

### PROFILE_BINDING_ORDER {#PROFILE-BINDING-ORDER}
```
public static final PidTagPropertyDescriptor PROFILE_BINDING_ORDER
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_BINDING\_ORDER

### PROFILE_CONFIG_FLAGS {#PROFILE-CONFIG-FLAGS}
```
public static final PidTagPropertyDescriptor PROFILE_CONFIG_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_CONFIG\_FLAGS

### PROFILE_CONNECT_FLAGS {#PROFILE-CONNECT-FLAGS}
```
public static final PidTagPropertyDescriptor PROFILE_CONNECT_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_CONNECT\_FLAGS

### PROFILE_FAVFLD_COMMENT {#PROFILE-FAVFLD-COMMENT}
```
public static final PidTagPropertyDescriptor PROFILE_FAVFLD_COMMENT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_FAVFLD\_COMMENT

### PROFILE_FAVFLD_DISPLAY_NAME {#PROFILE-FAVFLD-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor PROFILE_FAVFLD_DISPLAY_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_PROFILE\_FAVFLD\_DISPLAY\_NAME

### PROFILE_HOME_SERVER {#PROFILE-HOME-SERVER}
```
public static final PidTagPropertyDescriptor PROFILE_HOME_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_HOME\_SERVER

### PROFILE_HOME_SERVER_ADDRS {#PROFILE-HOME-SERVER-ADDRS}
```
public static final PidTagPropertyDescriptor PROFILE_HOME_SERVER_ADDRS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_HOME\_SERVER\_ADDRS

### PROFILE_HOME_SERVER_DN {#PROFILE-HOME-SERVER-DN}
```
public static final PidTagPropertyDescriptor PROFILE_HOME_SERVER_DN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_HOME\_SERVER\_DN

### PROFILE_MAILBOX {#PROFILE-MAILBOX}
```
public static final PidTagPropertyDescriptor PROFILE_MAILBOX
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_MAILBOX

### PROFILE_MAX_RESTRICT {#PROFILE-MAX-RESTRICT}
```
public static final PidTagPropertyDescriptor PROFILE_MAX_RESTRICT
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_MAX\_RESTRICT

### PROFILE_MOAB {#PROFILE-MOAB}
```
public static final PidTagPropertyDescriptor PROFILE_MOAB
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_MOAB

### PROFILE_MOAB_GUID {#PROFILE-MOAB-GUID}
```
public static final PidTagPropertyDescriptor PROFILE_MOAB_GUID
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_MOAB\_GUID

### PROFILE_MOAB_SEQ {#PROFILE-MOAB-SEQ}
```
public static final PidTagPropertyDescriptor PROFILE_MOAB_SEQ
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_MOAB\_SEQ

### PROFILE_NAME {#PROFILE-NAME}
```
public static final PidTagPropertyDescriptor PROFILE_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_NAME

### PROFILE_OFFLINE_INFO {#PROFILE-OFFLINE-INFO}
```
public static final PidTagPropertyDescriptor PROFILE_OFFLINE_INFO
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_OFFLINE\_INFO

### PROFILE_OFFLINE_STORE_PATH {#PROFILE-OFFLINE-STORE-PATH}
```
public static final PidTagPropertyDescriptor PROFILE_OFFLINE_STORE_PATH
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_OFFLINE\_STORE\_PATH

### PROFILE_OPEN_FLAGS {#PROFILE-OPEN-FLAGS}
```
public static final PidTagPropertyDescriptor PROFILE_OPEN_FLAGS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_OPEN\_FLAGS

### PROFILE_OPTIONS_DATA {#PROFILE-OPTIONS-DATA}
```
public static final PidTagPropertyDescriptor PROFILE_OPTIONS_DATA
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_OPTIONS\_DATA

### PROFILE_SECURE_MAILBOX {#PROFILE-SECURE-MAILBOX}
```
public static final PidTagPropertyDescriptor PROFILE_SECURE_MAILBOX
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_SECURE\_MAILBOX

### PROFILE_SERVER {#PROFILE-SERVER}
```
public static final PidTagPropertyDescriptor PROFILE_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_SERVER

### PROFILE_SERVER_DN {#PROFILE-SERVER-DN}
```
public static final PidTagPropertyDescriptor PROFILE_SERVER_DN
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_SERVER\_DN

### PROFILE_TRANSPORT_FLAGS {#PROFILE-TRANSPORT-FLAGS}
```
public static final PidTagPropertyDescriptor PROFILE_TRANSPORT_FLAGS
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_TRANSPORT\_FLAGS

### PROFILE_TYPE {#PROFILE-TYPE}
```
public static final PidTagPropertyDescriptor PROFILE_TYPE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_TYPE

### PROFILE_UI_STATE {#PROFILE-UI-STATE}
```
public static final PidTagPropertyDescriptor PROFILE_UI_STATE
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_UI\_STATE

### PROFILE_UNRESOLVED_NAME {#PROFILE-UNRESOLVED-NAME}
```
public static final PidTagPropertyDescriptor PROFILE_UNRESOLVED_NAME
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_UNRESOLVED\_NAME

### PROFILE_UNRESOLVED_SERVER {#PROFILE-UNRESOLVED-SERVER}
```
public static final PidTagPropertyDescriptor PROFILE_UNRESOLVED_SERVER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_UNRESOLVED\_SERVER

### PROFILE_USER {#PROFILE-USER}
```
public static final PidTagPropertyDescriptor PROFILE_USER
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_USER

### PROFILE_VERSION {#PROFILE-VERSION}
```
public static final PidTagPropertyDescriptor PROFILE_VERSION
```


Microsoft® Exchange 定义此属性，该属性被 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_PROFILE\_VERSION

### PROHIBIT_RECEIVE_QUOTA {#PROHIBIT-RECEIVE-QUOTA}
```
public static final PidTagPropertyDescriptor PROHIBIT_RECEIVE_QUOTA
```


最大大小（以千字节为单位），用户在其邮箱中允许累计的容量，在此容量后将不再向其邮箱投递任何邮件。区域： Exchange Administrative 规范名称： PidTagProhibitReceiveQuota 备用名称： PR\_PROHIBIT\_RECEIVE\_QUOTA, ptagProhibitReceiveQuota

### PROHIBIT_SEND_QUOTA {#PROHIBIT-SEND-QUOTA}
```
public static final PidTagPropertyDescriptor PROHIBIT_SEND_QUOTA
```


最大大小（以千字节为单位），用户在其邮箱中允许累计的容量，在此容量后用户将无法再发送任何邮件。区域： ExchangeAdministrative 规范名称： PidTagProhibitSendQuota 备用名称： PR\_PROHIBIT\_SEND\_QUOTA, ptagProhibitSendQuota

### PROMPT_SEND_UPDATE {#PROMPT-SEND-UPDATE}
```
public static final PidLidPropertyDescriptor PROMPT_SEND_UPDATE
```


指示在收到时 Meeting Response 对象已过期。Area: Meeting Response Canonical name: PidLidPromptSendUpdate Alternate names: dispidPromptSendUpdate

### PROOF_OF_DELIVERY {#PROOF-OF-DELIVERY}
```
public static final PidTagPropertyDescriptor PROOF_OF_DELIVERY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROOF\_OF\_DELIVERY

### PROOF_OF_DELIVERY_REQUESTED {#PROOF-OF-DELIVERY-REQUESTED}
```
public static final PidTagPropertyDescriptor PROOF_OF_DELIVERY_REQUESTED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROOF\_OF\_DELIVERY\_REQUESTED

### PROOF_OF_SUBMISSION {#PROOF-OF-SUBMISSION}
```
public static final PidTagPropertyDescriptor PROOF_OF_SUBMISSION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROOF\_OF\_SUBMISSION

### PROOF_OF_SUBMISSION_REQUESTED {#PROOF-OF-SUBMISSION-REQUESTED}
```
public static final PidTagPropertyDescriptor PROOF_OF_SUBMISSION_REQUESTED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROOF\_OF\_SUBMISSION\_REQUESTED

### PROVIDER_DISPLAY {#PROVIDER-DISPLAY}
```
public static final PidTagPropertyDescriptor PROVIDER_DISPLAY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROVIDER\_DISPLAY

### PROVIDER_DLL_NAME {#PROVIDER-DLL-NAME}
```
public static final PidTagPropertyDescriptor PROVIDER_DLL_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROVIDER\_DLL\_NAME

### PROVIDER_ORDINAL {#PROVIDER-ORDINAL}
```
public static final PidTagPropertyDescriptor PROVIDER_ORDINAL
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROVIDER\_ORDINAL

### PROVIDER_SUBMIT_TIME {#PROVIDER-SUBMIT-TIME}
```
public static final PidTagPropertyDescriptor PROVIDER_SUBMIT_TIME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROVIDER\_SUBMIT\_TIME

### PROVIDER_UID {#PROVIDER-UID}
```
public static final PidTagPropertyDescriptor PROVIDER_UID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PROVIDER\_UID

### PST_ENCRYPTION {#PST-ENCRYPTION}
```
public static final PidTagPropertyDescriptor PST_ENCRYPTION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PST\_ENCRYPTION

### PST_PATH {#PST-PATH}
```
public static final PidTagPropertyDescriptor PST_PATH
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PST\_PATH

### PST_PW_SZ_OLD {#PST-PW-SZ-OLD}
```
public static final PidTagPropertyDescriptor PST_PW_SZ_OLD
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PST\_PW\_SZ\_OLD

### PST_REMEMBER_PW {#PST-REMEMBER-PW}
```
public static final PidTagPropertyDescriptor PST_REMEMBER_PW
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PST\_REMEMBER\_PW

### PUBLIC_FOLDER_ENTRYID {#PUBLIC-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor PUBLIC_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PUBLIC\_FOLDER\_ENTRYID

### PUBLISH_IN_ADDRESS_BOOK {#PUBLISH-IN-ADDRESS-BOOK}
```
public static final PidTagPropertyDescriptor PUBLISH_IN_ADDRESS_BOOK
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。Canonical name: Alternate names: PR\_PUBLISH\_IN\_ADDRESS\_BOOK

### PURPORTED_SENDER_DOMAIN {#PURPORTED-SENDER-DOMAIN}
```
public static final PidTagPropertyDescriptor PURPORTED_SENDER_DOMAIN
```


包含负责传输当前消息的域。Area: TransportEnvelope Canonical name: PidTagPurportedSenderDomain Alternate names: PR\_PURPORTED\_SENDER\_DOMAIN

### QUARANTINE_ORIGINAL_SENDER {#QUARANTINE-ORIGINAL-SENDER}
```
public static final PidNamePropertyDescriptor QUARANTINE_ORIGINAL_SENDER
```


指定消息的原始发送者。Area: Common Canonical name: PidNameQuarantineOriginalSender Alternate names:

### RADIO_TELEPHONE_NUMBER {#RADIO-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor RADIO_TELEPHONE_NUMBER
```


包含邮件用户的无线电话号码。Area: MapiMailUser Canonical name: PidTagRadioTelephoneNumber Alternate names: PR\_RADIO\_TELEPHONE\_NUMBER, PR\_RADIO\_TELEPHONE\_NUMBER\_A, PR\_RADIO\_TELEPHONE\_NUMBER\_W

### READ {#READ}
```
public static final PidTagPropertyDescriptor READ
```


指示消息是否已被阅读。Area: MapiNonTransmittable Property set Canonical name: PidTagRead Alternate names: PR\_READ, ptagRead, urn:schemas:httpmail:read

### READ_RECEIPT_ADDRESS_TYPE {#READ-RECEIPT-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_ADDRESS_TYPE
```


包含收取已读回执的最终用户的地址类型。Area: Transport Envelope Canonical name: PidTagReadReceiptAddressType Alternate names: ptagReadReceiptAddrType, ReadReceiptAddrType

### READ_RECEIPT_EMAIL_ADDRESS {#READ-RECEIPT-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_EMAIL_ADDRESS
```


包含收取已读回执的最终用户的电子邮件地址。Area: Transport Envelope Canonical name: PidTagReadReceiptEmailAddress Alternate names: ptagReadReceiptEmailAddr, ReadReceiptEmailAddress

### READ_RECEIPT_ENTRY_ID {#READ-RECEIPT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_ENTRY_ID
```


包含地址簿的 EntryID。Area: MapiEnvelope Canonical name: PidTagReadReceiptEntryId Alternate names: PR\_READ\_RECEIPT\_ENTRYID, ptagReadReceiptEntryId

### READ_RECEIPT_NAME {#READ-RECEIPT-NAME}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_NAME
```


包含收取已读回执的最终用户的显示名称。Area: Transport Envelope Canonical name: PidTagReadReceiptName Alternate names: ptagReadReceiptDisplayName, ReadReceiptDisplayName

### READ_RECEIPT_REQUESTED {#READ-RECEIPT-REQUESTED}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_REQUESTED
```


指定当此电子邮件被阅读或打开时，发件人是否请求所有收件人发送已读回执。Area: Email Canonical name: PidTagReadReceiptRequested Alternate names: PR\_READ\_RECEIPT\_REQUESTED, ptagReadReceiptRequested,

### READ_RECEIPT_SEARCH_KEY {#READ-RECEIPT-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_SEARCH_KEY
```


包含地址簿搜索键。区域：MapiEnvelope 标准名称：PidTagReadReceiptSearchKey 替代名称：PR\_READ\_RECEIPT\_SEARCH\_KEY, ptagReadReceiptSearchKey

### READ_RECEIPT_SMTP_ADDRESS {#READ-RECEIPT-SMTP-ADDRESS}
```
public static final PidTagPropertyDescriptor READ_RECEIPT_SMTP_ADDRESS
```


包含收取已读回执的用户的 SMTP 电子邮件地址。区域：Mail 标准名称：PidTagReadReceiptSmtpAddress 替代名称：ptagRecipientReadReceiptSmtpAddress

### RECEIPT_TIME {#RECEIPT-TIME}
```
public static final PidTagPropertyDescriptor RECEIPT_TIME
```


包含消息处置通知的发送时间，如 [RFC3798] 中所指定。区域：Email 标准名称：PidTagReceiptTime 替代名称：PR\_RECEIPT\_TIME, ptagReceiptTime

### RECEIVED_BY_ADDRESS_TYPE {#RECEIVED-BY-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor RECEIVED_BY_ADDRESS_TYPE
```


包含电子邮件接收者的电子邮件地址类型。区域：MapiEnvelope 标准名称：PidTagReceivedByAddressType 替代名称：PR\_RECEIVED\_BY\_ADDRTYPE, PR\_RECEIVED\_BY\_ADDRTYPE\_A, ptagReceivedByAddrType, PR\_RECEIVED\_BY\_ADDRTYPE\_W

### RECEIVED_BY_EMAIL_ADDRESS {#RECEIVED-BY-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor RECEIVED_BY_EMAIL_ADDRESS
```


包含电子邮件接收者的电子邮件地址。区域：Address Properties 标准名称：PidTagReceivedByEmailAddress 替代名称：PR\_RECEIVED\_BY\_EMAIL\_ADDRESS, PR\_RECEIVED\_BY\_EMAIL\_ADDRESS\_A, PR\_RECEIVED\_BY\_EMAIL\_ADDRESS\_W

### RECEIVED_BY_ENTRY_ID {#RECEIVED-BY-ENTRY-ID}
```
public static final PidTagPropertyDescriptor RECEIVED_BY_ENTRY_ID
```


包含接收 Email 对象的邮箱的地址簿 EntryID。区域：Address Properties 标准名称：PidTagReceivedByEntryId 替代名称：PR\_RECEIVED\_BY\_ENTRYID

### RECEIVED_BY_NAME {#RECEIVED-BY-NAME}
```
public static final PidTagPropertyDescriptor RECEIVED_BY_NAME
```


包含电子邮件接收者的显示名称。区域：Address Properties 标准名称：PidTagReceivedByName 替代名称：PR\_RECEIVED\_BY\_NAME, PR\_RECEIVED\_BY\_NAME\_A, PR\_RECEIVED\_BY\_NAME\_W

### RECEIVED_BY_SEARCH_KEY {#RECEIVED-BY-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor RECEIVED_BY_SEARCH_KEY
```


标识包含二进制可比较键的地址簿搜索键，该键用于在搜索时识别关联对象。区域：Address Properties 标准名称：PidTagReceivedBySearchKey 替代名称：PR\_RECEIVED\_BY\_SEARCH\_KEY

### RECEIVED_BY_SMTP_ADDRESS {#RECEIVED-BY-SMTP-ADDRESS}
```
public static final PidTagPropertyDescriptor RECEIVED_BY_SMTP_ADDRESS
```


包含电子邮件接收者的 SMTP 电子邮件地址。区域：Mail 标准名称：PidTagReceivedBySmtpAddress 替代名称：ptagRecipientRcvdBySmtpAddress

### RECEIVED_REPRESENTING_ADDRESS_TYPE {#RECEIVED-REPRESENTING-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor RECEIVED_REPRESENTING_ADDRESS_TYPE
```


包含由接收邮箱所有者代表的最终用户的电子邮件地址类型。区域：Address Properties 标准名称：PidTagReceivedRepresentingAddressType 替代名称：PR\_RCVD\_REPRESENTING\_ADDRTYPE, PR\_RCVD\_REPRESENTING\_ADDRTYPE\_A, ptagRcvdRepresentingAddrType, PR\_RCVD\_REPRESENTING\_ADDRTYPE\_W

### RECEIVED_REPRESENTING_EMAIL_ADDRESS {#RECEIVED-REPRESENTING-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor RECEIVED_REPRESENTING_EMAIL_ADDRESS
```


包含由接收邮箱所有者代表的最终用户的电子邮件地址。区域：Address Properties 标准名称：PidTagReceivedRepresentingEmailAddress 替代名称：PR\_RCVD\_REPRESENTING\_EMAIL\_ADDRESS, PR\_RCVD\_REPRESENTING\_EMAIL\_ADDRESS\_A, PR\_RCVD\_REPRESENTING\_EMAIL\_ADDRESS\_W

### RECEIVED_REPRESENTING_ENTRY_ID {#RECEIVED-REPRESENTING-ENTRY-ID}
```
public static final PidTagPropertyDescriptor RECEIVED_REPRESENTING_ENTRY_ID
```


包含标识由接收邮箱所有者代表的最终用户的地址簿 EntryID。区域：Address Properties 标准名称：PidTagReceivedRepresentingEntryId 替代名称：PR\_RCVD\_REPRESENTING\_ENTRYID, ptagRcvdRepresentingEntryId

### RECEIVED_REPRESENTING_NAME {#RECEIVED-REPRESENTING-NAME}
```
public static final PidTagPropertyDescriptor RECEIVED_REPRESENTING_NAME
```


包含由接收邮箱所有者代表的最终用户的显示名称。区域：Address Properties 标准名称：PidTagReceivedRepresentingName 替代名称：PR\_RCVD\_REPRESENTING\_NAME, PR\_RCVD\_REPRESENTING\_NAME\_A, ptagRcvdRepresentingName, PR\_RCVD\_REPRESENTING\_NAME\_W

### RECEIVED_REPRESENTING_SEARCH_KEY {#RECEIVED-REPRESENTING-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor RECEIVED_REPRESENTING_SEARCH_KEY
```


标识包含由接收邮箱所有者代表的最终用户的二进制可比较键的地址簿搜索键。区域：Address Properties 标准名称：PidTagReceivedRepresentingSearchKey 替代名称：PR\_RCVD\_REPRESENTING\_SEARCH\_KEY, ptagRcvdRepresentingSearchKey

### RECEIVED_REPRESENTING_SMTP_ADDRESS {#RECEIVED-REPRESENTING-SMTP-ADDRESS}
```
public static final PidTagPropertyDescriptor RECEIVED_REPRESENTING_SMTP_ADDRESS
```


包含由接收邮箱所有者代表的用户的 SMTP 电子邮件地址。区域：Mail 标准名称：PidTagReceivedRepresentingSmtpAddress 替代名称：ptagRecipientRcvdRepresentingSmtpAddress

### RECEIVE_FOLDER_SETTINGS {#RECEIVE-FOLDER-SETTINGS}
```
public static final PidTagPropertyDescriptor RECEIVE_FOLDER_SETTINGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_RECEIVE\_FOLDER\_SETTINGS

### RECIPIENT_CERTIFICATE {#RECIPIENT-CERTIFICATE}
```
public static final PidTagPropertyDescriptor RECIPIENT_CERTIFICATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_RECIPIENT\_CERTIFICATE

### RECIPIENT_DISPLAY_NAME {#RECIPIENT-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor RECIPIENT_DISPLAY_NAME
```


指定收件人的显示名称。区域：TransportRecipient 标准名称：PidTagRecipientDisplayName 替代名称：PR\_RECIPIENT\_DISPLAY\_NAME, PR\_RECIPIENT\_DISPLAY\_NAME\_W

### RECIPIENT_ENTRY_ID {#RECIPIENT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor RECIPIENT_ENTRY_ID
```


标识指定收件人的地址簿对象。区域：ID Properties 标准名称：PidTagRecipientEntryId 替代名称：PR\_RECIPIENT\_ENTRYID, ptagRecipientEntryId

### RECIPIENT_FLAGS {#RECIPIENT-FLAGS}
```
public static final PidTagPropertyDescriptor RECIPIENT_FLAGS
```


指定描述收件人状态的位字段。区域：TransportRecipient 标准名称：PidTagRecipientFlags 替代名称：PR\_RECIPIENT\_FLAGS

### RECIPIENT_NUMBER {#RECIPIENT-NUMBER}
```
public static final PidTagPropertyDescriptor RECIPIENT_NUMBER
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_RECIPIENT\_NUMBER

### RECIPIENT_NUMBER_FOR_ADVICE {#RECIPIENT-NUMBER-FOR-ADVICE}
```
public static final PidTagPropertyDescriptor RECIPIENT_NUMBER_FOR_ADVICE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_RECIPIENT\_NUMBER\_FOR\_ADVICE

### RECIPIENT_ON_ASSOC_MSG_COUNT {#RECIPIENT-ON-ASSOC-MSG-COUNT}
```
public static final PidTagPropertyDescriptor RECIPIENT_ON_ASSOC_MSG_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_RECIPIENT\_ON\_ASSOC\_MSG\_COUNT

### RECIPIENT_ON_NORMAL_MSG_COUNT {#RECIPIENT-ON-NORMAL-MSG-COUNT}
```
public static final PidTagPropertyDescriptor RECIPIENT_ON_NORMAL_MSG_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_RECIPIENT\_ON\_NORMAL\_MSG\_COUNT

### RECIPIENT_ORDER {#RECIPIENT-ORDER}
```
public static final PidTagPropertyDescriptor RECIPIENT_ORDER
```


指定当前收件人在收件人表中的位置。区域：TransportRecipient 标准名称：PidTagRecipientOrder 替代名称：PR\_RECIPIENT\_ORDER, ptagRecipientOrder

### RECIPIENT_PROPOSED {#RECIPIENT-PROPOSED}
```
public static final PidTagPropertyDescriptor RECIPIENT_PROPOSED
```


指示与会者提出了新的日期和/或时间。 Area: TransportRecipient Canonical name: PidTagRecipientProposed Alternate names: PR\_RECIPIENT\_PROPOSED, ptagRecipientProposed

### RECIPIENT_PROPOSED_END_TIME {#RECIPIENT-PROPOSED-END-TIME}
```
public static final PidTagPropertyDescriptor RECIPIENT_PROPOSED_END_TIME
```


指示与会者在反提议中请求的会议结束时间。 Area: TransportRecipient Canonical name: PidTagRecipientProposedEndTime Alternate names: PR\_RECIPIENT\_PROPOSEDENDTIME, ptagRecipientProposedEndTime

### RECIPIENT_PROPOSED_START_TIME {#RECIPIENT-PROPOSED-START-TIME}
```
public static final PidTagPropertyDescriptor RECIPIENT_PROPOSED_START_TIME
```


指示与会者在反提议中请求的会议开始时间。 Area: TransportRecipient Canonical name: PidTagRecipientProposedStartTime Alternate names: PR\_RECIPIENT\_PROPOSEDSTARTTIME, ptagRecipientProposedStartTime

### RECIPIENT_REASSIGNMENT_PROHIBITED {#RECIPIENT-REASSIGNMENT-PROHIBITED}
```
public static final PidTagPropertyDescriptor RECIPIENT_REASSIGNMENT_PROHIBITED
```


指定在转发电子邮件时是否禁止为该邮件添加额外或不同的收件人。 Area: MapiEnvelope Canonical name: PidTagRecipientReassignmentProhibited Alternate names: PR\_RECIPIENT\_REASSIGNMENT\_PROHIBITED, ptagRecipientReassignmentProhibited

### RECIPIENT_STATUS {#RECIPIENT-STATUS}
```
public static final PidTagPropertyDescriptor RECIPIENT_STATUS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_RECIPIENT\_STATUS

### RECIPIENT_TRACK_STATUS {#RECIPIENT-TRACK-STATUS}
```
public static final PidTagPropertyDescriptor RECIPIENT_TRACK_STATUS
```


指示与会者返回的响应状态。 Area: TransportRecipient Canonical name: PidTagRecipientTrackStatus Alternate names: PR\_RECIPIENT\_TRACKSTATUS, ptagRecipientTrackStatus

### RECIPIENT_TRACK_STATUS_TIME {#RECIPIENT-TRACK-STATUS-TIME}
```
public static final PidTagPropertyDescriptor RECIPIENT_TRACK_STATUS_TIME
```


指示与会者作出响应的日期和时间。 Area: TransportRecipient Canonical name: PidTagRecipientTrackStatusTime Alternate names: PR\_RECIPIENT\_TRACKSTATUS\_TIME, ptagRecipientTrackStatusTime

### RECIPIENT_TYPE {#RECIPIENT-TYPE}
```
public static final PidTagPropertyDescriptor RECIPIENT_TYPE
```


表示消息中收件人的收件人类型。 Area: MapiRecipient Canonical name: PidTagRecipientType Alternate names: PR\_RECIPIENT\_TYPE, ptagRecipientType

### RECORD_KEY {#RECORD-KEY}
```
public static final PidTagPropertyDescriptor RECORD_KEY
```


包含特定对象的唯一二进制可比较标识符。 Area: ID Properties Canonical name: PidTagRecordKey Alternate names: PR\_RECORD\_KEY, ptagRecordKey

### RECURRENCE_DURATION {#RECURRENCE-DURATION}
```
public static final PidLidPropertyDescriptor RECURRENCE_DURATION
```


标识约会或会议的时长（以分钟为单位）。 Area: Calendar Canonical name: PidLidRecurrenceDuration Alternate names:

### RECURRENCE_PATTERN {#RECURRENCE-PATTERN}
```
public static final PidLidPropertyDescriptor RECURRENCE_PATTERN
```


指定日历对象的重复模式的描述。 Area: Calendar Canonical name: PidLidRecurrencePattern Alternate names: dispidRecurPattern

### RECURRENCE_TYPE {#RECURRENCE-TYPE}
```
public static final PidLidPropertyDescriptor RECURRENCE_TYPE
```


指定循环系列的重复类型。 Area: Calendar Canonical name: PidLidRecurrenceType Alternate names: dispidRecurType

### RECURRING {#RECURRING}
```
public static final PidLidPropertyDescriptor RECURRING
```


指定对象是否表示一个循环系列。 Area: Calendar Canonical name: PidLidRecurring Alternate names: dispidRecurring

### REDIRECTION_HISTORY {#REDIRECTION-HISTORY}
```
public static final PidTagPropertyDescriptor REDIRECTION_HISTORY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_REDIRECTION\_HISTORY

### REFERENCE_ENTRY_ID {#REFERENCE-ENTRY-ID}
```
public static final PidLidPropertyDescriptor REFERENCE_ENTRY_ID
```


指定 Contact 对象的 EntryID 值，除非该 Contact 对象是早期原件的副本。 Area: Contact Properties Canonical name: PidLidReferenceEntryId Alternate names: dispidReferenceEID

### REFERRED_BY_NAME {#REFERRED-BY-NAME}
```
public static final PidTagPropertyDescriptor REFERRED_BY_NAME
```


包含邮件用户的推荐人名称。 Area: MapiMailUser Canonical name: PidTagReferredByName Alternate names: PR\_REFERRED\_BY\_NAME, PR\_REFERRED\_BY\_NAME\_A, PR\_REFERRED\_BY\_NAME\_W

### REGISTERED_MAIL_TYPE {#REGISTERED-MAIL-TYPE}
```
public static final PidTagPropertyDescriptor REGISTERED_MAIL_TYPE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_REGISTERED\_MAIL\_TYPE

### RELATED_IPMS {#RELATED-IPMS}
```
public static final PidTagPropertyDescriptor RELATED_IPMS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_RELATED\_IPMS

### REMINDERS_ONLINE_ENTRY_ID {#REMINDERS-ONLINE-ENTRY-ID}
```
public static final PidTagPropertyDescriptor REMINDERS_ONLINE_ENTRY_ID
```


包含提醒文件夹的 EntryID。 Area: MapiContainer Canonical name: PidTagRemindersOnlineEntryId Alternate names: PR\_REM\_ONLINE\_ENTRYID, ptagRemOnlineEntryId

### REMINDER_DELTA {#REMINDER-DELTA}
```
public static final PidLidPropertyDescriptor REMINDER_DELTA
```


指定提醒首次逾期时间与日历对象开始时间之间的间隔（以分钟为单位）。 Area: Reminders Canonical name: PidLidReminderDelta Alternate names: dispidReminderDelta, http://schemas.microsoft.com/mapi/reminderdelta

### REMINDER_FILE_PARAMETER {#REMINDER-FILE-PARAMETER}
```
public static final PidLidPropertyDescriptor REMINDER_FILE_PARAMETER
```


指定当该对象的提醒逾期时客户端要播放的声音文件名。 Area: Reminders Canonical name: PidLidReminderFileParameter Alternate names: dispidReminderFileParam

### REMINDER_OVERRIDE {#REMINDER-OVERRIDE}
```
public static final PidLidPropertyDescriptor REMINDER_OVERRIDE
```


指定客户端是遵循属性的当前值（第 2.219 节），还是使用这些属性的默认值。 Area: Reminders Canonical name: PidLidReminderOverride Alternate names: dispidReminderOverride

### REMINDER_PLAY_SOUND {#REMINDER-PLAY-SOUND}
```
public static final PidLidPropertyDescriptor REMINDER_PLAY_SOUND
```


指定当提醒逾期时客户端是否播放声音。 Area: Reminders Canonical name: PidLidReminderPlaySound Alternate names: dispidReminderPlaySound

### REMINDER_SET {#REMINDER-SET}
```
public static final PidLidPropertyDescriptor REMINDER_SET
```


指定对象上是否设置了提醒。 Area: Reminders Canonical name: PidLidReminderSet Alternate names: dispidReminderSet

### REMINDER_SIGNAL_TIME {#REMINDER-SIGNAL-TIME}
```
public static final PidLidPropertyDescriptor REMINDER_SIGNAL_TIME
```


指定提醒从待处理转为逾期的时间点。 Area: Reminders Canonical name: PidLidReminderSignalTime Alternate names: dispidReminderNextTime

### REMINDER_TIME {#REMINDER-TIME}
```
public static final PidLidPropertyDescriptor REMINDER_TIME
```


指定非日历对象的初始信号时间。区域: Reminders 规范名称: PidLidReminderTime 别名: dispidReminderTime

### REMINDER_TIME_DATE {#REMINDER-TIME-DATE}
```
public static final PidLidPropertyDescriptor REMINDER_TIME_DATE
```


指示约会或会议的提醒时间和日期。区域: Reminders 规范名称: PidLidReminderTimeDate 别名: dispidReminderTimeDate

### REMINDER_TIME_TIME {#REMINDER-TIME-TIME}
```
public static final PidLidPropertyDescriptor REMINDER_TIME_TIME
```


指示约会或会议的提醒时间。区域: Reminders 规范名称: PidLidReminderTimeTime 别名: dispidReminderTimeTime

### REMINDER_TYPE {#REMINDER-TYPE}
```
public static final PidLidPropertyDescriptor REMINDER_TYPE
```


此属性未设置，若设置则会被忽略。区域: Reminders 规范名称: PidLidReminderType 别名: dispidReminderType, http://schemas.microsoft.com/mapi/remindertype

### REMOTE_MESSAGE_TRANSFER_AGENT {#REMOTE-MESSAGE-TRANSFER-AGENT}
```
public static final PidTagPropertyDescriptor REMOTE_MESSAGE_TRANSFER_AGENT
```


包含远程 MTA 字段的值，用于投递状态通知，如 [RFC3464] 所述。区域: Email 规范名称: PidTagRemoteMessageTransferAgent 别名: PR\_DSN\_REMOTE\_MTA, ptagDsnRemoteMta

### REMOTE_PROGRESS {#REMOTE-PROGRESS}
```
public static final PidTagPropertyDescriptor REMOTE_PROGRESS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REMOTE\_PROGRESS

### REMOTE_PROGRESS_TEXT {#REMOTE-PROGRESS-TEXT}
```
public static final PidTagPropertyDescriptor REMOTE_PROGRESS_TEXT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REMOTE\_PROGRESS\_TEXT

### REMOTE_STATUS {#REMOTE-STATUS}
```
public static final PidLidPropertyDescriptor REMOTE_STATUS
```


指示日历项的远程状态。区域: Run-time configuration 规范名称: PidLidRemoteStatus 别名: dispidRemoteStatus

### REMOTE_VALIDATE_OK {#REMOTE-VALIDATE-OK}
```
public static final PidTagPropertyDescriptor REMOTE_VALIDATE_OK
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REMOTE\_VALIDATE\_OK

### RENDERING_POSITION {#RENDERING-POSITION}
```
public static final PidTagPropertyDescriptor RENDERING_POSITION
```


表示在主消息文本中呈现附件时使用的偏移量（以渲染字符计）。区域: MapiAttachment 规范名称: PidTagRenderingPosition 别名: PR\_RENDERING\_POSITION, ptagRenderingPosition

### REPLICATION_ALWAYS_INTERVAL {#REPLICATION-ALWAYS-INTERVAL}
```
public static final PidTagPropertyDescriptor REPLICATION_ALWAYS_INTERVAL
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICATION\_ALWAYS\_INTERVAL

### REPLICATION_MESSAGE_PRIORITY {#REPLICATION-MESSAGE-PRIORITY}
```
public static final PidTagPropertyDescriptor REPLICATION_MESSAGE_PRIORITY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICATION\_MESSAGE\_PRIORITY

### REPLICATION_MSG_SIZE {#REPLICATION-MSG-SIZE}
```
public static final PidTagPropertyDescriptor REPLICATION_MSG_SIZE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICATION\_MSG\_SIZE

### REPLICATION_SCHEDULE {#REPLICATION-SCHEDULE}
```
public static final PidTagPropertyDescriptor REPLICATION_SCHEDULE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICATION\_SCHEDULE

### REPLICATION_STYLE {#REPLICATION-STYLE}
```
public static final PidTagPropertyDescriptor REPLICATION_STYLE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICATION\_STYLE

### REPLICA_LIST {#REPLICA-LIST}
```
public static final PidTagPropertyDescriptor REPLICA_LIST
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICA\_LIST

### REPLICA_SERVER {#REPLICA-SERVER}
```
public static final PidTagPropertyDescriptor REPLICA_SERVER
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICA\_SERVER

### REPLICA_VERSION {#REPLICA-VERSION}
```
public static final PidTagPropertyDescriptor REPLICA_VERSION
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLICA\_VERSION

### REPLY_RECIPIENT_ENTRIES {#REPLY-RECIPIENT-ENTRIES}
```
public static final PidTagPropertyDescriptor REPLY_RECIPIENT_ENTRIES
```


标识用于接收回复的收件人的地址簿 EntryID 的 FlatEntryList 结构（[MS-OXCDATA] 第 2.3.3 节）。区域: MapiEnvelope 规范名称: PidTagReplyRecipientEntries 别名: PR\_REPLY\_RECIPIENT\_ENTRIES, ptagReplyRecipientEntries,

### REPLY_RECIPIENT_NAMES {#REPLY-RECIPIENT-NAMES}
```
public static final PidTagPropertyDescriptor REPLY_RECIPIENT_NAMES
```


包含接收回复的收件人的显示名称列表。区域: MapiEnvelope 规范名称: PidTagReplyRecipientNames 别名: PR\_REPLY\_RECIPIENT\_NAMES, PR\_REPLY\_RECIPIENT\_NAMES\_A, ptagReplyRecipientNames, PR\_REPLY\_RECIPIENT\_NAMES\_W

### REPLY_RECIPIENT_SMTP_PROXIES {#REPLY-RECIPIENT-SMTP-PROXIES}
```
public static final PidTagPropertyDescriptor REPLY_RECIPIENT_SMTP_PROXIES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPLY\_RECIPIENT\_SMTP\_PROXIES

### REPLY_REQUESTED {#REPLY-REQUESTED}
```
public static final PidTagPropertyDescriptor REPLY_REQUESTED
```


指示是否请求对消息对象进行回复。区域: MapiRecipient 规范名称: PidTagReplyRequested 别名: PR\_REPLY\_REQUESTED, ptagReplyRequested

### REPLY_TEMPLATE_ID {#REPLY-TEMPLATE-ID}
```
public static final PidTagPropertyDescriptor REPLY_TEMPLATE_ID
```


包含指向回复模板的 GUID 值。区域: Rules 规范名称: PidTagReplyTemplateId 别名: PR\_REPLY\_TEMPLATE\_ID, ptagReplyTemplateId

### REPLY_TIME {#REPLY-TIME}
```
public static final PidTagPropertyDescriptor REPLY_TIME
```


指定发送者为关联工作项设定的截止时间（UTC）。区域: MapiEnvelope 规范名称: PidTagReplyTime 别名: PR\_REPLY\_TIME, urn:schemas:httpmail:reply-by,

### REPORTING_DL_NAME {#REPORTING-DL-NAME}
```
public static final PidTagPropertyDescriptor REPORTING_DL_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称: 别名: PR\_REPORTING\_DL\_NAME

### REPORTING_MESSAGE_TRANSFER_AGENT {#REPORTING-MESSAGE-TRANSFER-AGENT}
```
public static final PidTagPropertyDescriptor REPORTING_MESSAGE_TRANSFER_AGENT
```


包含交付状态通知中 Reporting-MTA 字段的值，如 [RFC3464] 中所指定。区域：电子邮件 标准名称：PidTagReportingMessageTransferAgent 替代名称：ptagDsnReportingMta

### REPORTING_MTA_CERTIFICATE {#REPORTING-MTA-CERTIFICATE}
```
public static final PidTagPropertyDescriptor REPORTING_MTA_CERTIFICATE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_REPORTING\\_MTA\\_CERTIFICATE

### REPORT_DESTINATION_ENTRYID {#REPORT-DESTINATION-ENTRYID}
```
public static final PidTagPropertyDescriptor REPORT_DESTINATION_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_REPORT\\_DESTINATION\\_ENTRYID

### REPORT_DESTINATION_NAME {#REPORT-DESTINATION-NAME}
```
public static final PidTagPropertyDescriptor REPORT_DESTINATION_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_REPORT\\_DESTINATION\\_NAME

### REPORT_DISPOSITION {#REPORT-DISPOSITION}
```
public static final PidTagPropertyDescriptor REPORT_DISPOSITION
```


包含一个字符串，指示原始消息是已显示给用户还是已删除（仅报告消息）。区域：电子邮件 标准名称：PidTagReportDisposition 替代名称：PR\\_REPORT\\_DISPOSITION\\_W

### REPORT_DISPOSITION_MODE {#REPORT-DISPOSITION-MODE}
```
public static final PidTagPropertyDescriptor REPORT_DISPOSITION_MODE
```


包含客户端代表用户执行的操作描述（仅报告消息）。区域：电子邮件 标准名称：PidTagReportDispositionMode 替代名称：PR\\_REPORT\\_DISPOSITION\\_MODE\\_W

### REPORT_ENTRY_ID {#REPORT-ENTRY-ID}
```
public static final PidTagPropertyDescriptor REPORT_ENTRY_ID
```


指定一个条目 ID，用于标识生成报告消息的应用程序。区域：MapiEnvelope 标准名称：PidTagReportEntryId 替代名称：PR\\_REPORT\\_ENTRYID, ptagReportEntryId

### REPORT_NAME {#REPORT-NAME}
```
public static final PidTagPropertyDescriptor REPORT_NAME
```


包含生成报告消息的实体（通常是服务器代理）的显示名称。区域：MapiEnvelope 标准名称：PidTagReportName 替代名称：PR\\_REPORT\\_NAME, PR\\_REPORT\\_NAME\\_A, PR\\_REPORT\\_NAME\\_W

### REPORT_SEARCH_KEY {#REPORT-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor REPORT_SEARCH_KEY
```


包含表示生成报告消息的实体（通常是服务器代理）的地址簿搜索键。区域：MapiEnvelope 标准名称：PidTagReportSearchKey 替代名称：PR\\_REPORT\\_SEARCH\\_KEY, ptagReportSearchKey

### REPORT_TAG {#REPORT-TAG}
```
public static final PidTagPropertyDescriptor REPORT_TAG
```


包含用于关联报告和原始消息的数据。区域：MapiEnvelope 标准名称：PidTagReportTag 替代名称：PR\\_REPORT\\_TAG, ptagReportTag

### REPORT_TEXT {#REPORT-TEXT}
```
public static final PidTagPropertyDescriptor REPORT_TEXT
```


包含报告消息的可选文本。区域：MapiMessage 标准名称：PidTagReportText 替代名称：PR\\_REPORT\\_TEXT, PR\\_REPORT\\_TEXT\\_A, ptagReportText, PR\\_REPORT\\_TEXT\\_W

### REPORT_TIME {#REPORT-TIME}
```
public static final PidTagPropertyDescriptor REPORT_TIME
```


指示由 PidTagJunkIncludeContacts 属性（第 2.749 节）控制的联系人列表上次更新的时间。区域：MapiEnvelope 属性集 标准名称：PidTagReportTime 替代名称：PR\\_REPORT\\_TIME, ptagReportTime,

### REQUESTED_DELIVERY_METHOD {#REQUESTED-DELIVERY-METHOD}
```
public static final PidTagPropertyDescriptor REQUESTED_DELIVERY_METHOD
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_REQUESTED\\_DELIVERY\\_METHOD

### REQUIRED_ATTENDEES {#REQUIRED-ATTENDEES}
```
public static final PidLidPropertyDescriptor REQUIRED_ATTENDEES
```


标识约会或会议的必需与会者。区域：会议 标准名称：PidLidRequiredAttendees 替代名称：LID\\_REQUIRED\\_ATTENDEES

### RESOLVE_METHOD {#RESOLVE-METHOD}
```
public static final PidTagPropertyDescriptor RESOLVE_METHOD
```


指定如何解决与该消息的任何冲突。区域：MapiStatus 标准名称：PidTagResolveMethod 替代名称：PR\\_RESOLVE\\_METHOD, ptagResolveMethod

### RESOURCE_ATTENDEES {#RESOURCE-ATTENDEES}
```
public static final PidLidPropertyDescriptor RESOURCE_ATTENDEES
```


标识约会或会议的资源与会者。区域：会议 标准名称：PidLidResourceAttendees 替代名称：LID\\_RESOURCE\\_ATTENDEES

### RESOURCE_FLAGS {#RESOURCE-FLAGS}
```
public static final PidTagPropertyDescriptor RESOURCE_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_RESOURCE\\_FLAGS

### RESOURCE_METHODS {#RESOURCE-METHODS}
```
public static final PidTagPropertyDescriptor RESOURCE_METHODS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_RESOURCE\\_METHODS

### RESOURCE_PATH {#RESOURCE-PATH}
```
public static final PidTagPropertyDescriptor RESOURCE_PATH
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_RESOURCE\\_PATH

### RESOURCE_TYPE {#RESOURCE-TYPE}
```
public static final PidTagPropertyDescriptor RESOURCE_TYPE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_RESOURCE\\_TYPE

### RESPONSE_REQUESTED {#RESPONSE-REQUESTED}
```
public static final PidTagPropertyDescriptor RESPONSE_REQUESTED
```


指示是否请求对 Message 对象作出响应。区域：MapiEnvelope 属性集 标准名称：PidTagResponseRequested 替代名称：PR\\_RESPONSE\\_REQUESTED, urn:schemas:calendar:responserequested,

### RESPONSE_STATUS {#RESPONSE-STATUS}
```
public static final PidLidPropertyDescriptor RESPONSE_STATUS
```


指定与会者的响应状态。区域：会议 标准名称：PidLidResponseStatus 替代名称：dispidResponseStatus

### RESPONSIBILITY {#RESPONSIBILITY}
```
public static final PidTagPropertyDescriptor RESPONSIBILITY
```


指定另一个邮件代理是否已确保消息将被投递。区域：MapiNonTransmittable 标准名称：PidTagResponsibility 替代名称：PR\\_RESPONSIBILITY, ptagResponsibility

### RESTRICTION_COUNT {#RESTRICTION-COUNT}
```
public static final PidTagPropertyDescriptor RESTRICTION_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_RESTRICTION\\_COUNT

### RETENTION_AGE_LIMIT {#RETENTION-AGE-LIMIT}
```
public static final PidTagPropertyDescriptor RETENTION_AGE_LIMIT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\\_RETENTION\\_AGE\\_LIMIT

### RETENTION_DATE {#RETENTION-DATE}
```
public static final PidTagPropertyDescriptor RETENTION_DATE
```


指定服务器在 UTC 时间中，消息对象过期的日期。区域：Archive 标准名称：PidTagRetentionDate 替代名称：PR\_RETENTION\_DATE, ptagRetentionDate

### RETENTION_FLAGS {#RETENTION-FLAGS}
```
public static final PidTagPropertyDescriptor RETENTION_FLAGS
```


包含指定项目保留标签或存档标签状态或性质的标志。区域：Archive 标准名称：PidTagRetentionFlags 替代名称：PR\_RETENTION\_FLAGS, ptagRetentionFlags

### RETENTION_PERIOD {#RETENTION-PERIOD}
```
public static final PidTagPropertyDescriptor RETENTION_PERIOD
```


指定消息对象可以保持未存档的天数。区域：Archive 标准名称：PidTagRetentionPeriod 替代名称：PR\_RETENTION\_PERIOD, ptagRetentionPeriod

### RETURNED_IPM {#RETURNED-IPM}
```
public static final PidTagPropertyDescriptor RETURNED_IPM
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RETURNED\_IPM

### REVISION_NUMBER {#REVISION-NUMBER}
```
public static final PidNamePropertyDescriptor REVISION_NUMBER
```


指定附加到 Document 对象的文件的修订号。区域：Common 标准名称：PidNameRevisionNumber 替代名称：urn:schemas-microsoft-com:office:office\#Revision

### RIGHTS {#RIGHTS}
```
public static final PidTagPropertyDescriptor RIGHTS
```


指定用户的文件夹权限。区域：ExchangeFolder 标准名称：PidTagRights 替代名称：PR\_RIGHTS, ptagRights

### RIGHTS_MANAGEMENT_LICENSE {#RIGHTS-MANAGEMENT-LICENSE}
```
public static final PidNamePropertyDescriptor RIGHTS_MANAGEMENT_LICENSE
```


指定用于缓存受权管理的电子邮件消息使用许可证的值。区域：Secure Messaging Properties 标准名称：PidNameRightsManagementLicense 替代名称：

### ROAMING_DATATYPES {#ROAMING-DATATYPES}
```
public static final PidTagPropertyDescriptor ROAMING_DATATYPES
```


包含一个位掩码，指示消息上存在哪些流属性。区域：Configuration 标准名称：PidTagRoamingDatatypes 替代名称：PR\_ROAMING\_DATATYPES

### ROAMING_DICTIONARY {#ROAMING-DICTIONARY}
```
public static final PidTagPropertyDescriptor ROAMING_DICTIONARY
```


包含字典流，如 [MS-OXOCFG] 第 2.2.5.1 节所述。区域：Configuration 标准名称：PidTagRoamingDictionary 替代名称：PR\_ROAMING\_DICTIONARY

### ROAMING_XML_STREAM {#ROAMING-XML-STREAM}
```
public static final PidTagPropertyDescriptor ROAMING_XML_STREAM
```


包含 XML 流，如 [MS-OXOCFG] 第 2.2.5.2 节所述。区域：Configuration 标准名称：PidTagRoamingXmlStream 替代名称：PR\_ROAMING\_XMLSTREAM

### ROWID {#ROWID}
```
public static final PidTagPropertyDescriptor ROWID
```


包含消息收件人表中收件人的唯一标识符。区域：MapiCommon 标准名称：PidTagRowid 替代名称：PR\_ROWID, ptagRowId

### ROW_TYPE {#ROW-TYPE}
```
public static final PidTagPropertyDescriptor ROW_TYPE
```


标识该行的类型。区域：MapiNonTransmittable 标准名称：PidTagRowType 替代名称：PR\_ROW\_TYPE, ptagRowType

### RTF_COMPRESSED {#RTF-COMPRESSED}
```
public static final PidTagPropertyDescriptor RTF_COMPRESSED
```


包含压缩 RTF 格式的消息正文文本。区域：Email 标准名称：PidTagRtfCompressed 替代名称：PR\_RTF\_COMPRESSED, ptagRTFCompressed

### RTF_IN_SYNC {#RTF-IN-SYNC}
```
public static final PidTagPropertyDescriptor RTF_IN_SYNC
```


指示 PidTagBody 属性（第 2.609 节）和 PidTagRtfCompressed 属性（第 2.932 节）是否包含相同的文本（忽略格式）。区域：Email 标准名称：PidTagRtfInSync 替代名称：PR\_RTF\_IN\_SYNC, ptagRTFInSync

### RTF_SYNC_BODY_COUNT {#RTF-SYNC-BODY-COUNT}
```
public static final PidTagPropertyDescriptor RTF_SYNC_BODY_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RTF\_SYNC\_BODY\_COUNT

### RTF_SYNC_BODY_CRC {#RTF-SYNC-BODY-CRC}
```
public static final PidTagPropertyDescriptor RTF_SYNC_BODY_CRC
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RTF\_SYNC\_BODY\_CRC

### RTF_SYNC_BODY_TAG {#RTF-SYNC-BODY-TAG}
```
public static final PidTagPropertyDescriptor RTF_SYNC_BODY_TAG
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RTF\_SYNC\_BODY\_TAG

### RTF_SYNC_PREFIX_COUNT {#RTF-SYNC-PREFIX-COUNT}
```
public static final PidTagPropertyDescriptor RTF_SYNC_PREFIX_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RTF\_SYNC\_PREFIX\_COUNT

### RTF_SYNC_TRAILING_COUNT {#RTF-SYNC-TRAILING-COUNT}
```
public static final PidTagPropertyDescriptor RTF_SYNC_TRAILING_COUNT
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RTF\_SYNC\_TRAILING\_COUNT

### RULES_DATA {#RULES-DATA}
```
public static final PidTagPropertyDescriptor RULES_DATA
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RULES\_DATA

### RULES_TABLE {#RULES-TABLE}
```
public static final PidTagPropertyDescriptor RULES_TABLE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称： PR\_RULES\_TABLE

### RULE_ACTIONS {#RULE-ACTIONS}
```
public static final PidTagPropertyDescriptor RULE_ACTIONS
```


包含与规则关联的一组操作。区域：Server-Side Rules Properties 标准名称：PidTagRuleActions 替代名称：PR\_RULE\_ACTIONS, ptagRuleActions

### RULE_ACTION_NUMBER {#RULE-ACTION-NUMBER}
```
public static final PidTagPropertyDescriptor RULE_ACTION_NUMBER
```


包含失败的规则操作的索引。区域：ExchangeMessageReadOnly 标准名称：PidTagRuleActionNumber 替代名称：PR\_RULE\_ACTION\_NUMBER, ptagRuleActionNumber

### RULE_ACTION_TYPE {#RULE-ACTION-TYPE}
```
public static final PidTagPropertyDescriptor RULE_ACTION_TYPE
```


包含失败规则的 ActionType 字段（[MS-OXORULE] 第 2.2.5.1 节）。区域：ExchangeMessageReadOnly 标准名称：PidTagRuleActionType 替代名称：PR\_RULE\_ACTION\_TYPE, ptagRuleActionType

### RULE_CONDITION {#RULE-CONDITION}
```
public static final PidTagPropertyDescriptor RULE_CONDITION
```


定义规则操作执行的条件。区域：Server-Side Rules Properties 标准名称：PidTagRuleCondition 替代名称：PR\_RULE\_CONDITION, ptagRuleCondition

### RULE_ERROR {#RULE-ERROR}
```
public static final PidTagPropertyDescriptor RULE_ERROR
```


包含指示在执行规则期间遇到的错误原因的错误代码。 Area: ExchangeMessageReadOnly Canonical name: PidTagRuleError Alternate names: PR\_RULE\_ERROR, ptagRuleError

### RULE_FOLDER_ENTRY_ID {#RULE-FOLDER-ENTRY-ID}
```
public static final PidTagPropertyDescriptor RULE_FOLDER_ENTRY_ID
```


包含触发生成 DAM 的规则所在文件夹的 EntryID。 Area: ExchangeMessageReadOnly Canonical name: PidTagRuleFolderEntryId Alternate names: PR\_RULE\_FOLDER\_ENTRYID, ptagRuleFolderEntryId

### RULE_ID {#RULE-ID}
```
public static final PidTagPropertyDescriptor RULE_ID
```


指定由消息服务器在首次创建规则时为每个规则生成的唯一标识符。 Area: Server-Side Rules Properties Canonical name: PidTagRuleId Alternate names: PR\_RULE\_ID, ptagRuleId

### RULE_IDS {#RULE-IDS}
```
public static final PidTagPropertyDescriptor RULE_IDS
```


包含通过连接 PidTagRuleId 属性获得的缓冲区（章节属性（章节 2.625））。 Area: Server-Side Rules Properties Canonical name: PidTagRuleIds Alternate names: PR\_RULE\_IDS, ptagRuleIds

### RULE_LEVEL {#RULE-LEVEL}
```
public static final PidTagPropertyDescriptor RULE_LEVEL
```


包含 0x00000000。此属性未使用。 Area: Server-Side Rules Properties Canonical name: PidTagRuleLevel Alternate names: PR\_RULE\_LEVEL, ptagRuleLevel

### RULE_MESSAGE_LEVEL {#RULE-MESSAGE-LEVEL}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_LEVEL
```


包含 0x00000000。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageLevel Alternate names: PR\_RULE\_MSG\_LEVEL, ptagRuleMsgLevel

### RULE_MESSAGE_NAME {#RULE-MESSAGE-NAME}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_NAME
```


指定规则的名称。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageName Alternate names: ptagRuleMsgName

### RULE_MESSAGE_PROVIDER {#RULE-MESSAGE-PROVIDER}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_PROVIDER
```


标识拥有该规则的客户端应用程序。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageProvider Alternate names: ptagRuleMsgProvider

### RULE_MESSAGE_PROVIDER_DATA {#RULE-MESSAGE-PROVIDER-DATA}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_PROVIDER_DATA
```


包含由客户端设置供其专用的非透明数据。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageProviderData Alternate names: PR\_RULE\_MSG\_PROVIDER\_DATA, ptagRuleMsgProviderData

### RULE_MESSAGE_SEQUENCE {#RULE-MESSAGE-SEQUENCE}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_SEQUENCE
```


包含用于确定规则评估和执行顺序的值。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageSequence Alternate names: PR\_RULE\_MSG\_SEQUENCE, ptagRuleMsgSequence

### RULE_MESSAGE_STATE {#RULE-MESSAGE-STATE}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_STATE
```


包含指定规则状态的标志。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageState Alternate names: PR\_RULE\_MSG\_STATE, ptagRuleMsgState

### RULE_MESSAGE_USER_FLAGS {#RULE-MESSAGE-USER-FLAGS}
```
public static final PidTagPropertyDescriptor RULE_MESSAGE_USER_FLAGS
```


包含客户端为其专用而设置的非透明属性。设置在 FAI 消息上。 Area: ExchangeNonTransmittableReserved Canonical name: PidTagRuleMessageUserFlags Alternate names: PR\_RULE\_MSG\_USER\_FLAGS, ptagRuleMsgUserFlags

### RULE_NAME {#RULE-NAME}
```
public static final PidTagPropertyDescriptor RULE_NAME
```


指定规则的名称。 Area: Server-Side Rules Properties Canonical name: PidTagRuleName Alternate names: PR\_RULE\_NAME, PR\_RULE\_NAME\_A, ptagRuleName, PR\_RULE\_NAME\_W

### RULE_PROVIDER {#RULE-PROVIDER}
```
public static final PidTagPropertyDescriptor RULE_PROVIDER
```


标识拥有规则的客户端应用程序的字符串。 Area: Server-Side Rules Properties Canonical name: PidTagRuleProvider Alternate names: PR\_RULE\_PROVIDER, ptagRuleProvider, PR\_RULE\_PROVIDER\_W

### RULE_PROVIDER_DATA {#RULE-PROVIDER-DATA}
```
public static final PidTagPropertyDescriptor RULE_PROVIDER_DATA
```


包含由客户端设置供其专用的非透明数据。 Area: Server-Side Rules Properties Canonical name: PidTagRuleProviderData Alternate names: PR\_RULE\_PROVIDER\_DATA, ptagRuleProviderData

### RULE_SEQUENCE {#RULE-SEQUENCE}
```
public static final PidTagPropertyDescriptor RULE_SEQUENCE
```


包含用于确定规则评估和执行顺序的值。 Area: Server-Side Rules Properties Canonical name: PidTagRuleSequence Alternate names: PR\_RULE\_SEQUENCE, ptagRuleSequence

### RULE_STATE {#RULE-STATE}
```
public static final PidTagPropertyDescriptor RULE_STATE
```


包含指定规则状态的标志。 Area: Server-Side Rules Properties Canonical name: PidTagRuleState Alternate names: PR\_RULE\_STATE, ptagRuleState

### RULE_TRIGGER_HISTORY {#RULE-TRIGGER-HISTORY}
```
public static final PidTagPropertyDescriptor RULE_TRIGGER_HISTORY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_RULE\_TRIGGER\_HISTORY

### RULE_USER_FLAGS {#RULE-USER-FLAGS}
```
public static final PidTagPropertyDescriptor RULE_USER_FLAGS
```


包含客户端为其专用而设置的非透明属性。 Area: Server-Side Rules Properties Canonical name: PidTagRuleUserFlags Alternate names: PR\_RULE\_USER\_FLAGS, ptagRuleUserFlags

### RW_RULES_STREAM {#RW-RULES-STREAM}
```
public static final PidTagPropertyDescriptor RW_RULES_STREAM
```


包含关于规则 FAI 消息的附加规则数据。 Area: Message Class Defined Transmittable Canonical name: PidTagRwRulesStream Alternate names: PR\_RW\_RULES\_STREAM

### SCALE {#SCALE}
```
public static final PidNamePropertyDescriptor SCALE
```


指示图像是否需要缩放或裁剪。 Area: Common Canonical name: PidNameScale Alternate names: urn:schemas-microsoft-com:office:office\#ScaleCrop

### SCHEDULE_FOLDER_ENTRYID {#SCHEDULE-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor SCHEDULE_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\_SCHEDULE\_FOLDER\_ENTRYID

### SCHEDULE_INFO_APPOINTMENT_TOMBSTONE {#SCHEDULE-INFO-APPOINTMENT-TOMBSTONE}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_APPOINTMENT_TOMBSTONE
```


包含一系列墓碑，每个墓碑代表一个已被拒绝的会议对象。 Area: Free/Busy Properties Canonical name: PidTagScheduleInfoAppointmentTombstone Alternate names: PR\_SCHDINFO\_APPT\_TOMBSTONE

### SCHEDULE_INFO_AUTO_ACCEPT_APPOINTMENTS {#SCHEDULE-INFO-AUTO-ACCEPT-APPOINTMENTS}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_AUTO_ACCEPT_APPOINTMENTS
```


指示客户端或服务器是否应自动响应与会者或资源的所有会议请求。 Area: Free/Busy Properties Canonical name: PidTagScheduleInfoAutoAcceptAppointments Alternate names: PR\_SCHDINFO\_AUTO\_ACCEPT\_APPTS

### SCHEDULE_INFO_DELEGATE_ENTRY_IDS {#SCHEDULE-INFO-DELEGATE-ENTRY-IDS}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DELEGATE_ENTRY_IDS
```


指定委派人的 EntryIDs。 Area: Free/Busy Properties Canonical name: PidTagScheduleInfoDelegateEntryIds Alternate names: PR\_SCHDINFO\_DELEGATE\_ENTRYIDS

### SCHEDULE_INFO_DELEGATE_NAMES {#SCHEDULE-INFO-DELEGATE-NAMES}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DELEGATE_NAMES
```


指定委派者的名称。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDelegateNames 别名：PR\_SCHDINFO\_DELEGATE\_NAMES

### SCHEDULE_INFO_DELEGATE_NAMES_W {#SCHEDULE-INFO-DELEGATE-NAMES-W}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DELEGATE_NAMES_W
```


指定委派者的 Unicode 名称。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDelegateNamesW 别名：PR\_SCHDINFO\_DELEGATE\_NAMES\_W, ptagDelegateNames

### SCHEDULE_INFO_DELEGATOR_WANTS_COPY {#SCHEDULE-INFO-DELEGATOR-WANTS-COPY}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DELEGATOR_WANTS_COPY
```


指示委托人是否希望接收发送给委派者的会议相关对象的副本。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDelegatorWantsCopy 别名：PR\_SCHDINFO\_BOSS\_WANTS\_COPY

### SCHEDULE_INFO_DELEGATOR_WANTS_INFO {#SCHEDULE-INFO-DELEGATOR-WANTS-INFO}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DELEGATOR_WANTS_INFO
```


指示委托人是否希望接收信息更新。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDelegatorWantsInfo 别名：PR\_SCHDINFO\_BOSS\_WANTS\_INFO

### SCHEDULE_INFO_DISALLOW_OVERLAPPING_APPTS {#SCHEDULE-INFO-DISALLOW-OVERLAPPING-APPTS}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DISALLOW_OVERLAPPING_APPTS
```


指示客户端或服务器在自动响应会议请求时，是否拒绝与先前已安排事件重叠的会议请求对象。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDisallowOverlappingAppts 别名：PR\_SCHDINFO\_DISALLOW\_OVERLAPPING\_APPTS

### SCHEDULE_INFO_DISALLOW_RECURRING_APPTS {#SCHEDULE-INFO-DISALLOW-RECURRING-APPTS}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DISALLOW_RECURRING_APPTS
```


指示客户端或服务器在自动响应会议请求时，是否拒绝表示重复系列的会议请求对象。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDisallowRecurringAppts 别名：PR\_SCHDINFO\_DISALLOW\_RECURRING\_APPTS

### SCHEDULE_INFO_DONT_MAIL_DELEGATES {#SCHEDULE-INFO-DONT-MAIL-DELEGATES}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_DONT_MAIL_DELEGATES
```


包含由客户端设置为 TRUE 的值，忽略用户输入。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoDontMailDelegates 别名：PR\_SCHDINFO\_DONT\_MAIL\_DELEGATES

### SCHEDULE_INFO_FREE_BUSY {#SCHEDULE-INFO-FREE-BUSY}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_FREE_BUSY
```


此属性已弃用，不应使用。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoFreeBusy 别名：PR\_SCHDINFO\_FREEBUSY

### SCHEDULE_INFO_FREE_BUSY_AWAY {#SCHEDULE-INFO-FREE-BUSY-AWAY}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_FREE_BUSY_AWAY
```


指定空闲/忙碌状态设置为 OOF 值的时间。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoFreeBusyAway 别名：PR\_SCHDINFO\_FREEBUSY\_OOF

### SCHEDULE_INFO_FREE_BUSY_BUSY {#SCHEDULE-INFO-FREE-BUSY-BUSY}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_FREE_BUSY_BUSY
```


指定空闲/忙碌状态设置为 busy 值的时间块。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoFreeBusyBusy 别名：PR\_SCHDINFO\_FREEBUSY\_BUSY

### SCHEDULE_INFO_FREE_BUSY_MERGED {#SCHEDULE-INFO-FREE-BUSY-MERGED}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_FREE_BUSY_MERGED
```


指定在空闲/忙碌消息中存在 busy 或 OOF 类型空闲/忙碌数据的块。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoFreeBusyMerged 别名：PR\_SCHDINFO\_FREEBUSY\_MERGED

### SCHEDULE_INFO_FREE_BUSY_TENTATIVE {#SCHEDULE-INFO-FREE-BUSY-TENTATIVE}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_FREE_BUSY_TENTATIVE
```


指定空闲/忙碌状态设置为 tentative 值的时间块。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoFreeBusyTentative �别名：PR\_SCHDINFO\_FREEBUSY\_TENTATIVE

### SCHEDULE_INFO_MONTHS_AWAY {#SCHEDULE-INFO-MONTHS-AWAY}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_MONTHS_AWAY
```


指定在空闲/忙碌消息中存在 OOF 类型空闲/忙碌数据的月份。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoMonthsAway 别名：PR\_SCHDINFO\_MONTHS\_OOF

### SCHEDULE_INFO_MONTHS_BUSY {#SCHEDULE-INFO-MONTHS-BUSY}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_MONTHS_BUSY
```


指定在空闲/忙碌消息中存在 busy 类型空闲/忙碌数据的月份。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoMonthsBusy 别名：PR\_SCHDINFO\_MONTHS\_BUSY

### SCHEDULE_INFO_MONTHS_MERGED {#SCHEDULE-INFO-MONTHS-MERGED}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_MONTHS_MERGED
```


指定在空闲/忙碌消息中存在 busy 或 OOF 类型空闲/忙碌数据的月份。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoMonthsMerged 别名：PR\_SCHDINFO\_MONTHS\_MERGED

### SCHEDULE_INFO_MONTHS_TENTATIVE {#SCHEDULE-INFO-MONTHS-TENTATIVE}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_MONTHS_TENTATIVE
```


指定在空闲/忙碌消息中存在 tentative 类型空闲/忙碌数据的月份。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoMonthsTentative 别名：PR\_SCHDINFO\_MONTHS\_TENTATIVE

### SCHEDULE_INFO_RESOURCE_TYPE {#SCHEDULE-INFO-RESOURCE-TYPE}
```
public static final PidTagPropertyDescriptor SCHEDULE_INFO_RESOURCE_TYPE
```


发送时设为 0x00000000，接收时被忽略。区域：空闲/忙碌属性 规范名称：PidTagScheduleInfoResourceType 别名：PR\_SCHDINFO\_RESOURCE\_TYPE

### SCHEDULE_PLUS_FREE_BUSY_ENTRY_ID {#SCHEDULE-PLUS-FREE-BUSY-ENTRY-ID}
```
public static final PidTagPropertyDescriptor SCHEDULE_PLUS_FREE_BUSY_ENTRY_ID
```


包含公共文件夹消息存储区非 IPM 子树下名为 "SCHEDULE+ FREE BUSY" 的文件夹的 EntryID。区域：ExchangeMessageStore 规范名称：PidTagSchedulePlusFreeBusyEntryId 别名：PR\_SPLUS\_FREE\_BUSY\_ENTRYID

### SCRIPT_DATA {#SCRIPT-DATA}
```
public static final PidTagPropertyDescriptor SCRIPT_DATA
```


包含一系列可执行的指令，用于格式化地址以及执行这些指令所需的数据。区域：地址簿 规范名称：PidTagScriptData 别名：PR\_EMS\_SCRIPT\_BLOB

### SEARCH {#SEARCH}
```
public static final PidTagPropertyDescriptor SEARCH
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SEARCH

### SEARCH_FOLDER_DEFINITION {#SEARCH-FOLDER-DEFINITION}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_DEFINITION
```


指定搜索条件和搜索选项。区域：搜索 规范名称：PidTagSearchFolderDefinition 别名：PR\_WB\_SF\_DEFINITION

### SEARCH_FOLDER_EFP_FLAGS {#SEARCH-FOLDER-EFP-FLAGS}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_EFP_FLAGS
```


指定控制文件夹显示方式的标志。区域：搜索 规范名称：PidTagSearchFolderEfpFlags 别名：PR\_WB\_SF\_EFP\_FLAGS

### SEARCH_FOLDER_EXPIRATION {#SEARCH-FOLDER-EXPIRATION}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_EXPIRATION
```


包含搜索文件夹容器在 UTC 时间下变为陈旧并需更新或重新创建的时间。区域：搜索 规范名称：PidTagSearchFolderExpiration 别名：PR\_WB\_SF\_EXPIRATION

### SEARCH_FOLDER_ID {#SEARCH-FOLDER-ID}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_ID
```


包含标识搜索文件夹的 GUID。区域：搜索 规范名称：PidTagSearchFolderId 别名：PR\_WB\_SF\_ID

### SEARCH_FOLDER_LAST_USED {#SEARCH-FOLDER-LAST-USED}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_LAST_USED
```


包含文件夹最近一次在 UTC 时间下被访问的时间。区域：搜索 规范名称：PidTagSearchFolderLastUsed �别名：PR\_WB\_SF\_LAST\_USED

### SEARCH_FOLDER_RECREATE_INFO {#SEARCH-FOLDER-RECREATE-INFO}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_RECREATE_INFO
```


此属性不应使用。区域：Search 标准名称：PidTagSearchFolderRecreateInfo 替代名称：PR\_WB\_SF\_RECREATE\_INFO

### SEARCH_FOLDER_STORAGE_TYPE {#SEARCH-FOLDER-STORAGE-TYPE}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_STORAGE_TYPE
```


包含指定在 PidTagSearchFolderDefinition（第 2.979 节）属性中出现的二进制大对象 (BLOB) 数据的标志。区域：Search 标准名称：PidTagSearchFolderStorageType 替代名称：PR\_WB\_SF\_STORAGE\_TYPE

### SEARCH_FOLDER_TAG {#SEARCH-FOLDER-TAG}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_TAG
```


包含搜索文件夹容器的 PidTagExtendedFolderFlags（第 2.682 节）属性的 SearchFolderTag 子属性的值。区域：Search 标准名称：PidTagSearchFolderTag 替代名称：PR\_WB\_SF\_TAG

### SEARCH_FOLDER_TEMPLATE_ID {#SEARCH-FOLDER-TEMPLATE-ID}
```
public static final PidTagPropertyDescriptor SEARCH_FOLDER_TEMPLATE_ID
```


包含用于搜索的模板的 ID。区域：Search 标准名称：PidTagSearchFolderTemplateId 替代名称：PR\_WB\_SF\_TEMPLATE\_ID

### SEARCH_KEY {#SEARCH-KEY}
```
public static final PidTagPropertyDescriptor SEARCH_KEY
```


包含唯一的二进制可比较键，用于标识搜索对象。区域：ID Properties 标准名称：PidTagSearchKey 替代名称：PR\_SEARCH\_KEY, ptagSearchKey

### SECURE_IN_SITE {#SECURE-IN-SITE}
```
public static final PidTagPropertyDescriptor SECURE_IN_SITE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_SECURE\_IN\_SITE

### SECURE_ORIGINATION {#SECURE-ORIGINATION}
```
public static final PidTagPropertyDescriptor SECURE_ORIGINATION
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_SECURE\_ORIGINATION

### SECURITY {#SECURITY}
```
public static final PidNamePropertyDescriptor SECURITY
```


指定附加到 Document 对象的文件的安全级别。区域：Common 标准名称：PidNameSecurity 替代名称：urn:schemas-microsoft-com:office:office\#Security

### SECURITY_DESCRIPTOR_AS_XML {#SECURITY-DESCRIPTOR-AS-XML}
```
public static final PidTagPropertyDescriptor SECURITY_DESCRIPTOR_AS_XML
```


包含 XML 中的安全属性。区域：Access Control Properties 标准名称：PidTagSecurityDescriptorAsXml 替代名称：PR\_NT\_SECURITY\_DESCRIPTOR\_AS\_XML, PR\_NT\_SECURITY\_DESCRIPTOR\_AS\_XML\_A, PR\_NT\_SECURITY\_DESCRIPTOR\_AS\_XML\_W,

### SELECTABLE {#SELECTABLE}
```
public static final PidTagPropertyDescriptor SELECTABLE
```


此属性未设置，若设置则会被忽略。区域：AB Container 标准名称：PidTagSelectable 替代名称：PR\_SELECTABLE

### SENDER_ADDRESS_TYPE {#SENDER-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor SENDER_ADDRESS_TYPE
```


包含发送邮箱所有者的电子邮件地址类型。区域：Address Properties 标准名称：PidTagSenderAddressType 替代名称：PR\_SENDER\_ADDRTYPE, PR\_SENDER\_ADDRTYPE\_A, ptagSenderAddrType, PR\_SENDER\_ADDRTYPE\_W

### SENDER_EMAIL_ADDRESS {#SENDER-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor SENDER_EMAIL_ADDRESS
```


包含发送邮箱所有者的电子邮件地址。区域：Address Properties 标准名称：PidTagSenderEmailAddress 替代名称：PR\_SENDER\_EMAIL\_ADDRESS, PR\_SENDER\_EMAIL\_ADDRESS\_A, PR\_SENDER\_EMAIL\_ADDRESS\_W

### SENDER_ENTRY_ID {#SENDER-ENTRY-ID}
```
public static final PidTagPropertyDescriptor SENDER_ENTRY_ID
```


标识包含发送邮箱所有者地址簿 EntryID 的地址簿 EntryID。区域：Address Properties 标准名称：PidTagSenderEntryId 替代名称：PR\_SENDER\_ENTRYID, ptagSenderEntryId

### SENDER_ID_STATUS {#SENDER-ID-STATUS}
```
public static final PidTagPropertyDescriptor SENDER_ID_STATUS
```


报告 Sender-ID 检查的结果。区域：Secure Messaging Properties 标准名称：PidTagSenderIdStatus 替代名称：PR\_SENDER\_ID\_STATUS

### SENDER_NAME {#SENDER-NAME}
```
public static final PidTagPropertyDescriptor SENDER_NAME
```


包含发送邮箱所有者的显示名称。区域：Address Properties 标准名称：PidTagSenderName 替代名称：PR\_SENDER\_NAME, PR\_SENDER\_NAME\_A, ptagSenderName,

### SENDER_SEARCH_KEY {#SENDER-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor SENDER_SEARCH_KEY
```


标识地址簿搜索键。区域：Address Properties 标准名称：PidTagSenderSearchKey 替代名称：PR\_SENDER\_SEARCH\_KEY, ptagSenderSearchKey

### SENDER_SMTP_ADDRESS {#SENDER-SMTP-ADDRESS}
```
public static final PidTagPropertyDescriptor SENDER_SMTP_ADDRESS
```


包含发送邮箱所有者的电子邮件地址的 SMTP 格式。区域：Mail 标准名称：PidTagSenderSmtpAddress 替代名称：SenderSmtpAddress, ptagSenderSmtpAddress

### SENDER_TELEPHONE_NUMBER {#SENDER-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor SENDER_TELEPHONE_NUMBER
```


包含与语音邮件关联的呼叫者电话号码。区域：Unified Messaging 标准名称：PidTagSenderTelephoneNumber 替代名称：InternalSchemaSenderTelephoneNumber

### SEND_INTERNET_ENCODING {#SEND-INTERNET-ENCODING}
```
public static final PidTagPropertyDescriptor SEND_INTERNET_ENCODING
```


包含发送给由此地址簿对象表示的电子邮件启用实体的电子邮件的消息编码首选项位掩码。区域：Address Properties 标准名称：PidTagSendInternetEncoding 替代名称：PR\_SEND\_INTERNET\_ENCODING, ptagSendInternetEncoding

### SEND_RICH_INFO {#SEND-RICH-INFO}
```
public static final PidTagPropertyDescriptor SEND_RICH_INFO
```


指示由地址簿对象表示的电子邮件启用实体是否能够接收所有消息内容，包括富文本格式 (RTF) 和其他嵌入对象。区域：Address Properties 标准名称：PidTagSendRichInfo 替代名称：PR\_SEND\_RICH\_INFO, ptagSendRichInfo

### SENSITIVITY {#SENSITIVITY}
```
public static final PidTagPropertyDescriptor SENSITIVITY
```


指示发送者对 Message 对象敏感性的评估。区域：General Message Properties 标准名称：PidTagSensitivity 替代名称：PR\_SENSITIVITY, ptagSensitivity,

### SENTMAIL_ENTRYID {#SENTMAIL-ENTRYID}
```
public static final PidTagPropertyDescriptor SENTMAIL_ENTRYID
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_SENTMAIL\_ENTRYID

### SENT_MAIL_SVR_EID {#SENT-MAIL-SVR-EID}
```
public static final PidTagPropertyDescriptor SENT_MAIL_SVR_EID
```


包含表示该消息已发送项目文件夹的 EntryID。区域：ProviderDefinedNonTransmittable 标准名称：PidTagSentMailSvrEID 替代名称：ptagSentMailSvrEID

### SENT_REPRESENTING_ADDRESS_TYPE {#SENT-REPRESENTING-ADDRESS-TYPE}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_ADDRESS_TYPE
```


包含电子邮件地址类型。区域：Address Properties 标准名称：PidTagSentRepresentingAddressType 替代名称：PR\_SENT\_REPRESENTING\_ADDRTYPE, PR\_SENT\_REPRESENTING\_ADDRTYPE\_A, ptagSentRepresentingAddrType, PR\_SENT\_REPRESENTING\_ADDRTYPE\_W

### SENT_REPRESENTING_EMAIL_ADDRESS {#SENT-REPRESENTING-EMAIL-ADDRESS}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_EMAIL_ADDRESS
```


包含由发送邮箱所有者代表的最终用户的电子邮件地址。区域：Address Properties 标准名称：PidTagSentRepresentingEmailAddress 替代名称：PR\_SENT\_REPRESENTING\_EMAIL\_ADDRESS, PR\_SENT\_REPRESENTING\_EMAIL\_ADDRESS\_A, PR\_SENT\_REPRESENTING\_EMAIL\_ADDRESS\_W

### SENT_REPRESENTING_ENTRY_ID {#SENT-REPRESENTING-ENTRY-ID}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_ENTRY_ID
```


包含由发送邮箱所有者代表的终端用户的标识符。区域：地址属性 规范名称：PidTagSentRepresentingEntryId 别名：PR\_SENT\_REPRESENTING\_ENTRYID, ptagSentRepresentingEntryId

### SENT_REPRESENTING_FLAGS {#SENT-REPRESENTING-FLAGS}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_FLAGS
```


区域：杂项属性 标准名称：PidTagSentRepresentingFlags 替代名称：ptagSentRepresentingFlags

### SENT_REPRESENTING_NAME {#SENT-REPRESENTING-NAME}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_NAME
```


包含由发送邮箱所有者代表的终端用户的显示名称。区域：地址属性 规范名称：PidTagSentRepresentingName 别名：PR\_SENT\_REPRESENTING\_NAME, PR\_SENT\_REPRESENTING\_NAME\_A,

### SENT_REPRESENTING_SEARCH_KEY {#SENT-REPRESENTING-SEARCH-KEY}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_SEARCH_KEY
```


包含一个可进行二进制比较的键，表示由发送邮箱所有者代表的终端用户。区域：地址属性 规范名称：PidTagSentRepresentingSearchKey 别名：PR\_SENT\_REPRESENTING\_SEARCH\_KEY, ptagSentRepresentingSearchKey

### SENT_REPRESENTING_SMTP_ADDRESS {#SENT-REPRESENTING-SMTP-ADDRESS}
```
public static final PidTagPropertyDescriptor SENT_REPRESENTING_SMTP_ADDRESS
```


包含由发送邮箱所有者代表的终端用户的 SMTP 电子邮件地址。区域：邮件 规范名称：PidTagSentRepresentingSmtpAddress 别名：ptagRecipientSentRepresentingSMTPAddress, SentRepresentingSMTPAddressXSO, PR\_SENT\_REPRESENTING\_SMTP\_ADDRESS

### SERVER_PROCESSED {#SERVER-PROCESSED}
```
public static final PidLidPropertyDescriptor SERVER_PROCESSED
```


指示会议请求对象或会议更新对象是否已被处理。区域：日历 规范名称：PidLidServerProcessed 别名：dispidExchangeProcessed

### SERVER_PROCESSING_ACTIONS {#SERVER-PROCESSING-ACTIONS}
```
public static final PidLidPropertyDescriptor SERVER_PROCESSING_ACTIONS
```


指示已对该会议请求对象或会议更新对象采取了哪些处理操作。区域：日历 规范名称：PidLidServerProcessingActions 别名：dispidExchangeProcessingAction

### SERVICES {#SERVICES}
```
public static final PidTagPropertyDescriptor SERVICES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICES

### SERVICE_DELETE_FILES {#SERVICE-DELETE-FILES}
```
public static final PidTagPropertyDescriptor SERVICE_DELETE_FILES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_DELETE\_FILES

### SERVICE_DLL_NAME {#SERVICE-DLL-NAME}
```
public static final PidTagPropertyDescriptor SERVICE_DLL_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_DLL\_NAME

### SERVICE_ENTRY_NAME {#SERVICE-ENTRY-NAME}
```
public static final PidTagPropertyDescriptor SERVICE_ENTRY_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_ENTRY\_NAME

### SERVICE_EXTRA_UIDS {#SERVICE-EXTRA-UIDS}
```
public static final PidTagPropertyDescriptor SERVICE_EXTRA_UIDS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_EXTRA\_UIDS

### SERVICE_NAME {#SERVICE-NAME}
```
public static final PidTagPropertyDescriptor SERVICE_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_NAME

### SERVICE_SUPPORT_FILES {#SERVICE-SUPPORT-FILES}
```
public static final PidTagPropertyDescriptor SERVICE_SUPPORT_FILES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_SUPPORT\_FILES

### SERVICE_UID {#SERVICE-UID}
```
public static final PidTagPropertyDescriptor SERVICE_UID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 别名：PR\_SERVICE\_UID

### SHARING_ANONYMITY {#SHARING-ANONYMITY}
```
public static final PidLidPropertyDescriptor SHARING_ANONYMITY
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingAnonymity 别名：dispidSharingAnonymity

### SHARING_BINDING_ENTRY_ID {#SHARING-BINDING-ENTRY-ID}
```
public static final PidLidPropertyDescriptor SHARING_BINDING_ENTRY_ID
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingBindingEntryId 别名：dispidSharingBindingEid

### SHARING_BROWSE_URL {#SHARING-BROWSE-URL}
```
public static final PidLidPropertyDescriptor SHARING_BROWSE_URL
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingBrowseUrl 别名：dispidSharingBrowseUrl

### SHARING_CAPABILITIES {#SHARING-CAPABILITIES}
```
public static final PidLidPropertyDescriptor SHARING_CAPABILITIES
```


指示该消息对象与特殊文件夹相关。区域：共享 规范名称：PidLidSharingCapabilities 别名：dispidSharingCaps

### SHARING_CONFIGURATION_URL {#SHARING-CONFIGURATION-URL}
```
public static final PidLidPropertyDescriptor SHARING_CONFIGURATION_URL
```


包含一个长度为零的字符串。区域：共享 规范名称：PidLidSharingConfigurationUrl 别名：dispidSharingConfigUrl

### SHARING_DATA_RANGE_END {#SHARING-DATA-RANGE-END}
```
public static final PidLidPropertyDescriptor SHARING_DATA_RANGE_END
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingDataRangeEnd 别名：dispidSharingDataRangeEnd

### SHARING_DATA_RANGE_START {#SHARING-DATA-RANGE-START}
```
public static final PidLidPropertyDescriptor SHARING_DATA_RANGE_START
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingDataRangeStart 别名：dispidSharingDataRangeStart

### SHARING_DETAIL {#SHARING-DETAIL}
```
public static final PidLidPropertyDescriptor SHARING_DETAIL
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingDetail 别名：dispidSharingDetail

### SHARING_EXTENSION_XML {#SHARING-EXTENSION-XML}
```
public static final PidLidPropertyDescriptor SHARING_EXTENSION_XML
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingExtensionXml 别名：dispidSharingExtXml

### SHARING_FILTER {#SHARING-FILTER}
```
public static final PidLidPropertyDescriptor SHARING_FILTER
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingFilter 别名：dispidSharingFilter

### SHARING_FLAGS {#SHARING-FLAGS}
```
public static final PidLidPropertyDescriptor SHARING_FLAGS
```


包含一个无论客户端生成何种值，服务器都会忽略的值。区域：共享 规范名称：PidLidSharingFlags 别名：dispidSharingFlags

### SHARING_FLAVOR {#SHARING-FLAVOR}
```
public static final PidLidPropertyDescriptor SHARING_FLAVOR
```


指示共享消息对象的类型。 区域：共享 标准名称：PidLidSharingFlavor 替代名称：dispidSharingFlavor

### SHARING_FOLDER_ENTRY_ID {#SHARING-FOLDER-ENTRY-ID}
```
public static final PidLidPropertyDescriptor SHARING_FOLDER_ENTRY_ID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingFolderEntryId 替代名称：dispidSharingFolderEid

### SHARING_INDEX_ENTRY_ID {#SHARING-INDEX-ENTRY-ID}
```
public static final PidLidPropertyDescriptor SHARING_INDEX_ENTRY_ID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingIndexEntryId 替代名称：dispidSharingIndexEid

### SHARING_INITIATOR_ENTRY_ID {#SHARING-INITIATOR-ENTRY-ID}
```
public static final PidLidPropertyDescriptor SHARING_INITIATOR_ENTRY_ID
```


包含当前登录用户的地址簿对象的 PidTagEntryId 属性（第 2.674 节）的值。 区域：共享 标准名称：PidLidSharingInitiatorEntryId 替代名称：dispidSharingInitiatorEid

### SHARING_INITIATOR_NAME {#SHARING-INITIATOR-NAME}
```
public static final PidLidPropertyDescriptor SHARING_INITIATOR_NAME
```


包含由 PidLidSharingInitiatorEntryId 属性（第 2.248 节）标识的地址簿对象的 PidTagDisplayName 属性（第 2.667 节）的值。 区域：共享 标准名称：PidLidSharingInitiatorName 替代名称：dispidSharingInitiatorName

### SHARING_INITIATOR_SMTP {#SHARING-INITIATOR-SMTP}
```
public static final PidLidPropertyDescriptor SHARING_INITIATOR_SMTP
```


包含由 PidLidSharingInitiatorEntryId 属性（第 2.248 节）标识的地址簿对象的 PidTagSmtpAddress 属性（第 2.1010 节）的值。 区域：共享 标准名称：PidLidSharingInitiatorSmtp 替代名称：dispidSharingInitiatorSmtp

### SHARING_INSTANCE_GUID {#SHARING-INSTANCE-GUID}
```
public static final PidLidPropertyDescriptor SHARING_INSTANCE_GUID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingInstanceGuid 替代名称：dispidSharingInstanceGuid

### SHARING_LAST_AUTO_SYNC_TIME {#SHARING-LAST-AUTO-SYNC-TIME}
```
public static final PidLidPropertyDescriptor SHARING_LAST_AUTO_SYNC_TIME
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLastAutoSyncTime 替代名称：dispidSharingLastAutoSync

### SHARING_LAST_SYNC_TIME {#SHARING-LAST-SYNC-TIME}
```
public static final PidLidPropertyDescriptor SHARING_LAST_SYNC_TIME
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLastSyncTime 替代名称：dispidSharingLastSync

### SHARING_LOCAL_COMMENT {#SHARING-LOCAL-COMMENT}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_COMMENT
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLocalComment 替代名称：dispidSharingLocalComment

### SHARING_LOCAL_LAST_MODIFICATION_TIME {#SHARING-LOCAL-LAST-MODIFICATION-TIME}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_LAST_MODIFICATION_TIME
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLocalLastModificationTime 替代名称：dispidSharingLocalLastMod

### SHARING_LOCAL_NAME {#SHARING-LOCAL-NAME}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_NAME
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLocalName 替代名称：dispidSharingLocalName

### SHARING_LOCAL_PATH {#SHARING-LOCAL-PATH}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_PATH
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLocalPath 替代名称：dispidSharingLocalPath

### SHARING_LOCAL_STORE_UID {#SHARING-LOCAL-STORE-UID}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_STORE_UID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLocalStoreUid 替代名称：dispidSharingLocalStoreUid

### SHARING_LOCAL_TYPE {#SHARING-LOCAL-TYPE}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_TYPE
```


包含被共享文件夹的 PidTagContainerClass 属性（第 2.633 节）的值。 区域：共享 标准名称：PidLidSharingLocalType 替代名称：dispidSharingLocalType

### SHARING_LOCAL_UID {#SHARING-LOCAL-UID}
```
public static final PidLidPropertyDescriptor SHARING_LOCAL_UID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingLocalUid 替代名称：dispidSharingLocalUid

### SHARING_ORIGINAL_MESSAGE_ENTRY_ID {#SHARING-ORIGINAL-MESSAGE-ENTRY-ID}
```
public static final PidLidPropertyDescriptor SHARING_ORIGINAL_MESSAGE_ENTRY_ID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingOriginalMessageEntryId 替代名称：dispidSharingOriginalMessageEid

### SHARING_PARENT_BINDING_ENTRY_ID {#SHARING-PARENT-BINDING-ENTRY-ID}
```
public static final PidLidPropertyDescriptor SHARING_PARENT_BINDING_ENTRY_ID
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingParentBindingEntryId 替代名称：dispidSharingParentBindingEid

### SHARING_PARTICIPANTS {#SHARING-PARTICIPANTS}
```
public static final PidLidPropertyDescriptor SHARING_PARTICIPANTS
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingParticipants 替代名称：dispidSharingParticipants

### SHARING_PERMISSIONS {#SHARING-PERMISSIONS}
```
public static final PidLidPropertyDescriptor SHARING_PERMISSIONS
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingPermissions 替代名称：dispidSharingPermissions

### SHARING_PROVIDER_EXTENSION {#SHARING-PROVIDER-EXTENSION}
```
public static final PidLidPropertyDescriptor SHARING_PROVIDER_EXTENSION
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingProviderExtension 替代名称：dispidSharingProviderExtension

### SHARING_PROVIDER_GUID {#SHARING-PROVIDER-GUID}
```
public static final PidLidPropertyDescriptor SHARING_PROVIDER_GUID
```


包含值 "%xAE.F0.06.00.00.00.00.00.C0.00.00.00.00.00.00.46"。 区域：共享 标准名称：PidLidSharingProviderGuid 替代名称：dispidSharingProviderGuid

### SHARING_PROVIDER_NAME {#SHARING-PROVIDER-NAME}
```
public static final PidLidPropertyDescriptor SHARING_PROVIDER_NAME
```


包含由 PidLidSharingProviderGuid 属性（第 2.266 节）标识的共享提供程序的用户可显示名称。 区域：共享 标准名称：PidLidSharingProviderName 替代名称：dispidSharingProviderName

### SHARING_PROVIDER_URL {#SHARING-PROVIDER-URL}
```
public static final PidLidPropertyDescriptor SHARING_PROVIDER_URL
```


包含与由 PidLidSharingProviderGuid 属性（第 2.266 节）标识的共享提供程序相关的 URL。 区域：共享 标准名称：PidLidSharingProviderUrl 替代名称：dispidSharingProviderUrl

### SHARING_RANGE_END {#SHARING-RANGE-END}
```
public static final PidLidPropertyDescriptor SHARING_RANGE_END
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：共享 标准名称：PidLidSharingRangeEnd 替代名称：dispidSharingRangeEnd

### SHARING_RANGE_START {#SHARING-RANGE-START}
```
public static final PidLidPropertyDescriptor SHARING_RANGE_START
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRangeStart 替代名称：dispidSharingRangeStart

### SHARING_RECIPROCATION {#SHARING-RECIPROCATION}
```
public static final PidLidPropertyDescriptor SHARING_RECIPROCATION
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingReciprocation 替代名称：dispidSharingReciprocation

### SHARING_REMOTE_BYTE_SIZE {#SHARING-REMOTE-BYTE-SIZE}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_BYTE_SIZE
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteByteSize 替代名称：dispidSharingRemoteByteSize

### SHARING_REMOTE_COMMENT {#SHARING-REMOTE-COMMENT}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_COMMENT
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteComment 替代名称：dispidSharingRemoteComment

### SHARING_REMOTE_CRC {#SHARING-REMOTE-CRC}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_CRC
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteCrc 替代名称：dispidSharingRemoteCrc

### SHARING_REMOTE_LAST_MODIFICATION_TIME {#SHARING-REMOTE-LAST-MODIFICATION-TIME}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_LAST_MODIFICATION_TIME
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteLastModificationTime 替代名称：dispidSharingRemoteLastMod

### SHARING_REMOTE_MESSAGE_COUNT {#SHARING-REMOTE-MESSAGE-COUNT}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_MESSAGE_COUNT
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteMessageCount 替代名称：dispidSharingRemoteMsgCount

### SHARING_REMOTE_NAME {#SHARING-REMOTE-NAME}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_NAME
```


包含共享文件夹上 PidTagDisplayName 属性（第 2.667 节）的值。 区域：Sharing 标准名称：PidLidSharingRemoteName 替代名称：dispidSharingRemoteName

### SHARING_REMOTE_PASS {#SHARING-REMOTE-PASS}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_PASS
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemotePass 替代名称：dispidSharingRemotePass

### SHARING_REMOTE_PATH {#SHARING-REMOTE-PATH}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_PATH
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemotePath 替代名称：dispidSharingRemotePath

### SHARING_REMOTE_STORE_UID {#SHARING-REMOTE-STORE-UID}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_STORE_UID
```


包含共享文件夹上 PidTagStoreEntryId 属性（第 2.1018 节）值的十六进制字符串表示。 区域：Sharing 标准名称：PidLidSharingRemoteStoreUid 替代名称：dispidSharingRemoteStoreUid

### SHARING_REMOTE_TYPE {#SHARING-REMOTE-TYPE}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_TYPE
```


包含与 PidLidSharingLocalType 属性（第 2.259 节）相同的值。 区域：Sharing 标准名称：PidLidSharingRemoteType 替代名称：dispidSharingRemoteType

### SHARING_REMOTE_UID {#SHARING-REMOTE-UID}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_UID
```


包含共享文件夹的 EntryID。 区域：Sharing 标准名称：PidLidSharingRemoteUid 替代名称：dispidSharingRemoteUid

### SHARING_REMOTE_USER {#SHARING-REMOTE-USER}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_USER
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteUser 替代名称：dispidSharingRemoteUser

### SHARING_REMOTE_VERSION {#SHARING-REMOTE-VERSION}
```
public static final PidLidPropertyDescriptor SHARING_REMOTE_VERSION
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRemoteVersion 替代名称：dispidSharingRemoteVersion

### SHARING_RESPONSE_TIME {#SHARING-RESPONSE-TIME}
```
public static final PidLidPropertyDescriptor SHARING_RESPONSE_TIME
```


包含共享请求的接收者发送共享响应的时间。 区域：Sharing 标准名称：PidLidSharingResponseTime 替代名称：dispidSharingResponseTime

### SHARING_RESPONSE_TYPE {#SHARING-RESPONSE-TYPE}
```
public static final PidLidPropertyDescriptor SHARING_RESPONSE_TYPE
```


包含共享请求的接收者所作响应的类型。 区域：Sharing 标准名称：PidLidSharingResponseType 替代名称：dispidSharingResponseType

### SHARING_ROAM_LOG {#SHARING-ROAM-LOG}
```
public static final PidLidPropertyDescriptor SHARING_ROAM_LOG
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingRoamLog 替代名称：dispidSharingRoamLog

### SHARING_START {#SHARING-START}
```
public static final PidLidPropertyDescriptor SHARING_START
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingStart 替代名称：dispidSharingStart

### SHARING_STATUS {#SHARING-STATUS}
```
public static final PidLidPropertyDescriptor SHARING_STATUS
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingStatus 替代名称：dispidSharingStatus

### SHARING_STOP {#SHARING-STOP}
```
public static final PidLidPropertyDescriptor SHARING_STOP
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingStop 替代名称：dispidSharingStop

### SHARING_SYNC_FLAGS {#SHARING-SYNC-FLAGS}
```
public static final PidLidPropertyDescriptor SHARING_SYNC_FLAGS
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingSyncFlags 替代名称：dispidSharingSyncFlags

### SHARING_SYNC_INTERVAL {#SHARING-SYNC-INTERVAL}
```
public static final PidLidPropertyDescriptor SHARING_SYNC_INTERVAL
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingSyncInterval 替代名称：dispidSharingSyncInterval

### SHARING_TIME_TO_LIVE {#SHARING-TIME-TO-LIVE}
```
public static final PidLidPropertyDescriptor SHARING_TIME_TO_LIVE
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingTimeToLive 替代名称：dispidSharingTimeToLive

### SHARING_TIME_TO_LIVE_AUTO {#SHARING-TIME-TO-LIVE-AUTO}
```
public static final PidLidPropertyDescriptor SHARING_TIME_TO_LIVE_AUTO
```


包含一个值，无论客户端生成什么值，服务器都会忽略它。 区域：Sharing 标准名称：PidLidSharingTimeToLiveAuto 替代名称：dispidSharingTimeToLiveAuto

### SHARING_WORKING_HOURS_DAYS {#SHARING-WORKING-HOURS-DAYS}
```
public static final PidLidPropertyDescriptor SHARING_WORKING_HOURS_DAYS
```


包含一个服务器会忽略的值，无论客户端生成什么值。 区域：Sharing 规范名称：PidLidSharingWorkingHoursDays 别名：dispidSharingWorkingHoursDays

### SHARING_WORKING_HOURS_END {#SHARING-WORKING-HOURS-END}
```
public static final PidLidPropertyDescriptor SHARING_WORKING_HOURS_END
```


包含一个服务器会忽略的值，无论客户端生成什么值。 区域：Sharing 规范名称：PidLidSharingWorkingHoursEnd 别名：dispidSharingWorkingHoursEnd

### SHARING_WORKING_HOURS_START {#SHARING-WORKING-HOURS-START}
```
public static final PidLidPropertyDescriptor SHARING_WORKING_HOURS_START
```


包含一个服务器会忽略的值，无论客户端生成什么值。 区域：Sharing 规范名称：PidLidSharingWorkingHoursStart 别名：dispidSharingWorkingHoursStart

### SHARING_WORKING_HOURS_TIME_ZONE {#SHARING-WORKING-HOURS-TIME-ZONE}
```
public static final PidLidPropertyDescriptor SHARING_WORKING_HOURS_TIME_ZONE
```


包含一个服务器会忽略的值，无论客户端生成什么值。 区域：Sharing 规范名称：PidLidSharingWorkingHoursTimeZone 别名：dispidSharingWorkingHoursTZ

### SIDE_EFFECTS {#SIDE-EFFECTS}
```
public static final PidLidPropertyDescriptor SIDE_EFFECTS
```


指定客户端如何处理 Message 对象，以响应用户的某些界面操作，例如删除消息。 区域：Run-time configuration 规范名称：PidLidSideEffects 别名：dispidSideEffects

### SINGLE_BODY_I_CAL {#SINGLE-BODY-I-CAL}
```
public static final PidLidPropertyDescriptor SINGLE_BODY_I_CAL
```


指示原始 MIME 消息包含单个 MIME 部分。 区域：Calendar 规范名称：PidLidSingleBodyICal 别名：IsSingleBodyICal, dispidIsSingleBodyICal

### SLIDE_COUNT {#SLIDE-COUNT}
```
public static final PidNamePropertyDescriptor SLIDE_COUNT
```


指定附加到 Document 对象的文件中的幻灯片数量。 区域：Common 规范名称：PidNameSlideCount 别名：urn:schemas-microsoft-com:office:office\#Slides

### SMART_NO_ATTACH {#SMART-NO-ATTACH}
```
public static final PidLidPropertyDescriptor SMART_NO_ATTACH
```


指示 Message 对象是否没有对最终用户可见的附件。 区域：Run-time configuration 规范名称：PidLidSmartNoAttach 别名：dispidSmartNoAttach

### SMTP_ADDRESS {#SMTP-ADDRESS}
```
public static final PidTagPropertyDescriptor SMTP_ADDRESS
```


包含 Message 对象的 SMTP 地址。 区域：Address Properties 规范名称：PidTagSmtpAddress 别名：PR\_SMTP\_ADDRESS, PR\_SMTP\_ADDRESS\_A, PR\_SMTP\_ADDRESS\_W

### SORT_LOCALE_ID {#SORT-LOCALE-ID}
```
public static final PidTagPropertyDescriptor SORT_LOCALE_ID
```


包含区域标识符。 区域：ExchangeAdministrative 规范名称：PidTagSortLocaleId 别名：PR\_SORT\_LOCALE\_ID, ptagSortLocaleId

### SOURCE_KEY {#SOURCE-KEY}
```
public static final PidTagPropertyDescriptor SOURCE_KEY
```


包含一个内部全局标识符 (GID) 用于此文件夹或消息的值。 区域：Sync 规范名称：PidTagSourceKey 别名：PR\_SOURCE\_KEY

### SPAM_ORIGINAL_FOLDER {#SPAM-ORIGINAL-FOLDER}
```
public static final PidLidPropertyDescriptor SPAM_ORIGINAL_FOLDER
```


指定消息在被过滤到垃圾邮件文件夹之前所在的文件夹。 区域：Spam 规范名称：PidLidSpamOriginalFolder 别名：dispidSpamOriginalFolder

### SPOKEN_NAME {#SPOKEN-NAME}
```
public static final PidTagPropertyDescriptor SPOKEN_NAME
```


包含邮件用户姓名发音的录音。 区域：Address Book 规范名称：PidTagSpokenName 别名：PR\_EMS\_AB\_UM\_SPOKEN\_NAME

### SPOOLER_STATUS {#SPOOLER-STATUS}
```
public static final PidTagPropertyDescriptor SPOOLER_STATUS
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_SPOOLER\_STATUS

### SPOUSE_NAME {#SPOUSE-NAME}
```
public static final PidTagPropertyDescriptor SPOUSE_NAME
```


包含邮件用户配偶/伴侣的姓名。 区域：MapiMailUser 规范名称：PidTagSpouseName 别名：PR\_SPOUSE\_NAME, PR\_SPOUSE\_NAME\_A, PR\_SPOUSE\_NAME\_W,

### START_DATE {#START-DATE}
```
public static final PidTagPropertyDescriptor START_DATE
```


包含 PidLidAppointmentStartWhole 属性（第 2.29 节）的值。 区域：MapiEnvelope 规范名称：PidTagStartDate 别名：PR\_START\_DATE, http://schemas.microsoft.com/mapi/start\_date

### START_DATE_ETC {#START-DATE-ETC}
```
public static final PidTagPropertyDescriptor START_DATE_ETC
```


包含默认保留期限，以及用于计算 Message 对象年龄的起始日期。 区域：Archive 规范名称：PidTagStartDateEtc 别名：PR\_START\_DATE\_ETC, ptagStartDateEtc

### START_RECURRENCE_DATE {#START-RECURRENCE-DATE}
```
public static final PidLidPropertyDescriptor START_RECURRENCE_DATE
```


标识重复模式的开始日期。 区域：Meetings 规范名称：PidLidStartRecurrenceDate 别名：LID\_START\_RECUR\_DATE

### START_RECURRENCE_TIME {#START-RECURRENCE-TIME}
```
public static final PidLidPropertyDescriptor START_RECURRENCE_TIME
```


标识重复模式的开始时间。 区域：Meetings 规范名称：PidLidStartRecurrenceTime 别名：LID\_START\_RECUR\_TIME

### STATE_OR_PROVINCE {#STATE-OR-PROVINCE}
```
public static final PidTagPropertyDescriptor STATE_OR_PROVINCE
```


包含邮件用户所在州或省的名称。 区域：MapiMailUser 规范名称：PidTagStateOrProvince 别名：PR\_STATE\_OR\_PROVINCE, PR\_STATE\_OR\_PROVINCE\_A, PR\_BUSINESS\_ADDRESS\_STATE\_OR\_PROVINCE\_A,

### STATUS {#STATUS}
```
public static final PidTagPropertyDescriptor STATUS
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_STATUS

### STATUS_CODE {#STATUS-CODE}
```
public static final PidTagPropertyDescriptor STATUS_CODE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_STATUS\_CODE

### STATUS_STRING {#STATUS-STRING}
```
public static final PidTagPropertyDescriptor STATUS_STRING
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_STATUS\_STRING

### STORAGE_LIMIT_INFORMATION {#STORAGE-LIMIT-INFORMATION}
```
public static final PidTagPropertyDescriptor STORAGE_LIMIT_INFORMATION
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_STORAGE\_LIMIT\_INFORMATION

### STORAGE_QUOTA_LIMIT {#STORAGE-QUOTA-LIMIT}
```
public static final PidTagPropertyDescriptor STORAGE_QUOTA_LIMIT
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 规范名称： 别名：PR\_STORAGE\_QUOTA\_LIMIT

### STORE_ENTRY_ID {#STORE-ENTRY-ID}
```
public static final PidTagPropertyDescriptor STORE_ENTRY_ID
```


包含对象所在的消息存储的唯一 EntryID。区域：ID 属性 规范名称：PidTagStoreEntryId 备用名称：PR\_STORE\_ENTRYID, ptagStoreEntryId

### STORE_OFFLINE {#STORE-OFFLINE}
```
public static final PidTagPropertyDescriptor STORE_OFFLINE
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_STORE\_OFFLINE

### STORE_PROVIDERS {#STORE-PROVIDERS}
```
public static final PidTagPropertyDescriptor STORE_PROVIDERS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_STORE\_PROVIDERS

### STORE_RECORD_KEY {#STORE-RECORD-KEY}
```
public static final PidTagPropertyDescriptor STORE_RECORD_KEY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_STORE\_RECORD\_KEY

### STORE_SLOWLINK {#STORE-SLOWLINK}
```
public static final PidTagPropertyDescriptor STORE_SLOWLINK
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_STORE\_SLOWLINK

### STORE_STATE {#STORE-STATE}
```
public static final PidTagPropertyDescriptor STORE_STATE
```


指示邮箱是否具有任何活动的搜索文件夹。区域：MapiMessageStore 规范名称：PidTagStoreState 备用名称：PR\_STORE\_STATE

### STORE_SUPPORT_MASK {#STORE-SUPPORT-MASK}
```
public static final PidTagPropertyDescriptor STORE_SUPPORT_MASK
```


指示 .msg 文件中的字符串属性是否为 Unicode 编码。区域：杂项属性 规范名称：PidTagStoreSupportMask 备用名称：PR\_STORE\_SUPPORT\_MASK, ptagStoreSupportMask

### STREET_ADDRESS {#STREET-ADDRESS}
```
public static final PidTagPropertyDescriptor STREET_ADDRESS
```


包含邮件用户的街道地址。区域：MapiMailUser 规范名称：PidTagStreetAddress 备用名称：PR\_STREET\_ADDRESS, PR\_STREET\_ADDRESS\_A, PR\_STREET\_ADDRESS\_W, PR\_BUSINESS\_ADDRESS\_STREET, PR\_BUSINESS\_ADDRESS\_STREET\_A,

### SUBFOLDERS {#SUBFOLDERS}
```
public static final PidTagPropertyDescriptor SUBFOLDERS
```


指定文件夹是否具有子文件夹。区域：MapiContainer 规范名称：PidTagSubfolders 备用名称：PR\_SUBFOLDERS, ptagSubFolders, DAV:hassubs

### SUBJECT {#SUBJECT}
```
public static final PidNamePropertyDescriptor SUBJECT
```


指定附加到 Document 对象的文件的主题。区域：Common 规范名称：PidNameSubject 备用名称：urn:schemas-microsoft-com:office:office\#Subject

### SUBJECT_IPM {#SUBJECT-IPM}
```
public static final PidTagPropertyDescriptor SUBJECT_IPM
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SUBJECT\_IPM

### SUBJECT_PREFIX {#SUBJECT-PREFIX}
```
public static final PidTagPropertyDescriptor SUBJECT_PREFIX
```


包含消息主题的前缀。区域：常规消息属性 规范名称：PidTagSubjectPrefix 备用名称：PR\_SUBJECT\_PREFIX, PR\_SUBJECT\_PREFIX\_A, ptagSubjectPrefix, PR\_SUBJECT\_PREFIX\_W

### SUBJECT_TRACE_INFO {#SUBJECT-TRACE-INFO}
```
public static final PidTagPropertyDescriptor SUBJECT_TRACE_INFO
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SUBJECT\_TRACE\_INFO

### SUBMIT_FLAGS {#SUBMIT-FLAGS}
```
public static final PidTagPropertyDescriptor SUBMIT_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SUBMIT\_FLAGS

### SUPERSEDES {#SUPERSEDES}
```
public static final PidTagPropertyDescriptor SUPERSEDES
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SUPERSEDES

### SUPPLEMENTARY_INFO {#SUPPLEMENTARY-INFO}
```
public static final PidTagPropertyDescriptor SUPPLEMENTARY_INFO
```


包含关于送达状态通知的补充信息，如 [RFC3464] 所指定。区域：Email 规范名称：PidTagSupplementaryInfo 备用名称：PR\_SUPPLEMENTARY\_INFO, ptagSupplementaryInfo

### SURNAME {#SURNAME}
```
public static final PidTagPropertyDescriptor SURNAME
```


包含邮件用户的姓氏。区域：MapiMailUser 规范名称：PidTagSurname 备用名称：PR\_SURNAME, PR\_SURNAME\_A, PR\_SURNAME\_W, urn:schemas:contacts:sn

### SVR_GENERATING_QUOTA_MSG {#SVR-GENERATING-QUOTA-MSG}
```
public static final PidTagPropertyDescriptor SVR_GENERATING_QUOTA_MSG
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SVR\_GENERATING\_QUOTA\_MSG

### SWAPPED_TO_DO_DATA {#SWAPPED-TO-DO-DATA}
```
public static final PidTagPropertyDescriptor SWAPPED_TO_DO_DATA
```


在支持发送者标记或发送者提醒时，包含标记的二级存储位置。区域：MapiNonTransmittable 规范名称：PidTagSwappedToDoData 备用名称：PR\_SWAPPED\_TODO\_DATA, ptagSwappedTodoData

### SWAPPED_TO_DO_STORE {#SWAPPED-TO-DO-STORE}
```
public static final PidTagPropertyDescriptor SWAPPED_TO_DO_STORE
```


当设置 PidTagSwappedToDoData 属性（第 2.1027 节）的值时，包含消息的 PidTagStoreEntryId 属性（第 2.1018 节）的值。区域：MapiNonTransmittable 规范名称：PidTagSwappedToDoStore 备用名称：PR\_SWAPPED\_TODO\_STORE, ptagSwappedTodoStore

### SYNCHRONIZE_FLAGS {#SYNCHRONIZE-FLAGS}
```
public static final PidTagPropertyDescriptor SYNCHRONIZE_FLAGS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SYNCHRONIZE\_FLAGS

### SYS_CONFIG_FOLDER_ENTRYID {#SYS-CONFIG-FOLDER-ENTRYID}
```
public static final PidTagPropertyDescriptor SYS_CONFIG_FOLDER_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。规范名称： 备用名称：PR\_SYS\_CONFIG\_FOLDER\_ENTRYID

### TAG_EXCEPTION_REPLACE_TIME {#TAG-EXCEPTION-REPLACE-TIME}
```
public static final PidTagPropertyDescriptor TAG_EXCEPTION_REPLACE_TIME
```


指示原始日期和时间（UTC），即如果不是例外情况，重复模式中的实例本应发生的时间。区域：MessageClassDefinedNonTransmittable 规范名称：PidTagExceptionReplaceTime 备用名称：PR\_EXCEPTION\_REPLACETIME

### TAG_HTML {#TAG-HTML}
```
public static final PidTagPropertyDescriptor TAG_HTML
```


包含 HTML 格式的消息正文文本。区域：常规消息属性 规范名称：PidTagHtml 备用名称：PR\_HTML, ptagHtml

### TAG_LOCATION {#TAG-LOCATION}
```
public static final PidTagPropertyDescriptor TAG_LOCATION
```


包含邮件用户的位置。区域：地址属性 规范名称：PidTagLocation 备用名称：PR\_LOCATION, PR\_LOCATION\_A, PR\_LOCATION\_W,

### TAG_SUBJECT {#TAG-SUBJECT}
```
public static final PidTagPropertyDescriptor TAG_SUBJECT
```


包含电子邮件消息的主题。区域：通用消息属性 标准名称：PidTagSubject 替代名称：PR\_SUBJECT, PR\_SUBJECT\_A, ptagSubject, PR\_SUBJECT\_W，

### TAG_TITLE {#TAG-TITLE}
```
public static final PidTagPropertyDescriptor TAG_TITLE
```


包含邮件用户的职务。区域：MapiMailUser 标准名称：PidTagTitle 替代名称：PR\_TITLE, PR\_TITLE\_A, PR\_TITLE\_W, urn:schemas:contacts:title

### TARGET_ENTRY_ID {#TARGET-ENTRY-ID}
```
public static final PidTagPropertyDescriptor TARGET_ENTRY_ID
```


包含正在提交以进行优化的 Message 对象的消息 ID（[MS- OXOMSG] 第 3.2.4.4 节）。区域：ID 属性 标准名称：PidTagTargetEntryId 替代名称：PR\_TARGET\_ENTRYID, ptagTargetEntryId

### TASK_ACCEPTANCE_STATE {#TASK-ACCEPTANCE-STATE}
```
public static final PidLidPropertyDescriptor TASK_ACCEPTANCE_STATE
```


指示任务的接受状态。区域：任务 标准名称：PidLidTaskAcceptanceState 替代名称：dispidTaskDelegValue

### TASK_ACCEPTED {#TASK-ACCEPTED}
```
public static final PidLidPropertyDescriptor TASK_ACCEPTED
```


指示任务受让人是否已回复此 Task 对象的任务请求。区域：任务 标准名称：PidLidTaskAccepted 替代名称：dispidTaskAccepted

### TASK_ACTUAL_EFFORT {#TASK-ACTUAL-EFFORT}
```
public static final PidLidPropertyDescriptor TASK_ACTUAL_EFFORT
```


指示用户实际在任务上花费的分钟数。区域：任务 标准名称：PidLidTaskActualEffort 替代名称：dispidTaskActualEffort

### TASK_ASSIGNER {#TASK-ASSIGNER}
```
public static final PidLidPropertyDescriptor TASK_ASSIGNER
```


指定上一次分配任务的用户名称。区域：任务 标准名称：PidLidTaskAssigner 替代名称：dispidTaskDelegator

### TASK_ASSIGNERS {#TASK-ASSIGNERS}
```
public static final PidLidPropertyDescriptor TASK_ASSIGNERS
```


包含一系列条目，每个条目代表一个任务分配者。区域：任务 标准名称：PidLidTaskAssigners 替代名称：dispidTaskMyDelegators

### TASK_COMPLETE {#TASK-COMPLETE}
```
public static final PidLidPropertyDescriptor TASK_COMPLETE
```


指示任务已完成。区域：任务 标准名称：PidLidTaskComplete 替代名称：dispidTaskComplete

### TASK_CUSTOM_FLAGS {#TASK-CUSTOM-FLAGS}
```
public static final PidLidPropertyDescriptor TASK_CUSTOM_FLAGS
```


客户端可以设置此属性，但它对任务相关对象协议没有影响，服务器会忽略它。区域：任务 标准名称：PidLidTaskCustomFlags 替代名称：dispidTaskCustomFlags

### TASK_DATE_COMPLETED {#TASK-DATE-COMPLETED}
```
public static final PidLidPropertyDescriptor TASK_DATE_COMPLETED
```


指定用户完成任务工作的日期。区域：任务 标准名称：PidLidTaskDateCompleted 替代名称：dispidTaskDateCompleted

### TASK_DEAD_OCCURRENCE {#TASK-DEAD-OCCURRENCE}
```
public static final PidLidPropertyDescriptor TASK_DEAD_OCCURRENCE
```


指示是否还有新实例待生成。区域：任务 标准名称：PidLidTaskDeadOccurrence 替代名称：dispidTaskDeadOccur

### TASK_DUE_DATE {#TASK-DUE-DATE}
```
public static final PidLidPropertyDescriptor TASK_DUE_DATE
```


指定用户期望完成任务工作的截止日期。区域：任务 标准名称：PidLidTaskDueDate 替代名称：dispidTaskDueDate

### TASK_ESTIMATED_EFFORT {#TASK-ESTIMATED-EFFORT}
```
public static final PidLidPropertyDescriptor TASK_ESTIMATED_EFFORT
```


指示用户预计在任务上工作的分钟数。区域：任务 标准名称：PidLidTaskEstimatedEffort 替代名称：dispidTaskEstimatedEffort

### TASK_F_CREATOR {#TASK-F-CREATOR}
```
public static final PidLidPropertyDescriptor TASK_F_CREATOR
```


指示 Task 对象最初是由当前用户或用户代理的操作创建，而不是通过处理任务请求创建。区域：任务 标准名称：PidLidTaskFCreator 替代名称：dispidTaskFCreator

### TASK_F_FIX_OFFLINE {#TASK-F-FIX-OFFLINE}
```
public static final PidLidPropertyDescriptor TASK_F_FIX_OFFLINE
```


指示 PidLidTaskOwner 属性的准确性（第 2.328 节）。区域：任务 标准名称：PidLidTaskFFixOffline 替代名称：dispidTaskFFixOffline

### TASK_F_RECURRING {#TASK-F-RECURRING}
```
public static final PidLidPropertyDescriptor TASK_F_RECURRING
```


指示任务是否包含重复模式。区域：任务 标准名称：PidLidTaskFRecurring 替代名称：dispidTaskFRecur

### TASK_GLOBAL_ID {#TASK-GLOBAL-ID}
```
public static final PidLidPropertyDescriptor TASK_GLOBAL_ID
```


包含此任务的唯一 GUID，用于在收到任务响应或任务更新时定位现有任务。区域：任务 标准名称：PidLidTaskGlobalId 替代名称：dispidTaskGlobalObjId

### TASK_HISTORY {#TASK-HISTORY}
```
public static final PidLidPropertyDescriptor TASK_HISTORY
```


指示对 Task 对象最近一次所做的更改类型。区域：任务 标准名称：PidLidTaskHistory 替代名称：dispidTaskHistory

### TASK_LAST_DELEGATE {#TASK-LAST-DELEGATE}
```
public static final PidLidPropertyDescriptor TASK_LAST_DELEGATE
```


包含最近一次分配任务的用户名称，或最近一次被分配该任务的用户。区域：任务 标准名称：PidLidTaskLastDelegate 替代名称：dispidTaskLastDelegate

### TASK_LAST_UPDATE {#TASK-LAST-UPDATE}
```
public static final PidLidPropertyDescriptor TASK_LAST_UPDATE
```


包含对 Task 对象最近一次更改的日期和时间。区域：任务 标准名称：PidLidTaskLastUpdate 替代名称：dispidTaskLastUpdate

### TASK_LAST_USER {#TASK-LAST-USER}
```
public static final PidLidPropertyDescriptor TASK_LAST_USER
```


包含最近一次担任任务所有者的用户名称。区域：任务 标准名称：PidLidTaskLastUser 替代名称：dispidTaskLastUser

### TASK_MODE {#TASK-MODE}
```
public static final PidLidPropertyDescriptor TASK_MODE
```


指定嵌入式 Task 对象的分配状态。区域：任务 标准名称：PidLidTaskMode 替代名称：dispidTaskMode

### TASK_MULTIPLE_RECIPIENTS {#TASK-MULTIPLE-RECIPIENTS}
```
public static final PidLidPropertyDescriptor TASK_MULTIPLE_RECIPIENTS
```


提供有关 Task 对象收件人的优化提示。区域：任务 标准名称：PidLidTaskMultipleRecipients 替代名称：dispidTaskMultRecips

### TASK_NO_COMPUTE {#TASK-NO-COMPUTE}
```
public static final PidLidPropertyDescriptor TASK_NO_COMPUTE
```


未使用。客户端可以设置此属性，但它对任务相关对象协议没有影响，服务器会忽略它。区域：任务 标准名称：PidLidTaskNoCompute 替代名称：dispidTaskNoCompute

### TASK_ORDINAL {#TASK-ORDINAL}
```
public static final PidLidPropertyDescriptor TASK_ORDINAL
```


提供对 Task 对象的自定义排序的帮助。区域：Tasks 标准名称：PidLidTaskOrdinal 替代名称：dispidTaskOrdinal

### TASK_OWNER {#TASK-OWNER}
```
public static final PidLidPropertyDescriptor TASK_OWNER
```


包含任务所有者的名称。区域：Tasks 标准名称：PidLidTaskOwner 替代名称：dispidTaskOwner

### TASK_OWNERSHIP {#TASK-OWNERSHIP}
```
public static final PidLidPropertyDescriptor TASK_OWNERSHIP
```


指示当前用户相对于 Task 对象的角色。区域：Tasks 标准名称：PidLidTaskOwnership 替代名称：dispidTaskOwnership

### TASK_RECURRENCE {#TASK-RECURRENCE}
```
public static final PidLidPropertyDescriptor TASK_RECURRENCE
```


包含一个 RecurrencePattern 结构，提供有关循环任务的信息。区域：Tasks 标准名称：PidLidTaskRecurrence 替代名称：dispidTaskRecur

### TASK_RESET_REMINDER {#TASK-RESET-REMINDER}
```
public static final PidLidPropertyDescriptor TASK_RESET_REMINDER
```


指示循环任务的未来实例是否需要提醒，即使 PidLidReminderSet 属性（第 2.222 节）的值为 0x00。区域：Tasks 标准名称：PidLidTaskResetReminder 替代名称：dispidTaskResetReminder

### TASK_ROLE {#TASK-ROLE}
```
public static final PidLidPropertyDescriptor TASK_ROLE
```


未使用。客户端可以设置此属性，但它对 Task-Related Objects Protocol 没有影响，服务器会忽略它。区域：Tasks 标准名称：PidLidTaskRole 替代名称：dispidTaskRole

### TASK_START_DATE {#TASK-START-DATE}
```
public static final PidLidPropertyDescriptor TASK_START_DATE
```


指定用户期望任务工作开始的日期。区域：Tasks 标准名称：PidLidTaskStartDate 替代名称：dispidTaskStartDate

### TASK_STATE {#TASK-STATE}
```
public static final PidLidPropertyDescriptor TASK_STATE
```


指示 Task 对象的当前分配状态。区域：Tasks 标准名称：PidLidTaskState 替代名称：dispidTaskState

### TASK_STATUS {#TASK-STATUS}
```
public static final PidLidPropertyDescriptor TASK_STATUS
```


指定任务的状态。区域：Tasks 标准名称：PidLidTaskStatus 替代名称：dispidTaskStatus

### TASK_STATUS_ON_COMPLETE {#TASK-STATUS-ON-COMPLETE}
```
public static final PidLidPropertyDescriptor TASK_STATUS_ON_COMPLETE
```


指示是否已请求任务受让人在完成分配任务后发送电子邮件更新。区域：Tasks 标准名称：PidLidTaskStatusOnComplete 替代名称：dispidTaskSOC

### TASK_UPDATES {#TASK-UPDATES}
```
public static final PidLidPropertyDescriptor TASK_UPDATES
```


指示是否已请求任务受让人在分配的 Task 对象更改时发送任务更新。区域：Tasks 标准名称：PidLidTaskUpdates 替代名称：dispidTaskUpdates

### TASK_VERSION {#TASK-VERSION}
```
public static final PidLidPropertyDescriptor TASK_VERSION
```


指示哪个副本是 Task 对象的最新更新。区域：Tasks 标准名称：PidLidTaskVersion 替代名称：dispidTaskVersion

### TEAM_TASK {#TEAM-TASK}
```
public static final PidLidPropertyDescriptor TEAM_TASK
```


此属性由客户端设置，但服务器会忽略它。区域：Tasks 标准名称：PidLidTeamTask 替代名称：dispidTeamTask

### TELECOMMUNICATIONS_DEVICE_FOR_DEAF_TELEPHONE_NUMBER {#TELECOMMUNICATIONS-DEVICE-FOR-DEAF-TELEPHONE-NUMBER}
```
public static final PidTagPropertyDescriptor TELECOMMUNICATIONS_DEVICE_FOR_DEAF_TELEPHONE_NUMBER
```


包含邮件用户的聋人（TTY/TDD）电信设备电话号码。区域：MapiMailUser 标准名称：PidTagTelecommunicationsDeviceForDeafTelephoneNumber 替代名称：PR\_TTYTDD\_PHONE\_NUMBER, PR\_TTYTDD\_PHONE\_NUMBER\_A,

### TELEX_NUMBER {#TELEX-NUMBER}
```
public static final PidTagPropertyDescriptor TELEX_NUMBER
```


包含邮件用户的电传号码。此属性从 NSPI 服务器返回为 PtypMultipleBinary。否则，数据类型为 PtypString。区域：MapiMailUser 标准名称：PidTagTelexNumber 替代名称：PR\_TELEX\_NUMBER, PR\_TELEX\_NUMBER\_A, PR\_TELEX\_NUMBER\_W,

### TEMPLATE {#TEMPLATE}
```
public static final PidNamePropertyDescriptor TEMPLATE
```


指定附加到 Document 对象的文件模板。区域：Common 标准名称：PidNameTemplate 替代名称：urn:schemas-microsoft-com:office:office\#Template

### TEMPLATEID {#TEMPLATEID}
```
public static final PidTagPropertyDescriptor TEMPLATEID
```


包含 PidTagEntryId 属性（第 2.674 节）的值，以永久条目 ID 格式表示。区域：MapiAddressBook 标准名称：PidTagTemplateid 替代名称：PR\_TEMPLATEID

### TEMPLATE_DATA {#TEMPLATE-DATA}
```
public static final PidTagPropertyDescriptor TEMPLATE_DATA
```


描述用于检索通讯录信息的模板中使用的控件。区域：Address Book 标准名称：PidTagTemplateData 替代名称：PR\_EMS\_TEMPLATE\_BLOB

### TEST_LINE_SPEED {#TEST-LINE-SPEED}
```
public static final PidTagPropertyDescriptor TEST_LINE_SPEED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。标准名称： 替代名称：PR\_TEST\_LINE\_SPEED

### TEXT_ATTACHMENT_CHARSET {#TEXT-ATTACHMENT-CHARSET}
```
public static final PidTagPropertyDescriptor TEXT_ATTACHMENT_CHARSET
```


指定通过 MIME 接收的文本内容类型附件的字符集。区域：Message Attachment Properties 标准名称：PidTagTextAttachmentCharset 替代名称：ptagTextAttachmentCharset

### THUMBNAIL {#THUMBNAIL}
```
public static final PidNamePropertyDescriptor THUMBNAIL
```


指定表示文档缩略图像的数据。区域：Common 标准名称：PidNameThumbnail 替代名称：urn:schemas-microsoft-com:office:office\#ThumbNail

### THUMBNAIL_PHOTO {#THUMBNAIL-PHOTO}
```
public static final PidTagPropertyDescriptor THUMBNAIL_PHOTO
```


包含邮件用户的 .jpg 格式照片。区域：Address Book 标准名称：PidTagThumbnailPhoto 替代名称：PR\_EMS\_AB\_THUMBNAIL\_PHOTO

### TIME_ZONE {#TIME-ZONE}
```
public static final PidLidPropertyDescriptor TIME_ZONE
```


指定循环会议时区的信息。区域：Meetings 标准名称：PidLidTimeZone 替代名称：LID\_TIME\_ZONE

### TIME_ZONE_DESCRIPTION {#TIME-ZONE-DESCRIPTION}
```
public static final PidLidPropertyDescriptor TIME_ZONE_DESCRIPTION
```


指定由 PidLidTimeZoneStruct 属性（第 2.342 节）中的数据表示的时区的人类可读描述。区域：Calendar 标准名称：PidLidTimeZoneDescription 替代名称：dispidTimeZoneDesc

### TIME_ZONE_STRUCT {#TIME-ZONE-STRUCT}
```
public static final PidLidPropertyDescriptor TIME_ZONE_STRUCT
```


指定循环会议的时区信息。区域：Calendar 标准名称：PidLidTimeZoneStruct 替代名称：dispidTimeZoneStruct

### TITLE {#TITLE}
```
public static final PidNamePropertyDescriptor TITLE
```


指定附加到 Document 对象的文件的标题。 Area: Common Canonical name: PidNameTitle Alternate names: urn:schemas-microsoft-com:office:office\\#Title

### TNEF_CORRELATION_KEY {#TNEF-CORRELATION-KEY}
```
public static final PidTagPropertyDescriptor TNEF_CORRELATION_KEY
```


包含一个值，用于将传输中性封装格式 (TNEF) 附件与消息关联。 Area: MapiEnvelope Canonical name: PidTagTnefCorrelationKey Alternate names: PR\\_TNEF\\_CORRELATION\\_KEY

### TO_ATTENDEES_STRING {#TO-ATTENDEES-STRING}
```
public static final PidLidPropertyDescriptor TO_ATTENDEES_STRING
```


包含所有可发送且为必需与会者的列表。 Area: Meetings Canonical name: PidLidToAttendeesString Alternate names: dispidToAttendeesString

### TO_DO_ITEM_FLAGS {#TO-DO-ITEM-FLAGS}
```
public static final PidTagPropertyDescriptor TO_DO_ITEM_FLAGS
```


包含与对象关联的标志。 Area: MapiNonTransmittable Canonical name: PidTagToDoItemFlags Alternate names: PR\\_TODO\\_ITEM\\_FLAGS, ptagToDoItemFlags

### TO_DO_ORDINAL_DATE {#TO-DO-ORDINAL-DATE}
```
public static final PidLidPropertyDescriptor TO_DO_ORDINAL_DATE
```


包含当前 UTC 时间，用于确定合并待办事项列表中对象的排序顺序。 Area: Tasks Canonical name: PidLidToDoOrdinalDate Alternate names: dispidToDoOrdinalDate

### TO_DO_SUB_ORDINAL {#TO-DO-SUB-ORDINAL}
```
public static final PidLidPropertyDescriptor TO_DO_SUB_ORDINAL
```


包含用于在使用 PidLidToDoOrdinalDate 属性（第 2.344 节）对对象进行排序时打破平局的数字 0 到 9。 Area: Tasks Canonical name: PidLidToDoSubOrdinal Alternate names: dispidToDoSubOrdinal

### TO_DO_TITLE {#TO-DO-TITLE}
```
public static final PidLidPropertyDescriptor TO_DO_TITLE
```


包含用户可指定的文本，用于在合并待办事项列表中标识此 Message 对象。 Area: Tasks Canonical name: PidLidToDoTitle Alternate names: dispidToDoTitle

### TRACE_INFO {#TRACE-INFO}
```
public static final PidTagPropertyDescriptor TRACE_INFO
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_TRACE\\_INFO

### TRANSFER_ENABLED {#TRANSFER-ENABLED}
```
public static final PidTagPropertyDescriptor TRANSFER_ENABLED
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_TRANSFER\\_ENABLED

### TRANSMITTABLE_DISPLAY_NAME {#TRANSMITTABLE-DISPLAY-NAME}
```
public static final PidTagPropertyDescriptor TRANSMITTABLE_DISPLAY_NAME
```


包含随消息传输的地址簿对象的显示名称。 Area: Address Properties Canonical name: PidTagTransmittableDisplayName Alternate names: PR\\_TRANSMITABLE\\_DISPLAY\\_NAME, PR\\_TRANSMITABLE\\_DISPLAY\\_NAME\\_A, ptagTransmitableDisplayName, PR\\_TRANSMITABLE\\_DISPLAY\\_NAME\\_W

### TRANSPORT_KEY {#TRANSPORT-KEY}
```
public static final PidTagPropertyDescriptor TRANSPORT_KEY
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_TRANSPORT\\_KEY

### TRANSPORT_MESSAGE_HEADERS {#TRANSPORT-MESSAGE-HEADERS}
```
public static final PidTagPropertyDescriptor TRANSPORT_MESSAGE_HEADERS
```


包含电子邮件的特定传输消息信封信息。 Area: Email Canonical name: PidTagTransportMessageHeaders Alternate names: PR\\_TRANSPORT\\_MESSAGE\\_HEADERS, PR\\_TRANSPORT\\_MESSAGE\\_HEADERS\\_A, PR\\_TRANSPORT\\_MESSAGE\\_HEADERS\\_W

### TRANSPORT_PROVIDERS {#TRANSPORT-PROVIDERS}
```
public static final PidTagPropertyDescriptor TRANSPORT_PROVIDERS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_TRANSPORT\\_PROVIDERS

### TRANSPORT_STATUS {#TRANSPORT-STATUS}
```
public static final PidTagPropertyDescriptor TRANSPORT_STATUS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_TRANSPORT\\_STATUS

### TRUST_SENDER {#TRUST-SENDER}
```
public static final PidTagPropertyDescriptor TRUST_SENDER
```


指定关联的消息是否通过受信任的传输通道交付。 Area: MapiNonTransmittable Canonical name: PidTagTrustSender Alternate names: PR\\_TRUST\\_SENDER, ptagTrustSender

### TYPE_OF_MTS_USER {#TYPE-OF-MTS-USER}
```
public static final PidTagPropertyDescriptor TYPE_OF_MTS_USER
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_TYPE\\_OF\\_MTS\\_USER

### USER_CERTIFICATE {#USER-CERTIFICATE}
```
public static final PidTagPropertyDescriptor USER_CERTIFICATE
```


包含用于消息用户的 ASN.1 身份验证证书。 Area: MapiMailUser Canonical name: PidTagUserCertificate Alternate names: PR\\_USER\\_CERTIFICATE, ptagUserCertificate, urn:schemas:contacts:usercertificate

### USER_ENTRY_ID {#USER-ENTRY-ID}
```
public static final PidTagPropertyDescriptor USER_ENTRY_ID
```


已登录公共文件夹的用户的地址簿 EntryID。 Area: ExchangeMessageStore Canonical name: PidTagUserEntryId Alternate names: PR\\_USER\\_ENTRYID, ptagUserEntryId

### USER_NAME {#USER-NAME}
```
public static final PidTagPropertyDescriptor USER_NAME
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_USER\\_NAME

### USER_X_509_CERTIFICATE {#USER-X-509-CERTIFICATE}
```
public static final PidTagPropertyDescriptor USER_X_509_CERTIFICATE
```


包含邮件用户的证书列表。 Area: MapiMailUser Canonical name: PidTagUserX509Certificate Alternate names: PR\\_USER\\_X509\\_CERTIFICATE

### USE_TNEF {#USE-TNEF}
```
public static final PidLidPropertyDescriptor USE_TNEF
```


指定在将消息从 TNEF 转换为 MIME 或 SMTP 格式时，是否在消息中包含传输中性封装格式 (TNEF)。 Area: Run-time configuration Canonical name: PidLidUseTnef Alternate names: dispidUseTNEF

### VALID_FLAG_STRING_PROOF {#VALID-FLAG-STRING-PROOF}
```
public static final PidLidPropertyDescriptor VALID_FLAG_STRING_PROOF
```


在修改 PidLidFlagRequest 属性（第 2.136 节）时，包含 PidTagMessageDeliveryTime 属性（第 2.780 节）的值。 Area: Tasks Canonical name: PidLidValidFlagStringProof Alternate names: dispidValidFlagStringProof

### VALID_FOLDER_MASK {#VALID-FOLDER-MASK}
```
public static final PidTagPropertyDescriptor VALID_FOLDER_MASK
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange 客户端使用。 Canonical name: Alternate names: PR\\_VALID\\_FOLDER\\_MASK

### VERB_RESPONSE {#VERB-RESPONSE}
```
public static final PidLidPropertyDescriptor VERB_RESPONSE
```


指定受访者选择的投票选项。 Area: General Message Properties Canonical name: PidLidVerbResponse Alternate names: dispidVerbResponse

### VERB_STREAM {#VERB-STREAM}
```
public static final PidLidPropertyDescriptor VERB_STREAM
```


指定用户在回复消息时可以做出的投票响应。 Area: Run-time configuration Canonical name: PidLidVerbStream Alternate names: dispidVerbStream

### VIEWS_ENTRYID {#VIEWS-ENTRYID}
```
public static final PidTagPropertyDescriptor VIEWS_ENTRYID
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。规范名称： 备用名称： PR\_VIEWS\_ENTRYID

### VIEW_DESCRIPTOR_BINARY {#VIEW-DESCRIPTOR-BINARY}
```
public static final PidTagPropertyDescriptor VIEW_DESCRIPTOR_BINARY
```


包含视图定义。区域：MessageClassDefinedTransmittable 规范名称：PidTagViewDescriptorBinary 备用名称：PR\_VD\_BINARY

### VIEW_DESCRIPTOR_NAME {#VIEW-DESCRIPTOR-NAME}
```
public static final PidTagPropertyDescriptor VIEW_DESCRIPTOR_NAME
```


区域：MessageClassDefinedTransmittable 标准名称：PidTagViewDescriptorName 替代名称：PR\_VD\_NAME, PR\_VD\_NAME\_W

### VIEW_DESCRIPTOR_STRINGS {#VIEW-DESCRIPTOR-STRINGS}
```
public static final PidTagPropertyDescriptor VIEW_DESCRIPTOR_STRINGS
```


以字符串格式包含视图定义。区域：MessageClassDefinedTransmittable 规范名称：PidTagViewDescriptorStrings 备用名称：PR\_VD\_STRINGS, PR\_VD\_STRINGS\_W

### VIEW_DESCRIPTOR_VERSION {#VIEW-DESCRIPTOR-VERSION}
```
public static final PidTagPropertyDescriptor VIEW_DESCRIPTOR_VERSION
```


包含视图描述符版本。区域：Miscellaneous Properties 规范名称：PidTagViewDescriptorVersion 备用名称：PR\_VD\_VERSION

### VOICE_MESSAGE_ATTACHMENT_ORDER {#VOICE-MESSAGE-ATTACHMENT-ORDER}
```
public static final PidTagPropertyDescriptor VOICE_MESSAGE_ATTACHMENT_ORDER
```


包含音频文件附件的文件名列表，这些附件将在消息中播放。区域：Unified Messaging 规范名称：PidTagVoiceMessageAttachmentOrder 备用名称：InternalSchemaVoiceMessageAttachmentOrder

### VOICE_MESSAGE_DURATION {#VOICE-MESSAGE-DURATION}
```
public static final PidTagPropertyDescriptor VOICE_MESSAGE_DURATION
```


指定附件音频消息的长度（秒）。区域：Unified Messaging 规范名称：PidTagVoiceMessageDuration 备用名称：InternalSchemaVoiceMessageDuration

### VOICE_MESSAGE_SENDER_NAME {#VOICE-MESSAGE-SENDER-NAME}
```
public static final PidTagPropertyDescriptor VOICE_MESSAGE_SENDER_NAME
```


指定留下附件语音邮件的来电者姓名，由语音网络的来电显示系统提供。区域：Unified Messaging 规范名称：PidTagVoiceMessageSenderName 备用名称：InternalSchemaVoiceMessageSenderName

### WEDDING_ANNIVERSARY {#WEDDING-ANNIVERSARY}
```
public static final PidTagPropertyDescriptor WEDDING_ANNIVERSARY
```


包含邮件用户的结婚纪念日日期。区域：MapiMailUser 规范名称：PidTagWeddingAnniversary 备用名称：PR\_WEDDING\_ANNIVERSARY, urn:schemas:contacts:weddinganniversary

### WEDDING_ANNIVERSARY_LOCAL {#WEDDING-ANNIVERSARY-LOCAL}
```
public static final PidLidPropertyDescriptor WEDDING_ANNIVERSARY_LOCAL
```


指定联系人的结婚纪念日时间，为客户端本地时区的午夜，并在保存时不进行任何时区转换。区域：Contact Properties 规范名称：PidLidWeddingAnniversaryLocal 备用名称：dispidApptAnniversaryLocal

### WEEK_INTERVAL {#WEEK-INTERVAL}
```
public static final PidLidPropertyDescriptor WEEK_INTERVAL
```


标识每次会议之间的周数间隔。区域：Meetings 规范名称：PidLidWeekInterval 备用名称：LID\_WEEK\_INTERVAL

### WHERE {#WHERE}
```
public static final PidLidPropertyDescriptor WHERE
```


包含关联会议对象中 PidLidLocation 属性（第 2.159 节）的值。区域：Meetings 规范名称：PidLidWhere 备用名称：LID\_WHERE

### WLINK_ADDRESS_BOOK_EID {#WLINK-ADDRESS-BOOK-EID}
```
public static final PidTagPropertyDescriptor WLINK_ADDRESS_BOOK_EID
```


指定文件夹所属用户的 PidTagEntryId 属性（第 2.674 节）的值。区域：Configuration 规范名称：PidTagWlinkAddressBookEID 备用名称：PR\_WLINK\_ABEID

### WLINK_ADDRESS_BOOK_STORE_EID {#WLINK-ADDRESS-BOOK-STORE-EID}
```
public static final PidTagPropertyDescriptor WLINK_ADDRESS_BOOK_STORE_EID
```


指定当前用户（而非文件夹所有者）的 PidTagStoreEntryId 属性（第 2.1018 节）的值。区域：Configuration 规范名称：PidTagWlinkAddressBookStoreEID 备用名称：PR\_WLINK\_AB\_EXSTOREEID

### WLINK_CALENDAR_COLOR {#WLINK-CALENDAR-COLOR}
```
public static final PidTagPropertyDescriptor WLINK_CALENDAR_COLOR
```


指定日历的背景颜色。区域：Configuration 规范名称：PidTagWlinkCalendarColor 备用名称：PR\_WLINK\_CALENDAR\_COLOR

### WLINK_CLIENT_ID {#WLINK-CLIENT-ID}
```
public static final PidTagPropertyDescriptor WLINK_CLIENT_ID
```


指定客户端 ID，使客户端能够通过相等性测试判断快捷方式是否在当前机器/用户上创建。区域：Configuration 规范名称：PidTagWlinkClientID 备用名称：PR\_WLINK\_CLIENTID

### WLINK_ENTRY_ID {#WLINK-ENTRY-ID}
```
public static final PidTagPropertyDescriptor WLINK_ENTRY_ID
```


指定快捷方式指向的文件夹的 EntryID。区域：Configuration 规范名称：PidTagWlinkEntryId 备用名称：PR\_WLINK\_ENTRYID

### WLINK_FLAGS {#WLINK-FLAGS}
```
public static final PidTagPropertyDescriptor WLINK_FLAGS
```


指定与快捷方式关联的条件。区域：Configuration 规范名称：PidTagWlinkFlags 备用名称：PR\_WLINK\_FLAGS

### WLINK_FOLDER_TYPE {#WLINK-FOLDER-TYPE}
```
public static final PidTagPropertyDescriptor WLINK_FOLDER_TYPE
```


指定快捷方式指向的文件夹类型。区域：Configuration 规范名称：PidTagWlinkFolderType 备用名称：PR\_WLINK\_FOLDER\_TYPE

### WLINK_GROUP_CLSID {#WLINK-GROUP-CLSID}
```
public static final PidTagPropertyDescriptor WLINK_GROUP_CLSID
```


指定与快捷方式关联的组标题的 PidTagWlinkGroupHeaderID 属性（第 2.1060 节）的值。区域：Configuration 规范名称：PidTagWlinkGroupClsid 备用名称：PR\_WLINK\_GROUP\_CLSID

### WLINK_GROUP_HEADER_ID {#WLINK-GROUP-HEADER-ID}
```
public static final PidTagPropertyDescriptor WLINK_GROUP_HEADER_ID
```


指定用于分组其他导航快捷方式的导航快捷方式的 ID。区域：Configuration 规范名称：PidTagWlinkGroupHeaderID 备用名称：

### WLINK_GROUP_NAME {#WLINK-GROUP-NAME}
```
public static final PidTagPropertyDescriptor WLINK_GROUP_NAME
```


指定与快捷方式关联的组标题的 PidTagNormalizedSubject（第 2.803 节）的值。区域：Configuration 规范名称：PidTagWlinkGroupName 备用名称：PR\_WLINK\_GROUP\_NAME

### WLINK_ORDINAL {#WLINK-ORDINAL}
```
public static final PidTagPropertyDescriptor WLINK_ORDINAL
```


指定用于按字典顺序对快捷方式进行排序的可变长度二进制属性。区域：Configuration 规范名称：PidTagWlinkOrdinal 备用名称：PR\_WLINK\_ORDINAL

### WLINK_RECORD_KEY {#WLINK-RECORD-KEY}
```
public static final PidTagPropertyDescriptor WLINK_RECORD_KEY
```


指定快捷方式指向的文件夹的 PidTagRecordKey 属性（第 2.901 节）的值。区域：Configuration 规范名称：PidTagWlinkRecordKey 备用名称：PR\_WLINK\_RECKEY

### WLINK_RO_GROUP_TYPE {#WLINK-RO-GROUP-TYPE}
```
public static final PidTagPropertyDescriptor WLINK_RO_GROUP_TYPE
```


指定组标题的类型。区域：Configuration 规范名称：PidTagWlinkROGroupType 备用名称：PR\_WLINK\_RO\_GROUP\_TYPE

### WLINK_SAVE_STAMP {#WLINK-SAVE-STAMP}
```
public static final PidTagPropertyDescriptor WLINK_SAVE_STAMP
```


指定一个整数，使客户端能够高度概率地判断导航快捷方式是否由当前客户端会话保存。区域：Configuration 规范名称：PidTagWlinkSaveStamp 备用名称：

### WLINK_SECTION {#WLINK-SECTION}
```
public static final PidTagPropertyDescriptor WLINK_SECTION
```


指定快捷方式应分组的节。区域：Configuration 标准名称：PidTagWlinkSection 替代名称：PR\_WLINK\_SECTION

### WLINK_STORE_ENTRY_ID {#WLINK-STORE-ENTRY-ID}
```
public static final PidTagPropertyDescriptor WLINK_STORE_ENTRY_ID
```


指定快捷方式指向的文件夹的 PidTagStoreEntryId 属性（第 2.1018 节）的值。区域：Configuration 标准名称：PidTagWlinkStoreEntryId 替代名称：PR\_WLINK\_STORE\_ENTRYID

### WLINK_TYPE {#WLINK-TYPE}
```
public static final PidTagPropertyDescriptor WLINK_TYPE
```


指定导航快捷方式的类型。区域：Configuration 标准名称：PidTagWlinkType 替代名称：PR\_WLINK\_TYPE

### WORD_COUNT {#WORD-COUNT}
```
public static final PidNamePropertyDescriptor WORD_COUNT
```


指定附加到 Document 对象的文件的字数。区域：Common 标准名称：PidNameWordCount 替代名称：urn:schemas-microsoft-com:office:office\#Words

### WORK_ADDRESS {#WORK-ADDRESS}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS
```


指定联系人的工作地址的完整地址。区域：Contact Properties 标准名称：PidLidWorkAddress 替代名称：dispidWorkAddress

### WORK_ADDRESS_CITY {#WORK-ADDRESS-CITY}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_CITY
```


指定联系人的工作地址的城市或地区部分。区域：Contact Properties 标准名称：PidLidWorkAddressCity 替代名称：dispidWorkAddressCity

### WORK_ADDRESS_COUNTRY {#WORK-ADDRESS-COUNTRY}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_COUNTRY
```


指定联系人的工作地址的国家或地区部分。区域：Contact Properties 标准名称：PidLidWorkAddressCountry 替代名称：dispidWorkAddressCountry

### WORK_ADDRESS_COUNTRY_CODE {#WORK-ADDRESS-COUNTRY-CODE}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_COUNTRY_CODE
```


指定联系人的工作地址的国家代码部分。区域：Contact Properties 标准名称：PidLidWorkAddressCountryCode 替代名称：dispidWorkAddressCountryCode

### WORK_ADDRESS_POSTAL_CODE {#WORK-ADDRESS-POSTAL-CODE}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_POSTAL_CODE
```


指定联系人的工作地址的邮政编码（ZIP 码）部分。区域：Contact Properties 标准名称：PidLidWorkAddressPostalCode 替代名称：dispidWorkAddressPostalCode

### WORK_ADDRESS_POST_OFFICE_BOX {#WORK-ADDRESS-POST-OFFICE-BOX}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_POST_OFFICE_BOX
```


指定联系人的工作地址的邮政信箱部分。区域：Contact Properties 标准名称：PidLidWorkAddressPostOfficeBox 替代名称：dispidWorkAddressPostOfficeBox

### WORK_ADDRESS_STATE {#WORK-ADDRESS-STATE}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_STATE
```


指定联系人的工作地址的州或省份部分。区域：Contact Properties 标准名称：PidLidWorkAddressState 替代名称：dispidWorkAddressState

### WORK_ADDRESS_STREET {#WORK-ADDRESS-STREET}
```
public static final PidLidPropertyDescriptor WORK_ADDRESS_STREET
```


指定联系人的工作地址的街道部分。区域：Contact Properties 标准名称：PidLidWorkAddressStreet 替代名称：dispidWorkAddressStreet

### X4_00_CONTENT_TYPE {#X4-00-CONTENT-TYPE}
```
public static final PidTagPropertyDescriptor X4_00_CONTENT_TYPE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_X400\_CONTENT\_TYPE

### X4_00_DEFERRED_DELIVERY_CANCEL {#X4-00-DEFERRED-DELIVERY-CANCEL}
```
public static final PidTagPropertyDescriptor X4_00_DEFERRED_DELIVERY_CANCEL
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_X400\_DEFERRED\_DELIVERY\_CANCEL

### X4_00_ENVELOPE_TYPE {#X4-00-ENVELOPE-TYPE}
```
public static final PidTagPropertyDescriptor X4_00_ENVELOPE_TYPE
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_X400\_ENVELOPE\_TYPE

### XPOS {#XPOS}
```
public static final PidTagPropertyDescriptor XPOS
```


Microsoft® Exchange 定义此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称：PR\_XPOS

### X_CALL_ID {#X-CALL-ID}
```
public static final PidNamePropertyDescriptor X_CALL_ID
```


包含与电话呼叫关联的唯一标识符。区域：Unified Messaging 标准名称：PidNameXCallId 替代名称：

### X_FAX_NUMBER_OF_PAGES {#X-FAX-NUMBER-OF-PAGES}
```
public static final PidNamePropertyDescriptor X_FAX_NUMBER_OF_PAGES
```


指定作为传真消息的附件中包含的离散页面数量。区域：Unified Messaging 标准名称：PidNameXFaxNumberOfPages 替代名称：

### X_REQUIRE_PROTECTED_PLAY_ON_PHONE {#X-REQUIRE-PROTECTED-PLAY-ON-PHONE}
```
public static final PidNamePropertyDescriptor X_REQUIRE_PROTECTED_PLAY_ON_PHONE
```


指示客户端仅在电话上呈现该消息。区域：Unified Messaging 标准名称：PidNameXRequireProtectedPlayOnPhone 替代名称：

### X_SENDER_TELEPHONE_NUMBER {#X-SENDER-TELEPHONE-NUMBER}
```
public static final PidNamePropertyDescriptor X_SENDER_TELEPHONE_NUMBER
```


包含与语音邮件关联的来电者电话号码。区域：Unified Messaging 标准名称：PidNameXSenderTelephoneNumber 替代名称：

### X_SHARING_BROWSE_URL {#X-SHARING-BROWSE-URL}
```
public static final PidNamePropertyDescriptor X_SHARING_BROWSE_URL
```


包含服务器会忽略的值，无论客户端生成何种值。区域：Sharing 标准名称：PidNameXSharingBrowseUrl 替代名称：

### X_SHARING_CAPABILITIES {#X-SHARING-CAPABILITIES}
```
public static final PidNamePropertyDescriptor X_SHARING_CAPABILITIES
```


包含 PidLidSharingCapabilities 属性（第 2.237 节）值的字符串表示。区域：Sharing 标准名称：PidNameXSharingCapabilities 替代名称：

### X_SHARING_CONFIG_URL {#X-SHARING-CONFIG-URL}
```
public static final PidNamePropertyDescriptor X_SHARING_CONFIG_URL
```


包含与 PidLidSharingConfigurationUrl 属性（第 2.238 节）相同的值。区域：Sharing 标准名称：PidNameXSharingConfigUrl 替代名称：

### X_SHARING_EXENDED_CAPS {#X-SHARING-EXENDED-CAPS}
```
public static final PidNamePropertyDescriptor X_SHARING_EXENDED_CAPS
```


包含服务器会忽略的值，无论客户端生成何种值。区域：Sharing 标准名称：PidNameXSharingExendedCaps 替代名称：

### X_SHARING_FLAVOR {#X-SHARING-FLAVOR}
```
public static final PidNamePropertyDescriptor X_SHARING_FLAVOR
```


包含 PidLidSharingFlavor 属性（第 2.245 节）值的十六进制字符串表示。区域：Sharing 标准名称：PidNameXSharingFlavor 替代名称：

### X_SHARING_INSTANCE_GUID {#X-SHARING-INSTANCE-GUID}
```
public static final PidNamePropertyDescriptor X_SHARING_INSTANCE_GUID
```


包含一个无论客户端生成什么值，服务器都会忽略的值。区域：Sharing 标准名称：PidNameXSharingInstanceGuid 替代名称：

### X_SHARING_LOCAL_TYPE {#X-SHARING-LOCAL-TYPE}
```
public static final PidNamePropertyDescriptor X_SHARING_LOCAL_TYPE
```


包含与 PidLidSharingLocalType 属性（第 2.259 节）相同的值。区域：Sharing 标准名称：PidNameXSharingLocalType 替代名称：

### X_SHARING_PROVIDER_GUID {#X-SHARING-PROVIDER-GUID}
```
public static final PidNamePropertyDescriptor X_SHARING_PROVIDER_GUID
```


包含 PidLidSharingProviderGuid 属性值的十六进制字符串表示（第 2.266 节）。区域：Sharing 标准名称：PidNameXSharingProviderGuid 替代名称：

### X_SHARING_PROVIDER_NAME {#X-SHARING-PROVIDER-NAME}
```
public static final PidNamePropertyDescriptor X_SHARING_PROVIDER_NAME
```


包含与 PidLidSharingProviderName 属性（第 2.267 节）相同的值。区域：Sharing 标准名称：PidNameXSharingProviderName 替代名称：

### X_SHARING_PROVIDER_URL {#X-SHARING-PROVIDER-URL}
```
public static final PidNamePropertyDescriptor X_SHARING_PROVIDER_URL
```


包含与 PidLidSharingProviderUrl 属性（第 2.268 节）相同的值。区域：Sharing 标准名称：PidNameXSharingProviderUrl 替代名称：

### X_SHARING_REMOTE_NAME {#X-SHARING-REMOTE-NAME}
```
public static final PidNamePropertyDescriptor X_SHARING_REMOTE_NAME
```


包含与 PidLidSharingRemoteName 属性（第 2.277 节）相同的值。区域：Sharing 标准名称：PidNameXSharingRemoteName 替代名称：

### X_SHARING_REMOTE_PATH {#X-SHARING-REMOTE-PATH}
```
public static final PidNamePropertyDescriptor X_SHARING_REMOTE_PATH
```


包含一个无论客户端生成什么值，服务器都会忽略的值。区域：Sharing 标准名称：PidNameXSharingRemotePath 替代名称：

### X_SHARING_REMOTE_STORE_UID {#X-SHARING-REMOTE-STORE-UID}
```
public static final PidNamePropertyDescriptor X_SHARING_REMOTE_STORE_UID
```


包含与 PidLidSharingRemoteStoreUid 属性（第 2.282 节）相同的值。区域：Sharing 标准名称：PidNameXSharingRemoteStoreUid 替代名称：

### X_SHARING_REMOTE_TYPE {#X-SHARING-REMOTE-TYPE}
```
public static final PidNamePropertyDescriptor X_SHARING_REMOTE_TYPE
```


包含与 PidLidSharingRemoteType 属性（第 2.281 节）相同的值。区域：Sharing 标准名称：PidNameXSharingRemoteType 替代名称：

### X_SHARING_REMOTE_UID {#X-SHARING-REMOTE-UID}
```
public static final PidNamePropertyDescriptor X_SHARING_REMOTE_UID
```


包含与 PidLidSharingRemoteUid 属性（第 2.282 节）相同的值。区域：Sharing 标准名称：PidNameXSharingRemoteUid 替代名称：

### X_VOICE_MESSAGE_ATTACHMENT_ORDER {#X-VOICE-MESSAGE-ATTACHMENT-ORDER}
```
public static final PidNamePropertyDescriptor X_VOICE_MESSAGE_ATTACHMENT_ORDER
```


包含作为消息一部分播放的音频文件附件名称列表，顺序为逆序。区域：Unified Messaging 标准名称：PidNameXVoiceMessageAttachmentOrder 替代名称：

### X_VOICE_MESSAGE_DURATION {#X-VOICE-MESSAGE-DURATION}
```
public static final PidNamePropertyDescriptor X_VOICE_MESSAGE_DURATION
```


指定附件音频消息的长度（秒）。区域：Unified Messaging 标准名称：PidNameXVoiceMessageDuration 替代名称：

### X_VOICE_MESSAGE_SENDER_NAME {#X-VOICE-MESSAGE-SENDER-NAME}
```
public static final PidNamePropertyDescriptor X_VOICE_MESSAGE_SENDER_NAME
```


包含通过语音网络来电显示系统提供的、留下附件语音邮件的呼叫者姓名。区域：Unified Messaging 标准名称：PidNameXVoiceMessageSenderName 替代名称：

### YEAR_INTERVAL {#YEAR-INTERVAL}
```
public static final PidLidPropertyDescriptor YEAR_INTERVAL
```


指示约会或会议的年度间隔。区域：Meetings 标准名称：PidLidYearInterval 替代名称：LID\_YEAR\_INTERVAL

### YOMI_COMPANY_NAME {#YOMI-COMPANY-NAME}
```
public static final PidLidPropertyDescriptor YOMI_COMPANY_NAME
```


指定联系人的公司名称的音标发音。区域：Contact Properties 标准名称：PidLidYomiCompanyName 替代名称：dispidYomiCompanyName

### YOMI_FIRST_NAME {#YOMI-FIRST-NAME}
```
public static final PidLidPropertyDescriptor YOMI_FIRST_NAME
```


指定联系人的名字的音标发音。区域：Contact Properties 标准名称：PidLidYomiFirstName 替代名称：dispidYomiFirstName

### YOMI_LAST_NAME {#YOMI-LAST-NAME}
```
public static final PidLidPropertyDescriptor YOMI_LAST_NAME
```


指定联系人的姓氏的音标发音。区域：Contact Properties 标准名称：PidLidYomiLastName 替代名称：dispidYomiLastName

### YPOS {#YPOS}
```
public static final PidTagPropertyDescriptor YPOS
```


Microsoft® Exchange 定义了此属性，供 Microsoft Exchange Server 和 Microsoft Exchange Client 使用。标准名称： 替代名称： PR\_YPOS

### add(PropertyDescriptor item) {#add-com.aspose.email.PropertyDescriptor-}
```
public final void add(PropertyDescriptor item)
```


列表为只读。不支持此操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 要添加到 System.Collections.Generic.ICollection 的对象。 |

### clear() {#clear--}
```
public final void clear()
```


列表为只读。不支持此操作。

### contains(PropertyDescriptor item) {#contains-com.aspose.email.PropertyDescriptor-}
```
public final boolean contains(PropertyDescriptor item)
```


确定 System.Collections.Generic.ICollection 是否包含特定值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 要在 System.Collections.Generic.ICollection 中定位的对象。 |

**Returns:**
布尔值 - 如果在 System.Collections.Generic.ICollection 中找到项目则为 true；否则为 false。
### copyTo(PropertyDescriptor[] array, int arrayIndex) {#copyTo-com.aspose.email.PropertyDescriptor---int-}
```
public final void copyTo(PropertyDescriptor[] array, int arrayIndex)
```


列表为只读。不支持此操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| array | [PropertyDescriptor\[\]](../../com.aspose.email/propertydescriptor) | 从 System.Collections.Generic.ICollection 复制的元素的目标是一维 System.Array。该 System.Array 必须使用零基索引。 |
| arrayIndex | int | 复制开始时数组中的零基索引。 |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### find(System.Guid[] propertySets) {#find-com.aspose.ms.System.Guid...-}
```
public PropertyDescriptor[] find(System.Guid[] propertySets)
```


根据其 PropertySet 在列表中查找属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 属性集合 | com.aspose.ms.System.Guid[] | 要查找的 PropertySet |

**Returns:**
com.aspose.email.PropertyDescriptor[] - 如果在列表中找到具有所需 PropertySet 的对象，则为 [PropertyDescriptor](../../com.aspose.email/propertydescriptor) 对象数组；否则为空数组。
### find(int id) {#find-int-}
```
public final PidTagPropertyDescriptor[] find(int id)
```


在列表中查找 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 要查找的 id |

**Returns:**
com.aspose.email.PidTagPropertyDescriptor[] - 如果在列表中找到具有定义标签的对象，则为 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 对象数组；否则为空数组。
### find(int id, int type) {#find-int-int-}
```
public final PidTagPropertyDescriptor find(int id, int type)
```


在列表中查找 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| id | int | 要查找的 id |
| type | int | 属性的数据类型 |

**Returns:**
[PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) - [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) object with defined tag if found in the list; otherwise null.
### find(String name) {#find-java.lang.String-}
```
public final PropertyDescriptor find(String name)
```


在列表中查找具有指定名称的属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 用于引用该属性的名称。 |

**Returns:**
[PropertyDescriptor](../../com.aspose.email/propertydescriptor) - [PropertyDescriptor](../../com.aspose.email/propertydescriptor) object if found in the list; otherwise null.
### find(String name, int type, UUID propertySet) {#find-java.lang.String-int-java.util.UUID-}
```
public final PidNamePropertyDescriptor find(String name, int type, UUID propertySet)
```


根据所需参数在列表中查找 [PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) 属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 属性的名称 |
| type | int | 属性的数据类型 |
| propertySet | java.util.UUID | 属性的 PropertySet |

**Returns:**
[PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) - [PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) object if found in the list; otherwise null.
### find(String name, UUID propertySet) {#find-java.lang.String-java.util.UUID-}
```
public final PidNamePropertyDescriptor find(String name, UUID propertySet)
```


根据所需参数在列表中查找 [PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) 属性。这是一个简化的搜索操作，不进行数据类型比较。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 属性的名称 |
| propertySet | java.util.UUID | 属性的 PropertySet |

**Returns:**
[PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) - [PidNamePropertyDescriptor](../../com.aspose.email/pidnamepropertydescriptor) object if found in the list; otherwise null.
### find(long tag) {#find-long-}
```
public final PidTagPropertyDescriptor find(long tag)
```


在列表中查找 [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) 属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 要查找的 Tag |

**Returns:**
[PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) - [PidTagPropertyDescriptor](../../com.aspose.email/pidtagpropertydescriptor) object with defined tag if found in the list; otherwise null.
### find(long lid, int type, UUID propertySet) {#find-long-int-java.util.UUID-}
```
public final PidLidPropertyDescriptor find(long lid, int type, UUID propertySet)
```


根据所需参数在列表中查找 [PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) 属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lid | long | 属性的 Long id |
| type | int | 属性的数据类型 |
| propertySet | java.util.UUID | 属性的 PropertySet |

**Returns:**
[PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) - [PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) object if found in the list; otherwise null.
### find(long lid, UUID propertySet) {#find-long-java.util.UUID-}
```
public final PidLidPropertyDescriptor find(long lid, UUID propertySet)
```


根据所需参数在列表中查找 [PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) 属性。这是一个简化的搜索操作，不进行数据类型比较。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lid | long | 属性的 Long id |
| propertySet | java.util.UUID | 属性的 PropertySet |

**Returns:**
[PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) - [PidLidPropertyDescriptor](../../com.aspose.email/pidlidpropertydescriptor) object if found in the list; otherwise null.
### findOrGetCurrent(PropertyDescriptor item) {#findOrGetCurrent-com.aspose.email.PropertyDescriptor-}
```
public final PropertyDescriptor findOrGetCurrent(PropertyDescriptor item)
```


在列表中查找具有规范名称的属性

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 要搜索的属性描述符 |

**Returns:**
[PropertyDescriptor](../../com.aspose.email/propertydescriptor) - [PropertyDescriptor](../../com.aspose.email/propertydescriptor) object if found in the list; otherwise [PropertyDescriptor](../../com.aspose.email/propertydescriptor) object from parameter.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDefaultValues() {#getDefaultValues--}
```
public static KnownPropertyList getDefaultValues()
```


获取包含所有属性的 PropertyList。

**Returns:**
[KnownPropertyList](../../com.aspose.email/knownpropertylist) - Returns instance of PropertyList.
### getValues() {#getValues--}
```
public static KnownPropertyList getValues()
```


获取包含所有属性的 PropertyList。

**Returns:**
[KnownPropertyList](../../com.aspose.email/knownpropertylist) - Returns instance of PropertyList.
### get_Item(int index) {#get-Item-int-}
```
public final PropertyDescriptor get_Item(int index)
```


获取指定索引处的元素。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | int | 要获取或设置的元素的零基索引。 |

**Returns:**
[PropertyDescriptor](../../com.aspose.email/propertydescriptor) - The property is set and the System.Collections.Generic.IList is read-only.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### indexOf(PropertyDescriptor item) {#indexOf-com.aspose.email.PropertyDescriptor-}
```
public final int indexOf(PropertyDescriptor item)
```


确定 System.Collections.Generic.IList 中特定项的索引。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 要在 System.Collections.Generic.IList 中定位的对象。 |

**Returns:**
int - 如果在列表中找到该项，则返回其索引；否则为 -1。
### indexOf(String name) {#indexOf-java.lang.String-}
```
public final int indexOf(String name)
```


确定 System.Collections.Generic.IList 中特定项的索引。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| name | java.lang.String | 用于引用该属性的名称。 |

**Returns:**
int - 如果在列表中找到该项，则返回其索引；否则为 -1。
### insert(int index, PropertyDescriptor item) {#insert-int-com.aspose.email.PropertyDescriptor-}
```
public final void insert(int index, PropertyDescriptor item)
```


列表为只读。不支持此操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | int | 应插入项的零基索引。 |
| item | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 要插入到 System.Collections.Generic.IList 的对象。 |

### isReadOnly() {#isReadOnly--}
```
public final boolean isReadOnly()
```


如果 System.Collections.Generic.ICollection 为只读，则为 true；否则为 false。

**Returns:**
boolean
### iterator() {#iterator--}
```
public final System.Collections.Generic.IGenericEnumerator<PropertyDescriptor> iterator()
```


返回一个遍历集合的枚举器。

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.email.PropertyDescriptor> - 可用于遍历集合的 System.Collections.Generic.IEnumerator。
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### remove(PropertyDescriptor item) {#remove-com.aspose.email.PropertyDescriptor-}
```
public final boolean remove(PropertyDescriptor item)
```


列表为只读。不支持此操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| item | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 要从 System.Collections.Generic.ICollection 中移除的对象。 |

**Returns:**
boolean - 如果成功从 System.Collections.Generic.ICollection 中移除该项，则为 true；否则为 false。如果在原始 System.Collections.Generic.ICollection 中未找到该项，此方法也返回 false。
### removeAt(int index) {#removeAt-int-}
```
public final void removeAt(int index)
```


列表为只读。不支持此操作。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | int | 要移除的项的零基索引。 |

### set_Item(int index, PropertyDescriptor value) {#set-Item-int-com.aspose.email.PropertyDescriptor-}
```
public final void set_Item(int index, PropertyDescriptor value)
```


获取指定索引处的元素。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 索引 | int | 要获取或设置的元素的零基索引。 |
| value | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) |  |

### size() {#size--}
```
public final int size()
```


获取 System.Collections.Generic.ICollection 中包含的元素数量。

**Returns:**
int
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

