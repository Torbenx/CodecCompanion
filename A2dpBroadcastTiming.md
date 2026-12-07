# A2DP connect broadcast: delayed or blocked? (AOSP 9 to 17)

This is a review of the AOSP sources. It asks how a queued
`BluetoothA2dp.ACTION_CONNECTION_STATE_CHANGED` for `A2dpConnectReceiver`
interacts with an app process that was started for another reason, such as the
user opening the app. It looks at one sequence:

1. A2DP connects while the app isn't running, and the broadcast to the
   manifest receiver is queued.
2. The user opens the app, and the app sees a connected A2DP device it never got
   a broadcast for.
3. The running app gets the broadcast for that device.

The main question is how long the gap between 2 and 3 can be, so that a missing
broadcast can be classed as *delayed* or *blocked*. The goal is to spot
non-standard OEM background restrictions.

Sources were read from the `android.googlesource.com` release branches
`pie-release`, `android10-release`, `android11-release`, `android12-release`,
`android12L-release`, `android13-release`, `android14-release`,
`android15-release`, `android16-release`, `android16-qpr2-release` and
`android17-release`, on 2026-12-07. The files are `frameworks/base`
`services/core/java/com/android/server/am/` (`BroadcastQueue*`,
`BroadcastProcessQueue`, `BroadcastDispatcher`, `BroadcastConstants`,
`BroadcastRecord`, `BroadcastSkipPolicy`, `BroadcastController`,
`ActivityManagerService`, `ProcessList`, `UserController`) and the Bluetooth
`A2dpStateMachine`/`Utils`. Bluetooth is in `packages/apps/Bluetooth` up to 12L
and in the `packages/modules/Bluetooth` mainline module from 13 on. Links point
to the line on the branch named in the link.

## Summary

- **The gap 2 → 3 depends on the queue implementation, not on the app.**
  - **Android 9 to 13**, and 14 on a device that turns the modern queue off,
    use the legacy queue. Opening the app doesn't speed the broadcast up. Every
    manifest receiver of every background broadcast on the phone is delivered
    one at a time, in a single global queue, and the A2DP broadcast keeps its
    place in it. The gap is the time the queue needs to drain what's ahead.
    Each receiver ahead may take up to 60 s, its own cold start included. So
    there's no fixed upper bound: it's usually well under a second, and it can
    be minutes when A2DP connects soon after boot. On 9 to 12, `BOOT_COMPLETED`
    to every app sits in the same queue.
  - **Android 14 to 17** use the modern queue, which has a queue per process.
    Once the user has opened the app, its process is warm and its UID is
    `TOP`. Its queue moves to the front (runnable time −120 s) and needs no
    cold-start slot. The broadcast goes out as soon as one of the 4 parallel
    dispatch slots is free (2 on low-RAM devices), which is normally within
    milliseconds. Only other apps' slow receivers holding every slot at once
    can stretch that to tens of seconds.
- **Events 2 and 3 can happen in either order.** When the broadcast's own cold
  start and the user's launch share the process, the receiver runs on the main
  thread right after the activity's launch transaction. `getProfileProxy` is
  asynchronous, so `onReceive` often runs *before* the app sees the device.
- **AOSP background restrictions never block this broadcast for this app.**
  "Restricted" battery use, standby buckets, Doze and the cached-app freezer
  don't apply to it, on any version (see *Common to all versions*). Bluetooth
  sends it with `FLAG_RECEIVER_INCLUDE_BACKGROUND`, and the app targets SDK 36.
  Stock AOSP drops it for a short list of reasons:
  - the package is stopped when the broadcast is sent: never launched,
    force-stopped, or hibernated;
  - it's sent before `mProcessesReady` early in boot;
  - a missing permission;
  - the app is a "bad process" after repeated background crashes;
  - a force-stop while it's still queued.
- **Use a barrier instead of a fixed timeout.** After seeing a device without
  its broadcast, the app sends itself a plain, non-foreground broadcast to a
  manifest receiver in the same process. On every version from 9 to 17 that
  broadcast can't overtake an A2DP broadcast already queued for the app. When
  the barrier arrives first, the A2DP broadcast was never queued for the app
  (blocked). If the A2DP broadcast still arrives after the barrier, something
  outside AOSP held it back (an OEM delay). Details are in the section
  *Telling blocked from delayed*.

