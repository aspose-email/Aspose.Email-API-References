---
title: "Aspose::Email::Clients::EmailClient::get_SupportedEncryption метод"
linktitle: "get_SupportedEncryption"
articleTitle: "get_SupportedEncryption"
second_title: "Aspose.Email for C++"
description: "Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться."
type: docs
weight: 260
url: /ru/cpp/aspose.email.clients/emailclient/get_supportedencryption/
---

## get_SupportedEncryption {#get_supportedencryption}

Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. ОБРАТИТЕ ВНИМАНИЕ, вы можете задавать только те версии протокола, которые поддерживаются .net framework. ЕСЛИ НЕКОТОРЫЕ ВЕРСИИ ПРОТОКОЛА НЕ ПОДДЕРЖИВАЮТСЯ ВАШЕЙ ТЕКУЩЕЙ ВЕРСИЕЙ .NET FRAMEWORK, ОНИ БУДУТ ИГНОРИРОВАНЫ И ПРОПУЩЕНЫ. ЭТО МОЖЕТ ПРИВЕСТИ К ПАДЕНИЮ УРОВНЯ БЕЗОПАСНОСТИ TLS. В ЭТОМ СЛУЧАЕ ИСКЛЮЧЕНИЕ НЕ БУДЕТ СГЕНЕРИРОВАНО!!! Пожалуйста, см. документацию EncryptionProtocols для получения более подробной информации. Пожалуйста, используйте метод SetSupportedEncryptionUnsafe, если хотите задать протоколы шифрования без каких-либо проверок совместимости. Значение по умолчанию: Tls | Tls11 | Tls12 | Tls13 (в случае, если ваша текущая версия .net framework поддерживает эти версии TLS).

**Returns:** virtual Base::EncryptionProtocols Aspose::Email::Clients::

```cpp
get_SupportedEncryption()
```

