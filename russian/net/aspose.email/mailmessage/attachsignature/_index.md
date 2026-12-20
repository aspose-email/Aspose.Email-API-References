---
title: "MailMessage.AttachSignature"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Создаёт подписанную копию сообщения S/MIME. Копия только для чтения."
type: docs
weight: 400
url: /ru/net/aspose.email/mailmessage/attachsignature/
---
## AttachSignature(X509Certificate2, bool) {#attachsignature_3}

Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения.

```csharp
public virtual MailMessage AttachSignature(X509Certificate2 certificate, bool detached)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | X509Certificate2 | Сертификат с закрытым ключом, которым будет выполнена подпись. |
| отсоединённый | Boolean | `true` — создать отсоединённую подпись (`multipart/signed`), которую могут читать клиенты, не поддерживающие S/MIME; `false` (по умолчанию) — вложить сообщение в подпись. |

### Возвращаемое значение

Подписанная, только для чтения копия сообщения.

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(CmsSigner, bool) {#attachsignature_1}

Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения.

```csharp
public virtual MailMessage AttachSignature(CmsSigner signer, bool detached)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| подписант | CmsSigner | Подписант, со своим сертификатом и параметрами. |
| отсоединённый | Boolean | `true` — создать отсоединённую подпись (`multipart/signed`), которую могут читать клиенты, не поддерживающие S/MIME; `false` (по умолчанию) — вложить сообщение в подпись. |

### Возвращаемое значение

Подписанная, только для чтения копия сообщения.

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(X509Certificate2) {#attachsignature_2}

Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения.

```csharp
public virtual MailMessage AttachSignature(X509Certificate2 certificate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | X509Certificate2 | Сертификат с закрытым ключом, которым будет выполнена подпись. |

### Возвращаемое значение

Подписанная, только для чтения копия сообщения.

## Примеры

В следующем примере показано, как прикрепить сертификат с помощью метода AttachSignature.

[C#]

```csharp
var privateCertFile = "MartinCertificate.pfx";
var privateCert = new X509Certificate2(privateCertFile, "anothertestaccount");
var msg = new MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE", "body:Test Body of signed message by AE");
var signed = msg.AttachSignature(privateCert, true);
```

[Visual Basic]

```csharp
Dim privateCertFile = "MartinCertificate.pfx"
Dim privateCert = New X509Certificate2(privateCertFile, "anothertestaccount")
Dim msg = New MailMessage("user@domain.com", "receiver@domain.com", "subject:Signed message only by AE", "body:Test Body of signed message by AE")
Dim signed = msg.AttachSignature(privateCert, True)
```

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(CmsSigner) {#attachsignature}

Создает подписанную копию сообщения (S/MIME). Копия доступна только для чтения.

```csharp
public virtual MailMessage AttachSignature(CmsSigner signer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| подписант | CmsSigner | Подписант, со своим сертификатом и параметрами. |

### Возвращаемое значение

Подписанная, только для чтения копия сообщения.

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


