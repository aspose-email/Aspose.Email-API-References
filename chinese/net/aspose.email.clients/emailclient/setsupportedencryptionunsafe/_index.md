---
title: "EmailClient.SetSupportedEncryptionUnsafe"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailClient 方法。定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。请使用 SupportedEncryption 属性安全地仅设置 .net 框架明确支持的协议。请注意，如果当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。"
type: docs
weight: 330
url: /zh/net/aspose.email.clients/emailclient/setsupportedencryptionunsafe/
---
## EmailClient.SetSupportedEncryptionUnsafe method

定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。使用 [`SupportedEncryption`](../supportedencryption/) 属性安全地仅设置 .net 框架明确支持的协议。请注意，如果您当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。

```csharp
public void SetSupportedEncryptionUnsafe(EncryptionProtocols value)
```

### 另请参见

* enum [EncryptionProtocols](../../../aspose.email.clients.base/encryptionprotocols/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


