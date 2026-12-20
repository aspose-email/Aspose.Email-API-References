---
title: "Класс PersonalStorage"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Pst.PersonalStorage. Предоставляет функциональность для доступа и изменения файлов PST Personal Storage Table, используемых Microsoft Outlook."
type: docs
weight: 19380
url: /ru/net/aspose.email.storage.pst/personalstorage/
---
## PersonalStorage class

Предоставляет функциональность для доступа и манипулирования файлами PST (Personal Storage Table), используемыми Microsoft Outlook.

```csharp
public class PersonalStorage : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PersonalStorage](personalstorage/)(TraversalExceptionsCallback) | Инициализирует новый экземпляр класса `PersonalStorage`, который сообщает о проблемах, найденных при чтении повреждённого PST, через обратный вызов вместо выбрасывания исключения. Вызовите `Load`, чтобы открыть файл. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CanWrite](../../aspose.email.storage.pst/personalstorage/canwrite/) { get; } | Возвращает значение, указывающее, открыт ли PST для записи. |
| [Format](../../aspose.email.storage.pst/personalstorage/format/) { get; } | Получает формат файла. |
| [IsUnicode](../../aspose.email.storage.pst/personalstorage/isunicode/) { get; } | Возвращает значение, указывающее, находится ли PST в формате Unicode. Только PST‑файлы в формате Unicode можно редактировать; более старый формат ANSI доступен только для чтения. |
| [RootFolder](../../aspose.email.storage.pst/personalstorage/rootfolder/) { get; } | Получает корневую папку PST, содержащую все остальные папки. |
| [Store](../../aspose.email.storage.pst/personalstorage/store/) { get; } | Получает хранилище сообщений PST. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Create](../../aspose.email.storage.pst/personalstorage/create/#create)(Stream, FileFormatVersion) | Создаёт новый PST в потоке. |
| static [Create](../../aspose.email.storage.pst/personalstorage/create/#create_2)(string, FileFormatVersion) | Создаёт новый PST‑файл. |
| static [Create](../../aspose.email.storage.pst/personalstorage/create/#create_1)(Stream, FileFormatVersion, bool) | Создаёт новый PST в потоке. |
| static [FromFile](../../aspose.email.storage.pst/personalstorage/fromfile/#fromfile)(string) | Открывает файл PST или OST для чтения и записи. |
| static [FromFile](../../aspose.email.storage.pst/personalstorage/fromfile/#fromfile_2)(string, bool) | Открывает файл PST или OST. |
| static [FromFile](../../aspose.email.storage.pst/personalstorage/fromfile/#fromfile_1)(string, PersonalStorageLoadOptions) | Открывает файл PST или OST с указанными параметрами. |
| static [FromStream](../../aspose.email.storage.pst/personalstorage/fromstream/#fromstream)(Stream) | Открывает PST или OST из потока для чтения и записи. |
| static [FromStream](../../aspose.email.storage.pst/personalstorage/fromstream/#fromstream_2)(Stream, bool) | Открывает PST или OST из потока. |
| static [FromStream](../../aspose.email.storage.pst/personalstorage/fromstream/#fromstream_1)(Stream, PersonalStorageLoadOptions) | Открывает PST или OST из потока с указанными параметрами. |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage)(MessageInfo, string) | Добавляет вложение к указанному сообщению, используя файл, расположенный по предоставленному пути. |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage_2)(string, string) | Добавляет вложение к сообщению, идентифицированному указанным идентификатором записи, используя файл, расположенный по предоставленному пути. |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage_1)(MessageInfo, string, Stream) | Добавляет вложение к указанному сообщению, используя предоставленный поток в качестве содержимого вложения. |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage_3)(string, string, Stream) | Добавляет вложение к сообщению, идентифицированному указанным идентификатором записи, используя предоставленный поток. |
| [ChangeMessage](../../aspose.email.storage.pst/personalstorage/changemessage/)(string, MapiPropertyCollection) | Изменяет свойства сообщения. |
| [ConvertTo](../../aspose.email.storage.pst/personalstorage/convertto/)(FileFormat) | Преобразует открытый файл в указанный формат. |
| [CreatePredefinedFolder](../../aspose.email.storage.pst/personalstorage/createpredefinedfolder/#createpredefinedfolder)(string, StandardIpmFolder) | Создаёт стандартную папку Outlook, например Входящие или Календарь, с указанным именем. |
| [CreatePredefinedFolder](../../aspose.email.storage.pst/personalstorage/createpredefinedfolder/#createpredefinedfolder_1)(string, StandardIpmFolder, bool) | Создаёт стандартную папку Outlook, например Входящие или Календарь, с указанным именем. |
| [DeleteItem](../../aspose.email.storage.pst/personalstorage/deleteitem/)(string) | Удаляет сообщение или папку по её идентификатору записи. |
| [Dispose](../../aspose.email.storage.pst/personalstorage/dispose/)() | Закрывает PST и освобождает используемые им ресурсы. Основной поток также закрывается, если только хранилище не было открыто или создано с опцией оставить его открытым. |
| [EnumerateMessages](../../aspose.email.storage.pst/personalstorage/enumeratemessages/#enumeratemessages)(string) | Перечисляет сообщения папки с указанным идентификатором записи. |
| [EnumerateMessages](../../aspose.email.storage.pst/personalstorage/enumeratemessages/#enumeratemessages_1)(string, int, int) | Перечисляет диапазон сообщений папки с указанным идентификатором записи. |
| [ExtractAttachments](../../aspose.email.storage.pst/personalstorage/extractattachments/#extractattachments)(MessageInfo) | Читает вложения сообщения без загрузки всего сообщения. |
| [ExtractAttachments](../../aspose.email.storage.pst/personalstorage/extractattachments/#extractattachments_1)(string) | Читает вложения сообщения без загрузки всего сообщения. |
| [ExtractMessage](../../aspose.email.storage.pst/personalstorage/extractmessage/#extractmessage_1)(byte[]) | Загружает полное сообщение с указанным идентификатором записи. |
| [ExtractMessage](../../aspose.email.storage.pst/personalstorage/extractmessage/#extractmessage)(MessageInfo) | Загружает полное сообщение, описанное [`MessageInfo`](../messageinfo/). |
| [ExtractMessage](../../aspose.email.storage.pst/personalstorage/extractmessage/#extractmessage_2)(string) | Загружает полное сообщение с указанным идентификатором записи. |
| [ExtractProperty](../../aspose.email.storage.pst/personalstorage/extractproperty/)(byte[], long) | Читает одно свойство элемента без загрузки всего элемента. |
| [ExtractRecipients](../../aspose.email.storage.pst/personalstorage/extractrecipients/#extractrecipients)(MessageInfo) | Читает получателей сообщения без загрузки всего сообщения. |
| [ExtractRecipients](../../aspose.email.storage.pst/personalstorage/extractrecipients/#extractrecipients_1)(string) | Читает получателей сообщения без загрузки всего сообщения. |
| [FindAndEnumerateSoftDeletedItems](../../aspose.email.storage.pst/personalstorage/findandenumeratesoftdeleteditems/)() | Находит мягко удалённые сообщения и возвращает их по одному. |
| [FindAndExtractSoftDeletedItems](../../aspose.email.storage.pst/personalstorage/findandextractsoftdeleteditems/)() | Находит и извлекает все мягко удалённые сообщения PST. |
| [FindMessages](../../aspose.email.storage.pst/personalstorage/findmessages/)(string) | Находит идентификаторы записей сообщений папки. Используйте его для чтения повреждённого PST, когда `FolderInfo.GetContents` и `FolderInfo.EnumerateMessages` вызывают исключение. |
| [FindSubfolders](../../aspose.email.storage.pst/personalstorage/findsubfolders/)(string) | Находит идентификаторы записей подпапок папки. Используйте его для чтения повреждённого PST, когда `FolderInfo.GetSubFolders` и `FolderInfo.EnumerateFolders` вызывают исключение. |
| [GetCategories](../../aspose.email.storage.pst/personalstorage/getcategories/)() | Получает категории, используемые в PST, каждая с её именем и цветом. |
| [GetFolderById](../../aspose.email.storage.pst/personalstorage/getfolderbyid/#getfolderbyid)(byte[]) | Получает папку с указанным идентификатором записи. |
| [GetFolderById](../../aspose.email.storage.pst/personalstorage/getfolderbyid/#getfolderbyid_1)(string) | Получает папку с указанным идентификатором записи. |
| [GetParentFolder](../../aspose.email.storage.pst/personalstorage/getparentfolder/#getparentfolder)(byte[]) | Получает папку, содержащую сообщение или папку. |
| [GetParentFolder](../../aspose.email.storage.pst/personalstorage/getparentfolder/#getparentfolder_1)(string) | Получает папку, содержащую сообщение или папку. |
| [GetPredefinedFolder](../../aspose.email.storage.pst/personalstorage/getpredefinedfolder/)(StandardIpmFolder) | Получает стандартную папку Outlook в PST, например Входящие, Отправленные или Удалённые. |
| [Load](../../aspose.email.storage.pst/personalstorage/load/#load)(Stream) | Открывает PST из потока для чтения, для хранилища, созданного конструктором, принимающим `TraversalExceptionsCallback`. |
| [Load](../../aspose.email.storage.pst/personalstorage/load/#load_1)(string) | Открывает файл PST для чтения, для хранилища, созданного конструктором, принимающим `TraversalExceptionsCallback`. |
| [MergeWith](../../aspose.email.storage.pst/personalstorage/mergewith/#mergewith)(Stream[]) | Объединяет один или несколько других PST‑потоков с этим PST. |
| [MergeWith](../../aspose.email.storage.pst/personalstorage/mergewith/#mergewith_1)(string[]) | Объединяет один или несколько других файлов PST в этот PST. |
| [MergeWithAsync](../../aspose.email.storage.pst/personalstorage/mergewithasync/#mergewithasync)(Stream[], CancellationToken) | Асинхронно объединяет один или несколько других потоков PST в этот PST. |
| [MergeWithAsync](../../aspose.email.storage.pst/personalstorage/mergewithasync/#mergewithasync_1)(string[], CancellationToken) | Асинхронно объединяет один или несколько других файлов PST в этот PST. |
| [MoveItem](../../aspose.email.storage.pst/personalstorage/moveitem/#moveitem)(FolderInfo, FolderInfo) | Перемещает папку в другую родительскую папку того же PST. |
| [MoveItem](../../aspose.email.storage.pst/personalstorage/moveitem/#moveitem_1)(MessageInfo, FolderInfo) | Перемещает сообщение в другую папку того же PST. |
| [SaveAs](../../aspose.email.storage.pst/personalstorage/saveas/#saveas)(Stream, FileFormat) | Сохраняет хранилище в поток в указанном формате. |
| [SaveAs](../../aspose.email.storage.pst/personalstorage/saveas/#saveas_1)(string, FileFormat) | Сохраняет хранилище в другой файл в указанном формате. |
| [SaveMessageToStream](../../aspose.email.storage.pst/personalstorage/savemessagetostream/)(string, Stream) | Сохраняет сообщение в поток в формате Outlook MSG, не загружая его в `MapiMessage`. |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto_2)(IList&lt;MailQuery&gt;, string) | Разделяет PST на несколько файлов по критериям поиска. |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto)(long, string) | Разделяет PST на файлы приблизительно указанного размера. |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto_3)(IList&lt;MailQuery&gt;, string, string) | Разделяет PST на несколько файлов по критериям поиска, именованных с префиксом. |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto_1)(long, string, string) | Разделяет PST на файлы приблизительно указанного размера, именованных с префиксом. |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync_3)(IList&lt;MailQuery&gt;, string, CancellationToken) | Асинхронно разделяет PST на несколько файлов по критериям поиска. |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync_1)(long, string, CancellationToken) | Асинхронно разделяет PST на файлы приблизительно указанного размера. |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync_2)(IList&lt;MailQuery&gt;, string, string, CancellationToken) | Асинхронно разделяет PST на несколько файлов по критериям поиска, именованных с префиксом. |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync)(long, string, string, CancellationToken) | Асинхронно разделяет PST на файлы приблизительно указанного размера, именованных с префиксом. |
| [TryToGetFolderById](../../aspose.email.storage.pst/personalstorage/trytogetfolderbyid/)(string, out FolderInfo) | Пытается получить папку с указанным идентификатором записи. |
| [TryToSaveMessage](../../aspose.email.storage.pst/personalstorage/trytosavemessage/)(string, Stream) | Сохраняет сообщение в поток в формате Outlook MSG, сохраняя насколько возможно повреждённое сообщение, которое можно прочитать, вместо того чтобы завершить с ошибкой. |
| static [CreateAsync](../../aspose.email.storage.pst/personalstorage/createasync/#createasync_1)(Stream, FileFormatVersion, CancellationToken) | Асинхронно создает новый PST в потоке. |
| static [CreateAsync](../../aspose.email.storage.pst/personalstorage/createasync/#createasync_2)(string, FileFormatVersion, CancellationToken) | Асинхронно создает новый файл PST. |
| static [CreateAsync](../../aspose.email.storage.pst/personalstorage/createasync/#createasync)(Stream, FileFormatVersion, bool, CancellationToken) | Асинхронно создает новый PST в потоке. |
| static [FromFileAsync](../../aspose.email.storage.pst/personalstorage/fromfileasync/#fromfileasync_2)(string, CancellationToken) | Асинхронно открывает файл PST или OST для чтения и записи. |
| static [FromFileAsync](../../aspose.email.storage.pst/personalstorage/fromfileasync/#fromfileasync_1)(string, bool, CancellationToken) | Асинхронно открывает файл PST или OST. |
| static [FromFileAsync](../../aspose.email.storage.pst/personalstorage/fromfileasync/#fromfileasync)(string, PersonalStorageLoadOptions, CancellationToken) | Асинхронно открывает файл PST или OST с указанными параметрами. |
| static [FromStreamAsync](../../aspose.email.storage.pst/personalstorage/fromstreamasync/#fromstreamasync_2)(Stream, CancellationToken) | Асинхронно открывает PST или OST из потока для чтения и записи. |
| static [FromStreamAsync](../../aspose.email.storage.pst/personalstorage/fromstreamasync/#fromstreamasync_1)(Stream, bool, CancellationToken) | Асинхронно открывает PST или OST из потока. |
| static [FromStreamAsync](../../aspose.email.storage.pst/personalstorage/fromstreamasync/#fromstreamasync)(Stream, PersonalStorageLoadOptions, CancellationToken) | Асинхронно открывает PST или OST из потока с указанными параметрами. |

## События

| Имя | Описание |
| --- | --- |
| event [ItemMoved](../../aspose.email.storage.pst/personalstorage/itemmoved/) | Происходит, когда элемент перемещается в другую папку. |
| event [StorageProcessed](../../aspose.email.storage.pst/personalstorage/storageprocessed/) | Происходит во время разбиения, после создания нового PST‑файла, и во время слияния, после обработки следующего источника. |
| event [StorageProcessing](../../aspose.email.storage.pst/personalstorage/storageprocessing/) | Происходит перед обработкой следующего PST‑файла во время слияния или разбиения. |

## Замечания

Класс **PersonalStorage** инкапсулирует методы для создания, открытия и работы с содержимым PST‑файлов, включая электронные письма, встречи, контакты, задачи и другую личную информацию.

## Примеры

Этот код служит для просмотра и извлечения сообщений из PST‑файла, выводя метаданные о каждой папке и сообщении, а также извлекая и сохраняя сами сообщения в виде файлов .msg.

[C#]

```csharp
// Откройте PST‑файл, создав экземпляр **PersonalStorage**
using (var pst = PersonalStorage.FromFile("storage.pst"))
{
    // Получите общее количество элементов в PST‑файле
    var totalItemsCount = pst.Store.GetTotalItemsCount();
    
    // Выведите общее количество элементов в консоль
    Console.WriteLine($"Total items count: {totalItemsCount}");

    // Итерируйте каждую подпапку внутри корневой папки PST
    foreach (var folderInfo in pst.RootFolder.GetSubFolders())
    {
        // Выведите отображаемое имя папки в консоль
        Console.WriteLine($"Folder: {folderInfo.DisplayName}");
        // Выведите общее количество элементов в папке в консоль
        Console.WriteLine($"Total items: {folderInfo.ContentCount}");
        // Выведите количество непрочитанных элементов в папке в консоль
        Console.WriteLine($"Total unread items: {folderInfo.ContentUnreadCount}");

        // Переберите каждое сообщение в текущей папке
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

[Visual Basic]

```csharp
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

### См. также

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


