# My Dream HF Contest Station: Two Towers, Eleven Antennas, One Suburban Lot

*Hi, My name is Handiko, YB1SDL. This station doesn't exist yet. But if I could start from an empty lot in Indonesia, with two towers and DX contests in mind, this is what I'd build.*

**[>> 3D Viewer <<](https://handiko.github.io/Dream-Station/station_3d.html)**

![The whole station from the west](images/overview.jpg)

---

## Why I did this

Every contester has this station somewhere in his head. Mine kept changing every time I thought about it, so I decided to finally put it down properly: real antennas, real dimensions, real positions on a real-sized lot, and an antenna model to tell me when I'm fooling myself.

Contesting from Indonesia has its own shape. Japan is easy. Europe is where the big pile of prefixes and multipliers is. North America is difficult: it only opens for a few hours, and you'd better be ready when it does. And on the low bands my problem was never being heard. I have a linear amplifier. My problem is **hearing**.

So the question I wanted to answer is: **if I build from the ground up, and only get two towers, what's the best contest station I can fit on one suburban lot?**

A warning before we start: nothing here is built. The gain numbers come from an NEC2 antenna model with simplified yagis, and the tower steel is an estimate. It's a dream station, but I tried to keep the dream honest. I also use a few antenna words (stack, take-off angle, detuning, diversity...). I'll explain each one the first time it shows up.

---

## What I'm optimizing for

- **DX contests and classic-band DXing.** That means 160, 80, 40, 20, 15 and 10 m. The WARC bands are a bonus: 30, 17 and 12 m get something decent, but they never win an argument.
- **SOAB and Multi-One.** Single Operator All Band needs every band ready at any moment. Multi-One also wants a second radio hunting multipliers while the first one is running.
- **My favourite contests: CQ WPX and Oceania DX.** In WPX the multiplier is prefixes, and nobody has more prefixes than Europe.

And the constraints:

- **Two towers only.** But I can go as high as makes sense, so I do: **40 m and 36 m**.
- **Free-standing, no guy wires.** The lot is 30 × 40 m with a house on it. There's no room for guys, and I don't want them near the neighbours.
- **Antennas may hang over the border, but not more than 5 m.**
- **The neighbourhood will fill up.** Few houses now, many in a few years. Every one of them brings switching power supplies.

---

## The rule I followed

> Fix what I know I'll need. Rotate only what fills the gaps.

In a contest I already know where the points are. From here Europe is at 310–327° and Japan is at 31°. Those directions don't move. So why wait for a rotator?

Fixed beams give me both directions *at the same time*, at the press of a button. The rotating beam is then free for everything else: a multiplier in Africa, a VK, South America long after I should have been asleep.

![Which way the two fixed stacks point](images/fig_headings.svg)

The coloured wedges are ±30° around each stack. At the edge of a wedge the signal is down by roughly 3 dB. That's half an S-unit, so I don't lose sleep over it.

---

## Part 1: the lot, and where the towers go

![Site plan](images/fig_site_plan.svg)

Two towers full of aluminium don't like each other. The further apart they are, the less they disturb each other, and the longest line in a rectangle is its diagonal. So Tower A stands in the north-east, Tower B in the south-west, and there's about **36 m** between them.

It matters *which* diagonal, though. With Tower A in the NE, the EU stack fires north-west straight over the border, with **nothing in front of it**. The JA/NA stack isn't that lucky: Tower A stands 36 m ahead of it, only about 8° off its heading. That sounds bad, but the model says it costs very little (numbers below). On the other diagonal the EU stack is the one looking at a tower, and it loses 0.3–0.8 dB, and up to 2.1 dB if I also put the rotating tribander on the wrong tower.

On this diagonal, with everything installed, the model says:

- The EU stack changes by **±0.1 dB**. That's nothing.
- The JA/NA stack loses **0 to 0.5 dB**, whatever direction the rotating tribander points.
- With 1.5 kW into one stack, the other one picks up about **1 W** on the same band. Good news for the second radio, but a watt is still a lot for a receiver, so it needs protection.

The house goes in the south-east, out of the way of both.

---

## Part 2: the two towers, top to bottom

![Heights of all the antennas, both towers drawn side by side](images/fig_heights.svg)

| Antenna | Height | Tower | Moves? |
|---|---|---|---|
| 80 m rotary dipole (OB1-80+) | 46 m | A | Rotates |
| 40 m 3-element yagi (OB3-40) | 41.5 m | A | Rotates, same mast |
| EU stack, 2 × OB16-3 | 34 m and 20 m | A | Fixed on 320° |
| Horizontal RX flag, 160/80 m | 44 m | B | Rotates |
| 17/12 m, 2 elements each (OB4-2WARC) | 41 m | B | Rotates, same mast |
| Tribander OB21-3 | 37.5 m | B | Rotates, same mast |
| JA/NA stack, 2 × OB16-3 | 30 m and 16 m | B | Fixed on 30° |
| 30 m tube dipole | 27 m | A | Fixed on 320° / 140° |
| 160 m sloping wire | 32 m down to the ground | between | Fixed |

Only **two rotators** in the whole station, one on top of each tower. Everything below them stays where it is, so there's no ring rotator halfway up a tower waiting to break on a contest weekend.

### The 30 m dipole, second attempt

My first idea was a wire dipole hanging between the towers. Then I thought about the coax. A feedline pulling down in the middle of a tight wire, moving in the wind day and night, is a break waiting to happen.

So 30 m now gets a **fixed dipole made of aluminium tubing**, about 14.2 m long, on a short bracket on Tower A. It sits at 27 m, exactly halfway between the two EU yagis, and the coax runs straight down the tower. It's parallel to their elements, so I checked if they mind: the EU stack changes by **0.3 dB at most**. I can live with that.

![The fixed 30 m tube dipole on Tower A](images/dipole_30m.jpg)

It favours Europe on one side and Australia on the other. Japan falls near the weak ends, but Japan is easy :)

