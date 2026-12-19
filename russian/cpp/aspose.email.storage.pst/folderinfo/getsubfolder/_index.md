---
title: "Aspose::Email::Storage::Pst::FolderInfo::GetSubFolder метод"
linktitle: "GetSubFolder"
articleTitle: "GetSubFolder"
second_title: "Aspose.Email for C++"
description: "Получить подпапку."
type: docs
weight: 310
url: /ru/cpp/aspose.email.storage.pst/folderinfo/getsubfolder/
---

## GetSubFolder (1 of 3) {#getsubfolder_1}

Получить подпапку.

**Returns:** A FolderInfo object.

```cpp
GetSubFolder(System::String name)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя подпапки. |

---

## GetSubFolder (2 of 3) {#getsubfolder_2}

Получает подпапку.

**Returns:** A FolderInfo object.

```cpp
GetSubFolder(System::String name, bool ignoreCase)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя подпапки. |
| ignoreCase | Указывает, что поиск должен игнорировать регистр при сопоставлении имени папки. |

---

## GetSubFolder (3 of 3) {#getsubfolder_3}

Получает подпапку с указанным именем из текущей папки.

**Returns:** The FolderInfo representing the retrieved subfolder, or null if the subfolder is not found.

```cpp
GetSubFolder(System::String name, bool ignoreCase, bool handlePathSeparator)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя подпапки для получения. |
| ignoreCase | Указывает, следует ли выполнять поиск без учёта регистра для папок с заданным именем. |
| handlePathSeparator | Указывает, следует ли рассматривать указанное имя папки как путь, если оно содержит обратные слеши. |

