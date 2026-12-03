# Mouth carry: implementation plan (CustomAvatars)

Status: planned, nothing implemented. Written 2026-12-03 from a read of the repo, of
`dump/dump.cs` (the dump uploaded that day, 1,044,608 lines) and of one avatar bundle
(`Rex_Quest_12_No_Feathers_Modified_FurCheeks`). Nothing here has been run in the game. Items
marked **UNVERIFIED** are inferences from signatures (the dump has no method bodies) and are
what Phase 0 exists to settle.

## 1. The feature

A player wearing a custom avatar, with face tracking, holds an item at their muzzle, bites
down, and the item is then carried in the mouth, for them and for every modded player in the
room, until they open their jaw or something takes it.

Requirements from the owner:

- Hand to mouth and mouth to hand must feel seamless (no snap, no fighting the game's grab).
- Opening the jaw drops it, to the ground or into a hand.
- It must not interfere with normal weapon use. Only a slow, deliberate placement can be bitten.
- While carrying, the avatar's jaw is visibly held open by the right amount for the item.
- Networked: every modded peer sees the item in the mouth.

Out of scope for the first version: avatars without a `JawOpen` blendshape, players without
face tracking, vanilla peers seeing anything better than the item floating near the head.

## 2. What exists already (read these first)

| What | Where | Why it matters |
|---|---|---|
| Live jaw value | `src/CustomAvatars/Face/FaceState.cs`, `FaceDriver.Read` / `TryRaw` | `JawOpen` 0..1 from VRCFaceTracking; `SecondsSinceLastMessage` says if tracking is live |
| Jaw gesture state machine | `src/StayPutVR/Bite/JawWatch.cs` | Model for thresholds, hysteresis and logging. Do not reuse its chomp timing: a carry bite is a close, not a snap |
| Game grab API in use | `src/LootOverhaul/Loot/Boomerang.cs` | Working examples of `Prop.Drop` postfix, `Prop.state`, `Prop.IsMine`, `PropRoot.prop`, `BattleManager.Controller`, `ctrl.propRootLeft/Right`, grip values |
| Pinning a game-owned object to the avatar every frame without reparenting | `src/CustomAvatars/Avatars/RingFollower.cs` | Same pattern for the muzzle. The prop belongs to the game and Photon; write world pose in LateUpdate, never reparent |
| Per-frame order | `Core.OnLateUpdate`: `_swaps.Tick` (avatar posed) then sync ticks | Mouth carry must run after `_swaps.Tick` |
| Face application | `AvatarSwapper` around line 1425, `FaceDriver.Apply / ApplyRemote / ApplyVoiceJaw / Relax` | Where the jaw floor goes |
| Head chop | `AvatarSwapper.ApplyHeadChop` | Your own head bone is scaled to ~0 locally. Anything parented under it collapses |
| Network surface | `src/CustomAvatars/Net/ModNet.cs`, `Net/Packing.cs`, `Face/FaceSync.cs` | Codes 140–145 used, **146–149 free**. Every send is refused unless `ModGate.Active` |
| Capabilities | `src/CustomAvatars/Gate/ModCaps.cs` | Append only |
| Per-avatar tuning that survives re-export | `Face/FaceOverrides.cs` (`<avatar>.overrides.json`) | Home for a manual muzzle override |
| Harmony install pattern | `Core.cs` lines 72–109 (`X.Install(HarmonyInstance)`), `Avatars/OutlineFollower.cs` | How CustomAvatars patches game methods |

Repo rules that apply: private lobbies only for anything other players see; nothing written to
the PlayFab profile; no game assets or decompilation output in the repo (signatures quoted in
docs are fine, as `GAME-INTERNALS.md` already does); no AI attribution in commits (`CLAUDE.md`).

## 3. Game facts from the dump

All from `dump.cs` as uploaded 2026-12-03. RVAs will shift on a game update; re-grep by name.

### 3.1 `Prop : NetworkedInteractable` (dump line 15347)

State: `enum Prop.State { Dropped = 0, PickedUp = 1, Holstered = 2 }`, exposed as `state`
(private setter), plus `IsDropped`, `IsPickedUp`, `IsHolstered`, `IsAttached`, `IsKinematic`,
`isForceGrabbed`, `owner` (the `PropRoot` holding it), `holster`, `attachedTo`.

Fields used by this plan: `canPickUp` (0x68), `canAutoHolster` (0x91), `autoHolster` (0x98),
`autoRecover` (0xA8), `blockPickUpTime` (0x124), `blockOwnershipTransferTime` (0x128),
`colliders` (`Collider[]`, 0x1F0), `renderers`, `forceGrabPropRoot`, `doubleHandedPickUp`,
`type` (`Prop.Type`), `lastDropTime`, `lastPickUpTime`.

Methods (non-virtual unless noted, so a Harmony patch by name is unambiguous):

| Method | RVA | Use |
|---|---|---|
| `public void Drop(PropRoot propRoot)` | 0xC7C8E0 | Postfix: the hand let go. Already hooked by Boomerang (same patch point, both can coexist) |
| `public void PickUp(PropRoot propRoot)` | 0xC8CE60 | Postfix: a hand took it. Ends a carry |
| `public void Holster(Holster holster, PropRoot oldPropRoot)` | 0xC86730 | Ends a carry (also visible as `state == Holstered`) |
| `private bool TryAutoHolster()` | 0xC96720 | Prefix: skip while the prop is mouth-carried |
| `private bool TryFallbackReturnToHand()` | 0xC97260 | Prefix: skip while carried (flat-screen fallback rig) |
| `private bool TryAutoRecovery()` | 0xC96CB0 | Prefix: skip while carried |
| `private void UpdateAutoDespawn()` | 0xC98450 | Prefix: skip while carried |
| `protected virtual void UpdatePhysics()` | 0xC99310 (slot 81) | **UNVERIFIED** whether it rewrites `Rigidbody.isKinematic` for a dropped prop. Phase 0 |
| `private void UpdateNetworkInterpolation()` | 0xC98790 | Remote side moves a non-owned prop toward `networkPos`. We overwrite after it |
| `public override void OnOwnershipChange(Player, Player)` | 0xC8A5B0 | Another player took it; visible as `IsMine == false` |
| `public static Prop Find(int viewID)` | — | Receiver resolves the carried prop |
| `public void SetCollidersEnabled(bool to)` | 0xC94480 | Available, but see 6.4 before using |
| `public void FlagForAutoHolster()` | 0xC7EA80 | Not needed; listed because Boomerang uses it |

Networking of a prop is by its own `PhotonView`: `Prop.SerializationFormat { None, PickedUp = 2,
Attached = 3, Transform = 4 }`, `SendTransform / ReceiveTransform` for a dropped prop, and RPCs
`Remote_Pickup(int playerViewID, bool isLeft, int poseIndex, Vector3 posePos, object
poseRotObj, bool poseMirrored)`, `Remote_Drop()`, `Remote_Holster(int, int)`. So a dropped prop
that the owner moves is streamed to everyone by the game with no work from us. That stream is
what vanilla peers, and modded peers before our own message lands, will see.

Ownership: `NetworkedInteractable.RequestOwnership()`, `Prop.RPC_DemandOwnership(int)`,
`AllowOwnershipTransfer()`. A hand pickup transfers ownership to the picker. From
`LOOT-OVERHAUL.md` (0.9.10): the grab loop skips a prop that is neither a scene/room view nor
`IsMine`, so anything a player holds in a hand is already theirs.

### 3.2 `PropRoot` (dump line 17146), one per hand

`handedness`, `otherPropRoot`, `prop` (held prop), `currentPose`, `forceGrabProp`, `fist`,
`lastProp`, `blockGrabTime`, `blockForceGrabTime`, `lastDropTime`, `handVelocity`,
`handVelocityMag`, `handVelocityMagSmooth`, `handAngularVelocity`, `isGrabbing`.

Methods: `PickUp(Prop, PropRoot other, PropPose pose)`, `Drop()`, `Drop(PropRoot other)`,
`SetCollisionsEnabled(Prop prop1, Fist fist, bool to)`, `SetCollisionsEnabled(Prop, Prop, bool)`,
`ClearLastProp()`.

Known from playtests (`LOOT-OVERHAUL.md`): `Prop.Drop(root)` does **not** release the hand;
`PropRoot.Drop()` does.

**UNVERIFIED:** the frame of `handVelocity` (world, or relative to the rig). Boomerang computes
its own head-relative hand velocity from positions; do the same here and do not depend on it.

### 3.3 `VRControllerProps` (dump line 23068), base of `VRController`

- `public const float pickUpTriggerValue = 0.7`, `dropTriggerValue = 0.6`.
- `public static bool GripToggle` (a player setting: grip toggles instead of holds).
- `enum GripState { None, Gripped, Prereleased, Released }`, private per hand.
- `private void ToggleHold(float trigger, float indexTrigger, PropRoot propRoot, ref bool
  triggerDown, ref float triggerDownTime, float otherTrigger, PropRoot otherPropRoot)`
  (0x4CD9A0) and `private bool OnHold(...)` (0x4C9960). The `ref bool triggerDown` suggests
  grabbing is edge-triggered on the grip, **UNVERIFIED**.
- `public bool Release(PropRoot propRoot, float blockTime = 0)` (0x4CBAC0): the game's own
  forced release with a re-grab block. This is the call for the optional "take on bite" mode.
- `public PropRoot GetPropRoot(Prop prop)`, `IsHoldingOrGrabbing(bool isLeft)`,
  `private bool holdingDoubleHanded`, `pickUpDistance`, `PropsInRange`, `holsters`.
- `private Holster GetHolsterForDrop(PropRoot)`: releasing near a holster holsters the prop. A
  holstered prop arrives in the `Drop` postfix (or just after) with `state == Holstered`, so
  the mouth must only take a prop whose state is `Dropped`.
- `private bool TryAttachOnDrop / TryShelve`: same idea, check `attachedTo` is null.

### 3.4 Other

- `NetworkObject`: `IsMine`, `ViewID`, `PVO`, `Owner`.
- `Potion.UpdatePhysics` drinks on lid, tilt and pour time (`STAYPUTVR.md`). **UNVERIFIED**
  whether that runs for a dropped potion. A carried, tilted, open potion might drink or pour.
- Melee damage is velocity based (`Prop.velocity`, protected). **UNVERIFIED** whether a
  dropped, kinematic weapon moved by the head damages enemies.

## 4. The avatar measurements

Measured from the bundle with UnityPy. Mesh units are metres at avatar scale 1; the manifest's
`suggestedScale` is 0.9018, so in-game sizes are about 10% smaller.

- One skinned mesh, `Body`, 51,823 vertices, **readable** (`m_IsReadable` true). The mod can
  read vertices and blendshape deltas at load time.
- `JawOpen` is blendshape index 198 on `Body`, 6,072 vertices moved, largest move 5.8 cm.
- Head bone at mesh (0, 1.6633, −0.0432), axes aligned with the mesh (X right, Y up, Z forward).
  Eyes at (±0.040, 1.8005, 0.0411). There is a `Jaw` bone under `Head` at (0, 1.7609, 0.0057)
  that the manifest does not record (`rig.jawBone` is null: it is not a humanoid-mapped bone).
- Lower jaw (vertices moved by more than half the largest move) runs from z = 0.06 to 0.158.
  The upper snout continues to z = 0.213. The mouth line is at y ≈ 1.733.

Jaw gap at `JawOpen` = 100%, by distance along the jaw:

| z slab (m) | vertical drop (m) | backward move (m) | half width (m) |
|---|---|---|---|
| 0.06–0.08 | 0.0235 | 0.019 | 0.037 |
| 0.08–0.10 | 0.0288 | 0.017 | 0.050 |
| 0.10–0.12 | 0.0359 | 0.018 | 0.046 |
| 0.12–0.14 | 0.0432 | 0.020 | 0.032 |
| 0.14–0.16 | 0.0485 | 0.021 | 0.021 |

Derived bite point (65% of the way from the back of the jaw to the tip): mesh (0, 1.734,
0.124), which is **head-bone local (0, 0.071, 0.167)**, with a full-open gap of **0.043 m**.
That is about 8 cm in front of and 7 cm below the eyes. Use these numbers as the regression
check for the automatic derivation in 6.1.

Consequences:

- The whole jaw range is only about 3.9 cm in game at the bite point. A 2 cm grip needs a hold
  value near 0.5 and a 3 cm handle near 0.75. A fixed hold value would clip through most items,
  so the hold value is computed per item (6.5).
- Anything thicker than about 4 cm at the bite point cannot fit. First version: clamp the jaw
  at 1.0 and accept clipping. Later option: add rotation of the `Jaw` bone for extra gape.
- The capture zone should be a box along the jaw, not a sphere (6.2).

## 5. Design decisions

1. **The prop stays a game-owned dropped prop.** No fake hand, no fake holster, no reparenting.
   The owner makes its rigidbody kinematic and writes its world pose every LateUpdate. All
   normal game paths (hand grab, force grab, another player taking it, holstering) keep working
   and each simply ends the carry.
2. **Two-step hand-over by default** (`MouthTakeMode = release`): the bite latches while the
   hand still holds; the mouth takes the prop when the hand lets go. Reasons: it never forces a
   drop, a swing or throw cannot trigger it, drinking a potion at the mouth cannot trigger it
   unless the player lets go there, and it works with `GripToggle`. The alternative mode
   (`bite`) calls `VRControllerProps.Release(root, blockTime)` at the moment of the bite. Build
   both; the code difference is one branch.
3. **No snap.** The prop keeps the exact pose it had relative to the muzzle at the moment the
   mouth took it.
4. **Mouth to hand is the game's own grab.** Nothing to build beyond ending the carry when
   `state` leaves `Dropped`.
5. **Modded peers pin the prop to the wearer's avatar locally** from one small reliable
   message, so it does not trail the head by the prop's network interpolation.
6. **Thresholds apply to the tracked jaw; the displayed jaw is floored separately.** The
   wearer's real mouth is empty, so their tracked jaw rests near 0 while carrying.
7. **Gate.** The feature runs only when `ModGate.Active` (private, fully modded room), or when
   the player is alone/offline. In any other room it is off, because the prop's own network
   stream would show vanilla players an item hovering at a face.

## 6. Components

New folder `src/CustomAvatars/Mouth/`. Suggested files: `MuzzleProbe.cs`, `MouthCarry.cs`,
`MouthSync.cs`, `MouthHooks.cs`, `MouthLog.cs` (or reuse the mod's existing log helper).

### 6.1 `MuzzleProbe`: find the muzzle on any avatar

Run once per avatar instance, after the model is instantiated and before retargeting poses it
(or use bind poses so pose does not matter). Result, stored on the `AvatarSwapper`:

```
class Muzzle {
    Vector3 bitePointHeadLocal;   // metres at model scale 1, in head-bone space
    Vector3 forwardHeadLocal, upHeadLocal, rightHeadLocal;   // unit, head-bone space
    float gapAtFullOpen;          // metres at model scale 1, vertical travel at the bite point
    float halfWidth;              // metres, jaw half width at the bite point
    float jawLength;              // metres, back of jaw to tip
    string source;                // "measured", "override", "fallback"
}
```

Algorithm (this reproduces section 4 on the Rex avatar):

1. `ShapeRef jaw = manifest.faceTracking.shapes["JawOpen"]`; resolve the
   `SkinnedMeshRenderer` exactly as `FaceDriver.Build` does. No `JawOpen`: no muzzle, feature
   off for this avatar, one log line.
2. `mesh.vertices`, and `mesh.GetBlendShapeFrameVertices(jaw.index, 0, deltas, null, null)`.
   Guard `mesh.isReadable`; if false, use the fallback in step 7.
3. Convert to head-bone space with the bind pose: find the head bone's index in
   `smr.bones`, then `p = mesh.bindposes[headIndex].MultiplyPoint3x4(v)` and
   `d = bindposes[headIndex].MultiplyVector(delta)`. This is independent of the current pose
   and of the head chop.
4. Axes: `forward`, `up`, `right` are the model root's axes expressed in head space at bind
   time (`bindposes[headIndex].MultiplyVector(Vector3.forward)` and so on, normalised, assuming
   the mesh faces +Z as humanoid exports do). Sanity check: the centroid of the moved vertices
   must be in front of the head origin along `forward`; if not, log and fall back.
5. `strong` = vertices with `|d| > 0.5 * max|d|`. Along `forward`, `backF = min`, `tipF = max`
   over `strong`. `biteF = backF + 0.65 * (tipF - backF)` (0.65 is config,
   `MouthBitePointAlongJaw`).
6. In the slab `|f - biteF| < 0.01`: `biteUp = max` of the `up` coordinate over `strong` (top
   of the lower jaw, i.e. the mouth line); `gapAtFullOpen = mean(-d · up)`;
   `halfWidth = max |right coordinate|`. Bite point = `(right 0, biteUp, biteF)`.
7. Fallback when the mesh is unreadable or the check fails: bite point from the eye bones
   (midpoint of the eyes, 0.08 forward and 0.07 down, scaled by eye spacing / 0.08),
   `gapAtFullOpen = 0.04`, `source = "fallback"`.
8. Manual override: an optional `"muzzle"` object in `<avatar>.overrides.json`
   (`position` [x,y,z] head-local metres, `gap`, `halfWidth`, `holdJaw`), read by extending
   `FaceOverrides`. Any field present replaces the measured one.

Il2Cpp notes: `GetBlendShapeFrameVertices` takes `Il2CppStructArray<Vector3>`; allocate with
`mesh.vertexCount`. 51k vertices once per load is fine. Log the result in one line so it can be
compared with section 4: expected for Rex `bite (0.000, 0.071, 0.167) gap 0.043 halfWidth 0.03`.

World pose of the muzzle each frame, for any avatar instance, **without parenting to the head
bone** (the wearer's own head bone is scaled to ~0):

```
s = head.parent.lossyScale.x                     // uniform model scale, unaffected by head chop
pos = head.position + head.rotation * (bitePointHeadLocal * s)
rot = head.rotation * Quaternion.LookRotation(forwardHeadLocal, upHeadLocal)
```

A transform's own `localScale` does not change its own position or rotation, so `head.position`
and `head.rotation` are valid on the chopped local head.

### 6.2 Capture zone

A box in muzzle space, centred on the bite point, scaled by `s`:
length `jawLength * 0.5 + 0.03` along forward (centred slightly forward), width
`2 * halfWidth + 0.02`, height `gapAtFullOpen + 0.02`. All three have a config multiplier
(`MouthZoneScale`, default 1.0).

"The prop is in the zone" = for any enabled, non-trigger collider in `prop.colliders`,
`collider.ClosestPoint(bitePointWorld)` lies inside the box. Check at most every frame for the
(at most two) held props only; nothing scans the scene.

### 6.3 Local state machine (`MouthCarry`, wearer's client only)

Runs in `Core.OnLateUpdate` after `_swaps.Tick`. Inputs: tracked jaw `j` (raw `JawOpen` via the
same lookup `FaceDriver.Read` uses, before overrides), tracking liveness, the two hands'
`PropRoot.prop`, the muzzle.

```
Idle ──(candidate in zone, j >= Open)──▶ Armed
Armed ──(j <= Close while still in zone, speed ok)──▶ Latched
Armed ──(left zone for > 0.3 s, or 3 s passed)──▶ Idle
Latched ──(hand releases it: Drop postfix, state Dropped, in zone, speed ok)──▶ Carrying
Latched ──(prop leaves zone * 1.5, or j >= Release for dwell, or 4 s passed)──▶ Idle
Carrying ──(j >= Release for dwell)──▶ Idle   [drop with muzzle velocity]
Carrying ──(any end condition in 6.4)──▶ Idle [no velocity written]
```

In `MouthTakeMode = bite`, `Armed → Latched` immediately calls
`ctrl.Release(root, MouthRegrabBlockSeconds)` and proceeds to `Carrying` on the resulting drop.

Candidate rules (all must hold, checked when arming and again when latching):

- `ModConfig.MouthCarryEnabled`, the gate rule from 5.7, own custom avatar active with a muzzle,
  face tracking live (`SecondsSinceLastMessage` within `FaceStaleSeconds`), player alive and not
  ragdolled.
- The prop is held by exactly one local hand (`root.prop == prop`, the other root does not hold
  the same prop; skip while the game reports a double-handed hold), `prop.IsMine`,
  `prop.state == PickedUp`, not force-grabbing, `prop.attachedTo == null`.
- `prop.type` not in `MouthExcludedTypes` (config string of `Prop.Type` names; start with
  `Bow` = 6, `Arrow` = 7, `Crossbow` = 20, `GravelightBow` = 26; the enum is at dump line 14962).
- Speed: the hand's velocity relative to the head, computed from positions as Boomerang does,
  below `MouthMaxHandSpeed`, held for the last 0.15 s (keep a short history; one slow frame at
  the top of a swing must not qualify).

Take rules, checked in the `Prop.Drop` postfix **and again one frame later** (holster and attach
decisions may land after `Drop`): state is `Dropped`, `holster == null`, `attachedTo == null`,
still `IsMine`, still in the zone, `Rigidbody.velocity.magnitude < MouthMaxReleaseSpeed`.
Otherwise the latch ends and the game carries on as vanilla.

Starting values (every one a `ModConfig` entry with a comment; expect to tune them):

| Setting | Default | Meaning |
|---|---|---|
| `MouthCarryEnabled` | true | Master switch |
| `MouthTakeMode` | `release` | `release` or `bite` (5.2) |
| `MouthJawOpen` | 0.35 | Tracked jaw at or above this arms a bite |
| `MouthJawClose` | 0.15 | Tracked jaw at or below this, after arming, latches |
| `MouthJawRelease` | 0.55 | Tracked jaw at or above this lets go |
| `MouthReleaseDwell` | 0.20 s | How long it must stay above `MouthJawRelease` (speech peaks are short) |
| `MouthMaxHandSpeed` | 0.8 m/s | Head-relative hand speed limit to arm and latch |
| `MouthMaxReleaseSpeed` | 1.0 m/s | Prop speed limit at hand release (Boomerang treats 2.5 m/s as a throw) |
| `MouthRegrabBlockSeconds` | 0.5 s | `bite` mode only |
| `MouthBitePointAlongJaw` | 0.65 | 0 = back of jaw, 1 = tip |
| `MouthZoneScale` | 1.0 | Capture box multiplier |
| `MouthHoldJaw` | -1 | -1 = compute from item thickness; 0..1 forces a fixed value |
| `MouthHoldJawMargin` | 0.004 m | Clearance added to the measured thickness |
| `MouthDropMaxSpeed` | 6 m/s | Cap on the velocity a head flick gives a released item |
| `MouthStaleSeconds` | 0 | 0 = keep holding if face tracking stops; >0 = drop after that long |
| `MouthExcludedTypes` | `Bow,Arrow,Crossbow,GravelightBow` | Never bitten |

If `MouthJawClose >= MouthJawOpen` or `MouthJawRelease <= MouthJawClose`, repair the values the
way `JawWatch` does rather than letting every frame be a bite.

### 6.4 Carrying (owner side)

On take:

1. Record: `Rigidbody.isKinematic`, the prop's pose in muzzle space
   (`relPos = Quaternion.Inverse(muzzleRot) * (prop.position - muzzlePos) / s`,
   `relRot = Quaternion.Inverse(muzzleRot) * prop.rotation`), measured thickness, hold value.
2. `rb.isKinematic = true`. Zero `rb.velocity` and `angularVelocity` first.
3. `PropRoot.SetCollisionsEnabled(prop, fist, false)` for both fists (the game does the same for
   a held prop; see `fistCollisionsDisabledProp`). Restore on release. Do **not** call
   `prop.SetCollidersEnabled(false)`: **UNVERIFIED** whether hand grabs and force grabs need
   the colliders, and other players must be able to take the item.
4. Player body: **UNVERIFIED** whether a kinematic prop at the face pushes the player's own
   capsule. If Phase 0 shows it does, `Physics.IgnoreCollision` between each prop collider and
   the player's body colliders for the duration, restored on release.
5. Send the hold message (6.6). Set the local `FaceDriver.JawHold`.

Every LateUpdate while carrying: re-assert `rb.isKinematic = true` (log once if the game had
flipped it; that is a Phase 0 finding), then
`prop.transform.SetPositionAndRotation(muzzlePos + muzzleRot * (relPos * s), muzzleRot * relRot)`.
Keep a three-frame history of the muzzle point's world velocity and angular velocity for the
drop.

Harmony prefixes that return `false` (skip the original) only when `__instance.Pointer` is the
carried prop: `TryAutoHolster`, `TryFallbackReturnToHand`, `TryAutoRecovery`,
`UpdateAutoDespawn`. They do not change any game state, so nothing needs restoring: when the
carry ends, a loadout weapon whose auto-holster timer has run out simply flies back to its
holster, which is what vanilla does with a dropped weapon. If Phase 0 shows that feels wrong
for a deliberate mouth drop, reset the timer on release (`autoHolsterTimer` has a protected
setter exposed by Il2CppInterop).

End conditions, checked every frame, in this order. All except the jaw one release **without**
writing a velocity, because something else now controls the prop:

| Condition | Meaning |
|---|---|
| prop destroyed / not alive | despawned, scene change |
| `!prop.IsMine` | another player took it |
| `prop.state != Dropped` | a hand picked it up, or it was holstered |
| `prop.isForceGrabbed` or `forceGrabPropRoot` alive | someone is force-grabbing it: restore non-kinematic so the grab can move it |
| `prop.attachedTo != null` | attached to another prop |
| player dead, ragdolled, avatar taken off, muzzle gone | |
| gate rule from 5.7 no longer holds | |
| tracking stale longer than `MouthStaleSeconds` (if > 0) | |
| tracked jaw ≥ `MouthJawRelease` for `MouthReleaseDwell` | the deliberate drop |

On the deliberate drop: `rb.isKinematic = recorded`, `rb.velocity = clamp(avg muzzle point
velocity, MouthDropMaxSpeed)`, `rb.angularVelocity = avg`, re-enable fist collisions after
0.3 s, clear `JawHold`, send the release message. Hold off re-arming for 0.5 s so the same
open mouth cannot immediately re-bite a prop a hand just caught.

On every exit path restore `isKinematic` only if the prop is still ours and still `Dropped`;
if a hand or another owner has it, the game has already set what it wants.

Also clear everything on `GameManager.PreSceneLoadCallback` / scene change (see
`src/LootOverhaul/Loot/SceneExit.cs` for a working hook), and in the same
places `AvatarSwapper` tears down (`RevertAll`, gate closed).

### 6.5 The visible jaw

Add to `FaceDriver`:

```
public float JawHold { get; set; }   // 0 = none. Final blendshape weight 0..1, after overrides.
```

In `Apply`, `ApplyRemote`, `ApplyVoiceJaw` and `Relax`, for a target whose `Sources` contains
`"JawOpen"`: after the existing computation of the wanted value (and after the per-source
override remap), `wanted = Mathf.Max(wanted, JawHold)`. In `Relax` and `ApplyVoiceJaw` the goal
becomes `Max(goal, JawHold)`. While `JawHold > 0`, force targets whose only source is
`"MouthClosed"` to 0 (it seals the lips over an open jaw on face-tracking rigs and would close
the mouth through the item). Precompute both flags per target in `Build`.

Hold value, computed once on take and again if the prop changes:

```
thickness = measured along muzzle up through the bite point (below)
hold = clamp01((thickness + MouthHoldJawMargin) / (gapAtFullOpen * s)) / FaceShapeScale
```

(`FaceShapeScale` multiplies every weight in `FaceDriver`; divide so the final weight is what
was asked for, and clamp to 1.) `MouthHoldJaw >= 0` or an override `holdJaw` replaces it.

Thickness: for each enabled non-trigger collider in `prop.colliders`, `Collider.Raycast` from
`bite + up * 0.15` downward and from `bite - up * 0.15` upward, range 0.3. If both hit, the
distance between the two hit points is that collider's thickness; take the largest. No hits:
0.02 m. This is local to the prop's own colliders, so nothing else in the scene matters.

Ease `JawHold` in and out over about 0.1 s so the latch and the release do not pop. While
`Latched` (hand still holding) the jaw floor is already applied, so the bite is visible before
the hand lets go.

`FaceSync` keeps streaming the **tracked** jaw. Do not floor the value that is sent: StayPutVR
reads `FaceState` directly and must keep seeing the real jaw, and the receiver applies its own
floor from the hold message.

### 6.6 Networking (`MouthSync`)

`ModNet.CodeMouthCarry = 146`. Add `ModCaps.MouthCarry = 1 << 4` and advertise it in
`ModCapsInfo.Local`. Reliable, to `_roster.ModdedPeerActors()` (same targeting as `FaceSync`).

Payload (bytes, use the helpers in `Net/Packing.cs` where they fit):

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | op: 1 = hold, 0 = release |
| 1 | 4 | prop `PhotonView.ViewID`, int32 |
| 5 | 6 | `relPos` in muzzle space at model scale 1, 3 × int16 millimetres |
| 11 | 8 | `relRot`, 4 × int16 (component × 32767) |
| 19 | 1 | hold jaw weight × 255 |

Release is 5 bytes (op + view ID). Send: on take, on release, to a peer when it joins the
roster while a carry is active, and a refresh every 3 s while carrying (about 0.3 messages/s,
negligible next to the face stream). Receiver drops a carry not refreshed for 8 s.

Receiver (`MouthSync.Tick`, in `Core.OnLateUpdate` after `_swaps.Tick`), per sending actor:

1. Resolve that actor's active `AvatarSwapper` and its `Muzzle`. None (they are vanilla on this
   client, or their avatar has no muzzle): do nothing; the prop's own network stream shows it
   near their head.
2. `prop = Prop.Find(viewID)`; not alive, or `prop.state != Dropped`, or the prop is now ours:
   stop pinning (keep the entry until release or timeout so a transient miss recovers).
3. Validate the sender: the prop's `Owner.ActorNumber` must equal the sender. Otherwise ignore.
   One player must not be able to pin another player's held weapon to their own face.
4. `prop.transform.SetPositionAndRotation(...)` from that avatar's muzzle and the message's
   relative pose, every LateUpdate. Do not touch the rigidbody or ownership on a receiver.
5. Set `driver.JawHold` on that avatar's `FaceDriver`; clear it on release or timeout.
6. On release or timeout, blend from the pinned pose back to the network pose over 0.15 s (keep
   lerping toward the transform the game writes) to hide the hand-back.

`ModGate.ActiveChanged(false)`: clear all remote carries and the local one.

### 6.7 StayPutVR interplay (Phase 3)

A bite on an item is also a jaw close near a friend. Expose
`public static bool MouthBusy` (true while `Armed` with a candidate, `Latched`, or `Carrying`,
and for 0.5 s after) on a public CustomAvatars type. In `StayPutVR/Bite/BiteSense.Tick`, skip
the chomp when it is true, read by reflection exactly as `FaceLink` reads `FaceState`, so
StayPutVR still builds and runs without CustomAvatars. Bump StayPutVR's version and changelog.

## 7. Phases

### Phase 0: recon build (one play session, no jaw logic)

Purpose: settle the UNVERIFIED items before the state machine is written. Behind a config flag
`MouthRecon` (default false) plus one hotkey (see `Hotkeys.cs` for free keys):

- Hotkey pins the nearest dropped, owned prop within 1.5 m to the muzzle for 15 s using exactly
  the carry code in 6.4 (kinematic, LateUpdate write, the four prefixes), then releases it with
  muzzle velocity.
- Log on `Prop.Drop` / `Prop.PickUp` for local hands: prop type, `state`, `rb.isKinematic`,
  `rb.velocity`, `autoHolster`, `canAutoHolster`, `holster`, `attachedTo`, and one frame later
  the same again.
- Log once per pin if `isKinematic` was found false in LateUpdate (the game rewrote it).
- Log the `MuzzleProbe` result line.

Questions to answer from the session, each with a named log line or an observation:

1. Does the game rewrite `isKinematic` on a dropped prop? (If yes: prefix `UpdatePhysics` for
   the carried prop, or drive with `rb.MovePosition`.)
2. Does a pinned loadout weapon stay in the mouth past the 1.5 s auto-holster, and what happens
   on release?
3. Does the pinned prop push the player's body or block movement?
4. Can a hand grab it out of the mouth normally? Can a second player? Does force grab work?
5. Does a pinned blade damage enemies it touches? Decide: keep as a feature, or mark the prop
   harmless while carried.
6. Does a pinned open potion drink or pour?
7. What does a second modded client see with no pinning (the prop's own stream): how far does
   it trail the head? What does it look like after pinning is added in Phase 2?
8. Is the item's position at the bottom of the wearer's own view acceptable, and does it clip
   the camera's near plane?
9. With grip held, does the hand immediately re-grab a prop released by
   `VRControllerProps.Release(root, 0.5f)`? (Decides whether `bite` mode is viable.)

### Phase 1: local carry

`MuzzleProbe`, the state machine, the carry, the jaw floor, config entries, logging. Works
alone/offline and in a gated room without peers seeing the pin yet. One log line per
transition with the numbers that drove it, for tuning:
`mouth: armed (jaw 0.41, hand 0.22 m/s, Dagger)`, `mouth: latched (jaw 0.12)`,
`mouth: took Dagger (thickness 0.021, hold 0.58)`, `mouth: released (jaw 0.61 for 0.20 s, 1.3 m/s)`,
`mouth: ended (picked up by left hand)`.

### Phase 2: networking

`MouthSync`, caps bit, remote pinning and remote jaw floor, late-join resend, gate teardown.

### Phase 3: polish

StayPutVR `MouthBusy`; `<avatar>.overrides.json` `muzzle` block; overlay line in `Overlay.cs`
(state, jaw, hold value); optional `Jaw` bone rotation for items thicker than the blendshape
gap; optional haptic tick on latch and on take; README, CHANGELOG, `release/README.txt`,
`docs/GAME-INTERNALS.md` (add the Prop/PropRoot facts from section 3).

## 8. Versioning and housekeeping

- CustomAvatars 0.42.23 → **0.43.0** (new wire message and caps bit; everyone needs the same
  build, which the gate's build hash already enforces). Version lives in `Core.cs` (two
  places) and `CustomAvatars.csproj`; the root `README.md` table also lists it.
- Changelog: CustomAvatars has no changelog of its own; add the entry to the root `CHANGELOG.md`
  in the style of the existing ones.
- `src/release.py` builds releases; check whether it lists files explicitly.
- Commits use the repo owner's identity and carry no AI attribution (`CLAUDE.md`).

## 9. Test plan (in game)

Solo:

1. Muzzle log line matches section 4 for the Rex avatar.
2. Hold a dagger at the muzzle, open, close: jaw visibly clamps (latched). Let go: it stays, no
   jump. Walk, turn, look up and down: it follows the muzzle rigidly.
3. Open wide: it drops. Flick the head and open: it is tossed, no faster than the cap.
4. Carry, then grab it with a hand: normal grab, carry ends, jaw relaxes.
5. Swing and throw weapons past the face with the mouth open and closing: never latches.
6. Drink a potion normally with the mouth moving: never taken unless released at the mouth.
7. Talk while carrying: it stays (tune `MouthJawRelease` / dwell if not).
8. Thin item, thick item: jaw opening differs and roughly fits; a too-thick item clamps at full.
9. Loadout weapon: stays in the mouth past 1.5 s; on drop it returns to its holster as vanilla.
10. Die, ragdoll, change scene, take the avatar off, toggle the gate, all while carrying: the
    prop ends up an ordinary dropped prop, non-kinematic, grabbable.
11. `GripToggle` on: the flow still works with a second grip press as the release.

Two modded players:

12. Friend sees the item rigid in the mouth with the jaw held open, not trailing.
13. Friend takes it from the mouth by hand: transfers cleanly, wearer's carry ends.
14. Friend joins mid-carry: sees it pinned within 3 s.
15. Wearer disconnects mid-carry: the prop does not stay frozen at a face (8 s timeout).
16. With StayPutVR on both: biting an item next to the friend sends no bite.

## 10. Open decisions for the owner

- `release` or `bite` as the default take mode (plan defaults to `release`; Phase 0 question 9
  decides whether `bite` is even viable).
- Whether a carried blade should be able to hurt enemies.
- Whether face tracking dropping out should drop the item (`MouthStaleSeconds`, default no).
- Items thicker than the jaw gap: clip (default), refuse, or use the `Jaw` bone.
