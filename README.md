# Two phones on the Pebble Time 2

Unofficial PebbleOS firmware that keeps an **Android phone fully connected** while an **iPhone sends its
notifications** to the same watch.

> **Minimally tested. Try it at your own risk.** This is not made, checked or supported by Core Devices. On a real
> watch, only notifications from both phones have been confirmed, on **one** Pebble Time 2. Everything else,
> such as pausing the iPhone and reconnecting, has only been tested in an emulator. Bad firmware can crash a watch
> or lose its settings. Keep the stock firmware file at hand.

## What works

| | Main phone (Android) | Second phone (iPhone) |
|---|---|---|
| Notifications | Yes | Yes |
| Pebble app, watchfaces, health, calendar | Yes | No |
| Calls and music controls | As usual | No |

- Only for the **Pebble Time 2** (hardware `obelix_pvt`). Based on PebbleOS v4.48.3.
- **The second phone must be an iPhone.** See [What about two Android phones?](#what-about-two-android-phones)
- **Two iPhones are not useful.** Only the second one's notifications would show.
- The Pebble app on the iPhone will keep switching between "negotiating" and "connecting". That is expected,
  because the watch refuses it a full connection. Notifications do not need the app. If it bothers you, try
  choosing Disconnect in it.
- Battery cost is not measured yet. Expect more use, mostly while one phone is out of range.
- An official update replaces this firmware.

## Install

1. Download the [stock v4.48.3 firmware][stock] and keep it on the Android phone. It is your way back, and
   installs the same way.
2. Download the `.pbz` from the [Releases page](https://github.com/astronomer-bh/pebble-two-phones/releases). Charge the watch above 50%.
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

## What about two Android phones?

Not supported today. The watch reads iPhone notifications through a [service built into iOS][ancs], and Android
has no equivalent. There, the Pebble app sends notifications over its own full connection, and the watch has room
for [one of those][sess].

In theory, an Android app could offer that same service, so the watch would treat the second Android like an
iPhone. It could start as a small companion app, and maybe one day become a "second phone mode" in the official
app. Nobody has built or tested this.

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

## References

What this is based on. Code links point to the exact versions that were read.

**Hardware: can the radio hold two phones?**
- [SiFli's multi-connection example][multi]: the maker of the Time 2's chip (SF32LB52) shows a board that keeps
  advertising after a phone connects, so that others can connect too.
- [Its source][multisrc] allows up to 8 connections, and its [radio settings][multicfg] make room for 10 Bluetooth
  LE activities, with Bluetooth Classic set to zero. This firmware does not copy those settings: two phones
  connected on a real Time 2 with the ones PebbleOS already uses.
- [Time 2 build settings][obelix]: the chip also does Bluetooth Classic, which PebbleOS development code uses for
  hands-free calls. Classic was the fallback plan here, and was not needed.

**PebbleOS: why it is one phone by default**
- [One connection][maxconn] is the default limit of its Bluetooth stack.
- [Pairing a new phone removes the others][bond].
- [A new Pebble app connection closes the previous one][sess]. The [original Pebble firmware][orig] also has a
  single slot for it.

**Phones**
- [Apple Notification Center Service (ANCS)][ancs]: Apple's specification of the service the iPhone's
  notifications come from.
- [Official Pebble app][ppog]: it waits 10 seconds for the watch to answer, then starts over. That is
  why it keeps switching between "negotiating" and "connecting" on the second phone.

## Licence

The change is under the [Apache License 2.0](LICENSE), like PebbleOS. The firmware file also contains
third-party software under the licences in [`licenses/`](licenses); the source of all of it that is open is in the
[PebbleOS repository][os]. Pebble and PebbleOS belong to their owners; this project is not affiliated with them.

[stock]: https://github.com/coredevices/PebbleOS/releases/download/v4.48.3/normal_obelix_pvt_v4.48.3.pbz
[os]: https://github.com/coredevices/PebbleOS
[ancs]: https://developer.apple.com/library/archive/documentation/CoreBluetooth/Reference/AppleNotificationCenterServiceSpecification/Introduction/Introduction.html
[multi]: https://github.com/OpenSiFli/SiFli-SDK/blob/a429d4f1e9fb6eac63ce7c2ca3215bd0d07027a7/example/ble/multi_connection/README_EN.md
[multisrc]: https://github.com/OpenSiFli/SiFli-SDK/blob/a429d4f1e9fb6eac63ce7c2ca3215bd0d07027a7/example/ble/multi_connection/src/main.c#L66
[multicfg]: https://github.com/OpenSiFli/SiFli-SDK/blob/a429d4f1e9fb6eac63ce7c2ca3215bd0d07027a7/example/ble/multi_connection/src/main.c#L1604
[obelix]: https://github.com/coredevices/PebbleOS/blob/3f314b77edf02cae0e137239755768fbc44ad6f1/pebble/apps/normal/boards/obelix.conf#L45
[maxconn]: https://github.com/coredevices/PebbleOS/blob/3f314b77edf02cae0e137239755768fbc44ad6f1/third_party/nimble/Kconfig.ble#L23
[bond]: https://github.com/coredevices/PebbleOS/blob/3f314b77edf02cae0e137239755768fbc44ad6f1/pebble/apps/common/services/bluetooth/bonding.c#L45
[sess]: https://github.com/coredevices/PebbleOS/blob/3f314b77edf02cae0e137239755768fbc44ad6f1/subsys/pp/session.c#L67
[orig]: https://github.com/google/pebble/blob/main/src/fw/services/common/comm_session/session.c#L186
[ppog]: https://github.com/coredevices/mobileapp/blob/e806799acd4e7ccc86c890c1245eab5eba7e9dea/libpebble3/src/commonMain/kotlin/io/rebble/libpebblecommon/connection/bt/ble/ppog/PPoG.kt#L207
