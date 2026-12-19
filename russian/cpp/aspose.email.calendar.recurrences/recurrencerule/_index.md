---
title: "Aspose::Email::Calendar::Recurrences::RecurrenceRule класс"
linktitle: "RecurrenceRule"
articleTitle: "RecurrenceRule"
second_title: "Aspose.Email for C++"
description: "Представляет одно правило повторения или исключения в шаблоне повторения."
type: docs
weight: 10
url: /ru/cpp/aspose.email.calendar.recurrences/recurrencerule/
---

## RecurrenceRule class

Представляет одно правило повторения или исключения в шаблоне повторения.

Соответствует части RRULE или EXRULE в iCalendar.

Чтобы построить правило повторения, обычно необходимо:

1. Укажите тип правила в Frequency.

2. Укажите, как заканчивается шаблон повторения, используя EndType, Count или Until.

3. Укажите значения в одной или нескольких коллекциях ByXXX.

Обратите внимание, что если значения части правила ByXXX находятся за пределами доступного диапазона (например, BYMONTHDAY=30 в феврале), они просто игнорируются.

Информация, не содержащаяся в правиле, необходимая для определения различных времени начала и дат экземпляров повторения, берётся из CalendarRecurrence::StartDate. Например, "FREQ=YEARLY;BYMONTH=1" не указывает конкретный день месяца или время. Эта информация будет такой же, как указано в DTSTART.

Части правила ByXXX изменяют повторение определённым образом. Части ByXXX для периода времени, который равен или превышает частоту, обычно уменьшают или ограничивают количество генерируемых повторений. Например, "FREQ=DAILY;BYMONTH=1" уменьшает количество экземпляров повторения с всех дней (если тег BYMONTH отсутствует) до всех дней января. Части ByXXX для периода времени, меньшего частоты, обычно увеличивают или расширяют количество повторений. Например, "FREQ=YEARLY;BYMONTH=1,2" увеличивает количество дней в ежегодном наборе повторений с 1 (если тег BYMONTH отсутствует) до 2.

Если указано несколько частей правила ByXXX, то после оценки указанных частей правила Frequency и Interval части ByXXX применяются к текущему набору оцененных вхождений в следующем порядке: ByMonth, ByWeekNo, ByYearDay, ByMonthDay, ByDay, ByHour, ByMinute, BySecond и BySetPos; затем оцениваются Count и Until.

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RecurrenceRule](./recurrencerule/) | Инициализирует новый экземпляр класса RecurrenceRule. |

## Методы

| Имя | Описание |
| --- | --- |
| [Equals (2 overloads)](./equals/) | Определяет, равен ли указанный RecurrenceRule этому экземпляру. |
| [FromiCalendar](./fromicalendar/) |  |
| [GenerateOccurrences](./generateoccurrences/) |  |
| [get_ByDay](./get_byday/) | Получает значение by day. |
| [get_ByHour](./get_byhour/) | Получает значение by hour. |
| [get_ByMinute](./get_byminute/) | Получает значение by minute. |
| [get_ByMonth](./get_bymonth/) | Получает значение by month. |
| [get_ByMonthDay](./get_bymonthday/) | Получает значение by month day. |
| [get_BySecond](./get_bysecond/) | Получает значение by second. |
| [get_BySetPos](./get_bysetpos/) | Получает значение by set pos. |
| [get_ByWeekNo](./get_byweekno/) | Получает значение by week no. |
| [get_ByYearDay](./get_byyearday/) | Получает значение by year day. |
| [get_Count](./get_count/) | Получает значение count. |
| [get_EndType](./get_endtype/) | Получает тип завершения. |
| [get_Frequency](./get_frequency/) | Получает тип правила повторения. |
| [get_FriendlyText](./get_friendlytext/) | Получает удобочитаемый текст правила. |
| [get_Interval](./get_interval/) | Получает значение interval. |
| [get_Until](./get_until/) | Получает значение until. |
| [get_WeekStart](./get_weekstart/) | Получает начальный день недели. |
| [GetDayOfWeekString](./getdayofweekstring/) |  |
| [GetHashCode](./gethashcode/) | GetHashCode возвращает хеш-функцию для этого объекта. |
| [IsValidByxxx](./isvalidbyxxx/) | Проверяет дату на соответствие условиям BYxxx |
| [set_Count](./set_count/) | Устанавливает значение count. |
| [set_EndType](./set_endtype/) | Устанавливает тип завершения. |
| [set_Frequency](./set_frequency/) | Устанавливает тип правила повторения. |
| [set_Interval](./set_interval/) | Устанавливает значение interval. |
| [set_Until](./set_until/) | Устанавливает значение until. |
| [set_WeekStart](./set_weekstart/) | Устанавливает начальный день недели. |
| [ToiCalendar](./toicalendar/) |  |

