---
title: "Aspose::Email::Tools::Logging::Logger::WriteIf 方法"
linktitle: "WriteIf"
articleTitle: "WriteIf"
second_title: "Aspose.Email for C++"
description: "如果条件为真，则将指定消息写入附加器。"
type: docs
weight: 110
url: /zh/cpp/aspose.email.tools.logging/logger/writeif/
---

## WriteIf (1 of 5) {#writeif_1}

如果条件为真，则将指定消息写入附加器。

**Returns:** void Aspose::Email::Tools::Logging::

```cpp
WriteIf(bool condition, System::SharedPtr < System::Object > message)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 用于测试的条件。 |
| 消息 | 要写入的消息。 |

---

## WriteIf (2 of 5) {#writeif_2}

如果条件为真，则将指定的消息和异常写入 appenders。

**Returns:** void Aspose::Email::Tools::Logging::

```cpp
WriteIf(bool condition, System::SharedPtr < System::Object > message, System::Exception exception)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 用于测试的条件。 |
| 消息 | 要写入的消息。 |
| 异常 | 要写入的异常。 |

---

## WriteIf (3 of 5) {#writeif_3}

如果条件为真，则将指定消息写入附加器。

**Returns:** void Aspose::Email::Tools::Logging::

```cpp
WriteIf(bool condition, System::String message)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 用于测试的条件。 |
| 消息 | 要写入的消息。 |

---

## WriteIf (4 of 5) {#writeif_4}

如果已启用日志级别，则写入指定的消息。

**Returns:** void Aspose::Email::Tools::Logging::

```cpp
WriteIf(System::SharedPtr < LogLevel > condition, System::String message)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 日志级别。 |
| 消息 | 要记录的消息。 |

---

## WriteIf (5 of 5) {#writeif_5}

如果已启用日志级别，则写入指定的消息和异常。

**Returns:** void Aspose::Email::Tools::Logging::

```cpp
WriteIf(System::SharedPtr < LogLevel > condition, System::String message, System::Exception exception)
```

| 参数 | 描述 |
| --- | --- |
| 条件 | 日志级别。 |
| 消息 | 要记录的消息。 |
| 异常 | 要记录的异常。 |

