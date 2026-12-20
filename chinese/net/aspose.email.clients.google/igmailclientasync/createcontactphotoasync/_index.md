---
title: "IGmailClientAsync.CreateContactPhotoAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "IGmailClientAsync 方法。异步创建联系人照片"
type: docs
weight: 70
url: /zh/net/aspose.email.clients.google/igmailclientasync/createcontactphotoasync/
---
## IGmailClientAsync.CreateContactPhotoAsync method

异步创建联系人照片。

```csharp
public Task<ContactPhoto> CreateContactPhotoAsync(Contact contact, byte[] imageData, 
    CancellationToken cancellationToken = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 联系人 | Contact | 要关联照片的联系人。 |
| imageData | Byte[] | 照片的图像数据。 |
| 取消令牌 | CancellationToken | 取消令牌。 |

### 返回值

表示异步操作的任务。任务结果包含已创建的[`ContactPhoto`](../../../aspose.email.personalinfo/contactphoto/)。

### 另请参见

* class [ContactPhoto](../../../aspose.email.personalinfo/contactphoto/)
* class [Contact](../../../aspose.email.personalinfo/contact/)
* interface [IGmailClientAsync](../)
* namespace [Aspose.Email.Clients.Google](../../igmailclientasync/)
* assembly [Aspose.Email](../../../)


