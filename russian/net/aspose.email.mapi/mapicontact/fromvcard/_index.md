---
title: "MapiContact.FromVCard"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Загружает контакт из файла vCard. Поддерживаются версии vCard 2.1 и 3.0."
type: docs
weight: 20
url: /ru/net/aspose.email.mapi/mapicontact/fromvcard/
---
## FromVCard(string) {#fromvcard_3}

Загружает контакт из файла vCard. Поддерживаются версии vCard 2.1 и 3.0.

```csharp
public static MapiContact FromVCard(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard. |

### Возвращаемое значение

Загруженный контакт.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(string, VCardLoadOptions) {#fromvcard_4}

Загружает контакт из файла vCard. Поддерживаются версии vCard 2.1 и 3.0.

```csharp
public static MapiContact FromVCard(string filePath, VCardLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard. |
| options | VCardLoadOptions | Параметры загрузки vCard. |

### Возвращаемое значение

Загруженный контакт.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(Stream) {#fromvcard}

Загружает контакт из потока, содержащего vCard. Поддерживаются версии vCard 2.1 и 3.0.

```csharp
public static MapiContact FromVCard(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Загруженный контакт.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## FromVCard(Stream, VCardLoadOptions) {#fromvcard_1}

Загружает контакт из потока, содержащего vCard. Поддерживаются версии vCard 2.1 и 3.0.

```csharp
public static MapiContact FromVCard(Stream stream, VCardLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | VCardLoadOptions | Параметры загрузки vCard. |

### Возвращаемое значение

Загруженный контакт.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

### См. также

* class [VCardLoadOptions](../../../aspose.email.personalinfo.vcard/vcardloadoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


