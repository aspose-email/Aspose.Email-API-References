---
title: "SortConditions.ReverseBy"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SortConditions 属性。获取或设置反向排序条件。后跟另一个排序条件会产生该条件的效果，但以逆序（降序）方式。注意 REVERSE 只会反转单个条件，并且不会影响隐式的序列号排序条件，如果所有其他条件相同。因此，REVERSE SUBJECT 的排序并不等同于对 SUBJECT 排序的逆向排序。可以通过使用额外的条件来避免，例如 SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。一般来说，如果客户端拥有反向当前排序的命令来在客户端逆转结果，而不是发出新的 SORT 命令，这会更好且更快。"
type: docs
weight: 20
url: /zh/net/aspose.email.clients.imap/sortconditions/reverseby/
---
## SortConditions.ReverseBy property

获取或设置逆向排序条件。后跟另一个排序条件时，效果与该条件相同，但顺序相反（降序）。注意：REVERSE 只会逆转单个条件，并且不会影响隐式的 \"sequence number\" 排序条件，即使所有其他条件相同。因此，REVERSE SUBJECT 的排序并不等同于对 SUBJECT 排序的逆向顺序。可以通过使用额外的条件来避免这种情况，例如 SUBJECT DATE 与 REVERSE SUBJECT REVERSE DATE。一般而言，如果客户端具备 \"reverse current ordering\" 命令，最好（且更快）在客户端逆转结果，而不是发起新的 SORT。

```csharp
public SortingKey ReverseBy { get; set; }
```

### 另请参见

* enum [SortingKey](../../sortingkey/)
* class [SortConditions](../)
* namespace [Aspose.Email.Clients.Imap](../../sortconditions/)
* assembly [Aspose.Email](../../../)


