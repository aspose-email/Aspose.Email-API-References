---
title: "VCardContact.LoadAsMultiple"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardContact. Считывает каждый контакт из потока, содержащего несколько контактов"
type: docs
weight: 170
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultiple/
---
## LoadAsMultiple(Stream) {#loadasmultiple}

Считывает каждый контакт из потока, содержащего несколько контактов.

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Контакты, считанные из потока, в том порядке, в котором они в нём находятся.

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(Stream, VCardLoadOptions) {#loadasmultiple_1}

Считывает каждый контакт из потока, содержащего несколько контактов, с заданными параметрами.

```csharp
public static List<VCardContact> LoadAsMultiple(Stream stream, VCardLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | VCardLoadOptions | Параметры, которые управляют тем, как считываются контакты. |

### Возвращаемое значение

Контакты, считанные из потока, в том порядке, в котором они в нём находятся.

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

## LoadAsMultiple(string) {#loadasmultiple_2}

Считывает каждый контакт из файла vCard, содержащего несколько контактов.

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |

### Возвращаемое значение

Контакты, считанные из файла, в том порядке, в котором они в нём находятся.

## Примеры

[C#]

```csharp
foreach (VCardContact contact in VCardContact.LoadAsMultiple("contacts.vcf"))
{
    Console.WriteLine(contact.IdentificationInfo.DisplayName);
}
```

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultiple(string, VCardLoadOptions) {#loadasmultiple_3}

Считывает каждый контакт из файла vCard, содержащего несколько контактов, с заданными параметрами.

```csharp
public static List<VCardContact> LoadAsMultiple(string filePath, VCardLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |
| options | VCardLoadOptions | Параметры, которые управляют тем, как считываются контакты. |

### Возвращаемое значение

Контакты, считанные из файла, в том порядке, в котором они в нём находятся.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


