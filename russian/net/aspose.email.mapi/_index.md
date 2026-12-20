---
title: "Aspose.Email.Mapi"
second_title: "Aspose.Email для .NET справка по API"
description: "Работа с элементами Outlook — сообщениями, контактами, встречами, задачами и заметками — и их свойствами MAPI"
type: docs
weight: 310
url: /ru/net/aspose.email.mapi/
---
Работайте с элементами Outlook — сообщениями, контактами, встречами, задачами и заметками — и их свойствами MAPI.

## Классы

| Класс | Описание |
| --- | --- |
| [ContactSaveOptions](./contactsaveoptions/) | Базовый класс для параметров, контролирующих сохранение контакта. Производные классы выбирают формат: [`VCardSaveOptions`](../aspose.email.personalinfo.vcard/vcardsaveoptions/) для vCard, [`WebDavContactSaveOptions`](../aspose.email.mapi/webdavcontactsaveoptions/) для WebDAV и [`MapiContactSaveOptions`](../aspose.email.mapi/mapicontactsaveoptions/) для MSG. |
| [FileAccessViolationException](./fileaccessviolationexception/) | Исключение, которое выбрасывается, когда файл нельзя открыть, потому что другой процесс уже открыл и заблокировал его. |
| [FollowUpManager](./followupmanager/) | Управляет флагами последующего действия, напоминаниями, категориями и кнопками голосования сообщения в Outlook. |
| [FollowUpOptions](./followupoptions/) | Настройки последующего действия сообщения: флаг, даты, напоминание, категории и кнопки голосования. |
| [InlineAttachmentExtractor](./inlineattachmentextractor/) | Извлекает файлы, упакованные в пакет MSO, например вложение `oledata.mso`, которое Outlook добавляет к сообщениям с встроенными изображениями или объектами. |
| [KnownPropertyList](./knownpropertylist/) | Только для чтения Master Property List предоставляет разработчикам единый источник информации обо всех свойствах, описанных в спецификациях, составляющих документацию протоколов Exchange Server (MS-OXPROPS). Совпадает с редакцией MS-OXPROPS 16.2 от 31.07.2014. |
| [KnownPropertySets](./knownpropertysets/) | GUID‑ы часто используемых наборов свойств, перечисленные в [MS-OXCDATA]. GUID набора свойств вместе с именем или числовым идентификатором определяет именованное свойство. |
| [MailConversionOptions](./mailconversionoptions/) | Параметры, управляющие тем, как [`MapiMessage`](../aspose.email.mapi/mapimessage/) преобразуется в [`MailMessage`](../aspose.email/mailmessage/). |
| [MapiAttachment](./mapiattachment/) | Представляет вложение элемента Outlook. |
| [MapiAttachmentCollection](./mapiattachmentcollection/) | Вложения элемента Outlook. |
| [MapiAttachmentPropertyStream](./mapiattachmentpropertystream/) | Поток свойств вложения. |
| [MapiCalendar](./mapicalendar/) | Представляет элемент календаря Outlook: встречу или совещание. |
| [MapiCalendarAttendees](./mapicalendarattendees/) | Участники совещания и настройки их ответов. |
| [MapiCalendarCollection](./mapicalendarcollection/) | Коллекция элементов [`MapiCalendar`](../aspose.email.mapi/mapicalendar/). |
| [MapiCalendarDailyRecurrencePattern](./mapicalendardailyrecurrencepattern/) | Повторение, которое происходит каждые N дней или в выбранные дни недели. |
| [MapiCalendarEventRecurrence](./mapicalendareventrecurrence/) | Повторение события календаря: шаблон, часовой пояс и диапазон серии. |
| [MapiCalendarExceptionInfo](./mapicalendarexceptioninfo/) | Исключение из повторяющейся серии: событие, время, тема или другие детали которого отличаются от серии. |
| [MapiCalendarIcsSaveOptions](./mapicalendaricssaveoptions/) | Параметры сохранения [`MapiCalendar`](../aspose.email.mapi/mapicalendar/) в формат iCalendar (.ics). |
| [MapiCalendarMonthlyNthRecurrencePattern](./mapicalendarmonthlynthrecurrencepattern/) | Повторение в N‑й день недели каждого из N месяцев, например «второй понедельник каждого месяца». |
| [MapiCalendarMonthlyRecurrencePattern](./mapicalendarmonthlyrecurrencepattern/) | Повторение в определённый день каждого из N месяцев, например «15‑е число каждого месяца». |
| [MapiCalendarMsgSaveOptions](./mapicalendarmsgsaveoptions/) | Параметры сохранения [`MapiCalendar`](../aspose.email.mapi/mapicalendar/) в формат Outlook MSG. |
| [MapiCalendarRecurrencePattern](./mapicalendarrecurrencepattern/) | Базовый класс шаблонов повторения: как часто повторяется серия, с какого момента и до какого. |
| [MapiCalendarRecurrencePatternFactory](./mapicalendarrecurrencepatternfactory/) | Создаёт шаблоны повторения из правил повторения iCalendar. |
| [MapiCalendarSaveOptions](./mapicalendarsaveoptions/) | Базовый класс для параметров сохранения [`MapiCalendar`](../aspose.email.mapi/mapicalendar/). Производный класс выбирает формат. |
| [MapiCalendarTimeZone](./mapicalendartimezone/) | Часовой пояс элемента календаря с его правилами стандартного и летнего времени. |
| [MapiCalendarTimeZoneInfo](./mapicalendartimezoneinfo/) | Правило часового пояса: его смещения и время начала и окончания летнего времени. |
| [MapiCalendarTimeZoneInfoCollection](./mapicalendartimezoneinfocollection/) | Коллекция правил часового пояса. |
| [MapiCalendarTimeZoneRule](./mapicalendartimezonerule/) | Момент, когда начинается стандартное или летнее время. |
| [MapiCalendarWeeklyRecurrencePattern](./mapicalendarweeklyrecurrencepattern/) | Повторение в выбранные дни каждых N недель, например «каждые две недели в понедельник и пятницу». |
| [MapiCalendarYearlyAndMonthlyRecurrencePattern](./mapicalendaryearlyandmonthlyrecurrencepattern/) | Повторение каждые N месяцев: в определённый день месяца или в N‑й день недели месяца. Период, кратный 12, делает его ежегодным повторением. |
| [MapiContact](./mapicontact/) | Представляет элемент контакта MAPI. |
| [MapiContactAddress](./mapicontactaddress/) | Базовый класс адресов контакта: адреса электронной почты и факса ([`MapiContactElectronicAddress`](../aspose.email.mapi/mapicontactelectronicaddress/)) и почтовые адреса ([`MapiContactPhysicalAddress`](../aspose.email.mapi/mapicontactphysicaladdress/)). |
| [MapiContactCollection](./mapicontactcollection/) | Коллекция элементов [`MapiContact`](../aspose.email.mapi/mapicontact/) . |
| [MapiContactElectronicAddress](./mapicontactelectronicaddress/) | Электронный адрес или номер факса контакта. |
| [MapiContactElectronicAddressPropertySet](./mapicontactelectronicaddresspropertyset/) | Электронные адреса (Email1, Email2, Email3) и номера факса (primary, business, home) контакта. |
| [MapiContactEventPropertySet](./mapicontacteventpropertyset/) | Даты, связанные с контактом. |
| [MapiContactNamePropertySet](./mapicontactnamepropertyset/) | Имя контакта: имя, фамилия, титул и т.д. |
| [MapiContactOtherPropertySet](./mapicontactotherpropertyset/) | Другие поля контакта: напоминание, конфиденциальность, журналирование и четыре пользовательских поля. |
| [MapiContactPersonalInfoPropertySet](./mapicontactpersonalinfopropertyset/) | Личные данные контакта, такие как веб‑страницы, супруг(а), дети, хобби и заметки. |
| [MapiContactPhoto](./mapicontactphoto/) | Фотография контакта: данные изображения и его формат. |
| [MapiContactPhysicalAddress](./mapicontactphysicaladdress/) | Почтовый адрес контакта: улица, город, штат или провинция, почтовый индекс и страна. |
| [MapiContactPhysicalAddressPropertySet](./mapicontactphysicaladdresspropertyset/) | Почтовые адреса контакта: домашний, рабочий и другие. Один из них может быть отмечен как почтовый адрес. |
| [MapiContactProfessionalPropertySet](./mapicontactprofessionalpropertyset/) | Профессиональные данные контакта: компания, должность, отдел, офис, менеджер и помощник. |
| [MapiContactPropertySet](./mapicontactpropertyset/) | Базовый класс групп свойств контакта, таких как имена, адреса и телефонные номера. |
| [MapiContactSaveOptions](./mapicontactsaveoptions/) | Параметры сохранения контакта в формат Outlook MSG. |
| [MapiContactTelephonePropertySet](./mapicontacttelephonepropertyset/) | Телефонные номера контакта. |
| [MapiConversionOptions](./mapiconversionoptions/) | Параметры, определяющие, как [`MailMessage`](../aspose.email/mailmessage/) преобразуется в [`MapiMessage`](../aspose.email.mapi/mapimessage/). |
| [MapiDistributionList](./mapidistributionlist/) | Представляет элемент списка рассылки MAPI. |
| [MapiDistributionListMember](./mapidistributionlistmember/) | Участник личного списка рассылки. |
| [MapiDistributionListMemberCollection](./mapidistributionlistmembercollection/) | Участники списка рассылки. |
| [MapiDistributionListSaveOptions](./mapidistributionlistsaveoptions/) | Параметры сохранения списка рассылки. |
| [MapiElectronicAddress](./mapielectronicaddress/) | Электронный адрес или номер факса, например организатор встречи. |
| [MapiJournal](./mapijournal/) | Представляет элемент журнала MAPI. |
| [MapiMessage](./mapimessage/) | Представляет сообщение Outlook: содержимое файла MSG. |
| [MapiMessageItemBase](./mapimessageitembase/) | Базовый класс элементов Outlook: сообщения, встречи, задачи, контакты и т.п. Содержит их свойства, вложения и получателей. |
| [MapiMessageParseException](./mapimessageparseexception/) | Исключение, которое выбрасывается, когда сообщение не может быть разобрано. |
| [MapiMessagePropertyStream](./mapimessagepropertystream/) | Поток свойств сообщения. |
| [MapiMessageReader](./mapimessagereader/) | Читает сообщения Outlook (файлы MSG) из файла или потока. |
| [MapiNamedProperty](./mapinamedproperty/) | Именованное свойство: свойство MAPI, идентифицируемое GUID набора свойств и именем или числовым идентификатором, а не фиксированным тегом. |
| [MapiNamedPropertyMappingStorage](./mapinamedpropertymappingstorage/) | Отображение между именованными свойствами сообщения и тегами, под которыми они хранятся. |
| [MapiNote](./mapinote/) | Представляет элемент заметки MAPI ("липкая заметка"). |
| [MapiObjectProperty](./mapiobjectproperty/) | Объект, встроенный во вложение, например вложенное сообщение Outlook или документ OLE. |
| [MapiProperty](./mapiproperty/) | Свойство MAPI: значение, идентифицируемое тегом, которое содержит идентификатор свойства и тип данных. |
| [MapiPropertyCollection](./mapipropertycollection/) | Свойства MAPI сообщения, вложения или получателя, индексированные по тегу. |
| [MapiPropertyContainer](./mapipropertycontainer/) | Базовый класс объектов, состоящих из свойств MAPI: сообщения, вложения и получатели. |
| [MapiPropertyStream](./mapipropertystream/) | Базовый класс потоков свойств сообщений, вложений и получателей: хранилище, содержащее их свойства фиксированного размера. |
| [MapiPropertyTag](./mapipropertytag/) | Представляет определение тегов свойств MAPI. |
| [MapiRecipient](./mapirecipient/) | Получатель сообщения Outlook или другого элемента, например встречи. |
| [MapiRecipientCollection](./mapirecipientcollection/) | Получатели элемента Outlook. |
| [MapiRecipientPropertyStream](./mapirecipientpropertystream/) | Поток свойств получателя. |
| [MapiTask](./mapitask/) | Представляет элемент задачи MAPI. |
| [MapiTaskCollection](./mapitaskcollection/) | Коллекция элементов [`MapiTask`](../aspose.email.mapi/mapitask/). |
| [MapiTaskUsers](./mapitaskusers/) | Люди, участвующие в задаче: владелец, назначающий, делегирующий и другие пользователи. |
| [OleDocumentFormat](./oledocumentformat/) | Формат документа OLE, встроенного во вложение, определяемый его GUID класса. |
| [PidLidPropertyDescriptor](./pidlidpropertydescriptor/) | Описывает именованное свойство, идентифицируемое числовым ID (LID) в наборе свойств. |
| [PidNamePropertyDescriptor](./pidnamepropertydescriptor/) | Описывает именованное свойство, идентифицируемое строковым именем в наборе свойств. |
| [PidTagPropertyDescriptor](./pidtagpropertydescriptor/) | Описывает тегированное свойство: свойство с фиксированным 16-битным ID и 16-битным типом данных. |
| [PropertyDescriptor](./propertydescriptor/) | Базовый класс дескрипторов свойств: идентичность и тип данных свойства MAPI. |
| [ReferenceAttachmentOptions](./referenceattachmentoptions/) | Параметры ссылочного вложения: ссылка на файл в облачном хранилище, например OneDrive, вместо самого файла. |
| [UserReaction](./userreaction/) | Реакция пользователя на сообщение: кто отреагировал, как и когда. |
| [WebDavContactSaveOptions](./webdavcontactsaveoptions/) | Опции сохранения контакта в формате WebDAV XML сервера Exchange. |
## Интерфейсы

