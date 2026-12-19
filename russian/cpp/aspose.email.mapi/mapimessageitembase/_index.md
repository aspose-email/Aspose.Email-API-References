---
title: "Aspose::Email::Mapi::MapiMessageItemBase класс"
linktitle: "MapiMessageItemBase"
articleTitle: "MapiMessageItemBase"
second_title: "Aspose.Email for C++"
description: "Представляет базовый класс для всех классов MapiMessageItem и хранит общие коллекции свойств mapi, вложений, получателей."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapimessageitembase/
---

## MapiMessageItemBase class

**Inherits:** Aspose::Email::Mapi::MapiPropertyContainer, Aspose::Email::Mapi::IMapiMessageItem

Представляет базовый класс для всех классов MapiMessageItem и хранит общие коллекции свойств mapi, вложений, получателей.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiMessageItemBase (2 overloads)](./mapimessageitembase/) | Инициализирует новый экземпляр класса MapiMessageItemBase. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddNamedProperty (15 overloads)](./addnamedproperty/) | Добавляет именованное логическое свойство. |
| [AddNamedPropertyLong (2 overloads)](./addnamedpropertylong/) | Добавляет именованное целочисленное свойство типа long. |
| [AddNamedPropertyToEmbeddedMsg](./addnamedpropertytoembeddedmsg/) | Добавляет именованное свойство во вложенное сообщение. |
| [CheckIsDisposed](./checkisdisposed/) | Проверяет, освобожден ли объект, и в этом случае генерирует исключение. |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует элемент в MapiMessage. Устанавливает MessageClass, Subject, Mileage и Billing. |
| [CreateNamedProperty](./createnamedproperty/) |  |
| [Dispose](./dispose/) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [get_Attachments](./get_attachments/) | Получает вложения в сообщении. |
| [get_Billing](./get_billing/) | Содержит информацию о выставлении счета, связанную с элементом. |
| [get_Body](./get_body/) | Получает текст сообщения. |
| [get_BodyHtml](./get_bodyhtml/) | Получает BodyRtf сообщения, преобразованный в HTML, если присутствует, иначе возвращает пустую строку. |
| [get_BodyRtf](./get_bodyrtf/) | Получает текст сообщения в формате RTF. |
| [get_BodyType](./get_bodytype/) | Получает тип тела. |
| [get_Categories](./get_categories/) | Содержит ключевые слова или категории для объекта сообщения. |
| [get_Companies](./get_companies/) | Содержит названия компаний, связанных с элементом. |
| [get_ItemId](./get_itemid/) | Идентификатор элемента, используется с сервером |
| [get_MessageClass](./get_messageclass/) | Получает чувствительную к регистру строку, идентифицирующую определённый отправителем класс сообщения, например IPM.Note. Класс сообщения указывает тип, назначение или содержание сообщения. |
| [get_Mileage](./get_mileage/) | Содержит информацию о пробеге, связанную с элементом. |
| [get_NamedProperties](./get_namedproperties/) | Получает именованные свойства сообщения. |
| [get_NamedPropertyMapping](./get_namedpropertymapping/) | Получает сопоставление именованных свойств. |
| [get_PropertyStream](./get_propertystream/) | Получает поток свойства. |
| [get_Recipients](./get_recipients/) | Получает получателей сообщения. |
| [get_Sensitivity](./get_sensitivity/) | Получает чувствительность. |
| [get_Subject](./get_subject/) | Получает тему сообщения. |
| [get_SubjectPrefix](./get_subjectprefix/) | Получает префикс темы, который обычно указывает на действие с сообщением, например "FW: " для пересылки. |
| [get_SubStorages](./get_substorages/) | Получает подхранилища. |
| [get_SupportedType](./get_supportedtype/) | Получает поддерживаемый тип элемента. |
| [get_VentureLicenseObj](./get_venturelicenseobj/) | Это сохраняет состояние лицензирования предприятия вместо двух очевидных полей, таких как строковое значение водяного знака и некоторый индикатор, указывающий, установлена ли лицензия. |
| [GetFlags](./getflags/) |  |
| [GetProperty](./getproperty/) | Получает свойство MAPI по дескриптору свойства. |
| [GetTagFromNamedProperty (4 overloads)](./gettagfromnamedproperty/) | Получает тег из именованного свойства. |
| [InitNamedPropertyMappingStorage](./initnamedpropertymappingstorage/) | Инициализирует хранилище сопоставления именованных свойств. |
| [RemoveProperty](./removeproperty/) | Обеспечивает корректное удаление свойства из всех коллекций. |
| [set_Attachments](./set_attachments/) | Получает вложения в сообщении. |
| [set_Billing](./set_billing/) | Содержит информацию о выставлении счета, связанную с элементом. |
| [set_Body](./set_body/) | Получает текст сообщения. |
| [set_BodyRtf](./set_bodyrtf/) | Устанавливает текст сообщения в формате RTF. |
| [set_Categories](./set_categories/) | Содержит ключевые слова или категории для объекта сообщения. |
| [set_Companies](./set_companies/) | Содержит названия компаний, связанных с элементом. |
| [set_ItemId](./set_itemid/) | Идентификатор элемента, используется с сервером |
| [set_MessageClass](./set_messageclass/) | Получает чувствительную к регистру строку, идентифицирующую определённый отправителем класс сообщения, например IPM.Note. Класс сообщения указывает тип, назначение или содержание сообщения. |
| [set_Mileage](./set_mileage/) | Содержит информацию о пробеге, связанную с элементом. |
| [set_Recipients](./set_recipients/) | Получает получателей сообщения. |
| [set_Sensitivity](./set_sensitivity/) | Получает чувствительность. |
| [set_Subject](./set_subject/) | Устанавливает тему сообщения. |
| [SetBodyContent (2 overloads)](./setbodycontent/) | Устанавливает содержимое тела. |
| [SetBodyRtf](./setbodyrtf/) | Получает или устанавливает текст сообщения в формате RTF. |
| [SetMessageFlags](./setmessageflags/) | Устанавливает флаги сообщения. |
| [SetNamedPropertyMapping](./setnamedpropertymapping/) | Устанавливает сопоставление именованных свойств. |
| [SetPriority](./setpriority/) | Устанавливает значение MailPriority для MapiMessageItemBase. Подробнее о свойстве mapi PidTagPriority: https://msdn.microsoft.com/en-us/library/ee159473(v=exchg.80).aspx Подробнее о свойстве mapi PidTagImportance: https://msdn.microsoft.com/en-us/library/ee237166(v=exchg.80).aspx |
| [SetProperty](./setproperty/) | Устанавливает свойство MAPI. |
| [SetsIMapiMessageItemMembers](./setsimapimessageitemmembers/) | Устанавливает MessageClass, Body и Subject. |
| [SetStringNamedProperty](./setstringnamedproperty/) |  |
| [SetVentureLicense](./setventurelicense/) | Все продукты Aspose должны реализовать этот метод. Он вызывается продуктом GroupDocs, чтобы указать, лицензирован ли сам GroupDocs, и задать пользовательский водяной знак. Когда GroupDocs лицензирован, этот экземпляр документа также должен вести себя как лицензированный, даже если продукт Aspose не лицензирован. |
| [TryGetNamedProperty](./trygetnamedproperty/) | Если MapiNamedPropertyMappingStorage доступен, инициализирует и возвращает MapiNamedProperty , иначе null. |
| [UpdateDisplayNames](./updatedisplaynames/) | Обновляет отображаемые имена. |
| [UpdateHasAttach](./updatehasattach/) | Обновляет значение свойства PR_HASATTACH. |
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
| [attachments](./attachments/) | Коллекция вложений. |
| [namedPropertyMappingStorage](./namedpropertymappingstorage/) | Хранилище сопоставления именованных свойств. |
| [recipients](./recipients/) | Коллекция получателей. |

