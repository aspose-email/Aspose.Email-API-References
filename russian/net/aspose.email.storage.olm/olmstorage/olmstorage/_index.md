---
title: "OlmStorage.OlmStorage"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор OlmStorage. Инициализирует новый экземпляр класса OlmStorage. Позволяет установить метод обратного вызова для обработки исключений, возникающих во время обхода хранилища OLM."
type: docs
weight: 10
url: /ru/net/aspose.email.storage.olm/olmstorage/olmstorage/
---
## OlmStorage(TraversalExceptionsCallback) {#constructor}

Инициализирует новый экземпляр класса [`OlmStorage`](../). Позволяет установить метод обратного вызова для обработки исключений, возникающих во время обхода хранилища OLM.

```csharp
public OlmStorage(TraversalExceptionsCallback callback)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| обратный вызов | TraversalExceptionsCallback | Обратный вызов при исключении. |

### См. также

* delegate [TraversalExceptionsCallback](../../../aspose.email.exceptions/traversalexceptionscallback/)
* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)

---

## OlmStorage(string) {#constructor_2}

Инициализирует новый экземпляр класса [`OlmStorage`](../).

```csharp
public OlmStorage(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Имя файла OLM. |

### Возвращаемое значение

Возвращает экземпляр OlmStorage, загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | выбрасывает исключение, если имя файла равно null или пусто |

### См. также

* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)

---

## OlmStorage(Stream) {#constructor_1}

Инициализирует новый экземпляр класса [`OlmStorage`](../).

```csharp
public OlmStorage(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Исходный поток Stream с данными хранилища OLM. |

### Возвращаемое значение

Возвращает экземпляр OlmStorage, загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | выбрасывает исключение, если поток равен null |

### См. также

* class [OlmStorage](../)
* namespace [Aspose.Email.Storage.Olm](../../olmstorage/)
* assembly [Aspose.Email](../../../)


