---
title: "MapiObjectProperty"
second_title: "Aspose.Email for Java API Reference"
description: "Представляет пользовательский объект, включённый в документы Outlook Message."
type: docs
weight: 475
url: /ru/java/com.aspose.email/mapiobjectproperty/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MapiProperty](../../com.aspose.email/mapiproperty)
```
public class MapiObjectProperty extends MapiProperty
```

Представляет пользовательский объект, включённый в документы Outlook Message.
## Методы

| Метод | Описание |
| --- | --- |
| [createMapiPropertyFromBytes(long tag, byte[] data)](#createMapiPropertyFromBytes-long-byte---) | Создаёт свойство mapi из байтов. |
| [createMapiPropertyFromDateTime(long tag, Date data)](#createMapiPropertyFromDateTime-long-java.util.Date-) | Создаёт свойство mapi из даты и времени. |
| [createMapiPropertyFromLong(long tag, long data)](#createMapiPropertyFromLong-long-long-) | Создаёт свойство mapi из long. |
| [createMapiPropertyFromLong(long tag, long data, long delimiter)](#createMapiPropertyFromLong-long-long-long-) | Создаёт свойство mapi из long. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getBoolean()](#getBoolean--) | Получает первые байты бинарных данных как логическое значение. |
| [getClass()](#getClass--) |  |
| [getCurrency()](#getCurrency--) | Получает валюту в виде строки, используя указанную кодовую страницу. |
| [getData()](#getData--) | Получает бинарные данные. |
| [getDataType()](#getDataType--) | Получает тип данных. |
| [getDateTime()](#getDateTime--) | Получает первые байты бинарных данных как дату и время. |
| [getDescriptor()](#getDescriptor--) | Получает дескриптор свойства MAPI. |
| [getDocumentName()](#getDocumentName--) | Получает имя документа. |
| [getDouble()](#getDouble--) | Получает байты бинарных данных как double. |
| [getFloat()](#getFloat--) | Получает байты бинарных данных как float. |
| [getFloatingDate()](#getFloatingDate--) | Получает байты бинарных данных как DateTime. |
| [getGuidValue()](#getGuidValue--) | Получает байты бинарных данных как Guid. |
| [getIdentifier()](#getIdentifier--) | Получает идентификатор. |
| [getInt32()](#getInt32--) | Получает первые 4 байта бинарных данных как int32. |
| [getLong()](#getLong--) | Получает первые 8 байт бинарных данных как long. |
| [getMVEntries()](#getMVEntries--) | Получает список записей MV. |
| [getMultipleBinary()](#getMultipleBinary--) | Получает несколько бинарных данных. |
| [getMultipleBoolean()](#getMultipleBoolean--) | Получает несколько логических значений. |
| [getMultipleCurrency()](#getMultipleCurrency--) | Получает несколько десятичных значений. |
| [getMultipleFloating32()](#getMultipleFloating32--) | Получает несколько значений типа float. |
| [getMultipleFloating64()](#getMultipleFloating64--) | Получает несколько значений типа double. |
| [getMultipleFloatingTime()](#getMultipleFloatingTime--) | Получает несколько значений DateTime. |
| [getMultipleGuid()](#getMultipleGuid--) | Получает несколько значений Guid. |
| [getMultipleInteger16()](#getMultipleInteger16--) | Получает несколько значений Int16. |
| [getMultipleInteger32()](#getMultipleInteger32--) | Получает несколько значений Int32. |
| [getMultipleInteger64()](#getMultipleInteger64--) | Получает несколько значений Int64. |
| [getMultipleString()](#getMultipleString--) | Получает несколько строковых данных. |
| [getMultipleTime()](#getMultipleTime--) | Получает несколько значений DateTime. |
| [getName()](#getName--) | Получает имя. |
| [getOleDocumentFormat()](#getOleDocumentFormat--) | Получает тип формата OLE. |
| [getProperties()](#getProperties--) | Получает коллекцию свойств MAPI. |
| [getPropertyTagName()](#getPropertyTagName--) | Получает PropertyName. |
| [getShort()](#getShort--) | Получает первые 2 байта бинарных данных как short. |
| [getString()](#getString--) | Получает бинарные данные как строку. |
| [getString(int codepage)](#getString-int-) | Получает бинарные данные как строку, используя указанную кодовую страницу. |
| [getTag()](#getTag--) | Получает тег. |
| [getValue()](#getValue--) | Получает значение как объект |
| [hashCode()](#hashCode--) |  |
| [isNamed()](#isNamed--) | Указывает, является ли свойство именованным свойством. |
| [isOutlookMessage()](#isOutlookMessage--) | Указывает, является ли свойство объекта вложенным сообщением Outlook. |
| [isSigned()](#isSigned--) | Указывает, подписаны ли двоичные данные. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setSigned(boolean value)](#setSigned-boolean-) | Указывает, подписаны ли двоичные данные. |
| [toMapiMessage()](#toMapiMessage--) | Создаёт MapiMessage из данных объекта. |
| [toString()](#toString--) | Возвращает String, представляющий текущий Object. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### createMapiPropertyFromBytes(long tag, byte[] data) {#createMapiPropertyFromBytes-long-byte---}
```
public static MapiProperty createMapiPropertyFromBytes(long tag, byte[] data)
```


Создаёт свойство mapi из байтов.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tag | long | Тег. |
| данные | byte[] | Данные. |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - 
### createMapiPropertyFromDateTime(long tag, Date data) {#createMapiPropertyFromDateTime-long-java.util.Date-}
```
public static MapiProperty createMapiPropertyFromDateTime(long tag, Date data)
```


Создаёт свойство mapi из даты и времени.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tag | long | Тег. |
| данные | java.util.Date | Данные. |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - 
### createMapiPropertyFromLong(long tag, long data) {#createMapiPropertyFromLong-long-long-}
```
public static MapiProperty createMapiPropertyFromLong(long tag, long data)
```


Создаёт свойство mapi из long.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tag | long | Тег. |
| данные | long | Данные. |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - 
### createMapiPropertyFromLong(long tag, long data, long delimiter) {#createMapiPropertyFromLong-long-long-long-}
```
public static MapiProperty createMapiPropertyFromLong(long tag, long data, long delimiter)
```


Создаёт свойство mapi из long.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| tag | long | Тег. |
| данные | long | Данные. |
| delimiter | long | Разделитель. |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - 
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
### getBoolean() {#getBoolean--}
```
public boolean getBoolean()
```


Получает первые байты бинарных данных как логическое значение.

**Returns:**
boolean - Логическое значение.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCurrency() {#getCurrency--}
```
public BigDecimal getCurrency()
```


Получает валюту в виде строки, используя указанную кодовую страницу.

**Returns:**
java.math.BigDecimal - Строка, содержащая двоичные данные.
### getData() {#getData--}
```
public byte[] getData()
```


Получает бинарные данные.

**Returns:**
byte[]
### getDataType() {#getDataType--}
```
public int getDataType()
```


Получает тип данных.

**Returns:**
int
### getDateTime() {#getDateTime--}
```
public Date getDateTime()
```


Получает первые байты бинарных данных как дату и время.

**Returns:**
java.util.Date - Значение даты и времени.
### getDescriptor() {#getDescriptor--}
```
public final PropertyDescriptor getDescriptor()
```


Получает дескриптор свойства MAPI.

**Returns:**
[PropertyDescriptor](../../com.aspose.email/propertydescriptor)
### getDocumentName() {#getDocumentName--}
```
public final String getDocumentName()
```


Получает имя документа.

**Returns:**
java.lang.String
### getDouble() {#getDouble--}
```
public double getDouble()
```


Получает байты бинарных данных как double.

**Returns:**
double - Значение типа double.
### getFloat() {#getFloat--}
```
public float getFloat()
```


Получает байты бинарных данных как float.

**Returns:**
float - Значение типа double.
### getFloatingDate() {#getFloatingDate--}
```
public Date getFloatingDate()
```


Получает байты бинарных данных как DateTime.

**Returns:**
java.util.Date - Значение DateTime.
### getGuidValue() {#getGuidValue--}
```
public UUID getGuidValue()
```


Получает байты бинарных данных как Guid.

**Returns:**
java.util.UUID - Значение Guid.
### getIdentifier() {#getIdentifier--}
```
public long getIdentifier()
```


Получает идентификатор.

**Returns:**
long
### getInt32() {#getInt32--}
```
public int getInt32()
```


Получает первые 4 байта бинарных данных как int32.

**Returns:**
int - Значение int32.
### getLong() {#getLong--}
```
public long getLong()
```


Получает первые 8 байт бинарных данных как long.

**Returns:**
long - Значение типа long.
### getMVEntries() {#getMVEntries--}
```
public final System.Collections.IList getMVEntries()
```


Получает список записей MV.

**Returns:**
com.aspose.ms.System.Collections.IList
### getMultipleBinary() {#getMultipleBinary--}
```
public final byte[][] getMultipleBinary()
```


Получает несколько бинарных данных.

**Returns:**
byte[][] - Несколько массивов байтов.
### getMultipleBoolean() {#getMultipleBoolean--}
```
public final boolean[] getMultipleBoolean()
```


Получает несколько логических значений.

**Returns:**
boolean[] - Массив булевых значений.
### getMultipleCurrency() {#getMultipleCurrency--}
```
public final BigDecimal[] getMultipleCurrency()
```


Получает несколько десятичных значений.

**Returns:**
java.math.BigDecimal[] - Массив десятичных чисел.
### getMultipleFloating32() {#getMultipleFloating32--}
```
public final float[] getMultipleFloating32()
```


Получает несколько значений типа float.

**Returns:**
float[] - Массив чисел с плавающей точкой.
### getMultipleFloating64() {#getMultipleFloating64--}
```
public final double[] getMultipleFloating64()
```


Получает несколько значений типа double.

**Returns:**
double[] - Массив двойной точности.
### getMultipleFloatingTime() {#getMultipleFloatingTime--}
```
public final Date[] getMultipleFloatingTime()
```


Получает несколько значений DateTime.

**Returns:**
java.util.Date[] - Массив DateTime.
### getMultipleGuid() {#getMultipleGuid--}
```
public final UUID[] getMultipleGuid()
```


Получает несколько значений Guid.

**Returns:**
java.util.UUID[] - Массив GUID.
### getMultipleInteger16() {#getMultipleInteger16--}
```
public final short[] getMultipleInteger16()
```


Получает несколько значений Int16.

**Returns:**
short[] - Массив Int16.
### getMultipleInteger32() {#getMultipleInteger32--}
```
public final int[] getMultipleInteger32()
```


Получает несколько значений Int32.

**Returns:**
int[] - Массив Int32.
### getMultipleInteger64() {#getMultipleInteger64--}
```
public final long[] getMultipleInteger64()
```


Получает несколько значений Int64.

**Returns:**
long[] - Массив Int64.
### getMultipleString() {#getMultipleString--}
```
public final String[] getMultipleString()
```


Получает несколько строковых данных.

**Returns:**
java.lang.String[] - Массив строк.
### getMultipleTime() {#getMultipleTime--}
```
public final Date[] getMultipleTime()
```


Получает несколько значений DateTime.

**Returns:**
java.util.Date[] - Массив DateTime.
### getName() {#getName--}
```
public String getName()
```


Получает имя.

**Returns:**
java.lang.String
### getOleDocumentFormat() {#getOleDocumentFormat--}
```
public final OleDocumentFormat getOleDocumentFormat()
```


Получает тип формата OLE.

**Returns:**
[OleDocumentFormat](../../com.aspose.email/oledocumentformat)
### getProperties() {#getProperties--}
```
public final MapiPropertyCollection getProperties()
```


Получает коллекцию свойств MAPI.

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getPropertyTagName() {#getPropertyTagName--}
```
public String getPropertyTagName()
```


Получает PropertyName.

**Returns:**
java.lang.String
### getShort() {#getShort--}
```
public short getShort()
```


Получает первые 2 байта бинарных данных как short.

**Returns:**
short - Значение short.
### getString() {#getString--}
```
public String getString()
```


Получает бинарные данные как строку.

**Returns:**
java.lang.String - Строка, содержащая бинарные данные.
### getString(int codepage) {#getString-int-}
```
public String getString(int codepage)
```


Получает бинарные данные как строку, используя указанную кодовую страницу.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| кодовая страница | int | Кодовая страница. |

**Returns:**
java.lang.String - Строка, содержащая бинарные данные.
### getTag() {#getTag--}
```
public long getTag()
```


Получает тег.

**Returns:**
long
### getValue() {#getValue--}
```
public final Object getValue()
```


Получает значение как объект

**Returns:**
java.lang.Object - значение свойства
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isNamed() {#isNamed--}
```
public final boolean isNamed()
```


Указывает, является ли свойство именованным свойством.

**Returns:**
boolean
### isOutlookMessage() {#isOutlookMessage--}
```
public final boolean isOutlookMessage()
```


Указывает, является ли свойство объекта вложенным сообщением Outlook.

**Returns:**
boolean
### isSigned() {#isSigned--}
```
public boolean isSigned()
```


Указывает, подписаны ли двоичные данные.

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




### setSigned(boolean value) {#setSigned-boolean-}
```
public void setSigned(boolean value)
```


Указывает, подписаны ли двоичные данные.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| value | boolean |  |

### toMapiMessage() {#toMapiMessage--}
```
public final MapiMessage toMapiMessage()
```


Создаёт MapiMessage из данных объекта.

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - The resultant [MapiMessage](../../com.aspose.email/mapimessage).
### toString() {#toString--}
```
public String toString()
```


Возвращает String, представляющий текущий Object.

**Returns:**
java.lang.String — String, представляющий текущий Object.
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

