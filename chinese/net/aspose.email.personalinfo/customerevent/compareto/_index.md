---
title: "CustomerEvent.CompareTo"
second_title: "Aspose.Email 的 .NET API 参考"
description: "CustomerEvent 方法。比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例是在排序顺序中位于另一个对象之前、之后还是相同位置"
type: docs
weight: 40
url: /zh/net/aspose.email.personalinfo/customerevent/compareto/
---
## CustomerEvent.CompareTo method

比较当前实例与同类型的另一个对象，并返回一个整数，指示当前实例在排序顺序中是位于前、后还是与另一个对象相同位置。

```csharp
public virtual int CompareTo(CustomerEvent obj)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| obj | CustomerEvent | 用于与此实例比较的对象，或 null。 |

### 返回值

当此事件早于 *obj* 时返回小于零的值；当两者在同一天时返回零；当此事件晚于 *obj* 或 *obj* 为 `null` 时返回大于零的值。

## 备注

仅考虑 [`Date`](../date/)，因此不同类别但在同一天的两个事件比较时视为相等。

### 另请参见

* class [CustomerEvent](../)
* namespace [Aspose.Email.PersonalInfo](../../customerevent/)
* assembly [Aspose.Email](../../../)


