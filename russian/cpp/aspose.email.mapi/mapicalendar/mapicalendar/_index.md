---
title: "Aspose::Email::Mapi::MapiCalendar::MapiCalendar конструктор"
linktitle: "MapiCalendar"
articleTitle: "MapiCalendar"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса MapiCalendar"
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapicalendar/mapicalendar/
---

## MapiCalendar (1 of 8) {#mapicalendar_1}

Инициализирует новый экземпляр класса MapiCalendar

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar()
```

---

## MapiCalendar (2 of 8) {#mapicalendar_2}

Инициализирует новый экземпляр класса MapiCalendar.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::String summary, System::String description, System::DateTime startDate, System::DateTime endDate)
```

| Параметр | Описание |
| --- | --- |
| местоположение | Местоположение встречи. |
| краткое описание | Сводка встречи. |
| описание | Описание встречи. |
| startDate | Дата начала. |
| endDate | Конечная дата. |

---

## MapiCalendar (3 of 8) {#mapicalendar_3}

Инициализирует новый экземпляр класса MapiCalendar.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::DateTime startDate, System::DateTime endDate, System::String organizer, System::SharedPtr < MapiRecipientCollection > attendees)
```

| Параметр | Описание |
| --- | --- |
| местоположение | Местоположение совещания. |
| startDate | Дата начала. |
| endDate | Конечная дата. |
| организатор | Адрес организатора совещания. |
| участники | Участники совещания. |

---

## MapiCalendar (4 of 8) {#mapicalendar_4}

Инициализирует новый экземпляр класса MapiCalendar.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::String summary, System::String description, System::DateTime startDate, System::DateTime endDate, System::String organizer, System::SharedPtr < MapiRecipientCollection > attendees)
```

| Параметр | Описание |
| --- | --- |
| местоположение | Местоположение совещания. |
| краткое описание | Сводка совещания. |
| описание | Описание совещания. |
| startDate | Дата начала. |
| endDate | Конечная дата. |
| организатор | Адрес организатора совещания. |
| участники | Участники совещания. |

---

## MapiCalendar (5 of 8) {#mapicalendar_5}

Инициализирует новый экземпляр класса MapiCalendar.

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::String location, System::String summary, System::String description, System::DateTime startDate, System::DateTime endDate, System::SharedPtr < MapiElectronicAddress > organizer, System::SharedPtr < MapiRecipientCollection > attendees)
```

| Параметр | Описание |
| --- | --- |
| местоположение | Местоположение совещания. |
| краткое описание | Сводка совещания. |
| описание | Описание совещания. |
| startDate | Дата начала. |
| endDate | Конечная дата. |
| организатор | Организатор совещания. |
| участники | Участники совещания. |

---

## MapiCalendar (6 of 8) {#mapicalendar_6}

Инициализирует новый экземпляр класса MapiCalendar

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::SharedPtr < MapiMessage > msg)
```

| Параметр | Описание |
| --- | --- |
| msg | Сообщение MapiMessage, класс которого называется IPM.Appointment или начинается с IPM.Appointment. или IPM.Schedule.meeting. |

---

## MapiCalendar (7 of 8) {#mapicalendar_7}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(System::SharedPtr < MapiMessageItemBase > msg, bool checkMessageClass)
```

| Параметр | Описание |
| --- | --- |
| msg |  |
| checkMessageClass |  |

---

## MapiCalendar (8 of 8) {#mapicalendar_8}

**Returns:** Aspose::Email::Mapi::

```cpp
MapiCalendar(int64_t storeSupportMask)
```

| Параметр | Описание |
| --- | --- |
| storeSupportMask |  |

