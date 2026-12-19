---
title: "Aspose::Email::Storage::Pst::FolderInfo::MergeWith метод"
linktitle: "MergeWith"
articleTitle: "MergeWith"
second_title: "Aspose.Email for C++"
description: "Объединяет папку с папкой из другого pst."
type: docs
weight: 340
url: /ru/cpp/aspose.email.storage.pst/folderinfo/mergewith/
---

## MergeWith (1 of 2) {#mergewith_1}

Объединяет папку с папкой из другого pst.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
MergeWith(System::SharedPtr < FolderInfo > sourceFolder)
```

| Параметр | Описание |
| --- | --- |
| sourceFolder | Исходная папка. |

---

## MergeWith (2 of 2) {#mergewith_2}

Объединяет папку с папкой из другого pst. Событие OnItemMoved вызывается для обоих сообщений и каталогов.

**Returns:** void Aspose::Email::Storage::Pst::

```cpp
MergeWith(System::SharedPtr < FolderInfo > sourceFolder, bool recursiveHandler)
```

| Параметр | Описание |
| --- | --- |
| sourceFolder | Исходная папка. |
| recursiveHandler | Если true, событие OnItemMoved будет вызвано для всех сообщений, включая сообщения в подпапках, иначе OnItemMoved будет вызвано только для сообщений в текущем каталоге. |

