# with-react-native-tcp-socket

> **Deprecated.** Since version 6.3.0, [react-native-tcp-socket](https://github.com/Rapsssito/react-native-tcp-socket) works with Expo without this plugin. Upgrade the library and remove the plugin. There will be no further releases.

## What it did

react-native-tcp-socket 6.2.0 and earlier bundled the `jdk15on` builds of BouncyCastle, while `expo-updates` bundled the `jdk15to18` builds. Both contain the same classes, so Android builds failed with duplicate class errors. This plugin left out the copy that came with react-native-tcp-socket.

Version 6.3.0 moved to the `jdk15to18` builds as well, so the conflict is gone.

## How to remove it

1. Upgrade the library and uninstall the plugin:

   ```bash
   npm install react-native-tcp-socket@latest
   npm uninstall with-react-native-tcp-socket
   ```

2. Remove `"with-react-native-tcp-socket"` from `plugins` in your app config.

3. Regenerate the Android project and make a new build:

   ```bash
   npx expo prebuild --platform android --clean
   ```

   `--clean` deletes the `android` folder and creates it again. If you have edited that folder by hand, delete this block from `android/app/build.gradle` instead:

   ```gradle
   implementation(project(':react-native-tcp-socket')) {
       exclude group: 'org.bouncycastle'
   }
   ```

Do not keep the plugin with newer versions. It still leaves out the library's BouncyCastle dependency, so TLS certificates can fail at runtime if no other package provides it.

## If you cannot upgrade yet

With react-native-tcp-socket 6.2.0 or earlier, the plugin still works as before. It needs a [development build](https://docs.expo.dev/develop/development-builds/introduction/) and does not work with Expo Go.

```bash
npx expo install with-react-native-tcp-socket
```

```json
{
  "expo": {
    "plugins": ["with-react-native-tcp-socket"]
  }
}
```
