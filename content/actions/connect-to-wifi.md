# connectToWifi

**Works on native iOS and Android apps only. On the web, `onError` (if specified) is called with the error `WiFi is not supported on the web`.**

The connectToWifi action joins a Wi-Fi network from your app, or disconnects from a network your app joined. A typical use is IoT device setup: the app joins the hotspot that a device broadcasts (often with a known SSID prefix), configures the device, then joins the home network again.

To read details of the current Wi-Fi network (name, IP address, BSSID) instead, use [getNetworkInfo](/actions/get-network-info).

The action requires the `ensemble_wifi` module. See [How to enable the connectToWifi action](#how-to-enable-the-connecttowifi-action-for-your-app). When the module is not enabled, `onError` is called with the error `Config Error: WiFi module is not enabled. Please review the Ensemble documentation.`

Before it connects, the action checks that location services are on and asks for location permission if it has not been granted. Both platforms need location access to join a network.

## Properties for connectToWifi

`ssid`, `ssidPrefix` and `password` accept expressions, for example `${devicePassword}`.

| Property           | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| :----------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| operation          | string  | The operation to perform. `connect` joins a network. `disconnect` disconnects from the network that your app joined with this action; all other properties except the callbacks are ignored. Allowed values: `connect`, `disconnect`. Default: `connect`. An unknown value is treated as `connect`.                                                                                                                                                                                         |
| ssid               | string  | The exact name of the network to join. For `connect`, set either `ssid` or `ssidPrefix`. If neither is set, `onError` is called with the error `ssid or ssidPrefix is required for connect operation`.                                                                                                                                                                                                                                                                                      |
| ssidPrefix         | string  | Joins the nearest network whose name starts with this text, for example `Device-` to match `Device-ABC123`. Useful for IoT devices that add a unique suffix to their network name. When both `ssid` and `ssidPrefix` are set, `ssidPrefix` is used.                                                                                                                                                                                                                                         |
| password           | string  | The network password. When set, the action joins a secured network. When omitted or empty, the action joins an open network.                                                                                                                                                                                                                                                                                                                                                                |
| isWep              | boolean | Set to `true` if the network uses WEP security. Only used when `password` is set. WEP is not supported on Android 10 and later. Default: `false`.                                                                                                                                                                                                                                                                                                                                           |
| isWpa3             | boolean | Set to `true` if the network uses WPA3 security. Only used when `password` is set. Default: `false`.                                                                                                                                                                                                                                                                                                                                                                                        |
| isHidden           | boolean | Set to `true` if the network does not broadcast its name. Only used when you set `ssid` and `password`; it has no effect with `ssidPrefix` or with open networks. Default: `false`.                                                                                                                                                                                                                                                                                                         |
| saveNetwork        | boolean | Set to `true` to keep the network saved on the device after the app joins it. Default: `false`.                                                                                                                                                                                                                                                                                                                                                                                             |
| onSuccess          | action  | (Optional) Call an action when the operation succeeds. `event.data.connected` is `true`.                                                                                                                                                                                                                                                                                                                                                                                                    |
| onError            | action  | (Optional) Call an action when the operation fails, for example a wrong SSID or password, the user cancelled the system join prompt, the module is not enabled, or the app runs on the web. The error message is available as `event.error`. `event.data.status` is `error`, and `event.data.connected` is `false` or `null` when the network could not be joined or verified. Also called for permission and location errors when `onPermissionDenied` or `onLocationDisabled` is not set. |
| onPermissionDenied | action  | (Optional) Call an action when the user denies location permission. `event.error` is `Location permission is required to connect to WiFi on this device.` and `event.data.status` is `permissionDenied`. If omitted, `onError` is called instead.                                                                                                                                                                                                                                           |
| onLocationDisabled | action  | (Optional) Call an action when location services are turned off on the device. `event.error` is `Location services are disabled. Enable location to connect to WiFi.` and `event.data.status` is `locationDisabled`. If omitted, `onError` is called instead.                                                                                                                                                                                                                               |

## Platform limits

| Platform | Notes                                                                                                                                                                                                                                                                                                                                                                                    |
| :------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android  | Android 10 (API 29) and later recommended. Needs location permission at runtime and location services turned on. On Android 10 and later the system shows a dialog and the user must tap **Connect**. WEP networks are not supported on Android 10 and later.                                                                                                                            |
| iOS      | iOS 11 and later (iOS 13 and later to join by `ssidPrefix`). **Physical device only**: the iOS Simulator cannot join Wi-Fi networks. Needs location permission. The system shows a "Join Network" prompt and the user must tap **Join**; cancelling calls `onError`. Your App ID needs the Hotspot Configuration and Access WiFi Information capabilities in the Apple Developer portal. |
| Web      | Not supported. `onError` is called.                                                                                                                                                                                                                                                                                                                                                      |

## How to enable the `connectToWifi` action for your app

**When using the build system in the [Ensemble Studio](https://studio.ensembleui.com) the following configurations are automatically added for you.**

If you build the starter app yourself, run the following from the `starter` directory:

```bash
npm run hasWiFi platform="ios,android"
```

The command:

1. Uncomments the `ensemble_wifi` dependency in `starter/pubspec.yaml`.
2. Sets `useWifi = true` and registers the Wi-Fi module in `starter/lib/generated/ensemble_modules.dart`.
3. Adds the Android permissions to `AndroidManifest.xml`: `ACCESS_FINE_LOCATION` and `CHANGE_NETWORK_STATE`, plus `ACCESS_WIFI_STATE` and `CHANGE_WIFI_STATE` for Android 9 (API 28) and lower.
4. Adds `NSLocationWhenInUseUsageDescription` to `Info.plist` and the Wi-Fi entitlements to `Runner.entitlements`.

Then run `melos bootstrap` from the repository root and do a full rebuild of the app (`flutter clean`, then `pod install` in `ios`, then `flutter run`).

`CHANGE_NETWORK_STATE` must be declared without `maxSdkVersion="28"`. Otherwise Android 10 and later throw a `SecurityException` when the app connects.

## Examples

**Join an open network by name**

```yaml
Button:
  label: Connect
  onTap:
    connectToWifi:
      ssid: MyIoT-Device
      onSuccess:
        showToast:
          message: Connected
      onPermissionDenied:
        showToast:
          message: Please grant location permission to connect to Wi-Fi
      onLocationDisabled:
        showToast:
          message: Please turn on location services
      onError:
        showToast:
          message: ${event.error}
```

**Join a secured network and save it**

```yaml
Button:
  label: Join home network
  onTap:
    connectToWifi:
      ssid: HomeNetwork
      password: ${wifiPassword.value}
      saveNetwork: true
      onSuccess:
        navigateScreen:
          name: Home
      onError:
        showToast:
          message: ${event.error}
```

**Join an IoT device hotspot by SSID prefix**

```yaml
Button:
  label: Connect to device
  onTap:
    connectToWifi:
      ssidPrefix: DeviceName-
      password: ${devicePassword}
      onSuccess:
        showToast:
          message: Connected to device
```

**Disconnect**

```yaml
Button:
  label: Disconnect
  onTap:
    connectToWifi:
      operation: disconnect
      onSuccess:
        showToast:
          message: Disconnected
```

**From JavaScript**

```yaml
onTap:
  executeCode:
    body: |
      ensemble.connectToWifi({
        ssid: 'MyNetwork',
        password: wifiPassword.value,
        onSuccess: { showToast: { message: 'Connected' } },
        onError: { showToast: { message: 'Could not connect' } }
      });
```
