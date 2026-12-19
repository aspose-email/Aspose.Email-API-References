---
title: "Класс Aspose::Email::Storage::Pst::PersonalStorage"
linktitle: "PersonalStorage"
articleTitle: "PersonalStorage"
second_title: "Aspose.Email for C++"
description: "Предоставляет возможность доступа и манипулирования файлами PST (Personal Storage Table), используемыми Microsoft Outlook."
type: docs
weight: 10
url: /ru/cpp/aspose.email.storage.pst/personalstorage/
---

## PersonalStorage class

Предоставляет возможность доступа и манипулирования файлами PST (Personal Storage Table), используемыми Microsoft Outlook.

Класс PersonalStorage инкапсулирует методы создания, открытия и работы с содержимым файлов PST, включая электронные письма, встречи, контакты, задачи и другую личную информацию.

Этот код служит для просмотра и извлечения сообщений из файла PST, выводя метаданные о каждой папке и сообщении, а также извлекая и сохраняя сами сообщения в виде файлов .msg.

```csharp
// Откройте файл PST, создав экземпляр PersonalStorage.
using (var pst = PersonalStorage.FromFile("storage.pst"))
{
 // Получите общее количество элементов в файле PST.
    var totalItemsCount = pst.Store.GetTotalItemsCount();
 
 // Выведите общее количество элементов в консоль.
    Console.WriteLine($"Total items count: {totalItemsCount}");
 
 // Итерируйтесь по каждой подпапке в корневой папке PST.
 foreach (var folderInfo in pst.RootFolder.GetSubFolders())
    {
 // Выведите отображаемое имя папки в консоль.
        Console.WriteLine($"Folder: {folderInfo.DisplayName}");
 // Выведите общее количество элементов в папке в консоль.
        Console.WriteLine($"Total items: {folderInfo.ContentCount}");
 // Выведите количество непрочитанных элементов в папке в консоль.
        Console.WriteLine($"Total unread items: {folderInfo.ContentUnreadCount}");
 
 // Переберите каждое сообщение в текущей папке.
 foreach (var messageInfo in folderInfo.EnumerateMessages())
        {
 // Выведите тему сообщения в консоль
            Console.WriteLine($"Subject: {messageInfo.Subject}");
 
 // Извлеките полный объект сообщения из messageInfo
            var msg = pst.ExtractMessage(messageInfo);
 
 // Сохраните сообщение как файл .msg, используя его тему в качестве имени файла
            msg.Save($"{msg.Subject}.msg");
        }
    }
}
```

