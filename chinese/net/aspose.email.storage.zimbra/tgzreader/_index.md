---
title: "类 TgzReader"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Storage.Zimbra.TgzReader 类。Zimbra tgz 存储的邮箱项目读取器"
type: docs
weight: 19540
url: /zh/net/aspose.email.storage.zimbra/tgzreader/
---
## TgzReader class

Zimbra tgz 存储的邮箱项目读取器。

```csharp
public class TgzReader : IDisposable
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TgzReader](tgzreader/#constructor)(Stream) | 初始化 `TgzReader` 类的新实例。 |
| [TgzReader](tgzreader/#constructor_1)(string) | 初始化 `TgzReader` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CurrentDirectory](../../aspose.email.storage.zimbra/tgzreader/currentdirectory/) { get; } | 获取当前目录名称。 |
| [CurrentMessage](../../aspose.email.storage.zimbra/tgzreader/currentmessage/) { get; } | 获取当前消息。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [Dispose](../../aspose.email.storage.zimbra/tgzreader/dispose/)() | 执行与释放、释放或重置非托管资源相关的应用程序定义任务。 |
| [ExportTo](../../aspose.email.storage.zimbra/tgzreader/exportto/)(string) | 使用给定路径保存消息和目录结构。 |
| [ExportToAsync](../../aspose.email.storage.zimbra/tgzreader/exporttoasync/)(string, CancellationToken) | 使用给定路径保存消息和目录结构。 |
| [GetItemsCount](../../aspose.email.storage.zimbra/tgzreader/getitemscount/)(ItemType) | 返回按类型划分的项目数量。 |
| [GetItemsCountAsync](../../aspose.email.storage.zimbra/tgzreader/getitemscountasync/)(ItemType, CancellationToken) | 返回按类型划分的项目数量。 |
| [GetTotalItemsCount](../../aspose.email.storage.zimbra/tgzreader/gettotalitemscount/)() | 获取项目的总计数。 |
| [GetTotalItemsCountAsync](../../aspose.email.storage.zimbra/tgzreader/gettotalitemscountasync/)(CancellationToken) | 获取项目的总计数。 |
| [ReadNextMessage](../../aspose.email.storage.zimbra/tgzreader/readnextmessage/)() | 读取下一条消息。 |

### 另请参见

* namespace [Aspose.Email.Storage.Zimbra](../../aspose.email.storage.zimbra/)
* assembly [Aspose.Email](../../)


