QiwiQ - Software-Defined Shortwave Radio for Android
----------------------------------------------------

Copyright © 2026 by Johan Van Barel (XPloRR xplorr@live.com) (https://bit.ly/3I49LfD)

Introduction
------------

QiwiQ is a so called Software-Defined Radio (SDR) using the Kiwi protocol.

Software-Defined Radio (SDR) is a revolutionary technology that replaces the traditional hardware components of a radio system, like mixers, filters, and modulators, with software. By using a local or remote hardware dongle to capture radio signals and powerful software on a computer to process them, SDR turns a general-purpose computer into an extremely versatile radio receiver. This allows a single device to tune into a vast spectrum of signals, from AM/FM broadcast and aviation communications to weather satellites and amateur radio, simply by changing the software. SDR empowers hobbyists, researchers, and engineers to explore the radio frequency world with unprecedented flexibility and capability.

KiwiSDR is an open-source, and web-accessible implementation of the SDR technology. Unlike traditional SDRs tethered to a single computer, a KiwiSDR is connected to the internet, allowing multiple users from anywhere in the world to simultaneously tune and listen to its receiver. This creates a distributed network of community-operated receivers, enabling you to remotely explore distant radio bands for propagation research, aviation monitoring, or amateur radio contesting.

QiwiQ uses the kiwi SDR protocol to access a hardware dongle on local or remote servers and process the data locally. It turns your Android device into a powerfull shortwave receiver supporting AM, AMN, SSB (LSB, USB), CW, SAM, NBFM, DRM in the frequency range from 0 to 30000/32000 kHz.

![Application screenshot](images/screenshot1-s.jpg)![Application screenshot](images/screenshot2-s.jpg)![Application screenshot](images/screenshot3-s.jpg)

Features
--------

• Access Global Kiwi Server Network: Connect to a worldwide, public network of community-hosted receivers or select your private Kiwi-server.

• Wide Frequency Coverage: Tune from 0 kHz to 30/32 MHz, covering LW, MW, SW, and the amateur radio bands.

• Support for UHF-, VHF- and other servers starting above 30/32 MHz.

• Direct Band Support: Allows fast tuning to the well known frequency bands.

• Multiple Demodulation Modes: Supports AM, AMN, LSB, USB, CW, SAM, NBFM and DRM for listening to various transmissions.

• Integrated Waterfall Display: Features a real-time waterfall display for visually identifying active signals.

• Integrated Spectrum Display: Features a real-time FFT spectrum display for visually identifying active signals.

• Record Audio to a file in the default Download folder.

• FFT Auto maxdBm adjustment: Auto-adjusts the maxdBm value to the maximum signals received.

• FFT Auto Noise-Floor Mode: Auto-adjusts the noise-floor value.

• FFT Auto Range Send Treshold (dBm) setting: sets the delta change treshold before sending dBm range updates to the server.

• Frequency Logging: Store your favorite frequencies in a searchable presets archive.

• Different Tuning Modes: Tune by digits, waterfall/spectrum, numerical keypad or Step through presets using <> or Scan.

• Selective Preset Scan/Step mode: Scan/Step only search results of memory presets.

• Scan Stop on Squelch Treshold: Stops scanning when Squelch treshold exceeded, restart after 4 seconds of mute.

• Keep Audio Settings mode: save/restore audio settings at stop/start of radio (NR, COMP, ADPCM, Volume, Squelch).

• Auto-Station Detection: Match Station(s) at the current Frequency using the AOKI Shortwave Frequency Database.

• Zoomable Waterfall/Spectrum Display: Displays a real-time visual FFT representation of radio signals across a range of frequencies over time.

• Audio Processor: Enhance audio using Noise Reduction and Compressor.

• LCD Theme Colors: Select your personal theme color.

Version History
---------------

Version 1.00 (10/08/2025) concept alfa version
Version 1.04 (15/08/2025) beta version
Version 1.38 (01/09/2025) first release
Version 1.39 (08/09/2025) new audioprocessor, drm/iq support, bug-fixes and ui-improvements
Version 1.41 (14/09/2025) CW(Morse) decoder, standardized signal S-meter, backup favorites, SAM + NBFM modulation, prevent screen sleeping, bug-fixes and ui-improvements 
Version 1.42 (17/09/2025) Cycle through memory entries using <> when waterfall is off, option to show memories on display, bug-fixes and ui-improvements
Version 1.43 (18/09/2025) Scan function: auto-cycling through the frequency memory list in the current modulation mode (scanInterval adjustable in settings)
Version 1.44 (21/09/2025) FFT Spectrum Display with adjustable smoothing, Squelch implementation for NBFM, Waterfall color improvements, bug-fixes and ui-improvements
Version 1.45 (24/09/2025) Auto-Station detection when clicking SET button using the AOKI Shortwave Frequency Database, bug-fixes and ui-improvements
Version 2.02 (04/10/2025) New interface with Waterfall and FFT, Band buttons drop-down, Seek and Step buttons
Version 2.05 (30/07/2026) FFT Auto maxdBm, FFT Auto Noise-Floor mode, dBm grid-lines and labels, S-Meter fix, REC feature, bug-fixes and ui-improvements

Download and Installation
-------------------------

Make sure sideloading apps is enabled in Adroid: Go to Settings → Security (or Privacy) and enable Install unknown apps for your browser/file manager.
Download qiwiq.zip from https://bit.ly/3I49LfD.
Unzip qiwiq.zip and install the QiwiQ.apk file to your Android device.

Support
-------

For questions, comments and bugs check the forum: 
https://forum.kiwisdr.com/index.php?p=/discussion/3667/qiwiq-a-kiwisdr-client-for-android-looking-for-feedback-testers-and-comments/p1

License
-------

This software is distributed as shareware. If you keep using this software, send me an appreciation or feedback e-mail for my programming effort and sharing this software.
Or even better, buy me a coffee  via Stripe to receive a license key (PayPal registration is temporarily unavailable). In case you can't access Stripe, drop me an e-mail, so we can arrange a coffee via Wise.com.
https://donate.stripe.com/6oUaEX9BQgdg6UQ9oO67S00

Important: After succesful payment, Stripe should return you to a page with your personal serial. Copy that license key and enter it in QiwiQ to register your QiwiQ version. If something goes wrong or you missed the return page, please contant me.

Quick Start Guide
-----------------

• Tune by swiping up/down on individual Frequency digits.

• Tune by swiping left/right on the Waterfall/Spectrum display.

• Tune by cycling through the Frequency memory list in the current modulation mode when STEP mode is selected.

• Scan by auto-cycling through the Frequency memory list in the current modulation mode or filter by search results.

• Tuning outside the Waterfall/Spectrum display, moves the display left or right.

• Drag up/down over the knobs to change volume, squelch, upper- and lowerbandwidth.

• Kiwi Server:  Select public or private Kiwi-server

• 0-9:          Select a Frequency

• SET:          Set the selected Frequency

• DEL:          Delete a Frequency digit

• AM AMN LSB USB CW SAM NBFM DRM: Select Demodulation Mode

• WF:	          Start/Stop the Waterfall display

• FFT:          Start/Stop the FFT Spectrum display

• COLOR:        Select FFT Color/BW graph

• +-<>:	        Zoom and Pan the Waterfall/Spectrum

• SET:          Center the Waterfall/Spectrum

• SEEK:         Match Station(s) at current Frequency

• AUTO/BASE     Drag up/down to change the Waterfall/Spectrum auto/base noise-floor

• MEM:          Open Frequency preset list

• <>:           Cycle Frequency preset list (when STEP mode is on)

• SCAN:         Auto-Scan Frequency preset list

• +:            Save/Update the current Frequency entry

• -:            Delete the current Frequency entry

• NR:	          Select Noise Reduction

• COMP:         Select Audio Compressor

• REC:          Record Audio to a File using REC


Legal Disclaimer and Terms of Use
---------------------------------

By accessing or using QiwiQ, you agree to the following terms and conditions:

• Warranty Disclaimer & Limitation of Liability
This software and the accompanying files are provided “as is”, without any express or implied warranties, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the author be liable for any claims, damages, or other liabilities, whether direct, indirect, incidental, consequential, loss of business profits, or special damages, arising out of or in connection with the use or inability to use this software, whether under contract, tort, or otherwise. 

• Software Operation and Compatibility Disclaimer
The author cannot guarantee that the software will continue to operate in the future, for example in the event that the server protocol is changed in a manner that prevents the author from maintaining compatibility between the software and the server, or for any other unforeseen reason.

• Intellectual Property Compliance
The author of QiwiQ is committed to respecting and protecting intellectual property rights, including copyrights, and intends to comply with all applicable laws and regulations in this regard.

• Authorization for Frequencies
You acknowledge that accessing or listening to certain frequencies may require prior authorization and may be subject to restrictions. It is your responsibility to identify such restrictions, obtain any required authorizations, and comply with all applicable rules.

• No Rights Granted to Content
QiwiQ provides functionality that may allow you to listen to audio content on certain frequencies. No license, ownership, or other rights to such content are granted to you under this Agreement.

• License Conditions
Your license to use QiwiQ is expressly conditioned upon your agreement not to use QiwiQ in any manner that infringes upon the intellectual property rights of others.

