---
title: Firmware Analysis | Keystroke Forensics | 3D Printer
date: 2026-12-28
tags:
    - firmware
    - keystroke analysis
    - g-code
    - USB HID
    - API
    - Wireshark
thumbnail: "/assets/img/SANS Holiday Hack Challenge 2026/printerhome.png"
---
# Introduction
***
**Challenge: A smart 3D print-farm dashboard with a two-factor admin area. Get into the admin area and trigger the emergency stop.**

Important Hints provided:
- The firmware behind a device often names APIs the dashboard never shows you. Pull it apart and read what it says about itself
- A hidden device might have its own camera feed, and whatever passes over its wires can be captured. Between what you see and what you capture, a credential is bound to show up.

![home](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/printerhome.png "Home page of the 3D Printer Cluster")

# Reconnaissance / Solution
***
As we can see, we are at the home page of a printing cluster with the ability to view live feeds, access a maintenance portal, and the admin login page.


### Firmware Analysis
The first area that we are going to take a look at is the Changelog. Here we are able to download the most recent firmware update:
![firmware](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/firmwaredownload.png "Firmware Changelog")

I will be using the OS [Kali Linux](https://www.kali.org/) on a virtual machine to be performing some of the next steps. Kali comes packaged with tools needed in various cyber security applications, which makes it very convienent to use during CTFs events.

Transfering the firmware file over to the virtual machine, we are able to perform analysis on the strings in the file:
![strings](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/stringsanalysis.png "Using the command strings on the firmware file")

The **strings** command will print the strings of printable characters within the file, which allows us to search for vulnerabilities and information within the binary. Here we become overloaded with information, but we can use the command-line tool **grep** to search for specific keywords from our output. You can test this out with keywords like "password", "admin", but for this challenge the only keyword that provides us with useful information is **"api"**.

![grep](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apigrep.png "Output of using grep with the keyword api")

### API Endpoint Testing
It appears that these are different API endpoints from the 3D print-farm dashboard. Let's try them all using a browser.

/api/devicelist:
![devicelist](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/devicelistapi.png "Devicelist endpoint")
/api/pause:
![pause](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apipause.png "Pause")
/api/abort:
![abort](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apiabort.png "Abort")
/api/print:
![print](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apiprint.png "Print")
/api/feed:
![feed](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apifeed.png "Feed endpoint")
/api/status:
![status](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/apistatus.png "Status endpoint")

The three working endpoints are devicelist, feed, and status. Earlier we saw that we were able to access feeds of the first 5 devices listed in the devicelist from the home page of the print-farm dashboard. What if we attempted to access the feed endpoint of the "Maintenance" device we saw listed at the devicelist API endpoint?

Using the "/api/\<endpoint\>/\<device\>" usage indicated by the feed endpoint, we can access the Maintenance feed endpoint:
![maintenance](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/maintenanceendpoint.png "Maintenance feed endpoint")

We can take the "/static/Maintenance.mp4"/ and visit that file using our browser:
![maintenancefeed](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/maintenancefeed.png "Maintenance feed")

We now have the username and password for the maintenance portal.

### Maintenance portal
![portal/maintenance](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/maintenanceportal.png "Maintenance portal")

Here we can try to turn off any of the devices, including MFA, but when we attempt to do so we recieve this response: 
![ipnot](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/ipnotallowed.png "Ip not allowed")

We are also able to download USB Diagnostic Capture from the MFA device, which contains any traffic from the host computer to USB devices such as **keyboards**, mice, and **3D printers**.

### Keyboard Forensics

Copying the MFA.pcapng to the Kali VM, we are able to use Wireshark to analyze our USB traffic (pcapng file). You can double click on the file to open it with Wireshark.
![wireshark](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/wiresharkmfa.png "Wireshark")

Before we begin to analyze, we have to understand the data that we are looking for. The recorded data originates from [USB Human Interface Devices (HID)](https://wiki.osdev.org/USB_Human_Interface_Devices) attempting to communicate to the host by sending a payload. They use mainly use two protocols: the report protocol and the boot protocol. There is a lot of information, but for now we are going to focus on how to identify a keyboard boot report. Typically the **boot report** is up to **8 bytes** in size, with a modifier byte, a reserved byte, and six keycode bytes, which is **unique enough to keyboards that we can use that to identify which USB address is the keyboard**. (Note not all keyboards use this protocol, but the one we are examining does.) We will be looking at the "Leftover Capture Data", which is the payload (**boot report**) being shared by the device.

Typically we would be able to identify what type of device the traffic belongs to due to the usb.bInterfaceClass field, but for our challenge each packet idicates that this data is unknown.

To make it easier to view, you can right-click on the Leftover Capture Data field from one of the packets, and then click "Apply as Column". You may need to scroll to the right and adjust the column widths to view the new column.
![column](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/columnsetup.png "Addition of the column")

Then I applied the filter "len(usb.capdata) == 8" to view packets that only contain 8 byte sized data in the Leftover Capture Data field.
![filter1](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/filter1.png "First filter")

Here we can see two seperate devices (by looking at the source/destination fields) have 8 byte sized data. However, we are looking for **incoming input**. So we will apply another filter to our data, **"usb.transfer_type == 0x01"** to select for the URB_INTERRUPT, as USB HID devices communicate using interrupt transfers. The result is 60 packets, with reasonable lapses in time between inputs that would allign with keyboard typing:
![filter2](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/wiresharklastfilterkeyboard.png "Second filter")

We can then go to **File > Export Packet Dissections > As CSV...** so that we can use command line tools to isolate our payload data for analysis. Make sure to save the displayed packets.

Using the following command, I select for the column where the keyboard data is located and indicate that our data is delimited by ',' (Comma seperated values), and then remove the quotes that surround the data to make analysis easier. We will also have a header left over at the top of our data, which can be removed using the tail tool.
![keyboardclean](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/cleanupkeyboard.png "Command to clean up keyboard data")
![tail](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/tailtool.png "Tail")

Although my google skills may not be up to par, it was a little difficult to find information on how to map the hexdecimal data to keyboard inputs. I had Gemini write a script that decodes our data into readable keyboard inputs:
~~~
#!/usr/bin/env python3
import re
import sys

KEYS = {
    0x04: ("a", "A"), 0x05: ("b", "B"), 0x06: ("c", "C"), 0x07: ("d", "D"),
    0x08: ("e", "E"), 0x09: ("f", "F"), 0x0A: ("g", "G"), 0x0B: ("h", "H"),
    0x0C: ("i", "I"), 0x0D: ("j", "J"), 0x0E: ("k", "K"), 0x0F: ("l", "L"),
    0x10: ("m", "M"), 0x11: ("n", "N"), 0x12: ("o", "O"), 0x13: ("p", "P"),
    0x14: ("q", "Q"), 0x15: ("r", "R"), 0x16: ("s", "S"), 0x17: ("t", "T"),
    0x18: ("u", "U"), 0x19: ("v", "V"), 0x1A: ("w", "W"), 0x1B: ("x", "X"),
    0x1C: ("y", "Y"), 0x1D: ("z", "Z"),
    0x1E: ("1", "!"), 0x1F: ("2", "@"), 0x20: ("3", "#"), 0x21: ("4", "$"),
    0x22: ("5", "%"), 0x23: ("6", "^"), 0x24: ("7", "&"), 0x25: ("8", "*"),
    0x26: ("9", "("), 0x27: ("0", ")"),
    0x28: "\n", 0x29: "[ESC]", 0x2A: "[BS]", 0x2B: "\t", 0x2C: " ",
    0x2D: ("-", "_"), 0x2E: ("=", "+"), 0x2F: ("[", "{"), 0x30: ("]", "}"),
    0x31: ("\\", "|"), 0x33: (";", ":"), 0x34: ("'", '"'), 0x35: ("`", "~"),
    0x36: (",", "<"), 0x37: (".", ">"), 0x38: ("/", "?"),
}

prev = set()
caps = False
out = []

for line in sys.stdin:
    hex_only = re.sub(r"0x|[^0-9a-fA-F]", "", line, flags=re.I)
    if len(hex_only) < 16 or len(hex_only) % 2 != 0:
        continue

    for i in range(0, len(hex_only) - 15, 16):
        report = bytes.fromhex(hex_only[i : i + 16])
        if report == b"\x00" * 8:
            prev = set()
            continue

        mods = report[0]
        keys = {k for k in report[2:8] if k}
        shift = bool(mods & 0x22)

        for k in sorted(keys - prev):
            if k == 0x39:
                caps = not caps
                continue
            val = KEYS.get(k)
            if isinstance(val, tuple):
                ch = val[1] if (shift ^ caps if 0x04 <= k <= 0x1D else shift) else val[0]
            else:
                ch = val or f"[0x{k:02X}]"

            pfx = []
            if mods & 0x11:
                pfx.append("CTRL")
            if mods & 0x44:
                pfx.append("ALT")
            if mods & 0x88:
                pfx.append("GUI")

            out.append(f"[{'+'.join(pfx)}+{ch}]" if pfx and ch not in "\n\t " else ch)

        prev = keys

print("".join(out))
~~~
(I also tried the script from [hacktricks](https://hacktricks.wiki/en/generic-methodologies-and-resources/basic-forensic-methodology/pcap-inspection/usb-keystrokes.html#references), but my data wasn't in bytes)
Using this command we are able to view the keyboard inputs from our data: 
![keyboardinput](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/keyboardinputs.png "Keyboard inputs after python script decoding")

So we are able to obtain the admin username, **printadmin**, and the password, **p54sa2mvhlqgkxj1**.
(Note: Techincally the username is supposed to be "printadnim" according to the way this was typed, but when testing "printadmin" was what granted access)

### Admin
Using our credentials to login, we are stopped by MFA Verification:
![MFA](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/mfaverification.png "MFA Verification pop-up")

There was more data to view in our MFA.pcapng file, lets see if there is anything else we can glean.

The other information we know from the [USB Human Interface Devices (HID)](https://wiki.osdev.org/USB_Human_Interface_Devices) website is that mouse input is around 6 bytes in length, so we can filter out for both keyboard and mouse input since we already analyzed the keyboard input and mouse input won't really tell us anything. Visually looking at the data in wireshark, we can see that the USB address for the mouse is 2.2.5 and the keyboard is 2.2.1.
![mousekeyboard](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/mousekeyboard.png "Mouse and keyboard input data indicates their USB address")

So, after applying the filter **usb.addr != 2.2.5 && usb.addr != 2.2.1 && usb.capdata** we can view the rest of the data communicated between the USB HID devices and the host.
![filter2](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/wiresharkfilter2.png "Second filter application")

We can attempt to decode some of this data into a human-readable format like we did with the keyboard data. It looks like there is a new device at the USB Address 2.2.6. I'm going to take the "Leftover Capture Data" values from the first four packets the device sends and use a hexadecimal to ASCII [converter](https://www.rapidtables.com/convert/number/hex-to-ascii.html) to look at the data in a human readable format. (You can rightclick on the Leftover Capture Data field and go to Copy > Value)

![hex](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/hexconvertmarlin.png "Hexadecimal conversion to ASCII")

Looking up "Marlin 2.1.2" we can see that the device is using the Marlin Firmware for 3D printers, which we can assume then that the device is a 3D printer.

Scrolling further down, we can see the host send several packets to the USB Address 2.2.2, lets decode those as well.
![marli](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/marli2.png "Second decode")

So, we can assume that the USB Address 2.2.6 is the 3D printer communicating with our host, and USB Address 2.2.2 is our host communicating with our 3D printer. If we want to know what the device is printing, we should select for the USB Address 2.2.2 since this is the address that the host will send instructions to for the 3D printer. So we will add **usb.dst == 2.2.2** to our filter. We will then repeat our process from earlier when cleaning up the keyboard data to clean up the 3D printer data, but we will not use the decoder since it is specialized for keyboard data.

Since our data is able to be converted from hex to ASCII we can use the xxd command with the flags -r and -p to decode our data into a human readable format.
![xxd](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/xxd.png "xxd command")

The Marlin firmware uses G-Code to control 3D printers, so we can use a [GCode visualizer](https://ncviewer.com/) to visualize our data. I'd recommend piping xxd's output into a file and copying the data from there.

After pasting all 61,936 lines of GCode into the visualizer and hitting the "PLOT" button this is our result:
![gcode](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/gcodevisualized.png "MFA Code")

Let's try to input this into that MFA Verification screen from our previous attempt to login to the admin page:
![stop](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/emergencystop.png "Emergency stop")

We can hit the emergency stop button and complete the challenge!

### Tips/Lessons

Some things I learned from this experience is that note taking is super helpful, especially when working on a challenge throughout multiple days. I kept a notepad text open with all the important information I gathered and how I gathered it (like the firmware api endpoints, and the string command I used).

If you get stuck giving Gemini some of the data can lead you to resources that will further your progress more quickly than attempting to parse through documents on your own, saving you time as well. However, sometimes you will just hit a road block and giving yourself a break is also super beneficial, and I would normally come up with a new approach/idea to try after setting down the challenge for a while.

Lastly, making write-ups like this helps to understand the content of the challenge in a deeper way than just completing it. Without doing this write-up I could have easily brute-forced my way through this challenge with the help of Gemini and not really understood what the USB HID protocol is, or why I can identify which USB Address is the keyboard because of the 8-byte boot report, and although I didn't explain this earlier since it wouldn't be beneficial, how the Marlin firmware sends data to the host.

Please don't just read this write-up and follow it word for word, take some time afterwards to sit down and process what you did and what you learned from it and maybe even do your own write-up. Your skills will benefit from it!

**Thanks for reading!**
{: style="text-align: center;"}