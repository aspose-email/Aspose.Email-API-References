---
title: "Aspose::Email::Storage::Mbox::MboxStorageReader класс"
linktitle: "MboxStorageReader"
articleTitle: "MboxStorageReader"
second_title: "Aspose.Email for C++"
description: "Представляет файл MBOX и предоставляет методы для чтения и извлечения сообщений."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.mbox/mboxstoragereader/
---

## MboxStorageReader class

Представляет файл MBOX и предоставляет методы для чтения и извлечения сообщений. Формат файла MBOX используется для хранения коллекции электронных сообщений.

Следующий предоставленный код предназначен для обработки электронных сообщений, хранящихся в файле MBOX, с использованием класса MboxStorageReader.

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

```vb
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

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MboxStorageReader (2 overloads)](./mboxstoragereader/) | Инициализирует новый экземпляр класса MboxStorageReader. |

## Методы

| Имя | Описание |
| --- | --- |
| [ByteArrayStartsFromMarker](./bytearraystartsfrommarker/) | Проверяет, начинается ли массив с заданного маркера. |
| [Cancel](./cancel/) | Этот метод используется для прерывания операции разделения. |
| [ContainsAsctime](./containsasctime/) | Определяет, содержит ли указанная строка строку asctime. |
| [CreateReader (2 overloads)](./createreader/) | Создаёт экземпляр считывателя. |
| [Dispose (2 overloads)](./dispose/) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [EnumerateMessageInfo (3 overloads)](./enumeratemessageinfo/) | Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище. |
| [EnumerateMessages (6 overloads)](./enumeratemessages/) | Предоставляет перечислитель, поддерживающий итерацию сообщений в хранилище. |
| [ExtractMessage](./extractmessage/) | Получите сообщение из MBOX. |
| [get_BaseStream](./get_basestream/) | Получает базовый поток. |
| [get_CurrentDataSize](./get_currentdatasize/) | Получает количество байтов, прочитанных методом ReadNextMessage. |
| [GetTotalItemsCount](./gettotalitemscount/) | Возвращает количество сообщений в хранилище. |
| [GetVentureLicenseState](./getventurelicensestate/) |  |
| [NextMessage (2 overloads)](./nextmessage/) | Получает информацию о следующем сообщении. |
| [ReadLine](./readline/) | Читает строку из потока. |
| [ReadNextMessage (5 overloads)](./readnextmessage/) | Читает следующее сообщение из базового потока хранилища. |
| [set_CurrentDataSize](./set_currentdatasize/) | Получает количество байтов, прочитанных методом ReadNextMessage. |
| [SetPositionByIndex](./setpositionbyindex/) | Реализовано в Aspose::Email::Storage::Mbox::MboxrdStorageReader и Aspose::Email::Storage::Mbox::MboxoStorageReader. |
| [SplitInto (2 overloads)](./splitinto/) | Разделяет хранилище mbox на части меньшего размера. |
| [MboxoStorageReader](./mboxostoragereader/) |  |
| [MboxrdStorageReader](./mboxrdstoragereader/) |  |
| [EmlCopied](./emlcopied/) | Событие, происходящее после успешного копирования объекта MailMessage в методе SplitInto(long, string). |
| [EmlCopying](./emlcopying/) | Событие, происходящее перед процессом копирования объекта MailMessage в методе SplitInto(long, string). |
| [EmptyFromMarkerCR](./emptyfrommarkercr/) |  |
| [EmptyFromMarkerCRLF](./emptyfrommarkercrlf/) |  |
| [EmptyFromMarkerLF](./emptyfrommarkerlf/) |  |
| [FromMarker](./frommarker/) | "From " подпись, указывает на начало сообщения. |
| [MboxFileCreated](./mboxfilecreated/) | Событие, происходящее при создании нового файла MBOX в методе SplitInto(long, string). |
| [MboxFileFilled](./mboxfilefilled/) | Событие, происходящее после заполнения файла MBOX данными в методе SplitInto(long, string). |
| [MboxoMarker](./mboxomarker/) | Формат mbox использует одну пустую строку, за которой следует строка 'From ' (с пробелом), для разделения сообщений. В формате mboxo адрес электронной почты отправителя в разделителе сообщения заменяется постоянной строкой '???@???', т.е. 'From ???@???'. |
| [msgCount](./msgcount/) |  |
| [mVentureLicense](./mventurelicense/) |  |
| [preferredTextEncoding](./preferredtextencoding/) |  |

