---
title: "Aspose::Email::Tools::Logging::LoggerManager::CreateLogger 方法"
linktitle: "CreateLogger"
articleTitle: "CreateLogger"
second_title: "Aspose.Email for C++"
description: "创建具有指定名称和附加器的记录器。"
type: docs
weight: 30
url: /zh/cpp/aspose.email.tools.logging/loggermanager/createlogger/
---

## CreateLogger (1 of 4) {#createlogger_1}

创建具有指定名称和附加器的记录器。

**Returns:** The created logger.

```cpp
CreateLogger(System::String name, const System::ArrayPtr< System::SharedPtr < Appender >> & appenders)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 日志记录器名称。 |
| 附加器 | 该附加器。 |

---

## CreateLogger (2 of 4) {#createlogger_2}

创建具有指定名称和附加器的记录器。

**Returns:** The created logger.

```cpp
CreateLogger(System::String name, System::SharedPtr < Appender > appender)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 日志记录器名称。 |
| 追加器 | 该附加器。 |

---

## CreateLogger (3 of 4) {#createlogger_3}

创建具有指定名称和附加器的记录器。

**Returns:** The created logger.

```cpp
CreateLogger(System::String name, System::SharedPtr < LogLevel > severity, const System::ArrayPtr< System::SharedPtr < Appender >> & appenders)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 日志记录器名称。 |
| 严重性 | 严重性。 |
| 附加器 | 附加器数组。 |

---

## CreateLogger (4 of 4) {#createlogger_4}

创建具有指定名称和附加器的记录器。

**Returns:** The created logger.

```cpp
CreateLogger(System::String name, System::SharedPtr < LogLevel > severity, System::SharedPtr < Appender > appender)
```

| 参数 | 描述 |
| --- | --- |
| 名称 | 日志记录器名称。 |
| 严重性 | 严重性。 |
| 追加器 | 该附加器。 |

