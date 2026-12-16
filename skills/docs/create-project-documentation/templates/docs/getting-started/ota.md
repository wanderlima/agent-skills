# Over-the-air (OTA) updates

When `<MOBILE_PACKAGE>` uses Expo OTA or similar, document what may ship over the air vs what requires a new native binary. Use with skills `expo-ota-impact` and `expo-native-build-notice`.

## Project policy

_Describe channels, EAS Update, or other OTA mechanism. Link official Expo docs._

| Delivery | Examples |
| -------- | -------- |
| OTA-eligible | JS/TS UI, copy, images in bundle |
| Native build required | New native module, SDK upgrade, plugin change |

## Commands

_Document `eas update` or project scripts in [Commands](commands.md)._

## Related

- [Change closeout — native build](change-closeout.md#native-build-notice)
- [Test impact](test-impact.md)