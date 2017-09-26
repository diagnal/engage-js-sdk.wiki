## ENGAGE Built-in events
Engage SDK built-in Events gives you the ability to track events in your app that are most commonly used. For example, the content view event can be logged as follows:

```javascript
ENGAGE
    .onContentView("series-7")
    .putTitle("Game of thrones")
    .putType("series")
    .track();
```
**List of available build-in events:**

| Method                      | Description
| --------------------------- | -------------
| [`AdvertisementEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/AdvertisementEventCreator) | Event creator for Advertisement playback events
| [`ContentEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/ContentEventCreator)       | Event creator for Media Content events
| [`DownloadEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/DownloadEventCreator)     | Event creator for Content Download events
| [`PlayerEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/PlayerEventCreator)        | Event creator for Media Playback events
| [`PurchaseEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/PurchaseEventCreator)      | Event creator for Purchase events
| [`SearchEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/SearchEventCreator)        | Event creator for Search events
| [`UserEventCreator`](https://github.com/diagnal/engage-js-sdk/wiki/UserEventCreator)          | Event creator for User events
