# wakelock

The wakelock action keeps the device screen on, or lets it turn off again. While the wakelock is enabled, the screen does not dim or lock because of inactivity. Use it for screens that people read without touching, such as recipes, navigation, presentations or workout instructions.

The wakelock only applies while your app is in the foreground. To check the current state, use [`device.wakelockEnabled`](/device-object#devicewakelockenabled).

### Properties

| Property   | Type    | Description                                                                                                                                                                                    |
| :--------- | :------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| enable     | boolean | `true` keeps the screen on; `false` returns to the device's normal screen timeout. Accepts an expression. Default: `true`.                                                                     |
| onComplete | action  | (Optional) Call an action after the wakelock state has changed. `device.wakelockEnabled` already holds the new state at this point.                                                            |
| onError    | action  | (Optional) Call an action when the wakelock state could not be changed. The error message is available as `event.error`. When `onError` is not set, the failure is raised as an error instead. |

**Example**

```yaml
View:
  header:
    title: Wakelock Control
  body:
    Column:
      styles: { gap: 16, padding: 24 }
      children:
        - Button:
            label: Enable Wakelock
            onTap:
              wakelock:
                enable: true
                onComplete: |
                  //@code
                  status.text = 'Wakelock enabled - screen will stay on';
                onError: |
                  //@code
                  status.text = 'Error: ' + event.error;
        - Button:
            label: Disable Wakelock
            onTap:
              wakelock:
                enable: false
                onComplete: |
                  //@code
                  status.text = 'Wakelock disabled - normal screen timeout';
        - Button:
            label: Check Wakelock Status
            onTap: |
              //@code
              status.text = 'Wakelock is ' + (device.wakelockEnabled ? 'enabled' : 'disabled');
        - Text:
            id: status
            text: Press a button to control wakelock
```

### Use Cases

- **Recipe and cooking apps**: keep the screen on while users follow cooking instructions.
- **Navigation**: prevent the screen from timing out during route guidance.
- **Presentations**: keep the display active during slideshows or demonstrations.
- **Reading apps**: allow continuous reading without the screen dimming.
- **Fitness apps**: keep workout instructions visible during exercise.
