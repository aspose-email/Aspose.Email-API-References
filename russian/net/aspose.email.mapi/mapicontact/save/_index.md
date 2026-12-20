---
title: "MapiContact.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Сохраняет контакт в файл vCard 2.1"
type: docs
weight: 160
url: /ru/net/aspose.email.mapi/mapicontact/save/
---
## Save(string) {#save_3}

Сохраняет контакт в файл vCard 2.1.

```csharp
public void Save(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveFormat) {#save_4}

Сохраняет контакт в файл в указанном формате с параметрами по умолчанию.

```csharp
public void Save(string filePath, ContactSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |
| saveFormat | ContactSaveFormat | Формат: vCard (по умолчанию), WebDAV или MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(string, ContactSaveOptions) {#save_5}

Сохраняет контакт в файл с указанными параметрами.

```csharp
public void Save(string filePath, ContactSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу для записи. |
| saveOptions | ContactSaveOptions | Параметры; их класс выбирает формат: [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/), [`WebDavContactSaveOptions`](../../webdavcontactsaveoptions/) или [`MapiContactSaveOptions`](../../mapicontactsaveoptions/). |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или пуст. |
| ArgumentNullException | *saveOptions* равно `null`. |
| NotSupportedException | Версия vCard в *saveOptions* не поддерживается. |

### См. также

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream) {#save}

Сохраняет контакт в поток в формате vCard 2.1.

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

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveFormat) {#save_1}

Сохраняет контакт в поток в указанном формате с параметрами по умолчанию.

```csharp
public void Save(Stream stream, ContactSaveFormat saveFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveFormat | ContactSaveFormat | Формат: vCard (по умолчанию), WebDAV или MSG. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |
| NotSupportedException | *saveFormat* не поддерживается. |

### См. также

* enum [ContactSaveFormat](../../contactsaveformat/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, ContactSaveOptions) {#save_2}

Сохраняет контакт в поток с указанными параметрами.

```csharp
public void Save(Stream stream, ContactSaveOptions saveOptions)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| saveOptions | ContactSaveOptions | Параметры; их класс выбирает формат: [`VCardSaveOptions`](../../../aspose.email.personalinfo.vcard/vcardsaveoptions/), [`WebDavContactSaveOptions`](../../webdavcontactsaveoptions/) или [`MapiContactSaveOptions`](../../mapicontactsaveoptions/). |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* или *saveOptions* равно `null`. |
| NotSupportedException | *stream* не поддерживает запись. |
| ArgumentException | Формат *saveOptions* не соответствует его классу. |
| NotSupportedException | Версия vCard в *saveOptions* не поддерживается. |

### См. также

* class [ContactSaveOptions](../../contactsaveoptions/)
* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