### Is the height worth it?

On the low bands, very much. Compared with the same antenna at 31.5 m:

- the 40 m yagi at 41.5 m gains **2.2 dB** at a 5° take-off angle,
- the 80 m dipole at 46 m gains **4.5 dB** at 5°.

The **take-off angle** is how high above the horizon the signal leaves. DX usually lives at the low angles, and height is how you get there. You can't buy 4.5 dB on 80 m with an amplifier if you're already at the limit.

That's why the low-band antennas get the tallest tower.

![The top of Tower A](images/tower_a_top.jpg)

---

## Part 3: the stacks

A **stack** is two identical yagis, one above the other, on the same heading. People usually say "a stack gives you more gain". True, but for a contester that's only half of the story. The other half is that a stack lets you **choose your take-off angle**.

Here is the EU stack in the model, in dBi:

| Band and angle | Upper only (34 m) | Lower only (20 m) | Both |
|---|---|---|---|
| 20 m, 5° | 11.7 | 8.0 | **13.2** |
| 15 m, 5° | 14.8 | 11.8 | **16.9** |
| 10 m, 5° | 15.5 | 14.5 | **17.8** |
| 10 m, 10° | 5.7 | **13.7** | 6.3 |

Look at the last row. When 10 m opens at a higher angle, the big, high, beautiful yagi is **8 dB worse** than the one at 20 m, and running both doesn't save it. A high antenna has holes in its pattern, and sometimes Europe is sitting right in one.

So each tower gets a relay box with three positions: **upper / lower / both**. During a run I just flip through them and keep the loudest one.

### Why the yagis hang in front of the tower

An OB16-3 has 16 elements on a 10 m boom. That's an element every 70 cm or so, and a free-standing tower can't pass between them. So each fixed yagi sits on a braced steel arm, **6.8 m in front of the tower**, with the tower behind the reflector where the model says it does no harm.

![One of the EU yagis on its arm](images/eu_arm.jpg)

The two yagis of a pair must sit **exactly one above the other**. If one is 6 m ahead of the other and I don't correct it with extra coax, the stack loses 3 dB on 20 m and 9 to 14 dB on 15 and 10 m. Same coax, same length, same feedpoint polarity. No shortcuts here.

---

## Part 4: the rotating tribander

![The top of Tower B](images/tower_b_top.jpg)

The OB21-3 on top of Tower B is the biggest toy of the station: 21 elements on a 14.1 m boom. It covers every direction the stacks don't, and it can join in on Europe when I want a second antenna there.

It's also the one choice that's **still open**. It weighs 108 kg and catches 2,000 N of wind at 130 km/h, which is about double an OB16-3. Its 8.2 m turning radius even forced me to move Tower B to 3.5 m from the borders, just to respect my own 5 m overhang rule. It now hangs over by 4.7 m.

Since the stacks do most of the work, a smaller tribander would probably cost me very few QSOs. But it's a dream station :)

---

## Part 5: the low bands, where hearing is everything

### 40 m

Three elements at 41.5 m. This is the band that carries the night, and in WPX a QSO with another continent on 40, 80 or 160 m is worth 6 points instead of 3.

### 80 m

A loaded rotary dipole at 46 m, switched between the band segments. It isn't a yagi, and I'm fine with that: it's horizontal, it's high, and it's enough to be heard.

### 160 m

