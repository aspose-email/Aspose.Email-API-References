---
title: "IGmailClientAsync.GetContactsFromGroupAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步从联系人组检索联系人。"
type: docs
weight: 280
url: /zh/net/aspose.email.clients.google/igmailclientasync/getcontactsfromgroupasync/
---
## GetContactsFromGroupAsync(GoogleContactGroup, CancellationToken) {#getcontactsfromgroupasync}

异步从联系人组检索联系人。

```csharp
public Task<Contact[]> GetContactsFromGroupAsync(GoogleContactGroup contactGroup, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactGroup | GoogleContactGroup | 联系人组。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含一个 [`Contact`](../../../aspose.email.personalinfo/contact/) 数组。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* class [GoogleContactGroup](../../googlecontactgroup/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## GetContactsFromGroupAsync(string, CancellationToken) {#getcontactsfromgroupasync_1}

异步通过组 ID 从联系人组检索联系人。

```csharp
public Task<Contact[]> GetContactsFromGroupAsync(string groupId, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| groupId | 字符串 | 组 ID。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含一个 [`Contact`](../../../aspose.email.personalinfo/contact/) 数组。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


