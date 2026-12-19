---
title: "RulePredicateFlags"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет флаги RulePredicate"
type: docs
weight: 645
url: /ru/java/com.aspose.email/rulepredicateflags/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class RulePredicateFlags extends System.Enum
```

Представляет флаги RulePredicate
## Поля

| Поле | Описание |
| --- | --- |
| [ApprovalRequest](#ApprovalRequest) | Входящие сообщения должны быть запросами на одобрение, чтобы условие или исключение применялись. |
| [AutomaticForward](#AutomaticForward) | Входящие сообщения должны быть автоматическими пересылками, чтобы условие или исключение применялись. |
| [AutomaticReply](#AutomaticReply) | Входящие сообщения должны быть автоматическими ответами, чтобы условие или исключение применялись. |
| [Encrypted](#Encrypted) | Входящие сообщения должны быть зашифрованы S/MIME, чтобы условие или исключение применялись. |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [HasAttachment](#HasAttachment) | Входящие сообщения должны иметь вложения, чтобы условие или исключение применялись. |
| [HasNotAttachment](#HasNotAttachment) | Входящие сообщения не должны иметь вложений, чтобы условие или исключение применялись. |
| [MeetingRequest](#MeetingRequest) | Входящие сообщения должны быть запросами на собрание, чтобы условие или исключение применялись. |
| [MeetingResponse](#MeetingResponse) | Входящие сообщения должны быть ответами на собрание, чтобы условие или исключение применялись. |
| [Ndr](#Ndr) | Входящие сообщения должны быть отчетами о недоставке (NDR), чтобы условие или исключение применялись. |
| [None](#None) | Флаги не указаны |
| [NotApprovalRequest](#NotApprovalRequest) | Входящие сообщения НЕ ДОЛЖНЫ быть запросами на одобрение, чтобы условие или исключение применялись. |
| [NotAutomaticForward](#NotAutomaticForward) | Входящие сообщения НЕ ДОЛЖНЫ быть автоматическими пересылками, чтобы условие или исключение применялись. |
| [NotAutomaticReply](#NotAutomaticReply) | Входящие сообщения НЕ ДОЛЖНЫ быть автоматическими ответами, чтобы условие или исключение применялись. |
| [NotEncrypted](#NotEncrypted) | Входящие сообщения не должны быть зашифрованы S/MIME, чтобы условие или исключение применялись. |
| [NotMeetingRequest](#NotMeetingRequest) | Входящие сообщения НЕ ДОЛЖНЫ быть запросами на собрание, чтобы условие или исключение применялись. |
| [NotMeetingResponse](#NotMeetingResponse) | Входящие сообщения НЕ ДОЛЖНЫ быть ответами на собрание, чтобы условие или исключение применялись. |
| [NotNdr](#NotNdr) | Входящие сообщения НЕ ДОЛЖНЫ быть отчетами о недоставке (NDR), чтобы условие или исключение применялись. |
| [NotPermissionControlled](#NotPermissionControlled) | Входящие сообщения НЕ ДОЛЖНЫ быть защищенными разрешениями (RMS), чтобы условие или исключение применялись. |
| [NotReadReceipt](#NotReadReceipt) | Входящие сообщения НЕ ДОЛЖНЫ быть уведомлениями о прочтении, чтобы условие или исключение применялись |
| [NotSentCcMe](#NotSentCcMe) | Владелец почтового ящика не может находиться в свойстве CcRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [NotSentOnlyToMe](#NotSentOnlyToMe) | Владелец почтового ящика не может быть единственным в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [NotSentToMe](#NotSentToMe) | Владелец почтового ящика не может находиться в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [NotSigned](#NotSigned) | Входящие сообщения НЕ ДОЛЖНЫ быть подписаны S/MIME, чтобы условие или исключение применялись. |
| [NotVoicemail](#NotVoicemail) | Входящие сообщения НЕ МОГУТ быть голосовыми сообщениями, чтобы условие или исключение применялись. |
| [PermissionControlled](#PermissionControlled) | Входящие сообщения должны быть защищенными разрешениями (RMS), чтобы условие или исключение применялись. |
| [ReadReceipt](#ReadReceipt) | Входящие сообщения должны быть уведомлениями о прочтении, чтобы условие и исключение применялись |
| [SentCcMe](#SentCcMe) | Владелец почтового ящика должен находиться в свойстве CcRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [SentOnlyToMe](#SentOnlyToMe) | Владелец почтового ящика должен быть единственным в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [SentToMe](#SentToMe) | Владелец почтового ящика должен находиться в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [SentToOrCcMe](#SentToOrCcMe) | Владелец почтового ящика должен находиться либо в свойстве ToRecipients, либо в свойстве CcRecipients входящих сообщений, чтобы условие или исключение применялись. |
| [Signed](#Signed) | Входящие сообщения должны быть подписаны S/MIME, чтобы условие или исключение применялись. |
| [Voicemail](#Voicemail) | Входящие сообщения должны быть голосовыми сообщениями, чтобы условие или исключение применялись. |
## Методы

| Метод | Описание |
| --- | --- |
| [Clone()](#Clone--) |  |
| [CloneTo(T arg0)](#CloneTo-T-) |  |
| [CloneTo(System.Enum arg0)](#CloneTo-com.aspose.ms.System.Enum-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [format(System.Type arg0, Object arg1, String arg2)](#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-) |  |
| [format(Class<?> arg0, long arg1, String arg2)](#format-java.lang.Class----long-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getName(System.Type arg0, Object arg1)](#getName-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [getName(Class<?> arg0, long arg1)](#getName-java.lang.Class----long-) |  |
| [getNames(System.Type arg0)](#getNames-com.aspose.ms.System.Type-) |  |
| [getNames(Class<?> arg0)](#getNames-java.lang.Class----) |  |
| [getUnderlyingType(System.Type arg0)](#getUnderlyingType-com.aspose.ms.System.Type-) |  |
| [getUnderlyingType(Class<?> arg0)](#getUnderlyingType-java.lang.Class----) |  |
| [getValue(Class<?> arg0, String arg1)](#getValue-java.lang.Class----java.lang.String-) |  |
| [getValues(System.Type arg0)](#getValues-com.aspose.ms.System.Type-) |  |
| [get_Caption()](#get-Caption--) |  |
| [get_Value()](#get-Value--) |  |
| [hashCode()](#hashCode--) |  |
| [isDefined(System.Type arg0, Object arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [isDefined(System.Type arg0, String arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.String-) |  |
| [isDefined(System.Type arg0, long arg1)](#isDefined-com.aspose.ms.System.Type-long-) |  |
| [isDefined(Class<?> arg0, long arg1)](#isDefined-java.lang.Class----long-) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [parse(System.Type arg0, String arg1)](#parse-com.aspose.ms.System.Type-java.lang.String-) |  |
| [parse(System.Type arg0, String arg1, Boolean arg2)](#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-) |  |
| [parse(Class<?> arg0, String arg1)](#parse-java.lang.Class----java.lang.String-) |  |
| [parse(Class<?> arg0, String arg1, Boolean arg2)](#parse-java.lang.Class----java.lang.String-java.lang.Boolean-) |  |
| [register(System.Enum.AbstractEnum arg0)](#register-com.aspose.ms.System.Enum.AbstractEnum-) |  |
| [toObject(System.Type arg0, Object arg1)](#toObject-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [toString()](#toString--) |  |
| [toString(Class<?> arg0, long arg1)](#toString-java.lang.Class----long-) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ApprovalRequest {#ApprovalRequest}
```
public static final int ApprovalRequest
```


Входящие сообщения должны быть запросами на одобрение, чтобы условие или исключение применялись.

### AutomaticForward {#AutomaticForward}
```
public static final int AutomaticForward
```


Входящие сообщения должны быть автоматическими пересылками, чтобы условие или исключение применялись.

### AutomaticReply {#AutomaticReply}
```
public static final int AutomaticReply
```


Входящие сообщения должны быть автоматическими ответами, чтобы условие или исключение применялись.

### Encrypted {#Encrypted}
```
public static final int Encrypted
```


Входящие сообщения должны быть зашифрованы S/MIME, чтобы условие или исключение применялись.

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### HasAttachment {#HasAttachment}
```
public static final int HasAttachment
```


Входящие сообщения должны иметь вложения, чтобы условие или исключение применялись.

### HasNotAttachment {#HasNotAttachment}
```
public static final int HasNotAttachment
```


Входящие сообщения не должны иметь вложений, чтобы условие или исключение применялись.

### MeetingRequest {#MeetingRequest}
```
public static final int MeetingRequest
```


Входящие сообщения должны быть запросами на собрание, чтобы условие или исключение применялись.

### MeetingResponse {#MeetingResponse}
```
public static final int MeetingResponse
```


Входящие сообщения должны быть ответами на собрание, чтобы условие или исключение применялись.

### Ndr {#Ndr}
```
public static final int Ndr
```


Входящие сообщения должны быть отчетами о недоставке (NDR), чтобы условие или исключение применялись.

### None {#None}
```
public static final int None
```


Флаги не указаны

### NotApprovalRequest {#NotApprovalRequest}
```
public static final int NotApprovalRequest
```


Входящие сообщения НЕ ДОЛЖНЫ быть запросами на одобрение, чтобы условие или исключение применялись.

### NotAutomaticForward {#NotAutomaticForward}
```
public static final int NotAutomaticForward
```


Входящие сообщения НЕ ДОЛЖНЫ быть автоматическими пересылками, чтобы условие или исключение применялись.

### NotAutomaticReply {#NotAutomaticReply}
```
public static final int NotAutomaticReply
```


Входящие сообщения НЕ ДОЛЖНЫ быть автоматическими ответами, чтобы условие или исключение применялись.

### NotEncrypted {#NotEncrypted}
```
public static final int NotEncrypted
```


Входящие сообщения не должны быть зашифрованы S/MIME, чтобы условие или исключение применялись.

### NotMeetingRequest {#NotMeetingRequest}
```
public static final int NotMeetingRequest
```


Входящие сообщения НЕ ДОЛЖНЫ быть запросами на собрание, чтобы условие или исключение применялись.

### NotMeetingResponse {#NotMeetingResponse}
```
public static final int NotMeetingResponse
```


Входящие сообщения НЕ ДОЛЖНЫ быть ответами на собрание, чтобы условие или исключение применялись.

### NotNdr {#NotNdr}
```
public static final int NotNdr
```


Входящие сообщения НЕ ДОЛЖНЫ быть отчетами о недоставке (NDR), чтобы условие или исключение применялись.

### NotPermissionControlled {#NotPermissionControlled}
```
public static final int NotPermissionControlled
```


Входящие сообщения НЕ ДОЛЖНЫ быть защищенными разрешениями (RMS), чтобы условие или исключение применялись.

### NotReadReceipt {#NotReadReceipt}
```
public static final int NotReadReceipt
```


Входящие сообщения НЕ ДОЛЖНЫ быть уведомлениями о прочтении, чтобы условие или исключение применялись

### NotSentCcMe {#NotSentCcMe}
```
public static final int NotSentCcMe
```


Владелец почтового ящика не может находиться в свойстве CcRecipients входящих сообщений, чтобы условие или исключение применялись.

### NotSentOnlyToMe {#NotSentOnlyToMe}
```
public static final int NotSentOnlyToMe
```


Владелец почтового ящика не может быть единственным в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись.

### NotSentToMe {#NotSentToMe}
```
public static final int NotSentToMe
```


Владелец почтового ящика не может находиться в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись.

### NotSigned {#NotSigned}
```
public static final int NotSigned
```


Входящие сообщения НЕ ДОЛЖНЫ быть подписаны S/MIME, чтобы условие или исключение применялись.

### NotVoicemail {#NotVoicemail}
```
public static final int NotVoicemail
```


Входящие сообщения НЕ МОГУТ быть голосовыми сообщениями, чтобы условие или исключение применялись.

### PermissionControlled {#PermissionControlled}
```
public static final int PermissionControlled
```


Входящие сообщения должны быть защищенными разрешениями (RMS), чтобы условие или исключение применялись.

### ReadReceipt {#ReadReceipt}
```
public static final int ReadReceipt
```


Входящие сообщения должны быть уведомлениями о прочтении, чтобы условие и исключение применялись

### SentCcMe {#SentCcMe}
```
public static final int SentCcMe
```


Владелец почтового ящика должен находиться в свойстве CcRecipients входящих сообщений, чтобы условие или исключение применялись.

### SentOnlyToMe {#SentOnlyToMe}
```
public static final int SentOnlyToMe
```


Владелец почтового ящика должен быть единственным в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись.

### SentToMe {#SentToMe}
```
public static final int SentToMe
```


Владелец почтового ящика должен находиться в свойстве ToRecipients входящих сообщений, чтобы условие или исключение применялись.

### SentToOrCcMe {#SentToOrCcMe}
```
public static final int SentToOrCcMe
```


Владелец почтового ящика должен находиться либо в свойстве ToRecipients, либо в свойстве CcRecipients входящих сообщений, чтобы условие или исключение применялись.

### Signed {#Signed}
```
public static final int Signed
```


Входящие сообщения должны быть подписаны S/MIME, чтобы условие или исключение применялись.

### Voicemail {#Voicemail}
```
public static final int Voicemail
```


Входящие сообщения должны быть голосовыми сообщениями, чтобы условие или исключение применялись.

### Clone() {#Clone--}
```
public System.Enum Clone()
```




**Returns:**
com.aspose.ms.System.Enum
### CloneTo(T arg0) {#CloneTo-T-}
```
public abstract void CloneTo(T arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | T |  |

### CloneTo(System.Enum arg0) {#CloneTo-com.aspose.ms.System.Enum-}
```
public void CloneTo(System.Enum arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum |  |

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
### format(System.Type arg0, Object arg1, String arg2) {#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-}
```
public static String format(System.Type arg0, Object arg1, String arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### format(Class<?> arg0, long arg1, String arg2) {#format-java.lang.Class----long-java.lang.String-}
```
public static String format(Class<?> arg0, long arg1, String arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName(System.Type arg0, Object arg1) {#getName-com.aspose.ms.System.Type-java.lang.Object-}
```
public static String getName(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.String
### getName(Class<?> arg0, long arg1) {#getName-java.lang.Class----long-}
```
public static String getName(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### getNames(System.Type arg0) {#getNames-com.aspose.ms.System.Type-}
```
public static String[] getNames(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
java.lang.String[]
### getNames(Class<?> arg0) {#getNames-java.lang.Class----}
```
public static Collection<String> getNames(Class<?> arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.util.Collection<java.lang.String>
### getUnderlyingType(System.Type arg0) {#getUnderlyingType-com.aspose.ms.System.Type-}
```
public static System.Type getUnderlyingType(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Type
### getUnderlyingType(Class<?> arg0) {#getUnderlyingType-java.lang.Class----}
```
public static Class<? extends Number> getUnderlyingType(Class<?> arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.lang.Class<? extends java.lang.Number>
### getValue(Class<?> arg0, String arg1) {#getValue-java.lang.Class----java.lang.String-}
```
public static long getValue(Class<?> arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### getValues(System.Type arg0) {#getValues-com.aspose.ms.System.Type-}
```
public static System.Array getValues(System.Type arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Array
### get_Caption() {#get-Caption--}
```
public String get_Caption()
```




**Returns:**
java.lang.String
### get_Value() {#get-Value--}
```
public long get_Value()
```




**Returns:**
long
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefined(System.Type arg0, Object arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.Object-}
```
public static boolean isDefined(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
boolean
### isDefined(System.Type arg0, String arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.String-}
```
public static boolean isDefined(System.Type arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
boolean
### isDefined(System.Type arg0, long arg1) {#isDefined-com.aspose.ms.System.Type-long-}
```
public static boolean isDefined(System.Type arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | long |  |

**Returns:**
boolean
### isDefined(Class<?> arg0, long arg1) {#isDefined-java.lang.Class----long-}
```
public static boolean isDefined(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### parse(System.Type arg0, String arg1) {#parse-com.aspose.ms.System.Type-java.lang.String-}
```
public static long parse(System.Type arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(System.Type arg0, String arg1, Boolean arg2) {#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-}
```
public static long parse(System.Type arg0, String arg1, Boolean arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1) {#parse-java.lang.Class----java.lang.String-}
```
public static long parse(Class<?> arg0, String arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1, Boolean arg2) {#parse-java.lang.Class----java.lang.String-java.lang.Boolean-}
```
public static long parse(Class<?> arg0, String arg1, Boolean arg2)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### register(System.Enum.AbstractEnum arg0) {#register-com.aspose.ms.System.Enum.AbstractEnum-}
```
public static void register(System.Enum.AbstractEnum arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum.AbstractEnum |  |

### toObject(System.Type arg0, Object arg1) {#toObject-com.aspose.ms.System.Type-java.lang.Object-}
```
public static Object toObject(System.Type arg0, Object arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(Class<?> arg0, long arg1) {#toString-java.lang.Class----long-}
```
public static String toString(Class<?> arg0, long arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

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

