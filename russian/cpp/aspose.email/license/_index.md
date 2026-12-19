---
title: "Класс Aspose::Email::License"
linktitle: "License"
articleTitle: "License"
second_title: "Aspose.Email for C++"
description: "Предоставляет методы лицензирования компонента."
type: docs
weight: 10
url: /ru/cpp/aspose.email/license/
---

## License class

Предоставляет методы лицензирования компонента.

В этом примере будет предпринята попытка найти файл лицензии с именем MyLicense.lic в папке, содержащей

<ms> компонент, в папке, содержащей вызывающую сборку, в папке основной сборки и затем во встроенных ресурсах вызывающей сборки.

```cpp
[C#]
@verbatim 
License license = new License();
license.SetLicense("MyLicense.lic");
 
 
[Visual Basic]
 
Dim license As license = New license
License.SetLicense("MyLicense.lic")
@endverbatim
```

</ms>

<java> файл jar компонента:

```cpp
License license = new License();
license.setLicense("MyLicense.lic");
```

</java>

## Конструкторы

| Имя | Описание |
| --- | --- |
| [License](./license/) | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [get_IsLicensed](./get_islicensed/) |  |
| [SetLicense (3 overloads)](./setlicense/) | Лицензирует компонент. |

