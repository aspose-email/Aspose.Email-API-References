---
title: "Aspose::Email::Tools::Logging::LogEntry::LogEntry конструктор"
linktitle: "LogEntry"
articleTitle: "LogEntry"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса LogEntry."
type: docs
weight: 10
url: /ru/cpp/aspose.email.tools.logging/logentry/logentry/
---

## LogEntry (1 of 13) {#logentry_1}

Инициализирует новый экземпляр класса LogEntry.

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry()
```

---

## LogEntry (2 of 13) {#logentry_2}

Инициализирует новый экземпляр класса LogEntry.

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение. |

---

## LogEntry (3 of 13) {#logentry_3}

Инициализирует новый экземпляр класса LogEntry.

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::DateTime time)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Сообщение. |
| время | Время. |

---

## LogEntry (4 of 13) {#logentry_4}

Инициализирует новый экземпляр класса LogEntry.

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::Exception innerException)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| innerException | Внутреннее исключение для логирования. |

---

## LogEntry (5 of 13) {#logentry_5}

Инициализирует новый экземпляр класса LogEntry.

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::SharedPtr < LogLevel > severity)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| уровень важности | Уровень важности записи журнала как перечисление Severity. (Unspecified, Information, Warning или Error). |

---

## LogEntry (6 of 13) {#logentry_6}

Инициализирует новый экземпляр класса LogEntry.

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::Exception innerException, System::SharedPtr < LogLevel > severity)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| innerException | Внутреннее исключение для логирования. |
| уровень важности | Уровень важности записи журнала как перечисление Severity. (Unspecified, Information, Warning или Error). |

---

## LogEntry (7 of 13) {#logentry_7}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| свойства | Словарь пар ключ/значение для записи. |

---

## LogEntry (8 of 13) {#logentry_8}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage)
```

| Параметр | Описание |
| --- | --- |
| binaryDataMessage | Бинарное тело сообщения для журналирования. |

---

## LogEntry (9 of 13) {#logentry_9}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage, System::SharedPtr < System::Text::Encoding > messageEncoding)
```

| Параметр | Описание |
| --- | --- |
| binaryDataMessage | Бинарное тело сообщения для журналирования. |
| messageEncoding | Кодировка для двоичного сообщения |

---

## LogEntry (10 of 13) {#logentry_10}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| Параметр | Описание |
| --- | --- |
| binaryDataMessage | Бинарное тело сообщения для журналирования. |
| свойства | Словарь пар ключ/значение для записи. |

---

## LogEntry (11 of 13) {#logentry_11}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::ArrayPtr< uint8_t > binaryDataMessage, System::SharedPtr < System::Text::Encoding > messageEncoding, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| Параметр | Описание |
| --- | --- |
| binaryDataMessage | Бинарное тело сообщения для журналирования. |
| messageEncoding | Кодировка для двоичного сообщения |
| свойства | Словарь пар ключ/значение для записи. |

---

## LogEntry (12 of 13) {#logentry_12}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::SharedPtr < LogLevel > severity, System::String category, int32_t eventId, System::String title, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| уровень важности | Уровень важности записи журнала как перечисление Severity. (Unspecified, Information, Warning или Error). |
| category | Имя категории, используемое для маршрутизации записи журнала к одному или нескольким приемникам. |
| eventId | Номер события или идентификатор. |
| title | Дополнительное описание сообщения записи журнала. |
| свойства | Словарь пар ключ/значение для записи. |

---

## LogEntry (13 of 13) {#logentry_13}

Создайте новый экземпляр LogEntry с полным набором параметров конструктора

**Returns:** Aspose::Email::Tools::Logging::

```cpp
LogEntry(System::String message, System::Exception innerException, System::SharedPtr < LogLevel > severity, System::String category, int32_t eventId, System::String title, System::SharedPtr < System::Collections::Generic::IDictionary< System::String, System::String >> properties)
```

| Параметр | Описание |
| --- | --- |
| сообщение | Тело сообщения для записи в журнал. Значение, полученное методом ToString() из объекта сообщения. |
| innerException | Внутреннее исключение для логирования. |
| уровень важности | Уровень важности записи журнала как перечисление Severity. (Unspecified, Information, Warning или Error). |
| category | Имя категории, используемое для маршрутизации записи журнала к одному или нескольким приемникам. |
| eventId | Номер события или идентификатор. |
| title | Дополнительное описание сообщения записи журнала. |
| свойства | Словарь пар ключ/значение для записи. |

