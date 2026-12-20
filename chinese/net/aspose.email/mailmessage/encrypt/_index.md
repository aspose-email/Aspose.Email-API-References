---
title: "MailMessage.Encrypt"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。创建一份针对单个收件人使用 S/MIME 加密的消息副本"
type: docs
weight: 460
url: /zh/net/aspose.email/mailmessage/encrypt/
---
## Encrypt(X509Certificate2) {#encrypt}

创建针对单个收件人加密的邮件副本（S/MIME）。

```csharp
public virtual MailMessage Encrypt(X509Certificate2 certificate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2 | 收件人的证书。 |

### 返回值

加密的消息。

## 示例

以下示例展示了如何加密消息

[C#]

```csharp
var publicCertFile = "MartinCertificate.cer";
var publicCert = new X509Certificate2(publicCertFile);

// 创建一条消息
var eml = new MailMessage
{
    From = "atneostthaecrcount@gmail.com",
    To = "atneostthaecrcount@gmail.com",
    Subject = "Test subject",
    Body = "Test Body"
};

// 加密该消息
var encryptedEml = eml.Encrypt(publicCert);
Console.WriteLine(encryptedEml.IsEncrypted ? "Its encrypted" : "Its NOT encrypted");
```

[Visual Basic]

```csharp
Dim publicCertFile = "MartinCertificate.cer"
    Dim publicCert = New X509Certificate2(publicCertFile)

' Create a message
    Dim eml = New MailMessage With {
        .From = "atneostthaecrcount@gmail.com",
        .[To] = "atneostthaecrcount@gmail.com",
        .Subject = "Test subject",
        .Body = "Test Body"
    }

' Encrypt the message
    Dim encryptedEml = eml.Encrypt(publicCert)
    Console.WriteLine(If(encryptedEml.IsEncrypted, "Its encrypted", "Its NOT encrypted"))
```

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Encrypt(X509Certificate2[]) {#encrypt_1}

创建针对多个收件人加密的邮件副本（S/MIME）。

```csharp
public virtual MailMessage Encrypt(X509Certificate2[] certificates)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2[] | 收件人的证书。 |

### 返回值

加密的消息。

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


