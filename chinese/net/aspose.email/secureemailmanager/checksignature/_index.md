---
title: "SecureEmailManager.CheckSignature"
second_title: "Aspose.Email 的 .NET API 参考"
description: "SecureEmailManager 方法。验证消息的签名"
type: docs
weight: 30
url: /zh/net/aspose.email/secureemailmanager/checksignature/
---
## CheckSignature(MapiMessage) {#checksignature_3}

验证邮件的签名。

```csharp
public SmimeResult CheckSignature(MapiMessage msg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MapiMessage | 要检查的消息。 |

### 返回值

检查的结果，包括签名和加密证书。

### 另请参见

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MapiMessage, X509Certificate2) {#checksignature_4}

验证消息的签名，如有需要会先解密。

```csharp
public SmimeResult CheckSignature(MapiMessage msg, X509Certificate2 certificateForDecrypt)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MapiMessage | 要检查的消息。 |
| certificateForDecrypt | X509Certificate2 | 用于解密消息的证书（如果消息已加密）。 |

### 返回值

检查的结果，包括签名和加密证书。

### 另请参见

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MapiMessage, X509Certificate2, X509Store) {#checksignature_5}

验证消息的签名，如有需要会先解密。

```csharp
public SmimeResult CheckSignature(MapiMessage msg, X509Certificate2 certificateForDecrypt, 
    X509Store store)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MapiMessage | 要检查的消息。 |
| certificateForDecrypt | X509Certificate2 | 用于解密消息的证书（如果消息已加密）。 |
| store | X509Store | 用于搜索解密证书的存储；当前用户的存储使用 `null`。 |

### 返回值

检查的结果，包括签名和加密证书。

### 另请参见

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage) {#checksignature}

验证邮件的签名。

```csharp
public SmimeResult CheckSignature(MailMessage msg)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要检查的消息。 |

### 返回值

检查的结果，包括签名和加密证书。

### 另请参见

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage, X509Certificate2) {#checksignature_1}

验证消息的签名，如有需要会先解密。

```csharp
public SmimeResult CheckSignature(MailMessage msg, X509Certificate2 certificateForDecrypt)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要检查的消息。 |
| certificateForDecrypt | X509Certificate2 | 用于解密消息的证书（如果消息已加密）。 |

### 返回值

检查的结果，包括签名和加密证书。

### 另请参见

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage, X509Certificate2, X509Store) {#checksignature_2}

验证消息的签名，如有需要会先解密。

```csharp
public SmimeResult CheckSignature(MailMessage msg, X509Certificate2 certificateForDecrypt, 
    X509Store store)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| msg | MailMessage | 要检查的消息。 |
| certificateForDecrypt | X509Certificate2 | 用于解密消息的证书（如果消息已加密）。 |
| store | X509Store | 用于搜索解密证书的存储；当前用户的存储使用 `null`。 |

### 返回值

检查的结果，包括签名和加密证书。

### 另请参见

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)


