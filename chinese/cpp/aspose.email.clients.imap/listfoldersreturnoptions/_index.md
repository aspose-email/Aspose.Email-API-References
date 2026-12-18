---
title: "ListFoldersReturnOptions 枚举"
linktitle: "ListFoldersReturnOptions"
articleTitle: "ListFoldersReturnOptions"
second_title: "Aspose.Email for C++"
description: "返回 ListFolders 操作的选项。请注意，仅在服务器支持 RFC 5258 “IMAP LIST Command Extensions” 时才支持这些选项。查看更多 det"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/listfoldersreturnoptions/
---

## ListFoldersReturnOptions enumeration (3 values)

返回 ListFolders 操作的选项。请注意，仅在服务器支持 RFC 5258 “IMAP LIST Command Extensions” 时才支持这些选项。更多细节请参见 https://tools.ietf.org/html/rfc5258

| 值 | 描述 |
| --- | --- |
| 无 | 未定义 |
| 已订阅 | SUBSCRIBED - 使 LIST 命令返回所有匹配邮箱名称的订阅状态。当指定 SUBSCRIBED 返回选项时，必须支持 \"\\Subscribed\" 属性并且必须准确计算。此外，必须准确计算所有邮箱标志（这与 LSUB 命令的行为不同）。 |
| 子项 | CHILDREN - 请求邮箱子项信息。所有服务器必须支持此选项。 |

