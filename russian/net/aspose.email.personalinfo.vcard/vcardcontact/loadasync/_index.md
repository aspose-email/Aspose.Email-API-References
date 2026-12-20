---
title: "VCardContact.LoadAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardContact. Считывает VCardContact из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0."
type: docs
weight: 190
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/loadasync/
---
## LoadAsync(Stream, CancellationToken) {#loadasync_1}

Считывает [`VCardContact`](../) из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static Task<VCardContact> LoadAsync(Stream stream, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Контакт, считанный из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, CancellationToken) {#loadasync_3}

Считывает [`VCardContact`](../) из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static Task<VCardContact> LoadAsync(string filePath, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Контакт, считанный из файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(Stream, VCardLoadOptions, CancellationToken) {#loadasync}

Считывает [`VCardContact`](../) из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static Task<VCardContact> LoadAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | VCardLoadOptions | Параметры, управляющие способом чтения контакта. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Контакт, считанный из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

### См. также

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsync(string, VCardLoadOptions, CancellationToken) {#loadasync_2}

Считывает [`VCardContact`](../) из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static Task<VCardContact> LoadAsync(string filePath, VCardLoadOptions options, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |
| options | VCardLoadOptions | Параметры, управляющие способом чтения контакта. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Контакт, считанный из файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


