---
title: "VCardContact.LoadAsMultipleAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardContact. Читает каждый контакт vCard‑файла, содержащего несколько контактов"
type: docs
weight: 180
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/loadasmultipleasync/
---
## LoadAsMultipleAsync(string, VCardLoadOptions, CancellationToken) {#loadasmultipleasync_1}

Считывает каждый контакт из файла vCard, содержащего несколько контактов.

```csharp
public static Task<List<VCardContact>> LoadAsMultipleAsync(string filePath, 
    VCardLoadOptions options, CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу vCard для чтения. |
| options | VCardLoadOptions | Параметры, которые управляют тем, как считываются контакты. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Контакты, считанные из файла, в том порядке, в котором они в нём находятся.

### См. также

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## LoadAsMultipleAsync(Stream, VCardLoadOptions, CancellationToken) {#loadasmultipleasync}

Считывает каждый контакт из потока, содержащего несколько контактов.

```csharp
public static Task<List<VCardContact>> LoadAsMultipleAsync(Stream stream, VCardLoadOptions options, 
    CancellationToken token)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | VCardLoadOptions | Параметры, которые управляют тем, как считываются контакты. |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Контакты, считанные из потока, в том порядке, в котором они в нём находятся.

### См. также

* class [VCardLoadOptions](../../vcardloadoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


