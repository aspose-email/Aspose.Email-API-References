---
title: "Aspose::Email::Clients::Imap::SortConditions::get_ReverseBy method"
linktitle: "get_ReverseBy"
articleTitle: "get_ReverseBy"
second_title: "Aspose.Email for C++"
description: "Получает критерий обратной сортировки. При последовании другому критерию сортировки имеет эффект этого критерия, но в обратном (по убыванию) порядке."
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/sortconditions/get_reverseby/
---

## get_ReverseBy {#get_reverseby}

Получает критерии обратной сортировки, за которыми следует другой критерий сортировки, имеет эффект этого критерия, но в обратном (по убыванию) порядке. Примечание: REVERSE инвертирует только один критерий и не влияет на неявный критерий сортировки по "sequence number", если все остальные критерии одинаковы. Следовательно, сортировка REVERSE SUBJECT не то же самое, что обратный порядок сортировки SUBJECT. Это можно избежать, используя дополнительные критерии, например, SUBJECT DATE против REVERSE SUBJECT REVERSE DATE. В целом, однако, лучше (и быстрее, если у клиента есть команда "reverse current ordering"), выполнить обратную сортировку результатов на клиенте, а не отправлять новый SORT.

**Returns:** SortingKey Aspose::Email::Clients::Imap::

```cpp
get_ReverseBy()
```

