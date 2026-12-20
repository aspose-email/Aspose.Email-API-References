---
title: "Класс **PersonalStorageQueryBuilder**"
second_title: "Aspose.Email для .NET справка по API"
description: "**Aspose.Email.Storage.Pst.PersonalStorageQueryBuilder** класс. Создаёт поисковые запросы для сообщений и папок PST."
type: docs
weight: 19400
url: /ru/net/aspose.email.storage.pst/personalstoragequerybuilder/
---
## PersonalStorageQueryBuilder class

Создаёт поисковые запросы для сообщений и папок PST.

```csharp
public sealed class PersonalStorageQueryBuilder : MailQueryBuilder
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PersonalStorageQueryBuilder](personalstoragequerybuilder/)() | Инициализирует новый экземпляр класса `PersonalStorageQueryBuilder`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Bcc](../../aspose.email.tools.search/mailquerybuilder/bcc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле BCC структуры конверта. |
| [Body](../../aspose.email.tools.search/mailquerybuilder/body/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в теле сообщения. |
| [Cc](../../aspose.email.tools.search/mailquerybuilder/cc/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле CC структуры конверта. |
| [ContainerClass](../../aspose.email.storage.pst/personalstoragequerybuilder/containerclass/) { get; } | Получает поле для поиска папок по классу контейнера. |
| [ContentsCount](../../aspose.email.storage.pst/personalstoragequerybuilder/contentscount/) { get; } | Получает поле для поиска папок по количеству содержащихся в них элементов. |
| [DefaultEncoding](../../aspose.email.tools.search/mailquerybuilder/defaultencoding/) { get; } | Получает кодировку по умолчанию (charset) для построителя запросов |
| [FolderName](../../aspose.email.storage.pst/personalstoragequerybuilder/foldername/) { get; } | Получает поле для поиска папок по имени. |
| [From](../../aspose.email.tools.search/mailquerybuilder/from/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле FROM структуры конверта. |
| [Importance](../../aspose.email.storage.pst/personalstoragequerybuilder/importance/) { get; } | Получает поле для поиска сообщений по важности. |
| [InternalDate](../../aspose.email.tools.search/mailquerybuilder/internaldate/) { get; } | Получает поле, позволяющее находить сообщения по внутренней дате. |
| [MessageClass](../../aspose.email.storage.pst/personalstoragequerybuilder/messageclass/) { get; } | Получает поле для поиска сообщений по классу сообщения. |
| [MessageId](../../aspose.email.storage.pst/personalstoragequerybuilder/messageid/) { get; } | Получает поле для поиска сообщений по заголовку Message-ID. |
| [MessageSize](../../aspose.email.storage.pst/personalstoragequerybuilder/messagesize/) { get; } | Получает поле для поиска сообщений по размеру в байтах. |
| [OnlyFoldersCreatedByUser](../../aspose.email.storage.pst/personalstoragequerybuilder/onlyfolderscreatedbyuser/) { get; } | Получает поле для поиска только папок, созданных пользователем, исключая стандартные папки Outlook. |
| [SentDate](../../aspose.email.tools.search/mailquerybuilder/sentdate/) { get; } | Получает поле, позволяющее находить сообщения по дате отправки. |
| [Subject](../../aspose.email.tools.search/mailquerybuilder/subject/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле SUBJECT структуры конверта. |
| [Text](../../aspose.email.tools.search/mailquerybuilder/text/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в заголовках (subject, from, to, cc) и теле сообщения. |
| [To](../../aspose.email.tools.search/mailquerybuilder/to/) { get; } | Получает поле, позволяющее находить сообщения, содержащие указанную строку в поле TO структуры конверта. |
| [UnreadContentsCount](../../aspose.email.storage.pst/personalstoragequerybuilder/unreadcontentscount/) { get; } | Получает поле для поиска папок по количеству непрочитанных элементов в них. |

## Методы

| Имя | Описание |
| --- | --- |
| [FindConversationThread](../../aspose.email.storage.pst/personalstoragequerybuilder/findconversationthread/)(MessageInfo) | Добавляет условие, находящее сообщения той же беседы, что и указанное сообщение. |
| [GetQuery](../../aspose.email.tools.search/mailquerybuilder/getquery/)() | Получает запрос. |
| [HasFlags](../../aspose.email.storage.pst/personalstoragequerybuilder/hasflags/)(MapiMessageFlags) | Добавляет условие, находящее сообщения с установленными указанными флагами. |
| [HasNoFlags](../../aspose.email.storage.pst/personalstoragequerybuilder/hasnoflags/)(MapiMessageFlags) | Добавляет условие, находящее сообщения без указанных флагов. |
| [HasNoSubfolders](../../aspose.email.storage.pst/personalstoragequerybuilder/hasnosubfolders/)() | Добавляет условие, находящее папки без подпапок. |
| [HasSubfolders](../../aspose.email.storage.pst/personalstoragequerybuilder/hassubfolders/)() | Добавляет условие, находящее папки с подпапками. |
| [Or](../../aspose.email.tools.search/mailquerybuilder/or/)(MailQuery, MailQuery) | Ищет сообщения, соответствующие любому из поисковых ключей. Обеспечивает дизъюнкцию между двумя выражениями (OR). |

## Замечания

Добавьте условия через поля построителя: для сообщений — поля, унаследованные от `MailQueryBuilder`, такие как `From` или `Subject`, и поля, такие как `MessageClass`; для папок — `FolderName`, `ContentsCount` и подобные. Все условия объединяются. Передайте результат `GetQuery` в `FolderInfo.GetContents` или `FolderInfo.GetSubFolders`.

## Примеры

Этот пример находит непрочитанные сообщения во входящих от указанного отправителя, тема которых содержит "invoice".

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);

    var builder = new PersonalStorageQueryBuilder();
    builder.From.Contains("billing@example.com");
    builder.Subject.Contains("invoice", true);
    builder.HasNoFlags(MapiMessageFlags.MSGFLAG_READ);

    foreach (var messageInfo in inbox.GetContents(builder.GetQuery()))
    {
        Console.WriteLine(messageInfo.Subject);
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)

    Dim builder As New PersonalStorageQueryBuilder()
    builder.From.Contains("billing@example.com")
    builder.Subject.Contains("invoice", True)
    builder.HasNoFlags(MapiMessageFlags.MSGFLAG_READ)

    For Each messageInfo As MessageInfo In inbox.GetContents(builder.GetQuery())
        Console.WriteLine(messageInfo.Subject)
    Next
End Using
```

### См. также

* class [MailQueryBuilder](../../aspose.email.tools.search/mailquerybuilder/)
* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


