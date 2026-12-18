---
title: "Aspose::Email::Clients::Imap::SortConditions 类"
linktitle: "SortConditions"
articleTitle: "SortConditions"
second_title: "Aspose.Email for C++"
description: "提供 SORT 扩展的搜索条件。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/sortconditions/
---

## SortConditions class

**Inherits:** Aspose::Email::Clients::Imap::BaseSearchConditions

提供 SORT 扩展的搜索条件。兼容在 https://tools.ietf.org/html/rfc5256 中描述的 SORT IMAP 扩展。

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SortConditions](./sortconditions/) |  |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_ReverseBy](./get_reverseby/) | 获取逆向排序条件。后跟另一个排序条件时，会使该条件的效果以逆序（降序）呈现。注意：REVERSE 只会逆转单个条件，并且在所有其他条件相同的情况下，不会影响隐式的“序列号”排序条件。因此，REVERSE SUBJECT 的排序并不等同于对 SUBJECT 排序的逆序。这可以通过使用额外的条件来避免，例如，SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。总体而言，若客户端具备“逆转当前排序”命令，最好（且更快）在客户端逆转结果，而不是发起新的 SORT。 |
| [get_SortBy](./get_sortby/) | 获取排序条件 |
| [set_ReverseBy](./set_reverseby/) | 设置逆向排序条件。后跟另一个排序条件时，会使该条件的效果以逆序（降序）呈现。注意：REVERSE 只会逆转单个条件，并且在所有其他条件相同的情况下，不会影响隐式的“序列号”排序条件。因此，REVERSE SUBJECT 的排序并不等同于对 SUBJECT 排序的逆序。这可以通过使用额外的条件来避免，例如，SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。总体而言，若客户端具备“逆转当前排序”命令，最好（且更快）在客户端逆转结果，而不是发起新的 SORT。 |
| [set_SortBy](./set_sortby/) | 设置排序条件 |

