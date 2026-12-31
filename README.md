# My Dream HF Contest Station: Two Towers, Ten Antennas, One Suburban Lot

*Hi, My name is Handiko, YB1SDL. This station doesn't exist yet. But if I could start from an empty lot in Indonesia, with two towers and DX contests in mind, this is what I'd build.*

**[>> 3D Viewer <<](https://handiko.github.io/Dream-Station/station_3d.html)**

![The whole station from the west](images/overview.jpg)

---

## Why I did this

Every contester has this station somewhere in his head. Mine kept changing every time I thought about it, so I decided to finally put it down properly: real antennas, real dimensions, real positions on a real-sized lot, and an antenna model to tell me when I'm fooling myself.

Contesting from Indonesia has its own shape. Japan is easy. Europe is where the big pile of prefixes and multipliers is. North America is difficult: it only opens for a few hours, and you'd better be ready when it does. And on the low bands my problem was never being heard. I have a linear amplifier. My problem is **hearing**.

So the question I wanted to answer is: **if I build from the ground up, and only get two towers, what's the best contest station I can fit on one suburban lot?**

A warning before we start: nothing here is built. The gain numbers come from an NEC2 antenna model with simplified yagis, and the tower loads are my rough estimate. It's a dream station, but I tried to keep the dream honest. I also use a few antenna words (stack, take-off angle, detuning, diversity...). I'll explain each one the first time it shows up.

---

## What I'm optimizing for

- **DX contests and classic-band DXing.** That means 160, 80, 40, 20, 15 and 10 m. The WARC bands are a bonus: 30, 17 and 12 m get something decent, but they never win an argument.
- **SOAB and Multi-One.** Single Operator All Band needs every band ready at any moment. Multi-One also wants a second radio hunting multipliers while the first one is running.
- **My favourite contests: CQ WPX and Oceania DX.** In WPX the multiplier is prefixes, and nobody has more prefixes than Europe.

And the constraints:

- **Two towers only.** But I can go as high as makes sense, so I do: **44.5 m and 33.4 m**.
- **Free-standing, no guy wires.** The lot is 30 × 40 m with a house on it. There's no room for guys, and I don't want them near the neighbours.
- **Antennas may hang over the border, but not more than 5 m.**
- **The neighbourhood will fill up.** Few houses now, many in a few years. Every one of them brings switching power supplies.

---

## The rule I followed

> Fix what I know I'll need. Rotate only what fills the gaps.

In a contest I already know where the points are. From here Europe is at 310–327° and Japan is at 31°. Those directions don't move. So why wait for a rotator?

Fixed beams give me both directions *at the same time*, at the press of a button. The rotating beam is then free for everything else: a multiplier in Africa, a VK, South America long after I should have been asleep.

![Which way the fixed beams point](images/fig_headings.svg)

The coloured wedges are ±30° around each heading. At the edge of a wedge the signal is down by roughly 3 dB. That's half an S-unit, so I don't lose sleep over it.

---

## Part 1: the lot, and where the towers go

![Site plan](images/fig_site_plan.svg)

Two towers full of aluminium don't like each other. The further apart they are, the less they disturb each other, and the longest line in a rectangle is its diagonal. So Tower A stands in the north-east, Tower B in the south-west, and there's about **36 m** between them.

It matters *which* diagonal, though. With Tower A in the NE, the EU stack fires north-west straight over the border, with **nothing in front of it**. The JA/NA beam isn't that lucky: Tower A stands 36 m ahead of it, only about 8° off its heading. That sounds bad, but the model says it costs very little (numbers below). On the other diagonal the EU stack is the one looking at a tower, and it loses 0.3–0.8 dB, or even more with a rotating tribander in the wrong place.

I modelled the interactions on an earlier version of this plan, with the towers in the same places. It said:

- The EU stack changes by **±0.1 dB**. That's nothing.
- The JA/NA beams lose **0 to 0.5 dB**.
- With 1.5 kW into the EU stack, the JA/NA antennas pick up about **1 W** on the same band. Good news for the second radio, but a watt is still a lot for a receiver, so it needs protection.

The house goes in the south-east, out of the way of both.

---

## Part 2: the two towers, top to bottom

![Heights of all the antennas, both towers drawn side by side](images/fig_heights.svg)

| Antenna | Height | Tower | Moves? |
|---|---|---|---|
| 80 m rotary dipole (OB1-80+) | 48 m | A | Rotates |
| 40 m 3-element yagi (OB3-40) | 45 m | A | Rotates, same mast |
| EU stack, 2 × OB16-3 | 34 m and 20 m | A | Fixed on 320° |
| 30 m tube dipole | 27 m | A | Fixed on 320° / 140° |
| Horizontal RX flag, 160/80 m | 38 m | B | Rotates |
| 17/12 m, 2 elements each (OB4-2WARC) | 36 m | B | Rotates, same mast |
| Tribander OB16-3 | 34 m | B | Rotates, same mast |
| JA/NA beam, OB16-3 | 21 m | B | Fixed on 30° |
| 160 m sloping wire | 32 m down to the ground | between | Fixed |

Only **two rotators** in the whole station, one on top of each tower. Everything below them stays where it is, so there's no ring rotator halfway up a tower waiting to break on a contest weekend.

### Real towers this time

My first sketch used towers that only existed in my head. Now I've picked two real ones from **Create Design** in Japan, which several of my friends already use:

| | Tower A | Tower B |
|---|---|---|
| Model | KT45SR | KT35SR |
| Height | 44.5 m | 33.4 m |
| Width of one face at the base | 4.64 m | 2.78 m |
| Weight | 2,250 kg | 1,190 kg |
| Rated antenna area at 45 m/s | 2.5 m² | 3.6 m² |

They're triangular, and only about 40 cm wide at the top. That changed the plan. The mast can't be thicker than 61 mm, so the antennas on top have to sit low and close together. And Tower B can't carry everything I first wanted, so the big OB21-3 is gone, and so is the yagi I had at 16 m.

Honestly? I like it better this way.

![The foot of Tower A, with a detuning wire on the right](images/tower_base.jpg)

### The 30 m dipole, second attempt

My first idea was a wire dipole hanging between the towers. Then I thought about the coax. A feedline pulling down in the middle of a tight wire, moving in the wind day and night, is a break waiting to happen.

So 30 m now gets a **fixed dipole made of aluminium tubing**, about 14.2 m long, on a short bracket on Tower A. It sits at 27 m, exactly halfway between the two EU yagis, and the coax runs straight down the tower. It's parallel to their elements, so I checked if they mind: the EU stack changes by **0.3 dB at most**. I can live with that.

![The fixed 30 m tube dipole on Tower A](images/dipole_30m.jpg)

It favours Europe on one side and Australia on the other. Japan falls near the weak ends, but Japan is easy :)

