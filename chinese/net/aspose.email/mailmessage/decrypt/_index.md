---
title: "MailMessage.Decrypt"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。使用证书存储中找到的证书解密消息"
type: docs
weight: 440
url: /zh/net/aspose.email/mailmessage/decrypt/
---
## Decrypt() {#decrypt}

使用证书存储中找到的证书解密邮件。

```csharp
public virtual MailMessage Decrypt()
```

### 返回值

已解密的消息。

## 备注

在当前用户和计算机的个人 (My) 存储区中搜索证书及其私钥。

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Decrypt(X509Certificate2) {#decrypt_1}

使用指定的证书解密邮件。

```csharp
public virtual MailMessage Decrypt(X509Certificate2 certificate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2 | 用于解密的证书及其私钥。 |

### 返回值

已解密的消息。

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


