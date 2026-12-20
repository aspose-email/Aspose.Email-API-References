---
title: "Класс License"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.License. Предоставляет методы для лицензирования компонента."
type: docs
weight: 16500
url: /ru/net/aspose.email/license/
---
## License class

Предоставляет методы для лицензирования компонента.

```csharp
public class License
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [License](license/)() | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense)(FileInfo) | Лицензирует компонент. |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense_1)(Stream) | Лицензирует компонент. |
| [SetLicense](../../aspose.email/license/setlicense/#setlicense_2)(string) | Лицензирует компонент. |

## Примеры

В этом примере будет предпринята попытка найти файл лицензии с именем MyLicense.lic в папке, содержащей компонент, в папке, содержащей вызывающую сборку, в папке входной сборки, а затем во встроенных ресурсах вызывающей сборки.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

файл jar компонента:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


