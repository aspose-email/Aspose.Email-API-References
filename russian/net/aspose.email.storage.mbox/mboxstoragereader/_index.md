---
title: "Класс MboxStorageReader"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Storage.Mbox.MboxStorageReader класс. Представляет файл MBOX и предоставляет методы для чтения и извлечения сообщений. Формат файла MBOX используется для хранения коллекции электронных сообщений"
type: docs
weight: 19040
url: /ru/net/aspose.email.storage.mbox/mboxstoragereader/
---
## MboxStorageReader class

Представляет файл MBOX и предоставляет методы для чтения и извлечения сообщений. Формат файла MBOX используется для хранения коллекции электронных сообщений.

```csharp
public abstract class MboxStorageReader : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| [BaseStream](../../aspose.email.storage.mbox/mboxstoragereader/basestream/) { get; } | Получает базовый поток. |
| [CurrentDataSize](../../aspose.email.storage.mbox/mboxstoragereader/currentdatasize/) { get; } | Получает количество байтов, читаемых методом ReadNextMessage. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateReader](../../aspose.email.storage.mbox/mboxstoragereader/createreader/#createreader)(Stream, MboxLoadOptions) | Создаёт экземпляр считывателя. |
| static [CreateReader](../../aspose.email.storage.mbox/mboxstoragereader/createreader/#createreader_1)(string, MboxLoadOptions) | Создаёт экземпляр считывателя. |
| [Dispose](../../aspose.email.storage.mbox/mboxstoragereader/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/#enumeratemessageinfo)() | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/#enumeratemessageinfo_1)(MailQuery) | Перечисляет информацию о сообщениях, соответствующую указанному запросу. |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/#enumeratemessageinfo_2)(int, int) | Перечисляет заданное количество записей информации о сообщениях, начиная с указанного индекса. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages)() | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_1)(EmlLoadOptions) | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_4)(MailQuery) | Перечисляет почтовые сообщения, соответствующие указанному запросу. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_2)(EmlLoadOptions, MailQuery) | Перечисляет почтовые сообщения, соответствующие указанному запросу, используя предоставленные параметры загрузки. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_5)(int, int) | Перечисляет заданное количество почтовых сообщений, начиная с указанного индекса. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/#enumeratemessages_3)(EmlLoadOptions, int, int) | Перечисляет заданное количество почтовых сообщений, начиная с указанного индекса, используя предоставленные параметры загрузки. |
| [ExtractMessage](../../aspose.email.storage.mbox/mboxstoragereader/extractmessage/)(string, EmlLoadOptions) | Получить сообщение из MBOX. |
| abstract [GetTotalItemsCount](../../aspose.email.storage.mbox/mboxstoragereader/gettotalitemscount/)() | Возвращает количество сообщений в хранилище. |
| abstract [NextMessage](../../aspose.email.storage.mbox/mboxstoragereader/nextmessage/)() | Получает информацию о следующем сообщении. |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage)() | Читает следующее сообщение из базового потока хранилища. |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage_1)(EmlLoadOptions) | Читает следующее сообщение из базового потока хранилища. |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage_2)(out string) | Читает следующее сообщение из базового потока хранилища. |
| abstract [ReadNextMessage](../../aspose.email.storage.mbox/mboxstoragereader/readnextmessage/#readnextmessage_3)(out string, EmlLoadOptions) | Читает следующее сообщение из базового потока хранилища. |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/#splitinto_2)(long, string) | Разделяет хранилище mbox на части меньшего размера. |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/#splitinto_3)(long, string, string) |  |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/#splitintoasync_1)(long, string, CancellationToken) | Разделяет хранилище mbox на части меньшего размера. |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/#splitintoasync)(long, string, string, CancellationToken) | Разделяет хранилище mbox на части меньшего размера. |
| static [CreateReaderAsync](../../aspose.email.storage.mbox/mboxstoragereader/createreaderasync/#createreaderasync)(Stream, MboxLoadOptions, CancellationToken) | Создаёт экземпляр считывателя. |
| static [CreateReaderAsync](../../aspose.email.storage.mbox/mboxstoragereader/createreaderasync/#createreaderasync_1)(string, MboxLoadOptions, CancellationToken) | Создаёт экземпляр считывателя. |

## События

| Имя | Описание |
| --- | --- |
| event [EmlCopied](../../aspose.email.storage.mbox/mboxstoragereader/emlcopied/) | Событие, которое происходит после успешного копирования объекта [`MailMessage`](../../aspose.email/mailmessage/) в методе [`SplitInto`](./splitinto/). |
| event [EmlCopying](../../aspose.email.storage.mbox/mboxstoragereader/emlcopying/) | Событие, которое происходит перед процессом копирования объекта [`MailMessage`](../../aspose.email/mailmessage/) в методе [`SplitInto`](./splitinto/). |
| event [MboxFileCreated](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilecreated/) | Событие, которое происходит при создании нового файла MBOX во время выполнения метода [`SplitInto`](./splitinto/). |
| event [MboxFileFilled](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilefilled/) | Событие, которое происходит после заполнения файла MBOX данными в методе [`SplitInto`](./splitinto/). |

## Примеры

Следующий предоставленный код предназначен для обработки электронных сообщений, хранящихся в файле MBOX, с использованием класса MboxStorageReader.

[C#]

```csharp
// Создайте экземпляр MboxStorageReader, используя фабричный метод 'CreateReader'.
var mbox = MboxStorageReader.CreateReader("storage.mbox", new MboxLoadOptions());

// Итерируйте каждый объект информации о сообщении в хранилище mbox.
foreach (var mboxMessageInfo in mbox.EnumerateMessageInfo())
{
    Console.WriteLine($"Subject: {mboxMessageInfo.Subject}");
    Console.WriteLine($"From: {mboxMessageInfo.From}");
    Console.WriteLine($"To: {mboxMessageInfo.To}");

    // Извлеките полный объект MIME‑сообщения из хранилища MBOX, используя уникальный идентификатор записи сообщения.
    var eml = mbox.ExtractMessage(mboxMessageInfo.EntryId, new EmlLoadOptions());
    
    // Сохраните извлечённое MIME‑сообщение в файл с расширением .eml.
    eml.Save($"{eml.Subject}.eml");
}
```

[Visual Basic]

```csharp
' Create an instance of the MboxStorageReader using the factory method 'CreateReader'.
Dim mbox As MboxStorageReader = MboxStorageReader.CreateReader("storage.mbox", New MboxLoadOptions())

' Iterate through each message info object in the mbox storage.
For Each mboxMessageInfo As var In mbox.EnumerateMessageInfo()
    Console.WriteLine($"Subject: {mboxMessageInfo.Subject}")
    Console.WriteLine($"From: {mboxMessageInfo.From}")
    Console.WriteLine($"To: {mboxMessageInfo.To}")

    ' Extract the full MIME message object from the MBOX storage using the message's unique entry ID.
    Dim eml As var = mbox.ExtractMessage(mboxMessageInfo.EntryId, New EmlLoadOptions())

    ' Save the extracted MIME message as an .eml file.
    eml.Save($"{eml.Subject}.eml")
Next
```

### См. также

* namespace [Aspose.Email.Storage.Mbox](../../aspose.email.storage.mbox/)
* assembly [Aspose.Email](../../)


