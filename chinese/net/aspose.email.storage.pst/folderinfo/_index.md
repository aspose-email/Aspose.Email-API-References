---
title: "类 FolderInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Pst.FolderInfo 类。表示 PST 或 OST 文件的文件夹，并提供对其消息和子文件夹的访问。"
type: docs
weight: 19240
url: /zh/net/aspose.email.storage.pst/folderinfo/
---
## FolderInfo class

表示 PST 或 OST 文件的文件夹，并提供对其邮件和子文件夹的访问。

```csharp
public sealed class FolderInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [FolderInfo](folderinfo/)() | 初始化 `FolderInfo` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [ContainerClass](../../aspose.email.storage.pst/folderinfo/containerclass/) { get; } | 获取文件夹的容器类，它定义了文件夹中包含的项目类型，例如邮件的 `IPF.Note`。 |
| [ContentCount](../../aspose.email.storage.pst/folderinfo/contentcount/) { get; } | 获取文件夹中项目的总数。 |
| [ContentUnreadCount](../../aspose.email.storage.pst/folderinfo/contentunreadcount/) { get; } | 获取文件夹中未读项目的数量。 |
| [DisplayName](../../aspose.email.storage.pst/folderinfo/displayname/) { get; } | 获取文件夹的显示名称。 |
| [EntryId](../../aspose.email.storage.pst/folderinfo/entryid/) { get; } | 获取文件夹的条目 ID，用于在 PST 中标识它。 |
| [EntryIdString](../../aspose.email.storage.pst/folderinfo/entryidstring/) { get; } | 以字符串形式获取文件夹的条目 ID。 |
| [HasSubFolders](../../aspose.email.storage.pst/folderinfo/hassubfolders/) { get; } | 获取一个值，指示 Folder 对象是否具有任何子文件夹。 |
| [LastModificationTime](../../aspose.email.storage.pst/folderinfo/lastmodificationtime/) { get; } | 获取最后修改时间。 |
| [Properties](../../aspose.email.storage.pst/folderinfo/properties/) { get; } | 获取文件夹的 MAPI 属性。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [AddFile](../../aspose.email.storage.pst/folderinfo/addfile/)(string, string) | 将文件添加到文件夹中，作为具有指定消息类的新项目。 |
| [AddMapiMessageItem](../../aspose.email.storage.pst/folderinfo/addmapimessageitem/)(IMapiMessageItem) | 向文件夹添加消息、联系人、约会、会议、任务、笔记或日志项目。 |
| [AddMessage](../../aspose.email.storage.pst/folderinfo/addmessage/)(MapiMessage) | 向文件夹添加消息。 |
| [AddMessages](../../aspose.email.storage.pst/folderinfo/addmessages/)(IEnumerable&lt;MapiMessage&gt;) | 批量向文件夹添加消息，这比逐个添加更快。 |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder)(string) | 使用指定名称添加子文件夹。 |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder_2)(string, bool) | 添加子文件夹。使用 *createHierarchy* 时，名称可以是路径，缺失的文件夹将被创建。 |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder_1)(string, FolderCreationOptions) | 使用提供的创建选项，将具有指定名称的子文件夹添加到当前文件夹。 |
| [AddSubFolder](../../aspose.email.storage.pst/folderinfo/addsubfolder/#addsubfolder_3)(string, string) | 添加具有指定名称和容器类的子文件夹。 |
| [ChangeContainerClass](../../aspose.email.storage.pst/folderinfo/changecontainerclass/)(string) | 更改文件夹的容器类。 |
| [ChangeDisplayName](../../aspose.email.storage.pst/folderinfo/changedisplayname/)(string) | 重命名文件夹。 |
| [ChangeMessages](../../aspose.email.storage.pst/folderinfo/changemessages/#changemessages)(MapiPropertyCollection) | 在文件夹的所有邮件上设置指定的属性。 |
| [ChangeMessages](../../aspose.email.storage.pst/folderinfo/changemessages/#changemessages_1)(IEnumerable&lt;string&gt;, MapiPropertyCollection) | 在文件夹的给定邮件上设置指定的属性。 |
| [DeleteChildItem](../../aspose.email.storage.pst/folderinfo/deletechilditem/)(byte[]) | 根据其条目 ID 删除此文件夹的邮件或子文件夹。 |
| [DeleteChildItems](../../aspose.email.storage.pst/folderinfo/deletechilditems/)(IEnumerable&lt;string&gt;) | 删除文件夹中指定的邮件。 |
| [EnumerateFolders](../../aspose.email.storage.pst/folderinfo/enumeratefolders/#enumeratefolders)() | 枚举文件夹的子文件夹。 |
| [EnumerateFolders](../../aspose.email.storage.pst/folderinfo/enumeratefolders/#enumeratefolders_1)(FolderKind) | 枚举指定类型的子文件夹。 |
| [EnumerateMapiMessages](../../aspose.email.storage.pst/folderinfo/enumeratemapimessages/)() | 枚举文件夹的邮件，作为完整加载的 [`MapiMessage`](../../aspose.email.mapi/mapimessage/) 对象。 |
| [EnumerateMessageObjects](../../aspose.email.storage.pst/folderinfo/enumeratemessageobjects/)() | 枚举文件夹的邮件，作为 [`MessageObject`](../../aspose.email.mapi.msg/messageobject/) 对象。 |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages)() | 从文件夹检索 [`MessageInfo`](../messageinfo/) 对象。 |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages_2)(MailQuery) | 检索匹配指定查询的 [`MessageInfo`](../messageinfo/) 对象集合。 |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages_1)(MessageKind) | 检索指定类型的 [`MessageInfo`](../messageinfo/) 对象集合。 |
| [EnumerateMessages](../../aspose.email.storage.pst/folderinfo/enumeratemessages/#enumeratemessages_3)(int, int) | 检索从特定索引开始、且限制为指定数量的 [`MessageInfo`](../messageinfo/) 对象集合。 |
| [EnumerateMessagesEntryId](../../aspose.email.storage.pst/folderinfo/enumeratemessagesentryid/)() | 枚举文件夹中邮件的条目 ID。 |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents)() | 获取文件夹中所有邮件的信息。 |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_4)(bool) | 获取文件夹中邮件的信息，可选地读取损坏的邮件列表。 |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_2)(MailQuery) | 获取匹配查询的邮件的信息。 |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_1)(MessageKind) | 获取指定类型邮件的信息。 |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_5)(int, int) | 获取文件夹中一段范围内邮件的信息。 |
| [GetContents](../../aspose.email.storage.pst/folderinfo/getcontents/#getcontents_3)(MailQuery, int, int) | 获取匹配查询的邮件的一段范围的信息。 |
| [GetPredefinedType](../../aspose.email.storage.pst/folderinfo/getpredefinedtype/)(bool) | 获取此文件夹对应的标准 Outlook 文件夹，例如收件箱或已发送邮件。 |
| [GetSubFolder](../../aspose.email.storage.pst/folderinfo/getsubfolder/#getsubfolder)(string) | 获取具有指定名称的子文件夹。 |
| [GetSubFolder](../../aspose.email.storage.pst/folderinfo/getsubfolder/#getsubfolder_1)(string, bool) | 获取具有指定名称的子文件夹，可选择忽略大小写。 |
| [GetSubFolder](../../aspose.email.storage.pst/folderinfo/getsubfolder/#getsubfolder_2)(string, bool, bool) | 从当前文件夹检索具有指定名称的子文件夹。 |
| [GetSubFolders](../../aspose.email.storage.pst/folderinfo/getsubfolders/#getsubfolders)() | 获取文件夹的子文件夹。 |
| [GetSubFolders](../../aspose.email.storage.pst/folderinfo/getsubfolders/#getsubfolders_1)(FolderKind) | 获取指定类型的子文件夹。 |
| [GetSubFolders](../../aspose.email.storage.pst/folderinfo/getsubfolders/#getsubfolders_2)(MailQuery) | 获取匹配查询的子文件夹。 |
| [MergeWith](../../aspose.email.storage.pst/folderinfo/mergewith/#mergewith)(FolderInfo) | 将另一个 PST 中的文件夹合并到此文件夹。 |
| [MergeWith](../../aspose.email.storage.pst/folderinfo/mergewith/#mergewith_1)(FolderInfo, bool) | 将另一个 PST 中的文件夹合并到此文件夹，并为合并的消息和文件夹触发 `ItemMoved`。 |
| [MergeWithAsync](../../aspose.email.storage.pst/folderinfo/mergewithasync/#mergewithasync_1)(FolderInfo, CancellationToken) | 异步将另一个 PST 中的文件夹合并到此文件夹。 |
| [MergeWithAsync](../../aspose.email.storage.pst/folderinfo/mergewithasync/#mergewithasync)(FolderInfo, bool, CancellationToken) | 异步将另一个 PST 中的文件夹合并到此文件夹，并为合并的消息和文件夹触发 `ItemMoved`。 |
| [MoveContents](../../aspose.email.storage.pst/folderinfo/movecontents/)(FolderInfo) | 将此文件夹的所有消息移动到另一个文件夹。 |
| [MoveSubfolders](../../aspose.email.storage.pst/folderinfo/movesubfolders/)(FolderInfo) | 将此文件夹的所有子文件夹移动到另一个父文件夹。 |
| [RetrieveFullPath](../../aspose.email.storage.pst/folderinfo/retrievefullpath/)() | 获取文件夹相对于 PST 根的路径。 |
| [SetReadStatus](../../aspose.email.storage.pst/folderinfo/setreadstatus/)(IList&lt;string&gt;, bool) | 设置或清除 PST 文件中指定消息的 `Read` 状态。 |
| [UpdateMessage](../../aspose.email.storage.pst/folderinfo/updatemessage/)(string, MapiMessageItemBase) | 使用指定的条目 ID 更新消息。 |

## 事件

| 名称 | 描述 |
| --- | --- |
| event [ItemMoved](../../aspose.email.storage.pst/folderinfo/itemmoved/) | 当将项目移动到另一个文件夹时发生。 |
| event [MessageAdded](../../aspose.email.storage.pst/folderinfo/messageadded/) | 当消息被添加到文件夹时触发。 |

## 备注

从 [`PersonalStorage`](../personalstorage/) 获取文件夹：`RootFolder`、`GetPredefinedFolder`、`GetFolderById`，或另一个文件夹的 `GetSubFolder` 和 `GetSubFolders` 方法。更改文件夹的方法在 ANSI PST 上会抛出 `NotImplementedException`，在 PST 只读打开时会抛出 `InvalidOperationException`。

### 另请参见

* namespace [Aspose.Email.Storage.Pst](../../aspose.email.storage.pst/)
* assembly [Aspose.Email](../../)


