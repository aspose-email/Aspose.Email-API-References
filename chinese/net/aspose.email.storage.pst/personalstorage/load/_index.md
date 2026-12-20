---
title: "PersonalStorage.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "PersonalStorage 方法。打开一个 PST 文件进行读取，该存储是使用接受 TraversalExceptionsCallback 的构造函数创建的。"
type: docs
weight: 320
url: /zh/net/aspose.email.storage.pst/personalstorage/load/
---
## Load(string) {#load_1}

打开 PST 文件进行读取，适用于使用接受 `TraversalExceptionsCallback` 的构造函数创建的存储。

```csharp
public bool Load(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | 文件的路径。 |

### 返回值

`true` 表示文件已加载并且可以遍历；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *fileName* 为 `null` 或为空。 |

## 备注

文件仅以只读方式打开。读取时发现的问题会报告给构造函数传入的回调，而不是抛出异常。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从流中打开 PST 进行读取，适用于使用接受 `TraversalExceptionsCallback` 的构造函数创建的存储。

```csharp
public bool Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 PST 数据的流。 |

### 返回值

`true` 表示流已加载并且可以遍历；否则为 `false`。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |

## 备注

读取时发现的问题会报告给构造函数传入的回调，而不是抛出异常。

### 另请参见

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


