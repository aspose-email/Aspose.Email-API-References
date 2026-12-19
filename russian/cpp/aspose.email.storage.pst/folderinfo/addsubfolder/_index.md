---
title: "Метод Aspose::Email::Storage::Pst::FolderInfo::AddSubFolder"
linktitle: "AddSubFolder"
articleTitle: "AddSubFolder"
second_title: "Aspose.Email for C++"
description: "Добавляет новую подпапку."
type: docs
weight: 50
url: /ru/cpp/aspose.email.storage.pst/folderinfo/addsubfolder/
---

## AddSubFolder (1 of 4) {#addsubfolder_1}

Добавляет новую подпапку.

**Returns:** The new sub-folder.

```cpp
AddSubFolder(System::String name)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя подпапки. |

---

## AddSubFolder (2 of 4) {#addsubfolder_2}

Добавляет новую подпапку.

**Returns:** The new sub-folder.

```cpp
AddSubFolder(System::String name, bool createHierarchy)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя подпапки. |
| createHierarchy | Если установлено в true, можно создать иерархию папок, используя строковую нотацию. Обратный слеш ('\\') используется в качестве разделителя пути. |

---

## AddSubFolder (3 of 4) {#addsubfolder_3}

Добавляет подпапку с указанным именем в текущую папку, используя предоставленные параметры создания.

**Returns:** The FolderInfo representing the added subfolder.

```cpp
AddSubFolder(System::String name, System::SharedPtr < FolderCreationOptions > creationOptions)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя добавляемой подпапки. |
| creationOptions | Параметры создания подпапки. |

---

## AddSubFolder (4 of 4) {#addsubfolder_4}

Добавляет новую подпапку.

**Returns:** The new subfolder.

```cpp
AddSubFolder(System::String name, System::String containerClass)
```

| Параметр | Описание |
| --- | --- |
| имя | Имя подпапки. |
| containerClass | Контейнерный класс объекта sub-Folder. |

