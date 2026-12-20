---
title: "SecureEmailManager.CheckSignature"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SecureEmailManager. Проверяет подпись сообщения."
type: docs
weight: 30
url: /ru/net/aspose.email/secureemailmanager/checksignature/
---
## CheckSignature(MapiMessage) {#checksignature_3}

Проверяет подпись сообщения.

```csharp
public SmimeResult CheckSignature(MapiMessage msg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MapiMessage | Сообщение для проверки. |

### Возвращаемое значение

Результат проверки, включающий сертификаты подписи и шифрования.

### См. также

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MapiMessage, X509Certificate2) {#checksignature_4}

Проверяет подпись сообщения, при необходимости сначала расшифровывая его.

```csharp
public SmimeResult CheckSignature(MapiMessage msg, X509Certificate2 certificateForDecrypt)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MapiMessage | Сообщение для проверки. |
| certificateForDecrypt | X509Certificate2 | Сертификат для расшифровки сообщения, если оно зашифровано. |

### Возвращаемое значение

Результат проверки, включающий сертификаты подписи и шифрования.

### См. также

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MapiMessage, X509Certificate2, X509Store) {#checksignature_5}

Проверяет подпись сообщения, при необходимости сначала расшифровывая его.

```csharp
public SmimeResult CheckSignature(MapiMessage msg, X509Certificate2 certificateForDecrypt, 
    X509Store store)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MapiMessage | Сообщение для проверки. |
| certificateForDecrypt | X509Certificate2 | Сертификат для расшифровки сообщения, если оно зашифровано. |
| хранилище | X509Store | Хранилище для поиска сертификата расшифровки; `null` — хранилище текущего пользователя. |

### Возвращаемое значение

Результат проверки, включающий сертификаты подписи и шифрования.

### См. также

* class [SmimeResult](../../smimeresult/)
* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage) {#checksignature}

Проверяет подпись сообщения.

```csharp
public SmimeResult CheckSignature(MailMessage msg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для проверки. |

### Возвращаемое значение

Результат проверки, включающий сертификаты подписи и шифрования.

### См. также

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage, X509Certificate2) {#checksignature_1}

Проверяет подпись сообщения, при необходимости сначала расшифровывая его.

```csharp
public SmimeResult CheckSignature(MailMessage msg, X509Certificate2 certificateForDecrypt)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для проверки. |
| certificateForDecrypt | X509Certificate2 | Сертификат для расшифровки сообщения, если оно зашифровано. |

### Возвращаемое значение

Результат проверки, включающий сертификаты подписи и шифрования.

### См. также

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## CheckSignature(MailMessage, X509Certificate2, X509Store) {#checksignature_2}

Проверяет подпись сообщения, при необходимости сначала расшифровывая его.

```csharp
public SmimeResult CheckSignature(MailMessage msg, X509Certificate2 certificateForDecrypt, 
    X509Store store)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для проверки. |
| certificateForDecrypt | X509Certificate2 | Сертификат для расшифровки сообщения, если оно зашифровано. |
| хранилище | X509Store | Хранилище для поиска сертификата расшифровки; `null` — хранилище текущего пользователя. |

### Возвращаемое значение

Результат проверки, включающий сертификаты подписи и шифрования.

### См. также

* class [SmimeResult](../../smimeresult/)
* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)


