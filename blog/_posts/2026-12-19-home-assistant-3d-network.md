---
title: "Seven ASUS routers and a little UniFi envy"
seo_title: "ASUS AiMesh over SSH: my Wi-Fi in 3D with Home Assistant"
description: "How I manage ASUS AiMesh over SSH, check the wired links and see which devices use each node in my 3D house."
tags: [home-assistant, 3d, wifi, aimesh, zigbee, bluetooth, airtag]
cover: /blog/media/home-assistant-3d-network/cover.jpg
---

**TL;DR:** A bug in the ASUS web interface kept me from binding my Wi-Fi devices to the nodes I wanted. I couldn't trust the list of connected devices either. So I started logging in to all seven routers over SSH and ended up building my own web app to manage them.

- Every 15 minutes I check that the nodes are still connected by cable and none of them has switched to Wi-Fi.
- In [my 3D house](/blog/home-assistant-3d-house/) I can see which router each device connects to and whether it might be better off on another one.
- If an unfamiliar device shows up, the router it connects to gives me a clue where to look.

<figure>
<iframe src="https://www.youtube-nocookie.com/embed/x_hK4DORPrY" title="Home Assistant 3D Dashboard: My Wi-Fi Network Across 4 Floors" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<figcaption>The cameras, Wi-Fi across all four floors, AirTags and the Zigbee mesh at night. <a href="https://www.youtube.com/watch?v=x_hK4DORPrY">Watch on YouTube</a>.</figcaption>
</figure>

One of the best things I've done for Wi-Fi coverage on all four floors of my house is **run Ethernet cables**.

Take my office. The Wi-Fi signal from my phone only has to reach the ASUS on the shelf just above my desk. From there to the entrance hall, one floor up, the traffic travels by cable.

