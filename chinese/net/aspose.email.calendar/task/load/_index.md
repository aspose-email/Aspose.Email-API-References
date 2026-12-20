---
title: "Task.Load"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 方法。 从 iCalendar ICS 文件加载任务"
type: docs
weight: 20
url: /zh/net/aspose.email.calendar/task/load/
---
## Load(string) {#load_1}

从 iCalendar (ICS) 文件中加载任务。

```csharp
public static Task Load(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | ICS 文件的路径。 |

### 返回值

从文件读取的任务。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |
| FileNotFoundException | 由 *filePath* 指定的文件不存在。 |

### 另请参见

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

从 iCalendar (ICS) 数据流中加载任务。

```csharp
public static Task Load(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要读取的流。 |

### 返回值

从流读取的任务。

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null` |
| NotSupportedException | *stream* 不支持读取 |

### 另请参见

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


