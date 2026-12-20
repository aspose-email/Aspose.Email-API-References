---
title: "MessageObject.Save"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MessageObject. Сохраняет текущий объект сообщения в указанный файл"
type: docs
weight: 70
url: /ru/net/aspose.email.mapi.msg/messageobject/save/
---
## Save(string, MessageObjectSaveFormat) {#save_1}

Сохраняет текущий объект сообщения в указанный файл.

```csharp
public void Save(string fileName, MessageObjectSaveFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла. |
| формат | MessageObjectSaveFormat | Формат выходных данных. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Если значение *format* недействительно. |

## Замечания

Кроме того, тот же набор исключений может быть выброшен, как и при вызове String).

### См. также

* enum [MessageObjectSaveFormat](../../messageobjectsaveformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)

---

## Save(Stream, MessageObjectSaveFormat) {#save}

Сохраняет текущий объект сообщения в указанный поток.

```csharp
public void Save(Stream stream, MessageObjectSaveFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| формат | MessageObjectSaveFormat | Формат выходных данных. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если *stream* равен null. |
| ArgumentOutOfRangeException | Если значение *format* недействительно. |

### См. также

* enum [MessageObjectSaveFormat](../../messageobjectsaveformat/)
* class [MessageObject](../)
* namespace [Aspose.Email.Mapi.Msg](../../messageobject/)
* assembly [Aspose.Email](../../../)


