---
title: "MailStorageConverter.MboxToPst"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailStorageConverter 方法。将 Mbox 存储转换为 PST"
type: docs
weight: 20
url: /zh/net/aspose.email.storage/mailstorageconverter/mboxtopst/
---
## MboxToPst(string, string) {#mboxtopst_7}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxFileName | 字符串 | Mbox 文件名。 |
| pstFileName | 字符串 | PST 文件名。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *mboxFileName* 为 null 或为空。 |
| ArgumentException | 如果 *pstFileName* 为 null 或为空。 |

## 备注

此外，与使用打开/读取、创建/写入模式创建 FileStream 时相同的一组异常也可能被抛出。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, string, MailHandler) {#mboxtopst_9}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName, 
    MailHandler mailHandler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxFileName | 字符串 | Mbox 文件名。 |
| pstFileName | 字符串 | PST 文件名。 |
| mailHandler | MailHandler | [`MailHandler`](../../mailstorageconverter.mailhandler/) 委托会针对从 Mbox 读取的每条消息被调用。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *mboxFileName* 为 null 或为空。 |
| ArgumentException | 如果 *pstFileName* 为 null 或为空。 |

## 备注

此外，与使用打开/读取、创建/写入模式创建 FileStream 时相同的一组异常也可能被抛出。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, string) {#mboxtopst_3}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, string pstFileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxrdDataStream | Stream | 表示 Mbox 格式数据的 Stream。 |
| pstFileName | 字符串 | PST 文件名。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *mboxrdDataStream* 为 null。 |
| ArgumentException | 如果 *pstFileName* 为 null 或为空。 |

## 备注

此外，与使用打开/读取、创建/写入模式创建 FileStream 时相同的一组异常也可能被抛出。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, string, MailHandler) {#mboxtopst_4}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, string pstFileName, 
    MailHandler mailHandler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxrdDataStream | Stream | 表示 Mbox 格式数据的 Stream。 |
| pstFileName | 字符串 | PST 文件名。 |
| mailHandler | MailHandler | [`MailHandler`](../../mailstorageconverter.mailhandler/) 委托会针对从 Mbox 读取的每条消息被调用。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *mboxrdDataStream* 为 null。 |
| ArgumentException | 如果 *pstFileName* 为 null 或为空。 |

## 备注

此外，与使用打开/读取、创建/写入模式创建 FileStream 时相同的一组异常也可能被抛出。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, Stream) {#mboxtopst_5}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, Stream pstDataStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxFileName | 字符串 | Mbox 文件名。 |
| pstDataStream | Stream | 表示 Pst 格式数据的流。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *mboxFileName* 为 null 或为空。 |
| ArgumentNullException | 如果 *pstDataStream* 为 null。 |

## 备注

此外，与使用打开/读取、创建/写入模式创建 FileStream 时相同的一组异常也可能被抛出。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, Stream, MailHandler) {#mboxtopst_6}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, Stream pstDataStream, 
    MailHandler mailHandler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxFileName | 字符串 | Mbox 文件名。 |
| pstDataStream | Stream | 表示 Pst 格式数据的流。 |
| mailHandler | MailHandler | [`MailHandler`](../../mailstorageconverter.mailhandler/) 委托会针对从 Mbox 读取的每条消息被调用。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | 如果 *mboxFileName* 为 null 或为空。 |
| ArgumentNullException | 如果 *pstDataStream* 为 null。 |

## 备注

此外，与使用打开/读取、创建/写入模式创建 FileStream 时相同的一组异常也可能被抛出。

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream) {#mboxtopst}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxrdDataStream | Stream | 表示 Mbox 格式数据的 Stream。 |
| pstDataStream | Stream | 表示 Pst 格式数据的流。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *mboxrdDataStream* 为 null。 |
| ArgumentNullException | 如果 *pstDataStream* 为 null。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream, MailHandler) {#mboxtopst_2}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream, 
    MailHandler mailHandler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxrdDataStream | Stream | 表示 Mbox 格式数据的 Stream。 |
| pstDataStream | Stream | 表示 Pst 格式数据的流。 |
| mailHandler | MailHandler | [`MailHandler`](../../mailstorageconverter.mailhandler/) 委托会针对从 Mbox 读取的每条消息被调用。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *mboxrdDataStream* 为 null。 |
| ArgumentNullException | 如果 *pstDataStream* 为 null。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(MboxStorageReader, PersonalStorage, string, MailHandler) {#mboxtopst_11}

将 Mbox 存储转换为 PST。

```csharp
public static void MboxToPst(MboxStorageReader mboxStorageReader, PersonalStorage pst, 
    string pstFolderName, MailHandler mailHandler)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | 一个表示基于 mbox 的邮件存储读取器的 [`MboxStorageReader`](../../../aspose.email.storage.mbox/mboxstoragereader/)。 |
| pst | PersonalStorage | 一个表示 pst 存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/)。 |
| pstFolderName | 字符串 | 文件夹名称，位于 pst 的根目录，用于添加 Mbox 消息。如果此文件夹不存在，将会创建。如果文件夹已存在且不为空，新消息将添加到已有的消息中。 |
| mailHandler | MailHandler | [`MailHandler`](../../mailstorageconverter.mailhandler/) 委托会针对从 Mbox 读取的每条消息被调用。 |

### 返回值

表示已转换存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/) 对象

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果 *mboxStorageReader* 为 null。 |
| ArgumentNullException | 如果 *pst* 为 null。 |

### 另请参见

* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* delegate [MailHandler](../../mailstorageconverter.mailhandler/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(string, string, MboxToPstConversionOptions) {#mboxtopst_8}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(string mboxFileName, string pstFileName, 
    MboxToPstConversionOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxFileName | 字符串 | Mbox 文件名。 |
| pstFileName | 字符串 | PST 文件名。 |
| options | MboxToPstConversionOptions | 在从 Mbox 转换到 PST 时的附加选项 [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/)。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(Stream, Stream, MboxToPstConversionOptions) {#mboxtopst_1}

将 Mbox 存储转换为 PST。

```csharp
public static PersonalStorage MboxToPst(Stream mboxrdDataStream, Stream pstDataStream, 
    MboxToPstConversionOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxrdDataStream | Stream | 表示 Mbox 格式数据的 Stream。 |
| pstDataStream | Stream | 表示 Pst 格式数据的流。 |
| options | MboxToPstConversionOptions | 在从 Mbox 转换到 PST 时的附加选项 [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/)。 |

### 另请参见

* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)

---

## MboxToPst(MboxStorageReader, PersonalStorage, string, MboxToPstConversionOptions) {#mboxtopst_10}

将 Mbox 存储转换为 PST。

```csharp
public static void MboxToPst(MboxStorageReader mboxStorageReader, PersonalStorage pst, 
    string pstFolderName, MboxToPstConversionOptions options)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | 一个表示基于 mbox 的邮件存储读取器的 [`MboxStorageReader`](../../../aspose.email.storage.mbox/mboxstoragereader/)。 |
| pst | PersonalStorage | 一个表示 pst 存储的 [`PersonalStorage`](../../../aspose.email.storage.pst/personalstorage/)。 |
| pstFolderName | 字符串 | 文件夹名称，位于 pst 的根目录，用于添加 Mbox 消息。如果此文件夹不存在，将会创建。如果文件夹已存在且不为空，新消息将添加到已有的消息中。 |
| options | MboxToPstConversionOptions | 在从 Mbox 转换到 PST 时的附加选项 [`MboxToPstConversionOptions`](../../mboxtopstconversionoptions/)。 |

### 另请参见

* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [PersonalStorage](../../../aspose.email.storage.pst/personalstorage/)
* class [MboxToPstConversionOptions](../../mboxtopstconversionoptions/)
* class [MailStorageConverter](../)
* namespace [Aspose.Email.Storage](../../mailstorageconverter/)
* assembly [Aspose.Email](../../../)


