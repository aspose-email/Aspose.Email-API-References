---
title: "PersonalStorage.CreateAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。异步创建新的 PST 文件。"
type: docs
weight: 420
url: /zh/net/aspose.email.storage.pst/personalstorage/createasync/
---
## CreateAsync(string, FileFormatVersion, CancellationToken) {#createasync_2}

异步创建新的 PST 文件。

```csharp
public static Task<PersonalStorage> CreateAsync(string fileName, FileFormatVersion version, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 要创建的文件路径。文件必须不存在。 |
| 版本 | FileFormatVersion | PST 的版本。仅支持 `FileFormatVersion.Unicode`。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开用于写入的新 PST。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | *version* 为 `FileFormatVersion.ANSI`。 |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |
| IOException | 名为 *fileName* 的文件已存在。 |

## 备注

只能创建 Unicode PST 文件。

### 另请参见

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreateAsync(Stream, FileFormatVersion, CancellationToken) {#createasync_1}

异步在流中创建新的 PST。

```csharp
public static Task<PersonalStorage> CreateAsync(Stream stream, FileFormatVersion version, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于写入 PST 的流。 |
| 版本 | FileFormatVersion | PST 的版本。仅支持 `FileFormatVersion.Unicode`。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开用于写入的新 PST。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | *version* 为 `FileFormatVersion.ANSI`。 |
| ArgumentNullException | *stream* 为 `null`。 |

## 备注

只能创建 Unicode PST 文件。存储释放时流会被关闭。使用带有 leaveStreamOpen 参数的重载以保持其打开。

### 另请参见

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## CreateAsync(Stream, FileFormatVersion, bool, CancellationToken) {#createasync}

异步在流中创建新的 PST。

```csharp
public static Task<PersonalStorage> CreateAsync(Stream stream, FileFormatVersion version, 
    bool leaveStreamOpen, CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 用于写入 PST 的流。 |
| 版本 | FileFormatVersion | PST 的版本。仅支持 `FileFormatVersion.Unicode`。 |
| leaveStreamOpen | 布尔 | `true` 表示在存储释放时保持 *stream* 打开。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开用于写入的新 PST。

### 异常

| 异常 | 条件 |
| --- | --- |
| NotImplementedException | *version* 为 `FileFormatVersion.ANSI`。 |
| ArgumentNullException | *stream* 为 `null`。 |

## 备注

只能创建 Unicode PST 文件。

### 另请参见

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


