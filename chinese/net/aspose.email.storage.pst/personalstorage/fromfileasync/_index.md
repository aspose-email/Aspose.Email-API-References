---
title: "PersonalStorage.FromFileAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。异步打开 PST 或 OST 文件，以进行读取和写入。"
type: docs
weight: 430
url: /zh/net/aspose.email.storage.pst/personalstorage/fromfileasync/
---
## FromFileAsync(string, CancellationToken) {#fromfileasync_2}

异步以读写方式打开 PST 或 OST 文件。

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开的存储。

## 备注

以写入方式打开需要对文件具有写权限。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFileAsync(string, bool, CancellationToken) {#fromfileasync_1}

异步打开 PST 或 OST 文件。

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, bool writable, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| 可写 | 布尔 | `true` 表示以读写方式打开文件；`false` 表示仅以读取方式打开。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开的存储。

## 备注

以写入方式打开需要对文件具有写权限。要读取只读或正在使用的文件，请将 *writable* 设置为 `false` 并打开。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromFileAsync(string, PersonalStorageLoadOptions, CancellationToken) {#fromfileasync}

异步使用指定选项打开 PST 或 OST 文件。

```csharp
public static Task<PersonalStorage> FromFileAsync(string fileName, 
    PersonalStorageLoadOptions loadOptions, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |
| loadOptions | PersonalStorageLoadOptions | 打开文件的选项。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开的存储。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | `LeaveStreamOpen` 在 *loadOptions* 中为 `true`；打开文件时必须为 `false`。 |

## 备注

只有当 `PersonalStorageLoadOptions.Writable` 为 `true` 时，文件才以写入方式打开，而这不是默认设置。

### 另请参见

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


