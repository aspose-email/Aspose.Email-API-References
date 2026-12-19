---
title: "Aspose::Email::Clients::Pop3::Pop3Client класс"
linktitle: "Pop3Client"
articleTitle: "Pop3Client"
second_title: "Aspose.Email for C++"
description: "Позволяет приложениям получать доступ к сообщениям и управлять ими, используя протокол Post Office Protocol Version 3 (POP3)."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.pop3/pop3client/
---

## Pop3Client class

**Inherits:** Aspose::Email::Clients::EmailClient

Позволяет приложениям получать доступ к сообщениям и управлять ими, используя протокол Post Office Protocol Version 3 (POP3).

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Pop3Client (13 overloads)](./pop3client/) | Инициализирует новый экземпляр класса Pop3Client |

## Методы

| Имя | Описание |
| --- | --- |
| [BeginCommitDeletes (6 overloads)](./begincommitdeletes/) | Начинает фиксировать удаления. |
| [BeginDeleteMessage (12 overloads)](./begindeletemessage/) | Начинает асинхронно выполнять операцию DeleteMessage |
| [BeginDeleteMessages (6 overloads)](./begindeletemessages/) | Начинает асинхронно удалять все сообщения |
| [BeginFetchMessage (12 overloads)](./beginfetchmessage/) | Начинает асинхронно выполнять операцию FetchMessage |
| [BeginFetchMessages (12 overloads)](./beginfetchmessages/) | Начинает асинхронно выполнять операцию FetchMessages |
| [BeginGetMailboxInfo (7 overloads)](./begingetmailboxinfo/) | Начинает получать информацию о статусе почтового ящика |
| [BeginGetMailboxSize (6 overloads)](./begingetmailboxsize/) | Начинает асинхронно выполнять операцию GetMailboxSize |
| [BeginGetMessageCount (12 overloads)](./begingetmessagecount/) | Начинает асинхронно выполнять операцию GetMessageCount |
| [BeginGetMessageHeaders (12 overloads)](./begingetmessageheaders/) | Начинает получать заголовки сообщений |
| [BeginGetMessageInfo (24 overloads)](./begingetmessageinfo/) | Начинает получать информацию об этом сообщении |
| [BeginGetMessageSize (12 overloads)](./begingetmessagesize/) | Начинает асинхронно выполнять операцию GetMessageSize |
| [BeginGetMessageUniqueId (6 overloads)](./begingetmessageuniqueid/) | Начинает получать уникальный идентификатор сообщения |
| [BeginListMessages (25 overloads)](./beginlistmessages/) | Начинает асинхронно выполнять операцию ListMessages |
| [BeginLoadMessageInfoList (12 overloads)](./beginloadmessageinfolist/) | Начинает асинхронно загружать список Pop3MessageInfo |
| [BeginNoop (6 overloads)](./beginnoop/) | Начинает команду 'No operation'. |
| [BeginSaveMessage (12 overloads)](./beginsavemessage/) | Начинает асинхронно выполнять операцию SaveMessage |
| [BeginUndeleteMessages (6 overloads)](./beginundeletemessages/) | Начинает отменять удаление сообщений. Если какие‑то сообщения были помечены как удалённые сервером POP3, они снимаются с пометки. |
| [BeginValidateCredentials (6 overloads)](./beginvalidatecredentials/) | Начинает выполнять проверку учётных данных |
| [CommitDeletes (3 overloads)](./commitdeletes/) | Подтвердить удаления |
| [DeleteMessage (4 overloads)](./deletemessage/) | Удаляет сообщение |
| [DeleteMessages (2 overloads)](./deletemessages/) | Удаляет все сообщения |
| [EndCommitDeletes](./endcommitdeletes/) | Ожидает завершения асинхронной операции. |
| [EndDeleteMessage](./enddeletemessage/) | Ожидает завершения асинхронной операции. |
| [EndDeleteMessages](./enddeletemessages/) | Ожидает завершения асинхронной операции. |
| [EndFetchMessage](./endfetchmessage/) | Ожидает завершения асинхронной операции. |
| [EndFetchMessages](./endfetchmessages/) | Ожидает завершения асинхронной операции. |
| [EndGetMailboxInfo](./endgetmailboxinfo/) | Ожидает завершения асинхронной операции. |
| [EndGetMailboxSize](./endgetmailboxsize/) | Ожидает завершения асинхронной операции. |
| [EndGetMessageCount](./endgetmessagecount/) | Ожидает завершения асинхронной операции. |
| [EndGetMessageHeaders](./endgetmessageheaders/) | Ожидает завершения асинхронной операции. |
| [EndGetMessageInfo](./endgetmessageinfo/) | Ожидает завершения асинхронной операции. |
| [EndGetMessageSize](./endgetmessagesize/) | Ожидает завершения асинхронной операции. |
| [EndGetMessageUniqueId](./endgetmessageuniqueid/) | Ожидает завершения асинхронной операции. |
| [EndListMessages](./endlistmessages/) | Ожидает завершения асинхронной операции. |
| [EndLoadMessageInfoList](./endloadmessageinfolist/) | Ожидает завершения асинхронной операции. |
| [EndNoop](./endnoop/) | Ожидает завершения асинхронной операции. |
| [EndSaveMessage](./endsavemessage/) | Ожидает завершения асинхронной операции. |
| [EndUndeleteMessages](./endundeletemessages/) | Ожидает завершения асинхронной операции. |
| [EndValidateCredentials](./endvalidatecredentials/) | Ожидает завершения ожидающей асинхронной операции. |
| [FetchMessage (4 overloads)](./fetchmessage/) | Получает сообщение |
| [FetchMessages (4 overloads)](./fetchmessages/) | Получает сообщения |
| [get_AllowedAuthentication](./get_allowedauthentication/) | Получает перечисление типов аутентификации, разрешённых пользователем |
| [get_DefaultPort](./get_defaultport/) | Получает порт по умолчанию для клиента |
| [get_Pool](./get_pool/) | Получает пул соединений для клиента |
| [get_SupportedAuthentication](./get_supportedauthentication/) | Получает перечисление типов аутентификации, поддерживаемых сервером |
| [GetMailboxInfo (4 overloads)](./getmailboxinfo/) | Получает информацию о статусе почтового ящика |
| [GetMailboxSize (2 overloads)](./getmailboxsize/) | Получает размер почтового ящика |
| [GetMessageCount (4 overloads)](./getmessagecount/) | Получает количество сообщений |
| [GetMessageHeaders (4 overloads)](./getmessageheaders/) | Получает заголовки сообщения |
| [GetMessageInfo (8 overloads)](./getmessageinfo/) | Получает информацию об этом сообщении |
| [GetMessageSize (4 overloads)](./getmessagesize/) | Получает размер сообщения |
| [GetMessageUniqueId (2 overloads)](./getmessageuniqueid/) | Получает уникальный идентификатор сообщения |
| [ListMessages (14 overloads)](./listmessages/) | Перечисляет сообщения. Получает информацию о каждом сообщении |
| [LoadMessageInfoList (4 overloads)](./loadmessageinfolist/) | Загружает список Pop3MessageInfo |
| [Noop (3 overloads)](./noop/) | Команда «No operation» |
| [SaveMessage (8 overloads)](./savemessage/) | Получает и сохраняет сообщение как поток |
| [set_AllowedAuthentication](./set_allowedauthentication/) | Устанавливает перечисление типов аутентификации, разрешённых пользователем |
| [UndeleteMessages (2 overloads)](./undeletemessages/) | Восстанавливает сообщения. Если какие‑то сообщения были помечены как удалённые сервером POP3, они снимаются с пометки. |
| [ValidateCredentials (2 overloads)](./validatecredentials/) | Выполняет проверку учётных данных |

