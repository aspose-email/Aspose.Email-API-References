---
title: "Aspose::Email::Clients::EmailClient::SetSupportedEncryptionUnsafe 方法"
linktitle: "SetSupportedEncryptionUnsafe"
articleTitle: "SetSupportedEncryptionUnsafe"
second_title: "Aspose.Email for C++"
description: "定义要使用的 SSL/TLS 加密协议版本。"
type: docs
weight: 660
url: /zh/cpp/aspose.email.clients/emailclient/setsupportedencryptionunsafe/
---

## SetSupportedEncryptionUnsafe {#setsupportedencryptionunsafe}

定义要使用的 SSL/TLS 加密协议版本。此方法不安全，会在没有任何兼容性检查的情况下设置加密协议。请使用 SupportedEncryption 属性安全地仅设置 .net 框架明确支持的协议。请注意，如果您当前的 .net 框架不支持此安全级别，在尝试与服务器建立连接时将抛出异常。

**Returns:** void Aspose::Email::Clients::

```cpp
SetSupportedEncryptionUnsafe(Base::EncryptionProtocols value)
```

| 参数 | 描述 |
| --- | --- |
| 值 |  |

