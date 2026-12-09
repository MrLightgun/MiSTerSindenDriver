# MiSTerSindenDriver

This repository contains all the necessary files to enable the Sinden Lightgun functionality on the MiSTer platform.

This guide is intended for individuals with technical expertise until we refine the details and provide more comprehensive scripts, documentation, and additional resources.

The driver was updated on 9th December 2026 to no longer require a custom linux kernel and works fully with mainline MiSTer.  Due to some pretty big changes there is an increased risk of issues.  If you experience issues please contact Sinden support and let me know so I can do my best to fix quickly.

## What is the Sinden Lightgun?

The Sinden Lightgun is a lightgun controller compatible with modern LCD displays. Unlike other lightguns, the Sinden Lightgun works by processing the data from a video camera onboard the gun. This allows it to work without needing to attach any external IR emitters or other devices to your display. However, processing the camera data into a gun tracking position requires specialized software and a good amount of processing power.

The Sinden Lightgun performs its video crunching on the target computer device. This initially looked like it would not be possible to run on the MiSTer as the onboard ARM CPU (800Mhz) is quite underpowered and the Linux operating system is barebones. However, I have spent a lot of time developing a low-resource driver that can comfortably run on the MiSTer and also removed many required components so it can run on the streamlined Linux OS.

## The MiSTer Sinden Driver

The driver offers three modes: low resource, medium resource, and normal. When running in low resource mode, the driver only processes video when the trigger is pulled, resulting in high efficiency with only 4% CPU core usage. This mode works well for most 16-bit and under games that have a slow screen flash. Even games like T2 on the Genesis, which require continuous cursor movement, can be played by simply holding down the trigger.

For slightly better lightgun performance, the default (medium resource) mode continuously crunches video, providing ready coordinates when the trigger is pulled. This mode has a larger footprint but still doesn't interfere with MiSTer processing. It doesn't crunch every video frame to save resources.

Running the driver without the low resource and medium resource flags is considered normal mode, which consumes more resources than medium, and is generally fine but may potentially affect games like PSX that also rely on the ARM CPU.

I recommend starting with medium resource (default) mode, but you can switch to low resource if needed. Overclocking may improve performance, but it is not required and hasn't been tested yet.

Expect further improvements to the driver in the future.

## Prerequisites

