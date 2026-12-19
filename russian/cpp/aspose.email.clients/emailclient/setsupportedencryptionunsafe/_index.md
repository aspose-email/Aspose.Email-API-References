---
title: "Aspose::Email::Clients::EmailClient::SetSupportedEncryptionUnsafe метод"
linktitle: "SetSupportedEncryptionUnsafe"
articleTitle: "SetSupportedEncryptionUnsafe"
second_title: "Aspose.Email for C++"
description: "Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться."
type: docs
weight: 660
url: /ru/cpp/aspose.email.clients/emailclient/setsupportedencryptionunsafe/
---

## SetSupportedEncryptionUnsafe {#setsupportedencryptionunsafe}

Определяет версии протоколов шифрования SSL/TLS, которые будут использоваться. Этот метод небезопасен и устанавливает протоколы шифрования без каких-либо проверок совместимости. Используйте свойство SupportedEncryption, чтобы безопасно задавать только те протоколы, которые точно поддерживаются .net framework. Обратите внимание, если ваш текущий .net framework не поддерживает этот уровень безопасности, при попытке установить соединение с сервером будет выброшено исключение.

**Returns:** void Aspose::Email::Clients::

```cpp
SetSupportedEncryptionUnsafe(Base::EncryptionProtocols value)
```

| Параметр | Описание |
| --- | --- |
| значение |  |

