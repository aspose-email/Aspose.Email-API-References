---
title: "InstantMessengerList.Item"
second_title: "Aspose.Email 的 .NET API 参考"
description: "InstantMessengerList 属性。获取或设置联系人在指定类别的即时通讯地址"
type: docs
weight: 70
url: /zh/net/aspose.email.personalinfo/instantmessengerlist/item/
---
## InstantMessengerList indexer (1 of 2)

获取或设置联系人在指定类别的即时通讯地址。

```csharp
public string this[InstantMessengerCategory category] { get; set; }
```

| 参数 | 描述 |
| --- | --- |
| 类别 | 用于读取或写入地址的消息服务。 |

### Property Value

该类别中首选条目的地址，如果联系人没有则为 `null`。

## 备注

对没有专用属性的服务（包括自定义服务）使用此索引器。设置它会向列表中添加该类别的新首选[`InstantMessengerAddress`](../../instantmessengeraddress/)。

## 示例

[C#]

```csharp
contact.InstantMessengers[new InstantMessengerCategory("Matrix")] = "@john_doe:matrix.org";
```

### 另请参见

* class [InstantMessengerCategory](../../instantmessengercategory/)
* class [InstantMessengerList](../)
* namespace [Aspose.Email.PersonalInfo](../../instantmessengerlist/)
* assembly [Aspose.Email](../../../)

---

## InstantMessengerList indexer (2 of 2)

获取或设置指定索引处的元素。

```csharp
public InstantMessengerAddress this[int index] { get; set; }
```

| 参数 | 描述 |
| --- | --- |
| 索引 | 要获取或设置的元素的零基索引。 |

### 返回值

指定索引处的元素。

### 另请参见

* class [InstantMessengerAddress](../../instantmessengeraddress/)
* class [InstantMessengerList](../)
* namespace [Aspose.Email.PersonalInfo](../../instantmessengerlist/)
* assembly [Aspose.Email](../../../)


