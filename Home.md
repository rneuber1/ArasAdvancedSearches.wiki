# Advanced Search options - relative date searches

This patch makes it possible to use certain parameters in Aras searches which are computed at runtime. For example there is a parameter `@userid` which is replaced by the userid of the currently logged in user each time the search is executed. 

This is extremely handy for saved searches which are shared with other people: If a search like `<created_by_id>@userid</created_by_id>` is shared and shown on the TOC, only one SavedSearch item exists in the database, but every user has a "Created by me" search available.

Advanced search options provided by this patch:

|Keyword|Description|Example|
| ------------- |:-------------:| -----:|
|`@today([offset])`|Current date with a time of 00:00:00| 2020-09-08T00:00:00|
|`@now([offset])`|Current date and time| 2020-09-08T08:34:45|
|`@bow`|Beginning of week: Last Monday, 00:00:00| 2020-08-07T00:00:00|
|`@eow`|End of week: Next Monday, 00:00:00| 2020-08-14T00:00:00|
|`@bom`|Beginning of month: First day of month, 00:00:00|2020-09-01T00:00:00|
|`@eom`|End of month: First day of next month, 00:00:00|2020-100-1T00:00:00|
|`@boy`|Beginning of year: January 1st, 00:00:00|2020-01-01T00:00:00|
|`@eoy`|End of year: January 1st of next year, 00:00:00| 2021-01-01T00:00:00|
|`@userid`|ID of the user item of the currently logged in user| C94E11CC349C49B180BC99D1394500E7|
|`@alias`|ID of the currently logged in user's alias identity|9CACF7D6668146C0AE67F1202C0544CB|
|`@loginname`|login name of the currently logged in user| jdoe|
|`@username`|keyed name of the user item of the currently logged in user|John Doe|

The `offset` parameter allows to perform relative searches: `@today(-7)` returns the date 7 days ago.

Using these parameters, the following searches are possible:

1. **locked by myself** 
```xml
<locked_by_id>@userid</locked_by_id>
```
2. **Items created this month** 
```xml
<created_on condition='ge'>@bom</created_on>
```
3. **My tasks due this week** 
```xml
<and>
  <responsible>@userid</responsible>
  <due_date condition='lt'>@eow</due_date>
</and>
```
4. **Items created during the past 14 days**
```xml
<created_on condition='ge'>@today(-14)</created_on>
```
# Installing the patch
Installation is done by simply modifying a JavaScript file in the codetree. Insert the code from `AdvancedSearchModes.js` into `Innovator/Client/javascript/search_container.js`, method `SearchContainer_runSearch` after this line:

```javascript
var searchAml = currentSearchMode.getAml();
```

Depending on your version of Aras the exact location within this file may differ. 
For Aras 11SP8 it is around line 1960, for Aras 12SP8 it is approx. line 1850.




