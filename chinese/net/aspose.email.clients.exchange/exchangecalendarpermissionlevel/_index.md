---
title: "枚举 ExchangeCalendarPermissionLevel"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Exchange.ExchangeCalendarPermissionLevel 枚举。指定用户在日历文件夹上的权限级别"
type: docs
weight: 1820
url: /zh/net/aspose.email.clients.exchange/exchangecalendarpermissionlevel/
---
## ExchangeCalendarPermissionLevel enumeration

指定用户在日历文件夹上的权限级别。

```csharp
public enum ExchangeCalendarPermissionLevel
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 用户对该文件夹没有任何权限。 |
| Owner | `983` | 用户可以在文件夹中创建、读取、编辑和删除所有项目，并创建子文件夹。用户同时是文件夹所有者和文件夹联系人。 |
| PublishingEditor | `215` | 用户可以在文件夹中创建、读取、编辑和删除所有项目，并创建子文件夹。 |
| Editor | `87` | 用户可以在文件夹中创建、读取、编辑和删除所有项目。 |
| PublishingAuthor | `175` | 用户可以在文件夹中创建和读取所有项目，仅编辑和删除用户自己创建的项目，并创建子文件夹。 |
| Author | `47` | 用户可以在文件夹中创建和读取所有项目，仅编辑和删除用户自己创建的项目。 |
| NoneditingAuthor | `15` | 用户可以在文件夹中创建和读取所有项目，仅删除用户自己创建的项目。 |
| Reviewer | `3` | 用户可以读取文件夹中的所有项目。 |
| Contributor | `5` | 用户可以在文件夹中创建项目。文件夹的内容不会显示。 |
| FreeBusyTimeOnly | `1024` | 用户只能查看日历中的空闲/忙碌时间。 |
| FreeBusyTimeAndSubjectAndLocation | `2048` | 用户可以查看日历中的空闲/忙碌时间以及约会的主题和地点。 |
| Custom | `1073741824` | 用户在文件夹上拥有自定义访问权限。 |

### 另请参见

* namespace [Aspose.Email.Clients.Exchange](../../aspose.email.clients.exchange/)
* assembly [Aspose.Email](../../)


