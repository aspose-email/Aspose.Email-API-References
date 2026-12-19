---
title: "Aspose.Email.Storage.Pst"
second_title: "Aspose.Email 的 .NET API 参考"
description: "创建、读取、搜索和修改 Outlook PST 和 OST 文件，包括它们的文件夹、邮件和附件，并对它们进行拆分、合并或转换。"
type: docs
weight: 400
url: /zh/net/aspose.email.storage.pst/
---
创建、读取、搜索和修改 Outlook PST 和 OST 文件，包括它们的文件夹、邮件和附件，并进行拆分、合并或转换。

## 类

| 类 | 描述 |
| --- | --- |
| [FolderCreationOptions](./foldercreationoptions/) | 使用 `FolderInfo.AddSubFolder` 创建子文件夹的选项：名称是否为路径、名称比较方式以及新文件夹的容器类。 |
| [FolderInfo](./folderinfo/) | 表示 PST 或 OST 文件的文件夹，并提供对其邮件和子文件夹的访问。 |
| [FolderInfoCollection](./folderinfocollection/) | [`FolderInfo`](../aspose.email.storage.pst/folderinfo/) 对象的列表。 |
| [ItemMovedEventArgs](./itemmovedeventargs/) | 为 [`ItemMoved`](../aspose.email.storage.pst/folderinfo/itemmoved/) 事件提供数据。 |
| [ItemMovedEventHandler](./itemmovedeventhandler/) | 表示处理 [`ItemMoved`](../aspose.email.storage.pst/folderinfo/itemmoved/) 事件的方法。 |
| [MessageAddedEventArgs](./messageaddedeventargs/) | 为 [`MessageAdded`](../aspose.email.storage.pst/folderinfo/messageadded/) 事件提供数据。 |
| [MessageAddedEventHandler](./messageaddedeventhandler/) | 表示处理 [`MessageAdded`](../aspose.email.storage.pst/folderinfo/messageadded/) 事件的方法。 |
| [MessageInfo](./messageinfo/) | 关于 PST 中邮件的摘要信息，例如主题、收件人和邮件类，可在不加载整封邮件的情况下获取。 |
| [MessageInfoCollection](./messageinfocollection/) | [`MessageInfo`](../aspose.email.storage.pst/messageinfo/) 对象的列表。 |
| [MessageStore](./messagestore/) | PST 的邮件存储：其顶层对象，保存文件的显示名称、密码和其他设置。 |
| [PersonalStorage](./personalstorage/) | 提供访问和操作 Microsoft Outlook 使用的 PST（个人存储表）文件的功能。 |
| [PersonalStorageLoadOptions](./personalstorageloadoptions/) | 打开 PST 或 OST 文件或流的选项。 |
| [PersonalStorageQueryBuilder](./personalstoragequerybuilder/) | 为 PST 的邮件和文件夹构建搜索查询。 |
| [PstItemCategory](./pstitemcategory/) | PST 中使用的类别，包含其名称和颜色。 |
| [RestoredItemEntry](./restoreditementry/) | 在 PST 中找到的软删除邮件，以及其所在的文件夹。 |
| [SaveResult](./saveresult/) | 使用 [`TryToSaveMessage`](../aspose.email.storage.pst/personalstorage/trytosavemessage/) 保存邮件的结果。 |
| [StorageProcessedEventArgs](./storageprocessedeventargs/) | 为 [`StorageProcessed`](../aspose.email.storage.pst/personalstorage/storageprocessed/) 事件提供数据。 |
| [StorageProcessedEventHandler](./storageprocessedeventhandler/) | 表示处理 [`StorageProcessed`](../aspose.email.storage.pst/personalstorage/storageprocessed/) 事件的方法。 |
| [StorageProcessingEventArgs](./storageprocessingeventargs/) | 为 [`StorageProcessing`](../aspose.email.storage.pst/personalstorage/storageprocessing/) 事件提供数据。 |
| [StorageProcessingEventHandler](./storageprocessingeventhandler/) | 表示处理 [`StorageProcessing`](../aspose.email.storage.pst/personalstorage/storageprocessing/) 事件的方法。 |
## 枚举

| 枚举 | 描述 |
| --- | --- |
| [BackupOptions](./backupoptions/) | 将邮件文件夹备份到 PST 文件的选项。 |
| [FileFormat](./fileformat/) | 定义 Outlook 数据文件的格式。 |
| [FileFormatVersion](./fileformatversion/) | 定义 PST 文件的版本：Unicode（用于 Outlook 2003 及更高版本）或 ANSI（用于早期版本）。 |
| [FolderKind](./folderkind/) | 定义 PST 文件夹的类型。可以组合这些值。 |
| [MapiImportance](./mapiimportance/) | 定义消息的重要性。 |
| [MapiSensitivity](./mapisensitivity/) | 定义消息的敏感性。 |
| [MessageKind](./messagekind/) | 定义 PST 消息的类型。可以组合这些值。 |
| [OutlookCategoryColor](./outlookcategorycolor/) | 表示 Outlook 中使用的类别颜色。 |
| [RestoreOptions](./restoreoptions/) | 从 PST 文件恢复邮件文件夹的选项。 |
| [SaveStatus](./savestatus/) | 定义受损消息可以保存的完整程度。 |
| [StandardIpmFolder](./standardipmfolder/) | 定义邮箱的标准 Outlook 文件夹，也称为人际消息（IPM）文件夹。 |


