---
title: "MailMessage.DKIMSign"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。使用 DKIM DomainKeys Identified Mail 签名对该消息进行签名。"
type: docs
weight: 460
url: /zh/net/aspose.email/mailmessage/dkimsign/
---
## MailMessage.DKIMSign method

使用 DKIM（DomainKeys Identified Mail）签名对该消息进行签名。

```csharp
public virtual MailMessage DKIMSign(RSACryptoServiceProvider rsa, DKIMSignatureInfo signatureInfo)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| rsa | RSACryptoServiceProvider | RSA 类，包含用于签名的私钥。 |
| signatureInfo | DKIMSignatureInfo | DKIM 签名信息。 |

## 示例

以下示例展示了如何使用 DKIM 对电子邮件进行签名。

[C#]

```csharp
string privateKeyFile = "key2.pem";

var rsa = PemReader.GetPrivateKey(privateKeyFile);
var signInfo = new DKIMSignatureInfo("test", "some_email.com");
signInfo.Headers.Add("From");
signInfo.Headers.Add("Subject");

var mailMessage = new MailMessage("useremail@gmail.com", "test@gmail.com")
{
    Subject = "Signed DKIM message text body",
    Body = "This is a text body signed DKIM message"
};

var signedMsg = mailMessage.DKIMSign(rsa, signInfo);
```

[Visual Basic]

```csharp
Dim privateKeyFile As String = "key2.pem"

Dim rsa = PemReader.GetPrivateKey(privateKeyFile)
Dim signInfo = New DKIMSignatureInfo("test", "some_email.com")
signInfo.Headers.Add("From")
signInfo.Headers.Add("Subject")

Dim mailMessage = New MailMessage("useremail@gmail.com", "test@gmail.com") With {
    .Subject = "Signed DKIM message text body",
    .Body = "This is a text body signed DKIM message"
}

Dim signedMsg = mailMessage.DKIMSign(rsa, signInfo)
```

### 另请参见

* class [DKIMSignatureInfo](../../../aspose.email.dkim/dkimsignatureinfo/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


