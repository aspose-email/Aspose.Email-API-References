---
title: "Aspose::Email::Tools::Logging::LogEntry::LogEntry 构造函数"
linktitle: "LogEntry"
articleTitle: "LogEntry"
second_title: "Aspose.Email for C++"
description: "初始化 LogEntry 类的新实例。"
type: docs
weight: 10
url: /zh/cpp/aspose.email.tools.logging/logentry/logentry/
---

## LogEntry (1 of 13) {#logentry_1}

初始化 LogEntry 类的新实例。

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry()
```

---

## LogEntry (2 of 13) {#logentry_2}

初始化 LogEntry 类的新实例。

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 该消息。 |

---

## LogEntry (3 of 13) {#logentry_3}

初始化 LogEntry 类的新实例。

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::DateTime time)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 该消息。 |
| 时间 | 时间。 |

---

## LogEntry (4 of 13) {#logentry_4}

初始化 LogEntry 类的新实例。

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::Exception innerException)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要记录的消息正文。来自消息对象的 ToString() 方法的值。 |
| innerException | 要记录的内部异常。 |

---

## LogEntry (5 of 13) {#logentry_5}

初始化 LogEntry 类的新实例。

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::SharedPtr < LogLevel > severity)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要记录的消息正文。来自消息对象的 ToString() 方法的值。 |
| 严重性 | 日志条目严重性，使用 Severity 枚举表示。（未指定、信息、警告或错误） |

---

## LogEntry (6 of 13) {#logentry_6}

初始化 LogEntry 类的新实例。

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::Exception innerException, System::SharedPtr < LogLevel > severity)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要记录的消息正文。来自消息对象的 ToString() 方法的值。 |
| innerException | 要记录的内部异常。 |
| 严重性 | 日志条目严重性，使用 Severity 枚举表示。（未指定、信息、警告或错误） |

---

## LogEntry (7 of 13) {#logentry_7}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要记录的消息正文。来自消息对象的 ToString() 方法的值。 |
| 属性 | 用于记录的键/值对字典。 |

---

## LogEntry (8 of 13) {#logentry_8}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage)
```

| 参数 | 描述 |
| --- | --- |
| binaryDataMessage | 要记录的二进制消息体。 |

---

## LogEntry (9 of 13) {#logentry_9}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage, System::SharedPtr < System::Text::Encoding > messageEncoding)
```

| 参数 | 描述 |
| --- | --- |
| binaryDataMessage | 要记录的二进制消息体。 |
| messageEncoding | 二进制消息的编码 |

---

## LogEntry (10 of 13) {#logentry_10}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| 参数 | 描述 |
| --- | --- |
| binaryDataMessage | 要记录的二进制消息体。 |
| 属性 | 用于记录的键/值对字典。 |

---

## LogEntry (11 of 13) {#logentry_11}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage, System::SharedPtr < System::Text::Encoding > messageEncoding, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| 参数 | 描述 |
| --- | --- |
| binaryDataMessage | 要记录的二进制消息体。 |
| messageEncoding | 二进制消息的编码 |
| 属性 | 用于记录的键/值对字典。 |

---

## LogEntry (12 of 13) {#logentry_12}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::SharedPtr < LogLevel > severity, System::String category, int32_t eventId, System::String title, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要记录的消息正文。来自消息对象的 ToString() 方法的值。 |
| 严重性 | 日志条目严重性，使用 Severity 枚举表示。（未指定、信息、警告或错误） |
| 类别 | 用于将日志条目路由到一个或多个接收器的类别名称。 |
| eventId | 事件编号或标识符。 |
| title | 日志条目消息的附加描述。 |
| 属性 | 用于记录的键/值对字典。 |

---

## LogEntry (13 of 13) {#logentry_13}

使用完整的构造函数参数集创建 LogEntry 的新实例

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::Exception innerException, System::SharedPtr < LogLevel > severity, System::String category, int32_t eventId, System::String title, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| 参数 | 描述 |
| --- | --- |
| 消息 | 要记录的消息正文。来自消息对象的 ToString() 方法的值。 |
| innerException | 要记录的内部异常。 |
| 严重性 | 日志条目严重性，使用 Severity 枚举表示。（未指定、信息、警告或错误） |
| 类别 | 用于将日志条目路由到一个或多个接收器的类别名称。 |
| eventId | 事件编号或标识符。 |
| title | 日志条目消息的附加描述。 |
| 属性 | 用于记录的键/值对字典。 |

