---
title: "MailMessage.DKIMSign"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Подписывает это сообщение с помощью подписи DKIM (DomainKeys Identified Mail)"
type: docs
weight: 460
url: /ru/net/aspose.email/mailmessage/dkimsign/
---
## MailMessage.DKIMSign method

Подписывает это сообщение с помощью подписи DKIM (DomainKeys Identified Mail).

```csharp
public virtual MailMessage DKIMSign(RSACryptoServiceProvider rsa, DKIMSignatureInfo signatureInfo)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rsa | RSACryptoServiceProvider | Класс RSA, содержащий закрытый ключ, используемый для подписи. |
| signatureInfo | DKIMSignatureInfo | Информация о подписи DKIM. |

## Примеры

Следующий пример показывает, как подписывать электронные письма с помощью DKIM.

[C#]

```csharp
string privateKeyFile = "key2.pem";

var rsa = PemReader.GetPrivateKey(privateKeyFile);
var signInfo = new DKIMSignatureInfo("test", "some_email.com");
signInfo.Headers.Add("From");
signInfo.Headers.Add("Subject");

var mailMessage = new MailMessage("useremail@gmail.com", "test@gmail.com")
{
    Subject = "Signed DKIM message text body",
    Body = "This is a text body signed DKIM message"
};

var signedMsg = mailMessage.DKIMSign(rsa, signInfo);
```

[Visual Basic]

```csharp
Dim privateKeyFile As String = "key2.pem"

Dim rsa = PemReader.GetPrivateKey(privateKeyFile)
Dim signInfo = New DKIMSignatureInfo("test", "some_email.com")
signInfo.Headers.Add("From")
signInfo.Headers.Add("Subject")

Dim mailMessage = New MailMessage("useremail@gmail.com", "test@gmail.com") With {
    .Subject = "Signed DKIM message text body",
    .Body = "This is a text body signed DKIM message"
}

Dim signedMsg = mailMessage.DKIMSign(rsa, signInfo)
```

### См. также

* class [DKIMSignatureInfo](../../../aspose.email.dkim/dkimsignatureinfo/)
* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