```vb
' Open the PST file by creating an instance of PersonalStorage
Using pst As PersonalStorage = PersonalStorage.FromFile("storage.pst")
    ' Retrieve the total number of items in the PST file
    Dim totalItemsCount As Integer = pst.Store.GetTotalItemsCount()
 
 ' Write the total items count to the console
    Console.WriteLine($"Total items count: {totalItemsCount}")
 
    ' Iterate through each subfolder within the root folder of the PST
    For Each folderInfo In pst.RootFolder.GetSubFolders()
 ' Write the display name of the folder to the console
        Console.WriteLine($"Folder: {folderInfo.DisplayName}")
        ' Write the total number of items in the folder to the console
        Console.WriteLine($"Total items: {folderInfo.ContentCount}")
 ' Write the count of unread items in the folder to the console
        Console.WriteLine($"Total unread items: {folderInfo.ContentUnreadCount}")
 
        ' Enumerate through each message in the current folder
        For Each messageInfo In folderInfo.EnumerateMessages()
 ' Write the subject of the message to the console
            Console.WriteLine($"Subject: {messageInfo.Subject}")
 
            ' Extract the full message object from the messageInfo
            Dim msg As MailItem = pst.ExtractMessage(messageInfo)
 
 ' Save the message as a .msg file, using its subject as the filename
            msg.Save($"{msg.Subject}.msg")
        Next
    Next
End Using
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PersonalStorage](./personalstorage/) | Инициализирует новый экземпляр класса PersonalStorage. Позволяет установить метод обратного вызова для обработки исключений, возникающих при обходе PST. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddAttachmentToMessage (4 overloads)](./addattachmenttomessage/) | Добавляет вложение к указанному сообщению, используя файл, расположенный по предоставленному пути. |
| [Cancel](./cancel/) | Этот метод используется для прерывания операции разделения. |
| [ChangeMessage](./changemessage/) | Изменяет свойства сообщения. |
| [CloneFolderStructure](./clonefolderstructure/) | Клонирует структуру папок. |
| [ConvertTo](./convertto/) | Преобразует текущий объект в указанный формат. |
| [Create (3 overloads)](./create/) | Создаёт PST в потоке. |
| [CreateFolderMapping](./createfoldermapping/) | Клонирует структуру папок. |
| [CreatePredefinedFolder (2 overloads)](./createpredefinedfolder/) | Создаёт стандартную папку межличностных сообщений (IPM). |
| [DeleteItem](./deleteitem/) | Удаляет элемент (папку или сообщение) по его entryId |
| [Dispose (2 overloads)](./dispose/) | Выполняет задачи, определённые приложением, связанные с освобождением, высвобождением или сбросом неуправляемых ресурсов. |
| [EnumerateMessages (2 overloads)](./enumeratemessages/) | Предоставляет перечислитель, который поддерживает итерацию сообщений в папке. |
| [ExtractAttachments (2 overloads)](./extractattachments/) | Извлекает вложения. |
| [ExtractMessage (3 overloads)](./extractmessage/) | Получить сообщение из PST. |
| [ExtractProperty](./extractproperty/) | Получает указанное свойство элемента без полного извлечения элемента. |
| [ExtractRecipients (2 overloads)](./extractrecipients/) | Извлекает получателей. |
| [FindAndExtractSoftDeletedItems](./findandextractsoftdeleteditems/) | Находит и извлекает мягко удалённые сообщения из PST. |
| [FindMessages](./findmessages/) | Находит идентификаторы сообщений для текущей папки. Это может быть полезно при чтении повреждённого pst, когда методы GetContents и EnumerateMessages могут вызвать исключение. |
| [FindSubfolders](./findsubfolders/) | Находит идентификаторы подпапок для текущей папки. Это может быть полезно при чтении повреждённого pst, когда методы GetSubfolders и EnumerateFolders могут вызвать исключение. |
| [FromFile (3 overloads)](./fromfile/) | Загрузить PST из файла. |
| [FromStream (3 overloads)](./fromstream/) | Загрузить PST из потока. |
| [get_CanWrite](./get_canwrite/) | Возвращает значение, указывающее, поддерживает ли текущий pst запись. |
| [get_Format](./get_format/) | Получает формат файла. |
| [get_IsUnicode](./get_isunicode/) | Возвращает значение, указывающее, является ли формат файла PST Unicode. Существует две версии формата PST: Unicode и ANSI. |
| [get_RootFolder](./get_rootfolder/) | Получает корневую папку PST. |
| [get_Store](./get_store/) | Получает хранилище сообщений PST. |
| [GetCategories](./getcategories/) | Получает список категорий элементов PST, каждая из которых содержит имя и связанный цвет. |
| [GetFolderById (2 overloads)](./getfolderbyid/) | Получает личную папку из PST. |
| [GetParentFolder (2 overloads)](./getparentfolder/) | Получает родительскую папку сообщения. |
| [GetPredefinedFolder](./getpredefinedfolder/) | Получает стандартную папку межличностных сообщений (IPM) из PST. Outlook может создавать ряд стандартных папок, таких как Outbox, Deleted Items, Sent Items и т.д. |
| [GetVentureLicenseState](./getventurelicensestate/) |  |
| [Load (2 overloads)](./load/) | Загружает PST из потока. Этот метод используется, когда объект PersonalStorage создаётся с помощью конструктора. |
| [MergeWith (2 overloads)](./mergewith/) | Объединяет хранилище pst с одним или несколькими другими потоками pst. Таким образом, объединённый поток является источником. |
| [MoveItem (2 overloads)](./moveitem/) | Перемещает указанную папку в новую родительскую папку внутри текущего pst. |
| [OnStorageProcessed](./onstorageprocessed/) | Вызывает событие E:ChunkCreated. |
| [SaveAs (2 overloads)](./saveas/) | Сохраняет текущий объект в указанный файловый формат в потоке. |
| [SaveMessageToStream](./savemessagetostream/) | Сохраняет сообщение с указанным entryID в поток. |
| [SplitInto (4 overloads)](./splitinto/) | Разделяет хранилище pst на части меньшего размера. |
| [TryToGetFolderById](./trytogetfolderbyid/) | Получает папку, связанную с указанным entry ID. |
| [TryToSaveMessage](./trytosavemessage/) | Сохраняет сообщение с указанным entryID в поток. |
| [ItemMoved](./itemmoved/) | Происходит, когда элемент перемещён в другую папку. |
| [pstDoer](./pstdoer/) | Читатель pst. |
| [StorageProcessed](./storageprocessed/) | Происходит в операциях разделения и объединения, когда создаётся новый фрагмент pst или обрабатывается следующий файл, который будет объединён. |
| [StorageProcessing](./storageprocessing/) | Происходит до обработки хранилища. Событие вызывается перед обработкой следующего хранилища в операциях объединения или разделения. |

