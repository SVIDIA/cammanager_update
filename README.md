# SVIDIA CamManager update channel

## SVIDIA Camera Manager 1.26.12.105
*Dec 30, 2026*

- several VCore8 (V8) NVRs can share one public name (*name*.svidia.net), each with its own port: at the first secure connection, Camera Manager now looks up the NVR by its name and port, so another NVR with the same name no longer causes a warning about a wrong NVR

## SVIDIA Camera Manager 1.26.12.104
*Dec 29, 2026*

- new secure login for VCore8 (V8) NVRs: the whole connection is encrypted, and Camera Manager checks that it is talking to the right NVR
- NVRs with version 8.0.2733 or later accept only the new login, so you need this version to connect to them
- every user chooses a new password once for each of these NVRs, with a code from the NVR's administrator: Camera Manager asks for it when you connect, or right-click the NVR, choose *Edit NVR* and press *New password with a code...*
- administrators make the codes on the *Enrollment* page of the NVR's web configuration, or with *New Code* on the *NVR Users* page in Camera Manager; each code is for one user, works once and is valid for 7 days
- the *NVR Info* page and the NVR's tooltip show whether a connection is secure
- if a different NVR ever answers at the address of a secure one, Camera Manager sends it nothing and asks you first
- fixed: the login to a legacy NVR could break off in rare cases
- legacy NVRs work as before; once a day, connecting to one can take about 3 seconds longer

## SVIDIA Camera Manager 1.26.7.101
*Oct 3, 2026*

- camera status on V8 NVRs (8.0.1521 and later) now updates live: a change shows within about a second instead of at the next refresh
- cameras that are still starting show as connecting (blue) instead of failed
- new icon for a camera that is switched on but has no video source configured (red camera with a yellow gear)
- the camera tooltip now says why a camera has no video (camera unreachable, wrong user name or password, stream not found, video stopped, capture process stopped …), since when, the last video and the number of reconnect attempts
- supervisors also see the NVR's own explanation in the tooltip
- switched-off and unlicensed cameras are named as such in the tooltip
- a message and a notification when cameras are switched on but not covered by the NVR license
- switching a camera on beyond the NVR's licensed channels is now reported, instead of showing "applied successfully"
- fixed: camera icons could stay gray after an NVR was disabled and enabled again
- legacy NVRs and V8 NVRs before 8.0.1521 show camera status as before

## SVIDIA Camera Manager 1.26.7.100
*Aug 9, 2026*

- fixed: after connecting to a V8 NVR, the whole NVR list was lost on the next start — an NVR you added simply disappeared
- the NVR list is now read back as it is saved, so a save that cannot be reloaded no longer replaces a good one
- the previous NVR list is kept alongside the current one and used automatically if the current one cannot be read
- problems saving or loading the NVR list are now written to the log instead of passing unnoticed
- NVRs added on 1.26.7.99 against a legacy NVR are unaffected and load as before


### SVIDIA Camera Manager 1.26.7.99
*Jul 30, 2026*

- support for VCore8 (V8) NVRs
- up to 32 cameras per NVR
- video above 4K now displays
- camera access permissions cover all 32 cameras
- NVR license type, serial and expiry shown in NVR Info
- NVR time zone, UTC offset and clock difference shown in NVR Info
- NVR license and system messages shown in NVR Messages
- camera settings load up to 6× faster on NVRs without extended support
- supervisors now shown with access to every camera
- permissions that cannot be changed no longer look editable
- failed user saves now report the reason from the NVR
- default source for a new camera is "RTSP Camera" on V8 NVRs
- legacy NVRs work exactly as before; the new features switch on only when the NVR supports them


### SVidia_CamManager_1_26_6_98
*Jun 14, 2026*
- updated UNV sdk to v2.7.10
- migrated to .NET 8 runtime
- increased camera/NVR connection timeout
- NVR settings now load in background with progress indication
- camera operations disabled while NVR settings are loading
- NVR disconnected with notification when settings fail to load
- NVR shown online only after settings finish loading
- non-blocking NVR reconnect and edit
- fixed crash when editing NVR
- minor visual and stability fixes

