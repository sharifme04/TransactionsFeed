# TransactionsFeed — RN Performance Playground

A tiny fintech-style **Realtime Transactions Feed** built to demonstrate React
Native internals: FlatList virtualization, the memoization trio
(`React.memo` / `useMemo` / `useCallback`), a Kotlin native module, and an
offline-first payment queue backed by MMKV.

Built with **React Native 0.85.3** (New Architecture, Hermes, bridgeless),
React 19, Kotlin on the Android side.

> The full design notes and interview cheat-sheet live in
> [`../rn-performance-playground.md`](../rn-performance-playground.md).

---

## What the app does

- Renders **5,000 mock transactions** in a virtualized `FlatList` — smooth at 60 FPS.
- **Search** filters by title; **Sort** toggles newest/oldest. Both are memoized
  so they recompute only when inputs change.
- A **realtime feed** pushes a new transaction into the list every second.
- An **offline payment queue** persists pending payments to MMKV and
  auto-flushes when connectivity returns.
- A **Kotlin native module** reports the real device name in the header.

---

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Node.js | **≥ 22.11** | This machine: `nvm use 24` (Node 24.14.1). The default shell Node (v14) is too old. |
| JDK | **17** | `JAVA_HOME=/opt/homebrew/opt/openjdk@17` |
| Android SDK | platform 35/36 | `ANDROID_HOME=~/Library/Android/sdk` |
| Android device | USB debugging on | Or an emulator/AVD. |

Make sure the right Node is active before any command:

```sh
nvm use 24
node -v          # must print v22+ / v24
```

---

## Step 1 — Install dependencies

From the `TransactionsFeed/` folder:

```sh
npm install
```

This installs `zustand`, `react-native-mmkv` (+ `react-native-nitro-modules`),
`@react-native-community/netinfo`, and `react-native-safe-area-context`.

---

## Step 2 — Connect an Android device

1. On the phone: **Settings → About phone → tap "Build number" 7 times** to
   unlock Developer Options.
2. **Settings → System → Developer options → enable "USB debugging"**.
3. Plug the phone in over USB and accept the "Allow USB debugging?" prompt.
4. Confirm it is visible:

```sh
adb devices
# List of devices attached
# ZY32M69383   device
```

---

## Step 3 — Start Metro

In one terminal:

```sh
npm start
# or, explicitly:
npx @react-native-community/cli start
```

Leave it running — it serves the JS bundle and Fast Refresh.

---

## Step 4 — Build and run on Android

In a second terminal:

```sh
npm run android
# or:
npx @react-native-community/cli run-android
```

The first build takes several minutes (Gradle downloads + native compile).
After that it installs the APK and launches the app on the connected device.

> If Metro is already running, add `--no-packager` to skip starting a second one.

---

## How to use the app

| UI element | What it does |
|---|---|
| **Search box** | Type to filter transactions by title (case-insensitive). |
| **Sort button** | Toggles between newest-first and oldest-first. |
| **`N rows` counter** | Live count of currently visible (filtered) transactions. |
| **Header subtitle** | Real device name — comes from the Kotlin native module. |
| **Online/Offline dot** | Green = online, red = offline (driven by NetInfo). |
| **`Queue payment`** | Enqueues a fake payment into the MMKV-backed offline queue. |
| **`Flush`** | Attempts to send every queued payment; failures stay queued. |
| The list | Grows by one new transaction every second (realtime simulation). |

**Try the offline queue:** tap `Queue payment` a few times → the counter rises.
Tap `Flush` → payments are "sent" (see the Metro logs) and the counter drops to
0. Turn on Airplane Mode, queue some payments, turn it off → they auto-flush.

---

## Profiling / demo

1. Open the **Dev Menu**: shake the device or `adb shell input keyevent 82`.
2. **Show Perf Monitor** — watch JS FPS and UI FPS (target 60).
3. In the Metro terminal press **`j`** to open **React Native DevTools**
   (React Profiler + Components tree). Flipper is no longer used.
4. Record a profile while typing in search — only changed rows should re-render,
   and the filter should run once per keystroke, not per render.

---

## Project structure

```
src/
├── components/
│   ├── TransactionItem.tsx   memoized row (React.memo, fixed 64px height)
│   └── TransactionList.tsx   FlatList wrapper — getItemLayout, windowSize, etc.
├── screens/
│   └── FeedScreen.tsx        main screen, wires everything together
├── store/
│   └── useTransactionStore.ts zustand store (slice selectors)
├── hooks/
│   ├── useSearch.ts          memoized filter + sort
│   ├── useOfflineQueue.ts    MMKV payment queue + NetInfo auto-flush
│   └── useRealtimeFeed.ts    pushes a new transaction every second
└── utils/
    ├── mockData.ts           generates 5000 fake transactions
    └── nativeDevice.ts       JS wrapper for the native module

android/app/src/main/java/com/transactionsfeed/
├── DeviceModule.kt           native module: getDeviceName / getNativeTimestamp
├── DevicePackage.kt          ReactPackage that registers it
└── MainApplication.kt        adds DevicePackage to the package list
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `React Native needs Node.js >= 18` | `nvm use 24` before running any command. |
| `adb` shows no device | Re-plug USB, re-accept the debugging prompt, `adb kill-server && adb start-server`. |
| Metro port 8081 in use | `npx @react-native-community/cli start --reset-cache` after killing the old one. |
| Red screen "Unable to load script" | Make sure Metro is running, then reload the app (press `R` twice in the Dev Menu). |
| Gradle / native build fails | Confirm `JAVA_HOME` points to JDK 17, then `cd android && ./gradlew clean`. |
| Stale JS after edits | Press `R` twice in the Dev Menu, or restart Metro with `--reset-cache`. |
# TransactionsFeed