### Is the height worth it?

On the low bands, very much. Compared with the same antenna at 31.5 m:

- the 40 m yagi at 45 m gains **2.8 dB** at a 5° take-off angle,
- the 80 m dipole at 48 m gains **4.9 dB** at 5°.

The **take-off angle** is how high above the horizon the signal leaves. DX usually lives at the low angles, and height is how you get there. You can't buy 4.9 dB on 80 m with an amplifier if you're already at the limit.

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

So the stack gets a relay box with three positions: **upper / lower / both**. During a run I just flip through them and keep the loudest one.

### Why the yagis hang in front of the tower

An OB16-3 has 16 elements on a 10 m boom. That's an element every 70 cm or so, and a free-standing tower can't pass between them. So each fixed yagi sits on a braced steel arm, **6.3 m in front of the tower**, with the tower behind the reflector where the model says it does no harm.

![One of the EU yagis on its arm](images/eu_arm.jpg)

The two yagis of a pair must sit **exactly one above the other**. If one is 6 m ahead of the other and I don't correct it with extra coax, the stack loses 3 dB on 20 m and 9 to 14 dB on 15 and 10 m. Same coax, same length, same feedpoint polarity. No shortcuts here.

I also checked if the EU stack should go 3 to 5 m higher. It gains up to 0.7 dB on 20 m, loses about the same on 10 m, and the tower gets thinner up there. So it stays at 34 and 20 m.

---

## Part 4: the rotating tribander

![The top of Tower B](images/tower_b_top.jpg)

On top of Tower B sits a rotating OB16-3, the same model as the fixed ones. It covers every direction the fixed beams don't, and it can join in on Europe when I want a second antenna there.

