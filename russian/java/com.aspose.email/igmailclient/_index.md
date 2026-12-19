---
title: "IGmailClient"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет интерфейс клиента Gmail"
type: docs
weight: 780
url: /ru/java/com.aspose.email/igmailclient/
---

**All Implemented Interfaces:**
[com.aspose.email.IBaseGmailClient](../../com.aspose.email/ibasegmailclient)
```
public interface IGmailClient extends IBaseGmailClient
```

Представляет интерфейс клиента Gmail
## Методы

| Метод | Описание |
| --- | --- |
| [clearCalendar(String calendarId)](#clearCalendar-java.lang.String-) | Очищает календарь. |
| [createAccessRule(String calendarId, AccessControlRule role)](#createAccessRule-java.lang.String-com.aspose.email.AccessControlRule-) | Создает правило доступа |
| [createAppointment(String calendarId, Appointment appointment)](#createAppointment-java.lang.String-com.aspose.email.Appointment-) | Создает встречу. |
| [createCalendar(Calendar calendar)](#createCalendar-com.aspose.email.Calendar-) | Создает календарь. |
| [createCalendar(Calendar calendar, boolean useColorRgbFormat)](#createCalendar-com.aspose.email.Calendar-boolean-) | Создает календарь. |
| [createContact(Contact contact)](#createContact-com.aspose.email.Contact-) | Создает контакт для указанного адреса электронной почты |
| [createContact(Contact contact, String emailAddress)](#createContact-com.aspose.email.Contact-java.lang.String-) | Создает контакт для указанного адреса электронной почты |
| [createContactPhoto(Contact contact, byte[] imageData)](#createContactPhoto-com.aspose.email.Contact-byte---) | Создает фотографию контакта |
| [deleteAccessRule(String calendarId, String roleId)](#deleteAccessRule-java.lang.String-java.lang.String-) | Удаляет правило доступа |
| [deleteAppointment(String calendarId, String appointmentId)](#deleteAppointment-java.lang.String-java.lang.String-) | Удаляет встречу. |
| [deleteCalendar(String calendarId)](#deleteCalendar-java.lang.String-) | Удаляет календарь. |
| [deleteContact(String contactUri)](#deleteContact-java.lang.String-) | Удаляет указанный контакт |
| [deleteContactPhoto(ContactPhoto contactPhoto)](#deleteContactPhoto-com.aspose.email.ContactPhoto-) | Удаляет фотографию контакта |
| [fetchAccessRule(String calendarId, String roleId)](#fetchAccessRule-java.lang.String-java.lang.String-) | Получает правило доступа |
| [fetchAppointment(String calendarId, String appointmentId)](#fetchAppointment-java.lang.String-java.lang.String-) | Получает встречу по идентификатору. |
| [fetchCalendar(String calendarId)](#fetchCalendar-java.lang.String-) | Получает календарь по идентификатору. |
| [getAllContacts()](#getAllContacts--) | Получает все контакты. |
| [getAllGroups()](#getAllGroups--) | Получает все группы контактов. |
| [getColors()](#getColors--) | Получает информацию о цвете |
| [getContact(Contact contact)](#getContact-com.aspose.email.Contact-) |  |
| [getContact(String contactUri)](#getContact-java.lang.String-) | Получает контакт |
| [getContactsFromGroup(String groupId)](#getContactsFromGroup-java.lang.String-) | Получает контакты, принадлежащие указанной группе. |
| [getFreebusyInfo(FreebusyQuery query)](#getFreebusyInfo-com.aspose.email.FreebusyQuery-) | Получает информацию о занятости/свободном времени |
| [getPhoto(ContactPhoto photo)](#getPhoto-com.aspose.email.ContactPhoto-) | Получает фотографию контакта |
| [getPhoto(String photoUri)](#getPhoto-java.lang.String-) | Получает фотографию контакта |
| [getSetting(String setting)](#getSetting-java.lang.String-) | Получает настройки по имени |
| [getSettings()](#getSettings--) | Получает словарь настроек |
| [importAppointment(String calendarId, Appointment appointment)](#importAppointment-java.lang.String-com.aspose.email.Appointment-) | Импортирует встречу в календарь |
| [listAccessRules(String calendarId)](#listAccessRules-java.lang.String-) | Получает список правил доступа |
| [listAppointmentInstances(String calendarId, String appointmentId)](#listAppointmentInstances-java.lang.String-java.lang.String-) | Получает список экземпляров встречи для календаря. |
| [listAppointments(String calendarId)](#listAppointments-java.lang.String-) | Получает список встреч для календаря. |
| [listCalendars()](#listCalendars--) | Получает массив календарей. |
| [listCalendars(int minAccessRole, boolean showHidden)](#listCalendars-int-boolean-) | Получает массив календарей. |
| [moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId)](#moveAppointment-java.lang.String-java.lang.String-java.lang.String-) | Перемещает встречу в другой календарь. |
| [moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId, boolean sendNotifications)](#moveAppointment-java.lang.String-java.lang.String-java.lang.String-boolean-) | Перемещает встречу в другой календарь. |
| [updateAccessRule(String calendarId, AccessControlRule role)](#updateAccessRule-java.lang.String-com.aspose.email.AccessControlRule-) | Обновляет правило доступа |
| [updateAppointment(String calendarId, Appointment appointment)](#updateAppointment-java.lang.String-com.aspose.email.Appointment-) | Обновляет встречу. |
| [updateCalendar(Calendar calendar)](#updateCalendar-com.aspose.email.Calendar-) | Обновляет календарь |
| [updateCalendar(Calendar calendar, boolean useColorRgbFormat)](#updateCalendar-com.aspose.email.Calendar-boolean-) | Обновляет календарь |
| [updateContact(Contact contact)](#updateContact-com.aspose.email.Contact-) | Обновления контакта |
| [updateContactPhoto(ContactPhoto contactPhoto)](#updateContactPhoto-com.aspose.email.ContactPhoto-) | Создаёт или обновляет фотографию контакта |
### clearCalendar(String calendarId) {#clearCalendar-java.lang.String-}
```
public abstract void clearCalendar(String calendarId)
```


Очищает календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |

### createAccessRule(String calendarId, AccessControlRule role) {#createAccessRule-java.lang.String-com.aspose.email.AccessControlRule-}
```
public abstract AccessControlRule createAccessRule(String calendarId, AccessControlRule role)
```


Создает правило доступа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| role | [AccessControlRule](../../com.aspose.email/accesscontrolrule) | Правило контроля доступа |

**Returns:**
[AccessControlRule](../../com.aspose.email/accesscontrolrule) - Returns created access rule
### createAppointment(String calendarId, Appointment appointment) {#createAppointment-java.lang.String-com.aspose.email.Appointment-}
```
public abstract Appointment createAppointment(String calendarId, Appointment appointment)
```


Создает встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| appointment | [Appointment](../../com.aspose.email/appointment) | Экземпляр объекта встречи для создания. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns the created appointment.
### createCalendar(Calendar calendar) {#createCalendar-com.aspose.email.Calendar-}
```
public abstract String createCalendar(Calendar calendar)
```


Создает календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | Экземпляр объекта календаря для создания. |

**Returns:**
java.lang.String - Возвращает идентификатор календаря
### createCalendar(Calendar calendar, boolean useColorRgbFormat) {#createCalendar-com.aspose.email.Calendar-boolean-}
```
public abstract String createCalendar(Calendar calendar, boolean useColorRgbFormat)
```


Создает календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | Экземпляр объекта календаря для создания. |
| useColorRgbFormat | boolean | Указывает, используется ли формат цвета RGB. |

**Returns:**
java.lang.String - Возвращает идентификатор календаря
### createContact(Contact contact) {#createContact-com.aspose.email.Contact-}
```
public abstract String createContact(Contact contact)
```


Создает контакт для указанного адреса электронной почты

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Контакт для создания. |

**Returns:**
java.lang.String - Возвращает URI контакта
### createContact(Contact contact, String emailAddress) {#createContact-com.aspose.email.Contact-java.lang.String-}
```
public abstract String createContact(Contact contact, String emailAddress)
```


Создает контакт для указанного адреса электронной почты

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Контакт для создания. |
| emailAddress | java.lang.String | Электронный адрес |

**Returns:**
java.lang.String - Возвращает URI контакта
### createContactPhoto(Contact contact, byte[] imageData) {#createContactPhoto-com.aspose.email.Contact-byte---}
```
public abstract ContactPhoto createContactPhoto(Contact contact, byte[] imageData)
```


Создает фотографию контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | фотография контакта |
| imageData | byte[] | данные изображения |

**Returns:**
[ContactPhoto](../../com.aspose.email/contactphoto)
### deleteAccessRule(String calendarId, String roleId) {#deleteAccessRule-java.lang.String-java.lang.String-}
```
public abstract void deleteAccessRule(String calendarId, String roleId)
```


Удаляет правило доступа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| roleId | java.lang.String | Идентификатор роли. |

### deleteAppointment(String calendarId, String appointmentId) {#deleteAppointment-java.lang.String-java.lang.String-}
```
public abstract void deleteAppointment(String calendarId, String appointmentId)
```


Удаляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| appointmentId | java.lang.String | Идентификатор встречи. |

### deleteCalendar(String calendarId) {#deleteCalendar-java.lang.String-}
```
public abstract void deleteCalendar(String calendarId)
```


Удаляет календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |

### deleteContact(String contactUri) {#deleteContact-java.lang.String-}
```
public abstract void deleteContact(String contactUri)
```


Удаляет указанный контакт

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactUri | java.lang.String | uri контакта |

### deleteContactPhoto(ContactPhoto contactPhoto) {#deleteContactPhoto-com.aspose.email.ContactPhoto-}
```
public abstract void deleteContactPhoto(ContactPhoto contactPhoto)
```


Удаляет фотографию контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactPhoto | [ContactPhoto](../../com.aspose.email/contactphoto) | фотография контакта |

### fetchAccessRule(String calendarId, String roleId) {#fetchAccessRule-java.lang.String-java.lang.String-}
```
public abstract AccessControlRule fetchAccessRule(String calendarId, String roleId)
```


Получает правило доступа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| roleId | java.lang.String | Идентификатор роли. |

**Returns:**
[AccessControlRule](../../com.aspose.email/accesscontrolrule) - Returns fetched access rule
### fetchAppointment(String calendarId, String appointmentId) {#fetchAppointment-java.lang.String-java.lang.String-}
```
public abstract Appointment fetchAppointment(String calendarId, String appointmentId)
```


Получает встречу по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| appointmentId | java.lang.String | Идентификатор встречи. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns fetched appointment.
### fetchCalendar(String calendarId) {#fetchCalendar-java.lang.String-}
```
public abstract ExtendedCalendar fetchCalendar(String calendarId)
```


Получает календарь по идентификатору.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |

**Returns:**
[ExtendedCalendar](../../com.aspose.email/extendedcalendar) - Returns fetched calendar.
### getAllContacts() {#getAllContacts--}
```
public abstract Contact[] getAllContacts()
```


Получает все контакты.

**Returns:**
com.aspose.email.Contact[] - массив контактов
### getAllGroups() {#getAllGroups--}
```
public abstract ContactGroupCollection getAllGroups()
```


Получает все группы контактов.

**Returns:**
[ContactGroupCollection](../../com.aspose.email/contactgroupcollection) - Contact groups collection
### getColors() {#getColors--}
```
public abstract ColorsInfo getColors()
```


Получает информацию о цвете

**Returns:**
[ColorsInfo](../../com.aspose.email/colorsinfo) - Returns color information
### getContact(Contact contact) {#getContact-com.aspose.email.Contact-}
```
public abstract Contact getContact(Contact contact)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Контакт для обновления |

**Returns:**
[Contact](../../com.aspose.email/contact) - [Contact](../../com.aspose.email/contact) object, that represents a contact of gmail
### getContact(String contactUri) {#getContact-java.lang.String-}
```
public abstract Contact getContact(String contactUri)
```


Получает контакт

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactUri | java.lang.String | Строка, представляющая uri контакта |

**Returns:**
[Contact](../../com.aspose.email/contact) - [Contact](../../com.aspose.email/contact) object, that represents a contact of gmail
### getContactsFromGroup(String groupId) {#getContactsFromGroup-java.lang.String-}
```
public abstract Contact[] getContactsFromGroup(String groupId)
```


Получает контакты, принадлежащие указанной группе.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| groupId | java.lang.String | строка, представляющая идентификатор группы для контакта |

**Returns:**
com.aspose.email.Contact[] - массив контактов
### getFreebusyInfo(FreebusyQuery query) {#getFreebusyInfo-com.aspose.email.FreebusyQuery-}
```
public abstract FreebusyResponse getFreebusyInfo(FreebusyQuery query)
```


Получает информацию о занятости/свободном времени

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| query | [FreebusyQuery](../../com.aspose.email/freebusyquery) | Запрос для получения информации о занятости/свободном времени |

**Returns:**
[FreebusyResponse](../../com.aspose.email/freebusyresponse) - Returns free/busy information.
### getPhoto(ContactPhoto photo) {#getPhoto-com.aspose.email.ContactPhoto-}
```
public abstract ContactPhoto getPhoto(ContactPhoto photo)
```


Получает фотографию контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| photo | [ContactPhoto](../../com.aspose.email/contactphoto) | Объект ContactPhoto с идентификатором |

**Returns:**
[ContactPhoto](../../com.aspose.email/contactphoto) - Returns a contact photo
### getPhoto(String photoUri) {#getPhoto-java.lang.String-}
```
public abstract ContactPhoto getPhoto(String photoUri)
```


Получает фотографию контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| photoUri | java.lang.String | URI изображения. |

**Returns:**
[ContactPhoto](../../com.aspose.email/contactphoto) - Returns a contact photo
### getSetting(String setting) {#getSetting-java.lang.String-}
```
public abstract String getSetting(String setting)
```


Получает настройки по имени

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| настройка | java.lang.String | Имя настройки |

**Returns:**
java.lang.String - Возвращает значение настройки
### getSettings() {#getSettings--}
```
public abstract System.Collections.Generic.Dictionary<String,String> getSettings()
```


Получает словарь настроек

**Returns:**
com.aspose.ms.System.Collections.Generic.Dictionary<java.lang.String,java.lang.String> - Возвращает словарь настроек
### importAppointment(String calendarId, Appointment appointment) {#importAppointment-java.lang.String-com.aspose.email.Appointment-}
```
public abstract Appointment importAppointment(String calendarId, Appointment appointment)
```


Импортирует встречу в календарь

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| appointment | [Appointment](../../com.aspose.email/appointment) | Экземпляр объекта встречи для импорта. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns the imported appointment.
### listAccessRules(String calendarId) {#listAccessRules-java.lang.String-}
```
public abstract AccessControlRule[] listAccessRules(String calendarId)
```


Получает список правил доступа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |

**Returns:**
com.aspose.email.AccessControlRule[] - Возвращает список правил доступа
### listAppointmentInstances(String calendarId, String appointmentId) {#listAppointmentInstances-java.lang.String-java.lang.String-}
```
public abstract Appointment[] listAppointmentInstances(String calendarId, String appointmentId)
```


Получает список экземпляров встречи для календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| appointmentId | java.lang.String | Идентификатор встречи. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает список экземпляров встреч для календаря.
### listAppointments(String calendarId) {#listAppointments-java.lang.String-}
```
public abstract Appointment[] listAppointments(String calendarId)
```


Получает список встреч для календаря.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |

**Returns:**
com.aspose.email.Appointment[] - Возвращает список встреч для календаря.
### listCalendars() {#listCalendars--}
```
public abstract ExtendedCalendar[] listCalendars()
```


Получает массив календарей.

**Returns:**
com.aspose.email.ExtendedCalendar[] - Возвращает массив календарей.
### listCalendars(int minAccessRole, boolean showHidden) {#listCalendars-int-boolean-}
```
public abstract ExtendedCalendar[] listCalendars(int minAccessRole, boolean showHidden)
```


Получает массив календарей.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| minAccessRole | int | Эффективная роль доступа, которую аутентифицированный пользователь имеет в календаре. |
| showHidden | boolean | Показать скрытые календари |

**Returns:**
com.aspose.email.ExtendedCalendar[] - Возвращает массив календарей.
### moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId) {#moveAppointment-java.lang.String-java.lang.String-java.lang.String-}
```
public abstract Appointment moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId)
```


Перемещает встречу в другой календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceCalendarId | java.lang.String | Идентификатор исходного календаря. |
| destinationCalendarId | java.lang.String | Идентификатор целевого календаря. |
| appointmentId | java.lang.String | Идентификатор встречи. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns moved appointment.
### moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId, boolean sendNotifications) {#moveAppointment-java.lang.String-java.lang.String-java.lang.String-boolean-}
```
public abstract Appointment moveAppointment(String sourceCalendarId, String destinationCalendarId, String appointmentId, boolean sendNotifications)
```


Перемещает встречу в другой календарь.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceCalendarId | java.lang.String | Идентификатор исходного календаря. |
| destinationCalendarId | java.lang.String | Идентификатор целевого календаря. |
| appointmentId | java.lang.String | Идентификатор встречи. |
| sendNotifications | boolean | Указывает, следует ли отправлять уведомление. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns moved appointment.
### updateAccessRule(String calendarId, AccessControlRule role) {#updateAccessRule-java.lang.String-com.aspose.email.AccessControlRule-}
```
public abstract AccessControlRule updateAccessRule(String calendarId, AccessControlRule role)
```


Обновляет правило доступа

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| role | [AccessControlRule](../../com.aspose.email/accesscontrolrule) | Правило контроля доступа |

**Returns:**
[AccessControlRule](../../com.aspose.email/accesscontrolrule) - Returns updated access rule
### updateAppointment(String calendarId, Appointment appointment) {#updateAppointment-java.lang.String-com.aspose.email.Appointment-}
```
public abstract Appointment updateAppointment(String calendarId, Appointment appointment)
```


Обновляет встречу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendarId | java.lang.String | Идентификатор календаря. |
| appointment | [Appointment](../../com.aspose.email/appointment) | Экземпляр объекта встречи для обновления. |

**Returns:**
[Appointment](../../com.aspose.email/appointment) - Returns updated appointment.
### updateCalendar(Calendar calendar) {#updateCalendar-com.aspose.email.Calendar-}
```
public abstract void updateCalendar(Calendar calendar)
```


Обновляет календарь

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | Экземпляр объекта календаря для обновления. |

### updateCalendar(Calendar calendar, boolean useColorRgbFormat) {#updateCalendar-com.aspose.email.Calendar-boolean-}
```
public abstract void updateCalendar(Calendar calendar, boolean useColorRgbFormat)
```


Обновляет календарь

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| calendar | [Calendar](../../com.aspose.email/calendar) | Экземпляр объекта календаря для обновления. |
| useColorRgbFormat | boolean | Указывает, используется ли формат цвета RGB. |

### updateContact(Contact contact) {#updateContact-com.aspose.email.Contact-}
```
public abstract Contact updateContact(Contact contact)
```


Обновления контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contact | [Contact](../../com.aspose.email/contact) | Контакт для обновления. |

**Returns:**
[Contact](../../com.aspose.email/contact)
### updateContactPhoto(ContactPhoto contactPhoto) {#updateContactPhoto-com.aspose.email.ContactPhoto-}
```
public abstract void updateContactPhoto(ContactPhoto contactPhoto)
```


Создаёт или обновляет фотографию контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| contactPhoto | [ContactPhoto](../../com.aspose.email/contactphoto) | фотография контакта |

