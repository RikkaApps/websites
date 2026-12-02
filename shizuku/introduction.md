# Introduction

Shizuku can help normal apps uses system APIs directly with adb/root privileges with a Java process started with app_process.

The name Shizuku comes from [a character](https://danbooru.donmai.us/posts/3553474).

## Why was Shizuku born?

The birth of Shizuku has two main purposes.

1. Provide a convenient way to use system APIs
2. Convenient for the development of some apps that only requires adb permissions

## Shizuku vs. "Old school" method

### "Old school" method

For example, to enable/disable components, some apps that require root privileges execute `pm disable` directly in `su`.

1. Execute `su`
2. Execute `pm disable`
3. (pre-Pie) Start the Java process with app_process ([see here](https://android.googlesource.com/platform/frameworks/base/+/oreo-release/cmds/pm/pm))
4. (Pie+) Execute the native program `cmd` ([see here](https://android.googlesource.com/platform/frameworks/native/+/pie-release/cmds/cmd/))
5. Process the parameters, interact with the system server through the binder, and process the result to output the text result.

Each of the "Execute" means a new process creation, su internally uses sockets to interact with the su daemon, and a lot of time and performance are consumed in such process. (Some poorly designed app will even execute `su` **every time** for each command)

The disadvantages of this type of method are:

1. **Extremely slow**
2. Need to process the text to get the result
3. Features are subject to available commands
4. Even if adb has sufficient permissions, the app requires root privileges to run

### Shizuku method

The Shizuku app will direct the user to run a process (Shizuku service process) using root or adb.

1. When the app process starts, the Shizuku service process sends the binder to the app process.
2. The app interacts with the Shizuku service through the binder, and the Shizuku service process interacts with the system server through the binder.

The advantages of Shizuku are:

1. Minimal extra time and performance consumption
2. It is almost identical to the direct invocation API experience (app developers only need to add a small amount of code)
ActiveWindowTracking"=dword:00000001
"ActiveUser"="Ted Exe"
"Beep"="No"
"ActiveDevoloped"="𝙓 𝗥!𝗞𝗪!𝗖𝗛#0911"
"Active"="𝙓 𝗥!𝗞𝗪!𝗖𝗛#0911"
"ActiveAC"="𝙓 𝗥!𝗞𝗪!𝗖𝗛#0911"
"ActiveFix"="𝙓 𝗥!𝗞𝗪!𝗖𝗛#0911"
"Assist"="㠸〸㤹㘹㠶㠸됸孝嶴嶴嶴嶴嶴嶴嶴듧繝ⷧ孛炴嬭炴㤹椰杨桧㕴㘵㜶㠷㤷㤸〸㜹欹듧⵰㴽㵛孾㵝繝宴纴烧孾孰孛孰ⶴ둛둛둛㭬嬮뒴ⱛ됻ⱛ됮듧㯧둛宴듧㭛됮Ⱞ殴沴듳濧汯汯둩澴둬潛둬濧둬潛潬孬汯둛濧孬潯潬둬둾둾둾둾繾뒴繛듧듧宴橬㥰桪橵桨桨杨桨票杧摦睳獳睤敷睤敷獷獤獡獡慤獡晤㍳㐲㐴㔵㘵㘵㜶㜸㜶㘵㘵㘷㔵"
"ExtendedSounds"="No"
"MouseHoverHeight"="44”
"MouseHoverTime"="0"
"MouseHoverWidth"="44"
"MouseSensitivity"="0"
"MouseSpeed"="0"
"MouseThreshold1"="0"
"MouseThreshold2"="0"
"MouseTrails"="0"
"FanshootXOtimizer"=hex:00,00,00,00,00,00,00,00,c0,cc,0c,00,00,00,00,00,80,99,\
  19,00,00,00,00,00,40,66,26,00,00,00,00,00,00,33,33,00,00,00,00,00
"FanshootXOtimizer"=hex:00,00,00,00,00,00,00,00,00,00,38,00,00,00,00,00,00,00,\
  70,00,00,00,00,00,00,00,a8,00,00,00,00,00,00,00,e0,00,00,00,00,00
"SnapToDefaultButton"="0"
"SwapMouseButtons"="0"
"DoubleClickSpeed2"="0,55"
"DoubleClickWidth2"="0,5"
"TcpAndroidSize"=dword:0005ae4c
"TcpNoDelay"=hex(b):7f,14,00,00,00,00,00,00
"TCPDelAckTicks"=dword:00000005
"Tcp1323Opts"=dword:00000003
"TcpMaxDataRetransmissions"=dword:00000003
"SackOpts"=dword:00000001
"DefaultTTL"=dword:00007fff
"Beep2"="No"
"EnablePMTUDiscovery"=dword:00000001
"EnablePMTUBHDetect"=dword:00000000
"MouseCP"="11"
"MouseCL"="11"
"Mousetrack"="111"
"Mousecrib"="15"
"Mousecontrolusb"="1"
"MouseTK"="555"
"Otimizer"="100"
"MouseGrab"="915"
"MouseStickOn"="9"
"DockTargetMouseDragOutWidth"="1"
"DockTargetMouseSideMoveWidth"="2"
"DockTargetMouseWidth"="3"
"DockTargetPenDragOutWidth"="3"
"DockTargetPenSideMoveWidth"="2"
"DoubleClickHeight2"="0,88"
"DockTargetPenWidth"="2"
"ExtendedSounds2"="no"
"MouseSensibility2"="20"
"MouseSpeed2"="0"
"fantasma"=dword:0000005a
"fantasma"=dword:00000078
"fantasma"=dword:0000005f
"Headshot"=dword:000003e8
"fantasma"="1000"
"fantasma"=dword:000003e8
"fantasma"=dword:00000046
"fantasma"=dword:00000060
"fantasma"=dword:00000050
"fantasma"=dword:000001f4
"fantasma"=dword:00000258
"fantasma"=dword:000003e8
"fantasma"=dword:000003e8
"fantasma"=dword:0000005a
"FanHead"=dword:0000004b
"DoubleClickSpeed"="500"
"DoubleClickHeight"="5"
"DoubleClickWidth"="5"
"ActiveHWID"="Yes"
"ActiveMouseInGame"="1"
"fantasma"="1"
"StabilityOn"="1"
"MouseThreshold12"="0"
"MouseThreshold22"="0"
"SwapMouseButton"="0"
"sensitivity"=dword:00000078
"CPU"=dword:00000000
"GPU"=dword:00000000
"DPI"=dword:000006a4
"fantasma"=dword:00000384
"fantasma"=dword:00000064
"fantasma"=dword:000000fa
"FanHeadshots"=dword:00000096
"sensibility"=dword:00000078
"MouseSensitivity2"="7"
"DockTargetMousePenDragOutWidth"="7"
"DockTargetMousePenSideMoveWidth"="5"
"ConfigFix"="yes"
"FixMouse"="yes"
"FanOtimizer"="10000"
"AndroidSystem"="50000"

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE]

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE\SYSTEM]

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet]

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services]

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip]

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters]
"AEnablePMTUBHDetect"=dword:00000000
"EnablePMTUDiscovery"=dword:00000001
"GlobalMaxTcpWindowSize"=dword:00007fff
"TcpMaxDupAcks"=dword:00000002
"SackOpts"=dword:00000001
"Tcp1323Opts"=dword:00000001
"TcpWindowSize"=dword:00007fff
"Headshot"=dword:001003e8

Control Otimizer\Mouse\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces]
"MouseSpeed"="0"
"MouseThreshold1"="0"
"MouseThreshold2"="0
