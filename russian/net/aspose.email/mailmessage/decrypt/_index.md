---
title: "MailMessage.Decrypt"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailMessage. Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов."
type: docs
weight: 440
url: /ru/net/aspose.email/mailmessage/decrypt/
---
## Decrypt() {#decrypt}

Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов.

```csharp
public virtual MailMessage Decrypt()
```

### Возвращаемое значение

Расшифрованное сообщение.

## Замечания

Сертификат и его закрытый ключ ищутся в личных (My) хранилищах текущего пользователя и компьютера.

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)

---

## Decrypt(X509Certificate2) {#decrypt_1}

Расшифровывает сообщение с использованием указанного сертификата.

```csharp
public virtual MailMessage Decrypt(X509Certificate2 certificate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | X509Certificate2 | Сертификат с закрытым ключом, используемый для расшифровки. |

### Возвращаемое значение

Расшифрованное сообщение.

### См. также

* class [MailMessage](../)
* namespace [Aspose.Email](../../mailmessage/)
* assembly [Aspose.Email](../../../)


