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
 
 In the above example you got to domain4 so your depth would be 4.
 
 Set 
 ```
<bo:selecta
...
 domainDepth="0"
../>
 ```

 If its from one object to another but if in the case of above hasMany and you wish to load up those many then increase in your call. Refer to the video and example site.
 Set 
 ```
<bo:selecta
...
 domainDepth="0"
../>
 ```

You can also override the config value globally in your Config.groovy discussed further down.
 
#### Refer to multi select pages to understand what depth relates to.
