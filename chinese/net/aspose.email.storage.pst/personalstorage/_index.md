---
title: "类 PersonalStorage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Pst.PersonalStorage 类。提供访问和操作 Microsoft Outlook 使用的 PST Personal Storage Table 文件的功能"
type: docs
weight: 19380
url: /zh/net/aspose.email.storage.pst/personalstorage/
---
## PersonalStorage class

提供访问和操作 Microsoft Outlook 使用的 PST（个人存储表）文件的功能。

```csharp
public class PersonalStorage : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PersonalStorage](personalstorage/)(TraversalExceptionsCallback) | 初始化 `PersonalStorage` 类的新实例，该实例在读取损坏的 PST 时将发现的问题报告给回调而不是抛出异常。调用 `Load` 打开文件。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CanWrite](../../aspose.email.storage.pst/personalstorage/canwrite/) { get; } | 获取一个值，指示 PST 是否以写入方式打开。 |
| [Format](../../aspose.email.storage.pst/personalstorage/format/) { get; } | 获取文件格式。 |
| [IsUnicode](../../aspose.email.storage.pst/personalstorage/isunicode/) { get; } | 获取一个值，指示 PST 是否为 Unicode 格式。只有 Unicode PST 文件可以编辑；较旧的 ANSI 格式为只读。 |
| [RootFolder](../../aspose.email.storage.pst/personalstorage/rootfolder/) { get; } | 获取 PST 的根文件夹，该文件夹包含所有其他文件夹。 |
| [Store](../../aspose.email.storage.pst/personalstorage/store/) { get; } | 获取 PST 消息存储。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [Create](../../aspose.email.storage.pst/personalstorage/create/#create)(Stream, FileFormatVersion) | 在流中创建新的 PST。 |
| static [Create](../../aspose.email.storage.pst/personalstorage/create/#create_2)(string, FileFormatVersion) | 创建新的 PST 文件。 |
| static [Create](../../aspose.email.storage.pst/personalstorage/create/#create_1)(Stream, FileFormatVersion, bool) | 在流中创建新的 PST。 |
| static [FromFile](../../aspose.email.storage.pst/personalstorage/fromfile/#fromfile)(string) | 以读写方式打开 PST 或 OST 文件。 |
| static [FromFile](../../aspose.email.storage.pst/personalstorage/fromfile/#fromfile_2)(string, bool) | 打开 PST 或 OST 文件。 |
| static [FromFile](../../aspose.email.storage.pst/personalstorage/fromfile/#fromfile_1)(string, PersonalStorageLoadOptions) | 使用指定的选项打开 PST 或 OST 文件。 |
| static [FromStream](../../aspose.email.storage.pst/personalstorage/fromstream/#fromstream)(Stream) | 以读写方式从流中打开 PST 或 OST。 |
| static [FromStream](../../aspose.email.storage.pst/personalstorage/fromstream/#fromstream_2)(Stream, bool) | 从流中打开 PST 或 OST。 |
| static [FromStream](../../aspose.email.storage.pst/personalstorage/fromstream/#fromstream_1)(Stream, PersonalStorageLoadOptions) | 使用指定的选项从流中打开 PST 或 OST。 |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage)(MessageInfo, string) | 使用提供路径下的文件向指定消息添加附件。 |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage_2)(string, string) | 使用提供路径下的文件向由指定条目 ID 标识的消息添加附件。 |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage_1)(MessageInfo, string, Stream) | 使用提供的流作为附件内容向指定消息添加附件。 |
| [AddAttachmentToMessage](../../aspose.email.storage.pst/personalstorage/addattachmenttomessage/#addattachmenttomessage_3)(string, string, Stream) | 使用提供的流向由指定条目 ID 标识的邮件添加附件。 |
| [ChangeMessage](../../aspose.email.storage.pst/personalstorage/changemessage/)(string, MapiPropertyCollection) | 更改邮件的属性。 |
| [ConvertTo](../../aspose.email.storage.pst/personalstorage/convertto/)(FileFormat) | 将打开的文件转换为指定的格式。 |
| [CreatePredefinedFolder](../../aspose.email.storage.pst/personalstorage/createpredefinedfolder/#createpredefinedfolder)(string, StandardIpmFolder) | 使用指定的名称创建标准 Outlook 文件夹，例如收件箱或日历。 |
| [CreatePredefinedFolder](../../aspose.email.storage.pst/personalstorage/createpredefinedfolder/#createpredefinedfolder_1)(string, StandardIpmFolder, bool) | 使用指定的名称创建标准 Outlook 文件夹，例如收件箱或日历。 |
| [DeleteItem](../../aspose.email.storage.pst/personalstorage/deleteitem/)(string) | 通过其条目 ID 删除邮件或文件夹。 |
| [Dispose](../../aspose.email.storage.pst/personalstorage/dispose/)() | 关闭 PST 并释放其使用的资源。底层流也会被关闭，除非存储在打开或创建时使用了保持打开的选项。 |
| [EnumerateMessages](../../aspose.email.storage.pst/personalstorage/enumeratemessages/#enumeratemessages)(string) | 枚举具有指定条目 ID 的文件夹中的邮件。 |
| [EnumerateMessages](../../aspose.email.storage.pst/personalstorage/enumeratemessages/#enumeratemessages_1)(string, int, int) | 枚举具有指定条目 ID 的文件夹中一定范围的邮件。 |
| [ExtractAttachments](../../aspose.email.storage.pst/personalstorage/extractattachments/#extractattachments)(MessageInfo) | 在不加载整封邮件的情况下读取邮件的附件。 |
| [ExtractAttachments](../../aspose.email.storage.pst/personalstorage/extractattachments/#extractattachments_1)(string) | 在不加载整封邮件的情况下读取邮件的附件。 |
| [ExtractMessage](../../aspose.email.storage.pst/personalstorage/extractmessage/#extractmessage_1)(byte[]) | 加载具有指定条目 ID 的完整邮件。 |
| [ExtractMessage](../../aspose.email.storage.pst/personalstorage/extractmessage/#extractmessage)(MessageInfo) | 加载由 [`MessageInfo`](../messageinfo/) 描述的完整邮件。 |
| [ExtractMessage](../../aspose.email.storage.pst/personalstorage/extractmessage/#extractmessage_2)(string) | 加载具有指定条目 ID 的完整邮件。 |
| [ExtractProperty](../../aspose.email.storage.pst/personalstorage/extractproperty/)(byte[], long) | 在不加载整个项目的情况下读取项目的一个属性。 |
| [ExtractRecipients](../../aspose.email.storage.pst/personalstorage/extractrecipients/#extractrecipients)(MessageInfo) | 在不加载整封邮件的情况下读取邮件的收件人。 |
| [ExtractRecipients](../../aspose.email.storage.pst/personalstorage/extractrecipients/#extractrecipients_1)(string) | 在不加载整封邮件的情况下读取邮件的收件人。 |
| [FindAndEnumerateSoftDeletedItems](../../aspose.email.storage.pst/personalstorage/findandenumeratesoftdeleteditems/)() | 查找软删除的邮件并一次返回一封。 |
| [FindAndExtractSoftDeletedItems](../../aspose.email.storage.pst/personalstorage/findandextractsoftdeleteditems/)() | 查找并提取 PST 中所有软删除的邮件。 |
| [FindMessages](../../aspose.email.storage.pst/personalstorage/findmessages/)(string) | 查找文件夹中邮件的条目 ID。当 `FolderInfo.GetContents` 和 `FolderInfo.EnumerateMessages` 抛出异常时，可使用它读取损坏的 PST。 |
| [FindSubfolders](../../aspose.email.storage.pst/personalstorage/findsubfolders/)(string) | 查找文件夹的子文件夹的条目 ID。当 `FolderInfo.GetSubFolders` 和 `FolderInfo.EnumerateFolders` 抛出异常时，可使用它读取损坏的 PST。 |
| [GetCategories](../../aspose.email.storage.pst/personalstorage/getcategories/)() | 获取 PST 中使用的类别，每个类别包含名称和颜色。 |
| [GetFolderById](../../aspose.email.storage.pst/personalstorage/getfolderbyid/#getfolderbyid)(byte[]) | 获取具有指定条目 ID 的文件夹。 |
| [GetFolderById](../../aspose.email.storage.pst/personalstorage/getfolderbyid/#getfolderbyid_1)(string) | 获取具有指定条目 ID 的文件夹。 |
| [GetParentFolder](../../aspose.email.storage.pst/personalstorage/getparentfolder/#getparentfolder)(byte[]) | 获取包含邮件或文件夹的文件夹。 |
| [GetParentFolder](../../aspose.email.storage.pst/personalstorage/getparentfolder/#getparentfolder_1)(string) | 获取包含邮件或文件夹的文件夹。 |
| [GetPredefinedFolder](../../aspose.email.storage.pst/personalstorage/getpredefinedfolder/)(StandardIpmFolder) | 获取 PST 的标准 Outlook 文件夹，例如收件箱、已发送邮件或已删除邮件。 |
| [Load](../../aspose.email.storage.pst/personalstorage/load/#load)(Stream) | 从流中打开 PST 进行读取，适用于使用接受 `TraversalExceptionsCallback` 的构造函数创建的存储。 |
| [Load](../../aspose.email.storage.pst/personalstorage/load/#load_1)(string) | 打开 PST 文件进行读取，适用于使用接受 `TraversalExceptionsCallback` 的构造函数创建的存储。 |
| [MergeWith](../../aspose.email.storage.pst/personalstorage/mergewith/#mergewith)(Stream[]) | 将一个或多个其他 PST 流合并到此 PST 中。 |
| [MergeWith](../../aspose.email.storage.pst/personalstorage/mergewith/#mergewith_1)(string[]) | 将一个或多个其他 PST 文件合并到此 PST 中。 |
| [MergeWithAsync](../../aspose.email.storage.pst/personalstorage/mergewithasync/#mergewithasync)(Stream[], CancellationToken) | 异步合并一个或多个其他 PST 流到此 PST。 |
| [MergeWithAsync](../../aspose.email.storage.pst/personalstorage/mergewithasync/#mergewithasync_1)(string[], CancellationToken) | 异步合并一个或多个其他 PST 文件到此 PST。 |
| [MoveItem](../../aspose.email.storage.pst/personalstorage/moveitem/#moveitem)(FolderInfo, FolderInfo) | 将文件夹移动到同一 PST 中的另一个父文件夹。 |
| [MoveItem](../../aspose.email.storage.pst/personalstorage/moveitem/#moveitem_1)(MessageInfo, FolderInfo) | 将邮件移动到同一 PST 中的另一个文件夹。 |
| [SaveAs](../../aspose.email.storage.pst/personalstorage/saveas/#saveas)(Stream, FileFormat) | 将存储以指定格式保存到流中。 |
| [SaveAs](../../aspose.email.storage.pst/personalstorage/saveas/#saveas_1)(string, FileFormat) | 将存储以指定格式保存到另一个文件中。 |
| [SaveMessageToStream](../../aspose.email.storage.pst/personalstorage/savemessagetostream/)(string, Stream) | 将邮件以 Outlook MSG 格式保存到流中，而无需将其加载到 `MapiMessage`。 |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto_2)(IList&lt;MailQuery&gt;, string) | 根据搜索条件将 PST 拆分为多个文件。 |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto)(long, string) | 将 PST 拆分为约指定大小的文件。 |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto_3)(IList&lt;MailQuery&gt;, string, string) | 根据搜索条件将 PST 拆分为多个文件，文件名前缀命名。 |
| [SplitInto](../../aspose.email.storage.pst/personalstorage/splitinto/#splitinto_1)(long, string, string) | 将 PST 拆分为约指定大小的文件，文件名前缀命名。 |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync_3)(IList&lt;MailQuery&gt;, string, CancellationToken) | 异步根据搜索条件将 PST 拆分为多个文件。 |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync_1)(long, string, CancellationToken) | 异步将 PST 拆分为约指定大小的文件。 |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync_2)(IList&lt;MailQuery&gt;, string, string, CancellationToken) | 异步根据搜索条件将 PST 拆分为多个文件，文件名前缀命名。 |
| [SplitIntoAsync](../../aspose.email.storage.pst/personalstorage/splitintoasync/#splitintoasync)(long, string, string, CancellationToken) | 异步将 PST 拆分为约指定大小的文件，文件名前缀命名。 |
| [TryToGetFolderById](../../aspose.email.storage.pst/personalstorage/trytogetfolderbyid/)(string, out FolderInfo) | 尝试获取具有指定条目 ID 的文件夹。 |
| [TryToSaveMessage](../../aspose.email.storage.pst/personalstorage/trytosavemessage/)(string, Stream) | 将邮件以 Outlook MSG 格式保存到流中，尽可能保留可读取的损坏邮件内容，而不是失败。 |
| static [CreateAsync](../../aspose.email.storage.pst/personalstorage/createasync/#createasync_1)(Stream, FileFormatVersion, CancellationToken) | 异步在流中创建新的 PST。 |
| static [CreateAsync](../../aspose.email.storage.pst/personalstorage/createasync/#createasync_2)(string, FileFormatVersion, CancellationToken) | 异步创建新的 PST 文件。 |
| static [CreateAsync](../../aspose.email.storage.pst/personalstorage/createasync/#createasync)(Stream, FileFormatVersion, bool, CancellationToken) | 异步在流中创建新的 PST。 |
| static [FromFileAsync](../../aspose.email.storage.pst/personalstorage/fromfileasync/#fromfileasync_2)(string, CancellationToken) | 异步以读写方式打开 PST 或 OST 文件。 |
| static [FromFileAsync](../../aspose.email.storage.pst/personalstorage/fromfileasync/#fromfileasync_1)(string, bool, CancellationToken) | 异步打开 PST 或 OST 文件。 |
| static [FromFileAsync](../../aspose.email.storage.pst/personalstorage/fromfileasync/#fromfileasync)(string, PersonalStorageLoadOptions, CancellationToken) | 异步使用指定选项打开 PST 或 OST 文件。 |
| static [FromStreamAsync](../../aspose.email.storage.pst/personalstorage/fromstreamasync/#fromstreamasync_2)(Stream, CancellationToken) | 异步以读写方式从流中打开 PST 或 OST。 |
| static [FromStreamAsync](../../aspose.email.storage.pst/personalstorage/fromstreamasync/#fromstreamasync_1)(Stream, bool, CancellationToken) | 异步从流中打开 PST 或 OST。 |
| static [FromStreamAsync](../../aspose.email.storage.pst/personalstorage/fromstreamasync/#fromstreamasync)(Stream, PersonalStorageLoadOptions, CancellationToken) | 异步使用指定选项从流中打开 PST 或 OST。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [ItemMoved](../../aspose.email.storage.pst/personalstorage/itemmoved/) | 当将项目移动到另一个文件夹时发生。 |
| event [StorageProcessed](../../aspose.email.storage.pst/personalstorage/storageprocessed/) | 在拆分期间，在创建新 PST 文件后，以及在合并期间，在处理下一个源之后发生。 |
| event [StorageProcessing](../../aspose.email.storage.pst/personalstorage/storageprocessing/) | 在合并或拆分时，在处理下一个 PST 文件之前发生。 |

## 备注

PersonalStorage 类封装了用于创建、打开以及处理 PST 文件内容的方法，包括电子邮件、约会、联系人、任务和其他个人信息。

## 示例

此代码用于浏览和提取 PST 文件中的消息，打印每个文件夹和消息的元数据，提取并将实际消息保存为 .msg 文件。

[C#]

```csharp
// 通过创建 PersonalStorage 实例打开 PST 文件
using (var pst = PersonalStorage.FromFile("storage.pst"))
{
    // 检索 PST 文件中项目的总数
    var totalItemsCount = pst.Store.GetTotalItemsCount();
    
    // 将项目总数写入控制台
    Console.WriteLine($"Total items count: {totalItemsCount}");

    // 遍历 PST 根文件夹中的每个子文件夹
    foreach (var folderInfo in pst.RootFolder.GetSubFolders())
    {
        // 将文件夹的显示名称写入控制台
        Console.WriteLine($"Folder: {folderInfo.DisplayName}");
        // 将文件夹中项目的总数写入控制台
        Console.WriteLine($"Total items: {folderInfo.ContentCount}");
        // 将文件夹中未读项目的计数写入控制台
        Console.WriteLine($"Total unread items: {folderInfo.ContentUnreadCount}");

        // 枚举当前文件夹中的每条消息
        foreach (var messageInfo in folderInfo.EnumerateMessages())
        {
            // 将消息的主题写入控制台
            Console.WriteLine($"Subject: {messageInfo.Subject}");
            
            // 从 messageInfo 中提取完整的消息对象
            var msg = pst.ExtractMessage(messageInfo);
            
            // 将消息保存为 .msg 文件，使用其主题作为文件名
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

### 另请参见

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


