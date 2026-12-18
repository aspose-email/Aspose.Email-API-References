---
title: "Aspose::Email::Storage::Olm::OlmStorage 类"
linktitle: "OlmStorage"
articleTitle: "OlmStorage"
second_title: "Aspose.Email for C++"
description: "表示 Outlook for Mac (.OLM) 存储文件，并提供访问和操作文件中数据的功能，例如电子邮件、联系人、日历"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.olm/olmstorage/
---

## OlmStorage class

表示 Outlook for Mac (.OLM) 存储文件，并提供访问和操作文件中数据的功能，例如电子邮件、联系人、日历、任务和笔记。

OlmStorage 类允许用户读取和交互通常由 Microsoft Outlook for Mac 使用的 .OLM 文件内容。该类通过提供枚举和提取信息的方法，处理 .OLM 文件中存储的各种数据类型。

以下代码展示了如何访问和检索 Outlook for Mac 数据文件（.olm 文件）中的信息。

```csharp
using (var olm = OlmStorage.FromFile("storage.olm"))
{
 // 检索 OLM 存储中的项目总数。
    var totalItemsCount = olm.GetTotalItemsCount();
    Console.WriteLine($"Total items count: {totalItemsCount}");
 
 // 遍历 OLM 存储中的每个文件夹。
 foreach (var olmFolder in olm.GetFolders())
    {
 // 打印当前遍历的文件夹名称以及其包含的邮件数量。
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

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [OlmStorage (3 overloads)](./olmstorage/) | 初始化 OlmStorage 类的新实例。允许设置回调方法以处理 OLM 存储遍历期间发生的异常。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose (2 overloads)](./dispose/) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [EnumerateMessages](./enumeratemessages/) | 公开枚举器，支持对文件夹中消息的迭代。 |
| [ExtractMapiMessage (2 overloads)](./extractmapimessage/) | 从 OLM 存储获取邮件。 |
| [FromFile](./fromfile/) | 从文件加载 OLM 存储。 |
| [FromStream](./fromstream/) | 从流加载 OLM。 |
| [get_FolderHierarchy](./get_folderhierarchy/) | 获取文件夹层次结构。 |
| [GetCategories](./getcategories/) | 获取受支持的项目类别。 |
| [GetFolder](./getfolder/) | 按名称获取文件夹。 |
| [GetFolders](./getfolders/) | 获取文件夹集合。 |
| [GetTotalItemsCount](./gettotalitemscount/) | 获取项目总数。返回 OLM 中包含的邮件项目总数。 |
| [Load (2 overloads)](./load/) | 从流加载 OLM 存储。当使用带有 TraversalExceptionsCallback 参数的构造函数创建 OlmStorage 对象时使用此方法。 |
| [SetVentureLicense](./setventurelicense/) |  |

