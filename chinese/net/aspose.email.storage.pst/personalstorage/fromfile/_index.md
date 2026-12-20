---
title: "PersonalStorage.FromFile"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。打开 PST 或 OST 文件以进行读取和写入。"
type: docs
weight: 30
url: /zh/net/aspose.email.storage.pst/personalstorage/fromfile/
---
## FromFile(string) {#fromfile}

以读写方式打开 PST 或 OST 文件。

```csharp
public static PersonalStorage FromFile(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |

### 返回值

已打开的存储。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |

## 备注

以写入方式打开需要对文件具有写权限。要读取只读或正在使用的文件，请使用带有 writable 参数的重载并传入 `false`。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFile(string, bool) {#fromfile_2}

打开 PST 或 OST 文件。

```csharp
public static PersonalStorage FromFile(string fileName, bool writable)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| 可写 | 布尔 | `true` 表示以读写方式打开文件；`false` 表示仅以读取方式打开。 |

### 返回值

已打开的存储。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |

## 备注

以写入方式打开需要对文件具有写权限。要读取只读或正在使用的文件，请将 *writable* 设置为 `false` 并打开。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFile(string, PersonalStorageLoadOptions) {#fromfile_1}

使用指定的选项打开 PST 或 OST 文件。

```csharp
public static PersonalStorage FromFile(string fileName, PersonalStorageLoadOptions loadOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| loadOptions | PersonalStorageLoadOptions | 打开文件的选项。 |

### 返回值

已打开的存储。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| ArgumentException | `LeaveStreamOpen` 在 *loadOptions* 中为 `true`；打开文件时必须为 `false`。 |

## 备注

只有当 `PersonalStorageLoadOptions.Writable` 为 `true` 时，文件才以写入方式打开，而这不是默认设置。

### 另请参见

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


