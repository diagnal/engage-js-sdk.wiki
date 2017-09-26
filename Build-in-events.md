# AdvertisementEventCreator

## Constructor

Constructs the event creator using specified content id and advertisement id
```javascript
ENGAGE
    .AdvertisementEventCreator(CONTENT_ID, ADVERTISEMENT_ID)
```

## Method

### onAdPlaybackStarted

Creates `EngageEvent` representing playback complete event of the advertisement

```javascript
ENGAGE
    .onAdPlaybackStarted(CONTENT_ID, ADVERTISEMENT_ID)
    .putAdType(TYPE_OF_THE_ADVERTISEMENT_BEING_SHOWN)
    .putAdProgress(PROGRESS_OF_THE_ADVERTISEMENT_BEING_SHOWN)
    .putAdDuration(TOTAL_DURATION_OF_THE_ADVERTISEMENT_BEING_SHOWN)
    .track();
```