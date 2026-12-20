---
title: "ListFoldersReturnOptions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 550
url: /zh/python-net/aspose.email.clients.imap/listfoldersreturnoptions/
---

## ListFoldersReturnOptions enumeration

ListFolders 操作的返回选项<br/>            请注意，仅当服务器支持 RFC 5258 "IMAP LIST 命令扩展"时才支持此选项<br/>            更多详情请参见 https://tools.ietf.org/html/rfc5258

## Members
| 成员名称 | 描述 |
| :- | :- |
| 无 | 未定义 |
| SUBSCRIBED | SUBSCRIBED -  导致 LIST 命令返回所有匹配邮箱名称的订阅状态。  <br/>            当指定 SUBSCRIBED 返回选项时，必须支持 "\\Subscribed" 属性并且必须准确计算。  <br/>            此外，所有邮箱标志必须准确计算（这与 LSUB 命令的行为不同）。 |
| CHILDREN | CHILDREN -  请求邮箱子项信息。所有服务器必须支持此选项。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

