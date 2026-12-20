---
title: "IOutputHandler.AddOutputStream"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IOutputHandler. Добавляет именованный поток вывода с использованием асинхронного действия записи."
type: docs
weight: 10
url: /ru/net/aspose.email.lowcode/ioutputhandler/addoutputstream/
---
## AddOutputStream(string, Func&lt;Stream, Task&gt;) {#addoutputstream}

Добавляет именованный поток вывода, используя асинхронное действие записи.

```csharp
public Task AddOutputStream(string name, Func<Stream, Task> writeAction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя потока вывода (например, имя файла). |
| writeAction | Func`2 | Асинхронная функция, записывающая в предоставленный поток. |

### Возвращаемое значение

Задача, представляющая асинхронную операцию.

### См. также

* interface [IOutputHandler](../)
* namespace [Aspose.Email.LowCode](../../ioutputhandler/)
* assembly [Aspose.Email](../../../)

---

## AddOutputStream(string, Action&lt;Stream&gt;) {#addoutputstream_1}

Добавляет именованный поток вывода, используя синхронное действие записи.

```csharp
public void AddOutputStream(string name, Action<Stream> writeAction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя потока вывода (например, имя файла). |
| writeAction | Action`1 | Синхронное действие, записывающее в предоставленный поток. |

### См. также

* interface [IOutputHandler](../)
* namespace [Aspose.Email.LowCode](../../ioutputhandler/)
* assembly [Aspose.Email](../../../)


