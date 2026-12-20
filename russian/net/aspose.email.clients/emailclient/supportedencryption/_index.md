---
title: "EmailClient.SupportedEncryption"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство EmailClient. Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .net framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ .NET FRAMEWORK, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО. См. документацию EncryptionProtocols для получения дополнительных сведений. Пожалуйста, используйте метод SetSupportedEncryptionUnsafe, если хотите задать протоколы шифрования без каких‑либо проверок совместимости. Значение по умолчанию: Tls  Tls11  Tls12  Tls13, если ваша текущая версия .net framework поддерживает эти версии TLS"
type: docs
weight: 170
url: /ru/net/aspose.email.clients/emailclient/supportedencryption/
---
## EmailClient.SupportedEncryption property

Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .net framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ .NET FRAMEWORK, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию [`EncryptionProtocols`](../../../aspose.email.clients.base/encryptionprotocols/) для получения дополнительных сведений. Пожалуйста, используйте метод [`SetSupportedEncryptionUnsafe`](../setsupportedencryptionunsafe/), если хотите задать протоколы шифрования без проверок совместимости. Значение по умолчанию: Tls &#x7C; Tls11 &#x7C; Tls12 &#x7C; Tls13 (если ваша текущая версия .net framework поддерживает эти версии TLS)

```csharp
public virtual EncryptionProtocols SupportedEncryption { get; set; }
```

### См. также

* enum [EncryptionProtocols](../../../aspose.email.clients.base/encryptionprotocols/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


