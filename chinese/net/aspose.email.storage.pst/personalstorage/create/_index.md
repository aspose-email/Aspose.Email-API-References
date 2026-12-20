---
title: "PersonalStorage.Create"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。创建一个新的 PST 文件"
type: docs
weight: 20
url: /zh/net/aspose.email.storage.pst/personalstorage/create/
---
## Create(string, FileFormatVersion) {#create_2}

创建新的 PST 文件。

```csharp
public static PersonalStorage Create(string fileName, FileFormatVersion version)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要创建的文件路径。文件必须不存在。 |
| 版本 | FileFormatVersion | PST 的版本。仅支持 `FileFormatVersion.Unicode`。 |

### 返回值

新的 PST，已打开以供写入。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | *version* 为 `FileFormatVersion.ANSI`。 |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| IOException | 名为 *fileName* 的文件已存在。 |

## 备注

只能创建 Unicode PST 文件。

## 示例

此示例创建一个 PST，添加标准收件箱文件夹并将一条消息放入其中。

[C#]

```csharp
// 创建一个新的 PST；文件必须尚不存在。
using (var pst = PersonalStorage.Create("archive.pst", FileFormatVersion.Unicode))
{
    // 创建标准收件箱文件夹
    var inbox = pst.CreatePredefinedFolder("Inbox", StandardIpmFolder.Inbox);

    // 添加一条从 .msg 文件加载的消息
    var message = MapiMessage.Load("message.msg");
    string entryId = inbox.AddMessage(message);

    Console.WriteLine($"Added message {entryId}");
}
```

[Visual Basic]

```csharp
' Create a new PST; the file must not exist yet
Using pst As PersonalStorage = PersonalStorage.Create("archive.pst", FileFormatVersion.Unicode)
    ' Create the standard Inbox folder
    Dim inbox As FolderInfo = pst.CreatePredefinedFolder("Inbox", StandardIpmFolder.Inbox)

    ' Add a message loaded from an .msg file
    Dim message As MapiMessage = MapiMessage.Load("message.msg")
    Dim entryId As String = inbox.AddMessage(message)

    Console.WriteLine($"Added message {entryId}")
End Using
```

### 另请参见

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Create(Stream, FileFormatVersion) {#create}

在流中创建新的 PST。

```csharp
public static PersonalStorage Create(Stream stream, FileFormatVersion version)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于写入 PST 的流。 |
| 版本 | FileFormatVersion | PST 的版本。仅支持 `FileFormatVersion.Unicode`。 |

### 返回值

新的 PST，已打开以供写入。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | *version* 为 `FileFormatVersion.ANSI`。 |
| ArgumentNullException | *stream* 为 `null`。 |

## 备注

只能创建 Unicode PST 文件。存储释放时流会被关闭。使用带有 leaveStreamOpen 参数的重载以保持其打开。

### 另请参见

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Create(Stream, FileFormatVersion, bool) {#create_1}

在流中创建新的 PST。

```csharp
public static PersonalStorage Create(Stream stream, FileFormatVersion version, bool leaveStreamOpen)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于写入 PST 的流。 |
| 版本 | FileFormatVersion | PST 的版本。仅支持 `FileFormatVersion.Unicode`。 |
| leaveStreamOpen | 布尔 | `true` 表示在存储释放时保持 *stream* 打开。 |

### 返回值

新的 PST，已打开以供写入。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | *version* 为 `FileFormatVersion.ANSI`。 |
| ArgumentNullException | *stream* 为 `null`。 |

## 备注

只能创建 Unicode PST 文件。

### 另请参见

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


