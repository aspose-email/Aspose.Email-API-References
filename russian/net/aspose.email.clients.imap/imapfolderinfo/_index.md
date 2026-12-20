---
title: "Класс ImapFolderInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.ImapFolderInfo. Представляет IMAP‑папку."
type: docs
weight: 15110
url: /ru/net/aspose.email.clients.imap/imapfolderinfo/
---
## ImapFolderInfo class

Представляет папку IMAP.

```csharp
public sealed class ImapFolderInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [FolderType](../../aspose.email.clients.imap/imapfolderinfo/foldertype/) { get; } | Получает информацию о назначении папки в случае, если она используется как специальная папка. Эта опция доступна только если сервер поддерживает IMAP LIST: Special-Use Mailboxes (rfc6154). Подробнее: http://tools.ietf.org/html/rfc6154 |
| [HasChildren](../../aspose.email.clients.imap/imapfolderinfo/haschildren/) { get; } | Получает значение, указывающее, содержит ли папка подпапки. Эта опция доступна только если сервер поддерживает IMAP4 LIST Command Extensions (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258. Если значение `true`, это означает, что у папки есть дочерние подпапки, доступные текущему аутентифицированному пользователю, иначе `false`. |
| [HighestModSequence](../../aspose.email.clients.imap/imapfolderinfo/highestmodsequence/) { get; } | Получает значение всех сообщений в почтовом ящике. Подробнее: https://tools.ietf.org/html/rfc7162 |
| [Marked](../../aspose.email.clients.imap/imapfolderinfo/marked/) { get; } | Получает значение, указывающее, помечена ли эта папка. |
| [Name](../../aspose.email.clients.imap/imapfolderinfo/name/) { get; } | Получает имя папки. |
| [NewMessageCount](../../aspose.email.clients.imap/imapfolderinfo/newmessagecount/) { get; } | Получает количество новых сообщений. |
| [NoInferiors](../../aspose.email.clients.imap/imapfolderinfo/noinferiors/) { get; } | Получает значение, указывающее, может ли эта папка иметь дочерние уровни. Если `True`, то дочерних уровней сейчас нет и они не могут быть созданы в будущем. |
| [NoModSeq](../../aspose.email.clients.imap/imapfolderinfo/nomodseq/) { get; } | Получает значение, указывающее, поддерживает ли почтовый ящик mod‑sequences. Это свойство работает только если сервер поддерживает расширение CONDSTORE. Пожалуйста, читайте подробнее https://tools.ietf.org/html/rfc4551#section-3.1.2 |
| [NonExistent](../../aspose.email.clients.imap/imapfolderinfo/nonexistent/) { get; } | Получает значение, указывающее, относится ли имя папки к существующей папке. Подробнее: http://tools.ietf.org/html/rfc5258 |
| [ReadOnly](../../aspose.email.clients.imap/imapfolderinfo/readonly/) { get; } | Получает значение, указывающее, является ли папка только для чтения. |
| [RecentMessageCount](../../aspose.email.clients.imap/imapfolderinfo/recentmessagecount/) { get; } | Получает количество сообщений, которые недавно поступили. |
| [Remote](../../aspose.email.clients.imap/imapfolderinfo/remote/) { get; } | Получает значение, указывающее, что папка является удалённым почтовым ящиком. Эта опция доступна только если сервер поддерживает IMAP4 LIST Command Extensions (rfc5258). Подробнее: http://tools.ietf.org/html/rfc5258 |
| [Selectable](../../aspose.email.clients.imap/imapfolderinfo/selectable/) { get; } | Получает значение, указывающее, возможно ли выбрать эту папку. |
| [Subscribed](../../aspose.email.clients.imap/imapfolderinfo/subscribed/) { get; } | Получает значение, указывающее, что имя папки подписано. Подробнее: http://tools.ietf.org/html/rfc5258 |
| [TotalMessageCount](../../aspose.email.clients.imap/imapfolderinfo/totalmessagecount/) { get; } | Получает количество сообщений в папке. |
| [UIDNext](../../aspose.email.clients.imap/imapfolderinfo/uidnext/) { get; } | Получает идентификатор валидности почтового ящика. |
| [UidNotSticky](../../aspose.email.clients.imap/imapfolderinfo/uidnotsticky/) { get; } | Получает значение, указывающее, поддерживает ли хранилище почты постоянные UID. Это свойство работает только если сервер поддерживает расширение UIDPLUS. Пожалуйста, прочитайте подробнее https://tools.ietf.org/html/rfc4315 |
| [ValidityId](../../aspose.email.clients.imap/imapfolderinfo/validityid/) { get; } | Получает идентификатор валидности почтового ящика. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.clients.imap/imapfolderinfo/tostring/)() | Возвращает строку, представляющую текущий объект. |

## Поля

| Имя | Описание |
| --- | --- |
| const [InBox](../../aspose.email.clients.imap/imapfolderinfo/inbox/) | Получает имя входящих. |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


