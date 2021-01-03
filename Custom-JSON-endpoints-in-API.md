# Custom JSON endpoints in API
This theme provides some custom JSON endpoints in the wp-json API. 

## Radio (RDS)
The endpoints for radio let you query what's on air now and feed your [RDS](https://en.wikipedia.org/wiki/Radio_data_system).

* `{{url}}/wp-json/fm/show` > displays the ID of the radio show that is currently on-air. If there is no show, -1 is displayed. You can use this ID to query further data on a show via `{{url}}/wp-json/wp/v2/fm/{{id}}`
* `{{url}}/wp-json/fm/ps` > displays the station name as provided in the radio settings. This is the PS (program service) identifier for your RDS. 
* `{{url}}/wp-json/fm/rt` > displays the radio text as provided in the radio settings. This is the RT (radio text) identifier for your RDS. By default it shows the name of the current show. Can also be used anywhere where the current show needs to be displayed.

[WIP]