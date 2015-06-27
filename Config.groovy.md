```groovy

/* Add this option to return all results as JSON, otherwise add formatting to 
* <bo:selecta tag lib
*/
boselecta.formatting="JSON"

/* Unlimited depth to your lookups.
* Define a value default depth set as 10.
* This is the depth of relations so Continents hasMany relations with 40 
* other objects.
*/
boselecta.depth="40"



/*
* Websocket hostname by default is localhost:8080
* <bo:connect hostname='something'.... /> 
*/
boselecta.hostname = 'localhost:8080'



	/*
		* NON REQUIRED taglib/Config values below
 		* for taglib remove boselecta.
 		* Please do not bother setting these unless you are changing something 
 	*/

 
/*
*  front end user default is _front-end
*/ 
boselecta.front-enduser = '_front-end'

/* addAppName by default is yes set to no if you do not want url like:
* {host}/yourappName/ to WebSocket connection line
*/
boselecta.add.appName = 'yes'


// Websocket timeout by default is 0
boselecta.timeout = 0 

/*
* Websocket _socketConnect by default is {/plugin/views}/boselecta/_socketConnect.gsp
*<bo:connect socketConnectTemplate='something'.... /> 
*/
boselecta.socketConnect = '/path/to/process/template'
 
 /*
 * Websocket socketProcessTemplate by default is {/plugin/views}/boselecta/_socketProcess.gsp
 *<bo:selecta socketProcessTemplate='something'.... /> 
 */
boselecta.socketProcess = '/path/to/process/template'


boselecta.genAutoComplete = '/path/to/process/template'

boselecta.actionNonAppendThis = '/path/to/process/template'

```
