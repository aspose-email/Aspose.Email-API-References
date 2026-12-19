---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::SyncFolder метод"
linktitle: "SyncFolder"
articleTitle: "SyncFolder"
second_title: "Aspose.Email for C++"
description: "Получает изменения элементов в указанной папке."
type: docs
weight: 1490
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/syncfolder/
---

## SyncFolder (1 of 5) {#syncfolder_1}

Получает изменения элементов в указанной папке.

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::SharedPtr < SyncState > syncState)
```

| Параметр | Описание |
| --- | --- |
| syncState | Состояние синхронизации. |

---

## SyncFolder (2 of 5) {#syncfolder_2}

Получает изменения элементов и подпапок в указанной папке.

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки |

---

## SyncFolder (3 of 5) {#syncfolder_3}

Получает изменения элементов и подпапок в указанной папке.

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri, SyncFolderType syncType)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки |
| syncType | Тип синхронизации папки |

---

## SyncFolder (4 of 5) {#syncfolder_4}

Получает изменения элементов в указанной папке.

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri, System::String syncState)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки |
| syncState | Необязательное состояние синхронизации. Должно быть null при первой синхронизации. |

---

## SyncFolder (5 of 5) {#syncfolder_5}

Получает изменения элементов в указанной папке.

**Returns:** Returns result of SyncFolder operation.

```cpp
SyncFolder(System::String folderUri, System::String syncState, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> ignoreList)
```

| Параметр | Описание |
| --- | --- |
| folderUri | URI папки |
| syncState | Необязательное состояние синхронизации. Должно быть null при первой синхронизации. |
| ignoreList | Необязательный список URI элементов, которые следует игнорировать. |

