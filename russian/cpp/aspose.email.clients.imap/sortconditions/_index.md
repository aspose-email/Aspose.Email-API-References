---
title: "Aspose::Email::Clients::Imap::SortConditions класс"
linktitle: "SortConditions"
articleTitle: "SortConditions"
second_title: "Aspose.Email for C++"
description: "Предоставляет условия поиска для расширения SORT."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/sortconditions/
---

## SortConditions class

**Inherits:** Aspose::Email::Clients::Imap::BaseSearchConditions

Предоставляет условия поиска для расширения SORT. Совместим с расширением SORT IMAP, описанным по адресу https://tools.ietf.org/html/rfc5256

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SortConditions](./sortconditions/) |  |

## Методы

| Имя | Описание |
| --- | --- |
| [get_ReverseBy](./get_reverseby/) | Получает критерии обратной сортировки, за которыми следует другой критерий сортировки, имеет эффект этого критерия, но в обратном (по убыванию) порядке. Примечание: REVERSE инвертирует только один критерий и не влияет на неявный критерий сортировки по "sequence number", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не то же самое, что обратный порядок сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE против REVERSE SUBJECT REVERSE DATE. В целом, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering"), выполнить обратную сортировку результатов на клиенте, а не отправлять новый SORT. |
| [get_SortBy](./get_sortby/) | Получает критерии сортировки |
| [set_ReverseBy](./set_reverseby/) | Устанавливает критерии обратной сортировки, за которыми следует другой критерий сортировки, имеет эффект этого критерия, но в обратном (по убыванию) порядке. Примечание: REVERSE инвертирует только один критерий и не влияет на неявный критерий сортировки по "sequence number", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не то же самое, что обратный порядок сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE против REVERSE SUBJECT REVERSE DATE. В целом, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering"), выполнить обратную сортировку результатов на клиенте, а не отправлять новый SORT. |
| [set_SortBy](./set_sortby/) | Устанавливает критерии сортировки |

