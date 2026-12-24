# Release Notes

```gradle
implementation 'co.pisano:feedback:2.0.3'
```

## 2.0.3

The sample app uses SDK 2.0.3. No API changes.

- Fixed touch problems in bottom sheet surveys while the keyboard is open: taps (for example on the submit button) could be ignored and the sheet could not be dragged.
- Material Components is updated to 1.12.0. `compileSdk` 34 or higher is required.
