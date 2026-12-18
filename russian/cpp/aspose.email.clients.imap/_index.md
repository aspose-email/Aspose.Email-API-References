---
title: "Aspose::Email::Clients::Imap namespace"
linktitle: "Aspose::Email::Clients::Imap"
articleTitle: "Aspose::Email::Clients::Imap"
second_title: "Aspose.Email for C++"
description: "Предоставляет классы и перечисления для взаимодействия с IMAP‑серверами, обработки сообщений, вложений, поисков и операций резервного копирования."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/
---

## Aspose::Email::Clients::Imap namespace

Пространство имён Aspose::Email::Clients::Imap содержит основной API для функциональности IMAP‑клиента в Aspose.Email для C++. Оно включает типы для добавления сообщений, мониторинга, критериев поиска, метаданных вложений и конфигурации резервного копирования.


## Классы

| Имя | Описание |
| --- | --- |
| [AppendMessagesFromFileResult](./appendmessagesfromfileresult/) | Содержит результат операции с сообщениями |
| [AppendMessagesFromMessageObjectResult](./appendmessagesfrommessageobjectresult/) | Содержит результат операции с сообщениями |
| [AppendMessagesResult](./appendmessagesresult/) | Содержит результат операции с сообщениями |
| [BackupSettings](./backupsettings/) | Класс содержит параметры для операции резервного копирования. |
| [BaseSearchConditions](./basesearchconditions/) | Предоставляет базовый класс для условий поиска. |
| [ESearchOptions](./esearchoptions/) | Параметры результата ESEARCH. Этот метод работает только если сервер поддерживает расширения ESEARCH |
| [IImapMonitoringState](./iimapmonitoringstate/) | Содержит состояние мониторинга папки. Это можно использовать для возобновления мониторинга папки с |
| [ImapAttachmentInfo](./imapattachmentinfo/) | Представляет информацию о вложении. |
| [ImapAttachmentInfoCollection](./imapattachmentinfocollection/) | Представляет коллекцию ImapAttachmentInfo |
| [ImapClient](./imapclient/) | Позволяет приложениям получать доступ к сообщениям и управлять ими, используя Internet Mess |
| [ImapFolderInfo](./imapfolderinfo/) | Представляет папку IMAP. |
| [ImapFolderInfoCollection](./imapfolderinfocollection/) | Предоставляет контейнер для коллекции объектов ImapFolderInfo. |
| [ImapFolderInfoCollectionBase](./imapfolderinfocollectionbase/) | Предоставляет контейнер для коллекции объектов ImapFolderInfo |
| [ImapIdentificationInfo](./imapidentificationinfo/) | Представляет класс-контейнер с информацией идентификации для обмена между m |
| [ImapMailboxInfo](./imapmailboxinfo/) | Содержит набор почтовых ящиков специального использования |
| [ImapMessageFlags](./imapmessageflags/) | Представляет флаги, связанные с сообщением. |
| [ImapMessageInfo](./imapmessageinfo/) | Представляет объект сообщения Imap. |
| [ImapMessageInfoCollection](./imapmessageinfocollection/) | Предоставляет контейнер для коллекции объектов ImapMessageInfo |
| [ImapMessageInfoCollectionBase](./imapmessageinfocollectionbase/) | Предоставляет контейнер для коллекции объектов ImapMessageInfo |
| [ImapMonitoringErrorEventArgs](./imapmonitoringerroreventargs/) | Класс содержит данные события ошибки мониторинга. |
| [ImapMonitoringEventArgs](./imapmonitoringeventargs/) | Класс содержит данные события мониторинга. |
| [ImapNamespace](./imapnamespace/) | Представляет пространство имён IMAP Подробнее: https://tools.ietf.org/html/rfc2342 |
| [ImapPageInfo](./imappageinfo/) | Содержит информацию о полученной странице при использовании методов постраничного вывода. |
| [ImapQueryBuilder](./imapquerybuilder/) | Представляет построитель поискового выражения, используемого протоколом IMAP. |
| [ImapQuota](./imapquota/) | Содержит информацию о квоте для ресурса почтового ящика. |
| [ImapQuotaRoot](./imapquotaroot/) | Содержит информацию о корневой квоте для ресурса почтового ящика. |
| [MessageThreadResult](./messagethreadresult/) | Содержит результат для методов SORT или THREAD Подробнее: https://tools.ietf.org/html |
| [ModificationSequenceField](./modificationsequencefield/) | Определяет набор значений для выбранного поля поиска. |
| [PageSettings](./pagesettings/) | Настройки метода ImapClient.ListMessagesByPage |
| [PageSettingsAsync](./pagesettingsasync/) | Настройки асинхронного метода ImapClient.BeginListMessagesByPage. |
| [RangeSeqSet](./rangeseqset/) | Контейнер с диапазоном значений для поиска. |
| [RestoreSettings](./restoresettings/) | Настройки метода ImapClient.Restore |
| [RestoreSettingsAsync](./restoresettingsasync/) | Настройки асинхронного метода ImapClient.Restore. |
| [SequenceSetBaseValue](./sequencesetbasevalue/) | Базовый класс для различных контейнеров значений для поиска. |
| [SequenceSetField](./sequencesetfield/) | Определяет набор значений для выбранного поля поиска. |
| [SimpleSeqSet](./simpleseqset/) | Простой контейнер для значения для поиска. |
| [SortConditions](./sortconditions/) | Предоставляет условия поиска для расширения SORT. Совместим с SORT IMA |
| [ThreadSearchConditions](./threadsearchconditions/) | Предоставляет условия поиска для получения цепочки писем. Совместим с THREAD |
| [XGMThreadSearchConditions](./xgmthreadsearchconditions/) | Предоставляет условия поиска для получения цепочки писем. Совместим с X-GM-E |

## Перечисления

| Имя | Описание |
| --- | --- |
| [ImapCommandResult](./imapcommandresult/) | Перечисляет результаты команд IMAP. |
| [ImapKnownAuthenticationType](./imapknownauthenticationtype/) | Нет |
| [ImapListFields](./imaplistfields/) | Поля, которые могут быть получены с сервера. |
| [ImapNamespaceType](./imapnamespacetype/) | Представляет тип пространства имён IMAP. Подробнее: https://tools.ietf.org/html/rfc2342 |
| [ImapSpecialFolderTypes](./imapspecialfoldertypes/) | Представляет перечисление специальных почтовых ящиков. Подробнее см. в RFC6154 http |
| [ImapStatusCode](./imapstatuscode/) | Представляет ответы статуса. |
| [ListFoldersOptions](./listfoldersoptions/) | Опции выбора списка папок. Обратите внимание, эти опции поддерживаются в cas |
| [ListFoldersReturnOptions](./listfoldersreturnoptions/) | Опции возврата для операции ListFolders. Обратите внимание, эти опции поддерживаются |
| [SortingKey](./sortingkey/) | Критерии сортировки для команды "SORT". Подробнее: https://tools.ietf.org/html/rfc5256 |

