# Tested hardware
 
The add-on was developed on the reference build below, with a 16 mm lens. The same
solving engine has since been used under the sky with 50 mm and 135 mm Nikon lenses
and an Arducam camera. Other Pi-lomar builds should work: set `optics` and
`mount.steps_per_degree_*` in `config.json` to match.
 
## Reference build
 
| Part | Reference build |
|---|---|
| Computer | Raspberry Pi 5, 8 GB RAM, 64 GB microSD |
| Operating system | Raspberry Pi OS (Legacy, 64-bit), Debian Bookworm, Python 3.11 |
| Pi-lomar software | 1.3.0 ([Short-bus/pilomar](https://github.com/Short-bus/pilomar)) |
| Motor controller | Raspberry Pi Pico 2 running CircuitPython 10.3.2, following the [Pi-lomar TMC2209 + Pico 2 controller upgrade](https://www.instructables.com/Pi-lomar-TMC2209-Pico2-Motor-Controller-Upgrade/) |
| Controller board | Pi-lomar PCB 3.1.1, motor "Orientation" 1 on both axes |
| Motor drivers | 2 × BigTreeTech TMC2209 V1.3, 1/4 microstepping |
| Motors | 2 × StepperOnline 17HM19-2004S (0.9° per step) |
| Gearing | 60:1 worm, then 4:1 final drive (384,000 steps per turn) |
| Camera | Raspberry Pi HQ camera (IMX477), 16 mm C-mount lens at f/1.4 |
| Plate solver | astrometry.net 0.93 from apt, 2MASS index files 11–19 |
 
## Cameras
 
| Camera | Notes |
|---|---|
| Raspberry Pi HQ camera (IMX477) | Tested with the 16 mm and 50 mm lenses |
| Arducam 12.3MP IMX477 HQ camera for Raspberry Pi (with C-CS adapter and tripod mount) | Tested on a Pi 5 with the 135 mm lens, with its IR filter removed. Same sensor and picture size (4056 × 3040), but it needs the setting below |
 
The Arducam isn't detected automatically. In `/boot/firmware/config.txt`, change
`camera_auto_detect=1` to `0`, add the overlay under `[all]`, then reboot:
 
```
camera_auto_detect=0
 
[all]
dtoverlay=imx477
```
 
On a Pi 5 this is for the CAM/DISP 1 connector. For CAM/DISP 0 use
`dtoverlay=imx477,cam0`. `rpicam-hello --list-cameras` should then list `imx477`. If it
reports `failed to read chip id`, check that the ribbon cable is seated at both ends and
the right way round.
 
## Lenses
 
| Lens | Aperture | Measured field | Scale (4056 px wide) | Star index files |
|---|---|---|---|---|
| 16 mm C-mount | f/1.4 | 22.7° × 17.0° | 20.1″/px | 11–19 |
| Nikon AF Nikkor 50 mm f/1.8D | f/2.8 | 6.98° × 5.23° | 6.19″/px | 11–19 were enough |
| Nikon AI Nikkor 135 mm f/2.8 | f/2.8 | 2.67° × 2.00° | 2.37″/px | 11–19 are too coarse: add 4207–4210 |
 
* Both Nikon lenses use a Fotasy NK-C (Nikon F to C-mount) adapter.
* Both need their own lens cradle. The standard Pi-lomar cradle is for the 16 mm lens.
* With the 135 mm lens, 1 s pictures were too short to solve in star-poor parts of the sky.
 
The 50 mm and 135 mm lenses were tested with the version of this solver built into the
[Pi-lomar fork](https://github.com/jameskenney/pilomar) (`platesolve` and `webapp`
branches), not with the separate `pilomar-ps` program.
 
## Results: 16 mm, `pilomar-ps`
 
| Test | Result |
|---|---|
| Solver on synthetic sky (`selftest`) | Solves in 1.5–2.1 s; centre within 2–14″, rotation within 0.02° |
| Real night pictures | Solves in 2.2–5.6 s (4 s exposures, gain 16, town sky) |
| Centring | M15 0.33° → 0.078° in 2 pictures; M31 0.56° → 0.030° in 4; M45 0.71° → 0.043° in 3 |
| GOTO through Pi-lomar | Landed at 120.007° / 15.006° for a 120° / 15° target |
| Startup alignment | 3 of 6 points solved (low ones failed); 1.19° → 0.27° rms |
| Annotated pictures | Labelled Mirach, M31, M32, M110, NGC 147/185/272 on a real Andromeda picture |
| Stacking | 60 × 4 s DNGs plus 20 darks in DeepSkyStacker 6.2.2 |
| Backlash measurement and compensation | Tested in simulation |
 
## Results: Pi-lomar fork
 
| Test | 16 mm | 50 mm | 135 mm |
|---|---|---|---|
| Solve time on a Pi 5 | About 5 s | About 5 s | 4–5 s in star-rich fields |
| Centring | M31 to 0.049° in 5 pictures | M45 to 0.026° in 4; Double Cluster to 0.014° in 3 | M45 to 0.015°; M33 to 0.037° |
| Startup alignment | 6 of 6 solved, 0.39° rms | 6 of 6 solved, 0.70° rms | 3 of 6 solved, 0.24° rms (few points, so optimistic) |
| Gear slack, azimuth / altitude | 0.80° / 0.22° | 0.62° / 0.15° | 1.38° / 0.32° |
 
Plate-solve guiding (`webapp` branch), 135 mm:
 
* Horsehead, 600 × 10 s: 280 solves, none failed. The target stayed within a median of
  0.5′ of centre over 2 h 9 min.
* Rosette, 66 × 30 s, with tracking-speed correction: most frames had round stars.
 
If you test on a different build, please share `pilomar-ps report` in an
[issue](https://github.com/jameskenney/pilomar-platesolve/issues).