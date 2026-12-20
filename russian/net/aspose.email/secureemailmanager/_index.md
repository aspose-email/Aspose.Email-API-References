---
title: "Класс SecureEmailManager"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.SecureEmailManager. Предоставляет методы для работы с защищёнными электронными письмами, включая подпись и шифрование S/MIME. Этот класс позволяет проверять цифровые подписи, расшифровывать сообщения и подписывать электронные письма с использованием сертификатов X.509 и стандартов PKCS7/CMS."
type: docs
weight: 18940
url: /ru/net/aspose.email/secureemailmanager/
---
## SecureEmailManager class

Предоставляет методы для работы с защищёнными письмами, включая операции подписи и шифрования S/MIME. Этот класс позволяет проверять цифровые подписи, расшифровывать сообщения и подписывать письма с использованием сертификатов X.509 и стандартов PKCS#7/CMS.

```csharp
public class SecureEmailManager
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SecureEmailManager](secureemailmanager/)() | Конструктор по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature)(MailMessage, CmsSigner) | Создаёт подписанную копию сообщения (S/MIME). |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_2)(MailMessage, X509Certificate2) | Создаёт подписанную копию сообщения (S/MIME). |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_4)(MapiMessage, CmsSigner) | Создаёт подписанную копию сообщения (S/MIME). |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_6)(MapiMessage, X509Certificate2) | Создаёт подписанную копию сообщения (S/MIME). |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_1)(MailMessage, CmsSigner, SignatureOptions) | Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами. |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_3)(MailMessage, X509Certificate2, SignatureOptions) | Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами. |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_5)(MapiMessage, CmsSigner, SignatureOptions) | Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами. |
| virtual [AttachSignature](../../aspose.email/secureemailmanager/attachsignature/#attachsignature_7)(MapiMessage, X509Certificate2, SignatureOptions) | Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами. |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature)(MailMessage) | Проверяет подпись сообщения. |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_3)(MapiMessage) | Проверяет подпись сообщения. |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_1)(MailMessage, X509Certificate2) | Проверяет подпись сообщения, при необходимости сначала расшифровывая его. |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_4)(MapiMessage, X509Certificate2) | Проверяет подпись сообщения, при необходимости сначала расшифровывая его. |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_2)(MailMessage, X509Certificate2, X509Store) | Проверяет подпись сообщения, при необходимости сначала расшифровывая его. |
| [CheckSignature](../../aspose.email/secureemailmanager/checksignature/#checksignature_5)(MapiMessage, X509Certificate2, X509Store) | Проверяет подпись сообщения, при необходимости сначала расшифровывая его. |

## Замечания

Используйте [`CheckSignature`](./checksignature/) для проверки цифровых подписей в объектах [`MailMessage`](../mailmessage/) или [`MapiMessage`](../../aspose.email.mapi/mapimessage/) и получения сертификатов подписи/шифрования. Используйте методы [`AttachSignature`](./attachsignature/) для цифровой подписи сообщений с использованием сертификатов X.509 или объектов CmsSigner. Поддерживает как вложенные (enveloped), так и отдельные (detached) форматы подписей, а также шифрование и расшифрование сообщений.

## Примеры

В этом примере сообщение подписывается и проверяется подпись.

[C#]

```csharp
var certificate = new X509Certificate2("signer.pfx", "password");
var manager = new SecureEmailManager();

var msg = new MailMessage("from@example.com", "to@example.com", "Signed message", "Hello");
MailMessage signed = manager.AttachSignature(msg, certificate, new SignatureOptions { Detached = true });
signed.Save("signed.eml");

SmimeResult result = manager.CheckSignature(MailMessage.Load("signed.eml"));
Console.WriteLine(result.IsSuccess ? "The signature is valid." : "The signature is not valid: " + result.Error);
```

[Visual Basic]

```csharp
Dim certificate = New X509Certificate2("signer.pfx", "password")
Dim manager = New SecureEmailManager()

Dim msg = New MailMessage("from@example.com", "to@example.com", "Signed message", "Hello")
Dim signed As MailMessage = manager.AttachSignature(msg, certificate, New SignatureOptions With {.Detached = True})
signed.Save("signed.eml")

Dim result As SmimeResult = manager.CheckSignature(MailMessage.Load("signed.eml"))
Console.WriteLine(If(result.IsSuccess, "The signature is valid.", "The signature is not valid: " & result.Error.ToString()))
```

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


