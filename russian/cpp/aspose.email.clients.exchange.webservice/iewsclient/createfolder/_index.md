---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::CreateFolder метод"
linktitle: "CreateFolder"
articleTitle: "CreateFolder"
second_title: "Aspose.Email for C++"
description: "Получить указанную встречу с сервера."
type: docs
weight: 160
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/createfolder/
---

## CreateFolder (1 of 6) {#createfolder_1}

Получить указанную встречу с сервера.

**Returns:** A fetched Appointment .

```cpp
CreateFolder(System::String name)
```

| Параметр | Описание |
| --- | --- |
| appointmentUri | URI встречи, который необходимо получить. |

---

## CreateFolder (2 of 6) {#createfolder_2}

Создаёт новую папку в корневой папке.

**Returns:** Returns folder information

```cpp
CreateFolder(System::String name, ExchangeFolderType folderType)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя новой папки |
| folderType | Тип папки |

---

## CreateFolder (3 of 6) {#createfolder_3}

Создаёт новую папку с указанным именем в указанной родительской папке.

**Returns:** virtual System::SharedPtr < ExchangeFolderInfo > Aspose::Email::Clients::Exchange::WebService::

```cpp
CreateFolder(System::String parentFolderUri, System::String name)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки. |
| имя | Имя папки, которую нужно создать. |

---

## CreateFolder (4 of 6) {#createfolder_4}

Создаёт новую папку

**Returns:** Returns folder information

```cpp
CreateFolder(System::String parentFolderUri, System::String name, ExchangeFolderType folderType)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки |
| имя | Имя новой папки |
| folderType | Тип папки |

---

## CreateFolder (5 of 6) {#createfolder_5}

Создаёт новую папку

**Returns:** Returns folder information

```cpp
CreateFolder(System::String parentFolderUri, System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки |
| имя | Имя новой папки |
| разрешения | Разрешение на новую папку |

---

## CreateFolder (6 of 6) {#createfolder_6}

Создаёт новую папку

**Returns:** Returns folder information

```cpp
CreateFolder(System::String parentFolderUri, System::String name, System::SharedPtr < ExchangeFolderPermissionCollection > permissions, System::String folderClass)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительской папки |
| имя | Имя новой папки |
| разрешения | Разрешение на новую папку |
| folderClass | Класс новой папки |

