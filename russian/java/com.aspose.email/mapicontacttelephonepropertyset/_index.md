---
title: "MapiContactTelephonePropertySet"
second_title: "Aspose.Email for Java API Reference"
description: "Укажите дополнительные телефонные номера для контакта"
type: docs
weight: 451
url: /ru/java/com.aspose.email/mapicontacttelephonepropertyset/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MapiContactPropertySet](../../com.aspose.email/mapicontactpropertyset)
```
public final class MapiContactTelephonePropertySet extends MapiContactPropertySet
```

Укажите дополнительные телефонные номера для контакта
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [MapiContactTelephonePropertySet()](#MapiContactTelephonePropertySet--) | Инициализирует новый экземпляр класса [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset) |
| [MapiContactTelephonePropertySet(String primaryTelephoneNumber)](#MapiContactTelephonePropertySet-java.lang.String-) | Инициализирует новый экземпляр класса [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset). |
| [MapiContactTelephonePropertySet(MapiPropertyCollection properties)](#MapiContactTelephonePropertySet-com.aspose.email.MapiPropertyCollection-) | Инициализирует новый экземпляр класса [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset) |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAssistantTelephoneNumber()](#getAssistantTelephoneNumber--) | Получает или задает телефонный номер помощника контакта |
| [getBusiness2TelephoneNumber()](#getBusiness2TelephoneNumber--) | Получает или задает второй рабочий телефонный номер |
| [getBusinessTelephoneNumber()](#getBusinessTelephoneNumber--) | Получает или задает рабочий телефонный номер |
| [getCallbackTelephoneNumber()](#getCallbackTelephoneNumber--) | Получает или задает номер обратного телефона |
| [getCarTelephoneNumber()](#getCarTelephoneNumber--) | Получает или задает номер автомобильного телефона |
| [getClass()](#getClass--) |  |
| [getCompanyMainTelephoneNumber()](#getCompanyMainTelephoneNumber--) | Получает или задает номер телефона компании |
| [getDefaultTelephoneNumber()](#getDefaultTelephoneNumber--) | Значение по умолчанию электронного адреса, используется, когда пользователь не задаёт электронный адрес, если свойство UseAutocomplete установлено в 'true'. |
| [getHome2TelephoneNumber()](#getHome2TelephoneNumber--) | Получает или задает второй домашний номер телефона |
| [getHomeTelephoneNumber()](#getHomeTelephoneNumber--) | Получает или задает домашний номер телефона |
| [getIsdnNumber()](#getIsdnNumber--) | Получает или задает номер интегрированной цифровой сети услуг (ISDN) |
| [getMobileTelephoneNumber()](#getMobileTelephoneNumber--) | Получает или задает номер мобильного телефона |
| [getOtherTelephoneNumber()](#getOtherTelephoneNumber--) | Получает или задает альтернативный номер телефона |
| [getPagerTelephoneNumber()](#getPagerTelephoneNumber--) | Получает или задает номер телефона пейджера |
| [getPrimaryTelephoneNumber()](#getPrimaryTelephoneNumber--) | Получает или задает основной номер телефона |
| [getRadioTelephoneNumber()](#getRadioTelephoneNumber--) | Получает или задает номер радиотелефона |
| [getTelexNumber()](#getTelexNumber--) | Получает или задает номер телекса |
| [getTtyTddPhoneNumber()](#getTtyTddPhoneNumber--) | Получает или задает номер телефона для текстового телефона (TTY) контакта или телекоммуникационного устройства для глухих (TDD) |
| [getUseAutocomplete()](#getUseAutocomplete--) | Указывает, что один электронный адрес заполняется автоматически, если пользователь не задаёт ни одного электронного адреса. |
| [hashCode()](#hashCode--) |  |
| [isEmpty()](#isEmpty--) | Показывает, пустой ли MapiContactTelephonePropertySet |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAssistantTelephoneNumber(String value)](#setAssistantTelephoneNumber-java.lang.String-) | Получает или задает телефонный номер помощника контакта |
| [setBusiness2TelephoneNumber(String value)](#setBusiness2TelephoneNumber-java.lang.String-) | Получает или задает второй рабочий телефонный номер |
| [setBusinessTelephoneNumber(String value)](#setBusinessTelephoneNumber-java.lang.String-) | Получает или задает рабочий телефонный номер |
| [setCallbackTelephoneNumber(String value)](#setCallbackTelephoneNumber-java.lang.String-) | Получает или задает номер обратного телефона |
| [setCarTelephoneNumber(String value)](#setCarTelephoneNumber-java.lang.String-) | Получает или задает номер автомобильного телефона |
| [setCompanyMainTelephoneNumber(String value)](#setCompanyMainTelephoneNumber-java.lang.String-) | Получает или задает номер телефона компании |
| [setDefaultTelephoneNumber(String value)](#setDefaultTelephoneNumber-java.lang.String-) | Значение по умолчанию электронного адреса, используется, когда пользователь не задаёт электронный адрес, если свойство UseAutocomplete установлено в 'true'. |
| [setHome2TelephoneNumber(String value)](#setHome2TelephoneNumber-java.lang.String-) | Получает или задает второй домашний номер телефона |
| [setHomeTelephoneNumber(String value)](#setHomeTelephoneNumber-java.lang.String-) | Получает или задает домашний номер телефона |
| [setIsdnNumber(String value)](#setIsdnNumber-java.lang.String-) | Получает или задает номер интегрированной цифровой сети услуг (ISDN) |
| [setMobileTelephoneNumber(String value)](#setMobileTelephoneNumber-java.lang.String-) | Получает или задает номер мобильного телефона |
| [setOtherTelephoneNumber(String value)](#setOtherTelephoneNumber-java.lang.String-) | Получает или задает альтернативный номер телефона |
| [setPagerTelephoneNumber(String value)](#setPagerTelephoneNumber-java.lang.String-) | Получает или задает номер телефона пейджера |
| [setPrimaryTelephoneNumber(String value)](#setPrimaryTelephoneNumber-java.lang.String-) | Получает или задает основной номер телефона |
| [setRadioTelephoneNumber(String value)](#setRadioTelephoneNumber-java.lang.String-) | Получает или задает номер радиотелефона |
| [setTelexNumber(String value)](#setTelexNumber-java.lang.String-) | Получает или задает номер телекса |
| [setTtyTddPhoneNumber(String value)](#setTtyTddPhoneNumber-java.lang.String-) | Получает или задает номер телефона для текстового телефона (TTY) контакта или телекоммуникационного устройства для глухих (TDD) |
| [setUseAutocomplete(boolean value)](#setUseAutocomplete-boolean-) | Указывает, что один электронный адрес заполняется автоматически, если пользователь не задаёт ни одного электронного адреса. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MapiContactTelephonePropertySet() {#MapiContactTelephonePropertySet--}
```
public MapiContactTelephonePropertySet()
```


Инициализирует новый экземпляр класса [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset)

### MapiContactTelephonePropertySet(String primaryTelephoneNumber) {#MapiContactTelephonePropertySet-java.lang.String-}
```
public MapiContactTelephonePropertySet(String primaryTelephoneNumber)
```


Инициализирует новый экземпляр класса [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset).

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| primaryTelephoneNumber | java.lang.String | Основной номер телефона. |

### MapiContactTelephonePropertySet(MapiPropertyCollection properties) {#MapiContactTelephonePropertySet-com.aspose.email.MapiPropertyCollection-}
```
public MapiContactTelephonePropertySet(MapiPropertyCollection properties)
```


Инициализирует новый экземпляр класса [MapiContactTelephonePropertySet](../../com.aspose.email/mapicontacttelephonepropertyset)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| properties | [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection) | Коллекция [MapiPropertyCollection](../../com.aspose.email/mapipropertycollection), содержащая телефонные свойства контакта |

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
### getAssistantTelephoneNumber() {#getAssistantTelephoneNumber--}
```
public final String getAssistantTelephoneNumber()
```


Получает или задает телефонный номер помощника контакта

**Returns:**
java.lang.String
### getBusiness2TelephoneNumber() {#getBusiness2TelephoneNumber--}
```
public final String getBusiness2TelephoneNumber()
```


Получает или задает второй рабочий телефонный номер

**Returns:**
java.lang.String
### getBusinessTelephoneNumber() {#getBusinessTelephoneNumber--}
```
public final String getBusinessTelephoneNumber()
```


Получает или задает рабочий телефонный номер

**Returns:**
java.lang.String
### getCallbackTelephoneNumber() {#getCallbackTelephoneNumber--}
```
public final String getCallbackTelephoneNumber()
```


Получает или задает номер обратного телефона

**Returns:**
java.lang.String
### getCarTelephoneNumber() {#getCarTelephoneNumber--}
```
public final String getCarTelephoneNumber()
```


Получает или задает номер автомобильного телефона

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCompanyMainTelephoneNumber() {#getCompanyMainTelephoneNumber--}
```
public final String getCompanyMainTelephoneNumber()
```


Получает или задает номер телефона компании

**Returns:**
java.lang.String
### getDefaultTelephoneNumber() {#getDefaultTelephoneNumber--}
```
public final String getDefaultTelephoneNumber()
```


Значение по умолчанию электронного адреса, используется, когда пользователь не задаёт электронный адрес, если свойство UseAutocomplete установлено в 'true'.

**Returns:**
java.lang.String
### getHome2TelephoneNumber() {#getHome2TelephoneNumber--}
```
public final String getHome2TelephoneNumber()
```


Получает или задает второй домашний номер телефона

**Returns:**
java.lang.String
### getHomeTelephoneNumber() {#getHomeTelephoneNumber--}
```
public final String getHomeTelephoneNumber()
```


Получает или задает домашний номер телефона

**Returns:**
java.lang.String
### getIsdnNumber() {#getIsdnNumber--}
```
public final String getIsdnNumber()
```


Получает или задает номер интегрированной цифровой сети услуг (ISDN)

**Returns:**
java.lang.String
### getMobileTelephoneNumber() {#getMobileTelephoneNumber--}
```
public final String getMobileTelephoneNumber()
```


Получает или задает номер мобильного телефона

**Returns:**
java.lang.String
### getOtherTelephoneNumber() {#getOtherTelephoneNumber--}
```
public final String getOtherTelephoneNumber()
```


Получает или задает альтернативный номер телефона

**Returns:**
java.lang.String
### getPagerTelephoneNumber() {#getPagerTelephoneNumber--}
```
public final String getPagerTelephoneNumber()
```


Получает или задает номер телефона пейджера

**Returns:**
java.lang.String
### getPrimaryTelephoneNumber() {#getPrimaryTelephoneNumber--}
```
public final String getPrimaryTelephoneNumber()
```


Получает или задает основной номер телефона

**Returns:**
java.lang.String
### getRadioTelephoneNumber() {#getRadioTelephoneNumber--}
```
public final String getRadioTelephoneNumber()
```


Получает или задает номер радиотелефона

**Returns:**
java.lang.String
### getTelexNumber() {#getTelexNumber--}
```
public final String getTelexNumber()
```


Получает или задает номер телекса

**Returns:**
java.lang.String
### getTtyTddPhoneNumber() {#getTtyTddPhoneNumber--}
```
public final String getTtyTddPhoneNumber()
```


Получает или задает номер телефона для текстового телефона (TTY) контакта или телекоммуникационного устройства для глухих (TDD)

**Returns:**
java.lang.String
### getUseAutocomplete() {#getUseAutocomplete--}
```
public final boolean getUseAutocomplete()
```


Указывает, что один электронный адрес заполняется автоматически, если пользователь не задаёт ни одного электронного адреса.

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isEmpty() {#isEmpty--}
```
public final boolean isEmpty()
```


Показывает, пустой ли MapiContactTelephonePropertySet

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




### setAssistantTelephoneNumber(String value) {#setAssistantTelephoneNumber-java.lang.String-}
```
public final void setAssistantTelephoneNumber(String value)
```


Получает или задает телефонный номер помощника контакта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setBusiness2TelephoneNumber(String value) {#setBusiness2TelephoneNumber-java.lang.String-}
```
public final void setBusiness2TelephoneNumber(String value)
```


Получает или задает второй рабочий телефонный номер

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setBusinessTelephoneNumber(String value) {#setBusinessTelephoneNumber-java.lang.String-}
```
public final void setBusinessTelephoneNumber(String value)
```


Получает или задает рабочий телефонный номер

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCallbackTelephoneNumber(String value) {#setCallbackTelephoneNumber-java.lang.String-}
```
public final void setCallbackTelephoneNumber(String value)
```


Получает или задает номер обратного телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCarTelephoneNumber(String value) {#setCarTelephoneNumber-java.lang.String-}
```
public final void setCarTelephoneNumber(String value)
```


Получает или задает номер автомобильного телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setCompanyMainTelephoneNumber(String value) {#setCompanyMainTelephoneNumber-java.lang.String-}
```
public final void setCompanyMainTelephoneNumber(String value)
```


Получает или задает номер телефона компании

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setDefaultTelephoneNumber(String value) {#setDefaultTelephoneNumber-java.lang.String-}
```
public final void setDefaultTelephoneNumber(String value)
```


Значение по умолчанию электронного адреса, используется, когда пользователь не задаёт электронный адрес, если свойство UseAutocomplete установлено в 'true'.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setHome2TelephoneNumber(String value) {#setHome2TelephoneNumber-java.lang.String-}
```
public final void setHome2TelephoneNumber(String value)
```


Получает или задает второй домашний номер телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setHomeTelephoneNumber(String value) {#setHomeTelephoneNumber-java.lang.String-}
```
public final void setHomeTelephoneNumber(String value)
```


Получает или задает домашний номер телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setIsdnNumber(String value) {#setIsdnNumber-java.lang.String-}
```
public final void setIsdnNumber(String value)
```


Получает или задает номер интегрированной цифровой сети услуг (ISDN)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setMobileTelephoneNumber(String value) {#setMobileTelephoneNumber-java.lang.String-}
```
public final void setMobileTelephoneNumber(String value)
```


Получает или задает номер мобильного телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setOtherTelephoneNumber(String value) {#setOtherTelephoneNumber-java.lang.String-}
```
public final void setOtherTelephoneNumber(String value)
```


Получает или задает альтернативный номер телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPagerTelephoneNumber(String value) {#setPagerTelephoneNumber-java.lang.String-}
```
public final void setPagerTelephoneNumber(String value)
```


Получает или задает номер телефона пейджера

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setPrimaryTelephoneNumber(String value) {#setPrimaryTelephoneNumber-java.lang.String-}
```
public final void setPrimaryTelephoneNumber(String value)
```


Получает или задает основной номер телефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setRadioTelephoneNumber(String value) {#setRadioTelephoneNumber-java.lang.String-}
```
public final void setRadioTelephoneNumber(String value)
```


Получает или задает номер радиотелефона

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTelexNumber(String value) {#setTelexNumber-java.lang.String-}
```
public final void setTelexNumber(String value)
```


Получает или задает номер телекса

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setTtyTddPhoneNumber(String value) {#setTtyTddPhoneNumber-java.lang.String-}
```
public final void setTtyTddPhoneNumber(String value)
```


Получает или задает номер телефона для текстового телефона (TTY) контакта или телекоммуникационного устройства для глухих (TDD)

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | java.lang.String |  |

### setUseAutocomplete(boolean value) {#setUseAutocomplete-boolean-}
```
public final void setUseAutocomplete(boolean value)
```


Указывает, что один электронный адрес заполняется автоматически, если пользователь не задаёт ни одного электронного адреса.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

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