## What Bluetooth sends

| Android | `broadcastConnectionState` | Flags | Permission | Options |
|---|---|---|---|---|
| 9 | [A2dpStateMachine.java#663](https://android.googlesource.com/platform/packages/apps/Bluetooth/+/refs/heads/pie-release/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#663) | `REGISTERED_ONLY_BEFORE_BOOT \| INCLUDE_BACKGROUND` | `BLUETOOTH` | none |
| 10 | [#674](https://android.googlesource.com/platform/packages/apps/Bluetooth/+/refs/heads/android10-release/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#674) | same | `BLUETOOTH` | none |
| 11 | [#675](https://android.googlesource.com/platform/packages/apps/Bluetooth/+/refs/heads/android11-release/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#675) | same | `BLUETOOTH` | none |
| 12, 12L | [#678](https://android.googlesource.com/platform/packages/apps/Bluetooth/+/refs/heads/android12-release/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#678) | same | `BLUETOOTH_CONNECT` | temporary allowlist ([Utils.java#955](https://android.googlesource.com/platform/packages/apps/Bluetooth/+/refs/heads/android12-release/src/com/android/bluetooth/Utils.java#955)) |
| 13 | [#682](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/refs/heads/android13-release/android/app/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#682) | same | `BLUETOOTH_CONNECT` | same |
| 14 | [#728](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/refs/heads/android14-release/android/app/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#728) | same | `BLUETOOTH_CONNECT` | same |
| 15 | [#783](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/refs/heads/android15-release/android/app/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#783) | same | `BLUETOOTH_CONNECT` | same |
| 16 | [#734](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/refs/heads/android16-release/android/app/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#734) | same | `BLUETOOTH_CONNECT` | same |
| 17 | [#689](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/refs/heads/android17-release/android/app/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#689) | same | `BLUETOOTH_CONNECT` | same (`Util.getTempBroadcastBundle()`) |

What follows for delivery:

- **No `FLAG_RECEIVER_FOREGROUND`.** On the legacy queue the broadcast goes to
  the *background* queue
  ([`broadcastQueueForIntent`, AMS 9 #731](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#731)),
  with its 60 s receiver timeout. On the modern queue it isn't "urgent"
  ([`calculateUrgent`, BroadcastRecord 14 #985](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastRecord.java#985)),
  so it can't use the extra urgent dispatch slot and doesn't jump ahead inside
  a process queue.
- **`FLAG_RECEIVER_INCLUDE_BACKGROUND`.** It's exempt from the implicit
  broadcast limits of API 26, so `APP_START_MODE_DELAYED_RIGID` doesn't skip
  it (see below).
- **`FLAG_RECEIVER_REGISTERED_ONLY_BEFORE_BOOT`.** While `mProcessesReady` is
  false, the broadcast reaches registered receivers only
  ([`verifyBroadcastLocked`, AMS 9 #21895](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#21895);
  [BroadcastController 17 #1961](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastController.java#1961)).
  An A2DP connection made that early never reaches a manifest receiver.
- **Temporary allowlist (12 and later).** It's 20 s by default, of type
  `FOREGROUND_SERVICE_ALLOWED`. It only lets the receiver start a foreground
  service. It doesn't change when the broadcast is delivered.
- **Sent by a core UID (Bluetooth, 1002).** On 14 and later this makes the
  record "defer until active"
  ([`calculateDeferUntilActive`, BroadcastRecord 14 #1008](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastRecord.java#1008),
  `CORE_DEFER_UNTIL_ACTIVE` defaults to true). That only affects
  **registered** receivers in a cached or frozen process, such as the one
  `CodecCompanionService` registers: their delivery waits until the process is
  active again. A manifest receiver is never deferred this way (see the modern
  queue section).
- **The A2DP state changes slightly before the broadcast is sent.** In
  `Connected.enter()` the state becomes `CONNECTED` first. Since 14 Bluetooth
  then runs `updateOptionalCodecsSupport` and `updateLowLatencyAudioSupport`,
  and only then sends the broadcast
  ([14 #494–508](https://android.googlesource.com/platform/packages/modules/Bluetooth/+/refs/heads/android14-release/android/app/src/com/android/bluetooth/a2dp/A2dpStateMachine.java#494)).
  `getConnectedDevices()` can report the device a few milliseconds before the
  broadcast is queued. `sendBroadcast` is a synchronous binder call, so the
  broadcast is queued once it returns.

## Common to all versions: who gets the broadcast at all

**Receivers are chosen when the broadcast is sent.** `broadcastIntentLocked`
adds `FLAG_EXCLUDE_STOPPED_PACKAGES` to every broadcast
([AMS 9 #21228](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#21228),
[AMS 14 #14437](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/ActivityManagerService.java#14437),
[BroadcastController 17 #994](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastController.java#994)),
and then asks the package manager for receivers *once*. If the package is
stopped at that moment, the record never contains `A2dpConnectReceiver`.
Opening the app afterwards takes it out of the stopped state, but doesn't add it
to a broadcast that has already been sent. Ways the package ends up stopped:

- it was never launched (on the S24 an adb install isn't stopped, see
  TestConcept.md §12);
- a force stop: Settings, `am force-stop`, or any OEM tool that calls
  `forceStopPackage`, for example "swipe to kill" task managers;
- app hibernation (31 and later), which force-stops the package (TestConcept.md
  §12, J13 and J14).

A force stop while the broadcast is still queued also removes it.
`forceStopPackageLocked` calls `cleanupDisabledPackageReceiversLocked` on the
queues
([AMS 9 #7315](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#7315),
[BroadcastQueueImpl 17 #1765](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastQueueImpl.java#1765)).

**Checks when it's delivered.** These run per receiver: on the legacy queue just
before dispatch
([BroadcastQueue 9 #1060–1310](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/BroadcastQueue.java#1060));
on the modern queue at enqueue *and* again at dispatch
([BroadcastQueueModernImpl 14 #714, #978](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastQueueModernImpl.java#714),
[`BroadcastSkipPolicy`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastSkipPolicy.java#227)).
The ones that can matter for this app:

- Missing `BLUETOOTH` (30 and below) or `BLUETOOTH_CONNECT` (31 and above):
  "Permission Denial: receiving … requires …".
- The user isn't running: "Skipping delivery … user is not running". While the
  user is still locked, the receiver is only found because it's
  `directBootAware`.
- The package isn't available or the receiver is disabled.
- **Background start mode.** `getAppStartModeLocked/LOSP(…, alwaysRestrict =
  true, …)`. For targetSdk ≥ 26 it returns `APP_START_MODE_DELAYED_RIGID`
  ([AMS 9 #9305](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#9305),
  the same in [AMS 17 #7048](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/ActivityManagerService.java#7048)).
  That only skips *implicit broadcasts without `INCLUDE_BACKGROUND`*. Only
  `APP_START_MODE_DISABLED` skips everything, and that is returned for instant
  apps only. The "Restricted" battery setting
  (`RUN_ANY_IN_BACKGROUND`) and the RESTRICTED standby bucket only change the
  result for apps targeting below 26. This code didn't change from 9 to 17.
- **Bad process.** If a process start comes from the background (broadcasts
  pass `FLAG_FROM_BACKGROUND`) and the process crashed repeatedly, the start is
  refused silently
  ([AMS 9 #4081](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#4081),
  [ProcessList 17 #2773](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/ProcessList.java#2773)),
  and the receiver is skipped. A start by the user clears the state.

Doze, standby buckets, the battery saver and the cached-app freezer have no
check on this path. A frozen target is thawed for the delivery.

**The order inside the process.** `attachApplicationLocked` (from 14 on,
`finishAttachApplicationInner`) handles a new process in this order: pending
activity launches first, then services, then broadcasts
([AMS 9 #7869/#7881/#7890](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#7869),
[AMS 17 #5581](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/ActivityManagerService.java#5581)).
When the user's launch and the broadcast's cold start share one process, the
main thread runs `Application.onCreate`, then the activity's launch transaction
(`onCreate`/`onStart`/`onResume`), then `onReceive`. `MainActivity` only
learns about connected devices in `onServiceConnected` of `getProfileProxy`,
which arrives later. So in this case event 3 usually comes *before* event 2.
The app has to handle both orders.

## Legacy queue: Android 9 to 13 (and 14 with `modern_queue_enabled=false`)

How it works
([`processNextBroadcastLocked`, BroadcastQueue 9 #829](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/BroadcastQueue.java#829)):

- Bluetooth's broadcast becomes two records. One holds the registered
  receivers, which are delivered in parallel right away. The other holds all
  manifest receivers and is appended to the background queue's
  `mOrderedBroadcasts`, even though the broadcast isn't ordered
  ([AMS 9 #21727, #21843](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/ActivityManagerService.java#21843)).
- The background queue serves **one receiver at a time, for the whole phone**.
  For a receiver whose process isn't running, it starts the process and stops
  the whole queue until the process attaches (`mPendingBroadcast`,
  [#878](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/BroadcastQueue.java#878),
  [#1397](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/BroadcastQueue.java#1397)).
- Limits: each receiver has `BROADCAST_BG_TIMEOUT` = 60 s (× `HW_TIMEOUT_MULTIPLIER`
  from 12 on), counted from when it was dispatched, so its cold start is
  included. A process that doesn't attach is killed after `PROC_START_TIMEOUT`
  = 10 s. If a broadcast is still at the head after `2 × timeout × receivers`,
  it is thrown away as "Hung broadcast", and its remaining receivers are dropped
  as well ([#937](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/am/BroadcastQueue.java#937)).
  This is a rare way for AOSP to turn a delay into a drop.

**What the user's launch changes:** nothing about the position. The record stays
where it is. When its turn comes, the process is running, so delivery skips the
cold start (`processCurBroadcastLocked`). There's one special case. If the
queue was already waiting for *this* app's process (`mPendingBroadcast`), the
user's launch attaches that same process, and `sendPendingBroadcastsLocked`
delivers the broadcast during the attach, after the activity.

**The gap 2 → 3:** the time the background queue needs for everything queued
ahead of the A2DP record. There's no fixed bound. The worst case is roughly
60 s for each manifest receiver ahead. Typical values:

- Steady state: well under a second to a few seconds. The cold starts of other
  apps with receivers for the same Bluetooth burst count too (ACL, headset,
  A2DP, AVRCP, battery level).
- Soon after boot on **9 to 12**: tens of seconds to minutes.
  `LOCKED_BOOT_COMPLETED` and `BOOT_COMPLETED` are ordered, sent to every app,
  and sit in the same background queue. They carry `FLAG_RECEIVER_OFFLOAD` from
  10 on
  ([UserController 12 #764](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android12-release/services/core/java/com/android/server/am/UserController.java#764)),
  but the offload queue is off by default up to 12
  (`persist.device_config.activity_manager_native_boot.offload_queue_enabled`
  defaults to false:
  [AMS 10 #2478](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android10-release/services/core/java/com/android/server/am/ActivityManagerService.java#2478),
  [AMS 12 #2274](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android12-release/services/core/java/com/android/server/am/ActivityManagerService.java#2274)).

What changes between versions:

| Android | What changed |
|---|---|
| 9 | Two queues (foreground, background). No deferral. |
| 10, 11 | `BroadcastDispatcher` adds deferral for slow receivers. When a UID's receiver took longer than `SLOW_TIME` = 5 s ([BroadcastQueue 10 #482–490](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android10-release/services/core/java/com/android/server/am/BroadcastQueue.java#482)), the UID's later ordered broadcasts are set aside for `DEFERRAL` = 5 s, then ×0.75 for each later one ([BroadcastDispatcher 10 #546](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android10-release/services/core/java/com/android/server/am/BroadcastDispatcher.java#546), [#524](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android10-release/services/core/java/com/android/server/am/BroadcastDispatcher.java#524)). `A2dpConnectReceiver` can trigger this itself: it stays pending through `goAsync` for up to 15 s, so a slow apply delays the next broadcasts to the app by about 5 s. The deferred broadcasts stay in order per UID. There is an offload queue, but it's disabled. |
| 12, 12L | Timeouts × `HW_TIMEOUT_MULTIPLIER`. Bluetooth adds the 20 s temporary allowlist. The rest is unchanged. |
| 13 | The offload queue is on by default ([AMS 13 #2407](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android13-release/services/core/java/com/android/server/am/ActivityManagerService.java#2407)), which moves `LOCKED_BOOT_COMPLETED` and `BOOT_COMPLETED` out of the background queue ([UserController 13 #619, #834](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android13-release/services/core/java/com/android/server/am/UserController.java#834)). The post-boot backlog in front of the A2DP broadcast is much smaller. |
| 14 | The legacy code is still there as `BroadcastQueueImpl`, used only if DeviceConfig `activity_manager/modern_queue_enabled` is false ([BroadcastConstants 14 #136](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastConstants.java#136)). |

## Modern queue: Android 14 to 17

The code is `BroadcastQueueModernImpl` on 14 and 15, renamed `BroadcastQueueImpl`
on 16 and 17. The legacy queue is gone from 15 on. The dispatch logic below is
the same on 14 to 17; differences are listed at the end.

- **One queue per process.** Each manifest receiver of a broadcast goes into the
  `BroadcastProcessQueue` of the receiving process
  ([`enqueueBroadcastLocked`, 14 #688](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastQueueModernImpl.java#688)).
  Inside a queue there are three lists: urgent, normal and offload. Each list
  is FIFO. Urgent broadcasts are served first, but normal ones aren't starved
  ([`queueForNextBroadcast`, BroadcastProcessQueue 17 #926](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastProcessQueue.java#926)).
  The A2DP broadcast goes in the normal list.
- **When a queue is runnable.** `updateRunnableAt`
  ([14 #1105](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastProcessQueue.java#1105))
  sets the time from the next broadcast's enqueue time plus a delay. A UID in
  `TOP` gets −120 s (`REASON_FOREGROUND`, 14 #1138, 17 #1280). A queue with a
  pending **manifest** receiver gets +0 (`REASON_CONTAINS_MANIFEST`, 14 #1161,
  17 #1300). That check comes *before* the cached or freezable cases (+120 s,
  or deferred indefinitely), so a manifest receiver is never put off because
  the app is cached or not running. The normal +500 ms delay only applies to
  queues with registered receivers only.
- **Running slots** (`updateRunningListLocked`,
  [14 #402](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastQueueModernImpl.java#402),
  [17 #496](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastQueueImpl.java#496)):
  - Runnable queues are promoted in `runnableAt` order into
    `MAX_RUNNING_PROCESS_QUEUES` = 4 slots (2 on low-RAM devices), plus 1
    extra slot that only urgent broadcasts may use
    ([BroadcastConstants 14 #144–154](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/am/BroadcastConstants.java#144)).
  - **Only one cold start runs at a time, for the whole phone**
    (`mRunningColdStart`, 14 #472, 17 #570). A queue whose process isn't
    running is skipped while another cold start is pending, but warm queues
    behind it can still be promoted.
  - A running queue keeps its slot for up to `MAX_RUNNING_ACTIVE_BROADCASTS` =
    16 deliveries in a row. Each has a soft timeout of 60 s for a background
    broadcast, extended once by up to another 60 s of CPU delay before the ANR.
- **The user's launch** has two effects:
  - The UID observer sees `TOP` (14 #1600, 17 #1952). It refreshes the app's
    queues, so the queue gets −120 s and moves to the front, and it asks for a
    running-list update.
  - When the process attaches, `onApplicationAttachedLocked` delivers right
    away only if this queue held the cold-start slot (14 #573, 17 #697).
    Otherwise it just records the process, so the queue is warm from then on.

  Either way the next running-list update promotes the warm queue to the next
  free slot, without needing the cold-start slot.

**The gap 2 → 3:**

- *The broadcast's own cold start brings up the process that the user also
  launched:* it's delivered during the attach, after the activity's launch
  transaction. Milliseconds after the activity starts.
- *The user's launch started the process first:* the time until a normal slot
  is free. That's milliseconds, unless every slot is held by other apps'
  receivers that are slow at the same moment. That worst case can theoretically
  reach minutes, but it needs 4 (or 2) apps that are stuck at once. One timing
  corner: the `TOP` refresh can arrive while the process is still starting and
  another app's cold start holds the slot. The warm queue then waits for the
  next queue event, such as that cold start attaching, any receiver finishing,
  or the pending cold start check (every 30 s).
- *Before the user opens the app:* the delay comes from the queue order and
  from cold starts being serialized. Soon after boot, all cold starts for
  `BOOT_COMPLETED` enqueued earlier come first, so the app's own cold start for
  the A2DP broadcast can wait tens of seconds. That's exactly the situation in
  which the user may open the app first.

| Android | What changed |
|---|---|
| 14 | Modern queue is the default (`modern_queue_enabled` = true); the legacy queue is still available through DeviceConfig. |
| 15 | Legacy queue removed. Deferred states are cleared before a promotion. A failed cold start or attach re-enqueues the broadcast once (`BroadcastRetryException`); a second failure drops it ("re-enqueued broadcast delivery failed"). Delivery order and delays are unchanged. |
| 16 | Renamed `BroadcastQueueImpl`. Enqueueing moved to `BroadcastController`. A pending cold start is abandoned after 5 min (`PENDING_COLD_START_ABANDON_TIMEOUT_MILLIS`, [BroadcastConstants 16 #298](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android16-release/services/core/java/com/android/server/am/BroadcastConstants.java#298)). |
| 16 QPR2, 17 | Same dispatch. A new constant caps pending broadcasts per sending UID at 10 000 (`MAX_PENDING_BROADCASTS_PER_SENDER_UID`, [BroadcastConstants 17 #206](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastConstants.java#206)), far above what Bluetooth sends. |

## The gap 2 → 3 by version

The table assumes the broadcast was queued for the app and the user's launch
started the process.

| Android | Queue | Effect of the user's launch | Typical gap | Bound |
|---|---|---|---|---|
| 9 | Legacy, one background queue | none | < 1 s; tens of s to minutes soon after boot | ≈ 60 s per manifest receiver ahead (cold start included); none in total |
| 10, 11 | Legacy + slow-receiver deferral | none | as for 9, plus ≈ 5 s if the app's own receiver was slow just before | same |
| 12, 12L | Legacy, as for 11 | none | as for 10 | same, timeouts × HW multiplier |
| 13 | Legacy, boot broadcasts offloaded | none | < 1 s; boot backlog much smaller | same |
| 14 | Modern (legacy if turned off by DeviceConfig) | queue goes to the front, needs no cold start | milliseconds | waiting for one of 4 (2) slots, each held ≤ 16 × (60 + 60) s; theoretical |
| 15 to 17 | Modern | as for 14 | milliseconds | as for 14 |

Practical thresholds for a heuristic without a barrier:

- **14 and later:** with the app in the foreground, a manifest broadcast that
  hasn't arrived after about **10 s** is almost certainly not queued.
- **9 to 13:** no fixed threshold is safe. Several minutes still happen in
  stock AOSP soon after boot.

## Telling blocked from delayed

### The barrier

Both queues keep the A2DP broadcast and a later broadcast to the same app in
order, so the app can ask the queue itself:

1. The app sees a connected device D that has no CONNECTED broadcast since D's
   last disconnect. Wait at least 1 s after the first time D is seen, to cover
   the window between Bluetooth's state change and its `sendBroadcast`.
2. Send `sendBroadcast(Intent().setClass(context, BarrierReceiver::class.java))`.
   The receiver must meet all of these conditions:
   - It's a **manifest** receiver, non-exported, in the **same process** as
     `A2dpConnectReceiver` (the default process).
   - The intent has **no** `FLAG_RECEIVER_FOREGROUND`, no `BroadcastOptions`
     (interactive or alarm make it urgent on 14 and later), and no
     `FLAG_RECEIVER_REPLACE_PENDING` or `FLAG_RECEIVER_OFFLOAD`.
3. Classify the device once the barrier arrives:

| What arrives | AOSP explanation | Class |
|---|---|---|
| D's broadcast, then the barrier | It was queued; the gap is the queue delay | delayed (normal) |
| The barrier; D's broadcast never | It was never queued for the app, or removed by a force stop | blocked: see the AOSP causes below; otherwise OEM |
| The barrier, then D's broadcast later | Not possible in AOSP | delayed by the OEM (held outside the AOSP queue) |
| No barrier within a few minutes | Background queue stuck (9 to 13), or the OEM blocks the app's own broadcasts | inconclusive |

Why the order holds on each version:

- **9 to 13 (and 14 with the legacy queue):** both broadcasts' manifest
  receivers end up in the same global background `mOrderedBroadcasts` list,
  which is FIFO. From 10 on, if the UID is being deferred, both go into the
  same per-UID `Deferrals` list, which is also FIFO. The barrier then also
  measures how long the queue took to drain.
- **14 to 17:** both broadcasts are non-urgent and non-offload, and they're
  in the same `BroadcastProcessQueue`, so both go in its normal list, which is
  FIFO.
- **Pitfall:** a *registered* barrier receiver doesn't work on 9 to 13.
  Registered receivers of a non-ordered broadcast bypass the serial queue and
  can arrive long before the A2DP broadcast.

### Separating AOSP causes from OEM restrictions

When the class is "blocked", rule out what stock AOSP does before blaming the
OEM:

| AOSP cause | How the app can tell |
|---|---|
| Package stopped when D connected: never launched, force stop, hibernation | API 35+: `ActivityManager.getHistoricalProcessStartReasons()`, then `ApplicationStartInfo.wasForceStopped()` for the current process. API 30+: `getHistoricalProcessExitReasons()` for the previous process, `REASON_USER_REQUESTED` for a force stop. First run of a fresh install. `cmd app_hibernation get-state` in tests. |
| Connection before `mProcessesReady` | The connection happened within the first seconds of boot. Compare with `SystemClock.elapsedRealtime()` when the app first sees the device after a reboot. |
| Permission missing | `checkSelfPermission(BLUETOOTH_CONNECT)` on 31+ (`BLUETOOTH` on 30 and below). |
| Bad process | Background crashes recorded in exit reasons (`REASON_CRASH` / `REASON_CRASH_NATIVE`) just before. |
| Force stop while queued | Same as the first row. |

The start reason for the current process (API 35+, `ApplicationStartInfo.getReason()`)
also says whether the process was started for a broadcast or by the launcher.
`START_REASON_LAUNCHER` for a process started after D connected means the
broadcast didn't cold-start the app.

Anything left after ruling these out, especially with a hint that a
force-stop-like kill happened (`REASON_USER_REQUESTED` while the user did
nothing, or `REASON_OTHER` with an OEM description), is the OEM's doing.

## Implications for the tests

- **Ground truth on the phone:**
  - `dumpsys activity broadcasts` lists recent broadcasts with each receiver's
    delivery state. On 14 and later it also gives a `reason:` per receiver,
    including "skipped by policy at enqueue: …"
    ([BroadcastRecord 17 #417](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/am/BroadcastRecord.java#417)).
  - On 9 to 13 the skip reasons are in logcat ("Permission Denial: receiving …",
    "Skipping delivery …").
  - A receiver missing from the broadcast's list means the app was stopped
    when the broadcast was sent.
- **Producing a delay on purpose:**
  - **9 to 13:** before the A2DP connection, send an ordered background
    broadcast to a helper package whose manifest receiver blocks for, say,
    30 s with `goAsync`. Everything behind it, including the A2DP broadcast to
    this app, waits.
  - **14 and later:** one blocked receiver only takes one of 4 slots. Instead,
    use the hidden `IActivityManager.forceDelayBroadcastDelivery(pkg, ms)`
    (needs `DUMP`). It sets `REASON_FORCE_DELAYED`, which overrides the
    foreground boost, so it simulates an OEM-style hold rather than AOSP
    queueing.
- **Characterization tests (6.7):** keep C9 (force-stopped, then connect) as
  the AOSP reference for "blocked". A connection right after boot on API 28
  and 32 is the AOSP reference for a long "delayed".
