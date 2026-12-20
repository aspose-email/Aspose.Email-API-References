---
title: "SecureEmailManager.AttachSignature"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SecureEmailManager 方法。创建消息的已签名 S/MIME 副本。"
type: docs
weight: 20
url: /zh/net/aspose.email/secureemailmanager/attachsignature/
---
## AttachSignature(MailMessage, X509Certificate2) {#attachsignature_2}

创建消息的已签名副本（S/MIME）。

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, X509Certificate2 certificate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | MailMessage | 用于签名的证书及其私钥。 |
| msg | X509Certificate2 | 要签名的消息。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, X509Certificate2) {#attachsignature_6}

创建消息的已签名副本（S/MIME）。

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, X509Certificate2 certificate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | MapiMessage | 用于签名的证书及其私钥。 |
| msg | X509Certificate2 | 要签名的消息。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MailMessage, CmsSigner) {#attachsignature}

创建消息的已签名副本（S/MIME）。

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, CmsSigner signer)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要签名的消息。 |
| 签名者 | CmsSigner | 签名者及其证书和选项。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, CmsSigner) {#attachsignature_4}

创建消息的已签名副本（S/MIME）。

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, CmsSigner signer)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MapiMessage | 要签名的消息。 |
| 签名者 | CmsSigner | 签名者及其证书和选项。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MailMessage, X509Certificate2, SignatureOptions) {#attachsignature_3}

使用指定选项创建消息的已签名副本（S/MIME）。

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, X509Certificate2 certificate, 
    SignatureOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要签名的消息。 |
| 证书 | X509Certificate2 | 用于签名的证书及其私钥。 |
| options | SignatureOptions | 签名的选项，例如它是否是分离的。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MailMessage](../../mailmessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, X509Certificate2, SignatureOptions) {#attachsignature_7}

使用指定选项创建消息的已签名副本（S/MIME）。

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, X509Certificate2 certificate, 
    SignatureOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MapiMessage | 要签名的消息。 |
| 证书 | X509Certificate2 | 用于签名的证书及其私钥。 |
| options | SignatureOptions | 签名的选项，例如它是否是分离的。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MailMessage, CmsSigner, SignatureOptions) {#attachsignature_1}

使用指定选项创建消息的已签名副本（S/MIME）。

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, CmsSigner signer, 
    SignatureOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要签名的消息。 |
| 签名者 | CmsSigner | 签名者及其证书和选项。 |
| options | SignatureOptions | 签名的选项，例如它是否是分离的。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MailMessage](../../mailmessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, CmsSigner, SignatureOptions) {#attachsignature_5}

使用指定选项创建消息的已签名副本（S/MIME）。

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, CmsSigner signer, 
    SignatureOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MapiMessage | 要签名的消息。 |
| 签名者 | CmsSigner | 签名者及其证书和选项。 |
| options | SignatureOptions | 签名的选项，例如它是否是分离的。 |

### 返回值

消息的已签名副本。

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)


