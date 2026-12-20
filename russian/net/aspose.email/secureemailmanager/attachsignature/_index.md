---
title: "SecureEmailManager.AttachSignature"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод SecureEmailManager. Создаёт подписанную копию сообщения S/MIME."
type: docs
weight: 20
url: /ru/net/aspose.email/secureemailmanager/attachsignature/
---
## AttachSignature(MailMessage, X509Certificate2) {#attachsignature_2}

Создаёт подписанную копию сообщения (S/MIME).

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, X509Certificate2 certificate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | MailMessage | Сертификат с закрытым ключом, которым будет выполнена подпись. |
| msg | X509Certificate2 | Сообщение для подписи. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, X509Certificate2) {#attachsignature_6}

Создаёт подписанную копию сообщения (S/MIME).

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, X509Certificate2 certificate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| сертификат | MapiMessage | Сертификат с закрытым ключом, которым будет выполнена подпись. |
| msg | X509Certificate2 | Сообщение для подписи. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MailMessage, CmsSigner) {#attachsignature}

Создаёт подписанную копию сообщения (S/MIME).

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, CmsSigner signer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для подписи. |
| подписант | CmsSigner | Подписант, со своим сертификатом и параметрами. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MailMessage](../../mailmessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, CmsSigner) {#attachsignature_4}

Создаёт подписанную копию сообщения (S/MIME).

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, CmsSigner signer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MapiMessage | Сообщение для подписи. |
| подписант | CmsSigner | Подписант, со своим сертификатом и параметрами. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MailMessage, X509Certificate2, SignatureOptions) {#attachsignature_3}

Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами.

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, X509Certificate2 certificate, 
    SignatureOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для подписи. |
| сертификат | X509Certificate2 | Сертификат с закрытым ключом, которым будет выполнена подпись. |
| options | SignatureOptions | Параметры подписи, например, является ли она отдельной. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MailMessage](../../mailmessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, X509Certificate2, SignatureOptions) {#attachsignature_7}

Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами.

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, X509Certificate2 certificate, 
    SignatureOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MapiMessage | Сообщение для подписи. |
| сертификат | X509Certificate2 | Сертификат с закрытым ключом, которым будет выполнена подпись. |
| options | SignatureOptions | Параметры подписи, например, является ли она отдельной. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MailMessage, CmsSigner, SignatureOptions) {#attachsignature_1}

Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами.

```csharp
public virtual MailMessage AttachSignature(MailMessage msg, CmsSigner signer, 
    SignatureOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MailMessage | Сообщение для подписи. |
| подписант | CmsSigner | Подписант, со своим сертификатом и параметрами. |
| options | SignatureOptions | Параметры подписи, например, является ли она отдельной. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MailMessage](../../mailmessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)

---

## AttachSignature(MapiMessage, CmsSigner, SignatureOptions) {#attachsignature_5}

Создаёт подписанную копию сообщения (S/MIME) с указанными параметрами.

```csharp
public virtual MapiMessage AttachSignature(MapiMessage msg, CmsSigner signer, 
    SignatureOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg | MapiMessage | Сообщение для подписи. |
| подписант | CmsSigner | Подписант, со своим сертификатом и параметрами. |
| options | SignatureOptions | Параметры подписи, например, является ли она отдельной. |

### Возвращаемое значение

Подписанная копия сообщения.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [SignatureOptions](../../signatureoptions/)
* class [SecureEmailManager](../)
* namespace [Aspose.Email](../../secureemailmanager/)
* assembly [Aspose.Email](../../../)