| Интерфейс | Описание |
| --- | --- |
| [IMapiMessageItem](./imapimessageitem/) | Общий интерфейс элементов Outlook: сообщения, встречи, задачи, контакты, заметки, записи журнала и списки рассылки. |
| [INamedPropertyTagProvider](./inamedpropertytagprovider/) | Предоставляет теги свойств для именованных свойств, чтобы именованное свойство могло быть сохранено в коллекции свойств. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [BodyContentType](./bodycontenttype/) | Указывает формат тела сообщения. |
| [ContactSaveFormat](./contactsaveformat/) | Определяет форматы, в которые можно сохранить контакт. |
| [MapiCalendarBusyStatus](./mapicalendarbusystatus/) | Определяет, как время события отображается в календаре. |
| [MapiCalendarClientIntent](./mapicalendarclientintent/) | Определяет действия, которые пользователь предпринял в отношении встречи. Значения могут быть объединены. |
| [MapiCalendarDayOfWeek](./mapicalendardayofweek/) | Определяет дни недели повторения. Значения могут быть объединены. |
| [MapiCalendarOverrideFlags](./mapicalendaroverrideflags/) | Определяет, какие детали исключения отличаются от повторяющейся серии. Значения могут быть объединены. |
| [MapiCalendarRecurrenceCalendarType](./mapicalendarrecurrencecalendartype/) | Определяет календарную систему, в которой рассчитывается повторение. |
| [MapiCalendarRecurrenceEndType](./mapicalendarrecurrenceendtype/) | Определяет, как заканчивается повторяющаяся серия. |
| [MapiCalendarRecurrenceFrequency](./mapicalendarrecurrencefrequency/) | Определяет, как часто повторяется серия. |
| [MapiCalendarRecurrencePatternType](./mapicalendarrecurrencepatterntype/) | Определяет тип шаблона повторения. |
| [MapiCalendarState](./mapicalendarstate/) | Определяет состояние элемента календаря. Значения могут быть объединены. |
| [MapiCalendarTimeZoneFlags](./mapicalendartimezoneflags/) | Определяет флаги правила часового пояса. Значения могут быть объединены. |
| [MapiContactGender](./mapicontactgender/) | Определяет пол контакта. |
| [MapiContactPhotoImageFormat](./mapicontactphotoimageformat/) | Определяет форматы изображений фотографии контакта. |
| [MapiDistributionListContactAddressType](./mapidistributionlistcontactaddresstype/) | Определяет, к какому адресу контакта относится член списка рассылки. |
| [MapiDistributionListEntryIdType](./mapidistributionlistentryidtype/) | Определяет, к чему относится EntryID члена списка рассылки. |
| [MapiItemType](./mapiitemtype/) | Определяет тип элемента Outlook, который определяет, в какой класс [`ToMapiMessageItem`](../aspose.email.mapi/mapimessage/tomapimessageitem/) преобразует его. |
| [MapiJournalDocumentStatus](./mapijournaldocumentstatus/) | Определяет, что произошло с документом во время журналируемой активности. Значения могут быть объединены. |
| [MapiJournalFlags](./mapijournalflags/) | Определяет флаги записи журнала. |
| [MapiMessageFlags](./mapimessageflags/) | Определяет флаги сообщения, такие как прочитано, неотправлено или имеет вложения. Значения могут быть объединены. |
| [MapiObjectType](./mapiobjecttype/) | Определяет типы объектов MAPI. |
| [MapiPropertyType](./mapipropertytype/) | Определяет типы данных свойств MAPI: младшие 16 бит тега свойства. |
| [MapiRecipientTrackStatus](./mapirecipienttrackstatus/) | Определяет ответы участника на запрос встречи. |
| [MapiRecipientType](./mapirecipienttype/) | Определяет типы получателей сообщения (свойство `PR_RECIPIENT_TYPE`). |
| [MapiTaskAcceptanceState](./mapitaskacceptancestate/) | Определяет, принял ли назначенный задачу. |
| [MapiTaskFlags](./mapitaskflags/) | Определяет флаги задачи. Значения могут быть объединены. |
| [MapiTaskHistory](./mapitaskhistory/) | Определяет последнее изменение, внесённое в задачу. |
| [MapiTaskMode](./mapitaskmode/) | Определяет статус назначения задачи. |
| [MapiTaskOwnership](./mapitaskownership/) | Определяет роль текущего пользователя в задаче. |
| [MapiTaskPriority](./mapitaskpriority/) | Определяет приоритеты задачи. |
| [MapiTaskState](./mapitaskstate/) | Определяет состояние назначения задачи. |
| [MapiTaskStatus](./mapitaskstatus/) | Определяет статус прогресса задачи. |
| [NoteColor](./notecolor/) | Определяет цвета фона заметки. |
| [NoteSaveFormat](./notesaveformat/) | Определяет форматы, в которые может быть сохранена заметка. |
| [OutlookMessageFormat](./outlookmessageformat/) | Определяет строковые форматы сообщения Outlook. |
| [PropertyDataType](./propertydatatype/) | Определяет типы данных значений свойств, как указано в [MS-OXCDATA]. |
| [ReactionType](./reactiontype/) | Определяет реакции, которые пользователь может оставить на сообщение. |
| [TaskSaveFormat](./tasksaveformat/) | Определяет форматы задачи. |


