---
title: 5n4ck3y | JavaScript Prototype Pollution
date: 2026-12-17
tags:
    - javascript
thumbnail: "/assets/img/SANS Holiday Hack Challenge 2026/snackey.png"
---
# Introduction
***
**Challenge: A vending-machine keypad and the maintenance terminal beside it. Start with the code on the vend ticket, and finish by vending a badge.**

![snacky](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/snackey.png "Vending Machine interface")

To start this challenge you will have to obtain the "Crumpled 5N4CK3Y Ticket". If you are in the CTF mode you should be able to click a button underneath the "5n4ck3y" in the Objectives tab to obtain it.

Located in the game world is the 5n4ck3y vending machine and the maintenance terminal adjacent to it. You will need to click on both of these objects in order to finish this challenge. I was playing in the CTF mode up to this point and became stuck halfway through the challenge since I didn't realize the maintenance terminal was seperate from the vending machine.

![terminal](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/snackeyterminalandmachine.png "Map location of both necessary scripts")

# Solution
***
Before we look at the vending machine code pad, we have received a crumpled 5N4CK3Y ticket. Here is its description:

![ticket](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/ticket.png "Ticket description: A crumpled vend ticket for 5N4CK3Y: ADMIT ONE, ONE (1) FREE VEND. Someone scrawled 1337 across it in blue marker. It is slightly damp, and you would rather not think about why. Looks like the kind of thing you punch in at the machine.")

Using this information, lets go ahead and enter **1337** to the vending machine code pad.

![morse](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/morsecode.png "Access granted, morse code starts playing")

After we input the code, the machine starts to flash a bright light and play a tone. We can deduce that this is morse code either from looking through the game files or the hint left behind on the display.

![morsecode](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/morsecodecode.png "The code that describes why morse code is being played")
![terminalhint](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/terminalhint.png "Terminal Hint")

Looking up what [CQ](https://en.wikipedia.org/wiki/CQ_(call)) means, we can see that it is a station call used by wireless operators that are communicating in Morse code.

For the next step, I used [Audacity](https://www.audacityteam.org/) to record the morse code audio and save it as a .WAV file.

I set my recording device to headphones/speakers in order to record my desktop audio output.
![audacity](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/audacityrecordingmorse.png "Audacity recording")

We can then upload this to a [site](https://morsecode.world/international/decoder/audio-decoder-adaptive.html) that can translate morse code from an audio file.

We get the result of "Y0UR4H4CK3RH4RRY".

Another way to obtain this code is by observing in the Tools console the POST request submitted by the program when entering **1337** into the code panel:
![post](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/postrequestsnackey.png "Snackey post request")

Switching over to the maintenance terminal we can see that in order to access it we need a service code:

![service](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/servicecode.png "Terminal menu")

After inputing "Y0UR4H4CK3RH4RRY" we gain access to the console:
![console](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/consoleaccess.png "Console display")

The only thing we can edit here is our Machine Preferences, and there is a useful hint at the bottom:
*Stuck? The vault checks an isAdmin flag your guest session doesn't have. Ask yourself: in JavaScript, where else can a property come from if an object doesn't define it itself?*

From a quick google search, we are able to find that the way JavaScript implements inheritance is through the use of **prototypes**. Each object, due to inheritance, references a prototype, which is itself an object, and also has a prototype. This repeats until we reach the fundamental prototype called **Object**.prototype, which has a prototype of null. [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/Prototype_pollution)

Javascript also allows the user to add inherited properties at runtime by modifying an object's prototypes. So, in a **prototype pollution attack**, the attacker changes a built in prototype, causing all derived objects to have that property.

The main attack vector is the **__proto__** property, which is an accessor property of the fundamental prototype **Object**. Normally, parsing JSON payloads with the \__proto\__ property would just create an object with \__proto\__ as a property, but if that object is later merged with another object it will change the prototype of the target object.

In the maintenance console of our challenge, we can see we have the ability to edit the machine preferences. It also indicates that it merges the JSON using a POST request to /api/config:
![machinepreferences](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/machinepreferences.png "Machine Preferences input")

If we overwrite the current json with **"{"\__proto\__": {"isAdmin": true}}"** (using the hint from earlier), we can see that our preferences are saved and re-check our vault access:
![vault](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/vault.png "Vault cracked code: 8675309")

Returning to the vending machine, we can type our code in and complete the challenge:
![badge](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/badge.png "Vault completion badge")

**Thanks for reading!**
{: style="text-align: center;"}