About 38 m of wire, sloping from the middle of a rope between the towers down to a matching box in the north-west corner. Heavy radials go out to every border. It gives between **+1.0 dBi** (to Europe) and **−1.4 dBi** (to the US west coast) at 20°. If I later **detune** Tower A, which means making its steel "invisible" on 160 m, the west coast improves to +0.9 dBi.

### The receive flag

This is the odd one out. At 44 m, on top of everything on Tower B, sits a **horizontal Waller flag**: two small wire loops on a non-metallic boom, 5 m apart. As a transmit antenna it would be terrible. As a receive antenna it's the ear of the station.

Why not a four-square receive array, like the big stations have? Because of the neighbours. Household noise comes from low down and very close by, and a vertical array on my own lot stands right in the middle of it. In the model, an on-lot four-square on 160 m was **more than 30 dB worse** than a horizontal flag on a 24 m mast, once I put noisy houses all around the lot. A great antenna in the wrong place is a bad antenna.

There's one catch: when I listen on 80 m with the flag, the 80 m dipole must be disconnected by a relay. Left connected, it spoils the flag's pattern.

---

## Part 6: two ears are better than one

With two phase-locked receivers in the radio, I can listen on two antennas at once, one in each ear. Signals fade, but they rarely fade on both antennas at the same moment. That's **diversity reception**, and this layout gives it to me almost for free:

| Band | Left ear | Right ear | Is it worth it? |
|---|---|---|---|
| 20/15/10 m | EU stack (Tower A) | Tribander on 320° (Tower B) | Yes, the best use of it |
| 40 m | 3-element yagi | RX flag | Useful to Europe, if the flag's preamp covers 7 MHz |
| 80 m | Rotary dipole | RX flag | Probably little: they're too close together in wavelengths |
| 160 m | RX flag | Sloping wire | Only while there are few houses around |

In theory, one antenna spends 9.5 % of the time in fades deeper than 10 dB. Two good independent ones spend 1–2 %. That's a lot of repeats I don't have to ask for.

---

## Part 7: how I'd use it in a contest

**SOAB:** run Europe on the EU stack, and send a quick CQ to Japan or the US on the other stack without touching a rotator. The tribander parks wherever the next multiplier is.

**Multi-One:** the run radio takes one tower and the multiplier radio takes the other. With only about 1 W crossing between the stacks, plus band-pass filters and a proper interlock, both can live on the same lot. The Multi-One rules differ from contest to contest, so read them before you plan the second radio.

| Target | Bearing | 20/15/10 m antenna |
|---|---|---|
| Europe | 310–327° | EU stack |
| Japan | 31° | JA/NA stack |
| North America, midwest | 22° | JA/NA stack |
| North America, east coast | 2° | JA/NA stack, about 3 dB down, or the tribander |
| North America, west coast | 52° | JA/NA stack, 1–2 dB down |
| Hawaii | 69° | Tribander |
| Australia, Africa, South America | 131°, 245°, 215° | Tribander |

---

## Part 8: what it looks like from the ground

Numbers are nice, but I wanted to know what I'd be *living* with. So this station also exists as a 3D model, with the towers, booms and elements close to their real sizes. Open **[station_3d.html](https://handiko.github.io/Dream-Station/station_3d.html)** in a browser to walk around it and turn the antennas yourself.

From the road:

![From the road](images/from_the_road.jpg)

From the garden, looking up at Tower A:

![Looking up at Tower A from the garden](images/garden_eye_level.jpg)

And from a neighbour's roof, once the empty lots are filled:

![The station seen over the neighbours' roofs](images/garden_neighbours.jpg)

To me it's beautiful. I'm aware the neighbours may use another word.

---

## What I don't know yet

This is the honest part.

- **The towers aren't designed.** My sketch has a 0.5 m wide top and a base of about 3 m. A structural engineer has to do the real thing, with the real soil and the real wind.
- **The loads are serious.** At 130 km/h the antennas alone push with about **3.8 kN** on Tower A and **4.5 kN** on Tower B (with the OB21-3). The arms, the masts and the towers themselves come on top of that.
- **A 40 m tower doesn't fit inside a 30 × 40 m lot if it falls.** That's the real reason the steel and the foundation are the last place to save money.
- **The gain numbers are from simplified yagis**, not from OptiBeam's own files. I trust the *differences* more than the absolute values.
- **The OB21-3 hasn't been modelled.** The interaction numbers used a smaller tribander, with Tower B half a metre closer to the corner. I expect small changes, but expecting isn't testing.
- **I haven't measured the noise** at the lot. A few evenings with a receiver there would tell me more than any model.

**PLEASE CHECK YOUR LOCAL RULES.** Towers this high need permits, and possibly aviation clearance. And talk to your neighbours before the crane arrives, not after.
