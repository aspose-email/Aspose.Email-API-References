---
title: "Aspose::Email::Storage::MailStorageConverter::MboxToPst 方法"
linktitle: "MboxToPst"
articleTitle: "MboxToPst"
second_title: "Aspose.Email for C++"
description: "将 Mbox 存储转换为 PST。"
type: docs
weight: 30
url: /zh/cpp/aspose.email.storage/mailstorageconverter/mboxtopst/
---

## MboxToPst (1 of 12) {#mboxtopst_1}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < Mbox::MboxStorageReader > mboxStorageReader, System::SharedPtr < Pst::PersonalStorage > pst, System::String pstFolderName, MailStorageConverter::MailHandler mailHandler)
```

| 参数 | 描述 |
| --- | --- |
| mboxStorageReader | 一个表示基于 mbox 的邮件存储读取器的 MboxStorageReader。 |
| pst | 一个表示 pst 存储的 PersonalStorage。 |
| pstFolderName | 文件夹名称，位于 pst 的根目录，用于添加 Mbox 消息。如果此文件夹不存在，将会创建。如果文件夹已存在且不为空，新消息将添加到已有的消息中。 |
| mailHandler | MailHandler 委托在从 Mbox 读取的每条消息时被调用。 |

---

## MboxToPst (2 of 12) {#mboxtopst_2}

将 Mbox 存储转换为 PST。

**Returns:** static void Aspose::Email::Storage::

```cpp
MboxToPst(System::SharedPtr < Mbox::MboxStorageReader > mboxStorageReader, System::SharedPtr < Pst::PersonalStorage > pst, System::String pstFolderName, System::SharedPtr < MboxToPstConversionOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| mboxStorageReader | 一个表示基于 mbox 的邮件存储读取器的 MboxStorageReader。 |
| pst | 一个表示 pst 存储的 PersonalStorage。 |
| pstFolderName | 文件夹名称，位于 pst 的根目录，用于添加 Mbox 消息。如果此文件夹不存在，将会创建。如果文件夹已存在且不为空，新消息将添加到已有的消息中。 |
| 选项 | 在从 Mbox 转换到 PST 时的 MboxToPstConversionOptions 附加选项。 |

---

## MboxToPst (3 of 12) {#mboxtopst_3}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::SharedPtr < System::IO::Stream > pstDataStream)
```

| 参数 | 描述 |
| --- | --- |
| mboxrdDataStream | 一个表示 Mbox 格式数据的 Stream。 |
| pstDataStream | 一个表示 Pst 格式数据的 Stream。 |

---

## MboxToPst (4 of 12) {#mboxtopst_4}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::SharedPtr < System::IO::Stream > pstDataStream, MailStorageConverter::MailHandler mailHandler)
```

| 参数 | 描述 |
| --- | --- |
| mboxrdDataStream | 一个表示 Mbox 格式数据的 Stream。 |
| pstDataStream | 一个表示 Pst 格式数据的 Stream。 |
| mailHandler | MailHandler 委托在从 Mbox 读取的每条消息时被调用。 |

---

## MboxToPst (5 of 12) {#mboxtopst_5}

将 Mbox 存储转换为 PST。

**Returns:** static System::SharedPtr < Pst::PersonalStorage > Aspose::Email::Storage::

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::SharedPtr < System::IO::Stream > pstDataStream, System::SharedPtr < MboxToPstConversionOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| mboxrdDataStream | 一个表示 Mbox 格式数据的 Stream。 |
| pstDataStream | 一个表示 Pst 格式数据的 Stream。 |
| 选项 | 在从 Mbox 转换到 PST 时的 MboxToPstConversionOptions 附加选项。 |

---

## MboxToPst (6 of 12) {#mboxtopst_6}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::String pstFileName)
```

| 参数 | 描述 |
| --- | --- |
| mboxrdDataStream | 一个表示 Mbox 格式数据的 Stream。 |
| pstFileName | PST 文件名。 |

---

## MboxToPst (7 of 12) {#mboxtopst_7}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::SharedPtr < System::IO::Stream > mboxrdDataStream, System::String pstFileName, MailStorageConverter::MailHandler mailHandler)
```

| 参数 | 描述 |
| --- | --- |
| mboxrdDataStream | 一个表示 Mbox 格式数据的 Stream。 |
| pstFileName | PST 文件名。 |
| mailHandler | MailHandler 委托在从 Mbox 读取的每条消息时被调用。 |

---

## MboxToPst (8 of 12) {#mboxtopst_8}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::SharedPtr < System::IO::Stream > pstDataStream)
```

| 参数 | 描述 |
| --- | --- |
| mboxFileName | Mbox 文件名。 |
| pstDataStream | 一个表示 Pst 格式数据的 Stream。 |

---

## MboxToPst (9 of 12) {#mboxtopst_9}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::SharedPtr < System::IO::Stream > pstDataStream, MailStorageConverter::MailHandler mailHandler)
```

| 参数 | 描述 |
| --- | --- |
| mboxFileName | Mbox 文件名。 |
| pstDataStream | 一个表示 Pst 格式数据的 Stream。 |
| mailHandler | MailHandler 委托在从 Mbox 读取的每条消息时被调用。 |

---

## MboxToPst (10 of 12) {#mboxtopst_10}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::String pstFileName)
```

| 参数 | 描述 |
| --- | --- |
| mboxFileName | Mbox 文件名。 |
| pstFileName | PST 文件名。 |

---

## MboxToPst (11 of 12) {#mboxtopst_11}

将 Mbox 存储转换为 PST。

**Returns:** A PersonalStorage object that represents the converted storage.

```cpp
MboxToPst(System::String mboxFileName, System::String pstFileName, MailStorageConverter::MailHandler mailHandler)
```

| 参数 | 描述 |
| --- | --- |
| mboxFileName | Mbox 文件名。 |
| pstFileName | PST 文件名。 |
| mailHandler | MailHandler 委托在从 Mbox 读取的每条消息时被调用。 |

---

## MboxToPst (12 of 12) {#mboxtopst_12}

将 Mbox 存储转换为 PST。

**Returns:** static System::SharedPtr < Pst::PersonalStorage > Aspose::Email::Storage::

```cpp
MboxToPst(System::String mboxFileName, System::String pstFileName, System::SharedPtr < MboxToPstConversionOptions > options)
```

| 参数 | 描述 |
| --- | --- |
| mboxFileName | Mbox 文件名。 |
| pstFileName | PST 文件名。 |
| 选项 | 在从 Mbox 转换到 PST 时的 MboxToPstConversionOptions 附加选项。 |

