---
title: "MapiMessage.Decrypt"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiMessage. Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов."
type: docs
weight: 370
url: /ru/net/aspose.email.mapi/mapimessage/decrypt/
---
## Decrypt() {#decrypt}

Расшифровывает сообщение с помощью сертификата, найденного в хранилище сертификатов.

```csharp
public MapiMessage Decrypt()
```

### Возвращаемое значение

Расшифрованное сообщение.

## Замечания

Сертификат и его закрытый ключ ищутся в личных (My) хранилищах текущего пользователя и компьютера.

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Decrypt(X509Certificate2) {#decrypt_1}

Расшифровывает сообщение с использованием указанного сертификата.

```csharp
public MapiMessage Decrypt(X509Certificate2 certificate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | X509Certificate2 | Сертификат с закрытым ключом, используемый для расшифровки. |

### Возвращаемое значение

Расшифрованное сообщение.

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