If that cable failed, [AiMesh](https://www.asus.com/microsite/AiMesh/en/index.html) could keep the two routers talking to each other over Wi-Fi. I'd still have full bars on my phone. So how would I know they'd stopped using the cable?

## What I couldn't do in the ASUS web interface

I have seven ASUS routers spread over four floors. The one in the living room is the main router. The other six are nodes in the same mesh: one in the entrance hall, two in the basement, two on the bedroom floor and one in the attic.

AiMesh has a feature that comes in very handy for home automation: you can *bind* a device to a particular node. I can tell the controller for the lights in my office to stick with the ASUS right next to it, for instance.

The option was right there, but **a bug in the ASUS web interface meant it didn't work on my setup**. The client list wasn't updating properly either, so I wasn't even sure which devices were actually connected to each node.

That's where the [UniFi](https://ui.com/wifi) envy came in. I wanted to pick a device, see which access point it was using, move it to another one and check the result. And I wanted to do it with the seven ASUS routers I already owned.

The routers let me log in over SSH. In other words, I could open a terminal on each one and ask it directly what it could see, without going through the ASUS web interface. I could manage the bindings the same way.

What I didn't fancy was opening seven terminals every time I wanted to check whether a change had taken effect. That's what `jcho-red` does for me now.

## Wi-Fi, floor by floor

At the end of [my first post about the house](/blog/home-assistant-3d-house/#whats-next), two things still on my list were the security cameras and a view of the network. I had a very specific reason for wanting that view in 3D. A list gives me the names of the controller and the router. **The house shows me what's between them.**

Turn on Wi-Fi in the picture below and look in the basement, to the right of the car. That's my office.

<figure class="cs-vista cs-cambio">
<input type="checkbox" id="cs-routers">
<label for="cs-routers">Show Wi-Fi</label>
<div>
<img src="/blog/media/home-assistant-3d-network/casa.webp" alt="All four floors of the house, from the garage and office up to the attic, with the routers sitting on the furniture." width="1080" height="1080">
<img src="/blog/media/home-assistant-3d-network/wifi.webp" alt="Green lines connect the seven ASUS routers. Dotted lines lead from each router to its Wi-Fi clients." width="1080" height="1080">
</div>
<figcaption>The wired links between the ASUS routers are green. Each router has its own color for the dotted lines to its devices. The seven labels add up to 82 Wi-Fi clients in this shot from the demo.</figcaption>
</figure>

The purple router has 22 clients. If the controller for one of the LED strips on those shelves connected to the router upstairs, I'd see a line of a different color going straight through the ceiling. That's the one I'd want to look into. And I didn't have to find the controller in a list of 82 devices to spot it.

A long line is a reason to take a closer look, though, not to change anything just yet. There could be a solid wall between a device and a router two meters away. The one six meters away might have a clear shot down the hall.

### What I ask each router

`jcho-red` runs in a Docker container on one of my home servers. Every 15 minutes it asks the ASUS in the living room which nodes are in the mesh, then collects three sets of readings from each router over SSH:

- **Wi-Fi.** Which devices are on 2.4 and 5 GHz, how strong a signal the router gets from each one and whether there's been any recent activity.
- **Ethernet.** Which devices the router sees on each port and, above all, how it reaches the main router.
- **The router itself.** Whether I could get a reading, how long it's been up, its temperature and how much memory it's using.

I keep every reading along with its timestamp. I can also hit "Refresh now" in my web app. When I've just changed a binding, I want to know whether I'm looking at the client list from before or after the change.

<details markdown="1">
<summary>How I match network clients to devices in Home Assistant</summary>

I used to keep my inventory in a text file. Now each device has its own entry. If it has one MAC address for Ethernet and another for Wi-Fi, both go in the same entry. Besides asking the routers what they can see, I check which devices respond on the network and which connection they respond on. I don't mark a device offline just because it didn't answer once.

I link that entry to the device in Home Assistant. A light controller might have separate entities for power, brightness, effects and firmware updates. It gets one connection on the map.

I publish the results over [MQTT](https://www.home-assistant.io/integrations/mqtt/). Home Assistant picks up one device for the network and one for each router, complete with sensors and client lists. The 3D house reads that information just as it reads the state of a light. It doesn't need SSH access to anything.

</details>

## How I pick a node and bind a device to it

Of the 85 devices `jcho-red` analyzed when I took this screenshot, it flagged three for me to look at. Take the first one, the Alexa speaker in the kitchen.

<figure class="cs-vista cs-zoom cs-cambio">
<input type="checkbox" id="cs-ampliar-mejor-router">
<label for="cs-ampliar-mejor-router">Zoom in and show the full table</label>
<div tabindex="0" role="region" aria-label="Signal strength by router. Scroll to see the full table when zoomed in.">
<img src="/blog/media/home-assistant-3d-network/mejor-router-detalle.webp" width="1256" height="408" alt="Three devices with a stronger signal on another node: a potential gain of 18 dB for the kitchen speaker, 14 dB for the patio camera and 5 dB for the bathroom device." loading="lazy">
<img src="/blog/media/home-assistant-3d-network/mejor-router.webp" width="1865" height="456" alt="The full Best router view in jcho-red, with signal history, reading counts and a button to bind each device to the recommended node." loading="lazy">
</div>
<figcaption>From left to right: the device, the node it's using, the one that got the strongest signal from it and the difference between the two.</figcaption>
</figure>

It's connected to the ASUS in the living room (*Salón*). How do I know the one in the entrance hall (*Entrada*) can hear it better if the speaker isn't connected to it?

Because it used to be. I have 2,479 readings from the entrance hall and 374 from the living room, all on 5 GHz. The median signal strength was −46 dBm at the entrance hall router and −64 dBm in the living room. The closer to zero, the better. **That's an 18 dB advantage for the entrance hall.**

I don't want to move half the house to a different node because of a spike in signal strength. So I only compare routers with at least 20 readings on the device's main band. I flag a device if the median signal at another router was at least 5 dB stronger than at its current one. I leave phones and laptops out of it. If my phone had a great signal in the kitchen yesterday, it might just be because I was in the kitchen yesterday.

### Saved or applied?

If I want to bind the speaker to the ASUS in the entrance hall, there's a *Bind to Entrada* button in the last column. Once I confirm, `jcho-red` does three things over SSH:

1. Before touching anything, it checks that all seven routers agree on the current bindings.
2. It changes the binding on the main router and lets AiMesh distribute it to the nodes.
3. It reads all seven routers again to check that each one is applying the rule on its Wi-Fi bands. If any of them isn't, it tells me which one.

From the same web app I can remove a binding, ask a node to reapply the bindings it already has, or undo the last change if nobody's edited the list since. I make those decisions, not the software.

There's still one thing left to check: which node did the device actually connect to, and how good is the signal? What I told the routers to do is one thing. What the device ended up doing is another.

Look at the device page for the Apollo 03 in the main bedroom. There are three labels next to the same router. *Bound* is the node I told it to use, *Now* is the one it's using and *Best* is the one that got the strongest signal from it.

<figure class="cs-vista cs-zoom">
<input type="checkbox" id="cs-ampliar-apollo">
<label for="cs-ampliar-apollo">Zoom in on the device page</label>
<div tabindex="0" role="region" aria-label="Apollo 03 device page. Scroll when zoomed in.">
<img src="/blog/media/home-assistant-3d-network/ficha-apollo-03.webp" width="840" height="876" alt="Apollo 03 in jcho-red, connected to the main bedroom ASUS on 2.4 GHz with a median signal of −48 dBm. It stayed on the same node for seven days." loading="lazy">
</div>
<figcaption>The orange strip shows which router the Apollo was connected to over the last seven days. The purple line shows the signal strength at the router.</figcaption>
</figure>

The strip stays the same color all week. And there's a catch to that *Best* label: just above the table it says *Only one router*. That's the only ASUS I have readings for. I know the signal is good and the Apollo stayed where I wanted it. I don't know how well the other six would have heard it.

## Which router did the intruder connect to?

For a while now I've been getting an alert whenever a device turns up that isn't in my inventory. With seven routers, the next thing I want to know is **which of the seven can see it**.

Keep an eye on the purple router in the office. I took these two shots less than a second apart in the demo:

<figure class="cs-aviso">
<div><img src="/blog/media/home-assistant-3d-network/wifi-detalle.webp" alt="Before: 22 clients on the office router." loading="lazy"><img src="/blog/media/home-assistant-3d-network/wifi-aviso-detalle.webp" alt="After: 23 clients and a red alert for one unknown device." loading="lazy"></div>
<figcaption>One more device. The number I'm interested in is that red 1.</figcaption>
</figure>

The view pans down to the basement and the router's details pop up. There's an unknown device on 2.4 GHz with a fair signal. I simulated it for the demo. At home I'd see it the next time a reading picked it up.

Rather than search all four floors, I'd start in the basement. I'd check when it first appeared, when it was last seen and, if available, its name and likely manufacturer. For a wired device I get a different clue: which port on the router it shows up on and whether there's a switch behind it.

An "intruder" could be a visitor's phone, one of my own devices with a new private Wi-Fi address or a guest whose access has expired. That's why I don't automatically cut it off. I don't draw the intruder sitting in my office chair either. I know **which router the device connected to**, not which room it's in.

## Making sure all six nodes stay on Ethernet

Back to the phone in my office. There are two links to think about. One goes from the phone to the office node. The other connects that node to the rest of the network. That second link is called the *backhaul*.

I spread the ASUS routers over four floors so every device would have an access point nearby. If the node itself has to reach another floor over Wi-Fi, I'm back to worrying about distance, walls and concrete floors. And this time **every client on that node** shares the link.

I'd rather have the office fall back to Wi-Fi than lose the connection altogether. I just don't want it to stay that way without me knowing.

So every time it takes a reading, `jcho-red` checks how each of the six nodes reaches the main router. My dashboard shows one of three things:

| Link | What it means in my house |
|---|---|
| **Wired** | What I expect to see on all six nodes. |
| **Wi-Fi** | Highlighted in yellow even if the node is working. I follow the cable back, checking any switches along the way. |
| **Unknown** | The readings are missing or disagree. Before I go looking for a cable, I check whether I could read the node at all. |

Home Assistant gets the state of each link too. This is a periodic check. It doesn't force the router to use Ethernet, and if the link drops and comes back between readings, I might miss it.

## My network as a tree and a map

### The tree: what each node depends on

In the *Tree* tab I've hidden the client devices so you can see just the routers and switches. Look for my office (*Despacho*) near the bottom, just above the garage.

<figure class="cs-vista cs-zoom">
<input type="checkbox" id="cs-ampliar">
<label for="cs-ampliar">Zoom in on the tree</label>
<div tabindex="0" role="region" aria-label="Network tree. Scroll when zoomed in.">
<img src="/blog/media/home-assistant-3d-network/arbol.webp" width="1170" height="1451" alt="LAN1 on the living room ASUS leads to a switch serving the attic and both bedrooms. LAN3 leads to the entrance hall node and another switch serving the office and garage." loading="lazy">
</div>
<figcaption>The office says "24 Wi-Fi · 0 wired". The line leading to it says "Wired". Both are right.</figcaption>
</figure>

The 24 are the devices using the office Wi-Fi. The zero means there are no wired clients on that router. And *Wired* on the left means **the ASUS itself is on Ethernet**. That's exactly what I wanted to check.

Follow the branches up the tree. The office and garage both run to a switch plugged into LAN1 on the entrance hall ASUS. That router, in turn, connects to LAN3 in the living room. The attic and both bedrooms hang off a different switch on LAN1 in the living room.

If the office and garage go down together, I know where to start looking. And if the entrance hall node is still up and running on Ethernet, I've already narrowed it down quite a bit.

<details markdown="1">
<summary>How I build the tree without drawing it by hand</summary>

If I ask a router which devices it sees on the port that connects it to the rest of the house, the answer is, roughly, the rest of the house. So first I work out which port it sees the main router on. I don't assume it's the one labeled WAN.

Then I compare what the other routers see. If two different physical devices show up on the same port and there's no other ASUS in between, the cable must branch somewhere. That's where I draw a *switch*. I work it out afresh on every reading. If I move a node, the tree changes without my having to edit a diagram.

I'm inferring the switch is there. I can't read its ports. Two switches in a row can look like one, and if there's only one active device behind a switch I might not even know it's there.

</details>

### The map: what's connected to each router

Expand all the devices and the tree gets very long. To see everything at a glance I prefer this map. The seven routers and the links between them are in the middle. Around the outside are the devices, grouped by the router they connect to.

<figure class="cs-vista cs-mapa">
<input type="checkbox" id="cs-cables">
<label for="cs-cables">Trace the two cables</label>
<div>
<img src="/blog/media/home-assistant-3d-network/mapa.webp" width="1080" height="1080" alt="The jcho-red map. The office and garage routers share a switch in the entrance hall. From there the link runs to the entrance hall ASUS and then to the living room." loading="lazy">
<svg viewBox="0 0 1080 1080" aria-hidden="true">
<g fill="none" stroke="#47efc0" stroke-width="8">
<path d="M814 415 618 319 810 673 M618 319 412 268 540 540"/>
<g fill="#0d1428">
<circle cx="814" cy="415" r="24"/><circle cx="810" cy="673" r="24"/>
<circle cx="412" cy="268" r="24"/><circle cx="540" cy="540" r="30"/>
<rect x="596" y="297" width="44" height="44" rx="8" fill="#ffbf4a" stroke="#ffbf4a"/>
</g>
</g>
<g fill="white" stroke="#0d1428" stroke-width="14" paint-order="stroke" text-anchor="middle" font-size="42" font-weight="700">
<text x="412" y="207">Entrance hall</text><text x="618" y="264" fill="#ffcf72">Switch</text>
<text x="540" y="634">Living room</text><text x="855" y="366">Office</text><text x="810" y="760">Garage</text>
</g>
</svg>
</div>
<figcaption>The map in jcho-red, with the device names removed. On the outer ring, squares are wired and colored circles are on Wi-Fi. I captured the tree, the map and the demo at different times.</figcaption>
</figure>

Here, green, yellow and red tell me how good each Wi-Fi client's signal is. Gray is for disconnected devices and purple for intruders. I can see whether one device has a poor signal or half a branch is red. In the latter case, I'd check the node before going through the devices one by one.

## How I tell if Wi-Fi is working on each node

My AiMesh network changes channels automatically several times a day. I usually don't notice. But one night, as all seven routers switched from channel 9 to channel 7, **the 2.4 GHz radio on the entrance hall router froze**. Every device on that band on that node lost its connection.

The ASUS was still on Ethernet, it answered over SSH and the cameras on 5 GHz were working perfectly. As far as `jcho-red` was concerned, the router was green. And when I asked the ASUS itself, it reported four clients on each band. Look at the last column:

| Band | Connected according to the ASUS | Recently active |
|---|---:|---:|
| 2.4 GHz | 4 | **0** |
| 5 GHz | 4 | **4** |

Of the eleven devices I was missing, four still showed up as connected, some even with a good signal. But no traffic was getting through. I rebooted the node and all eleven came back, still on channel 7.

I don't want Home Assistant to alert me every time the mesh changes channels. I want it to alert me **if the devices lose their connection and don't come back**.

To catch it next time, `jcho-red` now checks each band on each node separately. It compares the devices that are usually there, the ones the router says are connected and the ones I'm still hearing from. I didn't have to ask the routers a single extra question. I was already collecting the data.

If several of the regulars suddenly go quiet, Home Assistant sends an alert to my phone. While the problem lasts, `jcho-red` stops updating the list of regulars. Otherwise, given enough time, an outage would become the new normal.

## Live security cameras

In the first two videos of the house, if there was a car in the garage it was because a camera could see it and [Frigate](https://github.com/blakeblackshear/frigate) had recognized it. To see what the camera saw, I had to go somewhere else.

Now I can open any of the 13 cameras by clicking where it's mounted in the house. The live video comes straight to my browser over WebRTC. I can open several at once and turn the house around, pull the floors apart or hide the walls without losing sight of the feeds.

<figure><img src="/blog/media/home-assistant-3d-network/multicamara.webp" alt="Four simulated camera feeds open at once. Three float over the house with its walls hidden and a smaller one sits in the top right corner." loading="lazy"><figcaption>The patio, the attic and the living room. See the fourth one parked in the top right corner? The camera's out of view. Its video isn't.</figcaption></figure>

When I expand a feed, I get the controls that camera supports: look left or right, up or down, zoom in… That's *PTZ*, short for *pan, tilt, zoom*. I can also send the camera back to a saved position.

<figure class="cs-ptz"><img src="/blog/media/home-assistant-3d-network/mandos.webp" alt="A close-up of the direction arrows and zoom controls for the living room camera in the simulator." loading="lazy"><figcaption>The living room camera controls.</figcaption></figure>

The test patterns come from the [demo editor](/blog/home-assistant-3d-house/#a-demo-editor). In simulated mode I can show you the video windows and controls without broadcasting what's going on at home or moving the real cameras.

## One house, three networks

### Bluetooth: who can hear me?

My phone can still be connected to the entrance hall ASUS when I'm already in the office. So while a router gives me a clue where to look for an unknown device, I don't use it to decide which room I'm in.

For that, I combine what the 21 Bluetooth receivers around the house pick up from my phone. In the demo, four lines run from each person to the receivers that contributed most to locating them. The thicker the line, the more that receiver counted in the calculation.

Try swapping the two of us for the things we track.

<figure class="cs-vista cs-cambio">
<input type="checkbox" id="cs-objetos">
<label for="cs-objetos">Swap people for AirTags</label>
<div>
<img src="/blog/media/home-assistant-3d-network/personas.webp" alt="Two people in the 3D house, one in the bedroom and one in the office, with lines to the Bluetooth receivers." loading="lazy">
<img src="/blog/media/home-assistant-3d-network/airtags.webp" alt="AirTag pins replace the people. Several appear next to the car and the stairs in the basement." loading="lazy">
</div>
<figcaption>Two shots from the demo, less than a second apart. Watch what happens next to the car.</figcaption>
</figure>

That's a lot more lines. There are two of us, but between the keys, the backpack, the suitcase and everything else, we have **eleven AirTags**.

I've written about [how my Bluetooth trilateration engine works](/blog/bluetooth-trilateration/) and [what it took to convince it that the car key didn't live in the garage](/blog/airtags-home-assistant/).

### Zigbee: how good is the whole route?

Night falls and I turn on the last network in the demo, Zigbee. The lines mean something different again.

A battery-powered motion sensor sends a message when someone walks past. For that message to reach Home Assistant, the sensor doesn't have to talk directly to the coordinator, the entry point to my Zigbee network. It can send the message to a neighbor that acts as a repeater, which passes it on to another, and so on until it reaches the coordinator.

<figure><img src="/blog/media/home-assistant-3d-network/zigbee.webp" alt="The house at night, with Zigbee mesh links crossing all four floors and converging in the basement." loading="lazy"><figcaption>11:30 pm on the demo clock. One coordinator, 47 repeaters and 60 end devices.</figcaption></figure>

Of the 108 devices in the picture, I picked an Aqara motion sensor. Here are the three hops on its route:

<figure class="cs-zigbee">
<div>
<span>Sensor</span><b>255</b><span>Repeater</span><b>122</b><span>Repeater</span><b>38</b><span>Coordinator</span>
</div>
<figcaption>From the sensor to the coordinator. The three link quality readings come from the demo data. In the house you see the result as a color.</figcaption>
</figure>

The first hop scores 255 out of 255. As good as it gets. The next one, 122. And the last one, **38**. If I only checked how well the sensor got along with its neighbor, I'd be quite happy.

I color the route by the weakest link I have a reading for. That's why it shows up in orange. If I wanted to improve it, before peeling the sensor off the wall I'd go and see what's between the last repeater and the coordinator.

<details markdown="1">
<summary>How to read the Zigbee map</summary>

Those numbers are *LQI* (Link Quality Indicator) values for individual links. They're neither dBm nor percentages. A dashed line joins an end device to its parent. Solid lines show the links between repeaters on the way to the coordinator. Gray means I'm missing data. It's a snapshot of the routes the network knows about, not a trace of each message.

</details>

### Switch networks without moving the house

I've brought the daylight back and left the camera in one spot. Look in the basement, to the right of the car, and switch networks.

<figure class="cs-capas">
<fieldset>
<legend class="sr-only">Network shown in the house</legend>
<input class="sr-only" type="radio" name="cs-red" id="cs-wifi" checked><label for="cs-wifi">Wi-Fi</label>
<input class="sr-only" type="radio" name="cs-red" id="cs-ble"><label for="cs-ble">Bluetooth</label>
<input class="sr-only" type="radio" name="cs-red" id="cs-zb"><label for="cs-zb">Zigbee</label>
<div><img src="/blog/media/home-assistant-3d-network/wifi.webp" alt="Devices grouped around the seven ASUS routers." width="1080" height="1080" loading="lazy"><p>Which router is each device connected to?</p></div>
<div><img src="/blog/media/home-assistant-3d-network/capa-bluetooth.webp" alt="Lines connect each person and AirTag to the receivers that contributed most to locating them." width="1080" height="1080" loading="lazy"><p>Which receivers heard me and helped work out where I am?</p></div>
<div><img src="/blog/media/home-assistant-3d-network/capa-zigbee.webp" alt="Routes converge on the coordinator in the basement, some passing through several repeaters." width="1080" height="1080" loading="lazy"><p>How does a sensor's message get to the coordinator?</p></div>
</fieldset>
</figure>

## Do I still envy UniFi?

I'd still love to have all this out of the box. Especially when I update the firmware on the ASUS routers and have to check I can still get the readings I need from all seven.

But for what I set out to do, I no longer need to open the ASUS web interface. If a connection catches my eye in the 3D house, I check its history, pick a node in `jcho-red` and see how it worked out.

<style>
.body details { border: 1px solid var(--border); border-radius: 16px; background: var(--tile2); padding: 0 20px; }
.body details[open] { padding-bottom: 18px; }
.body details > * + * { margin-top: 1em; }
.body summary { cursor: pointer; padding: 15px 0; font-weight: 700; color: var(--fg); }
.body .cs-ptz img { max-width: 454px; }
.cs-aviso > div { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; }
.body .cs-aviso img { max-width: 288px; margin: 0; }
.cs-vista, .cs-capas { text-align: center; }
.cs-vista input { width: 18px; height: 18px; vertical-align: middle; cursor: pointer; accent-color: var(--a1); }
.cs-vista label, .cs-capas label { display: inline-block; cursor: pointer; padding: 10px 6px; font-weight: 700; color: var(--fg); font-size: 15px; }
.cs-vista > div, .cs-capas fieldset > div { margin-top: 8px; }
.cs-mapa > div { position: relative; background: #0d1428; border-radius: 18px; }
.cs-mapa svg { position: absolute; inset: 0; width: 100%; opacity: 0; }
.cs-mapa img, .cs-mapa svg { transition: opacity .25s; }
.cs-mapa input:checked ~ div img { opacity: .19; }
.cs-mapa input:checked ~ div svg { opacity: 1; }
.cs-cambio input:checked ~ div img:first-child, .cs-cambio input:not(:checked) ~ div img + img { display: none; }
.cs-capas fieldset { border: 0; min-width: 0; }
.cs-capas label { padding: 10px clamp(6px, 2vw, 20px); border-radius: 12px; background: var(--tile2); }
.cs-capas input:checked + label { background: #5345cf; color: white; }
.cs-capas input:focus-visible + label { outline: 2px solid var(--a1); outline-offset: 2px; }
.cs-capas fieldset > div { display: none; }
#cs-wifi:checked ~ div:nth-of-type(1), #cs-ble:checked ~ div:nth-of-type(2), #cs-zb:checked ~ div:nth-of-type(3) { display: block; }
.cs-capas p { margin-top: 10px; color: var(--fg); font-weight: 650; }
.cs-zoom > div { overflow: auto; border-radius: 18px; }
.cs-zoom input:checked ~ div { max-height: 75vh; }
.cs-zoom input:checked ~ div img { width: auto; max-width: none; }
.cs-zigbee > div { display: grid; align-items: center; padding: 24px 12px; background: var(--tile2); border: 1px solid var(--border); border-radius: 18px; text-align: center; font-size: 14px; font-weight: 650; }
.cs-zigbee > div { grid-template-columns: auto 1fr auto 1fr auto 1fr auto; gap: 6px; }
.cs-zigbee b { padding: 3px; border-radius: 8px; color: #101629; font: 700 16px var(--mono); background: #56e0b2; }
.cs-zigbee b:nth-of-type(2) { background: #f8d96c; }
.cs-zigbee b:last-of-type { background: #ffa85e; }
@media (max-width: 640px) {
  .cs-vista label, .cs-capas label { font-size: 14px; }
  .cs-zigbee > div { grid-template-columns: 1fr; justify-items: center; }
  .cs-zigbee b { width: 56px; }
}
</style>
