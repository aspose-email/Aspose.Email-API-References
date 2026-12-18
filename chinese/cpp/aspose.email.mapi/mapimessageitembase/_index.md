---
title: "Aspose::Email::Mapi::MapiMessageItemBase 类"
linktitle: "MapiMessageItemBase"
articleTitle: "MapiMessageItemBase"
second_title: "Aspose.Email for C++"
description: "表示所有 MapiMessageItem 类的基类，并保留 mapi 属性、附件、收件人的公共集合。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.mapi/mapimessageitembase/
---

## MapiMessageItemBase class

**Inherits:** Aspose::Email::Mapi::MapiPropertyContainer, Aspose::Email::Mapi::IMapiMessageItem

表示所有 MapiMessageItem 类的基类，并保留 mapi 属性、附件、收件人的公共集合。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [MapiMessageItemBase (2 overloads)](./mapimessageitembase/) | 初始化 MapiMessageItemBase 类的新实例。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddNamedProperty (15 overloads)](./addnamedproperty/) | 添加具名 bool 属性。 |
| [AddNamedPropertyLong (2 overloads)](./addnamedpropertylong/) | 添加命名的 long 属性。 |
| [AddNamedPropertyToEmbeddedMsg](./addnamedpropertytoembeddedmsg/) | 将命名属性添加到嵌入的消息中。 |
| [CheckIsDisposed](./checkisdisposed/) | 检查对象是否已释放，如果是则抛出异常。 |
| [ConvertToMapiMessage](./converttomapimessage/) | 将项目转换为 MapiMessage。设置 MessageClass、Subject、Mileage 和 Billing。 |
| [CreateNamedProperty](./createnamedproperty/) |  |
| [Dispose](./dispose/) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [get_Attachments](./get_attachments/) | 获取消息中的附件。 |
| [get_Billing](./get_billing/) | 包含与项目关联的计费信息。 |
| [get_Body](./get_body/) | 获取消息文本。 |
| [get_BodyHtml](./get_bodyhtml/) | 获取消息的 BodyRtf 并转换为 HTML（如果存在），否则返回空字符串。 |
| [get_BodyRtf](./get_bodyrtf/) | 获取 RTF 格式的消息文本。 |
| [get_BodyType](./get_bodytype/) | 获取正文的类型。 |
| [get_Categories](./get_categories/) | 包含消息对象的关键字或类别。 |
| [get_Companies](./get_companies/) | 包含与项目关联的公司的名称。 |
| [get_ItemId](./get_itemid/) | 项目 ID，供服务器使用。 |
| [get_MessageClass](./get_messageclass/) | 获取区分大小写的字符串，以标识发送者定义的消息类，例如 IPM.Note。消息类指定消息的类型、目的或内容。 |
| [get_Mileage](./get_mileage/) | 包含与项目关联的里程信息。 |
| [get_NamedProperties](./get_namedproperties/) | 获取消息的命名属性。 |
| [get_NamedPropertyMapping](./get_namedpropertymapping/) | 获取命名属性映射。 |
| [get_PropertyStream](./get_propertystream/) | 获取属性流。 |
| [get_Recipients](./get_recipients/) | 获取消息的收件人。 |
| [get_Sensitivity](./get_sensitivity/) | 获取灵敏度。 |
| [get_Subject](./get_subject/) | 获取消息的主题。 |
| [get_SubjectPrefix](./get_subjectprefix/) | 获取主题前缀，通常指示对消息的某种操作，例如转发时的 "FW: "。 |
| [get_SubStorages](./get_substorages/) | 获取子存储。 |
| [get_SupportedType](./get_supportedtype/) | 获取受支持的项类型。 |
| [get_VentureLicenseObj](./get_venturelicenseobj/) | 这会存储风险许可状态，而不是使用两个明显的字段，例如水印的字符串值和指示许可证是否已设置的值。 |
| [GetFlags](./getflags/) |  |
| [GetProperty](./getproperty/) | 通过属性描述符获取 MAPI 属性。 |
| [GetTagFromNamedProperty (4 overloads)](./gettagfromnamedproperty/) | 从命名属性获取标签。 |
| [InitNamedPropertyMappingStorage](./initnamedpropertymappingstorage/) | 初始化命名属性映射存储。 |
| [RemoveProperty](./removeproperty/) | 提供从所有集合中正确移除属性的功能。 |
| [set_Attachments](./set_attachments/) | 获取消息中的附件。 |
| [set_Billing](./set_billing/) | 包含与项目关联的计费信息。 |
| [set_Body](./set_body/) | 获取消息文本。 |
| [set_BodyRtf](./set_bodyrtf/) | 设置 RTF 格式的消息文本。 |
| [set_Categories](./set_categories/) | 包含消息对象的关键字或类别。 |
| [set_Companies](./set_companies/) | 包含与项目关联的公司的名称。 |
| [set_ItemId](./set_itemid/) | 项目 ID，供服务器使用。 |
| [set_MessageClass](./set_messageclass/) | 获取区分大小写的字符串，以标识发送者定义的消息类，例如 IPM.Note。消息类指定消息的类型、目的或内容。 |
| [set_Mileage](./set_mileage/) | 包含与项目关联的里程信息。 |
| [set_Recipients](./set_recipients/) | 获取消息的收件人。 |
| [set_Sensitivity](./set_sensitivity/) | 获取灵敏度。 |
| [set_Subject](./set_subject/) | 设置消息的主题。 |
| [SetBodyContent (2 overloads)](./setbodycontent/) | 设置正文的内容。 |
| [SetBodyRtf](./setbodyrtf/) | 获取或设置 RTF 格式的消息文本。 |
| [SetMessageFlags](./setmessageflags/) | 设置消息标志。 |
| [SetNamedPropertyMapping](./setnamedpropertymapping/) | 设置命名属性映射。 |
| [SetPriority](./setpriority/) | 为 MapiMessageItemBase 设置 MailPriority 值。更多信息请参阅 PidTagPriority MAPI 属性：https://msdn.microsoft.com/en-us/library/ee159473(v=exchg.80).aspx 更多信息请参阅 PidTagImportance MAPI 属性：https://msdn.microsoft.com/en-us/library/ee237166(v=exchg.80).aspx |
| [SetProperty](./setproperty/) | 设置 MAPI 属性。 |
| [SetsIMapiMessageItemMembers](./setsimapimessageitemmembers/) | 设置 MessageClass、Body 和 Subject。 |
| [SetStringNamedProperty](./setstringnamedproperty/) |  |
| [SetVentureLicense](./setventurelicense/) | 所有 Aspose 产品都应实现此方法。该方法由 GroupDocs 产品调用，以指示 GroupDocs 本身是否已授权并指定自定义水印。当 GroupDocs 已授权时，即使 Aspose 产品未授权，此文档实例也应表现为已授权。 |
| [TryGetNamedProperty](./trygetnamedproperty/) | 如果 MapiNamedPropertyMappingStorage 可用，则初始化并返回 MapiNamedProperty，否则返回 null。 |
| [UpdateDisplayNames](./updatedisplaynames/) | 更新显示名称。 |
| [UpdateHasAttach](./updatehasattach/) | 更新 PR_HASATTACH 属性值。 |
| [Aspose::Email::Clients::Exchange::WebService::ContactEwsConverter](./asposeemailclientsexchangewebservicecontactewsconverter/) |  |
| [Aspose::Email::Clients::Exchange::WebService::EwsConverterUtils](./asposeemailclientsexchangewebserviceewsconverterutils/) |  |
| [Aspose::Email::Clients::Exchange::WebService::Implementation::Contacts::Create::EwsClientContactCreate](./asposeemailclientsexchangewebserviceimplementationcontactscreateewsclientcontactcreate/) |  |
| [Aspose::Email::Clients::Exchange::WebService::Implementation::Contacts::Update::EwsClientContactUpdate](./asposeemailclientsexchangewebserviceimplementationcontactsupdateewsclientcontactupdate/) |  |
| [Aspose::Email::Clients::Exchange::WebService::Implementation::Notes::Create::EwsClientNoteCreate](./asposeemailclientsexchangewebserviceimplementationnotescreateewsclientnotecreate/) |  |
| [Aspose::Email::Clients::Exchange::WebService::NoteEwsConverter](./asposeemailclientsexchangewebservicenoteewsconverter/) |  |
| [Aspose::Email::Clients::Graph::GraphClientV1](./asposeemailclientsgraphgraphclientv1/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::SendMessageCommand](./asposeemailclientsgraphv1commandssendmessagecommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::UpdateContactCommand](./asposeemailclientsgraphv1commandsupdatecontactcommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::UpdateMessageCommand](./asposeemailclientsgraphv1commandsupdatemessagecommand/) |  |
| [Aspose::Email::Clients::Graph::V1::Commands::UpdateTodoTaskCommand](./asposeemailclientsgraphv1commandsupdatetodotaskcommand/) |  |
| [Aspose::Email::Storage::Olm::MapiMessageIterator](./asposeemailstorageolmmapimessageiterator/) |  |
| [Aspose::Email::Storage::Olm::OlmStorage](./asposeemailstorageolmolmstorage/) |  |
| [Aspose::Email::Storage::Pst::FolderInfo](./asposeemailstoragepstfolderinfo/) |  |
| [Aspose::Email::Storage::Pst::Ltp::LtpDoer](./asposeemailstoragepstltpltpdoer/) |  |
| [Aspose::Email::Storage::Pst::PersonalStorage](./asposeemailstoragepstpersonalstorage/) |  |
| [Aspose::Email::Storage::Pst::PstDoer](./asposeemailstoragepstpstdoer/) |  |
| [Aspose::Email::Tnef::TnefAttachment](./asposeemailtneftnefattachment/) |  |
| [Aspose::Email::Tools::ContactConverter](./asposeemailtoolscontactconverter/) |  |
| [Aspose::Email::Tools::ForwardMessageBuilder](./asposeemailtoolsforwardmessagebuilder/) |  |
| [Aspose::Email::Tools::MessageConverter](./asposeemailtoolsmessageconverter/) |  |
| [Aspose::Email::Tools::ResponseMessageBuilder](./asposeemailtoolsresponsemessagebuilder/) |  |
| [ClearSignedMailMessageInterpretor](./clearsignedmailmessageinterpretor/) |  |
| [MailMessageInterpretor](./mailmessageinterpretor/) |  |
| [MapiCalendar](./mapicalendar/) |  |
| [MapiCalendarEventRecurrence](./mapicalendareventrecurrence/) |  |
| [MapiCalendarExceptionInfo](./mapicalendarexceptioninfo/) |  |
| [MapiContact](./mapicontact/) |  |
| [MapiContactPhoto](./mapicontactphoto/) |  |
| [MapiDistributionList](./mapidistributionlist/) |  |
| [MapiJournal](./mapijournal/) |  |
| [MapiMessage](./mapimessage/) |  |
| [MapiMessagePropertyStream](./mapimessagepropertystream/) |  |
| [MapiMessageReader](./mapimessagereader/) |  |
| [MapiNote](./mapinote/) |  |
| [MapiTask](./mapitask/) |  |
| [OpaqueSignedMailMessageInterpretor](./opaquesignedmailmessageinterpretor/) |  |
| [OutlookUtil](./outlookutil/) |  |
| [TaskMailMessageInterpretor](./taskmailmessageinterpretor/) |  |
| [attachments](./attachments/) | 附件的集合。 |
| [namedPropertyMappingStorage](./namedpropertymappingstorage/) | 已命名属性映射存储。 |
| [recipients](./recipients/) | 收件人的集合。 |

