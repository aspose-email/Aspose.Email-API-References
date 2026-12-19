---
title: "Aspose::Email::Storage::Olm::OlmStorage class"
linktitle: "OlmStorage"
articleTitle: "OlmStorage"
second_title: "Aspose.Email for C++"
description: "Представляет файл хранилища Outlook for Mac (.OLM) и предоставляет возможности доступа и манипуляции данными в файле, такими как электронные письма, контакты, календари"
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.olm/olmstorage/
---

## OlmStorage class

Представляет файл хранилища Outlook for Mac (.OLM) и предоставляет возможности доступа и манипуляции данными в файле, такими как электронные письма, контакты, календари, задачи и заметки.

Класс OlmStorage позволяет пользователям читать и взаимодействовать с содержимым файлов .OLM, обычно используемых Microsoft Outlook for Mac. Этот класс обрабатывает различные типы данных, хранящиеся в файле .OLM, предоставляя методы для перечисления и извлечения информации.

Следующий код показывает, как получить доступ и извлечь информацию из файла данных Outlook for Mac (.olm файл).

```csharp
using (var olm = OlmStorage.FromFile("storage.olm"))
{
 // Получите общее количество элементов в хранилище OLM.
    var totalItemsCount = olm.GetTotalItemsCount();
    Console.WriteLine($"Total items count: {totalItemsCount}");
 
 // Итерируйтесь по каждой папке в хранилище OLM.
 foreach (var olmFolder in olm.GetFolders())
    {
 // Выведите имя текущей обрабатываемой папки и количество сообщений, которое она содержит.
        Console.WriteLine($"Folder: {olmFolder.Name}");
        Console.WriteLine($"Total items: {olmFolder.MessageCount}");
 
 // Итерируйтесь по каждому сообщению в текущей папке.
 foreach (var messageInfo in olmFolder.EnumerateMessages())
        {
 // Выведите тему текущего сообщения в консоль.
            Console.WriteLine($"Subject: {messageInfo.Subject}");
 
 // Извлеките полный объект сообщения из хранилища OLM.
            var msg = olm.ExtractMapiMessage(messageInfo);
 
 // Сохраните извлечённое сообщение как файл .msg.
            msg.Save($"{msg.Subject}.msg");
        }
    }
}
```

```vb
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

## Конструкторы

| Имя | Описание |
| --- | --- |
| [OlmStorage (3 overloads)](./olmstorage/) | Инициализирует новый экземпляр класса OlmStorage. Позволяет установить метод обратного вызова для обработки исключений, возникающих во время обхода хранилища OLM. |

## Методы

| Имя | Описание |
| --- | --- |
| [Dispose (2 overloads)](./dispose/) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [EnumerateMessages](./enumeratemessages/) | Предоставляет перечислитель, который поддерживает итерацию сообщений в папке. |
| [ExtractMapiMessage (2 overloads)](./extractmapimessage/) | Получите сообщение из хранилища OLM. |
| [FromFile](./fromfile/) | Загрузите хранилище OLM из файла. |
| [FromStream](./fromstream/) | Загрузите OLM из потока. |
| [get_FolderHierarchy](./get_folderhierarchy/) | Возвращает иерархию папок. |
| [GetCategories](./getcategories/) | Получает поддерживаемые категории элементов. |
| [GetFolder](./getfolder/) | Получает папку по имени. |
| [GetFolders](./getfolders/) | Получает коллекцию папок. |
| [GetTotalItemsCount](./gettotalitemscount/) | Получает общее количество элементов. Возвращает общее число сообщений, содержащихся в OLM. |
| [Load (2 overloads)](./load/) | Загружает хранилище OLM из потока. Этот метод используется, когда объект OlmStorage создаётся с помощью конструктора, принимающего параметр TraversalExceptionsCallback. |
| [SetVentureLicense](./setventurelicense/) |  |

