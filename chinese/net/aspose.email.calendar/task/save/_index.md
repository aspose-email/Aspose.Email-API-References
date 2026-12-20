---
title: "Task.Save"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Task 方法。将任务保存为 iCalendar ICS 格式的流。"
type: docs
weight: 210
url: /zh/net/aspose.email.calendar/task/save/
---
## Save(Stream) {#save}

以 iCalendar (ICS) 格式将任务保存到流中。

```csharp
public virtual void Save(Stream stream)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |

### 另请参见

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Save(string) {#save_3}

将任务保存到 iCalendar (ICS) 文件中。

```csharp
public virtual void Save(string filePath)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |

### 另请参见

* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Save(string, TaskSaveOptions) {#save_4}

使用指定的选项将任务保存到文件中。

```csharp
public virtual void Save(string filePath, TaskSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| filePath | 字符串 | 要创建的文件路径。若文件已存在，将被覆盖。 |
| saveOptions | TaskSaveOptions | 保存选项。其类型为 [`TaskIcsSaveOptions`](../../taskicssaveoptions/) 或 [`TaskMsgSaveOptions`](../../taskmsgsaveoptions/)，用于选择格式；`null` 表示以 iCalendar 格式保存。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentException | *filePath* 为 `null` 或为空。 |

### 另请参见

* class [TaskSaveOptions](../../tasksaveoptions/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, TaskSaveOptions) {#save_1}

使用指定的选项将任务保存到流中。

```csharp
public virtual void Save(Stream stream, TaskSaveOptions saveOptions)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | Stream | 要写入的流。 |
| saveOptions | TaskSaveOptions | 保存选项。其类型为 [`TaskIcsSaveOptions`](../../taskicssaveoptions/) 或 [`TaskMsgSaveOptions`](../../taskmsgsaveoptions/)，用于选择格式；`null` 表示以 iCalendar 格式保存。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentNullException | *stream* 为 `null`。 |

### 另请参见

* class [TaskSaveOptions](../../tasksaveoptions/)
* class [Task](../)
* namespace [Aspose.Email.Calendar](../../task/)
* assembly [Aspose.Email](../../../)


