> # Content
>
> [[IMPORTANT] How to configure my system monitoring software?](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#important-how-to-configure-my-system-monitoring-software)
>
> - [For AIDA64 users](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#for-aida64-users)
>
> - [For HWiNFO users](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#for-hwinfo-users)
>
> [I'm a Windows 8/8.1 user. After installing Quanto and applying layout, I can't run Rainmeter anymore!](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#im-a-windows-881-user-after-installing-quanto-and-applying-layout-i-cant-run-rainmeter-anymore)
>
> [It appears blurry on my high-resolution screen.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#it-appears-blurry-on-my-high-resolution-screen)
>
> [I'm a Windows 10 user. When I enable the blur effect, dragging the window appears sluggish.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#im-a-windows-10-user-when-i-enable-the-blur-effect-dragging-the-window-appears-sluggish)
>
> [It slowed down my computer.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#it-slowed-down-my-computer)
>
> [Some widgets behave abnormally.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#some-widgets-behave-abnormally)
>
> [Datas are inaccurate.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#datas-are-inaccurate)
>
> [I accidentally set a Panel\Config to be Click Through, now I can't access it.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#i-accidentally-set-a-panelconfig-to-be-click-through-now-i-cant-access-it)
>
> [Media Control doesn't work with my media player.](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#media-control-doesnt-work-with-my-media-player)
>
> [[Advanced] What is a weather API key and why? How do I get my own one?](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#advanced-what-is-a-weather-api-key-and-why-how-do-i-get-my-own-one)
>
> - [About Error Code: 401](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#about-error-code-401)
> 
> - [About Error Code: 429](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#about-error-code-429)
> 
> - [How to get one?](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#how-to-get-one)

# [IMPORTANT] How to configure my system monitoring software?

## For AIDA64 users

Quanto natively supports AIDA64 as a system monitoring feature extension. Usually, you only need to operate in AIDA64. 

1. Open AIDA64, cilck "file" at menu and select "preferences".

2. Down "hardware monitoring" category at the left menu, select "external applications" page, check "enable writing sensor values to Registry" at right, and click "select all" at below.

3. Confirm all the dialog, and refresh Rainmeter. Ensure that AIDA64 is running in the background.

It should be noted that NOT ALL hardware is capable of displaying all extra information due to device differences.

### [Advanced] Objects can be displayed in the software, but not in Quanto. What should I do?

First, the data read by these skins comes from the registry. If the data shows errors, it is possible to read the registry key incorrectly. To correct them, modify them through the skin settings.

You can find this data in the registry. To view them, open the Registry Editor (Win+R -> Enter "regedit.exe") and go to `Computer\HKEY_CURRENT_USER\Software\FinalWire\AIDA64\SensorValues`.

This is a list of data for the AIDA64 sensor.

The key value name is interpreted as follows:

* Layer 1: "Label" or "Value". What we need is the latter.

* Layer 2: A single letter, such as P, S, T, or V, means power, state, temperature, or voltage, respectively.

* Layer 3: Short name for hardware.

* Layer 4: Serial number.

* (Layer 5: Suffix.)

Take "Value.VGPU1" as an example, its separation can be seen as:

|Value|V|GPU|1|
|-|-|-|-|
|Value|Voltage|Graphics card|1st|

It means the "Value" of the "V (voltage)" of the "1(st)" "GPU (graphics card)", the value of the voltage of the 1st graphics card.

Copy the name of the key value (note that it is the name and not its value), and then open the settings of the skin you want to modify. Select the object you want to fix, then paste, and press Enter to confirm.

## For HWiNFO users

HWiNFO is a free software for individuals that is more customizable and informative. Therefore, I personally recommend this software.

### Download and configure HWiNFO

1. Go to [HWiNFO Official Website](https://www.hwinfo.com/) to download the latest version of HWiNFO, no matter installer or portable executable file.

> If you are currently running a 64-bit system, please use the 64-bit version.

2. When you open it for the first time, a window like this may pop up. Check "Sensors-only", then click "Start".

<div align="center"><img width="500" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/4eee3a8f-4363-406d-8475-412d89fb0b20"></div>

3. You will open Sensors Status. Click "⚙️" below.

<div align="center"><img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/703dc479-8328-447d-b88b-fbace386ed1a"></div>

4. You will open Sensor Settings. Select "HWiNFO Gadget" at the top, and check "Enable reporting to Gadget" below.

<div align="center"><img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/b102bbfa-f975-4b0f-b2f3-51d719bf6569"></div>

5. If you need to make an entry available:
   
   1. Click this entry in the window.
   
   2. Check "Report value in Gadget". 
   
   3. **Once you've made all the entries you need available, you'll need to look at the list from the beginning and record the index of the enabled entries. This will facilitate subsequent setups.**

6. When you're done, click OK and let HWiNFO keep running in the background.

> In order to prevent HWiNFO from being turned off by mistake and to be able to turn on HWiNFO when booting, please open the Main Settings and then set them as shown in the image below.
>
> <div align="center"><img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/adac1eeb-4603-458c-bb44-72cd06536f4d"></div>


Here are the entries we need:

- Battery
   - Wear Level
   - Voltage
- CPU
   - Temperature
   - Clock
   - Voltage
   - Power
- Drive (Hard Disk)
   - Temperature
   - Read Rate
   - Write Rate
   - Remaining Life
- Cooling Fans
   - Rate
- GPU
   - Usage
   - Memory Usage
   - Temperature
   - Clock
   - Voltage
   - Power
- RAM
   - Temperature
   - Clock
   - Voltage

> We understand that the above terms may not correspond one-to-one, so please set them up according to your device. If you don't have some of the above entries, you can ignore them.

### Configure Quanto

1. You should download and [install](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons#for-users-tutorial) this add-on first:

||Name|Version|For Quanto|Description||
|-|-|-|-|-|-|
|<img width="32" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/6958ad7e-b513-4c42-96cc-79dd39bb605e">|HWiNFO Support|1.0.0|1.31.X|An alternative for detailed system monitoring.|[⬇️](https://github.com/SteveHsuDrawing/quanto/releases/download/1.31/HWiNFOSupport.7z)|

2. You will see "HWiNFO Support" appears in the window, click it.

3. Add "Configuration Entry" skin. Then you'll see a "⚙️" displayed at the top left of the screen, click it.

4. You will open the configuration file with the text editor you set. **Enter the *INDEX* corresponding to the above entry.** Then, **save it in *UTF-16 LE* or *ANSI* encoding.**

<div align="center"><img width="500" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/29db8a2e-8e19-4075-bbb8-7d0b12a9c2ff"></div>

### If you forget the index corresponding to these entries

You can still view them through Sensor Settings in HWiNFO.

<div align="center"><img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/3acbb4a9-6f5c-4f3c-9ac2-a040709274df"></div>

Or open Registry Editor and go to `Computer\HKEY_CURRENT_USER\Software\HWiNF064\VSB`. Follow these tips to query the index.

<div align="center"><img width="750" alt="19" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/08a80d65-2bb0-4704-9cfc-6731914165b2"></div>

# I'm a Windows 8/8.1 user. After installing Quanto and applying layout, I can't run Rainmeter anymore!

First of all, after applying the layout, about the reason why Rainmeter always crashes, we have already pinpointed out - **MediaPlayer plugins do not support Windows 8**, and all preset layouts come with a widget "Media Control", which may use this plugin.

You can go to `X:\Users\(Your username)\AppData\Roaming\Rainmeter\Plugins` to delete `MediaPlayer.dll`, then retry to run Rainmeter.

# It appears blurry on my high-resolution screen.

1. Find the executable program/shortcut of Rainmeter.

2. Right-click it, and select "properties".

3. Select "compatibility" page.

4.1. To Windows 10/11: click "change high DPI settings", check "override high DPI scaling behavior", and change "scaling performed by" to "application".

4.2. To Windows 7/8/8.1: check "Disable display scaling on high DPI settings".

5. Confirm all and restart Rainmeter process.

# I'm a Windows 10 user. When I enable the blur effect, dragging the window appears sluggish.

Try switching another `Type` for the blur effect, such as switching from `Acyric` to `Blur`, and turning off `Global Blur Effect`.

# It slowed down my computer.

By deactivating some skins, you can optimize the performance of your computer.

We would recommend avoiding using something high-occupancy, e.g. skins with web parser modules and visualizer.

# Some widgets behave abnormally.

Please try to refresh them, or restart Rainmeter process.

**To widgets with system monitoring:** Restart Perfmon.exe, then refresh the skin.

**To widgets with web parser modules:** Check your Internet connection and settings of the skin.

# Datas are inaccurate.

**About CPU usage:** You can modify the source through Skin Settings.

**About timing:** Due to problems with the Rainmeter mechanism, timing is not directly related to system time. So you shouldn't actually use the Rainmeter skin for accurate timing.

## About "Windows 8/8.10/10/11 'Computer Uptime' displays abnormally" issue

Due to its default "hybrid shutdown" (called "fast startup" in the system) mechanism, the computer does not shut down completely after performing "shutdown", but enters a "sleep" state. At this point, Rainmeter does not consider it a complete shutdown of the system, so it does not reset the time to zero.

# I accidentally set a Panel\Config to be Click Through, now I can't access it.

Press and hold Ctrl and right-click it, then uncheck that option.

# Media Control doesn't work with my media player.

First of all, you need to make sure you're using one of these players and that you set its setting correctly.

There are 3 plugins available:

|Plugin Name|Provider|Supported Players|Additional Conditions|Details|
|-|-|-|-|-|
|NowPlaying|Rainmeter|[View on Rainmeter Manual](https://docs.rainmeter.net/manual/measures/nowplaying/#playerlist)|-|[Rainmeter Manual](https://docs.rainmeter.net/manual/measures/nowplaying)|
|[MediaPlayer](https://github.com/i2002/RainmeterMediaPlayer)|i2002|Players which uses Windows API.|Windows 10 1809 or newer is required.|[Rainmeter Forum](https://forum.rainmeter.net/viewtopic.php?t=39164)
|[WebNowPlaying](https://github.com/keifufu/WebNowPlaying-Redux-Rainmeter)|tjhrulz|[View on refered repository](https://github.com/keifufu/WebNowPlaying-Redux#supported-websites)|[A browser extension](https://github.com/keifufu/WebNowPlaying-Redux#installing) is required.|[Rainmeter Forum](https://forum.rainmeter.net/viewtopic.php?t=26619)

# [Advanced] What is a weather API key and why? How do I get my own one?

Quanto uses **OpenWeatherMap** to receive weather informations, which requires a valid API key.

> **API key is everything you need to call for weather data**
>
> Please, use your API key in every API call you make. Our platform only processes the API requests with an API key included. The API keys linked to your account are used to take count of the calls you make to OpenWeather platform.
>
> -- [OpenWeatherMap](https://openweathermap.org/appid)

> Due to a bug, neither the code nor the message in the "Format error" message can be displayed.


## About Error Code: 401

This error may occur if you are using your own API key. It is important to note that having an API key **does not mean access to weather services**. You must [have a plan in at least one subscription](https://github.com/SteveHsuDrawing/quanto/wiki/Troubleshooting#3-subscribe-the-free-plan).

## About Error Code: 429

The API key used by Quanto is the free plan, which has a significant request limitation for public use, which causes the weather widget to be unavailable temporarily. At this point you need to get your own API key.

## How to get one?

### 1. Go to [OpenWeatherMap Website](https://openweathermap.org/) and sign in or create an account

If you don't have an account, click `Create an Account`.
   
> If you already have an account, enter your account number and password and click `Submit`, and skip to step 3.
   
<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/99f05390-ed98-4fd5-b64e-b72bd868cebb"></div>

### 2. Create a new account
   
Enter a username, a valid email address, and a valid password. When you're done, click `Create Account`.
   
> Due to space constraints, this image has been simplified. 
>
> Orange boxes indicate options that must be checked.

> Sometimes you may be asked to pass reCaptcha.

<div align="center"><img width="500" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/c43eee1d-8054-4fe3-9ca4-0ce0e4d0cef0"></div>

And then you will see this pop-up window. Select `Weather widget for web` as your purpose, and then click `Save`.

<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/af154d4d-cb04-4a61-868b-b3884f76fb5d"></div>

At the same time, you will receive an email. Click `Verify your email`, and under normal circumstances, the interface like Image 2 will be displayed.

<div align="center"><img height="270" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/65da18d2-948d-4fd9-9cb8-60600f3bed09"> <img height="270" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/7264f729-246d-4f72-8a79-ba4fc9fab71d"></div>

### 3. Subscribe the free plan

> If you're already subscribed to a plan, skip it.

For individuals, a free plan is enough to use. Click `API` at the top, then click `Subscribe` under the title "One Call API 3.0".

<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/173e6ad2-517a-499b-aa71-1638ce96d7f8"></div>

Or click `Billing plans`, then click `Subscribe` on the same line as `Base plan`.

<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/fdbf37eb-66f5-4dcf-869a-9257b71022ca"></div>

If you have never filled in your own billing information, this page will pop up. Please fill in the necessary information and click `Continue to payment`.

<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/61bb40af-fddd-4cc7-b1b0-05aa4d474769"></div>

Enter your card account to complete the transaction. Once completed, you will be redirected to this page, and if you see such a message, the subscription is successful.

> It takes some time for the subscription plan to take effect.

> In fact, this plan allows you to send 1000 requests in a day, but the excess will be charged at €0.12 per 100. So I personally recommend setting `Calls per day` to 1000.

<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/78ccbc3d-1b7b-471c-a2ee-86c6abaf6959"></div>

> After that, you can check your subscription here.

### 4. Get your API key

Click `API keys` to see your API key. Copy one of them.

<div align="center"><img width="750" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/991d1ecf-2b17-45aa-96e7-6254c0275d2a"></div>

> It is important to note that having an API key **does not mean access to weather services**. You must have a plan in at least one subscription.

### 5. Apply it

Open `Quanto Settings`, click `Region Settings`, then click `Click to Modify` on the same line as `API Key`. Just paste, and press `Enter`.

> If you going to use this API key for another skins, keep in mind that it would only work if the skins uses OpenWeatherMap as forecast provider.