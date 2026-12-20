---
title: "类 TaskCollection"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.Calendar.TaskCollection 类。一个可以作为单元操作的 Task 对象集合"
type: docs
weight: 890
url: /zh/net/aspose.email.calendar/taskcollection/
---
## TaskCollection class

一个可以作为单元操作的 [`Task`](../task/) 对象集合。

```csharp
public class TaskCollection : Collection<Task>
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TaskCollection](taskcollection/)() | 默认构造函数。 |

## 备注

此集合类提供了强类型的任务列表，可用于一起管理多个任务对象。它支持标准的集合操作，如添加、删除和遍历任务。

在处理多个任务或将任务数据绑定到 UI 控件时使用此集合。

## 示例

[C#]

```csharp
var collection = new TaskCollection();

// 将任务添加到集合中
var task1 = new Task();
task1.Subject = "Task 1";
collection.Add(task1);

var task2 = new Task();
task2.Subject = "Task 2";
collection.Add(task2);

// 遍历任务
foreach (var task in collection)
{
    Console.WriteLine(task.Subject);
}
```

### 另请参见

* class [Task](../task/)
* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


