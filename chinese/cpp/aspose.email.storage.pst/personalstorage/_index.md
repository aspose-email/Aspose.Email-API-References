---
title: "Aspose::Email::Storage::Pst::PersonalStorage 类"
linktitle: "PersonalStorage"
articleTitle: "PersonalStorage"
second_title: "Aspose.Email for C++"
description: "提供访问和操作 Microsoft Outlook 使用的 PST（个人存储表）文件的功能。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.pst/personalstorage/
---

## PersonalStorage class

提供访问和操作 Microsoft Outlook 使用的 PST（个人存储表）文件的功能。

PersonalStorage 类封装了用于创建、打开和处理 PST 文件内容的方法，包括电子邮件、约会、联系人、任务以及其他个人信息。

此代码用于浏览和提取 PST 文件中的消息，打印每个文件夹和消息的元数据，并将实际消息提取并保存为 .msg 文件。

```csharp
// 通过创建 PersonalStorage 实例打开 PST 文件
using (var pst = PersonalStorage.FromFile("storage.pst"))
{
 // 检索 PST 文件中的项目总数
    var totalItemsCount = pst.Store.GetTotalItemsCount();
 
 // 将项目总数写入控制台
    Console.WriteLine($"Total items count: {totalItemsCount}");
 
 // 遍历 PST 根文件夹中的每个子文件夹
 foreach (var folderInfo in pst.RootFolder.GetSubFolders())
    {
 // 将文件夹的显示名称写入控制台
        Console.WriteLine($"Folder: {folderInfo.DisplayName}");
 // 将文件夹中的项目总数写入控制台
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

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [PersonalStorage](./personalstorage/) | 初始化 PersonalStorage 类的新实例。允许设置回调方法来处理 PST 遍历期间发生的异常。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddAttachmentToMessage (4 overloads)](./addattachmenttomessage/) | 使用提供路径下的文件向指定消息添加附件。 |
| [Cancel](./cancel/) | 此方法用于中断拆分操作。 |
| [ChangeMessage](./changemessage/) | 更改消息属性。 |
| [CloneFolderStructure](./clonefolderstructure/) | 克隆文件夹结构。 |
| [ConvertTo](./convertto/) | 将当前对象转换为指定格式。 |
| [Create (3 overloads)](./create/) | 在流中创建 PST。 |
| [CreateFolderMapping](./createfoldermapping/) | 克隆文件夹结构。 |
| [CreatePredefinedFolder (2 overloads)](./createpredefinedfolder/) | 创建标准的个人间消息 (IPM) 文件夹。 |
| [DeleteItem](./deleteitem/) | 通过 entryId 删除项目（文件夹或消息） |
| [Dispose (2 overloads)](./dispose/) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [EnumerateMessages (2 overloads)](./enumeratemessages/) | 公开枚举器，支持对文件夹中消息的迭代。 |
| [ExtractAttachments (2 overloads)](./extractattachments/) | 提取附件。 |
| [ExtractMessage (3 overloads)](./extractmessage/) | 从 PST 获取消息。 |
| [ExtractProperty](./extractproperty/) | 获取项目的指定属性，而无需完整提取项目。 |
| [ExtractRecipients (2 overloads)](./extractrecipients/) | 提取收件人。 |
| [FindAndExtractSoftDeletedItems](./findandextractsoftdeleteditems/) | 查找并提取 PST 中软删除的消息。 |
| [FindMessages](./findmessages/) | 查找当前文件夹中消息的标识符。当读取损坏的 pst 时，GetContents 和 EnumerateMessages 方法可能抛出异常，这可能会有用。 |
| [FindSubfolders](./findsubfolders/) | 查找当前文件夹中子文件夹的标识符。当读取损坏的 pst 时，GetSubfolders 和 EnumerateFolders 方法可能抛出异常，这可能会有用。 |
| [FromFile (3 overloads)](./fromfile/) | 从文件加载 PST。 |
| [FromStream (3 overloads)](./fromstream/) | 从流加载 PST。 |
| [get_CanWrite](./get_canwrite/) | 获取一个值，指示当前 pst 是否支持写入。 |
| [get_Format](./get_format/) | 获取文件格式。 |
| [get_IsUnicode](./get_isunicode/) | 获取一个值，指示 PST 文件格式是否为 Unicode。PST 文件格式有两个版本：Unicode 和 ANSI。 |
| [get_RootFolder](./get_rootfolder/) | 获取 PST 的根文件夹。 |
| [get_Store](./get_store/) | 获取 PST 消息存储。 |
| [GetCategories](./getcategories/) | 检索 PST 项目类别的列表，每个类别包含名称和关联的颜色。 |
| [GetFolderById (2 overloads)](./getfolderbyid/) | 从 PST 获取个人文件夹。 |
| [GetParentFolder (2 overloads)](./getparentfolder/) | 获取消息的父文件夹。 |
| [GetPredefinedFolder](./getpredefinedfolder/) | 从 PST 获取标准的个人间消息 (IPM) 文件夹。Outlook 可以创建多个默认文件夹，例如发件箱、已删除邮件、已发送邮件等。 |
| [GetVentureLicenseState](./getventurelicensestate/) |  |
| [Load (2 overloads)](./load/) | 从流加载 PST。此方法在使用构造函数创建 PersonalStorage 对象时使用。 |
| [MergeWith (2 overloads)](./mergewith/) | 将 pst 存储与一个或多个其他 pst 流合并。因此，合并后的流是来源。 |
| [MoveItem (2 overloads)](./moveitem/) | 将指定文件夹移动到当前 pst 中的新父文件夹。 |
| [OnStorageProcessed](./onstorageprocessed/) | 触发 E:ChunkCreated 事件。 |
| [SaveAs (2 overloads)](./saveas/) | 将当前对象以指定的文件格式保存到流中。 |
| [SaveMessageToStream](./savemessagetostream/) | 将具有指定 entryID 的消息保存到流中。 |
| [SplitInto (4 overloads)](./splitinto/) | 将 pst 存储拆分为更小的部分。 |
| [TryToGetFolderById](./trytogetfolderbyid/) | 获取与指定 entry ID 关联的文件夹。 |
| [TryToSaveMessage](./trytosavemessage/) | 将具有指定 entryID 的消息保存到流中。 |
| [ItemMoved](./itemmoved/) | 当项目被移动到另一个文件夹时触发。 |
| [pstDoer](./pstdoer/) | pst 阅读器。 |
| [StorageProcessed](./storageprocessed/) | 在拆分和合并操作中，当创建新的 pst 块或处理下一个文件并准备合并时触发。 |
| [StorageProcessing](./storageprocessing/) | 在存储处理之前触发。该事件在合并或拆分操作中处理下一个存储之前触发。 |

