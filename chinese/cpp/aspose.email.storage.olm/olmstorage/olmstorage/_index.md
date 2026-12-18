---
title: "Aspose::Email::Storage::Olm::OlmStorage::OlmStorage 构造函数"
linktitle: "OlmStorage"
articleTitle: "OlmStorage"
second_title: "Aspose.Email for C++"
description: "初始化 OlmStorage 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.storage.olm/olmstorage/olmstorage/
---

## OlmStorage (1 of 3) {#olmstorage_1}

初始化 OlmStorage 类的新实例。允许设置回调方法以处理 OLM 存储遍历期间发生的异常。

**Returns:** Aspose::Email::Storage::Olm::

```cpp
OlmStorage(Exceptions::TraversalExceptionsCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 回调 | 异常回调。 |

---

## OlmStorage (2 of 3) {#olmstorage_2}

初始化 OlmStorage 类的新实例。

**Returns:** Returns an OlmStorage instance which is loaded from the specified file.

```cpp
OlmStorage(System::String fileName)
```

| 参数 | 描述 |
| --- | --- |
| fileName | OLM 文件名。 |

---

## OlmStorage (3 of 3) {#olmstorage_3}

初始化 OlmStorage 类的新实例。

**Returns:** Returns an OlmStorage instance which is loaded from the specified stream.

```cpp
OlmStorage(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 源流 System::IO::Stream，包含 OLM 存储数据。 |

