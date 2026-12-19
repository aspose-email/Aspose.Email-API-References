---
title: "SmtpStatusCode"
second_title: "Aspose.Email for Java API Reference"
description: "Коды состояния SMTP"
type: docs
weight: 680
url: /ru/java/com.aspose.email/smtpstatuscode/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class SmtpStatusCode extends System.Enum
```

Коды состояния SMTP
## Поля

| Поле | Описание |
| --- | --- |
| [AuthenticationMechanismIsToWeak](#AuthenticationMechanismIsToWeak) | Механизм аутентификации слишком слабый |
| [AuthenticationRequired](#AuthenticationRequired) | SMTP‑сервер требует защищённое соединение, либо клиент не был аутентифицирован. |
| [AuthenticationSucceeded](#AuthenticationSucceeded) | Аутентификация прошла успешно |
| [Base64Response](#Base64Response) | Текстовая часть, содержащая строку, закодированную в [BASE64] |
| [CannotVerifyUserWillAttemptDelivery](#CannotVerifyUserWillAttemptDelivery) | Получатель не может быть проверен командой VRFY, но сервер принимает сообщение и пытается доставить его. |
| [ClientNotPermitted](#ClientNotPermitted) | У клиента нет разрешения. |
| [CommandNotImplemented](#CommandNotImplemented) | Эта команда не реализована. |
| [CommandNotPermitted](#CommandNotPermitted) | \\u0421ommand не разрешена во время почтовой транзакции |
| [CommandUnrecognized](#CommandUnrecognized) | Сервер не смог распознать команду из‑за синтаксической ошибки. |
| [CredentialsInvalid](#CredentialsInvalid) | Учётные данные аутентификации недействительны |
| [EncryptionRequiredRequestedMechanism](#EncryptionRequiredRequestedMechanism) | Для запрошенного механизма аутентификации требуется шифрование |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [ExceededStorageAllocation](#ExceededStorageAllocation) | "Запрошенные действия с почтой прерваны \\u2013 Превышено выделение хранилища": проще говоря, почтовый ящик получателя превысил свои лимиты. |
| [GeneralFailure](#GeneralFailure) | Общая ошибка |
| [HelpMessage](#HelpMessage) | Далее будет сообщение помощи для человека. |
| [InsufficientStorage](#InsufficientStorage) | Команда была прервана, потому что у сервера недостаточно системного хранилища. |
| [LocalErrorInProcessing](#LocalErrorInProcessing) | Команда была прервана из‑за ошибки сервера. |
| [MailboxBusy](#MailboxBusy) | Запрошенная команда не выполнена, потому что почтовый ящик пользователя\\u2019 недоступен (например, он полон). |
| [MailboxNameNotAllowed](#MailboxNameNotAllowed) | "Запрошенное действие не выполнено \\u2013 Неверное имя почтового ящика". |
| [MailboxUnavailable](#MailboxUnavailable) | Обычно это указывает на несуществующий адрес электронной почты на удалённой стороне. |
| [NotDefined](#NotDefined) | Не определено |
| [Ok](#Ok) | Запрошенное действие выполнено и завершено. |
| [PasswordTransitionNeeded](#PasswordTransitionNeeded) | Необходимо изменение пароля |
| [ServiceClosingTransmissionChannel](#ServiceClosingTransmissionChannel) | Сервис закрывает канал передачи |
| [ServiceNotAvailable](#ServiceNotAvailable) | Сервис недоступен, и соединение будет закрыто. |
| [ServiceReady](#ServiceReady) | SMTP‑служба готова. |
| [StartMailInput](#StartMailInput) | Начните ввод сообщения и завершите его. |
| [SyntaxError](#SyntaxError) | В аргументах команды обнаружена синтаксическая ошибка. |
| [SystemStatus](#SystemStatus) | Состояние системы или ответ справки системы. |
| [TransactionFailed](#TransactionFailed) | Это означает, что транзакция завершилась неудачей. |
| [UnrecognizedAuthenticationType](#UnrecognizedAuthenticationType) | Неопознанный тип аутентификации |
| [UserNotLocalTryAlternatePath](#UserNotLocalTryAlternatePath) | "Пользователь не локален или неверный адрес \\u2013 Ретрансляция отклонена". |
| [UserNotLocalWillForward](#UserNotLocalWillForward) | Получатель не является локальным для сервера, но сервер примет и пересылает сообщение. |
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
### AuthenticationMechanismIsToWeak {#AuthenticationMechanismIsToWeak}
```
public static final int AuthenticationMechanismIsToWeak
```


Механизм аутентификации слишком слабый

### AuthenticationRequired {#AuthenticationRequired}
```
public static final int AuthenticationRequired
```


SMTP‑сервер требует защищённое соединение или клиент не прошёл аутентификацию. Иногда причина в том, что сервер получателя занесён в чёрный список вашего сервера, либо указан неверный адрес электронной почты.

### AuthenticationSucceeded {#AuthenticationSucceeded}
```
public static final int AuthenticationSucceeded
```


Аутентификация прошла успешно

### Base64Response {#Base64Response}
```
public static final int Base64Response
```


Текстовая часть, содержащая строку, закодированную в [BASE64]

### CannotVerifyUserWillAttemptDelivery {#CannotVerifyUserWillAttemptDelivery}
```
public static final int CannotVerifyUserWillAttemptDelivery
```


Получатель не может быть проверен командой VRFY, но сервер принимает сообщение и пытается доставить его.

### ClientNotPermitted {#ClientNotPermitted}
```
public static final int ClientNotPermitted
```


У клиента нет разрешения. TLS недоступен по временной причине. Для запрошенного механизма аутентификации требуется шифрование.

### CommandNotImplemented {#CommandNotImplemented}
```
public static final int CommandNotImplemented
```


Эта команда не реализована.

### CommandNotPermitted {#CommandNotPermitted}
```
public static final int CommandNotPermitted
```


\\u0421ommand не разрешена во время почтовой транзакции

### CommandUnrecognized {#CommandUnrecognized}
```
public static final int CommandUnrecognized
```


Сервер не смог распознать команду из‑за синтаксической ошибки.

### CredentialsInvalid {#CredentialsInvalid}
```
public static final int CredentialsInvalid
```


Учётные данные аутентификации недействительны

### EncryptionRequiredRequestedMechanism {#EncryptionRequiredRequestedMechanism}
```
public static final int EncryptionRequiredRequestedMechanism
```


Для запрошенного механизма аутентификации требуется шифрование

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### ExceededStorageAllocation {#ExceededStorageAllocation}
```
public static final int ExceededStorageAllocation
```


"Запрошенные действия с почтой прерваны \\u2013 Превышено выделение хранилища": проще говоря, почтовый ящик получателя превысил свои лимиты.

### GeneralFailure {#GeneralFailure}
```
public static final int GeneralFailure
```


Общая ошибка

### HelpMessage {#HelpMessage}
```
public static final int HelpMessage
```


Помощное сообщение для человека‑читателя будет следовать. SMTP 214 обычно предоставляется как ответ на команду \\u201cHELP\\u201d. Пользователь обычно получает это как отображение информации о почтовом сервере, и, как правило, это будет в виде ссылки на страницу FAQ того конкретного программного обеспечения SMTP, работающего на почтовом сервере. В связи с характером этой ошибки и тем, как отвечает почтовый сервер, это обычно называется ответом, как в SMTP Reply 214.

### InsufficientStorage {#InsufficientStorage}
```
public static final int InsufficientStorage
```


Команда была прервана, потому что у сервера недостаточно системного хранилища.

### LocalErrorInProcessing {#LocalErrorInProcessing}
```
public static final int LocalErrorInProcessing
```


Команда была прервана из‑за ошибки сервера. (на их стороне)

### MailboxBusy {#MailboxBusy}
```
public static final int MailboxBusy
```


Запрошенная команда не выполнена, потому что почтовый ящик пользователя \\u2019 недоступен (например, переполнен). Попробуйте позже.

### MailboxNameNotAllowed {#MailboxNameNotAllowed}
```
public static final int MailboxNameNotAllowed
```


"Запрошенное действие не выполнено \\u2013 имя почтового ящика недействительно". То есть в строке получателей указан неверный адрес электронной почты.

### MailboxUnavailable {#MailboxUnavailable}
```
public static final int MailboxUnavailable
```


Обычно это указывает на несуществующий адрес электронной почты на удалённой стороне.

### NotDefined {#NotDefined}
```
public static final int NotDefined
```


Не определено

### Ok {#Ok}
```
public static final int Ok
```


Запрошенное действие выполнено и завершено.

### PasswordTransitionNeeded {#PasswordTransitionNeeded}
```
public static final int PasswordTransitionNeeded
```


Необходимо изменение пароля

### ServiceClosingTransmissionChannel {#ServiceClosingTransmissionChannel}
```
public static final int ServiceClosingTransmissionChannel
```


Сервис закрывает канал передачи

### ServiceNotAvailable {#ServiceNotAvailable}
```
public static final int ServiceNotAvailable
```


Сервис недоступен, и соединение будет закрыто.

### ServiceReady {#ServiceReady}
```
public static final int ServiceReady
```


SMTP‑служба готова.

### StartMailInput {#StartMailInput}
```
public static final int StartMailInput
```


Начните ввод сообщения и завершите его. Это указывает, что сервер готов принять само сообщение.

### SyntaxError {#SyntaxError}
```
public static final int SyntaxError
```


В аргументах команды обнаружена синтаксическая ошибка.

### SystemStatus {#SystemStatus}
```
public static final int SystemStatus
```


Состояние системы или ответ справки системы. SMTP‑статус 211 — это сообщение, предоставляющее детали о состоянии почтового сервера. В случае ответа справки системы это сообщение пользователю с запросом справочной информации.

### TransactionFailed {#TransactionFailed}
```
public static final int TransactionFailed
```


Это означает, что транзакция завершилась неудачей. Это постоянная ошибка, и сервер не будет пытаться отправить сообщение повторно.

### UnrecognizedAuthenticationType {#UnrecognizedAuthenticationType}
```
public static final int UnrecognizedAuthenticationType
```


Неопознанный тип аутентификации

### UserNotLocalTryAlternatePath {#UserNotLocalTryAlternatePath}
```
public static final int UserNotLocalTryAlternatePath
```


"Пользователь не локален или неверный адрес \\u2013 ретрансляция запрещена". То есть, если ваш адрес и адрес получателя не находятся на локальном сервере, ретрансляция может быть прервана.

### UserNotLocalWillForward {#UserNotLocalWillForward}
```
public static final int UserNotLocalWillForward
```


Получатель не является локальным для сервера, но сервер примет и пересылает сообщение.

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

