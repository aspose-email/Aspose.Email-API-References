---
title: "Aspose::Email::Mapi::MapiTask::FromVTodo метод"
linktitle: "FromVTodo"
articleTitle: "FromVTodo"
second_title: "Aspose.Email for C++"
description: "Создаёт экземпляр MapiTask из указанного потока."
type: docs
weight: 20
url: /ru/cpp/aspose.email.mapi/mapitask/fromvtodo/
---

## FromVTodo (1 of 4) {#fromvtodo_1}

Создаёт экземпляр MapiTask из указанного потока.

**Returns:** Returns a MapiTask instance which is loaded from the specified stream.

```cpp
FromVTodo(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, который будет загружен. |

---

## FromVTodo (2 of 4) {#fromvtodo_2}

Создаёт экземпляр MapiTask из указанного потока.

**Returns:** Returns a MapiTask instance which is loaded from the specified stream.

```cpp
FromVTodo(System::SharedPtr < System::IO::Stream > stream, bool detectEncoding)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, который будет загружен. |
| detectEncoding | Определяет кодировку данных, анализируя её маркер порядка байтов (BOM) |

---

## FromVTodo (3 of 4) {#fromvtodo_3}

Создает экземпляр MapiTask из указанного файла .ics.

**Returns:** Returns a MapiTask instance which is loaded from the specified file.

```cpp
FromVTodo(System::String filePath)
```

| Параметр | Описание |
| --- | --- |
| filePath | Путь к файлу, который будет загружен. |

---

## FromVTodo (4 of 4) {#fromvtodo_4}

Создает экземпляр MapiTask из указанного файла .ics.

**Returns:** Returns a MapiTask instance which is loaded from the specified file.

```cpp
FromVTodo(System::String filePath, bool detectEncoding)
```

| Параметр | Описание |
| --- | --- |
| filePath | Путь к файлу, который будет загружен. |
| detectEncoding | Определяет кодировку данных, анализируя её маркер порядка байтов (BOM) |

