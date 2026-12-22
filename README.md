# Clockwork Sinner

A heavy melee timing cue built into the **Sinner’s Sacrifice** sign in Deadlock.

**[Download pak02_dir.vpk](https://github.com/NyanDanKun/clockwork-sinner/releases/latest/download/pak02_dir.vpk)** · [Release notes and checksum](https://github.com/NyanDanKun/clockwork-sinner/releases/latest)

![A small fist crosses the brass frame above the lamps. Abrams winds up and lands a punch as the lights flash.](media/sinner.gif)

## How to read the sign

During the bonus round, watch the little fist move with the lamps. **Start holding heavy melee (V by default) when the center of the fist passes between the two brass pointers.** Keep holding through the swing. The punch should land as all the bulbs flash together.

Take a few steps back. A longer lunge takes more time, so the frame slides left to cue an earlier windup. Both the normal and fast lamp cycles are supported. You still aim and punch manually.

> **Practice use recommended.** The author tested the mod in the Atrium and reports that it also works in matches. Whether Valve permits this timing aid in matchmaking is unconfirmed.

## Install

1. Close Deadlock and [download the VPK](https://github.com/NyanDanKun/clockwork-sinner/releases/latest/download/pak02_dir.vpk). The GitHub source archives contain the documentation and preview only.
2. Import the VPK with your usual Deadlock mod manager. If your installation already loads `citadel/addons`, you can instead put the file in `Deadlock/game/citadel/addons/`.
3. If another mod uses `pak02_dir.vpk`, pick a free number such as `pak03_dir.vpk`. Keep just one copy of Clockwork Sinner. Other mods that replace the Sinner model or its ambient effect may conflict.

The VPK includes the modified machine model, textures, materials and effects. No companion app or overlay is required.

**To uninstall**, close the game and remove this mod through your manager or delete only the VPK you installed.

## Compatibility

- Playtested in the Atrium on client **6913**. Rebuilding against client **6916** produced a byte-for-byte identical VPK.
- Try standing still on level ground first. The cue estimates timing. You can still be out of reach, and movement, latency or game updates can change the result.
- If the cue feels early or late, [open an issue](https://github.com/NyanDanKun/clockwork-sinner/issues) with your client build, hero, approximate distance and lamp speed.

## Credits

**9DAN** designed and tested the mechanism and recorded the gameplay. **Valve** created Deadlock, the original machine, its animations and effects. **OpenAI Codex** assisted with the timing logic, procedural geometry, textures and materials.
