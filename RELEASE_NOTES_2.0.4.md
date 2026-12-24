# Release Notes

```gradle
implementation 'co.pisano:feedback:2.0.4'
```

## 2.0.4

The sample app uses SDK 2.0.4. No API changes.

- `init()` no longer sends a request while the app is in the background. The request is sent, and the completion is called, when the app comes to the foreground.
- `healthCheck()` no longer counts towards `display_rate`.
- Fixed: calling `clear()` before `init()` disabled `display_rate` and `display_once` until the app was restarted.
