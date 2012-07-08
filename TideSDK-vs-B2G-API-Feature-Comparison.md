## Current API's

<table width="100%">
	<tr>
		<td width="20%">API</td>
                <td>Description</td>
		<td width="10%">TideSDK</td>
		<td width="10%">B2G</td>
	</tr>
	<tr>
		<td>Web Telephony</td>
                <td>Allow placing and answering phone calls as well as build in-call UI.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Vibration API</td>
                <td>Control device vibration for things like haptic feedback in games. Not intended to solve things like vibration for notification.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>WebSMS</td>
                <td>Send/receive SMS messages as well as manage messages stored on device.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Idle API</td>
                <td>Get notifications when user is idle.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Screen Orientation</td>
                <td>Get notification when screen orientation changes as well as control which screen orientation a page/app wants.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Settings API</td>
                <td>Set system-wide configurations that are saved permanently on the device.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Power Management API</td>
                <td>Turn on/off screen, cpu, device power, etc. Listen and inspect resource lock events.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Mobile Connection API</td>
                <td>Expose signal strength, operator, etc for GSM and other mobile connections. This does not cover WiFi.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>TCP Socket API</td>
                <td>Low-level TCP socket API. Will also include SSL support.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Geolocation API</td>
                <td>Same API since Firefox 3.5</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Sensor API</td>
                <td>Access to device sensors such as accelerometer, magnetic field (compass), proximity, ambient light etc.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>WiFi Information API</td>
                <td>Privileged API to get a list of available WiFi networks. Also get signal strength and name of currently connected network, etc.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Device Storage API</td>
                <td>Add/Read/Modify files stored on a central location on the device. For example the "pictures" folder on modern desktop platforms or the photo storage in mobile devices.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Contacts API</td>
                <td>Add/Read/Modify the device contacts address book.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Mouse Lock API</td>
                <td>Lock access to mouse and get access to movement deltas rather than coordinates.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Open WebApps</td>
                <td>nstall web apps and manage installed webapps. Also allows an installed webapp to get payment information. Everything needed to build a Opeb WebApps app store.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>WebBluetooth</td>
                <td>Low level access to Bluetooth hardware.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Network Information API</td>
                <td>Get basic information about current network connectivity. Example: "How fast of a connection do I have?".</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Battery Status API</td>
                <td>Information about battery charge level and if device is plugged in.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Alarm API</td>
                <td>Schedule a notification, or for an application to be started, at a specific time.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Browser API</td>
                <td>Enables implementing a browser completely in web technologies.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Time/Clock API</td>
                <td>Set current time. Timezone will go in the Settings API.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Web Activities</td>
                <td>Delegate an activity to another application.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Push Notifications API</td>
                <td>Allow the platform to send notification messages to specific applications.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Permissions API</td>
                <td>Allow Settings app to manage all app permissions in a centralized location</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>FM Radio API</td>
                <td>For FM radio feature.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>FileHandle API</td>
                <td>Writable files with locking.</td>
		<td></td>
		<td>X</td>
	</tr>
	<tr>
		<td>Network Stats API</td>
                <td>Monitor data usage and expose data to privileged apps.</td>
		<td></td>
		<td>X</td>
	</tr>

</table>

## Planned API's

<table width="100%">
	<tr>
		<td width="20%">API</td>
                <td>Description</td>
		<td width="10%">TideSDK</td>
		<td width="10%">B2G</td>
	</tr>
	<tr>
		<td>Resource lock API</td>
                <td>Prevent resources from being turned off, for example screen dimming, WiFi turning off, CPU going into sleep mode etc.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>UDP Datagram Socket API</td>
                <td>Low-level UDP API.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>USB file-reading API</td>
                <td>When enabled, allows mounting of device storage as a USB filesystem on the tethered computer.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Camera API</td>
                <td>This is part of the larger WebRTC effort. This is a big piece of work so see the link.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Peer to Peer API</td>
                <td>This is part of the larger WebRTC effort. This is a big piece of work so see the link.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>WebNFC</td>
                <td>Low level access to NFC hardware. So far focusing on NDEF support.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>WebUSB</td>
                <td>Low level access to USB hardware.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>HTTP-cache API</td>
                <td>Query what's stored in the browsers http-cache. Add/remove entries. Update expiration time. Get data directly from cache.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Calendar API</td>
                <td>Add/Read/Modify to the device calendar.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Spellcheck API</td>
                <td>Enable webpages to check if a piece of text is correctly spelled as well as get suggestions for corrections.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>Background services</td>
                <td>Enable a web application to run in the background and perform tasks like syncing or respond to incoming messages.</td>
		<td></td>
		<td></td>
	</tr>
	<tr>
		<td>LogAPI</td>
                <td>Allows to register the user activity on the phone.</td>
		<td></td>
		<td></td>
	</tr>
</table>


## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 David Pratt (for TideSDK). All rights reserved.

CONTRIBUTORS:

* David Pratt
* Francisco Zarate