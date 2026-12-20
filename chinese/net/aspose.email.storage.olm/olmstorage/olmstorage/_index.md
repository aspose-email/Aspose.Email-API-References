---
title: "OlmStorage.OlmStorage"
second_title: "Aspose.Email 的 .NET API 参考"
description: "OlmStorage 构造函数。初始化 OlmStorage 类的新实例。允许设置回调方法以处理 OLM 存储遍历期间发生的异常。"
type: docs
weight: 10
url: /zh/net/aspose.email.storage.olm/olmstorage/olmstorage/
---
## OlmStorage(TraversalExceptionsCallback) {#constructor}

初始化 [`OlmStorage`](../) 类的新实例。允许设置回调方法以处理 OLM 存储遍历期间发生的异常。

```csharp
public OlmStorage(TraversalExceptionsCallback callback)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 回调 | TraversalExceptionsCallback | 异常回调。 |

### 另请参见

* delegate [TraversalExceptionsCallback](../../../aspose.email.exceptions/traversalexceptionscallback/)
* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)

---

## OlmStorage(string) {#constructor_2}

初始化 [`OlmStorage`](../) 类的新实例。

```csharp
public OlmStorage(string fileName)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | 字符串 | OLM 文件名。 |

### 返回值

返回一个从指定文件加载的 OlmStorage 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果文件名为 null 或为空，则抛出异常 |

### 另请参见

* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)

---

## OlmStorage(Stream) {#constructor_1}

初始化 [`OlmStorage`](../) 类的新实例。

```csharp
public OlmStorage(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 包含 OLM 存储数据的源流 Stream。 |

### 返回值

返回一个从指定流加载的 OlmStorage 实例。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | 如果流为 null，则抛出异常 |

### 另请参见

* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)


