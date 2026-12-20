---
title: "Класс SortConditions"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.SortConditions. Предоставляет условия поиска для расширения SORT. Совместим с расширением IMAP SORT, описанным по адресу https//tools.ietf.org/html/rfc5256"
type: docs
weight: 15520
url: /ru/net/aspose.email.clients.imap/sortconditions/
---
## SortConditions class

Предоставляет условия поиска для расширения SORT. Совместимо с расширением SORT IMAP, описанным по адресу https://tools.ietf.org/html/rfc5256

```csharp
public sealed class SortConditions : BaseSearchConditions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SortConditions](sortconditions/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Charset](../../aspose.email.clients.imap/basesearchconditions/charset/) { get; set; } | Получает или задаёт набор символов. Указывает набор символов строк, используемых в критериях поиска. |
| [ReverseBy](../../aspose.email.clients.imap/sortconditions/reverseby/) { get; set; } | Получает или задаёт критерий обратной сортировки. При последовании другому критерию сортировки имеет эффект этого критерия, но в обратном (по убыванию) порядке. Примечание: REVERSE инвертирует только один критерий и не влияет на неявный критерий сортировки "номер последовательности", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не эквивалентна обратному упорядочиванию сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE vs. REVERSE SUBJECT REVERSE DATE. В целом, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering") инвертировать результаты на клиенте, а не выполнять новый SORT. |
| [Since](../../aspose.email.clients.imap/basesearchconditions/since/) { get; set; } | Получает или задаёт дату сообщения, с которой критерий поиска совпадает. |
| [SortBy](../../aspose.email.clients.imap/sortconditions/sortby/) { get; set; } | Получает или задаёт критерий сортировки |
| [Text](../../aspose.email.clients.imap/basesearchconditions/text/) { get; set; } | Получает или задаёт текст темы. |
| [UseUId](../../aspose.email.clients.imap/basesearchconditions/useuid/) { get; set; } | Получает или задаёт значение, указывающее, возвращает ли метод поиска порядковые номера или UID сообщений. |

### См. также

* class [BaseSearchConditions](../basesearchconditions/)
* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


