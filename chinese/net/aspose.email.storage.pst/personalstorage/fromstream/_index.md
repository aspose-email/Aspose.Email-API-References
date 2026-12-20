---
title: "PersonalStorage.FromStream"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。从流中打开 PST 或 OST。"
type: docs
weight: 40
url: /zh/net/aspose.email.storage.pst/personalstorage/fromstream/
---
## FromStream(Stream, bool) {#fromstream_2}

从流中打开 PST 或 OST。

```csharp
public static PersonalStorage FromStream(Stream stream, bool writable)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 或 OST 数据的流。 |
| 可写 | 布尔 | `true` 表示以读写方式打开 PST；`false` 表示仅读取。 |

### 返回值

已打开的存储。

## 备注

当存储被释放时，流会被关闭。若要保持流打开，请使用带有 [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) 的重载并设置其 `LeaveStreamOpen` 属性。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStream(Stream, PersonalStorageLoadOptions) {#fromstream_1}

使用指定的选项从流中打开 PST 或 OST。

```csharp
public static PersonalStorage FromStream(Stream stream, PersonalStorageLoadOptions loadOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 或 OST 数据的流。 |
| loadOptions | PersonalStorageLoadOptions | 用于打开流的选项。 |

### 返回值

已打开的存储。

## 备注

只有当 `PersonalStorageLoadOptions.Writable` 为 `true` 时才以写入方式打开 PST，而这不是默认设置。

### 另请参见

* class [PersonalStorageLoadOptions](../../personalstorageloadoptions/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## FromStream(Stream) {#fromstream}

以读写方式从流中打开 PST 或 OST。

```csharp
public static PersonalStorage FromStream(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 或 OST 数据的流。 |

### 返回值

已打开的存储。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |

## 备注

当存储被释放时，流会被关闭。若要保持流打开，请使用带有 [`PersonalStorageLoadOptions`](../../personalstorageloadoptions/) 的重载并设置其 `LeaveStreamOpen` 属性。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


