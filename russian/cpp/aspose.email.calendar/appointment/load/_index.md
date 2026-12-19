---
title: "Aspose::Email::Calendar::Appointment::Load метод"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "Загружает встречу из потока"
type: docs
weight: 390
url: /ru/cpp/aspose.email.calendar/appointment/load/
---

## Load (1 of 5) {#load_1}

Загружает встречу из потока

**Returns:** A read Appointment

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для загрузки |

---

## Load (2 of 5) {#load_2}

Загружает встречу из потока

**Returns:** A read Appointment

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, bool applyLocalTimeZone)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для загрузки |
| applyLocalTimeZone | Преобразовать время в локальный часовой пояс |

---

## Load (3 of 5) {#load_3}

Загружает встречу из потока

**Returns:** A read Appointment

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < AppointmentLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток для загрузки |
| options | Представляет параметры загрузки встречи. |

---

## Load (4 of 5) {#load_4}

Загружает Appointment из файла. Поддерживаемые форматы файлов: iCalendar

**Returns:** A read Appointment

```cpp
Load(System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| filePath | Путь к файлу |

---

## Load (5 of 5) {#load_5}

Загружает Appointment из файла. Поддерживаемые форматы файлов: iCalendar

**Returns:** A read Appointment .

```cpp
Load(System::String filePath, System::SharedPtr < AppointmentLoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| filePath | Путь к файлу. |
| options | Представляет параметры загрузки встречи AppointmentLoadOptions. |

