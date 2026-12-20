---
title: "FolderInfo.EnumerateMessages"
second_title: "Aspose.Email 的 .NET API 参考"
description: "FolderInfo 方法。检索文件夹中的 MessageInfo 对象。"
type: docs
weight: 260
url: /zh/net/aspose.email.storage.pst/folderinfo/enumeratemessages/
---
## EnumerateMessages() {#enumeratemessages}

检索文件夹中的 [`MessageInfo`](../../messageinfo/) 对象。

```csharp
public IEnumerable<MessageInfo> EnumerateMessages()
```

### 返回值

文件夹中所有 [`MessageInfo`](../../messageinfo/) 对象的可枚举集合，不包括文件夹关联信息 (FAI) 项目。

## 备注

使用此方法遍历文件夹中的所有消息，而不应用任何过滤器或限制。文件夹关联信息 (FAI) 项目，如隐藏的元数据或配置项，不包含在返回的集合中。

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MailQuery) {#enumeratemessages_2}

检索与指定查询匹配的 [`MessageInfo`](../../messageinfo/) 对象集合。

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(MailQuery mailQuery)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mailQuery | MailQuery | 用于过滤消息的查询条件。 |

### 返回值

匹配查询的 [`MessageInfo`](../../messageinfo/) 对象的可枚举集合。

## 备注

使用此方法检索满足特定条件的消息，例如发送者、主题或日期范围，这些条件由 *mailQuery* 定义。

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(MessageKind) {#enumeratemessages_1}

检索指定类型的 [`MessageInfo`](../../messageinfo/) 对象集合。

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(MessageKind kind)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 类型 | MessageKind | 要检索的项目类型，例如普通消息或文件夹关联信息项目。 |

### 返回值

指定类型的可枚举 [`MessageInfo`](../../messageinfo/) 对象集合。

## 备注

使用此方法根据类型过滤项目，例如区分消息或 Folder Associated Information 项目。

### 另请参见

* class [MessageInfo](../../messageinfo/)
* enum [MessageKind](../../messagekind/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## EnumerateMessages(int, int) {#enumeratemessages_3}

检索从特定索引开始、且限制为指定计数的 [`MessageInfo`](../../messageinfo/) 对象集合。

```csharp
public IEnumerable<MessageInfo> EnumerateMessages(int startIndex, int count)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| startIndex | Int32 | 要检索的第一条消息的零基索引。 |
| 计数 | Int32 | 要检索的最大消息数。如果设置为 `-1`，则检索从指定的 *startIndex* 开始的所有消息。 |

### 返回值

从指定索引开始的可枚举 [`MessageInfo`](../../messageinfo/) 对象集合。

## 备注

使用此方法从文件夹获取消息子集，这对于分页检索或需要受控消息处理的场景很有用。当 *count* 设置为 `-1` 时，将返回从 *startIndex* 到文件夹末尾的所有消息。

## 示例

此示例以每页 100 条消息的方式读取大型文件夹。

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    var inbox = pst.GetPredefinedFolder(StandardIpmFolder.Inbox);
    const int pageSize = 100;

    for (int start = 0; start < inbox.ContentCount; start += pageSize)
    {
        foreach (var messageInfo in inbox.EnumerateMessages(start, pageSize))
        {
            Console.WriteLine(messageInfo.Subject);
        }
    }
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    Dim inbox As FolderInfo = pst.GetPredefinedFolder(StandardIpmFolder.Inbox)
    Const pageSize As Integer = 100

    For start As Integer = 0 To inbox.ContentCount - 1 Step pageSize
        For Each messageInfo As MessageInfo In inbox.EnumerateMessages(start, pageSize)
            Console.WriteLine(messageInfo.Subject)
        Next
    Next
End Using
```

### 另请参见

* class [MessageInfo](../../messageinfo/)
* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


