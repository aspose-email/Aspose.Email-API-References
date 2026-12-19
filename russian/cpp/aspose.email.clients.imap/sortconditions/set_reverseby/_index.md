---
title: "Aspose::Email::Clients::Imap::SortConditions::set_ReverseBy method"
linktitle: "set_ReverseBy"
articleTitle: "set_ReverseBy"
second_title: "Aspose.Email for C++"
description: "Устанавливает критерий обратной сортировки. При последовании другому критерию сортировки имеет эффект этого критерия, но в обратном (по убыванию) порядке."
type: docs
weight: 30
url: /ru/cpp/aspose.email.clients.imap/sortconditions/set_reverseby/
---

## set_ReverseBy {#set_reverseby}

Устанавливает критерии обратной сортировки, за которыми следует другой критерий сортировки, имеет эффект этого критерия, но в обратном (по убыванию) порядке. Примечание: REVERSE инвертирует только один критерий и не влияет на неявный критерий сортировки по "sequence number", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не то же самое, что обратный порядок сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE против REVERSE SUBJECT REVERSE DATE. В целом, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering"), выполнить обратную сортировку результатов на клиенте, а не отправлять новый SORT.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
set_ReverseBy(SortingKey value)
```

| Параметр | Описание |
| --- | --- |
| значение |  |

