---
title: "ExchangeClient.Restore"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Восстанавливает папки Exchange из указанного файла личного хранилища."
type: docs
weight: 350
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/restore/
---
## Restore(string, RestoreOptions) {#restore_5}

Восстанавливает папки Exchange из указанного файла личного хранилища.

```csharp
public void Restore(string fileName, RestoreOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу личного хранилища. |
| options | RestoreOptions | Параметры восстановления. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *fileName* не указано. |

### См. также

* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(Stream, RestoreOptions) {#restore_3}

Восстанавливает папки Exchange из указанного личного хранилища.

```csharp
public void Restore(Stream stream, RestoreOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, содержащий личное хранилище. |
| options | RestoreOptions | Параметры восстановления. |

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Поток *stream* не поддерживает чтение. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *stream* равно `null`. |

### См. также

* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(PersonalStorage, RestoreOptions) {#restore_1}

Восстанавливает папки Exchange из указанного личного хранилища.

```csharp
public void Restore(PersonalStorage pst, RestoreOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | PersonalStorage | Персональное хранилище, содержащее резервные копии папок imap. |
| options | RestoreOptions | Параметры восстановления. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* равен `null`. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(string, ExchangeFolderInfoCollection, RestoreOptions) {#restore_4}

Восстанавливает указанные папки Exchange из указанного файла личного хранилища.

```csharp
public void Restore(string fileName, ExchangeFolderInfoCollection folders, RestoreOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу личного хранилища. |
| папки | ExchangeFolderInfoCollection | Папки для восстановления. |
| options | RestoreOptions | Параметры восстановления. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *fileName* не указано. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* равен `null`. |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(Stream, ExchangeFolderInfoCollection, RestoreOptions) {#restore_2}

Восстанавливает указанные папки Exchange из данного личного хранилища.

```csharp
public void Restore(Stream stream, ExchangeFolderInfoCollection folders, RestoreOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, содержащий личное хранилище. |
| папки | ExchangeFolderInfoCollection | Папки для восстановления. |
| options | RestoreOptions | Параметры восстановления. |

### Исключения

| исключение | условие |
| --- | --- |
| NotSupportedException | Поток *stream* не поддерживает чтение. |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *stream* или *folders* равен `null`. |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## Restore(PersonalStorage, ExchangeFolderInfoCollection, RestoreOptions) {#restore}

Восстанавливает указанные папки Exchange из данного личного хранилища.

```csharp
public void Restore(PersonalStorage pst, ExchangeFolderInfoCollection folders, 
    RestoreOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| pst | PersonalStorage | Личное хранилище, содержащее резервные копии папок Exchange. |
| папки | ExchangeFolderInfoCollection | Папки для восстановления. |
| options | RestoreOptions | Параметры восстановления. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *pst* или *folders* равен `null`. |

### См. также

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* enum [RestoreOptions](../../../aspose.email.storage.pst/restoreoptions/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


