---
title: "HeaderType"
second_title: "Aspose.Email for Android via Java API Reference"
description: "Представляет стандарты Интернета и RFC, определяющие поля заголовков, которые могут встречаться в интернет‑почтовых сообщениях."
type: docs
weight: 157
url: /ru/androidjava/com.aspose.email/headertype/
---

**Inheritance:**
java.lang.Object
```
public final class HeaderType
```

Представляет стандарты Интернета и RFC, определяющие поля заголовков, которые могут встречаться в интернет‑почтовых сообщениях.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | Возвращает логическое значение, указывающее, равен ли переданный объект obj этому. |
| [getApparentlyTo()](#getApparentlyTo--) | Вставляется при отправке электронного письма, когда в оригинальном сообщении отсутствует получатель 'To:'. |
| [getApprovedBy()](#getApprovedBy--) | Имя модератора почтовой рассылки, в которую отправлено это сообщение; необходимо при публикации, отправляемой в модерируемую рассылку, чтобы разрешить её распространение среди участников списка. |
| [getBcc()](#getBcc--) | Копия электронного письма, отправляемая одному или нескольким получателям без ведома основных получателей. |
| [getCC()](#getCC--) | Этот заголовок можно рассматривать как расширение поля 'To:', поскольку он используется для указания дополнительных получателей. |
| [getClass()](#getClass--) |  |
| [getComments()](#getComments--) | Это свободно формируемое поле заголовка, определённое в RFC2822. |
| [getContentTransferEncoding()](#getContentTransferEncoding--) | Третий из заголовков, связанных с MIME. |
| [getContentType()](#getContentType--) | 'Content-Type' определяет формат содержимого (кодировка символов и т.д.). Обратите внимание, что значения этого заголовка определяются по‑разному в RFC1049 и в MIME (RFC2045). |
| [getDate()](#getDate--) | Этот заголовок указывает дату (и время), обычно дату создания и отправки сообщения. |
| [getDispositionNotificationTo()](#getDispositionNotificationTo--) | Когда поле DispositionNotificationTo установлено, делается запрос на MDN (уведомление о доставке сообщения). |
| [getFollowupTo()](#getFollowupTo--) | Используется в Usenet News для указания, что дальнейшие обсуждения (=follow-up) статьи должны направляться в другой набор групп новостей, отличающийся от группы, к которой была направлена статья-ответ. |
| [getFrom()](#getFrom--) | Это поле содержит идентификацию лица(лиц), желавших отправить это сообщение. |
| [getImportance()](#getImportance--) | Получает важность. |
| [getInReplyTo()](#getInReplyTo--) | Ссылка на сообщение, к которому данное сообщение является ответом. |
| [getMIMEVersion()](#getMIMEVersion--) | Индикатор того, что это сообщение отформатировано согласно стандарту MIME, и указание, какая версия MIME используется. |
| [getMessageID()](#getMessageID--) | Уникальный идентификатор этого сообщения. |
| [getNewsgroups()](#getNewsgroups--) | В Usenet News: группа(ы), в которую был размещён этот материал. |
| [getReceived()](#getReceived--) | След MTAs, через которые прошло сообщение. |
| [getReferences()](#getReferences--) | Ссылка на другие связанные сообщения. |
| [getReplyTo()](#getReplyTo--) | Это поле заголовка предназначено для указания, куда отправитель хочет получать ответы. |
| [getReturnPath()](#getReturnPath--) | Используется для передачи информации из атрибута конверта MAIL FROM при окончательной доставке, когда сообщение покидает SMTP‑окружение, в котором используется 'MAIL FROM'. |
| [getReturnReceiptTo()](#getReturnReceiptTo--) | Отправитель может запросить подтверждение получения, включив это поле заголовка. |
| [getSender()](#getSender--) | Лицо или агент, отправляющий сообщение в сеть, если оно отличается от указанного в поле заголовка From:. |
| [getSensitivity()](#getSensitivity--) | Получает чувствительность. |
| [getSubject()](#getSubject--) | Заголовок, подзаголовок, тема. |
| [getTo()](#getTo--) | Основные получатели. |
| [getXConfirmReadingTo()](#getXConfirmReadingTo--) | Этот заголовок запрашивает автоматическое уведомление о подтверждении, когда сообщение получено или прочитано. |
| [getXMailer()](#getXMailer--) | Информация о клиентском программном обеспечении отправителя. |
| [hashCode()](#hashCode--) | Служит хеш-функцией для определённого типа. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) | Возвращает String, представляющий текущий Object. |
| [toString(HeaderType type)](#toString-com.aspose.email.HeaderType-) | Выполняет неявное преобразование из [HeaderType](../../com.aspose.email/headertype) в String. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Возвращает логическое значение, указывающее, равен ли переданный объект obj этому.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| obj | java.lang.Object | Объект HeaderType для сравнения. |

**Returns:**
boolean — Возвращает true, если объекты равны, иначе возвращает false
### getApparentlyTo() {#getApparentlyTo--}
```
public static HeaderType getApparentlyTo()
```


Вставляется при отправке письма, когда в оригинальном сообщении нет получателя 'To:'. Это приводит к тому, что получатели, полученные из конверта, перечисляются в заголовке сообщения. Такое поведение не совсем корректно, MTA не должны изменять заголовки (за исключением вставки строк Received), и в некоторых случаях это может привести к раскрытию Bcc‑получателей ненадлежащим получателям, не являющимся Bcc. Пример: Apparently-To: someone@somedomain.com Нестандартный заголовок, использование которого не рекомендуется, упомянут в RFC1211.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getApprovedBy() {#getApprovedBy--}
```
public static HeaderType getApprovedBy()
```


Имя модератора рассылки, в которую отправлено это сообщение; необходимо при публикации, отправляемой в модерируемую рассылку, чтобы разрешить её распространение среди участников списка. Пример: Approved-By: someone@somedomain.com Нестандартный для использования в электронной почте. Определено в RFC1036.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getBcc() {#getBcc--}
```
public static HeaderType getBcc()
```


Копия электронного сообщения, отправляемая одному или нескольким получателям без ведома основных получателей. Основные получатели перечислены в строках To: и Cc:. Это полезно, если вы хотите скопировать сообщение многим людям, не позволяя каждому видеть, кто являются другими получателями. Если вы видите этот заголовок во входящей почте, что‑то неправильно, поскольку он не появляется в заголовках.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getCC() {#getCC--}
```
public static HeaderType getCC()
```


Этот заголовок можно рассматривать как расширение поля 'To:', поскольку он используется для указания дополнительных получателей. В этом случае копия электронного сообщения, отправленная получателю, содержит адрес получателя в самом сообщении. Это полезно, если вы хотите скопировать сообщение многим людям, позволяя каждому видеть, кто являются другими получателями; в отличие от Bcc, описанного выше. Этот заголовок действительно появляется во входящей почте. Пример: Cc: gboyd@netcom.com

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getComments() {#getComments--}
```
public static HeaderType getComments()
```


Это свободно формируемое поле заголовка, определённое в RFC2822. Заголовок используется для размещения пояснительного текста в части заголовка электронного сообщения. Поле может содержать произвольный текст. Пример: Comments: Authenticated sender is someone@somedonmain.com.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getContentTransferEncoding() {#getContentTransferEncoding--}
```
public static HeaderType getContentTransferEncoding()
```


Третий из заголовков, связанных с MIME. Указывает метод кодирования, используемый в теле MIME‑сообщения. Он не имеет прямого отношения к доставке электронной почты, но влияет на то, как программы, поддерживающие MIME, интерпретируют содержимое сообщения. Определено в RFC2045. Content-Transfer-Encoding: 8bit Content-transfer-encoding: 7BIT Content-Transfer-Encoding: 7bit Content-Transfer-Encoding: base64 Content-Transfer-Encoding: quoted-printable

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getContentType() {#getContentType--}
```
public static HeaderType getContentType()
```


Заголовок 'Content-Type' определяет формат содержимого (набор символов и т.д.). Обратите внимание, что значения этого заголовка определяются по‑разному в RFC1049 и в MIME (RFC2045). Ищите заголовок MIME-version:, чтобы понять, следует ли интерпретировать Content-Type согласно RFC1049 или согласно MIME (RFC2045). При генерации письма следует использовать определение MIME. Исторически поле Content-Type было предложено в RFC1049. В нём Content-Type не различал тип и подтип, как это делает RFC2045. Пример: Content-Type: text/plain; charset='us-ascii' Content-type: text/plain; charset=US-ASCII Content-Type: text/plain; charset='iso-8859-1' Content-Type: text/plain; charset=koi8-r Content-Type: text/plain; charset=unknown-8bit

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getDate() {#getDate--}
```
public static HeaderType getDate()
```


Этот заголовок указывает дату (и время), обычно дату, когда сообщение было составлено и отправлено. В почтовых системах X.400 — время, когда сообщение было отправлено. Некоторые интернет‑почтовые системы также используют дату отправки сообщения. Если этот заголовок опущен компьютером отправителя, его может добавить почтовый сервер или даже другое устройство по пути. Что вы, возможно, не знаете, так это то, что информация в строке 'Date:' берётся из времени на компьютере отправителя, которое может быть установлено неверно. Кроме того, заголовок 'Date:' обычно не указывает время отправки сообщения, а только время его составления. Дата представлена в виде: трёхбуквенный день недели (Sun‑Sat), номер дня (1‑31) dd, трёхбуквенное название месяца, четырёхзначный год yyyy, затем время (24‑часовое) hh:mm:ss и зона zzz. Часовой пояс (zzz) задаётся либо трёхбуквенным обозначением, либо локальным смещением в часах и минутах от UTC (Universal Time Coordinated — старое Greenwich Mean Time). Символ '-' обозначает запад от UTC, а '+' — восток. Стандартных определений часовых поясов, похоже, не существует. Многие версии UNIX понимают широкий диапазон сокращений, но самый полный список, который я нашёл, — это элемент Timezone в руководстве GNU tar и документация к модулю Perl для работы с датами TIMEZONES. Пример: Date: Tue, 9 Jan 2001 23:40:00 -0800 Date: Sun, 1 Apr 2001 22:52:04 EDT Date: Mon, 2 Apr 2001 16:02:19 +0200 Date: Fri, 30 Mar 2001 10:47:15 -0800

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getDispositionNotificationTo() {#getDispositionNotificationTo--}
```
public static HeaderType getDispositionNotificationTo()
```


Когда поле DispositionNotificationTo установлено, делается запрос на MDN (Message Delivery Notification). Почтовое программное обеспечение получателя (Outlook, Eudora и т.д.) может тихо игнорировать запрос или запросить у пользователя разрешение на отправку MDN. Гарантии получения 'return-receipt' нет. Поле DispositionNotificationTo является де‑факто стандартом для запроса подтверждений о получении (т.е. MDN или уведомлений о доставке сообщения).

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getFollowupTo() {#getFollowupTo--}
```
public static HeaderType getFollowupTo()
```


Используется в Usenet News для указания, что дальнейшие обсуждения (=follow‑up) статьи должны вестись в другом наборе групп новостей, отличном от группы, к которой была отправлена статья‑ответ. Наиболее распространённый случай — когда статья размещена в нескольких группах, а последующие обсуждения должны происходить только в одной из них. Определено в RFC 1036: 2.2.3, не стандартизировано для использования в e‑mail.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getFrom() {#getFrom--}
```
public static HeaderType getFrom()
```


Это поле содержит идентификацию лица(лиц), желающих отправить данное сообщение. Процесс создания сообщения должен по умолчанию заполнять это поле единственным аутентифицированным адресом машины, указывающим АГЕНТА (человек, система или процесс), составляющего сообщение. Если это не сделано, поле 'Sender:' ДОЛЖНО присутствовать. Если поле 'From:' заполняется таким образом, поле 'Sender:' является необязательным и дублирует поле 'From:'. Пример: From: 'Mr. Some One' someone@somedomain.com

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getImportance() {#getImportance--}
```
public static HeaderType getImportance()
```


Получает важность.

Значение: Важность.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getInReplyTo() {#getInReplyTo--}
```
public static HeaderType getInReplyTo()
```


Ссылка на сообщение, к которому данное сообщение является ответом.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getMIMEVersion() {#getMIMEVersion--}
```
public static HeaderType getMIMEVersion()
```


Индикатор того, что сообщение отформатировано согласно стандарту MIME, а также указание версии MIME, используемой в сообщении. Определено в RFC 2045.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getMessageID() {#getMessageID--}
```
public static HeaderType getMessageID()
```


Уникальный идентификатор этого сообщения. Определено в RFC 822: 4.6.1, RFC 1036: 2.1.5.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getNewsgroups() {#getNewsgroups--}
```
public static HeaderType getNewsgroups()
```


В Usenet News: группа(ы), в которую была размещена статья. Некоторые системы также включают этот заголовок в e‑mail, хотя он там не стандартизирован. К сожалению, в e‑mail этот заголовок может использоваться с тремя разными и противоречивыми значениями: (a) Указывает получателя‑группу новостей для статьи/сообщения, отправленного одновременно по e‑mail и в Usenet News. (b) В сообщении, адресованном шлюзам «mail‑to‑news», указывает группы новостей, в которые сообщение должно быть размещено. (c) В персональном ответе на статью в группе новостей указывает группу, в которой возникло обсуждение. Определено в RFC 1036: 2.1.3, не стандартизировано и вызывает споры при использовании в e‑mail.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReceived() {#getReceived--}
```
public static HeaderType getReceived()
```


След трассировки MTAs, через которые прошло сообщение. Определено в RFC 822.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReferences() {#getReferences--}
```
public static HeaderType getReferences()
```


Ссылка на другие связанные сообщения.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReplyTo() {#getReplyTo--}
```
public static HeaderType getReplyTo()
```


Это поле заголовка предназначено для указания, куда отправитель хочет получать ответы. К сожалению, это неоднозначно, поскольку существуют разные типы ответов, которые отправитель может желать отправлять на разные адреса. В частности, существуют личные ответы, предназначенные только для одного человека, и групповые ответы, предназначенные для всей группы людей, читающих сообщение, на которое отвечают (часто это список рассылки, имя группы новостей здесь не может появиться из‑за иной синтаксической формы, см. 'FollowupTo').

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReturnPath() {#getReturnPath--}
```
public static HeaderType getReturnPath()
```


Используется для передачи информации из атрибута конверта MAIL FROM при окончательной доставке, когда сообщение покидает SMTP‑окружение, в котором используется 'MAIL FROM'. ///

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getReturnReceiptTo() {#getReturnReceiptTo--}
```
public static HeaderType getReturnReceiptTo()
```


Отправитель может запросить уведомление о получении, включив это поле заголовка. Уведомление о получении отправляется на адрес Return-Path письма, а не на адрес, указанный в поле заголовка Return-Receipt-To. Это поле заголовка нестандартно и в большинстве случаев не поддерживается. Вместо него используйте Disposition-Notification-To. Даже при поддержке нет гарантии, что уведомление будет отправлено.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getSender() {#getSender--}
```
public static HeaderType getSender()
```


Лицо или агент, отправляющий сообщение в сеть, если оно отличается от указанного в поле заголовка From:. Должно быть аутентифицировано согласно RFC 822, но какой тип аутентификации не ясен.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getSensitivity() {#getSensitivity--}
```
public static HeaderType getSensitivity()
```


Получает чувствительность.

Значение: Чувствительность.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getSubject() {#getSubject--}
```
public static HeaderType getSubject()
```


Заголовок, тема, предмет. Часто используется как индикатор ветки для сообщений, отвечающих или комментирующих другие сообщения.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getTo() {#getTo--}
```
public static HeaderType getTo()
```


Основные получатели. Пример: To: someone@somedomain.com

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getXConfirmReadingTo() {#getXConfirmReadingTo--}
```
public static HeaderType getXConfirmReadingTo()
```


Этот заголовок запрашивает автоматическое уведомление о подтверждении при получении или чтении сообщения. Обычно он игнорируется; предположительно какое‑то программное обеспечение обрабатывает его.

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### getXMailer() {#getXMailer--}
```
public static HeaderType getXMailer()
```


Информация о клиентском программном обеспечении отправителя. Пример: X-Mailer: Aspose.Email

**Returns:**
[HeaderType](../../com.aspose.email/headertype)
### hashCode() {#hashCode--}
```
public int hashCode()
```


Служит хеш-функцией для определённого типа.

**Returns:**
int - Хеш-код для текущего Object.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```


Возвращает String, представляющий текущий Object.

**Returns:**
java.lang.String - String, представляющий текущий Object.
### toString(HeaderType type) {#toString-com.aspose.email.HeaderType-}
```
public static String toString(HeaderType type)
```


Выполняет неявное преобразование из [HeaderType](../../com.aspose.email/headertype) в String.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| type | [HeaderType](../../com.aspose.email/headertype) | Объект 'HeaderType' для преобразования. |

**Returns:**
java.lang.String — результат преобразования.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

