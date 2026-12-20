---
title: "IGmailClient.GetContactsFromGroup"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClient 方法。获取属于指定组的联系人"
type: docs
weight: 250
url: /zh/net/aspose.email.clients.google/igmailclient/getcontactsfromgroup/
---
## IGmailClient.GetContactsFromGroup method

获取属于指定组的联系人。

```csharp
public Contact[] GetContactsFromGroup(string groupId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| groupId | 字符串 | 表示联系人组 ID 的字符串 |

### 返回值

联系人数组

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *groupId* 为 `null` 或 `empty`。 |
| WebException | 当操作失败时 |

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClient](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclient/)
* assembly [Aspose.Email](../../../)


