# Hi, I’m Jens

I’m a software engineer in Speyer, Germany. I’ve spent the last 13 years
on automotive infotainment: first integrating a multimedia SDK into production
head units, more recently building Android Automotive and Embedded Linux
systems from board support up to the apps. Before that I worked on video
streaming for IP cameras.

In my own projects I enjoy taking an idea from a first prototype to a release
someone can install.

## Three projects to try

### [KritzelGuess](https://github.com/JensKSP/kritzelguess)

Can your phone recognize a cat before you finish the whiskers? I built this
Android game in Kotlin. It compares each sketch with 950 possible answers.
Recognition runs on the device with ONNX Runtime, so you can play offline.

[Get the APK](https://github.com/JensKSP/kritzelguess/releases/latest) ·
[See how recognition works](https://github.com/JensKSP/kritzelguess#how-recognition-works)

### [KWin Upscale](https://github.com/JensKSP/kwin-effect-upscale)

My KWin plugin lets a game render at 1440p while the KDE Plasma desktop stays
at 4K. In SuperTuxKart, the game rendered 835 instead of 492 frames per second
(+70 %).

[Try the alpha](https://jensksp.github.io/kwin-effect-upscale/) ·
[See the measurements](https://github.com/JensKSP/kwin-effect-upscale/blob/master/doc/game-testing.md#measured)

### [TransWarp GS Workbench](https://github.com/JensKSP/transwarp-gs-workbench)

Point an AI agent like Claude or Codex at this workbench, and it helps you find
and fix faults on a TransWarp GS, a 1989 accelerator card for the Apple IIgs.
Its MCP server gives the agent all 169 parts and 516 nets with probe points on
the board photos, and the workbench links to the ROM images and GAL equations.
So the agent can trace a fault down to the ROM code and the GAL logic, and tell
you where to connect the scope or logic analyzer. I built it with Codex and Claude Code.

[Open the workbench](https://twgs-workbench.koehler-speyer.de/) ·
[Connect your agent](https://github.com/JensKSP/transwarp-gs-workbench/blob/main/docs/manual.md#rest-api-and-mcp)

## More experiments

- [Missile Defense](https://github.com/JensKSP/missile-defense) lets you play
  an arcade game or compare scripted and learned agents in the same C++
  simulation.
- My [Netatalk](https://github.com/JensKSP/netatalk_classic_container) and
  [Samba](https://github.com/JensKSP/samba_classic_container) containers let
  a classic Mac and a DOS PC access files on a Synology NAS over an isolated
  network.

## Upstream contributions

- [Netatalk #176](https://github.com/Netatalk/netatalk/pull/176): fixed compile
  errors with legacy features enabled
- [netatalk-2.x #10](https://github.com/rdmark/netatalk-2.x/pull/10): fixed
  build problems and warnings on Alpine Linux
- [OpenSLP #6](https://github.com/openslp-org/openslp/pull/6): fixed parallel
  builds
- [LibreHardwareMonitor #1670](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/pull/1670):
  added partial support for the Gigabyte X670E AORUS XTREME

## Contact

[LinkedIn](https://www.linkedin.com/in/jens-koehler-speyer) ·
[XING](https://www.xing.com/profile/Jens_Koehler20)
