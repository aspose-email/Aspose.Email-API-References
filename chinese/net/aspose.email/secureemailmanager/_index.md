---
title: "类 SecureEmailManager"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.SecureEmailManager 类。提供用于处理安全电子邮件的方法，包括 S/MIME 签名和加密操作。此类支持使用 X.509 证书和 PKCS7/CMS 标准进行数字签名验证、消息解密以及电子邮件的签名。"
type: docs
weight: 18940
url: /zh/net/aspose.email/secureemailmanager/
---
## SecureEmailManager class

提供处理安全电子邮件的方法，包括 S/MIME 签名和加密操作。此类支持使用 X.509 证书和 PKCS#7/CMS 标准进行数字签名验证、消息解密以及对电子邮件进行签名。

```csharp
public class SecureEmailManager
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SecureEmailManager](secureemailmanager/)() | 默认构造函数。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature)(MailMessage, CmsSigner) | 创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_2)(MailMessage, X509Certificate2) | 创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_4)(MapiMessage, CmsSigner) | 创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_6)(MapiMessage, X509Certificate2) | 创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_1)(MailMessage, CmsSigner, SignatureOptions) | 使用指定选项创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_3)(MailMessage, X509Certificate2, SignatureOptions) | 使用指定选项创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_5)(MapiMessage, CmsSigner, SignatureOptions) | 使用指定选项创建消息的已签名副本（S/MIME）。 |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_7)(MapiMessage, X509Certificate2, SignatureOptions) | 使用指定选项创建消息的已签名副本（S/MIME）。 |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature)(MailMessage) | 验证邮件的签名。 |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_3)(MapiMessage) | 验证邮件的签名。 |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_1)(MailMessage, X509Certificate2) | 验证消息的签名，如有需要会先解密。 |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_4)(MapiMessage, X509Certificate2) | 验证消息的签名，如有需要会先解密。 |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_2)(MailMessage, X509Certificate2, X509Store) | 验证消息的签名，如有需要会先解密。 |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_5)(MapiMessage, X509Certificate2, X509Store) | 验证消息的签名，如有需要会先解密。 |

## 备注

使用 [`CheckSignature`](./checksignature/) 来验证对 [`MailMessage`](../mailmessage/) 或 [`MapiMessage`](../../aspose.email.mapi/mapimessage/) 对象的数字签名并获取签名/加密证书。使用 [`AttachSignature`](./attachsignature/) 方法使用 X.509 证书或 CmsSigner 对象对消息进行数字签名。支持附加（封装）和分离的签名格式，以及消息加密和解密。

## 示例

此示例对消息进行签名并验证签名。

[C#]

```csharp
var certificate = new X509Certificate2("signer.pfx", "password");
var manager = new SecureEmailManager();

var msg = new MailMessage("from@example.com", "to@example.com", "Signed message", "Hello");
MailMessage signed = manager.AttachSignature(msg, certificate, new SignatureOptions { Detached = true });
signed.Save("signed.eml");

SmimeResult result = manager.CheckSignature(MailMessage.Load("signed.eml"));
Console.WriteLine(result.IsSuccess ? "The signature is valid." : "The signature is not valid: " + result.Error);
```

[Visual Basic]

```csharp
Dim certificate = New X509Certificate2("signer.pfx", "password")
Dim manager = New SecureEmailManager()

Dim msg = New MailMessage("from@example.com", "to@example.com", "Signed message", "Hello")
Dim signed As MailMessage = manager.AttachSignature(msg, certificate, New SignatureOptions With {.Detached = True})
signed.Save("signed.eml")

Dim result As SmimeResult = manager.CheckSignature(MailMessage.Load("signed.eml"))
Console.WriteLine(If(result.IsSuccess, "The signature is valid.", "The signature is not valid: " & result.Error.ToString()))
```

### 另请参见

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