> **Note:** For reference my setup is a MiSTer Multisystem games console as seen here: [MiSTer Multisystem games console](https://www.rmcretro.com/videos/a-very-first-look-at-the-mister-multisystem-games-console-vDIz8WY6zLE).

Having a joypad and a keyboard connected to your MiSTer is recommended during the configuration process, as well as the Sinden Lightgun.

Your Sinden Lightgun needs v1.09 or higher firmware.  Any Sinden Lightgun purchased in the last few years should have compatible firmware already.  Additionally it needs joystick hardware mode enabled, if not, the first time you will run on the MiSTer the application will enable this BUT you will then need to physically disconnect the Sinden Lightgun, reconnect it, and reboot the MiSTer. 

To update the firmware, check the current firmware version or enable joystick hardware mode, follow these steps:

1. On Windows, download the latest Windows software from www.sindenlightgun.com.
1. Connect your lightgun to your PC.
1. Open the Sinden software.
1. The Sinden software will try to autodetect your lightgun on load; when it has finished, click "stop".
1. Go to the firmware update tab.
1. Select your lightgun from the list on the left.
1. Update the Lightgun with the latest firmware.
1. Restart the Sinden software.
1. Select the lightgun on the firmware update tab.
1. Select "enable joystick mode" and click OK on the prompts.
1. Disconnect the Sinden from the PC and connect it back to the MiSTer.

Your MiSTer needs to be connected to the internet; with ethernet, it is the simplest way.

We recommend using a fresh SD card.

This guide assumes the user has set up a MiSTer before and can get MiSTer working. If you haven't done this yet, we recommend using MrFusion and following some guides to get a general idea of how everything works before following this guide.

## MiSTer Setup

The Sinden driver and installation scripts should work on all standard MiSTer setups, however the following configuration has been tested and confirmed to work:

1. Install MiSTer using [MrFusion 2.9](https://github.com/MiSTer-devel/mr-fusion/releases/tag/v2.9). Any version should work, but 2.9, 2.7 and 2.10 have been tested.  Other MiSTer setups should work as long as on the latest version of the MiSTer files.
1. Ensure your MiSTer is connected to the internet.
1. Update your MiSTer to the latest version. If using MrFusion:
   - Go to Scripts on the main menu and select "Update". This will add all the cores you need for non-lightgun gaming and includes the folders to put your ROMs. This can take a while (around 10 mins). Once the process is complete, reboot your MiSTer.

There are three options to install the `Install_SindenLightgunDriver.sh` script:

## Installing the Sinden Lightgun driver, cores and configs

### Option 1: Copy the Script to the SD Card

1. Download the `Install_SindenLightgunDriver.sh` script from the repository to your computer.
1. Copy the `Install_SindenLightgunDriver.sh` script to the `Scripts` folder at the root of your MiSTer SD card.

### Option 2: Use keyboard on the console

Connect keyboard to the MiSTer, you can load the console on the device by pressing F9 on the keyboard.
1. The username is `root` and the password is `1` on MiSTer mainline.
1. Navigate to the `Scripts` directory:
   ```shell
   cd /media/fat/Scripts
   ```
1. Download the `Install_SindenLightgunDriver.sh` script directly to your MiSTer using `wget`:
   ```shell
   wget https://raw.githubusercontent.com/MrLightgun/MiSTerSindenDriver/main/Install_SindenLightgunDriver.sh
   ```
### Option 3: Download the Script Over SSH

1. Find out your MiSTer IP address (Available on the main settings menu) and note it down.
1. Connect to the MiSTer device over SSH (Using putty or your SSH client of choice).
1. The username is `root` and the password is `1` on MiSTer mainline.
1. Navigate to the `Scripts` directory:
   ```shell
   cd /media/fat/Scripts
   ```
1. Download the `Install_SindenLightgunDriver.sh` script directly to your MiSTer using `wget`:
   ```shell
   wget https://raw.githubusercontent.com/MrLightgun/MiSTerSindenDriver/main/Install_SindenLightgunDriver.sh
   ```

### Execute the Installation Script

1. From the MiSTer main menu, go to Scripts and select `Install_SindenLightgunDriver.sh`. This will execute the script and install the necessary files.
1. Reboot MiSTer after the script has successfully completed.

## Updating to the Latest Version (if previously installed)

To update your existing MiSTerSindenDriver setup to the latest version, follow these steps:

1. Ensure your MiSTer is connected to the internet.
1. From the MiSTer main menu, go to `Scripts`.
1. Navigate to `/media/fat/Scripts/Sinden/MiSTerSindenDriver-main`.
1. Select `Install_SindenLightgunDriver.sh` and execute it. This script will download the latest files and re-run the installation, ensuring your setup is up-to-date.
1. Reboot MiSTer after the script has successfully completed.

## Uninstallation

To remove the Sinden Lightgun driver and associated files from your MiSTer setup, follow these steps:

1. Ensure your MiSTer is powered on and connected to the internet.
1. From the MiSTer main menu, go to `Scripts`.
1. Navigate to `/media/fat/Scripts/Sinden/MiSTerSindenDriver-main`.
1. Select `Uninstall_SindenLightgunDriver.sh` and execute it.
1. Reboot MiSTer after the script has successfully completed.

## Usage

There are multiple steps for getting lightguns to work in MiSTer, make sure to follow the steps in order:

### 1. Auto-running the lightgun driver on boot

The latest versions of this installation now auto run the driver on boot using default/medium resources.  You can change this by editing:
'/media/fat/linux/user-startup.sh'

You can change the level of resources it uses or disable the auto start by editing the file.  If you want to change resources you can select SindenLightgunStop.sh in the scripts on the main menu and then select one of the start commands with your desired resources level.

### 2. Manually Run the lightgun driver

Assuming you have disabled the auto run.

Go to scripts on the MiSTer main menu, navigate to `/media/fat/Scripts` and select `SindenLightgunStart_Default.sh`. Click a button on your gamepad after it has started up.

Or, if you prefer to run it manually from the shell console, use the following commands:

- For medium resource:

   ```shell
   /media/fat/Scripts/SindenLightgunStart_Default.sh
   ```

- For low resource:

   ```shell
   /media/fat/Scripts/SindenLightgunStart_LowResource.sh
   ```

- For max resource:

   ```shell
   /media/fat/Scripts/SindenLightgunStart_MaxResource.sh
   ```
   
### 3. Test the lightgun in a core

1. Add NES Duck Hunt to your MiSTer.
1. Load the `NES_Sinden` or `NES_Lightgun` core

    >**Important**: The MiSTer loads the first joystick used in a core as Player1. When you first load a core, make sure to use the dpad on the lightgun first. If you use your gamepad first, then the lightgun will become player 2, which can cause problems. For example, the settings don't save correctly in the NES core and in PS1 you can't play Time Crisis because it wants a Player1 lightgun, but Player1 is assigned to the gamepad.

1. Load Duck Hunt in the core.

1. **Optional if you want to change your buttons. Initial configuration is handled by the script:**  Open the MiSTer menu; under System, find `Define NES buttons`, assign these buttons to the lightgun: A to front left, B to back left, Select to back right, Start to front right. Use the spacebar to skip the rest. Assign the Zapper/Vaus Btn to the lightgun trigger while pointing at the screen, you may need to trigger twice if you have just loaded the driver. Use space bar to skip the rest. Answer No to the question, then "Save Settings."

1. Optional, change the core-specific lightgun settings:

In the NES do Input Options:

- Peripheral: Change to Zapper(Joy1) or maybe Zapper(Joy2) if the other doesn't work, might depend on USB order of joypad (if you have) and lightgun.
- Zapper Trigger: Change to Joystick. Remember to use the lightgun dpad as soon as you load the core so it gets assigned to Player 1.
- Turn the Crosshair on or off.

>**Tip:** If your border is not showing clearly because the edges are cut off, change the video settings in the core. It probably changes depending on your resolution and display, but I find setting scale to "Wider HV-Integer" helps in most cases. Having black around the outside of the white border helps lightgun performance anyway.

>**Tip:** I find if the lightgun is not the Player1 joystick, the part where you do "Define NES buttons" doesn't save for me when I reload the core.

Duck hunt should now be working with the Sinden Lightgun.

## Supported Cores

So far these are the working cores with a couple of highlights:

| Core                | Game                                    |
|---------------------|-----------------------------------------|
| NES_Sinden          | Duck Hunt                               |
| PSX_Sinden          | Time Crisis, Point Blank                |
| Saturn_MiSTer_Sinden| House Of The Dead, Virtua Cop 1 and 2   |
| Genesis_Sinden      | Terminator 2 The Arcade Game            |
| SNES_Sinden         | Battle Clash                            |
| MegaCD_Sinden      | Mad Dog McCree                          |
| MegaDrive_Sinden   | Terminator 2 The Arcade Game            |
| SMS_Sinden        | Gangster Town                           |
| Atari7800_Sinden  | Alien Brigade, Crossbow?               |
| InputTest_Sinden    | Testing                                 |

### NES_Sinden

https://github.com/MrLightgun/NES_MiSTer

NES settings are detailed further up in the guide as NES is used as the example core.

### PSX_Sinden

https://github.com/MrLightgun/PSX_MiSTer

>**Note:** Some of these steps have been done by the setup script.

Remember to use the lightgun dpad when you first load the core.

The PSX is a slightly more demanding core, and when reading sounds and video of the CD, you can see slowdown if the lightgun driver is using too many resources, so I recommend running the driver with the `medium resource` option for most scenarios. If you do see slowdown, then you can try the `low resource` option.

- Set Player1 to Guncon or Justifier depending on what the original lightgun support was.
- Define the buttons using the lightgun. The input ones are "Gun shoot," which needs to be the trigger, "Gun B" which is good for the rear left side button, and "Gun A" as the front left side button. I don't think the others are required.

If you tweak the "Fixed HBlank" setting, then you can normally get the game window to perfectly match the white border, which helps accuracy.

I've only noticed this in Point Blank 2, but on the menu, there is a bit where you shoot the arcade option. The game actually shoots where the gun last was; basically, the game is updating the lightgun position all the time on this screen. So if using the low resource driver, you shoot arcade, the bullet shows on arcade, but it selects the center option instead where the gun was located on the previous shot. To avoid this, when it is loading the screen, hold the trigger, and when the options appear, you can point towards arcade and it will highlight, then you can shoot it. After writing this, I have a hazy memory that something similar might happen in Area51, but not sure as my ROM is not currently working on the MiSTer.

#### 2 Players

The 2nd player does work. When you load the PSX core, remember to do dpad on Lightgun1, then dpad on Lightgun2. Point Blank is a good game for testing 2 Player. You need to set Player1 and Player2 to GunCon. If you add a new lightgun, probably best to do a hard reboot. You also need to define buttons for the 2nd Lightgun. As 2 players use more resources and Point Blank does a lot of reading off the CD, this is probably a good example where you need to use the low resource lightgun driver option.

>**Tip:** Remember to add a PS1 BIOS for the PS1 core.

### Saturn_MiSTer_Sinden

https://github.com/MrLightgun/Saturn_MiSTer_Sinden

Added on 1st April 2025, thanks to terminator2k2.  I have tested the normal (non dual ram) core that worked well for me with Virtua Cop 2 and House Of The Dead.  You need to assign the gun actions in the core.  "A" button is the trigger.  You need to assign A/B/C/Start.  Remember to calibrate the lightgun in the game.  When I did that, everything lined up great.  The dual ram core didn't work for me, I assume my memory is not compatible or there is something I missed, but hopefully it works fine for other people who already have that core working.

I have not yet tested 2 player.

Remember to use the lightgun first when you load the core not a controller.

### Genesis_Sinden

https://github.com/MrLightgun/Genesis_MiSTer

>**Note:** Some of these steps have been done by the setup script.

I found I could only get Terminator 2 to work when I also had a joypad connected to the MiSTer.

Make sure to use the lightgun dpad when you first load the core, then use the gamepad dpad so it becomes Player2, which seems to be required.

When assigning lightgun controls to the core, A button is a trigger, so assign A to the trigger. B and C to the left side buttons and Start and Select to the right side buttons. The rest of the buttons do not seem to be used.

On the input settings, set:

- Swap Joysticks: Yes
- Gun Control: Joy1
- Gun Fire: Joy
- Cross: Small but remember to turn off once everything is set up.

### MegaDrive_Sinden

https://github.com/MrLightgun/MegaDrive_MiSTer

Core with Sinden border just added, initial testing seems to show the crosshair doesn't match game aiming as accurately as the Genesis_Sinden core. Maybe MiSTer lightgun calibration option will fix this? Core supports Mastersystem, although haven't proven lightgun to work with this yet.

Settings are likely to be:

- Make sure to use the lightgun dpad when you first load the core, then use the gamepad dpad so it becomes Player2, which seems to be required.
- When assigning lightgun controls to the core, A button is a trigger, so assign A to the trigger. B and C to the left side buttons and Start and Select to the right side buttons. The rest of the buttons do not seem to be used.
- On the input settings, set:
  - Swap Joysticks: Yes
  - Gun Control: Joy1
  - Gun Fire: Joy
  - Cross: Small but remember to turn off once everything is set up.

### MegaCD_Sinden

https://github.com/MrLightgun/MegaCD_MiSTer

Core with Sinden border just added, now working with the updated MiSTer binary.

Mad Dog McCree working, Justifier works so much better than Menacer.

Settings are likely to be:

- Make sure to use the lightgun dpad when you first load the core, then use the gamepad dpad so it becomes Player2, which seems to be required.
- When assigning lightgun controls to the core, A button is a trigger, so assign A to the trigger. B and C to the left side buttons and Start and Select to the right side buttons. The rest of the buttons do not seem to be used.
- On the input settings, set:
  - Swap Joysticks: Yes
  - Gun Control: Joy1
  - Gun Fire: Joy
  - Cross: Small but remember to turn off once everything is set up.

### SNES_Sinden

https://github.com/MrLightgun/SNES_MiSTer

>**Note:** Some of these steps have been done by the setup script.

Same as all the above, remember there was Superscope and Justifier too. Remember to assign turbo to the lightgun properly as a lot of games need it. Some games like Terminator 2 have a superscope button as a trigger for some strange reason, so you may want to switch it, but I prefer the Genesis version anyway.

On the input settings, set:

- Swap Joysticks: No
- Super Scope: Joy1
- Super Scope Btn: Joy
- Gun Type: Super Scope (or justifier, as required)

### SMS_Sinden

https://github.com/MrLightgun/SMS_MiSTer

Input:

- Swap Joysticks: No
- Gun Control: Joy1
- Gun Port: Port1

### Atari7800_Sinden

https://github.com/MrLightgun/Atari7800_MiSTer

Peripherals:

- Swap Joysticks: No
- Port1 Input: Lightgun
- Gun Control: Joy1
- Gun Fire: Joy

### InputTest_Sinden

https://github.com/MrLightgun/InputTest_MiSTer

Source code not built and tested, but the existing built core is confirmed to work.

## Other Cores and Future Development

If there is a new core with generic lightgun support, to add the Sinden border you can do it with simple config changes to sys/ascal.vhd.  Please see the githubs for other cores referenced on this page.

## Lightgun Settings and Recoil

Recoil should work by holding down "up" on the Dpad for 5 seconds. This should toggle between Off/Single Shot/Automatic. To change Sinden Lightgun settings, you can run:

```bash
nano /media/fat/Scripts/Sinden/MiSTerSindenDriver-main/LightgunDriver/LightgunMono.exe.config
```

To save: ctrl+o
To exit: ctrl+x

Recommend beginners only change lightgun camera exposure, brightness, and contrast.  If using a projector or CRT recommend increasing the exposure.  The default is likely to be 78, so would recommend trying 156 or 312, leave blank to return to the default.

## Sinden Lightgun Calibration

Load a core (suggest NES_Sinden), enable crosshair, then in game, hold down dpad left for a few seconds on the Sinden Lightgun, till the crosshair goes to the centre of the screen.  Carefully shoot the crosshair with as much accuracy as you can.  Then the lightgun should be nicely calibrated.

You shouldn't need to use the MiSTer lightgun calibration tool.

## Known Issues

An conflict with TapTo was identified due to TapTo and Sinden Lightgun both using serial ports.  The author of TapTo, Wizzo has kindly added an exclusion so that TapTo no longer polls a serial port if it is a Sinden Lightgun in the latest version.  I'm not sure how long this will take to fully propogate to if you have an issue with the lightgun driver not starting properly and have TapTo installed, it would be worth disabling TapTo to make sure that isn't the conflict.  This is probably more likely to affect people that download complete SD cards.  If it is the cause then please download the latest version of TapTo.  Sinden Lightgun firmware has also since been updated and should prevent this issue too.  

If you find that the lightgun is only moving on the X-axis, this is probably because you have updated the MiSTer binary after installing the Sinden driver.  To fix, re-run Setup_SindenLightgunDriver.sh, you can find this in the Sinden folder within Scripts.  You may need to manually reboot afterwards.

## MiSTer updates breaking

Users should now be able to do update all on their MiSTer without any risks of the Sinden Lightgun functionality stopping.

### Replaced the camera module? The Sinden software won't let you set the new ID

(This shouldn't happen but if it does, a work around is below).

The gun stores the name of the camera it expects (e.g. `SindenCamA`) in its own
memory. Fit a replacement module with a different name (e.g. `SindenCamC`) and
the Windows/Linux software reports:

> *Cannot find the camera SindenCamA which the lightgun is looking for. This
> can mean that either the camera module has been swapped... please update the
> camera ID on the firmware tab*

and then refuses to let you reach the firmware tab - it auto-starts the gun on
load, fails because the camera name doesn't match, and loops that dialog.
Start/Stop stay greyed out, so the documented fix is unreachable through the
GUI.

If you hit this, the camera name can be read and written directly over the
gun's serial port instead. The protocol is a fixed 7-byte frame
`AA cmd p1 p2 p3 p4 BB` at 115200 baud:

```
102  CAMERA_NAME_READ   -> 15 ASCII bytes, space padded
103  CAMERA_NAME_WRITE  -> AA 67 00 <index> 00 <ascii> BB, one character per frame
```

```python
import serial
s = serial.Serial("/dev/ttyACM0", 115200, timeout=1.5)   # COM5 on Windows
s.write(bytes([0xAA, 103, 0, 9, 0, ord("C"), 0xBB]))      # write index 9 = 'C'
s.write(bytes([0xAA, 102, 0, 0, 0, 0, 0xBB]))             # read back
print(s.read(15))                                         # -> b'SindenCamC     '
```

Stop the Sinden software and any running driver first, or the port returns
`EBUSY`. This is unrelated to the X-axis-only kernel issue above - that one is
a kernel mismatch and affects a freshly-updated MiSTer regardless of the
camera; this one is specific to a changed camera module and the symptom is a
software dialog loop, not a tracking fault.

`Tools/gun_serial.py` wraps the above - run it with `--set-camera SindenCamC`
to do the whole thing in one step, including the read-back check.

### Jittery or pinned tracking after fitting a replacement camera module

A replacement module is not necessarily as bright as the one it replaced, and
border detection is a flat colour match against `ColourMatchRGB` (default
`255,255,255`) within `ColourMatchRange` (default `220`, in
`LightgunMono.exe.config`). `ColourMatchRange` is a per-channel tolerance, so
at the stock `220` **any pixel with all channels >= 35 counts as white**. With
a brighter module that can be over half of a 320x240 frame, which makes the
border impossible to isolate - the driver falls back to its no-lock sentinel
(`X=32767,Y=32767`) continuously. This can look exactly like dead hardware: no
tracking, a cursor pinned to one corner, or one axis stuck while the other
works.

If tracking got worse after a camera swap, lower `ColourMatchRange` until only
genuinely white pixels match - `60` fully resolved this on one affected unit,
taking it from no position lock to a 100% lock rate. Enabling
`MatchOnlyWherePointing` afterwards constrains matching to near the gun's
current position, which further suppresses the occasional bad frame that
still gets through at a tight range, and costs less CPU:

| | `ColourMatchRange=220` (stock) | `=60` + `MatchOnlyWherePointing=1` |
|---|---|---|
| position stdev (% of screen), holding still | 5.5-6.7% | 2-4% |
| samples >3000/32767 from median | 3.3% | ~1% |
| driver CPU | 69% | 49% |

To measure this on your own setup rather than judging by eye, set
`ConsoleOutputVerbose0to2` to `2` and watch the `X=,Y=` lines the driver
prints.

`Tools/camtest.py`, run on the MiSTer itself with the driver stopped, tells you
in a few seconds whether the camera is streaming at all - it talks to V4L2
directly, bypassing the Sinden driver entirely, which is useful for ruling the
camera in or out before chasing a driver-side setting:

```shell
/media/fat/Scripts/SindenLightgunStop.sh
python3 Tools/camtest.py /dev/video0
```

## Special Thanks

This project to add Sinden Lightgun support owes a huge debt of gratitude to Nolan Nicholson, who assisted with the development and setup, and Wiggy from the Sinden Lightgun Discord, who helped push to make it happen and assisted with the scripts and testing.  Additional thanks to Matt_RetroGamer from the Sinden Lightgun discord who helped make the scripts run so much better for easier installation.  Flandango from the MiSTerFPGA forum for helping to compile the updated MiSTer kernel with USB video support.  Lukabratzee for helping fix the profiles so the lightgun worked in the menus without needing to be manually configured.  Terminator2k2 for adding some additional cores.  Thanks to Alphanu1 for providing a video device library that no longer needed a custom linux kernel for the Sinden Lightgun to work.

## Note

If any script fails to be executable, check that the execution permission is set and perform a `chmod +x` on it if needed.
