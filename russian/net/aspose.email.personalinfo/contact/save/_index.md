---
title: "Contact.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Contact. Сохраняет этот Contact в указанный поток в формате vCard. Поддерживаемая версия vCard — 2.1"
type: docs
weight: 400
url: /ru/net/aspose.email.personalinfo/contact/save/
---
## Save(Stream) {#save}

Сохраняет этот [`Contact`](../) в указанный поток в формате vCard. Поддерживаемая версия vCard — 2.1.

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

* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

Сохраняет этот [`Contact`](../) в файл vCard с параметрами по умолчанию. Поддерживаемая версия vCard — 2.1.

```csharp
public void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу vCard. Существующий файл будет перезаписан. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

## Примеры

[C#]

```csharp
contact.Save("john-doe.vcf");
```

### См. также

* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

Сохраняет этот [`Contact`](../) в файл, используя указанные параметры сохранения. Поддерживаемые параметры сохранения — [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/).

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к создаваемому файлу vCard. Существующий файл будет перезаписан. |
| saveOptions | ContactSaveOptions | Параметры, определяющие, как записывается контакт. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| ArgumentNullException | *saveOptions* равно `null`. |
| NotSupportedException | Указанные параметры сохранения не поддерживаются. |

### См. также

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

Сохраняет этот [`Contact`](../) в указанный файл в заданном формате, используя параметры по умолчанию. Поддерживаемый формат сохранения — vCard.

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
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

Сохраняет этот [`Contact`](../) в указанный поток в заданном формате, используя параметры по умолчанию.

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
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [ContactSaveFormat](../../../aspose.email.mapi/contactsaveformat/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

Сохраняет этот [`Contact`](../) в указанный поток, используя указанные параметры сохранения.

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
| NotSupportedException | Указанные параметры сохранения не поддерживаются. |

### См. также

* class [ContactSaveOptions](../../../aspose.email.mapi/contactsaveoptions/)
* class [Contact](../)
* namespace [Aspose.Email.PersonalInfo](../../contact/)
* assembly [Aspose.Email](../../../)


