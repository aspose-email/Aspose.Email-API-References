---
title: "PersonalStorage.FromStreamAsync"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。异步地从流中打开 PST 或 OST，以进行读取和写入。"
type: docs
weight: 440
url: /zh/net/aspose.email.storage.pst/personalstorage/fromstreamasync/
---
## FromStreamAsync(Stream, CancellationToken) {#fromstreamasync_2}

异步以读写方式从流中打开 PST 或 OST。

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 或 OST 数据的流。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开的存储。

## 备注

当存储被释放时，流会被关闭。若要保持流打开，请使用带有 [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) 的重载并设置其 `LeaveStreamOpen` 属性。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStreamAsync(Stream, bool, CancellationToken) {#fromstreamasync_1}

异步从流中打开 PST 或 OST。

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, bool writable, 
    CancellationToken token = default)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 或 OST 数据的流。 |
| 可写 | 布尔 | `true` 表示以读写方式打开 PST；`false` 表示仅读取。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开的存储。

## 备注

当存储被释放时，流会被关闭。若要保持流打开，请使用带有 [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) 的重载并设置其 `LeaveStreamOpen` 属性。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStreamAsync(Stream, PersonalStorageLoadOptions, CancellationToken) {#fromstreamasync}

异步使用指定选项从流中打开 PST 或 OST。

```csharp
public static Task<PersonalStorage> FromStreamAsync(Stream stream, 
    PersonalStorageLoadOptions loadOptions, CancellationToken token)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 或 OST 数据的流。 |
| loadOptions | PersonalStorageLoadOptions | 用于打开流的选项。 |
| 令牌 | CancellationToken | 用于取消操作的令牌。 |

### 返回值

一个任务，其结果是已打开的存储。

## 备注

只有当 `PersonalStorageLoadOptions.Writable` 为 `true` 时才以写入方式打开 PST，而这不是默认设置。

### 另请参见

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


