---
title: "Класс Aspose::Email::Mapi::MapiDistributionList"
linktitle: "MapiDistributionList"
articleTitle: "MapiDistributionList"
second_title: "Aspose.Email for C++"
description: "Представляет элемент списка рассылки MAPI."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapidistributionlist/
---

## MapiDistributionList class

**Inherits:** Aspose::Email::Mapi::MapiMessageItemBase

Представляет элемент списка рассылки MAPI.

Этот класс служит оболочкой для MapiMessage, упрощая процесс обработки информации о списках рассылки из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным списков рассылки и их изменения в сообщении MAPI.

В следующем примере показано, как получить объект MapiDistributionList из MapiMessage.

```csharp
var msg = MapiMessage.Load("distributionList.msg");
 
// Проверьте, является ли загруженное сообщение поддерживаемым типом списка рассылки.
if (msg.SupportedType == MapiItemType.DistList)
{
 // Преобразуйте сообщение MAPI в объект MapiDistributionList.
    var mapiDistributionList = (MapiDistributionList)msg.ToMapiMessageItem();
 
 // Отобразите некоторую информацию о списке рассылки.
    Console.WriteLine(mapiDistributionList.DisplayName);
    Console.WriteLine(mapiDistributionList.Members.Count);
}
```

```vb
Dim msg = MapiMessage.Load("distributionList.msg")
 
' Check if the loaded message is a supported distribution list type
If msg.SupportedType = MapiItemType.DistList Then
    ' Convert the MAPI message to a MapiDistributionList object
    Dim mapiDistributionList = DirectCast(msg.ToMapiMessageItem(), MapiDistributionList)
 
 ' Display some distribution list info
    Console.WriteLine(mapiDistributionList.DisplayName)
    Console.WriteLine(mapiDistributionList.Members.Count)
End If
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiDistributionList (3 overloads)](./mapidistributionlist/) | Инициализирует новый экземпляр класса MapiDistributionList. |

## Методы

| Имя | Описание |
| --- | --- |
| [ConvertToMapiMessage](./converttomapimessage/) | Преобразует объект контакта в сообщение MAPI |
| [FromVCF (2 overloads)](./fromvcf/) | Загружает MapiDistributionList из потока VCF. |
| [get_DisplayName](./get_displayname/) | Получает имя списка рассылки, видимое пользователю. |
| [get_Members](./get_members/) | Получает список участников персонального списка рассылки. |
| [GetUnderlyingMessage](./getunderlyingmessage/) | Извлекает базовый объект MapiMessage. |
| [Save (4 overloads)](./save/) | Сохраняет указанный поток. |
| [set_DisplayName](./set_displayname/) | Устанавливает имя списка рассылки, видимое пользователю. |