But it has a second job. When I turn it to 30°, it teams up with the fixed OB16-3 at 21 m, and the two become a **JA/NA stack**. Towards Japan, reception in the model stays between 2.6 dB worse and 1.4 dB better than two fixed yagis at 30 and 16 m, with one antenna less on the tower.

There's a price, of course. While it points at Japan, it isn't chasing multipliers. And because the fixed yagi hangs 6.3 m ahead of the mast, its coax has to be longer by exactly that delay (about 5.4 m of extra coax with a velocity factor of 0.85).

---

## Part 5: the low bands, where hearing is everything

### 40 m

Three elements at 45 m. This is the band that carries the night, and in WPX a QSO with another continent on 40, 80 or 160 m is worth 6 points instead of 3.

### 80 m

A loaded rotary dipole at 48 m, switched between the band segments. It isn't a yagi, and I'm fine with that: it's horizontal, it's high, and it's enough to be heard.

### 160 m

About 38 m of wire, sloping from the middle of a rope between the towers down to a matching box in the north-west corner. Heavy radials go out to every border.

I could have fed one of the towers instead, with a gamma match. The model says it works. But I like the wire. It's classic, and it's also about 3 dB stronger to Europe.

It needs one trick, though. On 160 m, 40 m of steel is not a support, it's an antenna. If I leave the towers alone, they steal the signal, and Europe drops to somewhere between **−4 and −10 dBi**. (An earlier version of this page said +1.0 dBi without any trick. A better model proved me wrong.)

So each tower gets a **detuning wire**: one thin wire, 1 m away from the steel, with an adjustable capacitor at the bottom. Tuned right, it makes the tower almost invisible on 160 m:

| Gain at 20° | Europe | US east coast | Japan | US west coast |
|---|---|---|---|---|
| Towers left alone | −4 to −10 dBi | −1 to −4 dBi | about 0 dBi | about +1 dBi |
| Both towers detuned | **+1.6 dBi** | **+2.1 dBi** | **+1.7 dBi** | **+0.9 dBi** |

"Tuned right" is the important part. A capacitor that is 5% off can cost me 2 to 3 dB to Europe, and more to Japan and the US. So I'll have to tune it on site, with all the antennas and cables in place.

### The receive flag

This is the odd one out. At 38 m, on top of everything on Tower B, sits a **horizontal Waller flag**: two small wire loops on a non-metallic boom, 5 m apart. As a transmit antenna it would be terrible. As a receive antenna it's the ear of the station.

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

**SOAB:** run Europe on the EU stack, and send a quick CQ to Japan or the US on the fixed yagi without touching a rotator. The tribander parks wherever the next multiplier is, or joins the Japan run.

**Multi-One:** the run radio takes one tower and the multiplier radio takes the other. With only about 1 W crossing between the towers, plus band-pass filters and a proper interlock, both can live on the same lot. The Multi-One rules differ from contest to contest, so read them before you plan the second radio.

| Target | Bearing | 20/15/10 m antenna |
|---|---|---|
| Europe | 310–327° | EU stack |
| Japan | 31° | JA/NA beam |
| North America, midwest | 22° | JA/NA beam |
| North America, east coast | 2° | JA/NA beam, about 3 dB down, or the tribander |
| North America, west coast | 52° | JA/NA beam, 1–2 dB down |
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

- **Tower A isn't approved yet.** By my rough estimate, with the EU stack on it, it's at about 80% of its limit at 130 km/h, but about 20% *over* at the 45 m/s in the catalogue. The catalogue also says nothing about antennas on the side of the tower. Create has to check it, including the twist from the arms, before I order anything.
- **The loads are serious.** At 130 km/h the antennas alone push with about **3.8 kN** on Tower A and **2.5 kN** on Tower B. The arms, the masts and the towers themselves come on top of that.
- **I don't have the foundation sizes.** The catalogue doesn't list them for these two models, and they depend on the soil anyway.
- **A 44.5 m tower doesn't fit inside a 30 × 40 m lot if it falls.** That's the real reason the steel and the foundation are the last place to save money.
- **The gain numbers are from simplified yagis**, not from OptiBeam's own files, and some come from earlier versions of this plan. I trust the *differences* more than the absolute values.
- **I haven't measured the noise** at the lot. A few evenings with a receiver there would tell me more than any model.

**PLEASE CHECK YOUR LOCAL RULES.** Towers this high need permits, and possibly aviation clearance. And talk to your neighbours before the crane arrives, not after.
