You can either override this for overall result set in your Config.grooy or set per bo:selecta call. With this enabled currently all SELECTION results are then returned as  JSON string result set containing select id and its value, to parse these refer to the demo project [test controller](https://github.com/vahidhedayati/testbo/blob/master/grails-app/controllers/testbo/TestController.groovy#L57), here is an example:
```groovy
if (params.MyCity11) {
 JSONObject myCity=JSON?.parse(params.MyCity11)
 if (myCity) {
  cId = myCity?.get('selected')
  cName = myCity?.get('selectedText')
 }
}
```