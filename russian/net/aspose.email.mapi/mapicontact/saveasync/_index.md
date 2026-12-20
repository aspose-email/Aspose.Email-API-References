---
title: "MapiContact.SaveAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Сохраняет этот MapiContact в файл vCard с параметрами по умолчанию асинхронно. Поддерживаемая версия vCard — 2.1"
type: docs
weight: 170
url: /ru/net/aspose.email.mapi/mapicontact/saveasync/
---
## SaveAsync(string, CancellationToken) {#saveasync_5}

Сохраняет этот [`MapiContact`](../) в файл vCard с параметрами по умолчанию асинхронно. Поддерживаемая версия vCard — 2.1

```csharp
public Task SaveAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла vCard |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, ContactSaveFormat, CancellationToken) {#saveasync_3}

Сохраняет этот [`MapiContact`](../) в указанный файл в формате, используя параметры по умолчанию, асинхронно. Поддерживаемый формат сохранения — vCard.

```csharp
public Task SaveAsync(string filePath, ContactSaveFormat saveFormat, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла vCard |
| saveFormat | ContactSaveFormat | Формат сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |
| NotSupportedException | указанный формат не поддерживается |

### См. также

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(string, ContactSaveOptions, CancellationToken) {#saveasync_4}

Сохраняет этот [`MapiContact`](../) в файл, используя указанные параметры сохранения, асинхронно. Поддерживаемые параметры сохранения — [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)

```csharp
public Task SaveAsync(string filePath, ContactSaveOptions saveOptions, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла vCard |
| saveOptions | ContactSaveOptions | Параметры сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |
| ArgumentNullException | *saveOptions* равен `null` |
| NotSupportedException | Некоторая опция сохранения не поддерживается |

### См. также

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, ContactSaveFormat, CancellationToken) {#saveasync}

Сохраняет этот [`MapiContact`](../) в указанный поток в формате vCard асинхронно. Поддерживаемая версия vCard — 2.1

```csharp
public Task SaveAsync(Stream stream, ContactSaveFormat saveFormat, 
    CancellationToken token = default)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для сохранения |
| token | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | *stream* не поддерживает запись |

### См. также

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, ContactSaveOptions, CancellationToken) {#saveasync_1}

Сохраняет этот [`MapiContact`](../) в указанный поток, используя указанные параметры сохранения, асинхронно. Поддерживаемые параметры сохранения — [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/)

```csharp
public Task SaveAsync(Stream stream, ContactSaveOptions saveOptions, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения |
| saveOptions | ContactSaveOptions | Параметры сохранения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* или *saveOptions* равен `null` |
| NotSupportedException | *stream* не поддерживает запись |
| ArgumentException | некорректный *saveOptions* |
| NotSupportedException | Некоторая опция сохранения не поддерживается |

### См. также

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## SaveAsync(Stream, CancellationToken) {#saveasync_2}

Сохраняет этот [`MapiContact`](../) в указанный поток асинхронно. Поддерживаемый формат сохранения — vCard.

```csharp
public Task SaveAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для сохранения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


