---
title: "RulePredicates"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет предикат правила"
type: docs
weight: 646
url: /ru/java/com.aspose.email/rulepredicates/
---

**Inheritance:**
java.lang.Object
```
public final class RulePredicates
```

Представляет предикат правила
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [RulePredicates()](#RulePredicates--) | Создаёт новый экземпляр класса [RulePredicates](../../com.aspose.email/rulepredicates) |
## Методы

| Метод | Описание |
| --- | --- |
| [containsBodyStrings()](#containsBodyStrings--) | Получает или задаёт строки, которые появляются в теле входящих сообщений, чтобы условие или исключение применялись. |
| [containsBodyStrings(System.Collections.Specialized.StringCollection value)](#containsBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт строки, которые появляются в теле входящих сообщений, чтобы условие или исключение применялись. |
| [containsHeaderStrings()](#containsHeaderStrings--) | Получает или задаёт строки, которые появляются в заголовках входящих сообщений, чтобы условие или исключение применялись. |
| [containsHeaderStrings(System.Collections.Specialized.StringCollection value)](#containsHeaderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт строки, которые появляются в заголовках входящих сообщений, чтобы условие или исключение применялись. |
| [containsRecipientStrings()](#containsRecipientStrings--) | Получает или задаёт строки, которые появляются в свойствах ToRecipients или CcRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [containsRecipientStrings(System.Collections.Specialized.StringCollection value)](#containsRecipientStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт строки, которые появляются в свойствах ToRecipients или CcRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [containsSenderStrings()](#containsSenderStrings--) | Получает или задаёт строки, которые появляются в свойстве From входящих сообщений, чтобы условие или исключение применялись |
| [containsSenderStrings(System.Collections.Specialized.StringCollection value)](#containsSenderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт строки, которые появляются в свойстве From входящих сообщений, чтобы условие или исключение применялись |
| [containsSubjectOrBodyStrings()](#containsSubjectOrBodyStrings--) | Получает или задаёт строки, которые появляются либо в теле, либо в теме входящих сообщений, чтобы условие или исключение применялись. |
| [containsSubjectOrBodyStrings(System.Collections.Specialized.StringCollection value)](#containsSubjectOrBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт строки, которые появляются либо в теле, либо в теме входящих сообщений, чтобы условие или исключение применялись. |
| [containsSubjectStrings()](#containsSubjectStrings--) | Получает или задаёт строки, которые появляются в теме входящих сообщений, чтобы условие или исключение применялись. |
| [containsSubjectStrings(System.Collections.Specialized.StringCollection value)](#containsSubjectStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт строки, которые появляются в теме входящих сообщений, чтобы условие или исключение применялись. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCategories()](#getCategories--) | Получает или задаёт категории, с которыми помечено входящее сообщение, чтобы условие или исключение применялись. |
| [getClass()](#getClass--) |  |
| [getFlaggedForAction()](#getFlaggedForAction--) | Получает или задаёт флаг значения действия, который появляется во входящих сообщениях, чтобы условие или исключение применялись. |
| [getFromAddresses()](#getFromAddresses--) | Получает или задаёт адреса электронной почты отправителей входящих сообщений, чтобы условие или исключение применялись. |
| [getFromConnectedAccounts()](#getFromConnectedAccounts--) | Получает или задаёт имена учётных записей электронной почты, из которых должны быть агрегированы входящие сообщения, чтобы условие или исключение применялись. |
| [getImportance()](#getImportance--) | Получает или задаёт важность, присвоенную входящим сообщениям, чтобы условие или исключение применялись. |
| [getItemClasses()](#getItemClasses--) | Получает или задает классы элементов, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись. |
| [getMessageClassifications()](#getMessageClassifications--) | Получает или задает классификации сообщений, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись. |
| [getRulePredicateFlags()](#getRulePredicateFlags--) | Получает или задает флаги предикатов правила |
| [getSensitivity()](#getSensitivity--) | Получает или задает чувствительность, которая должна быть проставлена в входящих сообщениях, чтобы условие или исключение применялись. |
| [getSentToAddresses()](#getSentToAddresses--) | Получает или задает адреса электронной почты, которым должны быть отправлены входящие сообщения, чтобы условие или исключение применялись. |
| [getWithinDateRange()](#getWithinDateRange--) | Получает или задает диапазон дат, в течение которых должны быть получены входящие сообщения, чтобы условие или исключение применялись. |
| [getWithinSizeRange()](#getWithinSizeRange--) | Получает или задает минимальный и максимальный размеры, которые должны иметь входящие сообщения, чтобы условие или исключение применялись. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCategories(System.Collections.Specialized.StringCollection value)](#setCategories-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт категории, с которыми помечено входящее сообщение, чтобы условие или исключение применялись. |
| [setFlaggedForAction(int value)](#setFlaggedForAction-int-) | Получает или задаёт флаг значения действия, который появляется во входящих сообщениях, чтобы условие или исключение применялись. |
| [setFromAddresses(MailAddressCollection value)](#setFromAddresses-com.aspose.email.MailAddressCollection-) | Получает или задаёт адреса электронной почты отправителей входящих сообщений, чтобы условие или исключение применялись. |
| [setFromConnectedAccounts(System.Collections.Specialized.StringCollection value)](#setFromConnectedAccounts-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задаёт имена учётных записей электронной почты, из которых должны быть агрегированы входящие сообщения, чтобы условие или исключение применялись. |
| [setImportance(int value)](#setImportance-int-) | Получает или задаёт важность, присвоенную входящим сообщениям, чтобы условие или исключение применялись. |
| [setItemClasses(System.Collections.Specialized.StringCollection value)](#setItemClasses-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задает классы элементов, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись. |
| [setMessageClassifications(System.Collections.Specialized.StringCollection value)](#setMessageClassifications-com.aspose.ms.System.Collections.Specialized.StringCollection-) | Получает или задает классификации сообщений, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись. |
| [setRulePredicateFlags(int value)](#setRulePredicateFlags-int-) | Получает или задает флаги предикатов правила |
| [setSensitivity(int value)](#setSensitivity-int-) | Получает или задает чувствительность, которая должна быть проставлена в входящих сообщениях, чтобы условие или исключение применялись. |
| [setSentToAddresses(MailAddressCollection value)](#setSentToAddresses-com.aspose.email.MailAddressCollection-) | Получает или задает адреса электронной почты, которым должны быть отправлены входящие сообщения, чтобы условие или исключение применялись. |
| [setWithinDateRange(DateRange value)](#setWithinDateRange-com.aspose.email.DateRange-) | Получает или задает диапазон дат, в течение которых должны быть получены входящие сообщения, чтобы условие или исключение применялись. |
| [setWithinSizeRange(SizeRange value)](#setWithinSizeRange-com.aspose.email.SizeRange-) | Получает или задает минимальный и максимальный размеры, которые должны иметь входящие сообщения, чтобы условие или исключение применялись. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### RulePredicates() {#RulePredicates--}
```
public RulePredicates()
```


Создаёт новый экземпляр класса [RulePredicates](../../com.aspose.email/rulepredicates)

### containsBodyStrings() {#containsBodyStrings--}
```
public final System.Collections.Specialized.StringCollection containsBodyStrings()
```


Получает или задаёт строки, которые появляются в теле входящих сообщений, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsBodyStrings(System.Collections.Specialized.StringCollection value) {#containsBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsBodyStrings(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт строки, которые появляются в теле входящих сообщений, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsHeaderStrings() {#containsHeaderStrings--}
```
public final System.Collections.Specialized.StringCollection containsHeaderStrings()
```


Получает или задаёт строки, которые появляются в заголовках входящих сообщений, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsHeaderStrings(System.Collections.Specialized.StringCollection value) {#containsHeaderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsHeaderStrings(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт строки, которые появляются в заголовках входящих сообщений, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsRecipientStrings() {#containsRecipientStrings--}
```
public final System.Collections.Specialized.StringCollection containsRecipientStrings()
```


Получает или задаёт строки, которые появляются в свойствах ToRecipients или CcRecipients входящих сообщений, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsRecipientStrings(System.Collections.Specialized.StringCollection value) {#containsRecipientStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsRecipientStrings(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт строки, которые появляются в свойствах ToRecipients или CcRecipients входящих сообщений, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsSenderStrings() {#containsSenderStrings--}
```
public final System.Collections.Specialized.StringCollection containsSenderStrings()
```


Получает или задаёт строки, которые появляются в свойстве From входящих сообщений, чтобы условие или исключение применялись

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsSenderStrings(System.Collections.Specialized.StringCollection value) {#containsSenderStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsSenderStrings(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт строки, которые появляются в свойстве From входящих сообщений, чтобы условие или исключение применялись

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsSubjectOrBodyStrings() {#containsSubjectOrBodyStrings--}
```
public final System.Collections.Specialized.StringCollection containsSubjectOrBodyStrings()
```


Получает или задаёт строки, которые появляются либо в теле, либо в теме входящих сообщений, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsSubjectOrBodyStrings(System.Collections.Specialized.StringCollection value) {#containsSubjectOrBodyStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsSubjectOrBodyStrings(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт строки, которые появляются либо в теле, либо в теме входящих сообщений, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### containsSubjectStrings() {#containsSubjectStrings--}
```
public final System.Collections.Specialized.StringCollection containsSubjectStrings()
```


Получает или задаёт строки, которые появляются в теме входящих сообщений, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### containsSubjectStrings(System.Collections.Specialized.StringCollection value) {#containsSubjectStrings-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void containsSubjectStrings(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт строки, которые появляются в теме входящих сообщений, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCategories() {#getCategories--}
```
public final System.Collections.Specialized.StringCollection getCategories()
```


Получает или задаёт категории, с которыми помечено входящее сообщение, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFlaggedForAction() {#getFlaggedForAction--}
```
public final int getFlaggedForAction()
```


Получает или задаёт флаг значения действия, который появляется во входящих сообщениях, чтобы условие или исключение применялись.

**Returns:**
int
### getFromAddresses() {#getFromAddresses--}
```
public final MailAddressCollection getFromAddresses()
```


Получает или задаёт адреса электронной почты отправителей входящих сообщений, чтобы условие или исключение применялись.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getFromConnectedAccounts() {#getFromConnectedAccounts--}
```
public final System.Collections.Specialized.StringCollection getFromConnectedAccounts()
```


Получает или задаёт имена учётных записей электронной почты, из которых должны быть агрегированы входящие сообщения, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getImportance() {#getImportance--}
```
public final int getImportance()
```


Получает или задаёт важность, присвоенную входящим сообщениям, чтобы условие или исключение применялись.

**Returns:**
int
### getItemClasses() {#getItemClasses--}
```
public final System.Collections.Specialized.StringCollection getItemClasses()
```


Получает или задает классы элементов, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getMessageClassifications() {#getMessageClassifications--}
```
public final System.Collections.Specialized.StringCollection getMessageClassifications()
```


Получает или задает классификации сообщений, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись.

**Returns:**
com.aspose.ms.System.Collections.Specialized.StringCollection
### getRulePredicateFlags() {#getRulePredicateFlags--}
```
public final int getRulePredicateFlags()
```


Получает или задает флаги предикатов правила

**Returns:**
int
### getSensitivity() {#getSensitivity--}
```
public final int getSensitivity()
```


Получает или задает чувствительность, которая должна быть проставлена в входящих сообщениях, чтобы условие или исключение применялись.

**Returns:**
int
### getSentToAddresses() {#getSentToAddresses--}
```
public final MailAddressCollection getSentToAddresses()
```


Получает или задает адреса электронной почты, которым должны быть отправлены входящие сообщения, чтобы условие или исключение применялись.

**Returns:**
[MailAddressCollection](../../com.aspose.email/mailaddresscollection)
### getWithinDateRange() {#getWithinDateRange--}
```
public final DateRange getWithinDateRange()
```


Получает или задает диапазон дат, в течение которых должны быть получены входящие сообщения, чтобы условие или исключение применялись.

**Returns:**
[DateRange](../../com.aspose.email/daterange)
### getWithinSizeRange() {#getWithinSizeRange--}
```
public final SizeRange getWithinSizeRange()
```


Получает или задает минимальный и максимальный размеры, которые должны иметь входящие сообщения, чтобы условие или исключение применялись.

**Returns:**
[SizeRange](../../com.aspose.email/sizerange)
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setCategories(System.Collections.Specialized.StringCollection value) {#setCategories-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setCategories(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт категории, с которыми помечено входящее сообщение, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setFlaggedForAction(int value) {#setFlaggedForAction-int-}
```
public final void setFlaggedForAction(int value)
```


Получает или задаёт флаг значения действия, который появляется во входящих сообщениях, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setFromAddresses(MailAddressCollection value) {#setFromAddresses-com.aspose.email.MailAddressCollection-}
```
public final void setFromAddresses(MailAddressCollection value)
```


Получает или задаёт адреса электронной почты отправителей входящих сообщений, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setFromConnectedAccounts(System.Collections.Specialized.StringCollection value) {#setFromConnectedAccounts-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setFromConnectedAccounts(System.Collections.Specialized.StringCollection value)
```


Получает или задаёт имена учётных записей электронной почты, из которых должны быть агрегированы входящие сообщения, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setImportance(int value) {#setImportance-int-}
```
public final void setImportance(int value)
```


Получает или задаёт важность, присвоенную входящим сообщениям, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setItemClasses(System.Collections.Specialized.StringCollection value) {#setItemClasses-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setItemClasses(System.Collections.Specialized.StringCollection value)
```


Получает или задает классы элементов, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setMessageClassifications(System.Collections.Specialized.StringCollection value) {#setMessageClassifications-com.aspose.ms.System.Collections.Specialized.StringCollection-}
```
public final void setMessageClassifications(System.Collections.Specialized.StringCollection value)
```


Получает или задает классификации сообщений, которые должны быть проставлены в входящих сообщениях, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | com.aspose.ms.System.Collections.Specialized.StringCollection |  |

### setRulePredicateFlags(int value) {#setRulePredicateFlags-int-}
```
public final void setRulePredicateFlags(int value)
```


Получает или задает флаги предикатов правила

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSensitivity(int value) {#setSensitivity-int-}
```
public final void setSensitivity(int value)
```


Получает или задает чувствительность, которая должна быть проставлена в входящих сообщениях, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | int |  |

### setSentToAddresses(MailAddressCollection value) {#setSentToAddresses-com.aspose.email.MailAddressCollection-}
```
public final void setSentToAddresses(MailAddressCollection value)
```


Получает или задает адреса электронной почты, которым должны быть отправлены входящие сообщения, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) |  |

### setWithinDateRange(DateRange value) {#setWithinDateRange-com.aspose.email.DateRange-}
```
public final void setWithinDateRange(DateRange value)
```


Получает или задает диапазон дат, в течение которых должны быть получены входящие сообщения, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [DateRange](../../com.aspose.email/daterange) |  |

### setWithinSizeRange(SizeRange value) {#setWithinSizeRange-com.aspose.email.SizeRange-}
```
public final void setWithinSizeRange(SizeRange value)
```


Получает или задает минимальный и максимальный размеры, которые должны иметь входящие сообщения, чтобы условие или исключение применялись.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | [SizeRange](../../com.aspose.email/sizerange) |  |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

