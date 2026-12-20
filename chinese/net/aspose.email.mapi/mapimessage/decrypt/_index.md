---
title: "MapiMessage.Decrypt"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MapiMessage 方法。使用在证书存储中找到的证书解密消息"
type: docs
weight: 370
url: /zh/net/aspose.email.mapi/mapimessage/decrypt/
---
## Decrypt() {#decrypt}

使用证书存储中找到的证书解密邮件。

```csharp
public MapiMessage Decrypt()
```

### 返回值

已解密的消息。

## 备注

在当前用户和计算机的个人 (My) 存储区中搜索证书及其私钥。

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Decrypt(X509Certificate2) {#decrypt_1}

使用指定的证书解密邮件。

```csharp
public MapiMessage Decrypt(X509Certificate2 certificate)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 证书 | X509Certificate2 | 用于解密的证书及其私钥。 |

### 返回值

已解密的消息。

### 另请参见

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


