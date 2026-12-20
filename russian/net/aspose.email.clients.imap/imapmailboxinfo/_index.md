---
title: "Класс ImapMailboxInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Imap.ImapMailboxInfo класс. Содержит набор специальных почтовых ящиков"
type: docs
weight: 15160
url: /ru/net/aspose.email.clients.imap/imapmailboxinfo/
---
## ImapMailboxInfo class

Содержит набор почтовых ящиков специального назначения

```csharp
public class ImapMailboxInfo
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AllMessages](../../aspose.email.clients.imap/imapmailboxinfo/allmessages/) { get; } | Возвращает почтовый ящик, содержащий все сообщения в хранилище сообщений пользователя. Обратите внимание, что это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |
| [ArchivedMessages](../../aspose.email.clients.imap/imapmailboxinfo/archivedmessages/) { get; } | Получаем почтовый ящик, используемый для архивирования сообщений. Обратите внимание, это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |
| [DraftMessages](../../aspose.email.clients.imap/imapmailboxinfo/draftmessages/) { get; } | Получаем почтовый ящик, используемый для хранения черновиков сообщений, обычно сообщений, которые находятся в процессе составления, но еще не отправлены. Обратите внимание, это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |
| [FlaggedMessages](../../aspose.email.clients.imap/imapmailboxinfo/flaggedmessages/) { get; } | Получаем почтовый ящик, содержащий все сообщения, помеченные каким-либо образом как \"важные\". Обратите внимание, это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |
| [Important](../../aspose.email.clients.imap/imapmailboxinfo/important/) { get; } | Получаем почтовый ящик, используемый для хранения сообщений, помеченных как важные. Обратите внимание, это значение может быть null, если сервер не поддерживает rfc8457 или папка не была создана. |
| [Inbox](../../aspose.email.clients.imap/imapmailboxinfo/inbox/) { get; } | Получаем почтовый ящик, используемый для хранения входящих сообщений. |
| [JunkMessages](../../aspose.email.clients.imap/imapmailboxinfo/junkmessages/) { get; } | Получаем почтовый ящик, где хранятся сообщения, считающиеся спамом. Обратите внимание, это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |
| [SentMessages](../../aspose.email.clients.imap/imapmailboxinfo/sentmessages/) { get; } | Получаем почтовый ящик, используемый для хранения копий отправленных сообщений. Обратите внимание, это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |
| [Trash](../../aspose.email.clients.imap/imapmailboxinfo/trash/) { get; } | Получаем почтовый ящик, используемый для хранения сообщений, которые были удалены или помечены для удаления. Обратите внимание, это значение может быть null, если сервер не поддерживает rfc6154 или папка не была создана. |

## Методы

| Имя | Описание |
| --- | --- |
| [ToArray](../../aspose.email.clients.imap/imapmailboxinfo/toarray/)() | Получаем массив существующих известных папок. Если известная папка имеет значение null, она не будет включена в массив. |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