### SVidia_CamManager_1_0_1_95
*Apr 09, 2024*
- improved configuration mode for build-in camera analytics

### SVidia_CamManager_1_0_1_94
*Jan 11, 2024*
- minor stability fixes

### SVidia_CamManager_1_0_1_93
*Nov 20, 2023*
- updated camera password modification mechanism
- improved opening cameras for configuration in web browser 
- minor visual fixes
  
### SVidia_CamManager_1_0_1_92
*Nov 14, 2023*
- updated UNV sdk
- fixed UNV cameras change password function

### SVidia_CamManager_1_0_1_91
*Oct 27, 2023*
- added web automation for AVTech cameras
- changed update notifications
- improved UNV camera batch configuration

### SVidia_CamManager_1_0_1_90
*Oct 24, 2023*
- fixed crash while querying some camera models
- fixed app notifications in Windows 11

### SVidia_CamManager_1_0_1_89
*Jun 23, 2023*
- add auto opening several camera types in bundled web browser

### SVidia_CamManager_1_0_1_88
*Jun 05, 2023*
- fixed preferred camera stream profile selection in camera discovery 
- fixed unavailable cam channels handling

### SVidia_CamManager_1_0_1_87
*May 24, 2023*
- added keyboard shortcuts Y/N in dialogs
- fixed empty NVR cameras names
- fixed managing of unavailable cameras

### SVidia_CamManager_1_0_1_86
*May 10, 2023*
- added the app inactivity timeout
- added auto opening unv cameras for configuration in web browser
- handling unv cameras authentication modes

### SVidia_CamManager_1_0_1_85
*Feb 16, 2023*
- NVR camera state adaptive refresh

### SVidia_CamManager_1_0_1_82
*Apr 27, 2022*
- fixed camera finder issue when more than 96 cameras are populated in a network

### SVidia_CamManager_1_0_1_81
*Mar 01, 2022*
- fixed cam source properties editing issue
- added sorting by ip addr in batch mode UI
- minor visual and stability improvements

### SVidia_CamManager_1_0_1_80
*Oct 12, 2021*
- fixed camera configuration mask drawing crash
- minor visual bug fixing

### SVidia_CamManager_1_0_1_77
*Sep 03, 2021*
- added VCore analytics workers settings and output visualization
- minor visual bug fixing and performance improvements 

### SVidia_CamManager_1_0_1_76
*Aug 06, 2021*
- added possibility to view camera logs and analytics messages
- fixed bug preventing edit camera settings

### SVidia_CamManager_1_0_1_75
*Jul 09, 2021*
- added fine tuning for VCore analytics enabled workers
- adjusted UI when low res display is used
- minor bug fixing

### SVidia_CamManager_1_0_1_74
*Jul 06, 2021*
- enabled feature to allow migrate camera settings when switching between source modules
- added swap/move/duplicate menu and drag-n-drop options to allow oprganize cameras across NVRs

### SVidia_CamManager_1_0_1_71
*Jun 01, 2021*
- minor update to support analytics enabled vcore workers
 
### SVidia_CamManager_1_0_1_70
*Feb 01, 2021*
- added support for new unv cameras
- fixed custom password issues

### SVidia_CamManager_1_0_1_69
*Dec 21, 2020*
- improved camera detection mechanism
- improved batch mode configuration for UNV cameras
- removed explicit dependencies for external packages
- removed default site password
- added onvif based password change function
- minor visual and stability improvements

### SVidia_CamManager_1_0_1_65
*Jul 02, 2020*
- fixed Arecont cameras management
- redesigned default/model/custom camera passwords handling
- displays camera model for unauthorized cameras

### SVidia_CamManager_1_0_1_64
*Apr 28, 2020*
- added PTZ control function and settings
- option to send crash report to cloud
- fixed alarm mask setting issue
- visual fixes and stability improvement
    
### SVidia_CamManager_1_0_1_60
*Mar 23, 2020*
- force closing app when an update requested

### SVidia_CamManager_1_0_1_59
*Mar 19, 2020*
- added NVR Camera Configuration interface
- fixed some stability issues
- minor visual fixes
