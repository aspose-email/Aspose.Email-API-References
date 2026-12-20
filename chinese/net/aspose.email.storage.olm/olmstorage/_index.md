---
title: "类 OlmStorage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Olm.OlmStorage 类。表示 Outlook for Mac 的 .OLM 存储文件，并提供访问和操作文件中数据的功能，例如电子邮件、联系人、日历、任务和笔记"
type: docs
weight: 19190
url: /zh/net/aspose.email.storage.olm/olmstorage/
---
## OlmStorage class

表示 Outlook for Mac（.OLM）存储文件，并提供访问和操作文件中数据的功能，例如电子邮件、联系人、日历、任务和笔记。

```csharp
public class OlmStorage : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [OlmStorage](olmstorage/#constructor_1)(Stream) | 初始化 `OlmStorage` 类的新实例。 |
| [OlmStorage](olmstorage/#constructor_2)(string) | 初始化 `OlmStorage` 类的新实例。 |
| [OlmStorage](olmstorage/#constructor)(TraversalExceptionsCallback) | 初始化 `OlmStorage` 类的新实例。允许设置回调方法以处理 OLM 存储遍历期间发生的异常。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [FolderHierarchy](../../aspose.email.storage.olm/olmstorage/folderhierarchy/) { get; } | 获取文件夹层次结构。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| static [FromFile](../../aspose.email.storage.olm/olmstorage/fromfile/)(string) | 从文件加载 OLM 存储。 |
| static [FromStream](../../aspose.email.storage.olm/olmstorage/fromstream/)(Stream) | 从流加载 OLM。 |
| [Dispose](../../aspose.email.storage.olm/olmstorage/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [EnumerateMessages](../../aspose.email.storage.olm/olmstorage/enumeratemessages/)(OlmFolder) | 公开枚举器，支持对文件夹中消息的迭代。 |
| [ExtractMapiMessage](../../aspose.email.storage.olm/olmstorage/extractmapimessage/#extractmapimessage)(OlmMessageInfo) | 从 OLM 存储获取消息。 |
| [ExtractMapiMessage](../../aspose.email.storage.olm/olmstorage/extractmapimessage/#extractmapimessage_1)(string) | 从 OLM 获取消息。 |
| [GetCategories](../../aspose.email.storage.olm/olmstorage/getcategories/)() | 获取受支持的项目类别。 |
| [GetFolder](../../aspose.email.storage.olm/olmstorage/getfolder/)(string, bool) | 按名称获取文件夹。 |
| [GetFolders](../../aspose.email.storage.olm/olmstorage/getfolders/)() | 获取文件夹集合。 |
| [GetTotalItemsCount](../../aspose.email.storage.olm/olmstorage/gettotalitemscount/)() | 获取项目总数。返回 OLM 中包含的消息项目的总数。 |
| [Load](../../aspose.email.storage.olm/olmstorage/load/#load)(Stream) | 从流加载 OLM 存储。当使用带有 TraversalExceptionsCallback 参数的构造函数创建 OlmStorage 对象时使用此方法。 |
| [Load](../../aspose.email.storage.olm/olmstorage/load/#load_1)(string) | 从文件加载 OLM 存储。当使用带有 TraversalExceptionsCallback 参数的构造函数创建 OlmStorage 对象时使用此方法。 |

## 备注

The OlmStorage 类允许用户读取并交互 .OLM 文件的内容，这些文件通常由 Microsoft Outlook for Mac 使用。该类通过提供枚举和提取信息的方法，处理存储在 .OLM 文件中的各种数据类型。

## 示例

以下代码展示了如何访问并检索 Outlook for Mac 数据文件（.olm 文件）中的信息。

[C#]

```csharp
using (var olm = OlmStorage.FromFile("storage.olm"))
{
    // 检索 OLM 存储中的项目总数。
    var totalItemsCount = olm.GetTotalItemsCount();
    Console.WriteLine($"Total items count: {totalItemsCount}");
    
    // 遍历 OLM 存储中的每个文件夹。
    foreach (var olmFolder in olm.GetFolders())
    {
        // 打印当前遍历的文件夹名称以及它包含的邮件数量。
        Console.WriteLine($"Folder: {olmFolder.Name}");
        Console.WriteLine($"Total items: {olmFolder.MessageCount}");

        // 遍历当前文件夹中的每条邮件。
        foreach (var messageInfo in olmFolder.EnumerateMessages())
        {
            // 将当前邮件的主题打印到控制台。
            Console.WriteLine($"Subject: {messageInfo.Subject}");
            
            // 从 OLM 存储中提取完整的邮件对象。
            var msg = olm.ExtractMapiMessage(messageInfo);
            
            // 将提取的邮件保存为 .msg 文件。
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

### 另请参见

* namespace [Aspose.Email.Storage.Olm](../../aspose.email.storage.olm/)
* assembly [Aspose.Email](../../)


