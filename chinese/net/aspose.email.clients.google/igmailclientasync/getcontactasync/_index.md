---
title: "IGmailClientAsync.GetContactAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步通过对象检索联系人。"
type: docs
weight: 270
url: /zh/net/aspose.email.clients.google/igmailclientasync/getcontactasync/
---
## GetContactAsync(Contact, CancellationToken) {#getcontactasync}

异步通过对象检索联系人。

```csharp
public Task<Contact> GetContactAsync(Contact contact, CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 联系人 | Contact | 联系人对象。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`Contact`](../../../aspose.email.personalinfo/contact/)。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## GetContactAsync(string, CancellationToken) {#getcontactasync_1}

异步通过 URI 检索联系人。

```csharp
public Task<Contact> GetContactAsync(string contactUri, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| contactUri | 字符串 | 联系人 URI。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含 [`Contact`](../../../aspose.email.personalinfo/contact/)。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


