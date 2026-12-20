---
title: "VCardContact.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardContact. Считывает VCardContact из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0"
type: docs
weight: 20
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/load/
---
## Load(string) {#load_2}

Считывает [`VCardContact`](../) из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static VCardContact Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |

### Возвращаемое значение

Контакт, считанный из файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

## Замечания

Файл, содержащий несколько контактов, возвращает только первый; используйте [`LoadAsMultiple`](../loadasmultiple/) для чтения всех.

## Примеры

[C#]

```csharp
var contact = VCardContact.Load("john-doe.vcf");
```

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(string, VCardLoadOptions) {#load_3}

Считывает [`VCardContact`](../) из указанного файла vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static VCardContact Load(string filePath, VCardLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |
| options | VCardLoadOptions | Параметры, управляющие способом чтения контакта. |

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

---

## Load(Stream) {#load}

Считывает [`VCardContact`](../) из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static VCardContact Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Контакт, считанный из потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |

## Замечания

Поток, содержащий несколько контактов, возвращает только первый; используйте [`LoadAsMultiple`](../loadasmultiple/) для чтения всех.

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, VCardLoadOptions) {#load_1}

Считывает [`VCardContact`](../) из указанного потока, содержащего vCard. Поддерживаемые версии vCard: 2.1 и 3.0.

```csharp
public static VCardContact Load(Stream stream, VCardLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | VCardLoadOptions | Параметры, управляющие способом чтения контакта. |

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


