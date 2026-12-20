---
title: "PostalAddressList.WorkAddress"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PostalAddressList 属性。获取或设置联系人的工作地址"
type: docs
weight: 70
url: /zh/net/aspose.email.personalinfo/postaladdresslist/workaddress/
---
## PostalAddressList.WorkAddress property

获取或设置联系人的工作地址。

```csharp
public PostalAddress WorkAddress { get; set; }
```

### Property Value

在 [`Work`](../../postaladdresscategory/work/) 类别中的首选条目，如果联系人没有则为 `null`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 分配的值为 `null`。 |

## 备注

设置此属性会将分配的地址标记为首选工作地址并将其添加到列表中，因此已存在的条目会被保留。

### 另请参见

* class [PostalAddress](../../postaladdress/)
* class [PostalAddressList](../)
* namespace [Aspose.Email.PersonalInfo](../../postaladdresslist/)
* assembly [Aspose.Email](../../../)


