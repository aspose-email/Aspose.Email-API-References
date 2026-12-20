---
title: "EmailClient.SupportedEncryption"
second_title: "Aspose.Email 的 .NET API 参考"
description: "EmailClient 属性。定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果您当前的 .NET 框架版本不支持某些协议版本，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常。请参阅 EncryptionProtocols 文档以获取更多详细信息。若要在不进行兼容性检查的情况下设置加密协议，请使用 SetSupportedEncryptionUnsafe 方法。默认值为 Tls、Tls11、Tls12、Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）"
type: docs
weight: 170
url: /zh/net/aspose.email.clients/emailclient/supportedencryption/
---
## EmailClient.SupportedEncryption property

定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果您当前的 .NET 框架版本不支持某些协议版本，它们将被忽略并跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 [`EncryptionProtocols`](../../../aspose.email.clients.base/encryptionprotocols/) 文档以获取更多详细信息。若要在不进行任何兼容性检查的情况下设置加密协议，请使用 [`SetSupportedEncryptionUnsafe`](../setsupportedencryptionunsafe/) 方法。默认值为：Tls &#x7C; Tls11 &#x7C; Tls12 &#x7C; Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）

```csharp
public virtual EncryptionProtocols SupportedEncryption { get; set; }
```

### 另请参见

* enum [EncryptionProtocols](../../../aspose.email.clients.base/encryptionprotocols/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


