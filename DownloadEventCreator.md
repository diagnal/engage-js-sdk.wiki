EngageEvent creator for Content Download events

## Method Summary

| Method                      | Description
| --------------------------- | -------------
| `onDownloadCompleted` | Creates EngageEvent representing content download completed
| `onDownloadError`       | Creates EngageEvent representing content download error occurred
| `onDownloadPaused`      | Creates EngageEvent representing content download paused
| `onDownloadResumed`        | Creates EngageEvent representing content download resumed
| `onDownloadStarted`      | Creates EngageEvent representing content download started
| `onDownloadStopped`        | Creates EngageEvent representing content download stopped
| `putContentSource`        | Set the source of the content
| `putContentTitle`        | Set the title of the content
| `putContentType`        | Set the type of the content

## Example

### onDownloadStarted

```javascript
ENGAGE
    .onDownloadStarted(CONTENT_ID)
    .putContentTitle(OPTIONAL_TITLE_OF_THE_CONTENT)
    .putContentType(OPTIONAL_TYPE_OF_THE_CONTENT)
    .track();
```