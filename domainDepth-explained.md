The information that appears on your front end web page is passed via websockets, with your page being the front-end connection receving JSON results. The DOM object will only contain selected items and their dependent selected lists at any one time.

This is a secure way of interacting with any of your given domainClasses that have a hasMany/belongsTo(full / loose) dependencies supported. 

Before any confusion arises in regards to depth. The plugin by default supports unlimited depth going forwards. so item a depends on b depends on c and it can go on an on. The depth configuration provided is for direct relationships so object A has direct relations with 40 other domainClasses. This means 

```
Class a {
  static hasMany=[1:1,2:2...XX]
  }
 ```
  
 Where XX is the depth you define, by default the plugin will use 4 if not defined. 
 
 This would only be used where you define 
 
 ```
 domain2 = "somePackage/somDomainClass"
 domain3 = "somePackage/somDomainClass"
 domain4 = "somePackage/somDomainClass"
 ...  
 ```
 
 In the above example you got to domain4 so your depth would be 4.
 
 Set 
 ```
 domainDepth="0"
 ```
 if its from one object to another but if in the case of above hasMany and you wish to load up those many then increase in your call. Refer to the video and example site.
 
 You can also override the config value globally in your Config.groovy discussed further down.
 
 
 #### Refer to multi select pages to understand what depth relates to.
 
 
    
When selections are made the backend initially keeps a map of user definitions per call/job. When a request comes in, the format is this is my divId and this is my current selected value.

The backend then finds the relevant map that has the domain details for this call and passes the value to process. 

It then returns the full dependent result set as JSON through websockets (this being the backend user connected via the ClientProcess.groovy). To the front end webpage user. The webpage user picks up JSON result set and ammends either the select or dataList options list relevant divId.

This is a result of security issues faced by many who used [ajaxdependancyselection plugin](https://github.com/vahidhedayati/ajaxdependancyselection). 
