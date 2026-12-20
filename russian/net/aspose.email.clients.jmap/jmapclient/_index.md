---
title: "Класс JmapClient"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Jmap.JmapClient класс. Доступ к почте JMAP с использованием сообщений и метаданных Aspose.Email"
type: docs
weight: 15580
url: /ru/net/aspose.email.clients.jmap/jmapclient/
---
## JmapClient class

Получает доступ к почте JMAP с использованием сообщений и метаданных Aspose.Email.

```csharp
public sealed class JmapClient : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [JmapClient](jmapclient/)(JmapClientOptions) | Инициализирует клиент. Настройки фиксируются; внедрённый транспорт остаётся принадлежащим вызывающему. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AccessToken](../../aspose.email.clients.jmap/jmapclient/accesstoken/) { get; set; } | Получает или задает токен доступа, используемый для последующих запросов. |
| [AccountId](../../aspose.email.clients.jmap/jmapclient/accountid/) { get; } | Получает выбранный почтовый аккаунт после подключения. |
| [Session](../../aspose.email.clients.jmap/jmapclient/session/) { get; } | Получает обнаруженную сессию или null до подключения. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddMessageToFolder](../../aspose.email.clients.jmap/jmapclient/addmessagetofolder/)(string, string, CancellationToken) | Добавляет сообщение в папку, не удаляя его из других папок. |
| [AddMessageToFolderAsync](../../aspose.email.clients.jmap/jmapclient/addmessagetofolderasync/)(string, string, CancellationToken) | Выполняет AddMessageToFolder в рабочем потоке с отменой HTTP‑ввода/вывода. |
| [AppendMessage](../../aspose.email.clients.jmap/jmapclient/appendmessage/)(string, MailMessage, CancellationToken) | Импортирует MailMessage в папку и возвращает идентификатор письма JMAP. |
| [AppendMessageAsync](../../aspose.email.clients.jmap/jmapclient/appendmessageasync/)(string, MailMessage, CancellationToken) | Выполняет AppendMessage в рабочем потоке с отменой HTTP‑ввода/вывода. |
| [Connect](../../aspose.email.clients.jmap/jmapclient/connect/)(CancellationToken) | Обнаруживает сессию и выбирает почтовый аккаунт. |
| [ConnectAsync](../../aspose.email.clients.jmap/jmapclient/connectasync/)(CancellationToken) | Выполняет Connect в рабочем потоке с отменой HTTP‑ввода/вывода. |
| [CreateFolder](../../aspose.email.clients.jmap/jmapclient/createfolder/)(string, string, CancellationToken) | Создаёт папку и возвращает её метаданные, назначенные сервером. |
| [CreateFolderAsync](../../aspose.email.clients.jmap/jmapclient/createfolderasync/)(string, string, CancellationToken) | Выполняет CreateFolder в рабочем потоке с отменой HTTP‑ввода/вывода. |
| [DeleteFolder](../../aspose.email.clients.jmap/jmapclient/deletefolder/)(string, CancellationToken) | Удаляет пустую папку. Сообщения никогда не удаляются неявно. |
| [DeleteFolderAsync](../../aspose.email.clients.jmap/jmapclient/deletefolderasync/)(string, CancellationToken) | Выполняет DeleteFolder в рабочем потоке с отменой HTTP‑ввода/вывода. |
| [DeleteMessage](../../aspose.email.clients.jmap/jmapclient/deletemessage/)(string, CancellationToken) | Навсегда уничтожает сообщение во всех папках. Эта операция не может быть отменена. |
| [DeleteMessageAsync](../../aspose.email.clients.jmap/jmapclient/deletemessageasync/)(string, CancellationToken) | Выполняет DeleteMessage в рабочем потоке с отменой HTTP‑ввода/вывода. |
| [Dispose](../../aspose.email.clients.jmap/jmapclient/dispose/)() | Освобождает этот клиент. Внедрённый транспорт не уничтожается. |
| [FetchMessage](../../aspose.email.clients.jmap/jmapclient/fetchmessage/)(string, CancellationToken) | Скачивает полное MIME‑сообщение, включая вложения. |
| [FetchMessageAsync](../../aspose.email.clients.jmap/jmapclient/fetchmessageasync/)(string, CancellationToken) | Запускает FetchMessage в рабочем потоке с отменой HTTP ввода-вывода. |
| [ListFolders](../../aspose.email.clients.jmap/jmapclient/listfolders/)(CancellationToken) | Выводит список почтовых папок в выбранном аккаунте. |
| [ListFoldersAsync](../../aspose.email.clients.jmap/jmapclient/listfoldersasync/)(CancellationToken) | Запускает ListFolders в рабочем потоке с отменой HTTP ввода-вывода. |
| [ListIdentities](../../aspose.email.clients.jmap/jmapclient/listidentities/)(CancellationToken) | Выводит отправляющие идентичности для выбранного аккаунта. |
| [ListIdentitiesAsync](../../aspose.email.clients.jmap/jmapclient/listidentitiesasync/)(CancellationToken) | Запускает ListIdentities в рабочем потоке с отменой HTTP ввода-вывода. |
| [ListMessages](../../aspose.email.clients.jmap/jmapclient/listmessages/)(string, MailQuery, int, int, CancellationToken) | Выводит страницу метаданных сообщений, при необходимости отфильтрованную с помощью MailQuery. |
| [ListMessagesAsync](../../aspose.email.clients.jmap/jmapclient/listmessagesasync/)(string, MailQuery, int, int, CancellationToken) | Запускает ListMessages в рабочем потоке с отменой HTTP ввода-вывода. |
| [MoveMessage](../../aspose.email.clients.jmap/jmapclient/movemessage/)(string, string, string, CancellationToken) | Перемещает между двумя папками, сохраняя все остальные членства. |
| [MoveMessageAsync](../../aspose.email.clients.jmap/jmapclient/movemessageasync/)(string, string, string, CancellationToken) | Запускает MoveMessage в рабочем потоке с отменой HTTP ввода-вывода. |
| [RemoveMessageFromFolder](../../aspose.email.clients.jmap/jmapclient/removemessagefromfolder/)(string, string, CancellationToken) | Удаляет только указанное членство в папке. |
| [RemoveMessageFromFolderAsync](../../aspose.email.clients.jmap/jmapclient/removemessagefromfolderasync/)(string, string, CancellationToken) | Запускает RemoveMessageFromFolder в рабочем потоке с отменой HTTP ввода-вывода. |
| [RenameFolder](../../aspose.email.clients.jmap/jmapclient/renamefolder/)(string, string, CancellationToken) | Переименовывает папку, идентифицированную по её серверному ID. |
| [RenameFolderAsync](../../aspose.email.clients.jmap/jmapclient/renamefolderasync/)(string, string, CancellationToken) | Запускает RenameFolder в рабочем потоке с отменой HTTP ввода-вывода. |
| [Send](../../aspose.email.clients.jmap/jmapclient/send/)(MailMessage, string, string, CancellationToken) | Импортирует и отправляет MailMessage с явно выбранной идентичностью и папкой черновиков. |
| [SendAsync](../../aspose.email.clients.jmap/jmapclient/sendasync/)(MailMessage, string, string, CancellationToken) | Запускает Send в рабочем потоке с отменой HTTP ввода-вывода. |
| [SetMessageKeyword](../../aspose.email.clients.jmap/jmapclient/setmessagekeyword/)(string, string, bool, CancellationToken) | Добавляет или удаляет ключевое слово без замены остальных ключевых слов. |
| [SetMessageKeywordAsync](../../aspose.email.clients.jmap/jmapclient/setmessagekeywordasync/)(string, string, bool, CancellationToken) | Запускает SetMessageKeyword в рабочем потоке с отменой HTTP ввода-вывода. |

## Замечания

Экземпляры предназначены для последовательного использования. Создавайте отдельные клиенты для параллельных операций. Блоб‑сообщения буферизуются в памяти. Клиент никогда не повторяет изменения автоматически.

### См. также

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


