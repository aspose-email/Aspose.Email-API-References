---
title: "Класс AccessControlRule"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Google.AccessControlRule класс. Правило контроля доступа"
type: docs
weight: 14180
url: /ru/net/aspose.email.clients.google/accesscontrolrule/
---
## AccessControlRule class

Правило контроля доступа.

```csharp
public class AccessControlRule : BaseDataObject
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AccessControlRule](accesscontrolrule/#constructor)() | Инициализирует новый экземпляр класса AccessControlRule. |
| [AccessControlRule](accesscontrolrule/#constructor_1)(AclScope, AccessRole) | Инициализирует новый экземпляр класса AccessControlRule. |
| [AccessControlRule](accesscontrolrule/#constructor_2)(string, AclScope, AccessRole) | Инициализирует новый экземпляр класса AccessControlRule. |
| [AccessControlRule](accesscontrolrule/#constructor_3)(string, string, AclScope, AccessRole) | Инициализирует новый экземпляр класса AccessControlRule. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [ETag](../../aspose.email.clients.google/basedataobject/etag/) { get; set; } | ETag (entity tag) — один из нескольких механизмов, которые HTTP предоставляет для проверки веб‑кэша, и который позволяет клиенту выполнять условные запросы. Это делает кэши более эффективными и экономит пропускную способность, поскольку веб‑серверу не нужно отправлять полный ответ, если содержимое не изменилось. ETag также могут использоваться для оптимистичного контроля конкурентности, как способ помочь предотвратить перезапись друг друга при одновременных обновлениях ресурса. |
| virtual [Id](../../aspose.email.clients.google/basedataobject/id/) { get; set; } | Идентификатор ресурса. |
| virtual [Kind](../../aspose.email.clients.google/basedataobject/kind/) { get; } | Тип ресурса |
| [Role](../../aspose.email.clients.google/accesscontrolrule/role/) { get; set; } | Роль, назначенная области. |
| [Scope](../../aspose.email.clients.google/accesscontrolrule/scope/) { get; set; } | Область правила. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email.clients.google/accesscontrolrule/tostring/)() | Возвращает строку, представляющую экземпляр объекта. |

## Поля

| Имя | Описание |
| --- | --- |
| const [AccessControlRuleKind](../../aspose.email.clients.google/accesscontrolrule/accesscontrolrulekind/) | Тип ресурса ("calendar#calendar"). |

### См. также

* class [BaseDataObject](../basedataobject/)
* namespace [Aspose.Email.Clients.Google](../../aspose.email.clients.google/)
* assembly [Aspose.Email](../../)


