---
title: "MapiMessage.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiMessage method. Загружает сообщение из файла"
type: docs
weight: 40
url: /ru/net/aspose.email.mapi/mapimessage/load/
---
## Load(string) {#load_2}

Загружает сообщение из файла.

```csharp
public static MapiMessage Load(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Данные не находятся в поддерживаемом формате сообщения. |
| NotSupportedException | Поток не поддерживает чтение. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает сообщение из потока.

```csharp
public static MapiMessage Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Данные не находятся в поддерживаемом формате сообщения. |
| NotSupportedException | Поток не поддерживает чтение. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream, LoadOptions) {#load_1}

Загружает сообщение из потока с указанными параметрами.

```csharp
public static MapiMessage Load(Stream stream, LoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |
| options | LoadOptions | Параметры загрузки. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Данные не находятся в поддерживаемом формате сообщения. |
| NotSupportedException | Поток не поддерживает чтение. |

### См. также

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## Load(string, LoadOptions) {#load_3}

Загружает сообщение из файла с указанными параметрами.

```csharp
public static MapiMessage Load(string fileName, LoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |
| options | LoadOptions | Параметры загрузки. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| [FormatNotSupportedException](../../../aspose.email/formatnotsupportedexception/) | Данные не находятся в поддерживаемом формате сообщения. |
| NotSupportedException | Поток не поддерживает чтение. |

### См. также

* class [LoadOptions](../../../aspose.email/loadoptions/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


