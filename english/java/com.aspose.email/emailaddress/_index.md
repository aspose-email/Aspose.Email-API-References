---
title: EmailAddress
second_title: Aspose.Email for Java API Reference
description: Represents an email address with additional properties such as category routing type and preference.
type: docs
weight: 170
url: /java/com.aspose.email/emailaddress/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MailAddress](../../com.aspose.email/mailaddress)

**All Implemented Interfaces:**
java.lang.Comparable, com.aspose.ms.System.IEquatable
```
public class EmailAddress extends MailAddress implements Comparable<EmailAddress>, System.IEquatable<EmailAddress>
```

Represents an email address with additional properties such as category, routing type, and preference.

This class extends [MailAddress](../../com.aspose.email/mailaddress) and adds properties specific to contact management, such as \#getCategory().getCategory() to classify the email (e.g., work, home, personal), \#getRoutingType().getRoutingType() to specify the delivery method (e.g., SMTP), and \#getPrefered().getPrefered() to mark the primary email address.

Use this class to manage email addresses in contact information, particularly when working with [Contact.getEmailAddresses()](../../com.aspose.email/contact\#getEmailAddresses--) or [EmailAddressList](../../com.aspose.email/emailaddresslist).

```

 // Create email addresses with different categories
 EmailAddress workEmail = new EmailAddress("john.doe@company.com", "John Doe");
 workEmail.setCategory(EmailAddressCategory.getWork());
 workEmail.setRoutingType("SMTP");
 workEmail.setPrefered(true);

 EmailAddress personalEmail = new EmailAddress("john.doe@gmail.com", "John Doe");
 personalEmail.setCategory(EmailAddressCategory.getHome());
 personalEmail.setPrefered(false);

 // Add to contact
 Contact contact = new Contact();
 contact.getEmailAddresses().add(workEmail);
 contact.getEmailAddresses().add(personalEmail);
 
```
## Constructors

| Constructor | Description |
| --- | --- |
| [EmailAddress()](#EmailAddress--) | Initializes a new instance of the [EmailAddress](../../com.aspose.email/emailaddress) class. |
| [EmailAddress(String address)](#EmailAddress-java.lang.String-) | Initializes a new instance of the [EmailAddress](../../com.aspose.email/emailaddress) class. |
| [EmailAddress(String address, String displayName)](#EmailAddress-java.lang.String-java.lang.String-) | Initializes a new instance of the [EmailAddress](../../com.aspose.email/emailaddress) class. |
## Methods

| Method | Description |
| --- | --- |
| [compareTo(EmailAddress obj)](#compareTo-com.aspose.email.EmailAddress-) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [equals(EmailAddress obj)](#equals-com.aspose.email.EmailAddress-) | Determines whether the specified Object is equal to the current Object. |
| [equals(EmailAddress x, EmailAddress y)](#equals-com.aspose.email.EmailAddress-com.aspose.email.EmailAddress-) | Determines whether the specified object instances are considered equal. |
| [equals(Object obj)](#equals-java.lang.Object-) | Determines whether the specified Object is equal to the current Object. |
| [getAddress()](#getAddress--) | Gets the e-mail address, such as  john@example.com . |
| [getCategory()](#getCategory--) | Gets the category of this email address. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Gets the number of addresses, which is always 1. |
| [getDisplayName()](#getDisplayName--) | Gets the display name, such as  John Smith . |
| [getHost()](#getHost--) | Gets the host part of the address: the part after  @ . |
| [getId()](#getId--) | Gets the identifiers of the address on the server it came from, such as Exchange. |
| [getOriginalAddressString()](#getOriginalAddressString--) | Gets the address exactly as it appeared in the message, before it was parsed. |
| [getParticipationStatus()](#getParticipationStatus--) | Gets the response of the attendee to a meeting request, when the address is a meeting attendee. |
| [getPrefered()](#getPrefered--) | Gets a value which defines whether this address is the preferred one of its category. |
| [getRoutingType()](#getRoutingType--) | Gets the routing type of the email address. |
| [getUser()](#getUser--) | Gets the user part of the address: the part before  @ . |
| [getX500Address()](#getX500Address--) | Gets the Exchange (X.500) form of the address, if the message has one. |
| [get_Item(int i)](#get-Item-int-) | Gets the address itself; the index is ignored. |
| [hashCode()](#hashCode--) | Returns a hash function for this object. |
| [hashCode(EmailAddress obj)](#hashCode-com.aspose.email.EmailAddress-) | Returns a hash function for specified object. |
| [isX500OriginalAddressType()](#isX500OriginalAddressType--) | Indicates whether the original address is of X500 type. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(EmailAddress a, EmailAddress b)](#op-Equality-com.aspose.email.EmailAddress-com.aspose.email.EmailAddress-) | Determines whether the specified objects are equal. |
| [op_Inequality(EmailAddress a, EmailAddress b)](#op-Inequality-com.aspose.email.EmailAddress-com.aspose.email.EmailAddress-) | Determines whether the specified objects are not equal. |
| [setAddress(String value)](#setAddress-java.lang.String-) | Sets the e-mail address, such as  john@example.com . |
| [setCategory(EmailAddressCategory value)](#setCategory-com.aspose.email.EmailAddressCategory-) | Sets the category of this email address. |
| [setDisplayName(String value)](#setDisplayName-java.lang.String-) | Sets the display name, such as  John Smith . |
| [setOriginalAddressString(String value)](#setOriginalAddressString-java.lang.String-) | Sets the address exactly as it appeared in the message, before it was parsed. |
| [setParticipationStatus(int value)](#setParticipationStatus-int-) | Sets the response of the attendee to a meeting request, when the address is a meeting attendee. |
| [setPrefered(boolean value)](#setPrefered-boolean-) | Sets a value which defines whether this address is the preferred one of its category. |
| [setRoutingType(String value)](#setRoutingType-java.lang.String-) | Sets the routing type of the email address. |
| [toString()](#toString--) | Returns a string that represents the current object. |
| [toX500String()](#toX500String--) | Returns a String that represents this instance in Exchange format. |
| [to_MailAddress(MailAddressCollection addresses)](#to-MailAddress-com.aspose.email.MailAddressCollection-) | Performs an implicit conversion from [MailAddressCollection](../../com.aspose.email/mailaddresscollection) to [MailAddress](../../com.aspose.email/mailaddress). |
| [to_MailAddress(String address)](#to-MailAddress-java.lang.String-) | Performs an implicit conversion from String to [MailAddress](../../com.aspose.email/mailaddress). |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### EmailAddress() {#EmailAddress--}
```
public EmailAddress()
```


Initializes a new instance of the [EmailAddress](../../com.aspose.email/emailaddress) class.

### EmailAddress(String address) {#EmailAddress-java.lang.String-}
```
public EmailAddress(String address)
```


Initializes a new instance of the [EmailAddress](../../com.aspose.email/emailaddress) class.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| address | java.lang.String | The mail address. |

### EmailAddress(String address, String displayName) {#EmailAddress-java.lang.String-java.lang.String-}
```
public EmailAddress(String address, String displayName)
```


Initializes a new instance of the [EmailAddress](../../com.aspose.email/emailaddress) class.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| address | java.lang.String | The mail address. |
| displayName | java.lang.String | The display name. |

### compareTo(EmailAddress obj) {#compareTo-com.aspose.email.EmailAddress-}
```
public int compareTo(EmailAddress obj)
```


Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [EmailAddress](../../com.aspose.email/emailaddress) | An object to compare with this instance, or  null . |

**Returns:**
int - This method returns: a value less than 0 if this is less than value; 0 if this is equal to value; a value greater than 0 if this is greater than value.
### equals(EmailAddress obj) {#equals-com.aspose.email.EmailAddress-}
```
public final boolean equals(EmailAddress obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [EmailAddress](../../com.aspose.email/emailaddress) | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### equals(EmailAddress x, EmailAddress y) {#equals-com.aspose.email.EmailAddress-com.aspose.email.EmailAddress-}
```
public final boolean equals(EmailAddress x, EmailAddress y)
```


Determines whether the specified object instances are considered equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| x | [EmailAddress](../../com.aspose.email/emailaddress) | The first object to compare. |
| y | [EmailAddress](../../com.aspose.email/emailaddress) | The second object to compare. |

**Returns:**
boolean -  true  if the objects are considered equal; otherwise,  false . If both  x  and  y  are  null , the method returns  true .
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Determines whether the specified Object is equal to the current Object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | The Object to compare with the current Object. |

**Returns:**
boolean - Returns a boolean indicating if the passed in object obj is Equal to this.
### getAddress() {#getAddress--}
```
public final String getAddress()
```


Gets the e-mail address, such as  john@example.com .

**Returns:**
java.lang.String - The e-mail address.
### getCategory() {#getCategory--}
```
public final EmailAddressCategory getCategory()
```


Gets the category of this email address.

**Returns:**
[EmailAddressCategory](../../com.aspose.email/emailaddresscategory) - An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) that says what the address is for, such as [EmailAddressCategory.getHome()](../../com.aspose.email/emailaddresscategory\#getHome--) or [EmailAddressCategory.getWork()](../../com.aspose.email/emailaddresscategory\#getWork--).
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public final int getCount()
```


Gets the number of addresses, which is always 1. Together with the indexer it lets an address be used where a list is expected.

**Returns:**
int
### getDisplayName() {#getDisplayName--}
```
public final String getDisplayName()
```


Gets the display name, such as  John Smith .

**Returns:**
java.lang.String - The display name.
### getHost() {#getHost--}
```
public final String getHost()
```


Gets the host part of the address: the part after  @ .

**Returns:**
java.lang.String - The host.
### getId() {#getId--}
```
public final ObjectIdentifier getId()
```


Gets the identifiers of the address on the server it came from, such as Exchange.

**Returns:**
[ObjectIdentifier](../../com.aspose.email/objectidentifier)
### getOriginalAddressString() {#getOriginalAddressString--}
```
public final String getOriginalAddressString()
```


Gets the address exactly as it appeared in the message, before it was parsed.

**Returns:**
java.lang.String - The original address string.
### getParticipationStatus() {#getParticipationStatus--}
```
public final int getParticipationStatus()
```


Gets the response of the attendee to a meeting request, when the address is a meeting attendee.

**Returns:**
int
### getPrefered() {#getPrefered--}
```
public final boolean getPrefered()
```


Gets a value which defines whether this address is the preferred one of its category.

**Returns:**
boolean -  true  when this is the address to use before the others of the same category; otherwise,  false .
### getRoutingType() {#getRoutingType--}
```
public final String getRoutingType()
```


Gets the routing type of the email address.

**Returns:**
java.lang.String - The transport the address belongs to, such as "SMTP" or "EX" for an Exchange distinguished name.
### getUser() {#getUser--}
```
public final String getUser()
```


Gets the user part of the address: the part before  @ .

**Returns:**
java.lang.String - The user name.
### getX500Address() {#getX500Address--}
```
public final String getX500Address()
```


Gets the Exchange (X.500) form of the address, if the message has one.

**Returns:**
java.lang.String
### get_Item(int i) {#get-Item-int-}
```
public final MailAddress get_Item(int i)
```


Gets the address itself; the index is ignored.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| i | int | Ignored. |

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress) - This address.
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returns a hash function for this object.

**Returns:**
int - Returns a hash function for this object.
### hashCode(EmailAddress obj) {#hashCode-com.aspose.email.EmailAddress-}
```
public final int hashCode(EmailAddress obj)
```


Returns a hash function for specified object.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| obj | [EmailAddress](../../com.aspose.email/emailaddress) | The object for which a hash code is to be returned. |

**Returns:**
int - Returns a hash function for specified object.
### isX500OriginalAddressType() {#isX500OriginalAddressType--}
```
public final boolean isX500OriginalAddressType()
```


Indicates whether the original address is of X500 type.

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




### op_Equality(EmailAddress a, EmailAddress b) {#op-Equality-com.aspose.email.EmailAddress-com.aspose.email.EmailAddress-}
```
public static boolean op_Equality(EmailAddress a, EmailAddress b)
```


Determines whether the specified objects are equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [EmailAddress](../../com.aspose.email/emailaddress) | First object to compare. |
| b | [EmailAddress](../../com.aspose.email/emailaddress) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are equal, otherwise  false .
### op_Inequality(EmailAddress a, EmailAddress b) {#op-Inequality-com.aspose.email.EmailAddress-com.aspose.email.EmailAddress-}
```
public static boolean op_Inequality(EmailAddress a, EmailAddress b)
```


Determines whether the specified objects are not equal.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| a | [EmailAddress](../../com.aspose.email/emailaddress) | First object to compare. |
| b | [EmailAddress](../../com.aspose.email/emailaddress) | Second object to compare. |

**Returns:**
boolean - Returns  true  if objects are not equal, otherwise  false .
### setAddress(String value) {#setAddress-java.lang.String-}
```
public final void setAddress(String value)
```


Sets the e-mail address, such as  john@example.com .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The e-mail address. |

### setCategory(EmailAddressCategory value) {#setCategory-com.aspose.email.EmailAddressCategory-}
```
public final void setCategory(EmailAddressCategory value)
```


Sets the category of this email address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) | An [EmailAddressCategory](../../com.aspose.email/emailaddresscategory) that says what the address is for, such as [EmailAddressCategory.getHome()](../../com.aspose.email/emailaddresscategory\#getHome--) or [EmailAddressCategory.getWork()](../../com.aspose.email/emailaddresscategory\#getWork--). |

### setDisplayName(String value) {#setDisplayName-java.lang.String-}
```
public final void setDisplayName(String value)
```


Sets the display name, such as  John Smith .

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The display name. |

### setOriginalAddressString(String value) {#setOriginalAddressString-java.lang.String-}
```
public final void setOriginalAddressString(String value)
```


Sets the address exactly as it appeared in the message, before it was parsed.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The original address string. |

### setParticipationStatus(int value) {#setParticipationStatus-int-}
```
public final void setParticipationStatus(int value)
```


Sets the response of the attendee to a meeting request, when the address is a meeting attendee.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setPrefered(boolean value) {#setPrefered-boolean-}
```
public final void setPrefered(boolean value)
```


Sets a value which defines whether this address is the preferred one of its category.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  true  when this is the address to use before the others of the same category; otherwise,  false . |

### setRoutingType(String value) {#setRoutingType-java.lang.String-}
```
public final void setRoutingType(String value)
```


Sets the routing type of the email address.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String | The transport the address belongs to, such as "SMTP" or "EX" for an Exchange distinguished name. |

### toString() {#toString--}
```
public String toString()
```


Returns a string that represents the current object.

**Returns:**
java.lang.String - Returns a string that represents the current object.
### toX500String() {#toX500String--}
```
public String toX500String()
```


Returns a String that represents this instance in Exchange format.

**Returns:**
java.lang.String - A String that represents this instance in Exchange format.
### to_MailAddress(MailAddressCollection addresses) {#to-MailAddress-com.aspose.email.MailAddressCollection-}
```
public static MailAddress to_MailAddress(MailAddressCollection addresses)
```


Performs an implicit conversion from [MailAddressCollection](../../com.aspose.email/mailaddresscollection) to [MailAddress](../../com.aspose.email/mailaddress).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| addresses | [MailAddressCollection](../../com.aspose.email/mailaddresscollection) | The address collection. |

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress) - The result of the conversion.
### to_MailAddress(String address) {#to-MailAddress-java.lang.String-}
```
public static MailAddress to_MailAddress(String address)
```


Performs an implicit conversion from String to [MailAddress](../../com.aspose.email/mailaddress).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| address | java.lang.String | The address. |

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress) - The result of the conversion.
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

