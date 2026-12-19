---
title: "Aspose::Email::Clients::Imap::ImapFolderInfo класс"
linktitle: "ImapFolderInfo"
articleTitle: "ImapFolderInfo"
second_title: "Aspose.Email for C++"
description: "Представляет папку IMAP."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/imapfolderinfo/
---

## ImapFolderInfo class

Представляет папку IMAP.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ImapFolderInfo (2 overloads)](./imapfolderinfo/) | Инициализирует новый экземпляр класса ImapFolderInfo. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_Delimiter](./get_delimiter/) | Получает строку, используемую для разделения уровней иерархии в этой папке. Обычно она содержит '/' или '.'. Это значение задаётся только для папок, возвращаемых вызовом методов GetFolderList. Для метода GetFolderInfo и свойства CurrentFolder будет выброшено исключение. |
| [get_Flags](./get_flags/) | Получает флаги, применимые к этому почтовому ящику |
| [get_FolderType](./get_foldertype/) | Получает информацию о назначении папки в случае, если она используется как специальная папка. Эта опция доступна только если сервер поддерживает IMAP LIST: Special-Use Mailboxes (rfc6154). Подробнее: http://tools.ietf.org/html/rfc6154 |
| [get_HasChildren](./get_haschildren/) | Получает значение, указывающее, содержит ли папка подпапки. Эта опция доступна только если сервер поддерживает IMAP4 LIST Command Extensions (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258. Если значение истинно, это означает, что у папки есть дочерние подпапки, доступные текущему аутентифицированному пользователю, иначе — ложь. |
| [get_HighestModSequence](./get_highestmodsequence/) | Получает значение всех сообщений в почтовом ящике. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [get_Marked](./get_marked/) | Получает значение, указывающее, помечена ли эта папка. |
| [get_Name](./get_name/) | Получает имя папки. |
| [get_NewMessageCount](./get_newmessagecount/) | Получает количество новых сообщений. |
| [get_NoInferiors](./get_noinferiors/) | Получает значение, указывающее, может ли эта папка иметь дочерние уровни. Если оно истинно, то сейчас дочерних уровней нет и в будущем они созданы быть не могут. |
| [get_NoModSeq](./get_nomodseq/) | Получает значение, указывающее, поддерживает ли почтовый ящик mod‑sequences. Это свойство работает только если сервер поддерживает расширение CONDSTORE. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| [get_NonExistent](./get_nonexistent/) | Получает значение, указывающее, относится ли имя папки к существующей папке. Подробнее: http://tools.ietf.org/html/rfc5258 |
| [get_PermanentFlags](./get_permanentflags/) | Получает флаги сообщения, которые могут быть изменены постоянно. ПРИМЕЧАНИЕ: Если это пусто, то все флаги могут быть изменены постоянно. |
| [get_ReadOnly](./get_readonly/) | Получает значение, указывающее, является ли папка только для чтения. |
| [get_RecentMessageCount](./get_recentmessagecount/) | Получает количество сообщений, поступивших недавно. |
| [get_Remote](./get_remote/) | Получает значение, указывающее, что папка является удалённым почтовым ящиком. Эта опция доступна только если сервер поддерживает IMAP4 LIST Command Extensions (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258 |
| [get_Selectable](./get_selectable/) | Получает значение, указывающее, возможно ли выбрать эту папку. |
| [get_Subscribed](./get_subscribed/) | Получает значение, указывающее, что имя папки подписано. Подробнее: http://tools.ietf.org/html/rfc5258 |
| [get_TotalMessageCount](./get_totalmessagecount/) | Получает количество сообщений в папке. |
| [get_UIDNext](./get_uidnext/) | Получает идентификатор валидности почтового ящика. |
| [get_UidNotSticky](./get_uidnotsticky/) | Получает значение, указывающее, не поддерживает ли хранилище почты постоянные UID. Это свойство работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315 |
| [get_ValidityId](./get_validityid/) | Получает идентификатор валидности почтового ящика. |
| [set_Delimiter](./set_delimiter/) | Получает строку, используемую для разделения уровней иерархии в этой папке. Обычно она содержит '/' или '.'. Это значение задаётся только для папок, возвращаемых вызовом методов GetFolderList. Для метода GetFolderInfo и свойства CurrentFolder будет выброшено исключение. |
| [set_Flags](./set_flags/) | Устанавливает флаги, применимые к этому почтовому ящику |
| [set_FolderType](./set_foldertype/) | Получает информацию о назначении папки в случае, если она используется как специальная папка. Эта опция доступна только если сервер поддерживает IMAP LIST: Special-Use Mailboxes (rfc6154). Подробнее: http://tools.ietf.org/html/rfc6154 |
| [set_HasChildren](./set_haschildren/) | Получает значение, указывающее, содержит ли папка подпапки. Эта опция доступна только если сервер поддерживает IMAP4 LIST Command Extensions (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258. Если значение истинно, это означает, что у папки есть дочерние подпапки, доступные текущему аутентифицированному пользователю, иначе — ложь. |
| [set_HighestModSequence](./set_highestmodsequence/) | Получает значение всех сообщений в почтовом ящике. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [set_Marked](./set_marked/) | Получает значение, указывающее, помечена ли эта папка. |
| [set_Name](./set_name/) | Получает имя папки. |
| [set_NewMessageCount](./set_newmessagecount/) | Получает количество новых сообщений. |
| [set_NoInferiors](./set_noinferiors/) | Получает значение, указывающее, может ли эта папка иметь дочерние уровни. Если оно истинно, то сейчас дочерних уровней нет и в будущем они созданы быть не могут. |
| [set_NoModSeq](./set_nomodseq/) | Получает значение, указывающее, поддерживает ли почтовый ящик mod‑sequences. Это свойство работает только если сервер поддерживает расширение CONDSTORE. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| [set_NonExistent](./set_nonexistent/) | Получает значение, указывающее, относится ли имя папки к существующей папке. Подробнее: http://tools.ietf.org/html/rfc5258 |
| [set_PermanentFlags](./set_permanentflags/) | Устанавливает флаги сообщения, которые могут быть изменены постоянно. ПРИМЕЧАНИЕ: Если это пусто, то все флаги могут быть изменены постоянно. |
| [set_ReadOnly](./set_readonly/) | Получает значение, указывающее, является ли папка только для чтения. |
| [set_RecentMessageCount](./set_recentmessagecount/) | Получает количество сообщений, поступивших недавно. |
| [set_Remote](./set_remote/) | Получает значение, указывающее, что папка является удалённым почтовым ящиком. Эта опция доступна только если сервер поддерживает IMAP4 LIST Command Extensions (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258 |
| [set_Selectable](./set_selectable/) | Получает значение, указывающее, возможно ли выбрать эту папку. |
| [set_Subscribed](./set_subscribed/) | Получает значение, указывающее, что имя папки подписано. Подробнее: http://tools.ietf.org/html/rfc5258 |
| [set_TotalMessageCount](./set_totalmessagecount/) | Получает количество сообщений в папке. |
| [set_UIDNext](./set_uidnext/) | Получает идентификатор валидности почтового ящика. |
| [set_UidNotSticky](./set_uidnotsticky/) | Получает значение, указывающее, не поддерживает ли хранилище почты постоянные UID. Это свойство работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4315 |
| [set_ValidityId](./set_validityid/) | Получает идентификатор валидности почтового ящика. |
| [ToString](./tostring/) | Возвращает строку, представляющую текущий объект. |
| [Aspose::Email::Clients::Imap::Commands::AppendMessagesGrCommand](./asposeemailclientsimapcommandsappendmessagesgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::BackupGrCommand](./asposeemailclientsimapcommandsbackupgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ConnectGrCommand](./asposeemailclientsimapcommandsconnectgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::DeleteCommand](./asposeemailclientsimapcommandsdeletecommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::FetchMessageInfoCollectionCommand](./asposeemailclientsimapcommandsfetchmessageinfocollectioncommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListCommand](./asposeemailclientsimapcommandslistcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListFoldersGrCommand](./asposeemailclientsimapcommandslistfoldersgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListMessagesByPageGrCommand](./asposeemailclientsimapcommandslistmessagesbypagegrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::ListMessagesGrCommand](./asposeemailclientsimapcommandslistmessagesgrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::MoveFolderGrCommand](./asposeemailclientsimapcommandsmovefoldergrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::RestoreGrCommand](./asposeemailclientsimapcommandsrestoregrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::SelectCommand](./asposeemailclientsimapcommandsselectcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::SelectFolderGrCommand](./asposeemailclientsimapcommandsselectfoldergrcommand/) |  |
| [Aspose::Email::Clients::Imap::Commands::StatusCommand](./asposeemailclientsimapcommandsstatuscommand/) |  |
| [ImapConnection](./imapconnection/) |  |
| [InBox](./inbox/) | Получает имя входящих. |

