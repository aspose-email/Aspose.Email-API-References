---
title: "IGmailClientAsync.CreateContactAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。使用默认电子邮件地址异步创建联系人"
type: docs
weight: 60
url: /zh/net/aspose.email.clients.google/igmailclientasync/createcontactasync/
---
## CreateContactAsync(Contact, CancellationToken) {#createcontactasync_1}

异步使用默认电子邮件地址创建联系人。

```csharp
public Task<string> CreateContactAsync(Contact contact, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 联系人 | Contact | 要创建的联系人。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含联系人 URI。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)

---

## CreateContactAsync(Contact, string, CancellationToken) {#createcontactasync}

异步使用指定的电子邮件地址创建联系人。

```csharp
public Task<string> CreateContactAsync(Contact contact, string emailAddress, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 联系人 | Contact | 要创建的联系人。 |
| emailAddress | 字符串 | 要使用的电子邮件地址。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含联系人 URI。

### 另请参见

* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


