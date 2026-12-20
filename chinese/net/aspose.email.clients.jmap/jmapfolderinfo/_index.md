---
title: "类 JmapFolderInfo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Jmap.JmapFolderInfo 类。一个命名的电子邮件集合，JMAP 的邮件文件夹 / IMAP 邮箱的类比。顶层可寻址的 JMAP 数据类型"
type: docs
weight: 15610
url: /zh/net/aspose.email.clients.jmap/jmapfolderinfo/
---
## JmapFolderInfo class

一组已命名的电子邮件（JMAP 对应于邮件文件夹/IMAP 邮箱的类似物）。顶层、可寻址的 JMAP 数据类型。

```csharp
public class JmapFolderInfo
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [JmapFolderInfo](jmapfolderinfo/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Id](../../aspose.email.clients.jmap/jmapfolderinfo/id/) { get; } | 服务器分配的邮箱标识符。构建创建负载时省略。 |
| [IsSubscribed](../../aspose.email.clients.jmap/jmapfolderinfo/issubscribed/) { get; } | 指示客户端是否已订阅此邮箱。默认值为 false。 |
| [MyRights](../../aspose.email.clients.jmap/jmapfolderinfo/myrights/) { get; } | 已认证用户在此邮箱上的权限。服务器分配；构建创建负载时省略。 |
| [Name](../../aspose.email.clients.jmap/jmapfolderinfo/name/) { get; } | 邮箱的名称。必填。 |
| [ParentId](../../aspose.email.clients.jmap/jmapfolderinfo/parentid/) { get; } | 父邮箱的标识符，如果此邮箱没有父级则为 null。 |
| [Role](../../aspose.email.clients.jmap/jmapfolderinfo/role/) { get; } | 邮箱的角色（例如，inbox、sent、drafts、trash、junk、archive），如果没有则为 null。 |
| [SortOrder](../../aspose.email.clients.jmap/jmapfolderinfo/sortorder/) { get; } | 邮箱的排序顺序。默认值为 0。 |
| [TotalEmails](../../aspose.email.clients.jmap/jmapfolderinfo/totalemails/) { get; } | 邮箱中的电子邮件总数。由服务器分配；在构建创建负载时省略。 |
| [TotalThreads](../../aspose.email.clients.jmap/jmapfolderinfo/totalthreads/) { get; } | 邮箱中的线程总数。由服务器分配；在构建创建负载时省略。 |
| [UnreadEmails](../../aspose.email.clients.jmap/jmapfolderinfo/unreademails/) { get; } | 邮箱中未读电子邮件的数量。由服务器分配；在构建创建负载时省略。 |
| [UnreadThreads](../../aspose.email.clients.jmap/jmapfolderinfo/unreadthreads/) { get; } | 邮箱中未读线程的数量。由服务器分配；在构建创建负载时省略。 |

### 另请参见

* namespace [Aspose.Email.Clients.Jmap](../../aspose.email.clients.jmap/)
* assembly [Aspose.Email](../../)


