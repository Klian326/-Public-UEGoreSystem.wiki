# UEGoreSystem

<p align="center">
  <img src="https://user-images.githubusercontent.com/48155922/155427927-44c7d072-025f-4950-a8dd-6be5455e52bf.png" alt="UEGoreSystem" width="160">
</p>

**UEGoreSystem** V3 is a C++ Unreal Engine plugin for dismemberment, blood, and detached-limb physics. Add a component, fill a bone map, and call one function from your damage pipeline.

This wiki is the public documentation for the plugin. The plugin itself is distributed on the [Unreal Marketplace](https://www.unrealengine.com/marketplace/en-US/product/klian-s-gore-system-plugin).

| | |
|---|---|
| **Version** | V3 (Control Rig update 3.2) |
| **Engine** | Unreal Engine 4.27+ · Unreal Engine 5 |
| **Author** | [Klian](https://forums.unrealengine.com/u/klian) |

---

## Start here

1. Follow [Getting started](1.-Starting-with-the-Gore-System) on your character.
2. Fill [Gore Settings](2.-Fill-the-Data-Structure) (Body Map, AnimBP, FX).
3. Call **Apply Gore Damage** from your hit / trace.

If something does not look right, jump to [Troubleshooting](Troubleshooting).

---

## Guide

| Page | What it covers |
|---|---|
| [Getting started](1.-Starting-with-the-Gore-System) | Add the component, Init, Apply Gore Damage |
| [Gore Settings](2.-Fill-the-Data-Structure) | Every property on the component |
| [Sockets and decorations](2.1-About-custom-sockets-for-VFXs) | Deco sockets and `_spill` sockets |
| [Limb AnimBP](Limb-Animation-Blueprint) | Snapshot pose graph for detached limbs |
| [Auto dismemberment](3.-Auto-Dismemberment) | Whole-mesh detach without pre-cut pieces |
| [Control Rig and Lyra](4.-Procedural-Control-Rig) | Gore Update node and Lyra setup |
| [API reference](API-Reference) | Functions, structs, delegates from the V3 API |
| [Troubleshooting](Troubleshooting) | Common failures and how to fix them |
| [Updating to UE 4.27](How-to-update-the-old-system-(V2)-to-UE4.27) | Move a 4.26 Marketplace build to 4.27 |
| [Reviews and hot questions](Legacy-Reviews-and-Hot-Questions) | Marketplace reviews and archived answers |

---

## Videos

- [Setup playlist](https://www.youtube.com/playlist?list=PLqntlbsP-C3bT1Nj_DJbpNLSayAAMaNnG)
- [Quick auto-dismemberment (UE mannequin)](https://www.youtube.com/watch?v=RJLPfSE4qhk)
- [Auto-dismemberment (Mixamo / any skeleton)](https://youtu.be/Sef1XSLfpe4)
- [Decoration sockets (MetaHuman)](https://youtu.be/3_AuTNyB4vU)
- [Lyra demonstration](https://youtu.be/dzp6Wgqog10)
- [Lyra setup](https://www.youtube.com/watch?v=c1lXjXK351o)

---

## Support

- [Marketplace page](https://www.unrealengine.com/marketplace/en-US/product/klian-s-gore-system-plugin)
- [Unreal Forums — Klian](https://forums.unrealengine.com/u/klian/summary)

Older documentation written for engine versions before 4.27: https://bit.ly/3LUoHtS
