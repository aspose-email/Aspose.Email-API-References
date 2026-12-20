---
title: "Класс MapiNote"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.MapiNote. Представляет элемент заметки MAPI (sticky note)."
type: docs
weight: 17490
url: /ru/net/aspose.email.mapi/mapinote/
---
## MapiNote class

Представляет элемент заметки MAPI ("липкая заметка").

```csharp
public sealed class MapiNote : MapiMessageItemBase
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [MapiNote](mapinote/#constructor)() | Инициализирует новый экземпляр класса `MapiNote`. |
| [MapiNote](mapinote/#constructor_1)(string, string) | Инициализирует новый экземпляр класса `MapiNote` с темой и телом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Attachments](../../aspose.email.mapi/mapimessageitembase/attachments/) { get; } | Получает вложения элемента. |
| [Billing](../../aspose.email.mapi/mapimessageitembase/billing/) { get; set; } | Получает или задает информацию о выставлении счета для элемента. |
| [Body](../../aspose.email.mapi/mapimessageitembase/body/) { get; set; } | Получает или задает тело элемента в виде простого текста. |
| [BodyHtml](../../aspose.email.mapi/mapimessageitembase/bodyhtml/) { get; } | Получает тело элемента в виде HTML, преобразованное из [`BodyRtf`](../mapimessageitembase/bodyrtf/); пустая строка, если нет RTF‑тела. |
| [BodyRtf](../../aspose.email.mapi/mapimessageitembase/bodyrtf/) { get; set; } | Получает или задает тело элемента в формате RTF. |
| [BodyType](../../aspose.email.mapi/mapimessageitembase/bodytype/) { get; } | Получает формат тела: обычный текст, HTML или RTF. |
| [Categories](../../aspose.email.mapi/mapimessageitembase/categories/) { get; set; } | Получает или задает категории элемента. |
| virtual [CodePage](../../aspose.email.mapi/mapipropertycontainer/codepage/) { get; } | Получает кодовую страницу ANSI‑строк объекта. |
| [Color](../../aspose.email.mapi/mapinote/color/) { get; set; } | Получает или задает цвет фона заметки. |
| [Companies](../../aspose.email.mapi/mapimessageitembase/companies/) { get; set; } | Получает или задает названия компаний, связанных с элементом. |
| [CreationDate](../../aspose.email.mapi/mapinote/creationdate/) { get; set; } | Получает или задает дату и время создания заметки. |
| [Height](../../aspose.email.mapi/mapinote/height/) { get; set; } | Получает или задает высоту окна заметки в пикселях. |
| virtual [ItemId](../../aspose.email.mapi/mapimessageitembase/itemid/) { get; } | Получает идентификатор элемента на почтовом сервере для элементов, полученных с сервера; `null` в остальных случаях. |
| [MessageClass](../../aspose.email.mapi/mapimessageitembase/messageclass/) { get; set; } | Получает или задает класс сообщения элемента, например `IPM.Note` для электронного письма. Класс определяет тип элемента. |
| [Mileage](../../aspose.email.mapi/mapimessageitembase/mileage/) { get; set; } | Получает или задает информацию о пробеге элемента. |
| [NamedProperties](../../aspose.email.mapi/mapimessageitembase/namedproperties/) { get; } | Получает именованные свойства элемента. |
| [NamedPropertyMapping](../../aspose.email.mapi/mapimessageitembase/namedpropertymapping/) { get; } | Получает сопоставление между именованными свойствами и тегами, под которыми они хранятся. |
| virtual [Properties](../../aspose.email.mapi/mapipropertycontainer/properties/) { get; } | Получает все свойства объекта. |
| [PropertyStream](../../aspose.email.mapi/mapimessageitembase/propertystream/) { get; } | Получает поток свойств элемента. |
| [Recipients](../../aspose.email.mapi/mapimessageitembase/recipients/) { get; set; } | Получает или задает получателей элемента. |
| [Sensitivity](../../aspose.email.mapi/mapimessageitembase/sensitivity/) { get; set; } | Получает или задает чувствительность элемента: normal, personal, private или confidential. |
| [Subject](../../aspose.email.mapi/mapimessageitembase/subject/) { get; set; } | Получает или задает тему сообщения. |
| [SubjectPrefix](../../aspose.email.mapi/mapimessageitembase/subjectprefix/) { get; } | Получает префикс темы, например `RE: ` или `FW: `. |
| [SubStorages](../../aspose.email.mapi/mapimessageitembase/substorages/) { get; } | Получает подхранилища элемента. |
| [SupportedType](../../aspose.email.mapi/mapimessageitembase/supportedtype/) { get; } | Получает тип элемента, определяемый его классом сообщения. |
| [Width](../../aspose.email.mapi/mapinote/width/) { get; set; } | Получает или задает ширину окна заметки в пикселях. |
| [XPosition](../../aspose.email.mapi/mapinote/xposition/) { get; set; } | Получает или задает расстояние окна заметки от левого края экрана в пикселях. |
| [YPosition](../../aspose.email.mapi/mapinote/yposition/) { get; set; } | Получает или задает расстояние окна заметки от верхнего края экрана в пикселях. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Load](../../aspose.email.mapi/mapinote/load/#load)(Stream) | Загружает `MapiNote` из указанного потока. |
| static [Load](../../aspose.email.mapi/mapinote/load/#load_1)(string) | Загружает `MapiNote` из указанного файла. |
| virtual [Dispose](../../aspose.email.mapi/mapimessageitembase/dispose/)() | Освобождает ресурсы, используемые элементом. |
| override [GetProperty](../../aspose.email.mapi/mapimessageitembase/getproperty/)(PropertyDescriptor) | Получает MAPI‑свойство элемента по его дескриптору. |
| [GetPropertyBoolean](../../aspose.email.mapi/mapipropertycontainer/getpropertyboolean/)(long) | Получает значение свойства как Boolean. |
| [GetPropertyBytes](../../aspose.email.mapi/mapipropertycontainer/getpropertybytes/)(long) | Получает значение свойства как массив байтов. |
| [GetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/getpropertydatetime/)(long) | Получает значение свойства как дату и время. |
| [GetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/getpropertyint32/)(long) | Получает значение свойства как 32‑битное целое число. |
| [GetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/getpropertylong/)(long) | Получает значение свойства как 64‑битное целое число. |
| [GetPropertyShort](../../aspose.email.mapi/mapipropertycontainer/getpropertyshort/)(long) | Получает значение свойства как 16‑битное целое число. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long) | Получает значение свойства как строку. |
| [GetPropertyString](../../aspose.email.mapi/mapipropertycontainer/getpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [GetUnderlyingMessage](../../aspose.email.mapi/mapinote/getunderlyingmessage/)() | Получает базовый объект MapiMessage. |
| [IsStoreUnicodeOk](../../aspose.email.mapi/mapipropertycontainer/isstoreunicodeok/)() | Определяет, хранятся ли строковые свойства объекта в Unicode. |
| [RemoveProperty](../../aspose.email.mapi/mapimessageitembase/removeproperty/)(long) | Удаляет свойство из элемента, включая его сопоставление именованных свойств. |
| [Save](../../aspose.email.mapi/mapinote/save/#save)(Stream) | Сохраняет этот `MapiNote` в указанный поток. |
| [Save](../../aspose.email.mapi/mapinote/save/#save_2)(string) | Сохраняет этот `MapiNote` в указанный файл. |
| [Save](../../aspose.email.mapi/mapinote/save/#save_1)(Stream, NoteSaveFormat) | Сохраняет заметку в поток в указанном формате. Поддерживается только MSG. |
| [Save](../../aspose.email.mapi/mapinote/save/#save_3)(string, NoteSaveFormat) | Сохраняет заметку в файл в указанном формате. Поддерживается только MSG. |
| [SaveAsync](../../aspose.email.mapi/mapinote/saveasync/#saveasync)(Stream, NoteSaveFormat, CancellationToken) | Асинхронно сохраняет этот `MapiNote` в указанный поток, используя указанный формат. Поддерживаемый формат сохранения — MSG. |
| [SaveAsync](../../aspose.email.mapi/mapinote/saveasync/#saveasync_1)(string, NoteSaveFormat, CancellationToken) | Асинхронно сохраняет этот `MapiNote` в файл, используя указанный формат. Поддерживаемый формат сохранения — MSG. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType) | Устанавливает тело элемента в указанном формате. |
| virtual [SetBodyContent](../../aspose.email.mapi/mapimessageitembase/setbodycontent/)(string, BodyContentType, bool) | Устанавливает тело элемента в указанном формате, при необходимости сжимая его. |
| [SetBodyRtf](../../aspose.email.mapi/mapimessageitembase/setbodyrtf/)(string, bool) | Устанавливает тело элемента в формате RTF, при необходимости сжимая его. |
| [SetMessageFlags](../../aspose.email.mapi/mapimessageitembase/setmessageflags/)(MapiMessageFlags) | Устанавливает флаги сообщения, такие как прочитано или неотправлено. |
| virtual [SetProperty](../../aspose.email.mapi/mapipropertycontainer/setproperty/)(MapiProperty) | Добавляет свойство или заменяет свойство с тем же тегом. |
| override [SetProperty](../../aspose.email.mapi/mapimessageitembase/setproperty/)(PropertyDescriptor, object) | Устанавливает значение свойства MAPI элемента. |
| [TryGetPropertyData](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydata/)(long) | Получает значение свойства как массив байтов. |
| [TryGetPropertyDateTime](../../aspose.email.mapi/mapipropertycontainer/trygetpropertydatetime/)(long, ref DateTime) | Получает значение свойства как дату и время, если свойство существует. |
| [TryGetPropertyInt32](../../aspose.email.mapi/mapipropertycontainer/trygetpropertyint32/)(long, ref int) | Получает значение свойства как 32‑битное целое число, если свойство существует. |
| [TryGetPropertyLong](../../aspose.email.mapi/mapipropertycontainer/trygetpropertylong/)(long, ref long) | Получает значение свойства как 64‑битное целое число, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long) | Получает значение свойства как строку. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, int) | Получает значение свойства как строку, декодируя ANSI‑строку с указанной кодовой страницей. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string) | Получает значение свойства как строку, если свойство существует. |
| [TryGetPropertyString](../../aspose.email.mapi/mapipropertycontainer/trygetpropertystring/)(long, ref string, int) | Получает значение свойства как строку, если свойство существует, декодируя ANSI‑строку с указанной кодовой страницей. |
| static [LoadAsync](../../aspose.email.mapi/mapinote/loadasync/#loadasync)(Stream, CancellationToken) | Асинхронно загружает `MapiNote` из указанного потока. |
| static [LoadAsync](../../aspose.email.mapi/mapinote/loadasync/#loadasync_1)(string, CancellationToken) | Асинхронно загружает `MapiNote` из указанного файла. |

## Замечания

Этот класс служит обёрткой для [`MapiMessage`](../mapimessage/), упрощая процесс работы с информацией о заметках из свойств MAPI. Он предоставляет более интуитивный интерфейс для доступа к данным заметки и их изменения в сообщении MAPI.

## Примеры

В следующем примере показано, как получить объект `MapiNote` из [`MapiMessage`](../mapimessage/).

[C#]

```csharp
var msg = MapiMessage.Load("note.msg");

// Проверьте, является ли загруженное сообщение поддерживаемым типом заметки
if (msg.SupportedType == MapiItemType.Note)
{
    // Преобразуйте сообщение MAPI в объект MapiNote
    var mapiNote = (MapiNote)msg.ToMapiMessageItem();
    
    // Отобразите некоторую информацию о заметке
    Console.WriteLine(mapiNote.Color);
    Console.WriteLine(mapiNote.Body);
}
```

[Visual Basic]

```csharp
Dim msg = MapiMessage.Load("note.msg")

' Check if the loaded message is a supported note type
If msg.SupportedType = MapiItemType.Note Then
    ' Convert the MAPI message to a MapiNote object
    Dim mapiNote = DirectCast(msg.ToMapiMessageItem(), MapiNote)
    
    ' Display some note info
    Console.WriteLine(mapiNote.Color)
    Console.WriteLine(mapiNote.Body)
End If
```

### См. также

* class [MapiMessageItemBase](../mapimessageitembase/)
* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


