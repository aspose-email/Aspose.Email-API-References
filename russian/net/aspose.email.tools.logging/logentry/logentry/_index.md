---
title: "LogEntry.LogEntry"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор LogEntry. Инициализирует новый экземпляр класса LogEntry"
type: docs
weight: 10
url: /ru/net/aspose.email.tools.logging/logentry/logentry/
---
## LogEntry() {#constructor}

Инициализировать новый экземпляр класса [`LogEntry`](../).

```csharp
public LogEntry()
```

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string) {#constructor_5}

Инициализировать новый экземпляр класса [`LogEntry`](../).

```csharp
public LogEntry(string message)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, DateTime) {#constructor_9}

Инициализировать новый экземпляр класса [`LogEntry`](../).

```csharp
public LogEntry(string message, DateTime time)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Сообщение. |
| время | DateTime | Время. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception) {#constructor_10}

Инициализировать новый экземпляр класса [`LogEntry`](../).

```csharp
public LogEntry(string message, Exception innerException)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| innerException | Exception | Внутреннее исключение для записи в журнал. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, LogLevel) {#constructor_6}

Инициализировать новый экземпляр класса [`LogEntry`](../).

```csharp
public LogEntry(string message, LogLevel severity)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| severity | LogLevel | Уровень серьезности записи журнала как перечисление [`Severity`](../severity/). (Unspecified, Information, Warning or Error). |

### См. также

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception, LogLevel) {#constructor_11}

Инициализировать новый экземпляр класса [`LogEntry`](../).

```csharp
public LogEntry(string message, Exception innerException, LogLevel severity)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| innerException | Exception | Внутреннее исключение для записи в журнал. |
| severity | LogLevel | Уровень серьезности записи журнала как перечисление [`Severity`](../severity/). (Unspecified, Information, Warning or Error). |

### См. также

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, IDictionary&lt;string, string&gt;) {#constructor_8}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(string message, IDictionary<string, string> properties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| свойства | IDictionary`2 | Словарь пар ключ/значение для записи. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[]) {#constructor_1}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(byte[] binaryDataMessage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Бинарное тело сообщения для журналирования. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], Encoding) {#constructor_3}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(byte[] binaryDataMessage, Encoding messageEncoding)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Бинарное тело сообщения для журналирования. |
| messageEncoding | Encoding | Кодировка для двоичного сообщения |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], IDictionary&lt;string, string&gt;) {#constructor_2}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(byte[] binaryDataMessage, IDictionary<string, string> properties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Бинарное тело сообщения для журналирования. |
| свойства | IDictionary`2 | Словарь пар ключ/значение для записи. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], Encoding, IDictionary&lt;string, string&gt;) {#constructor_4}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(byte[] binaryDataMessage, Encoding messageEncoding, 
    IDictionary<string, string> properties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| binaryDataMessage | Byte[] | Бинарное тело сообщения для журналирования. |
| messageEncoding | Encoding | Кодировка для двоичного сообщения |
| свойства | IDictionary`2 | Словарь пар ключ/значение для записи. |

### См. также

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) {#constructor_7}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(string message, LogLevel severity, string category, int eventId, string title, 
    IDictionary<string, string> properties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| severity | LogLevel | Уровень серьезности записи журнала как перечисление [`Severity`](../severity/). (Unspecified, Information, Warning or Error). |
| категория | String | Имя категории, используемое для маршрутизации записи журнала к одному или нескольким приемникам. |
| eventId | Int32 | Номер события или идентификатор. |
| title | String | Дополнительное описание сообщения записи журнала. |
| свойства | IDictionary`2 | Словарь пар ключ/значение для записи. |

### См. также

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) {#constructor_12}

Создать новый экземпляр [`LogEntry`](../) с полным набором параметров конструктора

```csharp
public LogEntry(string message, Exception innerException, LogLevel severity, string category, 
    int eventId, string title, IDictionary<string, string> properties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | String | Тело сообщения для записи в журнал. Значение, полученное из метода ToString() объекта сообщения. |
| innerException | Exception | Внутреннее исключение для записи в журнал. |
| severity | LogLevel | Уровень серьезности записи журнала как перечисление [`Severity`](../severity/). (Unspecified, Information, Warning or Error). |
| категория | String | Имя категории, используемое для маршрутизации записи журнала к одному или нескольким приемникам. |
| eventId | Int32 | Номер события или идентификатор. |
| title | String | Дополнительное описание сообщения записи журнала. |
| свойства | IDictionary`2 | Словарь пар ключ/значение для записи. |

### См. также

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)


