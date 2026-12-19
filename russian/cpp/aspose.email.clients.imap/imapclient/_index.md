---
title: "класс Aspose::Email::Clients::Imap::ImapClient"
linktitle: "ImapClient"
articleTitle: "ImapClient"
second_title: "Aspose.Email for C++"
description: "Позволяет приложениям получать доступ к сообщениям и управлять ими, используя протокол Internet Message Access Protocol (IMAP)."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/imapclient/
---

## ImapClient class

**Inherits:** Aspose::Email::Clients::EmailClient

Позволяет приложениям получать доступ к сообщениям и управлять ими, используя протокол Internet Message Access Protocol (IMAP).

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ImapClient (19 overloads)](./imapclient/) | Инициализирует новый экземпляр класса ImapClient |

## Методы

| Имя | Описание |
| --- | --- |
| [AddMessageFlags (28 overloads)](./addmessageflags/) | Добавляет флаги к сообщению |
| [AppendMessage (8 overloads)](./appendmessage/) | Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию. |
| [AppendMessages (4 overloads)](./appendmessages/) | Загружает почтовое сообщение в текущую папку. Если текущая папка не указана, используется папка по умолчанию. |
| [Backup (4 overloads)](./backup/) | Создаёт резервные копии содержимого указанных папок |
| [BeginAddMessageFlags (84 overloads)](./beginaddmessageflags/) | Добавляет флаги к сообщению асинхронно |
| [BeginAppendMessage (16 overloads)](./beginappendmessage/) | Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию. |
| [BeginAppendMessages (16 overloads)](./beginappendmessages/) | Начинает добавлять сообщение в конец указанной папки. Если текущая папка не указана, используется папка по умолчанию. |
| [BeginBackup (12 overloads)](./beginbackup/) | Начинает создавать резервные копии содержимого указанных папок |
| [BeginChangeMessageFlags (84 overloads)](./beginchangemessageflags/) | Изменяет флаги сообщения |
| [BeginClientCapabilities (6 overloads)](./beginclientcapabilities/) | Асинхронно уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, что эта операция работает только в случае, если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161 |
| [BeginCommitDeletes (28 overloads)](./begincommitdeletes/) | Начинает фиксировать удаления |
| [BeginCopyMessage (12 overloads)](./begincopymessage/) | Начинает асинхронное копирование. |
| [BeginCopyMessages (30 overloads)](./begincopymessages/) | Начинает операцию копирования асинхронно. |
| [BeginCreateFolder (6 overloads)](./begincreatefolder/) | Начинает асинхронное создание папки. |
| [BeginDeleteFolder (6 overloads)](./begindeletefolder/) | Начинает асинхронное удаление папки. |
| [BeginDeleteMessage (36 overloads)](./begindeletemessage/) | Помечает сообщение с указанным номером последовательности как удалённое асинхронно |
| [BeginDeleteMessages (96 overloads)](./begindeletemessages/) | Помечает сообщение с указанным номером последовательности как удалённое асинхронно |
| [BeginExistFolder (6 overloads)](./beginexistfolder/) | Проверьте, существует ли эта папка |
| [BeginFetchAttachment (6 overloads)](./beginfetchattachment/) | Начинает загрузку вложения. |
| [BeginFetchMessage (18 overloads)](./beginfetchmessage/) | Начинает асинхронное получение сообщения. |
| [BeginFetchMessages (12 overloads)](./beginfetchmessages/) | Начинает асинхронно выполнять операцию FetchMessages |
| [BeginGetFolderInfo (6 overloads)](./begingetfolderinfo/) | Начинает асинхронный список папок. |
| [BeginGetMessageThreads (2 overloads)](./begingetmessagethreads/) | Начинает асинхронное получение веток сообщений. |
| [BeginGetNamespaces (6 overloads)](./begingetnamespaces/) | Начинает асинхронное получение пространств имён, доступных на сервере. |
| [BeginGetQuota (6 overloads)](./begingetquota/) | Начинает получение информации о квоте |
| [BeginGetQuotaRoot (6 overloads)](./begingetquotaroot/) | Начинает получение информации о корневой квоте для почтового ящика |
| [BeginIntroduceClient (12 overloads)](./beginintroduceclient/) | Начинает асинхронное представление информации о клиенте серверу. |
| [BeginListAttachments (2 overloads)](./beginlistattachments/) |  |
| [BeginListFolders (30 overloads)](./beginlistfolders/) | Начинает получение списка папок в почтовом ящике |
| [BeginListMessage (24 overloads)](./beginlistmessage/) | Начинает получение информации о сообщении. |
| [BeginListMessages (44 overloads)](./beginlistmessages/) | Начинает асинхронное получение списка сообщений в текущей папке |
| [BeginListMessagesByPage (2 overloads)](./beginlistmessagesbypage/) | Начинает асинхронное получение списка сообщений |
| [BeginLogin (6 overloads)](./beginlogin/) | Начинает вход на сервер |
| [BeginLogout (6 overloads)](./beginlogout/) | Начинает вход на сервер |
| [BeginMoveFolder (6 overloads)](./beginmovefolder/) | Перемещает указанную папку и её подпапки в новое место асинхронно. |
| [BeginMoveMessage (24 overloads)](./beginmovemessage/) | Начинает асинхронное перемещение. |
| [BeginMoveMessages (60 overloads)](./beginmovemessages/) | Начинает асинхронное перемещение. |
| [BeginNoop (6 overloads)](./beginnoop/) | Начинает выполнение команды 'No operation' |
| [BeginRemoveMessageFlags (84 overloads)](./beginremovemessageflags/) | Асинхронно удаляет флаги сообщения |
| [BeginRenameFolder (6 overloads)](./beginrenamefolder/) | Начинает асинхронную операцию RenameFolder |
| [BeginRequestCheckpoint (6 overloads)](./beginrequestcheckpoint/) | Начинает запрос контрольной точки текущего выбранного почтового ящика. |
| [BeginRestore](./beginrestore/) | Начинает восстановление IMAP‑папок из указанного личного хранилища. |
| [BeginSaveMessage (24 overloads)](./beginsavemessage/) | Начинает асинхронно выполнять операцию SaveMessage |
| [BeginSelectFolder (8 overloads)](./beginselectfolder/) | Начинает асинхронный выбор указанной папки. |
| [BeginSetQuota (6 overloads)](./beginsetquota/) | Начинает установку информации о квоте |
| [BeginSortMessageThreads (2 overloads)](./beginsortmessagethreads/) | Начинает асинхронную сортировку веток сообщений. |
| [BeginSubscribeFolder (6 overloads)](./beginsubscribefolder/) | Начинает операцию подписки, которая добавляет указанное имя почтового ящика в набор "активных" почтовых ящиков сервера. |
| [BeginUndeleteMessage (24 overloads)](./beginundeletemessage/) | Помечает сообщение с указанным номером последовательности как не удалённое. |
| [BeginUnselectFolder (12 overloads)](./beginunselectfolder/) | Начинает постоянное удаление всех сообщений, помеченных как удалённые, для текущей выбранной папки, и асинхронно удаляет состояние выбранности для текущей папки. |
| [BeginUnsubscribeFolder (6 overloads)](./beginunsubscribefolder/) | Начинает операцию отписки, которая удаляет указанное имя почтового ящика из набора «активных» почтовых ящиков сервера. |
| [BeginValidateCredentials (6 overloads)](./beginvalidatecredentials/) | Начинает выполнять проверку учётных данных |
| [ChangeMessageFlags (28 overloads)](./changemessageflags/) | Изменяет флаги сообщения |
| [ClientCapabilities (2 overloads)](./clientcapabilities/) | Уведомляет сервер о том, какие расширения поддерживает клиент. Обратите внимание, эта операция работает только если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161 |
| [CommitDeletes (10 overloads)](./commitdeletes/) | Подтвердить удаления |
| [ConnectionFinalize](./connectionfinalize/) | Выполняет операцию завершения для указанного соединения. |
| [CopyMessage (4 overloads)](./copymessage/) | Копирует сообщение. |
| [CopyMessages (11 overloads)](./copymessages/) | Копировать сообщения. |
| [CreateFolder (2 overloads)](./createfolder/) | Создаёт папку с указанным именем. |
| [DeleteFolder (2 overloads)](./deletefolder/) | Удаляет указанную папку. Этот метод представляет команду IMAP DELETE. |
| [DeleteMessage (12 overloads)](./deletemessage/) | Помечает сообщение с указанным номером последовательности как удалённое. |
| [DeleteMessages (32 overloads)](./deletemessages/) | Помечает сообщение с указанным номером последовательности как удалённое. |
| [Dispose](./dispose/) | Завершает все операции с сервером. |
| [EndAddMessageFlags](./endaddmessageflags/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndAppendMessage](./endappendmessage/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndAppendMessages](./endappendmessages/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndBackup](./endbackup/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndChangeMessageFlags](./endchangemessageflags/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndClientCapabilities](./endclientcapabilities/) | Ожидает завершения ожидающей асинхронной операции. Обратите внимание, эта операция работает только если сервер поддерживает RFC5161. Подробнее https://tools.ietf.org/html/rfc5161 |
| [EndCommitDeletes](./endcommitdeletes/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndCopyMessage](./endcopymessage/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndCopyMessages](./endcopymessages/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndCreateFolder](./endcreatefolder/) | Ожидает завершения ожидающего асинхронного создания папки. |
| [EndDeleteFolder](./enddeletefolder/) | Ожидает завершения ожидающего асинхронного удаления папки. |
| [EndDeleteMessage](./enddeletemessage/) | Ожидает завершения ожидающего асинхронного удаления сообщения. |
| [EndDeleteMessages](./enddeletemessages/) | Ожидает завершения ожидающего асинхронного удаления сообщения. |
| [EndExistFolder (2 overloads)](./endexistfolder/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndFetchAttachment](./endfetchattachment/) | Ожидает завершения асинхронной операции. |
| [EndFetchMessage](./endfetchmessage/) | Ожидает завершения ожидающего асинхронного получения сообщения. |
| [EndFetchMessages](./endfetchmessages/) | Ожидает завершения асинхронной операции. |
| [EndGetFolderInfo](./endgetfolderinfo/) | Ожидает завершения ожидающего асинхронного перечисления папок. |
| [EndGetMessageThreads](./endgetmessagethreads/) | Ожидает завершения ожидающего асинхронного удаления папки. |
| [EndGetNamespaces](./endgetnamespaces/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndGetQuota](./endgetquota/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndGetQuotaRoot](./endgetquotaroot/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndIntroduceClient](./endintroduceclient/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndListAttachments](./endlistattachments/) |  |
| [EndListFolders](./endlistfolders/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndListMessage](./endlistmessage/) | Ожидает завершения асинхронной операции ListMessage. |
| [EndListMessages](./endlistmessages/) | Ожидает завершения асинхронной операции ListMessages. |
| [EndListMessagesByPage](./endlistmessagesbypage/) | Ожидает завершения асинхронной операции ListMessagesByPage. |
| [EndLogin](./endlogin/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndLogout](./endlogout/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndMoveFolder](./endmovefolder/) | Ожидает завершения асинхронной операции. |
| [EndMoveMessage](./endmovemessage/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndMoveMessages](./endmovemessages/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndNoop](./endnoop/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndRemoveMessageFlags](./endremovemessageflags/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndRenameFolder](./endrenamefolder/) | Ожидает завершения асинхронной операции. |
| [EndRequestCheckpoint](./endrequestcheckpoint/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndRestore](./endrestore/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndSaveMessage](./endsavemessage/) | Ожидает завершения асинхронной операции. |
| [EndSelectFolder](./endselectfolder/) | Ожидает завершения ожидающего асинхронного получения сообщения. |
| [EndSetQuota](./endsetquota/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndSortMessageThreads](./endsortmessagethreads/) | Ожидает завершения ожидающего асинхронного удаления папки. |
| [EndSubscribeFolder](./endsubscribefolder/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndUndeleteMessage](./endundeletemessage/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndUnselectFolder](./endunselectfolder/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndUnsubscribeFolder](./endunsubscribefolder/) | Ожидает завершения ожидающей асинхронной операции. |
| [EndValidateCredentials](./endvalidatecredentials/) | Ожидает завершения ожидающей асинхронной операции. |
| [ExistFolder (4 overloads)](./existfolder/) | Проверьте, существует ли эта папка |
| [FetchAttachment (2 overloads)](./fetchattachment/) | Получает указанное вложение. |
| [FetchMessage (6 overloads)](./fetchmessage/) | Получает сообщение |
| [FetchMessages (4 overloads)](./fetchmessages/) | Получает сообщения |
| [get_AllowedAuthentication](./get_allowedauthentication/) | Получает перечисление типов аутентификации, разрешённых пользователем |
| [get_AnnotateSupported](./get_annotatesupported/) | Получает информацию о том, поддерживается ли расширение ANNOTATE. Подробнее: https://tools.ietf.org/html/rfc5257 |
| [get_AutoCommit](./get_autocommit/) | Указывает, выполняются ли операции фиксации автоматически при изменении папки или перед закрытием соединения. |
| [get_ChildrenSupported](./get_childrensupported/) | Получает информацию о том, поддерживается ли расширение CHILDREN. Подробнее: https://tools.ietf.org/html/rfc3348 |
| [get_ClientIdentificationInfo](./get_clientidentificationinfo/) | Получает информацию об идентификации клиента. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [get_CompressSupported](./get_compresssupported/) | Получает информацию о том, поддерживается ли расширение COMPRESS. Подробнее: https://tools.ietf.org/html/rfc4978 |
| [get_CondstoreSupported](./get_condstoresupported/) | Получает информацию о том, поддерживается ли расширение CONDSTORE. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [get_CurrentFolder](./get_currentfolder/) | Получает текущую папку |
| [get_DefaultFolder](./get_defaultfolder/) | Папка по умолчанию для ImapClients |
| [get_DefaultPort](./get_defaultport/) | Получает порт по умолчанию для клиента |
| [get_Delimiter](./get_delimiter/) | Получает разделитель иерархии папок. |
| [get_EnableSupported](./get_enablesupported/) | Получает информацию о том, поддерживается ли расширение ENABLE. Подробнее: https://tools.ietf.org/html/rfc5161 |
| [get_ESearchSupported](./get_esearchsupported/) | Получает информацию о том, поддерживается ли расширение ESEARCH. Подробнее: https://tools.ietf.org/html/rfc4731 |
| [get_ExchangeIdAutomatically](./get_exchangeidautomatically/) | Получает значение, указывающее, должен ли клиент автоматически представлять информацию о себе серверу. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [get_ExtendedListSupported](./get_extendedlistsupported/) | Получает информацию о том, поддерживается ли расширение команды LIST. Подробнее https://tools.ietf.org/html/rfc5258 |
| [get_GmExt1Supported](./get_gmext1supported/) | Определяет, поддерживается ли расширение Google X-GM-EXT-1 |
| [get_IdSupported](./get_idsupported/) | Получает информацию о том, поддерживается ли расширение ID. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [get_MailboxInfo](./get_mailboxinfo/) | Получает набор специальных почтовых ящиков. Подробнее: http://tools.ietf.org/html/rfc6154 и https://tools.ietf.org/html/rfc8457 |
| [get_MoveSupported](./get_movesupported/) | Получает информацию о том, поддерживается ли расширение MOVE. Подробнее: https://tools.ietf.org/html/rfc6851 |
| [get_NamespaceSupported](./get_namespacesupported/) | Получает информацию о том, поддерживается ли расширение NAMESPACE. Подробнее: https://tools.ietf.org/html/rfc2342 |
| [get_Pool](./get_pool/) | Получает пул соединений для клиента |
| [get_QresyncSupported](./get_qresyncsupported/) | Получает информацию о том, поддерживается ли расширение QRESYNC. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [get_QuotaSupported](./get_quotasupported/) | Получает информацию о том, поддерживается ли квота |
| [get_ReadOnly](./get_readonly/) | Получает значение, указывающее, разрешены ли изменения постоянного состояния почтового ящика, включая состояние отдельного пользователя. |
| [get_SaslIrSupported](./get_saslirsupported/) | Получает информацию о том, поддерживается ли расширение SASL Initial Client Response. Подробнее: https://tools.ietf.org/html/rfc4959 |
| [get_SelectedCompression](./get_selectedcompression/) | Получает тип сжатия, используемый для связи с сервером. Подробнее: https://tools.ietf.org/html/rfc4978 |
| [get_ServerIdentificationInfo](./get_serveridentificationinfo/) | Получает информацию об идентификации сервера. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [get_ServerSupportedCompression](./get_serversupportedcompression/) | Получает информацию о типах сжатия, поддерживаемых сервером. Подробнее: https://tools.ietf.org/html/rfc4978 |
| [get_SortSupported](./get_sortsupported/) | Получает информацию о том, поддерживается ли команда Sort |
| [get_SpecialUseSupported](./get_specialusesupported/) | Получает информацию о том, поддерживаются ли специальные почтовые ящики. Подробнее: https://tools.ietf.org/html/rfc6154 |
| [get_SupportedAuthentication](./get_supportedauthentication/) | Получает перечисление типов аутентификации, поддерживаемых сервером |
| [get_SupportOldServer](./get_supportoldserver/) | Указывает, необходимо ли поддерживать старые серверы при получении сообщений. |
| [get_ThreadAlgorithms](./get_threadalgorithms/) | Получает поддерживаемые алгоритмы ветвления |
| [get_ThreadSupported](./get_threadsupported/) | Получает информацию о поддержке команды Thread |
| [get_UidPlusSupported](./get_uidplussupported/) | Получает информацию о поддержке расширения UIDPLUS. Подробнее: https://tools.ietf.org/html/rfc4315 |
| [get_UnselectSupported](./get_unselectsupported/) | Получает информацию о поддержке расширения UNSELECT. Подробнее: https://tools.ietf.org/html/rfc2342 |
| [GetFolderInfo (2 overloads)](./getfolderinfo/) | Возвращает информацию о указанной папке без её выбора |
| [GetMessageThreads (2 overloads)](./getmessagethreads/) | Получить ветки сообщений. |
| [GetNamespaces (2 overloads)](./getnamespaces/) | Получает пространства имён, доступные на сервере. |
| [GetQuota (2 overloads)](./getquota/) | Получает информацию о квоте |
| [GetQuotaRoot (2 overloads)](./getquotaroot/) | Получает информацию о корневой квоте почтового ящика |
| [IntroduceClient (4 overloads)](./introduceclient/) | Представляет информацию о клиенте серверу. |
| [ListAttachments (2 overloads)](./listattachments/) | Получает список вложений сообщения. Получает информацию о каждом вложении в сообщении. |
| [ListFolders (10 overloads)](./listfolders/) | Получает список папок в почтовом ящике |
| [ListMessage (8 overloads)](./listmessage/) | Получает информацию о сообщении. |
| [ListMessages (27 overloads)](./listmessages/) | Получает список сообщений в текущей папке |
| [ListMessagesByPage (4 overloads)](./listmessagesbypage/) | Получает список сообщений |
| [Login (2 overloads)](./login/) | Войти на сервер |
| [Logout (2 overloads)](./logout/) | Войти на сервер |
| [MoveFolder (2 overloads)](./movefolder/) | Перемещает указанную папку и её подпапки в новое место. |
| [MoveMessage (8 overloads)](./movemessage/) | Перемещает сообщение |
| [MoveMessages (20 overloads)](./movemessages/) | Перемещает сообщение |
| [NeedSupportOldServers](./needsupportoldservers/) |  |
| [Noop (3 overloads)](./noop/) | Команда «No operation» |
| [RemoveMessageFlags (28 overloads)](./removemessageflags/) | Удаляет флаги сообщения |
| [RenameFolder (2 overloads)](./renamefolder/) | Переименовывает указанную папку в новое имя |
| [RequestCheckpoint (2 overloads)](./requestcheckpoint/) | Запрашивает контрольную точку текущего выбранного почтового ящика. |
| [Restore](./restore/) | Начинает восстановление IMAP‑папок из указанного личного хранилища. |
| [ResumeMonitoring](./resumemonitoring/) | Возобновляет мониторинг изменений сообщений для указанной папки. В отличие от метода StartMonitoring, он найдет все пропущенные изменения почтового ящика и вызовет обратный вызов для них. |
| [SaveMessage (8 overloads)](./savemessage/) | Скачивает сообщение с указанным порядковым номером и записывает его данные в предоставленный поток. |
| [SelectFolder (4 overloads)](./selectfolder/) | Выбирает указанную папку |
| [set_AllowedAuthentication](./set_allowedauthentication/) | Устанавливает перечисление типов аутентификации, разрешённых пользователем |
| [set_AnnotateSupported](./set_annotatesupported/) | Получает информацию о том, поддерживается ли расширение ANNOTATE. Подробнее: https://tools.ietf.org/html/rfc5257 |
| [set_AutoCommit](./set_autocommit/) | Указывает, выполняются ли операции фиксации автоматически при изменении папки или перед закрытием соединения. |
| [set_ChildrenSupported](./set_childrensupported/) | Получает информацию о том, поддерживается ли расширение CHILDREN. Подробнее: https://tools.ietf.org/html/rfc3348 |
| [set_ClientIdentificationInfo](./set_clientidentificationinfo/) | Устанавливает информацию об идентификации клиента. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [set_CompressSupported](./set_compresssupported/) | Получает информацию о том, поддерживается ли расширение COMPRESS. Подробнее: https://tools.ietf.org/html/rfc4978 |
| [set_CondstoreSupported](./set_condstoresupported/) | Получает информацию о том, поддерживается ли расширение CONDSTORE. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [set_CurrentFolder](./set_currentfolder/) | Получает текущую папку |
| [set_DefaultFolder](./set_defaultfolder/) | Папка по умолчанию для ImapClients |
| [set_Delimiter](./set_delimiter/) | Устанавливает разделитель иерархии папок. |
| [set_EnableSupported](./set_enablesupported/) | Получает информацию о том, поддерживается ли расширение ENABLE. Подробнее: https://tools.ietf.org/html/rfc5161 |
| [set_ESearchSupported](./set_esearchsupported/) | Получает информацию о том, поддерживается ли расширение ESEARCH. Подробнее: https://tools.ietf.org/html/rfc4731 |
| [set_ExchangeIdAutomatically](./set_exchangeidautomatically/) | Устанавливает значение, указывающее, должен ли клиент автоматически представлять информацию о себе серверу. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [set_ExtendedListSupported](./set_extendedlistsupported/) | Получает информацию о том, поддерживается ли расширение команды LIST. Подробнее https://tools.ietf.org/html/rfc5258 |
| [set_GmExt1Supported](./set_gmext1supported/) | Определяет, поддерживается ли расширение Google X-GM-EXT-1 |
| [set_IdSupported](./set_idsupported/) | Получает информацию о том, поддерживается ли расширение ID. Подробнее: https://tools.ietf.org/html/rfc2971 |
| [set_MoveSupported](./set_movesupported/) | Получает информацию о том, поддерживается ли расширение MOVE. Подробнее: https://tools.ietf.org/html/rfc6851 |
| [set_NamespaceSupported](./set_namespacesupported/) | Получает информацию о том, поддерживается ли расширение NAMESPACE. Подробнее: https://tools.ietf.org/html/rfc2342 |
| [set_QresyncSupported](./set_qresyncsupported/) | Получает информацию о том, поддерживается ли расширение QRESYNC. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [set_QuotaSupported](./set_quotasupported/) | Получает информацию о том, поддерживается ли квота |
| [set_ReadOnly](./set_readonly/) | Устанавливает значение, указывающее, разрешены ли изменения постоянного состояния почтового ящика, включая состояние отдельного пользователя. |
| [set_SaslIrSupported](./set_saslirsupported/) | Получает информацию о том, поддерживается ли расширение SASL Initial Client Response. Подробнее: https://tools.ietf.org/html/rfc4959 |
| [set_SelectedCompression](./set_selectedcompression/) | Устанавливает тип сжатия, используемый для связи с сервером. Подробнее: https://tools.ietf.org/html/rfc4978 |
| [set_SortSupported](./set_sortsupported/) | Получает информацию о том, поддерживается ли команда Sort |
| [set_SpecialUseSupported](./set_specialusesupported/) | Получает информацию о том, поддерживаются ли специальные почтовые ящики. Подробнее: https://tools.ietf.org/html/rfc6154 |
| [set_SupportOldServer](./set_supportoldserver/) | Указывает, необходимо ли поддерживать старые серверы при получении сообщений. |
| [set_ThreadSupported](./set_threadsupported/) | Получает информацию о поддержке команды Thread |
| [set_UidPlusSupported](./set_uidplussupported/) | Получает информацию о поддержке расширения UIDPLUS. Подробнее: https://tools.ietf.org/html/rfc4315 |
| [set_UnselectSupported](./set_unselectsupported/) | Получает информацию о поддержке расширения UNSELECT. Подробнее: https://tools.ietf.org/html/rfc2342 |
| [SetQuota (2 overloads)](./setquota/) | Устанавливает информацию о квоте |
| [SortMessageThreads (2 overloads)](./sortmessagethreads/) | Получить ветки сообщений. |
| [StartMonitoring](./startmonitoring/) | Запускает мониторинг изменений сообщений для указанной папки. |
| [StopMonitoring (2 overloads)](./stopmonitoring/) | Останавливает любой мониторинг изменений. |
| [SubscribeFolder (2 overloads)](./subscribefolder/) | Отправлена команда SUBSCRIBE, которая добавляет указанное имя почтового ящика в набор "активных" почтовых ящиков сервера. |
| [UndeleteMessage (8 overloads)](./undeletemessage/) | Помечает сообщение с указанным номером последовательности как не удалённое |
| [UnselectFolder (4 overloads)](./unselectfolder/) | Окончательно удаляет все сообщения, помеченные как удалённые, из текущей выбранной папки и удаляет состояние выбора для этой папки. |
| [UnsubscribeFolder (2 overloads)](./unsubscribefolder/) | Отправлена команда UNSUBSCRIBE, которая удаляет указанное имя почтового ящика из набора "активных" почтовых ящиков сервера. |
| [ValidateCredentials (2 overloads)](./validatecredentials/) | Выполняет проверку учётных данных |

