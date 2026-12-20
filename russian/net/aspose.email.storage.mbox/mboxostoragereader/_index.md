---
title: "Класс MboxoStorageReader"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Mbox.MboxoStorageReader. Представляет читатель хранилища формата mboxo, этот формат используется в Eudora."
type: docs
weight: 19060
url: /ru/net/aspose.email.storage.mbox/mboxostoragereader/
---
## MboxoStorageReader class

Представляет читатель хранилища формата mboxo, этот формат используется в Eudora.

```csharp
public sealed class MboxoStorageReader : MboxStorageReader
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MboxoStorageReader](mboxostoragereader/#constructor)(Stream, MboxLoadOptions) | Инициализирует новый экземпляр класса `MboxoStorageReader`. |
| [MboxoStorageReader](mboxostoragereader/#constructor_1)(string, MboxLoadOptions) | Инициализирует новый экземпляр класса [`MboxrdStorageReader`](../mboxrdstoragereader/). |

## Свойства

| Имя | Описание |
| --- | --- |
| [BaseStream](../../aspose.email.storage.mbox/mboxstoragereader/basestream/) { get; } | Получает базовый поток. |
| [CurrentDataSize](../../aspose.email.storage.mbox/mboxstoragereader/currentdatasize/) { get; } | Получает количество байтов, читаемых методом ReadNextMessage. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose](../../aspose.email.storage.mbox/mboxstoragereader/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/)() | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/)(MailQuery) | Перечисляет информацию о сообщениях, соответствующую указанному запросу. |
| [EnumerateMessageInfo](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessageinfo/)(int, int) | Перечисляет заданное количество записей информации о сообщениях, начиная с указанного индекса. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)() | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(EmlLoadOptions) | Предоставляет перечислитель, который поддерживает итерацию сообщений в хранилище. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(MailQuery) | Перечисляет почтовые сообщения, соответствующие указанному запросу. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(EmlLoadOptions, MailQuery) | Перечисляет почтовые сообщения, соответствующие указанному запросу, используя предоставленные параметры загрузки. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(int, int) | Перечисляет заданное количество почтовых сообщений, начиная с указанного индекса. |
| [EnumerateMessages](../../aspose.email.storage.mbox/mboxstoragereader/enumeratemessages/)(EmlLoadOptions, int, int) | Перечисляет заданное количество почтовых сообщений, начиная с указанного индекса, используя предоставленные параметры загрузки. |
| [ExtractMessage](../../aspose.email.storage.mbox/mboxstoragereader/extractmessage/)(string, EmlLoadOptions) | Получить сообщение из MBOX. |
| override [GetTotalItemsCount](../../aspose.email.storage.mbox/mboxostoragereader/gettotalitemscount/)() | Возвращает количество сообщений в хранилище. |
| override [NextMessage](../../aspose.email.storage.mbox/mboxostoragereader/nextmessage/)() | Получает информацию о следующем сообщении. |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage)() | Читает следующее сообщение из базового потока хранилища. |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage_1)(EmlLoadOptions) | Читает следующее сообщение из базового потока хранилища. |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage_2)(out string) | Читает следующее сообщение из базового потока хранилища. |
| override [ReadNextMessage](../../aspose.email.storage.mbox/mboxostoragereader/readnextmessage/#readnextmessage_3)(out string, EmlLoadOptions) | Читает следующее сообщение из базового потока хранилища. |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/)(long, string) | Разделяет хранилище mbox на части меньшего размера. |
| [SplitInto](../../aspose.email.storage.mbox/mboxstoragereader/splitinto/)(long, string, string) |  |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/)(long, string, CancellationToken) | Разделяет хранилище mbox на части меньшего размера. |
| [SplitIntoAsync](../../aspose.email.storage.mbox/mboxstoragereader/splitintoasync/)(long, string, string, CancellationToken) | Разделяет хранилище mbox на части меньшего размера. |

## События

| Имя | Описание |
| --- | --- |
| event [EmlCopied](../../aspose.email.storage.mbox/mboxstoragereader/emlcopied/) | Событие, которое происходит после успешного копирования объекта [`MailMessage`](../../aspose.email/mailmessage/) в методе [`SplitInto`](../mboxstoragereader/splitinto/). |
| event [EmlCopying](../../aspose.email.storage.mbox/mboxstoragereader/emlcopying/) | Событие, которое происходит перед процессом копирования объекта [`MailMessage`](../../aspose.email/mailmessage/) в методе [`SplitInto`](../mboxstoragereader/splitinto/). |
| event [MboxFileCreated](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilecreated/) | Событие, которое происходит при создании нового файла MBOX во время выполнения метода [`SplitInto`](../mboxstoragereader/splitinto/). |
| event [MboxFileFilled](../../aspose.email.storage.mbox/mboxstoragereader/mboxfilefilled/) | Событие, которое происходит после заполнения файла MBOX данными в методе [`SplitInto`](../mboxstoragereader/splitinto/). |

### См. также

* class [MboxStorageReader](../mboxstoragereader/)
* namespace [Aspose.Email.Storage.Mbox](../../aspose.email.storage.mbox/)
* assembly [Aspose.Email](../../)


