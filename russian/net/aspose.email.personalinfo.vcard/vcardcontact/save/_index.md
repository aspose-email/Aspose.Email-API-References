---
title: "VCardContact.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод VCardContact. Сохраняет этот VCardContact в файл vCard с параметрами по умолчанию. Поддерживаемая версия vCard — 2.1"
type: docs
weight: 150
url: /ru/net/aspose.email.personalinfo.vcard/vcardcontact/save/
---
## Save(string) {#save_3}

Сохраняет этот [`VCardContact`](../) в файл vCard с параметрами по умолчанию. Поддерживаемая версия vCard — 2.1.

```csharp
public void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

## Замечания

Используйте `Save` с [`VCardSaveOptions`](../../vcardsaveoptions/), чтобы записать другую версию формата.

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

Сохраняет этот [`VCardContact`](../) в указанный файл в заданном формате, используя параметры по умолчанию. Поддерживаемый формат сохранения — vCard.

```csharp
public void Save(string filePath, ContactSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |
| saveFormat | ContactSaveFormat | Формат, в котором сохраняется контакт. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

Сохраняет этот [`VCardContact`](../) в файл, используя указанные параметры сохранения. Поддерживаемые параметры сохранения — [`VCardSaveOptions`](../../vcardsaveoptions/).

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу. Существующий файл будет перезаписан. |
| saveOptions | ContactSaveOptions | Параметры, определяющие, как записывается контакт. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| ArgumentNullException | *saveOptions* равно `null`. |
| NotSupportedException | Указанные параметры сохранения не поддерживаются. |

## Примеры

[C#]

```csharp
contact.Save("john-doe.vcf", new VCardSaveOptions(VCardVersion.V40));
```

### См. также

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет этот [`VCardContact`](../) в указанный поток в формате vCard. Поддерживаемая версия vCard — 2.1.

```csharp
public void Save(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |

### См. также

* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

Сохраняет этот [`VCardContact`](../) в указанный поток в заданном формате, используя параметры по умолчанию. Поддерживаемый формат сохранения — vCard.

```csharp
public void Save(Stream stream, ContactSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveFormat | ContactSaveFormat | Формат, в котором сохраняется контакт. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись, либо *saveFormat* не является поддерживаемым форматом. |

### См. также

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

Сохраняет этот [`VCardContact`](../) в указанный поток, используя указанные параметры сохранения. Поддерживаемые параметры сохранения — [`VCardSaveOptions`](../../vcardsaveoptions/).

```csharp
public void Save(Stream stream, ContactSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveOptions | ContactSaveOptions | Параметры, определяющие, как записывается контакт. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* или *saveOptions* равно `null`. |
| ArgumentException | *saveOptions* недействителен. |
| NotSupportedException | *stream* не поддерживает запись, либо указанные параметры сохранения не поддерживаются. |

### См. также

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [VCardContact](../)
* namespace [Aspose.Email.PersonalInfo.VCard](../../vcardcontact/)
* assembly [Aspose.Email](../../../)


