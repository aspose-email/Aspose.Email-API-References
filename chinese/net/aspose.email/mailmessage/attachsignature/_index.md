---
title: "MailMessage.AttachSignature"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailMessage 方法。创建消息的 S/MIME 签名副本。该副本为只读"
type: docs
weight: 400
url: /zh/net/aspose.email/mailmessage/attachsignature/
---
## AttachSignature(X509Certificate2, bool) {#attachsignature_3}

创建邮件的签名副本（S/MIME）。该副本为只读。

```csharp
public virtual MailMessage AttachSignature(X509Certificate2 certificate, bool detached)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2 | 用于签名的证书及其私钥。 |
| 分离 | 布尔 | `true` 表示创建分离签名（`multipart/signed`），不支持 S/MIME 的客户端仍可读取；`false`（默认）表示将消息嵌入签名中。 |

### 返回值

消息的已签名只读副本。

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(CmsSigner, bool) {#attachsignature_1}

创建邮件的签名副本（S/MIME）。该副本为只读。

```csharp
public virtual MailMessage AttachSignature(CmsSigner signer, bool detached)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 签名者 | CmsSigner | 签名者及其证书和选项。 |
| 分离 | 布尔 | `true` 表示创建分离签名（`multipart/signed`），不支持 S/MIME 的客户端仍可读取；`false`（默认）表示将消息嵌入签名中。 |

### 返回值

消息的已签名只读副本。

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(X509Certificate2) {#attachsignature_2}

创建邮件的签名副本（S/MIME）。该副本为只读。

```csharp
public virtual MailMessage AttachSignature(X509Certificate2 certificate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2 | 用于签名的证书及其私钥。 |

### 返回值

消息的已签名只读副本。

## 示例

以下示例展示了如何使用 AttachSignature 方法附加证书。

[C#]

```csharp
var privateCertFile = "MartinCertificate.pfx";
var privateCert = new X509Certificate2(privateCertFile, "anothertestaccount");
var msg = new MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE", "body:Test Body of signed message by AE");
var signed = msg.AttachSignature(privateCert, true);
```

[Visual Basic]

```csharp
Dim privateCertFile = "MartinCertificate.pfx"
Dim privateCert = New X509Certificate2(privateCertFile, "anothertestaccount")
Dim msg = New MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE", "body:Test Body of signed message by AE")
Dim signed = msg.AttachSignature(privateCert, True)
```

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(CmsSigner) {#attachsignature}

创建邮件的签名副本（S/MIME）。该副本为只读。

```csharp
public virtual MailMessage AttachSignature(CmsSigner signer)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 签名者 | CmsSigner | 签名者及其证书和选项。 |

### 返回值

消息的已签名只读副本。

### 另请参见

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


