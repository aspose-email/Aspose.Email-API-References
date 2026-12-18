---
title: "Aspose::Email::Clients::EmailClient::set_SupportedEncryption 方法"
linktitle: "set_SupportedEncryption"
articleTitle: "set_SupportedEncryption"
second_title: "Aspose.Email for C++"
description: "定义要使用的 SSL/TLS 加密协议版本。"
type: docs
weight: 560
url: /zh/cpp/aspose.email.clients/emailclient/set_supportedencryption/
---

## set_SupportedEncryption {#set_supportedencryption}

定义要使用的 SSL/TLS 加密协议版本。请注意，您只能设置 .net 框架支持的协议版本。如果某些协议版本不被您当前的 .NET 框架版本支持，它们将被忽略和跳过。这可能导致 TLS 安全级别降级。在这种情况下不会生成异常！！！请参阅 EncryptionProtocols 文档以获取更多详细信息。如果您想在没有任何兼容性检查的情况下设置加密协议，请使用 SetSupportedEncryptionUnsafe 方法。默认值为：Tls | Tls11 | Tls12 | Tls13（前提是您当前的 .net 框架版本支持这些 TLS 版本）

**Returns:** virtual void Aspose::Email::Clients::

```cpp
set_SupportedEncryption(Base::EncryptionProtocols value)
```

| 参数 | 描述 |
| --- | --- |
| 值 |  |

