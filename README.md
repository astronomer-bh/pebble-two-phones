# Two phones on the Pebble Time 2

Unofficial PebbleOS firmware that keeps an **Android phone fully connected** while an **iPhone sends its
notifications** to the same watch.

> **Try it at your own risk.** This is not made, checked or supported by Core Devices. It has been tested on
> **one** Pebble Time 2. Bad firmware can crash a watch or lose its settings. Keep the stock firmware file at hand.

## What works

| | Main phone (Android) | Second phone (iPhone) |
|---|---|---|
| Notifications | Yes | Yes |
| Pebble app, watchfaces, health, calendar | Yes | No |
| Calls and music controls | As usual | No |

- Only for the **Pebble Time 2** (hardware `obelix_pvt`). Based on PebbleOS v4.48.3.
- **The iPhone must be the second phone.** iPhones have a notification service built into iOS that the watch
  reads directly. Android has none: there the Pebble app sends notifications over its own full connection, and
  the watch has room for one of those. So two Android phones do not work.
- **Two iPhones are not useful.** Only the second one's notifications would show.
- The Pebble app on the iPhone will keep switching between "negotiating" and "connecting". That is expected,
  because the watch refuses it a full connection. Notifications do not need the app. If it bothers you, try
  choosing Disconnect in it.
- Battery cost is not measured yet. Expect more use, mostly while one phone is out of range.
- An official update replaces this firmware.

## Install

1. Download the [stock v4.48.3 firmware][stock] and keep it on the Android phone. It is your way back, and
   installs the same way.
2. Download the `.pbz` from this repository's Releases page. Charge the watch above 50%.
3. Pair the Android phone with the watch as usual, if it is not already.
4. In the Pebble app's settings on the Android phone, turn on **Show debug options**.
5. Open the watch's page, then **Firmware Update Debug > Sideload FW**, and pick the file.

## Add the iPhone

1. On the watch, open **Settings > System > Debugging** and turn on **Second Phone**.
2. On the iPhone, if the watch is listed in Settings > Bluetooth, choose **Forget This Device**.
3. On the watch, open **Settings > Bluetooth** and stay there. It only accepts a second phone on this screen.
4. On the iPhone, connect to the watch from the Pebble app. Confirm the code on both.
5. Allow **Share System Notifications** if the iPhone asks.

## Good to know

- **Pause the iPhone:** in the watch's **Settings > Bluetooth**, select it and choose **Turn Off**.
- **Stop using two phones:** turn off **Second Phone** in Debugging. This unpairs the iPhone.
- **Swap roles:** forget both phones, then pair the main one first.
- **Re-pair one phone:** forget and pair it again. The watch remembers which one is the second.

## Build it yourself

The change is in [`patches/`](patches):

- `two-phones-v4.48.3.patch` is what the released file is built from.
- `two-phones-main-3f314b7.patch` is the same for PebbleOS development code of 24 December 2026. There it is
  only compiled in with `CONFIG_EXPERIMENTAL_FEATURES=y`.

Set up [PebbleOS][os] as its documentation describes, then:

```
git checkout v4.48.3 && git submodule update --init --recursive
git apply two-phones-v4.48.3.patch
pbl -b build-s0 configure --board obelix@pvt -DCONFIG_FIRMWARE_SLOT=0 -DCONFIG_RELEASE=y -DCONFIG_SERVICE_BLUETOOTH_SECOND_PHONE=y
pbl -b build-s0 build && pbl -b build-s0 bundle
```

Do the same with `build-s1` and slot 1, then join the two bundles with `tools/merge_pbz.py`.

The patches include tests that run simulated phones against an emulated watch
(`tests/integration/bluetooth/test_two_phones.py`).

## How it was made

The code was written by Claude, an AI model, and tested by the repository's owner on their own watch. Please
report what you find in the Issues, especially battery life and how well the phones reconnect.

## Licence

The change is under the [Apache License 2.0](LICENSE), like PebbleOS. The firmware file also contains
third-party software under the licences in [`licenses/`](licenses); the source of all of it that is open is in the
[PebbleOS repository][os]. Pebble and PebbleOS belong to their owners; this project is not affiliated with them.

[stock]: https://github.com/coredevices/PebbleOS/releases/download/v4.48.3/normal_obelix_pvt_v4.48.3.pbz
[os]: https://github.com/coredevices/PebbleOS
