---
title: "LED Drum Attachments"
github: ""
description: "A set of controllable LED strips to be mounted on my drumset.\n\nI'm an avid drummer and think this is a fun project to make the drumset have a cool effect when playing."
created_at: "2026-12-12"
total_time: "3h 24m"
---

# December 13, 2026: Preliminary research on components

Once I came up with the idea, I did some preliminary research on what components I would need and how the whole project would come together with them. My original idea was to wire the LED strip to some potentiometers to control the voltage going to each color, but when comparing to other projects it seemed that using MOSFETS with PWM control would be best. I found a guide on Adafruit on how they wired their LED strips, and I decided to use the core circuitry, but replace the Arduino microncontroller used in their project with potentiometers to fine tune the color. I also settled on using piezo elements to detect when each drum was hit, and use it as a switch to turn on power to the entire ciruit.

![](https://fabricate.hackclub-assets.com/2fe3bae6b691e09595a6b206296cac033a14b892dce8235bbc0fefa72575a928/image-gif/led_strips_ledstripbjt.gif)

**Total time spent: 30m**

# December 17, 2026: Assembled the BOM

I took some time to find places to buy each of the parts needed, and assembled a list of required parts. I tried to stick to Adafruit for most components, since I know they are reliable and have used them before, but I used Amazon for any parts I had to buy in bulk that weren't on Adafruit. 
I chose the transistors that Adafruit suggested in their tutorial for the RGB LED strip, and decided on 10k potentiometers after looking at some other projects and running some simulations. I figured that regular piezo elements would easily detect the vibration of the drum, and could act as a trigger for when the lights would come on. 
I also measured the circumferences of all the drums that I was planning to install these on to get a total length of LED strip needed. With this information I was able to assemble the BOM.
![](https://fabricate.hackclub-assets.com/756aecd239624e752bb107261aa80d434b9d20f1898cde6c42ba9d23577389e5/image-png/Drums%20%281%29.png)

**Total time spent: 48m**

# December 17, 2026: Created the basic schematic

I used KiCad to create a basic schematic of the circuitry of the project. I used a simple ARBG LED symbol (anode, red, green, blue) to represent the four connections on the LED strip. There was some struggles trying to wire in a bus for +12v and GND, but I decided to just use symbols instead. I also was struggling getting the connections right, because when running the electronic checker it kept saying things weren't connected even though I thought that I had done it right, and then I looked at some videos and I did do it right, so I plan to just ignore that for now. I also assigned footprints to each of the components. This allows them to have the correct sized holes, spacing, and connections on the actual PCB. This took some time since I had to find the right footprints that would match (or closely resemble) the actual parts I was using. I used 1x2 and 1x4 terminal blocks for the piezo and LED strip hookups, respectively. I plan to add these, as well as a 12v hookup, to the BOM and schematic in another journal entry.
![](https://fabricate.hackclub-assets.com/d82aee7975f9f60573dc6c246ad9c7b4474dcb48b2259e22c2542f581ad3361b/image-png/Screenshot%202026-12-17%20at%209.44.58%E2%80%AFPM.png)

**Total time spent: 48m**

# December 18, 2026: Added barrel jack to PCB and BOM

To power this project, I was originally planning on using a 12v power supply that I had previously purchased that gets plugged into an outlet. However, I realised it would be hard to distribute this power across the four boards, so I decided to simply use a barrel jack for a 9v battery, so each board could run on its own power. If it turns out that the 9v batteries aren't sufficient enough for power, I might make some modifications so the 12v supply works. For now, I added the barrel jack connectors to the BOM and to the schematic, replacing the power symbols with connections to the barrel jack.
![](https://fabricate.hackclub-assets.com/248146a0036273bd6668e8f1b6351dbcd70c74a77f323c45d0841a809f6150ed/image-png/Screenshot%202026-12-18%20at%206.39.08%E2%80%AFAM.png)

**Total time spent: 12m**

# December 18, 2026: Created the PCB

I exported all the components from the schematic to the PCB, and arranged them how I wanted them to be. I considered space for soldering and space to be able to turn the potntiometers to configure the colors. I had to fix some of the footprints because they weren't correct. I also had to find, download, and assign 3d models to the terminal blocks, so they would have a model in the 3d preview and I could see how the actual components would interact, not just their footprints. I decided to hold off on potentiometer models because I couldn't find ones that matched up with the potentiometers I plan to use exactly, but I plan to fix this in the future.

![](https://fabricate.hackclub-assets.com/2aa207ab1d4cdfc9fd5fc648f82df30675619eadd5493743ff90c4d71e89afe5/image-png/Screenshot%202026-12-18%20at%2011.33.36%E2%80%AFAM.png)

**Total time spent: 36m**

# December 21, 2026: Finalized the PCB

Once I had the components arranged on the PCB, I started working on creating the actual look and connections within the PCB. I made some small adjustments to the component positions and created the size of the mask the PCB would be. I also routed the connections between the parts, alternating between the two layers to prevent overlap. I repositioned the component names on the silkscreen layer so they weren't tighly packed and could be easily read during assembly. 

![](https://fabricate.hackclub-assets.com/a74dab6d33fe61427dd12843201d7427e0f7d7efa545eb779f9055c581356c31/image-png/Screenshot%202026-12-21%20at%2010.00.30%E2%80%AFAM.png)

**Total time spent: 30m**
