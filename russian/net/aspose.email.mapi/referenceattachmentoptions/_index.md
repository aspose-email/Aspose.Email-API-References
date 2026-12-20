---
title: "Класс ReferenceAttachmentOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Mapi.ReferenceAttachmentOptions. Параметры ссылочного вложения — ссылки на файл в облачном хранилище, таком как OneDrive, вместо самого файла"
type: docs
weight: 18000
url: /ru/net/aspose.email.mapi/referenceattachmentoptions/
---
## ReferenceAttachmentOptions class

Параметры ссылочного вложения: ссылка на файл в облачном хранилище, например OneDrive, вместо самого файла.

```csharp
public class ReferenceAttachmentOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ReferenceAttachmentOptions](referenceattachmentoptions/)(string, string, string) | Инициализирует новый экземпляр класса `ReferenceAttachmentOptions` со ссылкой, URL и провайдером. |

## Свойства

| Имя | Описание |
| --- | --- |
| [IsFolder](../../aspose.email.mapi/referenceattachmentoptions/isfolder/) { get; set; } | Получает или задает значение, указывающее, является ли ссылочное вложение папкой. Значение по умолчанию — **false**. |
| [OriginalPermissionType](../../aspose.email.mapi/referenceattachmentoptions/originalpermissiontype/) { get; set; } | Получает или задает исходный тип разрешения для ссылочного вложения. Используется для указания исходного уровня доступа до любых изменений. Значение по умолчанию — **None**. |
| [PermissionType](../../aspose.email.mapi/referenceattachmentoptions/permissiontype/) { get; set; } | Получает или задает тип разрешения для ссылочного вложения. Указывает уровень предоставленного доступа. Значение по умолчанию — **AnyoneCanEdit**. |
| [PreviewUrl](../../aspose.email.mapi/referenceattachmentoptions/previewurl/) { get; set; } | Получает или задает URL предварительного просмотра ссылочного вложения. Этот URL можно использовать для создания предварительного просмотра ресурса, если провайдер поддерживает эту функцию. Значение по умолчанию — **Empty**. |
| [ProviderEndpointUrl](../../aspose.email.mapi/referenceattachmentoptions/providerendpointurl/) { get; set; } | Получает или задает URL конечной точки провайдера. Обычно используется для указания базового URL API облачного провайдера. Значение по умолчанию — **Empty**. |
| [ProviderName](../../aspose.email.mapi/referenceattachmentoptions/providername/) { get; set; } | Получает или задает имя провайдера хранилища, например `OneDrive`. |
| [SharedLink](../../aspose.email.mapi/referenceattachmentoptions/sharedlink/) { get; set; } | Получает или задает общую ссылку на файл в облачном хранилище. |
| [ThumbnailUrl](../../aspose.email.mapi/referenceattachmentoptions/thumbnailurl/) { get; set; } | Получает или задает URL миниатюры ссылочного вложения. URL указывает на изображение‑миниатюру ресурса для визуального представления. Значение по умолчанию — **Empty**. |
| [Url](../../aspose.email.mapi/referenceattachmentoptions/url/) { get; set; } | Получает или задает прямой URL файла. |

## Замечания

Передайте экземпляр в [`Add`](../mapiattachmentcollection/add/).

### См. также

* namespace [Aspose.Email.Mapi](../../aspose.email.mapi/)
* assembly [Aspose.Email](../../)


