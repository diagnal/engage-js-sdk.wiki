EngageEvent creator for User events

## Method Summary

| Method                      | Description
| --------------------------- | -------------
| `onUserLogin ` | Creates EngageEvent representing user login
| `onUserLogout ` | Creates EngageEvent representing the user logout
| `onUserRegistered ` | Creates EngageEvent representing the user sign-up

## Example

### onUserLogin

```javascript
ENGAGE
    .onUserLogin(USER_ID)
    .track();
```