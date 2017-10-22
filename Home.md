# Development

## Fetching events from api.meetup.com

* Grab your API key from https://secure.meetup.com/meetup_api/key/
* Assign it to the env var `export MEETUP_KEY=myKey`
* `npm i meetup-fetcher`
* Create this file:
```js
const fetcher = require('meetup-fetcher')({
    "dataDir" : __dirname + '/data/', // Will create a folder if it doesn't exists
    "meetupKey" : process.env.MEETUP_KEY,
    "apiTimeRate" : 15000 // Meetup API will accept around 200 requests/hour
});

// Add urlname communities you want to fetch
const communities = ['https://www.meetup.com/en-AU/Sydney-Progressive-Web-Apps-SydPWA/']; // Case Sensitive

fetcher.get(communities, function(err,result){
    if(err) {
        console.error(err);
        process.exit(1);
    } else {
        console.log("%j" , result);
        process.exit(0);
    }
});
```
* Run it with node.js >= v4 and find the following data inside the `./data/` folder:
```json
{
    "YOUR_COMMUNITY" : {
        "info" : {
            "id" : 124, // your community id
            "topics" : [{
                "Web Design": 659
            }],
            "group_photo" : {... snip ...},
            "created" : "date",
            "team" : [{
                "name" : 'yours',
                "role" : 'Organizer',
                "member_id" : 424
            }]
        },
        "events" : {
            "count" : 23,
            "list : {... snip ...}
        },
        "members" : {
            "count" : 139,
            "list" : {... snip ...}
        }
    }
}
```