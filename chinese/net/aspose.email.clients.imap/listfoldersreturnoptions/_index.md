---
title: "枚举 ListFoldersReturnOptions"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Clients.Imap.ListFoldersReturnOptions 枚举。ListFolders 操作的返回选项。请注意，仅在服务器支持 RFC 5258 IMAP LIST 命令扩展时才支持这些选项。更多详情请参见 https//tools.ietf.org/html/rfc5258"
type: docs
weight: 15330
url: /zh/net/aspose.email.clients.imap/listfoldersreturnoptions/
---
## ListFoldersReturnOptions enumeration

ListFolders 操作的返回选项 请注意，此选项仅在服务器支持 RFC 5258 \"IMAP LIST Command Extensions\" 时可用。更多详情请参见 https://tools.ietf.org/html/rfc5258

```csharp
[Flags]
public enum ListFoldersReturnOptions
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| None | `0` | 未定义 |
| Subscribed | `1` | SUBSCRIBED - 使 LIST 命令返回所有匹配邮箱名称的订阅状态。当指定 SUBSCRIBED 返回选项时，必须支持并准确计算 "\Subscribed" 属性。此外，所有邮箱标志也必须准确计算（这与 LSUB 命令的行为不同）。 |
| Children | `2` | CHILDREN - 请求邮箱子项信息。所有服务器必须支持此选项。 |

### 另请参见

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


