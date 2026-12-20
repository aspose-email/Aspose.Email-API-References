---
title: "Класс OlmStorage"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Olm.OlmStorage. Представляет файл хранилища .OLM Outlook для Mac и предоставляет возможности доступа и изменения данных в файле, таких как электронные письма, контакты, календари, задачи и заметки"
type: docs
weight: 19190
url: /ru/net/aspose.email.storage.olm/olmstorage/
---
## OlmStorage class

Представляет файл хранилища Outlook for Mac (.OLM) и предоставляет функции доступа и изменения данных в файле, таких как письма, контакты, календари, задачи и заметки.

```csharp
public class OlmStorage : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [OlmStorage](olmstorage/#constructor_1)(Stream) | Инициализирует новый экземпляр класса `OlmStorage`. |
| [OlmStorage](olmstorage/#constructor_2)(string) | Инициализирует новый экземпляр класса `OlmStorage`. |
| [OlmStorage](olmstorage/#constructor)(TraversalExceptionsCallback) | Инициализирует новый экземпляр класса `OlmStorage`. Позволяет установить метод обратного вызова для обработки исключений, возникающих во время обхода хранилища OLM. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FolderHierarchy](../../aspose.email.storage.olm/olmstorage/folderhierarchy/) { get; } | Получает иерархию папок. |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromFile](../../aspose.email.storage.olm/olmstorage/fromfile/)(string) | Загружает хранилище OLM из файла. |
| static [FromStream](../../aspose.email.storage.olm/olmstorage/fromstream/)(Stream) | Загружает OLM из потока. |
| [Dispose](../../aspose.email.storage.olm/olmstorage/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [EnumerateMessages](../../aspose.email.storage.olm/olmstorage/enumeratemessages/)(OlmFolder) | Предоставляет перечислитель, поддерживающий итерацию сообщений в папке. |
| [ExtractMapiMessage](../../aspose.email.storage.olm/olmstorage/extractmapimessage/#extractmapimessage)(OlmMessageInfo) | Получает сообщение из хранилища OLM. |
| [ExtractMapiMessage](../../aspose.email.storage.olm/olmstorage/extractmapimessage/#extractmapimessage_1)(string) | Получает сообщение из OLM. |
| [GetCategories](../../aspose.email.storage.olm/olmstorage/getcategories/)() | Получает поддерживаемые категории элементов. |
| [GetFolder](../../aspose.email.storage.olm/olmstorage/getfolder/)(string, bool) | Получает папку по имени. |
| [GetFolders](../../aspose.email.storage.olm/olmstorage/getfolders/)() | Получает коллекцию папок. |
| [GetTotalItemsCount](../../aspose.email.storage.olm/olmstorage/gettotalitemscount/)() | Получает общее количество элементов. Возвращает общее число сообщений, содержащихся в OLM. |
| [Load](../../aspose.email.storage.olm/olmstorage/load/#load)(Stream) | Загружает хранилище OLM из потока. Этот метод используется, когда объект OlmStorage создаётся с помощью конструктора, принимающего параметр TraversalExceptionsCallback. |
| [Load](../../aspose.email.storage.olm/olmstorage/load/#load_1)(string) | Загружает хранилище OLM из файла. Этот метод используется, когда объект OlmStorage создаётся с помощью конструктора, принимающего параметр TraversalExceptionsCallback. |

## Замечания

Класс OlmStorage позволяет пользователям читать и взаимодействовать с содержимым файлов .OLM, обычно используемых Microsoft Outlook для Mac. Этот класс обрабатывает различные типы данных, хранящиеся в файле .OLM, предоставляя методы для перечисления и извлечения информации.

## Примеры

Следующий код показывает, как получить доступ и извлечь информацию из файла данных Outlook для Mac (.olm файл).

[C#]

```csharp
using (var olm = OlmStorage.FromFile("storage.olm"))
{
    // Получить общее количество элементов в хранилище OLM.
    var totalItemsCount = olm.GetTotalItemsCount();
    Console.WriteLine($"Total items count: {totalItemsCount}");
    
    // Итерировать каждую папку в хранилище OLM.
    foreach (var olmFolder in olm.GetFolders())
    {
        // Вывести имя текущей итерационной папки и количество содержащихся в ней сообщений.
        Console.WriteLine($"Folder: {olmFolder.Name}");
        Console.WriteLine($"Total items: {olmFolder.MessageCount}");

        // Итерировать каждое сообщение в текущей папке.
        foreach (var messageInfo in olmFolder.EnumerateMessages())
        {
            // Вывести тему текущего сообщения в консоль.
            Console.WriteLine($"Subject: {messageInfo.Subject}");
            
            // Извлечь полный объект сообщения из хранилища OLM.
            var msg = olm.ExtractMapiMessage(messageInfo);
            
            // Сохранить извлечённое сообщение как файл .msg.
            msg.Save($"{msg.Subject}.msg");
        }
    }
}
```

[Visual Basic]

```csharp
Using olm As var = OlmStorage.FromFile("storage.olm")
    ' Retrieve the total number of items in the OLM storage and store the count in totalItemsCount.
    Dim totalItemsCount As Integer = olm.GetTotalItemsCount()

    ' Print the total number of items in the OLM storage to the console.
    Console.WriteLine($"Total items count: {totalItemsCount}")

    ' Iterate through each folder in the OLM storage.
    For Each olmFolder In olm.GetFolders()
        ' Print the name of the currently iterated folder and the count of messages it contains.
        Console.WriteLine($"Folder: {olmFolder.Name}")
        Console.WriteLine($"Total items: {olmFolder.MessageCount}")

        ' Iterate through each message in the current folder.
        For Each messageInfo In olmFolder.EnumerateMessages()
            ' Print the subject of the current message to the console.
            Console.WriteLine($"Subject: {messageInfo.Subject}")

            ' Extract the full message object from the OLM storage using the information from messageInfo.
            Dim msg As var = olm.ExtractMapiMessage(messageInfo)

            ' Save the extracted message as a .msg file on disk using its subject as the filename.
            ' Note: Message subject may need sanitization to be used as a valid filename.
            msg.Save($"{msg.Subject}.msg")
        Next
    Next
End Using
```

### См. также

* namespace [Aspose.Email.Storage.Olm](../../aspose.email.storage.olm/)
* assembly [Aspose.Email](../../)


