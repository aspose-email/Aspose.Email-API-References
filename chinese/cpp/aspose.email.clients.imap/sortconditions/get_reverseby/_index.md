---
title: "Aspose::Email::Clients::Imap::SortConditions::get_ReverseBy 方法"
linktitle: "get_ReverseBy"
articleTitle: "get_ReverseBy"
second_title: "Aspose.Email for C++"
description: "获取反向排序条件。后跟另一个排序条件时，产生该条件的效果，但顺序为反向（降序）。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/sortconditions/get_reverseby/
---

## get_ReverseBy {#get_reverseby}

获取逆向排序条件。后跟另一个排序条件时，会使该条件的效果以逆序（降序）呈现。注意：REVERSE 只会逆转单个条件，并且在所有其他条件相同的情况下，不会影响隐式的“序列号”排序条件。因此，REVERSE SUBJECT 的排序并不等同于对 SUBJECT 排序的逆序。这可以通过使用额外的条件来避免，例如，SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。总体而言，若客户端具备“逆转当前排序”命令，最好（且更快）在客户端逆转结果，而不是发起新的 SORT。

**Returns:** SortingKey Aspose::Email::Clients::Imap::

```cpp
get_ReverseBy()
```

