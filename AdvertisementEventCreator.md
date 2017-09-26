EngageEvent creator for Advertisement playback events

## Method Summary

| Method                      | Description
| --------------------------- | -------------
| `onAdPlaybackCompleted` | Creates EngageEvent representing playback complete event of the advertisement
| `onAdPlaybackSkipped`       | Creates EngageEvent representing playback skip event of the advertisement
| `onAdPlaybackStarted`      | Creates EngageEvent representing playback start event of the advertisement
| `putAdDuration`        | Set the total duration of the advertisement being shown
| `putAdProgress`      | Set the progress of the advertisement being shown
| `putAdType`        | Set the type of the advertisement being shown

## Example

### onAdPlaybackStarted

```javascript
ENGAGE
    .onAdPlaybackStarted(CONTENT_ID, ADVERTISEMENT_ID)
    .putAdType(OPTIONAL_TYPE_OF_THE_ADVERTISEMENT_BEING_SHOWN)
    .putAdProgress(OPTIONAL_PROGRESS_OF_THE_ADVERTISEMENT_BEING_SHOWN)
    .putAdDuration(OPTIONAL_TOTAL_DURATION_OF_THE_ADVERTISEMENT_BEING_SHOWN)
    .track();
```