---
title: "LogEntry.LogEntry"
second_title: "Aspose.Email 的 .NET API 参考"
description: "LogEntry 构造函数。初始化 LogEntry 类的新实例"
type: docs
weight: 10
url: /zh/net/aspose.email.tools.logging/logentry/logentry/
---
## LogEntry() {#constructor}

初始化一个 [`LogEntry`](../) 类的新实例。

```csharp
public LogEntry()
```

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string) {#constructor_5}

初始化一个 [`LogEntry`](../) 类的新实例。

```csharp
public LogEntry(string message)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 消息。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, DateTime) {#constructor_9}

初始化一个 [`LogEntry`](../) 类的新实例。

```csharp
public LogEntry(string message, DateTime time)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 消息。 |
| 时间 | DateTime | 时间。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception) {#constructor_10}

初始化一个 [`LogEntry`](../) 类的新实例。

```csharp
public LogEntry(string message, Exception innerException)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| innerException | Exception | 要记录的内部异常。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, LogLevel) {#constructor_6}

初始化一个 [`LogEntry`](../) 类的新实例。

```csharp
public LogEntry(string message, LogLevel severity)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| severity | LogLevel | 日志条目严重性，使用 [`Severity`](../severity/) 枚举。（未指定、信息、警告或错误）。 |

### 另请参见

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception, LogLevel) {#constructor_11}

初始化一个 [`LogEntry`](../) 类的新实例。

```csharp
public LogEntry(string message, Exception innerException, LogLevel severity)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| innerException | Exception | 要记录的内部异常。 |
| severity | LogLevel | 日志条目严重性，使用 [`Severity`](../severity/) 枚举。（未指定、信息、警告或错误）。 |

### 另请参见

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, IDictionary&lt;string, string&gt;) {#constructor_8}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(string message, IDictionary<string, string> properties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| 属性 | IDictionary`2 | 要记录的键/值对字典。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[]) {#constructor_1}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(byte[] binaryDataMessage)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| binaryDataMessage | Byte[] | 要记录的二进制消息体。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], Encoding) {#constructor_3}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(byte[] binaryDataMessage, Encoding messageEncoding)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| binaryDataMessage | Byte[] | 要记录的二进制消息体。 |
| messageEncoding | Encoding | 二进制消息的编码 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], IDictionary&lt;string, string&gt;) {#constructor_2}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(byte[] binaryDataMessage, IDictionary<string, string> properties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| binaryDataMessage | Byte[] | 要记录的二进制消息体。 |
| 属性 | IDictionary`2 | 要记录的键/值对字典。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(byte[], Encoding, IDictionary&lt;string, string&gt;) {#constructor_4}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(byte[] binaryDataMessage, Encoding messageEncoding, 
    IDictionary<string, string> properties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| binaryDataMessage | Byte[] | 要记录的二进制消息体。 |
| messageEncoding | Encoding | 二进制消息的编码 |
| 属性 | IDictionary`2 | 要记录的键/值对字典。 |

### 另请参见

* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) {#constructor_7}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(string message, LogLevel severity, string category, int eventId, string title, 
    IDictionary<string, string> properties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| severity | LogLevel | 日志条目严重性，使用 [`Severity`](../severity/) 枚举。（未指定、信息、警告或错误）。 |
| 类别 | 字符串 | 用于将日志条目路由到一个或多个接收器的类别名称。 |
| eventId | Int32 | 事件编号或标识符。 |
| title | 字符串 | 日志条目消息的附加描述。 |
| 属性 | IDictionary`2 | 要记录的键/值对字典。 |

### 另请参见

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)

---

## LogEntry(string, Exception, LogLevel, string, int, string, IDictionary&lt;string, string&gt;) {#constructor_12}

使用完整的构造函数参数创建一个 [`LogEntry`](../) 的新实例

```csharp
public LogEntry(string message, Exception innerException, LogLevel severity, string category, 
    int eventId, string title, IDictionary<string, string> properties)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | 字符串 | 要记录的消息体。取自消息对象的 ToString() 方法的返回值。 |
| innerException | Exception | 要记录的内部异常。 |
| severity | LogLevel | 日志条目严重性，使用 [`Severity`](../severity/) 枚举。（未指定、信息、警告或错误）。 |
| 类别 | 字符串 | 用于将日志条目路由到一个或多个接收器的类别名称。 |
| eventId | Int32 | 事件编号或标识符。 |
| title | 字符串 | 日志条目消息的附加描述。 |
| 属性 | IDictionary`2 | 要记录的键/值对字典。 |

### 另请参见

* class [LogLevel](../../loglevel/)
* class [LogEntry](../)
* namespace [Aspose.Email.Tools.Logging](../../logentry/)
* assembly [Aspose.Email](../../../)


