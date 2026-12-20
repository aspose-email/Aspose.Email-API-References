---
title: "VCardContact.IsMultiContacts"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardContact. Проверяет, содержит ли указанный файл более одного контакта."
type: docs
weight: 160
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/ismulticontacts/
---
## IsMultiContacts(string) {#ismulticontacts_1}

Проверяет, содержит ли указанный файл более одного контакта.

```csharp
public static bool IsMultiContacts(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к проверяемому файлу vCard. |

### Возвращаемое значение

`true` если файл содержит несколько контактов; иначе `false`.

## Замечания

Используйте этот метод, чтобы выбрать между [`Load`](../load/) и [`LoadAsMultiple`](../loadasmultiple/).

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## IsMultiContacts(Stream) {#ismulticontacts}

Проверяет, содержит ли указанный поток более одного контакта.

```csharp
public static bool IsMultiContacts(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для проверки. |

### Возвращаемое значение

`true` если поток содержит несколько контактов; иначе `false`.

## Замечания

Позиция потока восстанавливается, чтобы её можно было прочитать позже.

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


