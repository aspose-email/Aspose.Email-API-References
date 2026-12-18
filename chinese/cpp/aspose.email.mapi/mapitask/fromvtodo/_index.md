---
title: "Aspose::Email::Mapi::MapiTask::FromVTodo method"
linktitle: "FromVTodo"
articleTitle: "FromVTodo"
second_title: "Aspose.Email for C++"
description: "从指定的流创建 MapiTask 的实例。"
type: docs
weight: 20
url: /zh/cpp/aspose.email.mapi/mapitask/fromvtodo/
---

## FromVTodo (1 of 4) {#fromvtodo_1}

从指定的流创建 MapiTask 的实例。

**Returns:** Returns a MapiTask instance which is loaded from the specified stream.

```cpp
FromVTodo(System::SharedPtr < System::IO::Stream > stream)
```

| 参数 | 描述 |
| --- | --- |
| stream | 要加载的流。 |

---

## FromVTodo (2 of 4) {#fromvtodo_2}

从指定的流创建 MapiTask 的实例。

**Returns:** Returns a MapiTask instance which is loaded from the specified stream.

```cpp
FromVTodo(System::SharedPtr < System::IO::Stream > stream, bool detectEncoding)
```

| 参数 | 描述 |
| --- | --- |
| stream | 要加载的流。 |
| detectEncoding | 通过分析字节顺序标记 (BOM) 确定数据编码 |

---

## FromVTodo (3 of 4) {#fromvtodo_3}

从指定的 .ics 文件创建 MapiTask 的实例。

**Returns:** Returns a MapiTask instance which is loaded from the specified file.

```cpp
FromVTodo(System::String filePath)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 要加载的文件的路径。 |

---

## FromVTodo (4 of 4) {#fromvtodo_4}

从指定的 .ics 文件创建 MapiTask 的实例。

**Returns:** Returns a MapiTask instance which is loaded from the specified file.

```cpp
FromVTodo(System::String filePath, bool detectEncoding)
```

| 参数 | 描述 |
| --- | --- |
| filePath | 要加载的文件的路径。 |
| detectEncoding | 通过分析字节顺序标记 (BOM) 确定数据编码 |

