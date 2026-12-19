---
title: "Aspose::Email::Storage::MailStorageConverter::MboxToPst метод"
linktitle: "MboxToPst"
articleTitle: "MboxToPst"
second_title: "Aspose.Email for C++"
description: "Преобразует хранилище Mbox в PST."
type: docs
weight: 30
url: /ru/cpp/aspose.email.storage/mailstorageconverter/mboxtopst/
---

## MboxToPst (1 of 12) {#mboxtopst_1}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < Mbox::MboxStorageReader > mboxStorageReader, System::SharedPtr < Pst::PersonalStorage > pst, System::String pstFolderName, MailStorageConverter::MailHandler mailHandler)
```

| Параметр | Описание |
| --- | --- |
| mboxStorageReader | MboxStorageReader, представляющий читатель почтового хранилища на основе mbox. |
| pst | PersonalStorage, представляющий хранилище pst. |
| pstFolderName | Имя папки в корне pst, в которую будут добавляться сообщения Mbox. Если эта папка не существует, она будет создана. Если папка существует и не пуста, новые сообщения будут добавлены к существующим. |
| mailHandler | Делегат MailHandler вызывается для каждого сообщения, читаемого из Mbox. |

---

## MboxToPst (2 of 12) {#mboxtopst_2}

Преобразует хранилище Mbox в PST.

**Returns:** static void Aspose::Email::Storage::

```cpp
MboxToPst(System::SharedPtr < Mbox::MboxStorageReader > mboxStorageReader, System::SharedPtr < Pst::PersonalStorage > pst, System::String pstFolderName, System::SharedPtr < MboxToPstConversionOptions > options)
```

| Параметр | Описание |
| --- | --- |
| mboxStorageReader | MboxStorageReader, представляющий читатель почтового хранилища на основе mbox. |
| pst | PersonalStorage, представляющий хранилище pst. |
| pstFolderName | Имя папки в корне pst, в которую будут добавляться сообщения Mbox. Если эта папка не существует, она будет создана. Если папка существует и не пуста, новые сообщения будут добавлены к существующим. |
| options | Дополнительные параметры MboxToPstConversionOptions при конвертации из Mbox в PST |

---

## MboxToPst (3 of 12) {#mboxtopst_3}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::SharedPtr < System::IO::Stream > pstDataStream)
```

| Параметр | Описание |
| --- | --- |
| mboxrdDataStream | Stream, представляющий данные в формате Mbox. |
| pstDataStream | Stream, представляющий данные в формате Pst. |

---

## MboxToPst (4 of 12) {#mboxtopst_4}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::SharedPtr < System::IO::Stream > pstDataStream, MailStorageConverter::MailHandler mailHandler)
```

| Параметр | Описание |
| --- | --- |
| mboxrdDataStream | Stream, представляющий данные в формате Mbox. |
| pstDataStream | Stream, представляющий данные в формате Pst. |
| mailHandler | Делегат MailHandler вызывается для каждого сообщения, читаемого из Mbox. |

---

## MboxToPst (5 of 12) {#mboxtopst_5}

Преобразует хранилище Mbox в PST.

**Returns:** static System::SharedPtr < Pst::PersonalStorage > Aspose::Email::Storage::

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::SharedPtr < System::IO::Stream > pstDataStream, System::SharedPtr < MboxToPstConversionOptions > options)
```

| Параметр | Описание |
| --- | --- |
| mboxrdDataStream | Stream, представляющий данные в формате Mbox. |
| pstDataStream | Stream, представляющий данные в формате Pst. |
| options | Дополнительные параметры MboxToPstConversionOptions при конвертации из Mbox в PST |

---

## MboxToPst (6 of 12) {#mboxtopst_6}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::String pstFileName)
```

| Параметр | Описание |
| --- | --- |
| mboxrdDataStream | Stream, представляющий данные в формате Mbox. |
| pstFileName | Имя PST‑файла. |

---

## MboxToPst (7 of 12) {#mboxtopst_7}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::String pstFileName, MailStorageConverter::MailHandler mailHandler)
```

| Параметр | Описание |
| --- | --- |
| mboxrdDataStream | Stream, представляющий данные в формате Mbox. |
| pstFileName | Имя PST‑файла. |
| mailHandler | Делегат MailHandler вызывается для каждого сообщения, читаемого из Mbox. |

---

## MboxToPst (8 of 12) {#mboxtopst_8}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::SharedPtr < System::IO::Stream > pstDataStream)
```

| Параметр | Описание |
| --- | --- |
| mboxFileName | Имя файла Mbox. |
| pstDataStream | Stream, представляющий данные в формате Pst. |

---

## MboxToPst (9 of 12) {#mboxtopst_9}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::SharedPtr < System::IO::Stream > pstDataStream, MailStorageConverter::MailHandler mailHandler)
```

| Параметр | Описание |
| --- | --- |
| mboxFileName | Имя файла Mbox. |
| pstDataStream | Stream, представляющий данные в формате Pst. |
| mailHandler | Делегат MailHandler вызывается для каждого сообщения, читаемого из Mbox. |

---

## MboxToPst (10 of 12) {#mboxtopst_10}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::String pstFileName)
```

| Параметр | Описание |
| --- | --- |
| mboxFileName | Имя файла Mbox. |
| pstFileName | Имя PST‑файла. |

---

## MboxToPst (11 of 12) {#mboxtopst_11}

Преобразует хранилище Mbox в PST.

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::String pstFileName, MailStorageConverter::MailHandler mailHandler)
```

| Параметр | Описание |
| --- | --- |
| mboxFileName | Имя файла Mbox. |
| pstFileName | Имя PST‑файла. |
| mailHandler | Делегат MailHandler вызывается для каждого сообщения, читаемого из Mbox. |

---

## MboxToPst (12 of 12) {#mboxtopst_12}

Преобразует хранилище Mbox в PST.

**Returns:** static System::SharedPtr < Pst::PersonalStorage > Aspose::Email::Storage::

```cpp
MboxToPst(System::String mboxFileName, System::String pstFileName, System::SharedPtr < MboxToPstConversionOptions > options)
```

| Параметр | Описание |
| --- | --- |
| mboxFileName | Имя файла Mbox. |
| pstFileName | Имя PST‑файла. |
| options | Дополнительные параметры MboxToPstConversionOptions при конвертации из Mbox в PST |

