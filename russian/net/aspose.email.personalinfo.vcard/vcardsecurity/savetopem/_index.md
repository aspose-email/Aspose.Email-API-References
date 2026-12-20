---
title: "VCardSecurity.SaveToPEM"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardSecurity. Сохраняет ключ в файл в формате PEM"
type: docs
weight: 70
url: /ru/net/aspose.email.personalinfo.vcard/vcardsecurity/savetopem/
---
## SaveToPEM(string) {#savetopem_1}

Сохраняет ключ в файл в формате PEM.

```csharp
public void SaveToPEM(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| path | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | [`Encoding`](../encoding/) не является `TransferEncoding.Base64`, поэтому ключ нельзя записать как PEM. |

## Замечания

Ключ обёрнут в строки BEGIN CERTIFICATE и END CERTIFICATE, которые требуются в PEM.

### См. также

* class [VCardSecurity](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsecurity/)
* assembly [Aspose.Email](../../../)

---

## SaveToPEM(Stream) {#savetopem}

Сохраняет ключ в поток в формате PEM.

```csharp
public void SaveToPEM(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | [`Encoding`](../encoding/) не является `TransferEncoding.Base64`, поэтому ключ нельзя записать как PEM. |

### См. также

* class [VCardSecurity](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardsecurity/)
* assembly [Aspose.Email](../../../)


