The full rules of LocksUnlocked, with numbers. The short version is in the [README](https://github.com/GreenAlen22/rorr-LocksUnlocked). Click a section to open it.

## Picking a lock

Walk up to a chest. Under the usual "Open chest" prompt you get a second one, "Pick lock". The key is F by default, D-pad up on a gamepad. Rebind it in Game settings > Mods tab > LOCKS UNLOCKED.

If you are short on gold, the "Open chest" prompt stays on screen with the price in red, so you can see both choices. Pressing it just plays the error sound, as in the base game.

Press "Pick lock" and a panel with the minigame opens at the top of the screen. The minigame's name is in the middle, your streak on the left, and the lock level on the right, shown with the game's own difficulty icons: Drizzle, Rainstorm, Monsoon or Eclipse. Under the minigame are three mistake marks, the time bar and the keys for this minigame.

While you pick:

- you stand still and cannot attack or use equipment;
- you turn half see-through, as with Bandit's Smokebomb, and enemies lose track of you;
- your health does not regenerate;
- your drones and turrets keep fighting.

Press "Pick lock" again to stop. Stopping is free. The pick also stops if you die or get knocked away from the chest.

The same chest always gives the same minigame. A new attempt starts the minigame over, with a new layout, but the mistakes you already made on this chest stay.

## Robomando

Robomando's Re-wire no longer opens things on the spot. It starts the same minigame, and picking with Re-wire has its own rules:

- the lock is one level easier: a Large Chest plays like a small one, the Legendary Chest like a Gun Chest;
- mistakes make no noise: he stays hidden and enemies don't turn to him;
- mistakes don't raise the price, and a broken lock costs no gold;
- Re-wire can also pick drones and other paid machines, which nobody else can pick. Their lock level depends on their price: up to 35 is level 1, up to 75 is 2, up to 150 is 3, more is 4, then one level easier;
- with the Ancient Scepter, Over-wire keeps its 25% chance to double the result on a successful pick.

Robomando can still pick chests with the "Pick lock" key, with the usual rules. Without anything to pick nearby, Re-wire plays the error sound and goes on a short cooldown, as in the base game.

## Results

| Result | When | What you get |
|---|---|---|
| Clean pick | the minigame is beaten and the chest has no mistakes at all | free chest, a chance at a better item, a chance at a double drop |
| Pick | beaten with 1 or 2 mistakes | free chest, a chance at a double drop |
| Broken lock | the 3rd mistake | you lose 15% of your current gold; the chest keeps its raised price and can only be bought |

A chest opened by picking works like a bought one: Bundle of Fireworks and Locked Jewel trigger, and the Adaptive Chest starts its selection.

<details>
<summary><strong>Better item and double drop</strong></summary>

A clean pick has a chance to roll the item from a better chest.

| Chest | Chance | What drops instead |
|---|:--:|---|
| Chest | 20% | an item from a Large Chest: green, sometimes red |
| Chest - Damage / Healing / Utility | 20% | an item from the Large Chest of the same kind |
| Large Chest, Large Chest - Damage / Healing / Utility | 8% | a red item |

The Equipment Barrel, Adaptive Chest, Gun Chest and Legendary Chest have no better version. On a clean pick their chance goes to the double drop instead: +20% for the barrel, +8% for the others.

Double drop means two copies of the item. The chance comes from your streak: every successful pick in a row adds 5%, up to 30%. Stopping does not touch the streak, a broken lock halves it, rounding down. The streak lasts for the whole run.

</details>

<details>
<summary><strong>Mistakes, noise and the time limit</strong></summary>

Each minigame has its own mistakes, listed below. Every mistake:

- raises the chest's price by a third of the markup;
- makes noise: you are visible for 1.5 seconds and enemies within range turn to you;
- turns one of the three marks on the panel red.

The markup is 50% of the chest's normal price at the start of a run. It grows by 10% every 3 minutes, up to 150% at the 30th minute.

Each lock has a time limit. When it runs out, that is a mistake, and the timer starts over.

| Lock | Icon | Chests | Time limit | Noise range |
|:--:|:--:|---|:--:|:--:|
| 1 | Drizzle | Chest, Chest - Damage / Healing / Utility, Equipment Barrel | 20 s | 200 px |
| 2 | Rainstorm | Large Chest, Large Chest - Damage / Healing / Utility, Adaptive Chest | 25 s | 300 px |
| 3 | Monsoon | Gun Chest | 30 s | 400 px |
| 4 | Eclipse | Legendary Chest | 40 s | 600 px |

</details>

## Minigames

The lock level sets how hard the minigame is. In each table the columns are lock levels 1 to 4.

<details>
<summary><strong>Pins</strong>: set every pin on the gold line</summary>

Pins bob up and down, each at its own speed. Choose a pin and press when its top is on the gold line. A set pin turns gold.

Mistake: pressing while the pin is off the line. From lock 3, a mistake also drops one of the pins you already set.

[GIF: pins.gif. Подпись: Pins. Снять только панель. `lu_game pins`: три штифта ходят вверх-вниз, ставишь их по одному на золотую линию, последний — и «Clean pick!». 3–5 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Pins | 3 | 4 | 5 | 6 |
| Gold line, px | 7 | 5 | 4 | 3 |

</details>

<details>
<summary><strong>Ring</strong>: close every sector on the circle</summary>

A marker runs around a circle. Press while it is inside a blue sector to close it.

Mistake: pressing outside a sector. From lock 2 the marker turns around after every hit, and at lock 4 it also speeds up.

[GIF: ring.gif. Подпись: Ring. Снять только панель. `lu_game ring` и `lu_diff 2`: на втором уровне метка после каждого попадания разворачивается, так нагляднее. Закрываешь все секторы. 3–5 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Sectors | 3 | 4 | 5 | 6 |
| Sector width | 44° | 35° | 28° | 22° |
| Laps per second | 0.42 | 0.55 | 0.7 | 0.85 |

</details>

<details>
<summary><strong>Lockpick</strong>: find the spot where the lock turns</summary>

Move the pick along the arc and hold the turn key. The closer the pick is to the hidden spot, the further the lock turns. If the lock stops and the pick shakes, let go and try nearby. A full turn opens one layer.

Mistake: the pick snaps when the bar under the lock fills up.

![Lockpick](https://github.com/GreenAlen22/rorr-LocksUnlocked/blob/main/lockpick.gif?raw=true)

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Layers | 1 | 2 | 2 | 3 |
| Spot width | ±13° | ±10° | ±7° | ±5° |
| How fast the pick breaks | ×0.8 | ×1 | ×1.25 | ×1.5 |

</details>

<details>
<summary><strong>Pressure</strong>: let go in the green zone</summary>

Hold the key: the pressure rises, faster and faster. Let go while it is in the green zone. Repeat for every step.

Mistake: letting go outside the zone, or holding until the gauge is full. From lock 3 the zone floats up and down.

[GIF: pressure.gif. Подпись: Pressure. Снять только панель. `lu_game pressure`: держишь Пробел, давление растёт, отпускаешь в зелёной зоне. Все три ступени. 4–6 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Steps | 3 | 3 | 4 | 5 |
| Zone, share of the gauge | 20% | 16% | 12% | 9% |

</details>

<details>
<summary><strong>Cipher</strong>: repeat the flashing arrows</summary>

The lock flashes arrows one by one. Repeat them with the direction keys. Each round adds one arrow.

Mistake: a wrong arrow. The lock shows the sequence again and the round starts over.

[GIF: cipher.gif. Подпись: Cipher. Снять только панель. `lu_game cipher`: показ стрелок, затем ты повторяешь их по порядку. Один раунд целиком, от «Watch» до «Round cleared». 5–7 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Arrows at the start | 3 | 3 | 4 | 4 |
| Rounds | 2 | 3 | 3 | 4 |
| One flash | 0.55 s | 0.45 s | 0.36 s | 0.30 s |

</details>

<details>
<summary><strong>Circuit</strong>: lead the current to the gold exit</summary>

Rotate tiles to connect the orange input on the left to the gold exit on the right. Tiles under current turn blue.

Mistake: the fuse under the board burns out before the circuit is done. Then it lights again.

[GIF: circuit.gif. Подпись: Circuit. Снять только панель. `lu_game circuit`: крутишь плитки, путь от оранжевого входа голубеет, цепь замыкается на золотом выходе раньше, чем догорит фитиль. 5–8 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Board | 4×3 | 5×3 | 5×4 | 6×4 |
| Fuse | 9 s | 7 s | 6 s | 5 s |

</details>

<details>
<summary><strong>Probe</strong>: get the probe to the gold core</summary>

Steer the probe to the gold core on the right, through laser walls. The gap in each wall moves up and down.

Mistake: touching a beam. The probe goes back behind the last wall it passed.

[GIF: probe.gif. Подпись: Probe. Снять только панель. `lu_game probe`: проводишь зонд через стенки к золотому ядру справа. Хорошо, если зонд один раз заденет луч и вернётся за пройденную стенку. 5–8 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Walls | 3 | 4 | 5 | 6 |
| Gap height, px | 32 | 26 | 21 | 17 |

The gaps also move faster at higher levels.

</details>

<details>
<summary><strong>Frequency</strong>: match the waves</summary>

Fit the blue wave to the orange one: left and right change the frequency, up and down change the height. The bar below shows how close you are. When the waves match and turn gold, press the action key.

Mistake: pressing when the waves do not match. From lock 3 the target wave slowly drifts, and at lock 4 it also jitters.

[GIF: frequency.gif, та же, что в README.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Waves | 1 | 2 | 2 | 3 |
| Tolerance | 10% | 8% | 6.5% | 5% |

</details>

<details>
<summary><strong>Code</strong>: guess the code of symbols</summary>

Pick a symbol for each cell and check the code. After each try, every cell gets a frame:

- gold: this symbol is in the right place;
- blue: the code has this symbol, but in another cell;
- dark: the code does not have this symbol.

The column on the left shows every symbol that can be in the code. The green marks at the bottom are free tries.

Mistake: a wrong code after the free tries run out. From lock 3 a symbol can appear in the code more than once.

[GIF: code.gif. Подпись: Code. Снять только панель. `lu_game code`: две-три попытки, у ячеек появляются золотые и синие рамки, затем верный код. 5–8 с.]

| | 1 | 2 | 3 | 4 |
|---|:--:|:--:|:--:|:--:|
| Code length | 3 | 3 | 4 | 4 |
| Symbols | 4 | 5 | 5 | 6 |
| Free tries | 2 | 2 | 3 | 3 |

</details>

## Multiplayer

Only one player can pick a chest at a time. Until they finish, nobody can pick or buy that chest. Everyone else sees a progress bar and the mistake marks above the picker's head, and a red ring around the chest on every mistake.

A broken lock takes gold only from the player who picked it. The raised price is the same for everyone.

## Settings

Game settings > Mods tab > LOCKS UNLOCKED: the "Pick lock" key for keyboard and gamepad.
