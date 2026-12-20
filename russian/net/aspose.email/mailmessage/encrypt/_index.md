---
title: "MailMessage.Encrypt"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Создаёт копию сообщения, зашифрованную для одного получателя S/MIME."
type: docs
weight: 460
url: /ru/net/aspose.email/mailmessage/encrypt/
---
## Encrypt(X509Certificate2) {#encrypt}

Создает копию сообщения, зашифрованную для одного получателя (S/MIME).

```csharp
public virtual MailMessage Encrypt(X509Certificate2 certificate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | X509Certificate2 | Сертификат получателя. |

### Возвращаемое значение

Зашифрованное сообщение.

## Примеры

В следующем примере показано, как шифровать сообщения.

[C#]

```csharp
var publicCertFile = "MartinCertificate.cer";
var publicCert = new X509Certificate2(publicCertFile);

// Создать сообщение
var eml = new MailMessage
{
    From = "atneostthaecrcount@gmail.com",
    To = "atneostthaecrcount@gmail.com",
    Subject = "Test subject",
    Body = "Test Body"
};

// Зашифровать сообщение
var encryptedEml = eml.Encrypt(publicCert);
Console.WriteLine(encryptedEml.IsEncrypted ? "Its encrypted" : "Its NOT encrypted");
```

[Visual Basic]

```csharp
Dim publicCertFile = "MartinCertificate.cer"
    Dim publicCert = New X509Certificate2(publicCertFile)

' Create a message
    Dim eml = New MailMessage With {
        .From = "atneostthaecrcount@gmail.com",
        .[To] = "atneostthaecrcount@gmail.com",
        .Subject = "Test subject",
        .Body = "Test Body"
    }

' Encrypt the message
    Dim encryptedEml = eml.Encrypt(publicCert)
    Console.WriteLine(If(encryptedEml.IsEncrypted, "Its encrypted", "Its NOT encrypted"))
```

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Encrypt(X509Certificate2[]) {#encrypt_1}

Создает копию сообщения, зашифрованную для нескольких получателей (S/MIME).

```csharp
public virtual MailMessage Encrypt(X509Certificate2[] certificates)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификаты | X509Certificate2[] | Сертификаты получателей. |

### Возвращаемое значение

Зашифрованное сообщение.

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


