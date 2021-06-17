# SObjectMapper

The SObjectMapper is a class with 2 overloaded static methods: MapToChildren and MapToParent. The purpose of the SObjectMapper is to easily input a parent and child SObject pair and create a map between the two SObjects. Due to the uncertain nature of being able to input any two SObjects, the resulting map returned is one of the generic SObject type.

## MapToChildren

MapToChildren has 3 different overloaded signatures, described below, varying in their use for different use cases. The purpose of each method is to take in a parent-child SObject pair and map the parent SObjects as keys to describe their child SObjects. The return type of each method is a Map of type < SObject, List< SObject> >, meaning that each SObject key is mapped to a list of SObjects representing all of that key's children.

##### `public static Map< SObject, List< SObject > > MapToChildren( List< SObject > parents, List< SObject > children );`

This version of the MapToChildren method takes in two lists of SObjects; the first as the parent SObject and the second as the child SObject. An empty list of either parents or children will cause an IllegalArgumentException to be thrown, as will an input with parent objects having no relationship with the child objects. Use this version of the mapper if you need specific fields to be on the children and the parent objects or want a map of a more restricted set of values. Note that in order to successfully map the SObjects, the child objects MUST have the field that links them to the parent object populated. For example, this would mean you need to query for AccountId on Contact to link Account and Contact SObject lists.

##### `public static Map< SObject, List< SObject > > MapToChildren( List< SObject > parents, String childName );`

This version of the MapToChildren method takes in a single list of SObjects, the parent list, and a String containing the name of the child class to map the parents to. The childName String must be the API name of the SObject. For example, if you wanted to map a list of Accounts to Contacts, you would input `'Contact'` as the childName. Similarly, if you had a custom object named MyObject that was a child of Account, you would input `'MyObject__c'` as the childName. Use this method when the fields of the child object are not necessary to be populated, or if you only need the field that associates the child objects to the parent objects.

##### `public static Map< SObject, List< SObject > > MapToChildren( String parentName, String childName );`

This version of the MapToChildren method takes in two Strings, the first being the name of the parent SObject and the second being the name of the child SObject. Both names must be the API names of the SObjects. Use this method only if you want a map of these objects with no fields populated except for the field that maps them together on the child SObject.

Below is some example code to show usage of the method:
![Example Code](https://i.gyazo.com/aa4d1059598c4a1d251858946fa11400.png)

This code prints to the debug log every Account in the system and all of the Contacts associated with each Account. Note the two uses of the SObjects: each key is an Account, so it is valid to cast the key in the key set to an Account variable and access fields with the . operator. The second use is that for each of the values associated with the key, we can access the desired field using the `SObject.get( fieldName )` method, not having to cast the SObject to a Contact. Both are valid, it is up to your preference which to use.

## MapToParent

Similar to the MapToChildren function, the MapToParent function takes in a parent-child pair but this time in reverse order. MapToParent will take in all the children SObjects and map them as keys to their respective parent SObjects. The resulting Map is of type < SObject, SObject >, meaning that each child SObject maps 1:1 with its parent SObject.

##### `public static Map< SObject, SObject > MapToParent( List< SObject > children, List< SObject > parents );`

This version of the function takes in two lists of SObjects; the first a list of children and the second a list of parents. An empty list of either parents or children will cause an IllegalArgumentException to be thrown, as will an input list of children that have no relationship to the input list of parents. Use this version of the method if you desire your SObjects to have particular fields populated or wish to map a subset of parent objects. Note that in order to properly map the children to their parents, the field that contains a reference to the parent object must be populated. For example, in order to map a list of Contacts to a list of Accounts, the Contacts must all have their AccountId field populated.

##### `public static Map< SObject, SObject > MapToParent( List< SObject > children, String parentName );`

This version of the function takes in a single list of SObjects, the children, and a single String containing the API name of the parent SObject. This will map each of the input children to each of their parent objects based off of the String provided. The parent objects will not have any fields populated, so use this method if it is not important to have field information in the parent objects.

##### `public static Map< SObject, SObject > MapToParent( String childName, String parentName );`

This version of the function takes in two Strings; the first being the API name of the child SObject and the second being the API name of the parent SObject. The resulting map will be one of every child SObject in the system and each of those SObject's parent SObject, as provided in the `parentName` String. Use this method if it is not important for any SObject to have fields populated except for the field relating the children SObjects to the parent SObjects.

Below is some example code to show usage of the method:
![Example Code](https://i.gyazo.com/a2378df437749dcb36ae864f7eb5bc71.png)

This code displays to the log the Account name of each Contact in the system as well as the Contact's first and last name. Note the two uses of SObjects: the first is that each key is a Contact, so it is valid to cast the key to a Contact variable and access fields using the . operator. The second use leaves the Account as an SObject and uses the `SObject.get( fieldName )` method in order to access the field information without needing to cast the SObject. Either approach is valid in either circumstance, so use the one that fits your needs the best.