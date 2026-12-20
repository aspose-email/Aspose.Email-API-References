---
title: "Класс FolderInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Pst.FolderInfo. Представляет папку PST или OST файла и предоставляет доступ к её сообщениям и подпапкам."
type: docs
weight: 19240
url: /ru/net/aspose.email.storage.pst/folderinfo/
---
## FolderInfo class

Представляет папку файла PST или OST и предоставляет доступ к её сообщениям и подпапкам.

```csharp
public sealed class FolderInfo
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FolderInfo](folderinfo/)() | Инициализирует новый экземпляр класса `FolderInfo`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ContainerClass](../../aspose.email.storage.pst/folderinfo/containerclass/) { get; } | Возвращает класс‑контейнер папки, определяющий тип содержащихся элементов, например `IPF.Note` для почты. |
| [ContentCount](../../aspose.email.storage.pst/folderinfo/contentcount/) { get; } | Возвращает общее количество элементов в папке. |
| [ContentUnreadCount](../../aspose.email.storage.pst/folderinfo/contentunreadcount/) { get; } | Возвращает количество непрочитанных элементов в папке. |
| [DisplayName](../../aspose.email.storage.pst/folderinfo/displayname/) { get; } | Возвращает отображаемое имя папки. |
| [EntryId](../../aspose.email.storage.pst/folderinfo/entryid/) { get; } | Возвращает идентификатор записи папки, который идентифицирует её в PST. |
| [EntryIdString](../../aspose.email.storage.pst/folderinfo/entryidstring/) { get; } | Возвращает идентификатор записи папки в виде строки. |
| [HasSubFolders](../../aspose.email.storage.pst/folderinfo/hassubfolders/) { get; } | Возвращает значение, указывающее, имеет ли объект Folder какие‑либо подпапки. |
| [LastModificationTime](../../aspose.email.storage.pst/folderinfo/lastmodificationtime/) { get; } | Возвращает время последнего изменения. |
| [Properties](../../aspose.email.storage.pst/folderinfo/properties/) { get; } | Возвращает свойства MAPI папки. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddFile](../../aspose.email.storage.pst/folderinfo/addfile/)(string, string) | Добавляет файл в папку как новый элемент с указанным классом сообщения. |
| [AddMapiMessageItem](../../aspose.email.storage.pst/folderinfo/addmapimessageitem/)(IMapiMessageItem) | Добавляет сообщение, контакт, встречу, собрание, задачу, заметку или запись журнала в папку. |
| [AddMessage](../../aspose.email.storage.pst/folderinfo/addmessage/)(MapiMessage) | Добавляет сообщение в папку. |
| [AddMessages](../../aspose.email.storage.pst/folderinfo/addmessages/)(IEnumerable&lt;MapiMessage&gt;) | Добавляет сообщения в папку пакетно, что быстрее, чем добавлять их по одному. |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder)(string) | Добавляет подпапку с указанным именем. |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder_2)(string, bool) | Добавляет подпапку. С помощью *createHierarchy* имя может быть путем, и отсутствующие папки создаются. |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder_1)(string, FolderCreationOptions) | Добавляет подпапку с указанным именем в текущую папку, используя предоставленные параметры создания. |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder_3)(string, string) | Добавляет подпапку с указанным именем и классом контейнера. |
| [ChangeContainerClass](../../aspose.email.storage.pst/folderinfo/changecontainerclass/)(string) | Изменяет класс контейнера папки. |
| [ChangeDisplayName](../../aspose.email.storage.pst/folderinfo/changedisplayname/)(string) | Переименовывает папку. |
| [ChangeMessages](../../aspose.email.storage.pst/folderinfo/changemessages/#changemessages)(MapiPropertyCollection) | Устанавливает указанные свойства для всех сообщений папки. |
| [ChangeMessages](../../aspose.email.storage.pst/folderinfo/changemessages/#changemessages_1)(IEnumerable&lt;string&gt;, MapiPropertyCollection) | Устанавливает указанные свойства для заданных сообщений папки. |
| [DeleteChildItem](../../aspose.email.storage.pst/folderinfo/deletechilditem/)(byte[]) | Удаляет сообщение или подпапку этой папки по её идентификатору записи. |
| [DeleteChildItems](../../aspose.email.storage.pst/folderinfo/deletechilditems/)(IEnumerable&lt;string&gt;) | Удаляет указанные сообщения папки. |
| [EnumerateFolders](../../aspose.email.storage.pst/folderinfo/enumeratefolders/#enumeratefolders)() | Перечисляет подпапки папки. |
| [EnumerateFolders](../../aspose.email.storage.pst/folderinfo/enumeratefolders/#enumeratefolders_1)(FolderKind) | Перечисляет подпапки указанного типа. |
| [EnumerateMapiMessages](../../aspose.email.storage.pst/folderinfo/enumeratemapimessages/)() | Перечисляет сообщения папки как полностью загруженные объекты [`MapiMessage`](../../aspose.email.mapi/mapimessage/). |
| [EnumerateMessageObjects](../../aspose.email.storage.pst/folderinfo/enumeratemessageobjects/)() | Перечисляет сообщения папки как объекты [`MessageObject`](../../aspose.email.mapi.msg/messageobject/). |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages)() | Получает объекты [`MessageInfo`](../messageinfo/) из папки. |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages_2)(MailQuery) | Получает коллекцию объектов [`MessageInfo`](../messageinfo/), соответствующих указанному запросу. |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages_1)(MessageKind) | Получает коллекцию объектов [`MessageInfo`](../messageinfo/) указанного типа. |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages_3)(int, int) | Получает коллекцию объектов [`MessageInfo`](../messageinfo/), начиная с определённого индекса и ограниченную указанным количеством. |
| [EnumerateMessagesEntryId](../../aspose.email.storage.pst/folderinfo/enumeratemessagesentryid/)() | Перечисляет идентификаторы записей сообщений в папке. |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents)() | Получает информацию обо всех сообщениях в папке. |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_4)(bool) | Получает информацию о сообщениях в папке, при необходимости читая повреждённый список сообщений. |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_2)(MailQuery) | Получает информацию о сообщениях, соответствующих запросу. |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_1)(MessageKind) | Получает информацию о сообщениях указанного типа. |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_5)(int, int) | Получает информацию о диапазоне сообщений в папке. |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_3)(MailQuery, int, int) | Получает информацию о диапазоне сообщений, соответствующих запросу. |
| [GetPredefinedType](../../aspose.email.storage.pst/folderinfo/getpredefinedtype/)(bool) | Определяет, какой стандартный папка Outlook, например Входящие или Отправленные, соответствует этой папке. |
| [GetSubFolder](../../aspose.email.storage.pst/folderinfo/getsubfolder/#getsubfolder)(string) | Получает подпапку с указанным именем. |
| [GetSubFolder](../../aspose.email.storage.pst/folderinfo/getsubfolder/#getsubfolder_1)(string, bool) | Получает подпапку с указанным именем, при необходимости игнорируя регистр. |
| [GetSubFolder](../../aspose.email.storage.pst/folderinfo/getsubfolder/#getsubfolder_2)(string, bool, bool) | Извлекает подпапку с указанным именем из текущей папки. |
| [GetSubFolders](../../aspose.email.storage.pst/folderinfo/getsubfolders/#getsubfolders)() | Получает подпапки папки. |
| [GetSubFolders](../../aspose.email.storage.pst/folderinfo/getsubfolders/#getsubfolders_1)(FolderKind) | Получает подпапки указанного типа. |
| [GetSubFolders](../../aspose.email.storage.pst/folderinfo/getsubfolders/#getsubfolders_2)(MailQuery) | Получает подпапки, соответствующие запросу. |
| [MergeWith](../../aspose.email.storage.pst/folderinfo/mergewith/#mergewith)(FolderInfo) | Объединяет папку из другого PST в эту папку. |
| [MergeWith](../../aspose.email.storage.pst/folderinfo/mergewith/#mergewith_1)(FolderInfo, bool) | Объединяет папку из другого PST в эту папку и генерирует `ItemMoved` для объединённых сообщений и папок. |
| [MergeWithAsync](../../aspose.email.storage.pst/folderinfo/mergewithasync/#mergewithasync_1)(FolderInfo, CancellationToken) | Асинхронно объединяет папку из другого PST в эту папку. |
| [MergeWithAsync](../../aspose.email.storage.pst/folderinfo/mergewithasync/#mergewithasync)(FolderInfo, bool, CancellationToken) | Асинхронно объединяет папку из другого PST в эту папку и генерирует `ItemMoved` для объединённых сообщений и папок. |
| [MoveContents](../../aspose.email.storage.pst/folderinfo/movecontents/)(FolderInfo) | Перемещает все сообщения этой папки в другую папку. |
| [MoveSubfolders](../../aspose.email.storage.pst/folderinfo/movesubfolders/)(FolderInfo) | Перемещает все подпапки этой папки в другую родительскую папку. |
| [RetrieveFullPath](../../aspose.email.storage.pst/folderinfo/retrievefullpath/)() | Получает путь к папке от корня PST. |
| [SetReadStatus](../../aspose.email.storage.pst/folderinfo/setreadstatus/)(IList&lt;string&gt;, bool) | Устанавливает или сбрасывает статус `Read` для указанных сообщений в файле PST. |
| [UpdateMessage](../../aspose.email.storage.pst/folderinfo/updatemessage/)(string, MapiMessageItemBase) | Обновляет сообщение с указанным идентификатором записи. |

## События

| Имя | Описание |
| --- | --- |
| event [ItemMoved](../../aspose.email.storage.pst/folderinfo/itemmoved/) | Происходит, когда элемент перемещается в другую папку. |
| event [MessageAdded](../../aspose.email.storage.pst/folderinfo/messageadded/) | Происходит, когда сообщение добавляется в папку. |

## Замечания

Получите папки из [`PersonalStorage`](../personalstorage/): `RootFolder`, `GetPredefinedFolder`, `GetFolderById` или методы `GetSubFolder` и `GetSubFolders` другой папки. Методы, изменяющие папку, бросают `NotImplementedException` для ANSI PST и `InvalidOperationException`, когда PST открыт только для чтения.

### См. также

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


