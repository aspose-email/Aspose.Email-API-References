---
title: "MapiContact.FromVCardAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Асинхронно читает MapiContact из указанного vCard файла. Поддерживаемые версии vCard: 2.1 и 3.0"
type: docs
weight: 190
url: /ru/net/aspose.email.mapi/mapicontact/fromvcardasync/
---
## FromVCardAsync(string, CancellationToken) {#fromvcardasync_5}

Читает [`MapiContact`](../) из указанного vCard файла асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(string filePath, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла для чтения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Прочитанный [`MapiContact`](../)

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCardAsync(string, VCardLoadOptions, CancellationToken) {#fromvcardasync_3}

Читает [`MapiContact`](../) из указанного vCard файла асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(string filePath, VCardLoadOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Имя файла для чтения |
| options | VCardLoadOptions | Дополнительные параметры при загрузке VCardContact |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Прочитанный [`MapiContact`](../)

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty` |

### См. также

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCardAsync(Stream, CancellationToken) {#fromvcardasync_2}

Читает [`MapiContact`](../) из указанного потока, содержащего vCard, асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(Stream stream, CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Прочитанный [`MapiContact`](../)

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | *stream* не поддерживает чтение |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCardAsync(Stream, VCardLoadOptions, CancellationToken) {#fromvcardasync}

Читает [`MapiContact`](../) из указанного потока, содержащего vCard, асинхронно. Поддерживаемые версии vCard: 2.1 и 3.0

```csharp
public static Task<MapiContact> FromVCardAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения |
| options | VCardLoadOptions | Дополнительные параметры при загрузке VCardContact |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Прочитанный [`MapiContact`](../)

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | *stream* не поддерживает чтение |

### См. также

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


