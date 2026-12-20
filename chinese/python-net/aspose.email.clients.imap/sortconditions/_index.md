---
title: "SortConditions"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 390
url: /zh/python-net/aspose.email.clients.imap/sortconditions/
---

## SortConditions class

提供 SORT 扩展的搜索条件。<br/>            与在以下描述的 SORT IMAP 扩展兼容<br/>            https://tools.ietf.org/html/rfc5256

SortConditions 类型公开以下成员：
## 构造函数
| 名称 | 描述 |
| :- | :- |
| SortConditions() | 初始化 SortConditions 类的新实例 |
## 属性
| 名称 | 描述 |
| :- | :- |
| use_u_id | 获取或设置一个值，指示搜索方法返回消息的序列号还是 UID。<br/>             |
| charset | 获取或设置字符集。<br/>            指示出现在搜索条件中的字符串的字符集。<br/>             |
| text | 获取或设置主题文本。 |
| since | 获取或设置自<br/>            搜索条件匹配的消息日期。 |
| sort_by | 获取或设置排序标准 |
| reverse_by | 获取或设置反向排序条件 <br/>            后跟另一个排序条件时，具有该条件的效果，但顺序相反（降序）。 <br/>            注意： <br/>            REVERSE 仅反转单个条件，并且如果所有其他条件相同，则不影响隐式的 "sequence number" 排序条件。<br/>            因此，REVERSE SUBJECT 的排序不同于对 SUBJECT 排序的反向顺序。<br/>            可以通过使用额外的条件来避免，例如，SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。  <br/>            总的来说，如果客户端具有 "reverse current ordering" 命令，则在客户端反转结果（更快）比发出新的 SORT 更好。 |

### 另请参阅

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

