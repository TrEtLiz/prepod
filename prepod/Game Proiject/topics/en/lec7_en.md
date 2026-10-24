# Character Metrics and Movement Mechanics

In chapter 6 we looked at the three pillars of the game experience: character, camera and controls (3C). That chapter was about how a character looks and what personality it has. This chapter answers the next question: how the character moves and how the player sees it. We start with the character's size, move on to walking, running, jumping and dashing, then look at special movement modes, feedback through the character and companions, and finish with camera systems.

## Character Metrics

Imagine that an artist has drawn a door, and the character does not fit through it. Or a gap that cannot be jumped, although it looks as if it can. Such mistakes happen when the team has no shared numbers for the character's size and movement.

**Metrics** - agreed numbers for scale, distances and sizes in a game[^1]. They fall into two groups:

- _Player metrics_. These are the numbers the team chooses first and sets in the engine: character size, walking and running speed, the step height the character can walk over, maximum jump height and distance, and gravity.
- _Environment metrics_. These are the sizes the designer derives from the player metrics and writes down as rules: wall and ceiling heights, corridor and door widths, stair sizes.

First the team decides how tall the character is, how fast it runs and how high it jumps. Then the sizes of the whole level follow from these numbers.

In the engine a character has two sizes. The first is the model the player sees. The second is the collision. **Collision** - an invisible simple shape around the character (usually a capsule) that the engine uses to check contact with walls and floors. The collision is usually made noticeably wider than the model, so that movement is stable and the character does not catch on corners[^1]. The collision is responsible for movement, not for hits on the character.

Let us look at an example. A sample character is 1.8 m tall, and its collision is 0.8 m wide. Its jump height is 1.2 m. These numbers give the first rules for the level:

- a door taller than the character with a margin: 1.0 × 2.2 m,
- a corridor no narrower than two collision widths: 1.6 m, and even such a corridor feels cramped[^1],
- a step the character walks over without jumping: no higher than 0.4 m,
- a ledge to jump onto: lower than the jump height with a margin, 1.0 m, because at the top of the jump the character only touches the edge of a 1.2 m ledge.

The door, the step and the ledge are shown in figure 7.1.

![Metrics of the sample character and level sizes](../../_images/07/07_metrics_en.png)

_Figure 7.1. Metrics of the sample character and the level element sizes that follow from them_

Metrics are tested on a test map. **Metrics gym** - a separate level built from simple blocks, with doors, corridors, steps and gaps of different sizes. The designer walks through it with the character and sees which sizes are comfortable. Working with such simple blocks is called **blockout**: the level is first assembled from grey boxes and only then handed to the artists.

The whole team needs metrics:

- the level designer builds spaces from them,
- the animator fits the stride length and jump height to them,
- the artist draws doors of the right size.

If a number changes, it changes for everyone at once.

> [!WARNING]
> Metrics do not have to match the real world. Game scale is often larger than real scale: a corridor two character widths wide already feels cramped[^1]. Numbers from an architecture handbook are only a starting point; the decision is made on the test map[^1].

## Movement Speed

Once the character's size is known, the next question is how fast it moves. Speed determines how long a path through the level takes and how big the level feels.

### Walking

The typical human walking speed is about 1.4 m/s, or 5 km/h[^2]. For a character 1.8 m tall, that is about 0.8 of its height per second.

**Walk speed** - the distance the character covers in one second at a normal pace. It is measured in engine units per second: metres, centimetres or pixels.

Walking is needed where the player should look at the world: in a town, in a dialogue, in a tense scene. Everywhere else, walking on its own is not gameplay. If the player has to walk down an empty corridor for a long time, they start looking for the run button. So walking is either made faster than in reality, or the player is given a run.

### Running

**Run speed** - the character's maximum speed on the ground. In a game with both walking and running, running is noticeably faster than walking; in this chapter's example it is almost twice as fast. In fast-paced games, platformers for example, the character often only runs and there is no walking at all.

Let us look at an example. The sample character walks at 1.4 m/s and runs at 2.5 m/s. It walks a 20 m corridor in 14 s and runs it in 8 s. If a level has ten such corridors, the difference is a whole minute of play. So corridor length is chosen from the character's speed: how many seconds the player should walk from one event to the next.

### Acceleration and Deceleration

Two games with the same maximum speed can feel completely different. The difference is in how fast the character reaches that speed and how fast it stops.

**Acceleration** - how fast the character's speed grows after the player presses a movement button. **Deceleration** - how fast the speed drops to zero when the player releases the button.

Fast acceleration makes the controls "tight" and responsive: the character obeys at once. Slow acceleration makes the controls "floaty", as if the character were sliding on ice[^3]. **Game feel** - how pleasantly and responsively the character answers the player's input. Game designer Steve Swink defines it as real-time control of a virtual object, where interactions are emphasised by polish: sound, animation and effects[^3].

Let us look at an example from the platformer Celeste. Its source code is public, and it shows the exact numbers[^4]:

| Parameter in code | Value | Meaning |
| --- | --- | --- |
| `MaxRun` | 90 pixels/s | maximum run speed |
| `RunAccel` | 1000 pixels/s² | acceleration on the ground |
| `AirMult` | 0.65 | in the air, acceleration is multiplied by 0.65 |

The character reaches full speed in 90 / 1000 = 0.09 s, that is, in about 5 frames at 60 frames per second. The player does not notice the acceleration, so the controls feel instant. In the air, acceleration is weaker, and this is also a design decision: the jump keeps its momentum, but the player can still correct the flight.

The choice depends on the pace of the game. A precision platformer like Celeste or Super Meat Boy needs almost instant acceleration. A game about a heavy character, such as a knight in armour, suits slow acceleration: it tells the player about the character's weight.

> [!WARNING]
> Do not confuse slow acceleration with input lag. Slow acceleration is a design decision: the character starts moving at once, just smoothly. Input lag is a mistake: noticeable time passes between the press and the first movement, and the controls feel sluggish[^3].

## Jumping

The jump is the main mechanic of platformers and an important part of many other genres. The jump parameters decide which gaps and ledges can be placed in a level. That is why a jump is designed with numbers, not "by eye".

### Jump Parameters

A jump has three main parameters, shown in figure 7.2:

- _Jump height_ (h). This is how high the character rises above the take-off point.
- _Time to apex_ (t<sub>h</sub>). This is how many seconds the character rises to the highest point.
- _Distance to apex_ (x<sub>h</sub>). This is how far the character travels horizontally while rising.

![Jump trajectory and its parameters](../../_images/07/07_jump_arc_en.png)

_Figure 7.2. Jump trajectory: height h, distance to apex x<sub>h</sub> and jump distance. The dashed line is a fall with doubled gravity_

It is easier for a designer to think in height and time than in gravity and initial speed. School physics connects them. While rising, the speed drops to zero in time t<sub>h</sub>, so v = g · t<sub>h</sub>, and the height reached is h = g · t<sub>h</sub>² / 2. Solving for g and v gives:

- gravity `g = 2 · h / t_h²`,
- initial jump speed `v = 2 · h / t_h`.

Let us look at an example. We want the sample character to jump 1.2 m high and reach the apex in 0.4 s. Then gravity is g = 2 · 1.2 / 0.16 = 15 m/s², and the initial speed is v = 2 · 1.2 / 0.4 = 6 m/s. The gravity is one and a half times Earth's (9.8 m/s²), and that is fine: game gravity is tuned for feel, not for realism.

We assume that the forward speed does not change in the air. If the character jumps from a run at 2.5 m/s, it travels x<sub>h</sub> = 2.5 · 0.4 = 1 m during the 0.4 s rise. With the same gravity, the descent takes as long as the rise, so the jump distance is 2 m. The character clears a gap exactly 2 m wide only with a perfect jump from the very edge, so gaps in the level are made narrower, for example 1.5-1.8 m.

This gives the first rules for the level:

- the jump distance is greater than the stride length, otherwise the jump is useless for crossing pits,
- the jump height sets the maximum ledge height,
- all gaps and ledges in the level are built with a margin relative to these numbers.

### Variable Jump Height and Fast Fall

A jump with one fixed height is inconvenient: the player sometimes needs a short hop and sometimes a full jump. Besides, a realistic parabola feels "floaty": the character hangs in the air too long and falls slowly.

**Variable jump height** - a mechanic where the jump height depends on how long the player holds the button. A short press gives a low jump, a long hold gives a high one.

Let us look at how Celeste does it[^4]:

1. The character takes off at the starting speed. For the first 0.2 s (`VarJumpTime`), while the button is held, this speed does not decrease: gravity does not act yet.
2. If the player releases the button earlier, the rising speed is no longer kept up, gravity starts slowing the rise at once, and the jump is lower.
3. Near the apex, when the vertical speed is close to zero (below 40 pixels/s) and the button is still held, gravity is halved. The character "hangs" at the top a little longer, and it is easier for the player to choose the landing point.

**Fast fall** - a technique where gravity during the descent is stronger than during the rise. The rise stays smooth and controllable, and the fall is fast and sharp. In figure 7.2 the dashed line shows a fall with doubled gravity: the character lands sooner and closer.

Let us look at an example. If we double gravity on the descent of our sample jump, the fall from 1.2 m takes not 0.4 s but 0.4 / √2 ≈ 0.28 s. The running jump distance shrinks from 2 m to 2.5 · (0.4 + 0.28) ≈ 1.7 m. This must be reflected in the metrics: after such a change, gaps 1.9 m wide become impassable.

Realistic physics is not the goal here: the feeling of weight and control matters more.

### Coyote Time and Jump Buffer

The player does not press the button at the perfect moment. Sometimes they press jump when the character has already left the platform edge a couple of frames ago. Sometimes they press slightly before landing. By strict rules there is no jump in either case, and the player feels that the game "ate" the input.

**Coyote time** - a short window after leaving the ground during which the character can still jump[^5]. It is named after Wile E. Coyote from the Road Runner cartoons, who runs off a cliff and falls only when he looks down. In Celeste this window lasts 0.1 s, that is, 6 frames at 60 frames per second (`JumpGraceTime`)[^4].

**Jump buffer** - a mechanic that remembers a jump press shortly before landing and performs the jump on the first frame on the ground[^6]. Both mechanics are shown in figure 7.3.

![Coyote time and jump buffer on a timeline](../../_images/07/07_coyote_buffer_en.png)

_Figure 7.3. Coyote time allows a jump right after the platform edge; the jump buffer remembers a press before landing_

Let us look at an example. The character runs to the edge of a gap, and the player presses jump 4 frames after the edge. Without coyote time the character falls into the gap. With a 6-frame window the jump works, and the player does not even notice the help. They think they pressed in time.

The buffer works in a similar way. The player presses jump 3 frames before landing. Without a buffer the press is lost, because the character is still in the air. With a buffer the character touches the ground and jumps again on the same frame.

The player should not notice these mechanics. They do not make the game easy: the gap still has to be jumped. They remove unfair failures when the player pressed the button almost in time.

### Types of Jumps

The basic jump can be extended. Each type of jump is a new opportunity for level design:

- _Single jump_. This is the standard jump from the ground.
- _Double jump_. The character jumps a second time in mid-air. The jump distance and height grow, so all level metrics have to be recalculated.
- _Wall jump_. The character pushes off a vertical wall. This lets a level go up a narrow shaft.
- _Auto-jump_. The character jumps by itself when it reaches an edge, and the player only chooses the direction. It suits games with simplified controls.
- _Bounce jump_. The character bounces off an enemy, a spring or another object and gains extra height.

A jump must respond right after the press. If the character first crouches for a long time and only then jumps, the player will miss the right moment.

Narrow landing platforms make a jump harder. They are placed closer to the end of the game, when the player has mastered the mechanic. Early in the game the designer leaves a margin: the platform is wider than needed, and its edge forgives a small miss.

## Falling and Landing

After a jump the character falls, and the designer faces new questions. They need answers at the prototype stage:

1. Does falling from a height cause damage?
2. Are there items that speed up or slow down a fall (parachute, cloak, glider)?
3. Can the player control the character while falling?
4. From what height is a fall fatal?

The falling rule must be clear from the first level. If in one part of the game the character can jump from any height without harm, and in another the same fall kills, the player sees it as cheating.

Landing is also part of the feeling of weight. A short landing animation, dust and sound tell the player that the character is heavy. At the same time the animation must not block the controls for long: the player wants to keep running right after touching the ground.

Sometimes falling becomes a mechanic of its own. The character may slip off an edge, and the game warns of the danger with an animation: the character waves its arms and loses balance. If the player does not react in time, the character falls. Such a warning gives a chance to fix the mistake and makes the fall fair.

## Dash

Running and jumping cover ordinary movement. Sometimes the character needs to cover a short distance instantly: to dodge an attack or cross a pit that a jump cannot clear.

**Dash** - a fast movement of the character over a short fixed distance in a chosen direction. A dash is used in different parts of a game:

- _In navigation_. A dash helps cross a wide gap or dodge a trap.
- _In combat_. A dash helps escape a blow or close in on an enemy quickly.
- _In puzzles_. A dash opens paths that are otherwise out of reach.

Four parameters are set when designing a dash:

- _Direction_. It is usually set by the player's input at the moment of the press.
- _Distance_. It equals the dash speed multiplied by its duration.
- _Cooldown_. This is the time during which the dash cannot be repeated.
- _Restrictions_. For example, the dash is restored only after touching the ground.

Let us look at an example from Celeste[^4]. The dash speed is 240 pixels/s (`DashSpeed`), and the duration is 0.15 s (`DashTime`). The dash distance is 240 · 0.15 = 36 pixels. For comparison, running for the same 0.15 s the character covers 90 · 0.15 = 13.5 pixels. The dash is almost three times faster than running, so it stands out sharply from ordinary movement. A cooldown of 0.2 s (`DashCooldown`) prevents repeating the dash non-stop.

![Celeste: dash in the air](../../_images/07/07_celeste.jpg)

_Figure 7.4. Celeste. The heroine jumping over a gap. Source: the game's Steam page, © Maddy Makes Games[^7]_

In Celeste the levels are built around the dash (figure 7.4), but even there it is limited: the dash charge is restored only when the character touches the ground[^4]. In most games the dash is a tactical option. If the dash can be repeated without limits, the player stops running and jumping, and all the work on running metrics is wasted. Cooldowns and restrictions give the dash a cost.

## Slow Movement and Stealth

Fast mechanics give the player speed. Slow ones give control and tension. Slow movement is most often needed for stealth.

**Stealth** - gameplay in which the player gets past enemies unnoticed. In stealth games the character usually has several movement modes:

- running,
- walking,
- crouching,
- crawling.

Each mode changes not only the speed but also the noise the character makes and how visible it is. Running is fast and loud, crawling is slow and quiet. The player constantly chooses between speed and stealth.

The problem with stealth is that the detection rules are usually invisible. The player does not know how far their footsteps can be heard and learns it only after failing. Mark of the Ninja solves this problem: every sound in the game is drawn on screen as a ring that shows how far this noise can be heard[^8]. The game's lead designer Nels Anderson explained that the goal was clarity, not realism[^8]. A noise ring is visible in figure 7.5.

![Mark of the Ninja: noise rings](../../_images/07/07_mark_of_the_ninja.jpg)

_Figure 7.5. Mark of the Ninja. The teal arc is a noise ring that shows how far the sound carries. Source: the game's Steam page, © Klei Entertainment[^9]_

Speed in stealth can be controlled in two ways. The first is switching modes with buttons: run, walk, crouch. The second is changing speed smoothly with how far the stick is tilted, like a gas pedal. The second way is more precise but needs analogue input.

Stealth does not have to be slow. In fast-paced stealth the character moves quickly between cover and slows down only near enemies. A time limit on stealth, on the other hand, often gets in the way: a player who is rushed cannot calmly watch the enemies, and watching is the main pleasure of stealth.

The character's appearance must match its movement. A ninja who stomps loudly, or a heavy tank who sneaks silently, confuses the player.

## Idle Animations

Only a full stop is slower than stealth. When the player presses nothing, the character stands still. If the character freezes like a mannequin, the world feels dead.

**Idle animation** - the animation of a character standing still while the player does nothing. In chapter 5 we looked at finite state machines. In a typical character movement setup, the Idle state is the starting one: the machine starts in it and returns to it when movement ends[^10].

An idle animation is made of several parts:

- _Base loop_. Usually this is breathing: the chest rises and falls, the body sways slightly.
- _Movement layers_. Head, arm, hair and clothing movement is added on top of the loop.
- _Variations_. Every few loops the character does something special: stretches its neck, adjusts its weapon, looks around, yawns.

Let us look at an example. The character stands still for 10 seconds. For the first loops it just breathes. Then a variation plays: it tosses its sword from hand to hand. A few loops later it sits down on the ground. The player sees that the character is "alive" and waiting for them.

Idle animations give no gameplay advantage and must not interfere with the controls. If the player presses a button in the middle of a long variation, the character immediately starts moving instead of finishing the animation.

## Pace: Fast and Slow Mechanics

We now have a set of movement mechanics, from the dash to a full stop. They can be divided by speed, and this division gives a rule for building levels. The table also includes mechanics from the next section: swimming, climbing and vehicles.

| Fast mechanics | Slow mechanics |
| --- | --- |
| running | walking |
| flying | swimming |
| dash | climbing |
| jumping | crouching |
| riding vehicles | pushing and lifting objects |
| wall jumps | stealth |

A good level alternates fast and slow sections. A fast section gives excitement; a slow one gives time to look around and catch one's breath. If the whole level is fast, the player gets tired. If it is all slow, they get bored.

Sometimes the player has to be made to move slowly, even if they can run. For this, the level gets:

- narrow passages,
- traps triggered by running,
- many drops next to the path,
- areas where the player has to watch their step.

The opposite problem also happens: the player walks slowly where the designer wanted a fast pass. That means nothing happens in this section, and it should be shortened or given an event.

## Special Environments and Movement Modes

The metrics we have looked at apply to ordinary movement on the ground. In water, on walls and in vehicles, movement follows other rules, and each case needs its own numbers.

### Water and Swimming

In many games water means death. It is a simple way to limit the game space: the player sees water and understands that they cannot go there. If swimming is allowed, the game needs clear boundaries for the water area:

- _Invisible wall_. It is easy to implement, but the player sees it as cheating.
- _Visible boundary_. These are rocks, nets or buoys that explain why you cannot swim further.
- _Gameplay reason_. These are sharks, a strong current or stamina that runs out far from the shore.

At the prototype stage, these swimming questions need answers:

1. Can the character dive under water?
2. How long can it stay under water?
3. Can this time be extended with items?
4. Can the character attack under water, and with which weapons?
5. Can it interact with objects on the bottom?

In Subnautica the player spends almost the whole game under water, and the oxygen supply limits how long a dive lasts (figure 7.6).

![Subnautica: swimming and oxygen supply](../../_images/07/07_subnautica.jpg)

_Figure 7.6. Subnautica. The O₂ indicator shows the oxygen supply that limits time under water. Source: Subnautica Wiki, © Unknown Worlds Entertainment[^11]_

In water the metrics change: the character swims slower than it runs, and entering and leaving the water look different. The bottom limits the depth: the character cannot swim down out of the level.

### Ledges and Climbing

If the character can grab ledges and climb walls, the level gains verticality. The player can climb above enemies, hide on a cornice or find a shortcut from above.

**Ledge grab** - a mechanic where the character, while jumping or falling, grabs the edge of a ledge with its hands and hangs on it. From the hanging position the character can pull itself up, shimmy along the edge or let go.

A ledge grab needs its own metrics:

- at what distance from the edge the character grabs it,
- what height it covers by pulling up,
- how far it jumps from one ledge to another.

The player must see in advance what can be grabbed. That is why climbing ledges are usually marked by colour or shape, and the player does not try to grab every rock. In figure 7.7 the heroine climbs a cliff, moving up the level's vertical space.

![Uncharted: character on a ledge](../../_images/07/07_uncharted.jpg)

_Figure 7.7. Uncharted: The Lost Legacy. Climbing a cliff gives the level verticality. Source: the game's Steam page, © Sony Interactive Entertainment[^12]_

### Vehicles

When the character gets into a car, onto a horse or into a spaceship, its metrics change. A vehicle must move faster than the character on foot, otherwise the player has no reason to use it.

The feel of a vehicle depends on how well its behaviour matches its looks. A heavy truck that turns as sharply as a sports car annoys the player. These properties are usually taken into account:

- _Mass and inertia_. The heavier the vehicle, the longer it takes to speed up and brake, and the more it skids in turns.
- _Air resistance_. It limits the top speed and the behaviour at high speed.

### Non-human Characters

If the character is an animal or a creature that does not walk on two legs, its movement takes more space. A four-legged character needs more room to turn, and its animations need more time. Animals usually move faster than humans, and heavy creatures move with noticeable inertia.

Turning the character into an animal must change the gameplay. If after the transformation the character runs at the same speed and jumps to the same height, the transformation is only cosmetic. A good transformation gives a new set of abilities and limits: a wolf runs faster but cannot open doors, a bird flies but cannot carry items.

## Feedback Through the Character

The player learns about the state of the game not only from the interface but also from how the character looks and behaves. Shadow, posture, wounds and equipment give important information right in the game world.

### Character Shadow

In a 3D game it is hard for the player to tell where the character is in depth. The screen is flat, and it does not show above which point of the floor the character is hanging during a jump. Because of this, the player misses platforms.

Nintendo ran into this problem when making Super Mario 64. The solution was a shadow that always lies directly under the character, no matter where the light source is[^13]. The shadow gives every flying object a reference point on the ground. Such a shadow is unrealistic, but it makes the game much easier to play[^13]. The shadow under Mario is visible in figure 7.8.

![Super Mario 64: shadow under Mario](../../_images/07/07_mario64_shadow.png)

_Figure 7.8. Super Mario 64. A round shadow right under Mario shows where he is above the ground. Source: Super Mario Wiki, © Nintendo[^14]_

Shadows are made in different ways:

- _Blob shadow_. A dark circle or oval is drawn under the character. This is the most common way, and Super Mario 64 uses it too.
- _Silhouette projection_. The character sprite is filled with semi-transparent black, squashed and tilted.
- _Lighting shadows_. The engine calculates the shadow from the positions of the light sources. It is realistic, but it does not always lie directly under the character.

Besides hinting at depth, a shadow:

- conveys the character's weight and mass,
- sets the mood of the scene,
- works as a mechanic: in stealth games the player hides in shadows, and an enemy's shadow gives away its position around a corner.

### Health on the Character

A health bar in the corner of the screen makes the player look away from the action. If the state is visible on the character itself, the player learns it without looking away from the game.

A normal interface (HUD) lies on top of the picture: a health bar, a minimap, an ammo counter. **Diegetic interface** - an interface that exists inside the game world and that the character itself could see. An example is Dead Space: health, inventory and weapon selection are shown on the hero's suit and on holographic screens inside the world, not on a separate layer on top of the game[^15]. The developers explained that they wanted to remove the barrier between the player and the game[^15]. In figure 7.9 the glowing strip on the back of the suit is the health indicator.

![Dead Space: health on the hero's suit](../../_images/07/07_dead_space.jpg)

_Figure 7.9. Dead Space (2023 remake). The health indicator is built into the hero's suit. Source: the game's Steam page, © Electronic Arts[^16]_

The character's state is shown in other ways too:

- the character limps, holds its side or breathes heavily,
- the screen edges darken or turn red at low health,
- the screen flashes when taking damage,
- smoke, fire and sparks appear on damaged objects and vehicles.

### Equipment and Interaction

Equipment also gives information. If the character puts on new armour or picks up a new weapon, it should be visible on the model. A player who spent time searching for a rare sword wants to see it in the hero's hand. A weapon's look hints at its properties: a fire sword glows, a heavy hammer looks massive. The animation changes with the weapon too: a hammer swings slowly and wide, a dagger strikes fast and short.

Objects the player can interact with must be highlighted. The character can:

- turn its head and eyes to an interactive object,
- reach out to it,
- comment on it aloud.

Then the player understands that the object is important even before seeing an on-screen prompt.

## Companions

So far we have talked about one character. In many games another character, controlled by the computer, walks beside the hero.

**Companion** - a character who accompanies and helps the hero but is not under the player's direct control. Companions have different jobs:

- they help in combat,
- they give hints and information about the world,
- they give the hero extra abilities,
- they create an emotional connection to the story.

An example is Elizabeth from BioShock Infinite. The developers wanted her to be part of the world, not just a guide, and wanted the player to feel like a participant in events, not an observer[^17]. Elizabeth usually stays slightly ahead of the player but does her own things: she looks at objects and picks things up. If she ends up off screen, she makes a sound so that the player does not lose her[^17]. In figure 7.10 Elizabeth talks to the hero right during gameplay.

![BioShock Infinite: Elizabeth next to the player](../../_images/07/07_bioshock_elizabeth.jpg)

_Figure 7.10. BioShock Infinite. Elizabeth stays near the player but acts on her own. Source: BioShock Wiki, © 2K Games[^18]_

A companion must not overshadow the main hero. It usually has a supporting role:

- healing,
- buffing the hero,
- weakening enemies,
- drawing enemies' attention.

If the companion defeats all enemies by itself, the player has nothing to do.

Companions do not have to be human. They can be animals, robots or spirits. Each companion should have its own personality, motivation and possibly a backstory. If there are several companions and the player can switch between them, this is done with:

- hotkeys,
- a radial menu,
- a character list,
- switching to the nearest character.

> [!WARNING]
> A common mistake is a companion who gets in the way. Such a companion:
>
> - blocks the passage,
> - runs into the line of fire,
> - gives the player away in stealth,
> - needs constant protection.
>
> The player starts to hate it, even if the story says they should love it. Test the companion in the same situations where you test the hero: in narrow corridors, in combat and in stealth.

## Camera System

The camera is the third part of 3C. It decides what the player sees, and therefore which decisions they can make. The same jump mechanic feels different with a camera from the side, from above or from the character's eyes.

### Cameras in 2D Games

In a 2D game the level is wider than the screen, and the camera has to decide when and how to move the picture. If the camera moves badly, the player cannot see enemies ahead or gets motion sick from the constant shaking of the picture.

Game designer Itay Keren collected camera techniques used in side-scrolling games[^19]. The three main ones are shown in figure 7.11:

- _Position locking_. The camera is rigidly attached to the character, which is always in the centre of the screen. Terraria works this way, for example.
- _Camera window_. The character moves freely inside an invisible frame, and the camera moves only when the character pushes against its edge. Sonic the Hedgehog works this way, for example.
- _Forward focus_. The camera shifts so that there is more space in front of the character than behind it. The player sees enemies and obstacles in advance. This technique is used in Super Mario World (figure 7.12).

![Three camera techniques in a 2D game](../../_images/07/07_cameras_2d_en.png)

_Figure 7.11. Position locking, camera window and forward focus_

Keren also describes other techniques[^19]:

- _Platform snapping_. During a jump the camera stays still vertically and catches up with the character only when it lands. This way the screen does not jerk up and down with every jump. The technique is used in Super Mario World, for example.
- _Lerp smoothing_. The camera does not jump after the character but smoothly closes the distance to it (lerp is short for linear interpolation). Donkey Kong Country was one of the first games to use this technique.

A separate case is **auto-scroll**: the screen moves by itself, and the player just keeps up with it. In many such games a character who falls behind and ends up past the screen edge loses.

![Super Mario World: side-scrolling camera](../../_images/07/07_super_mario_world.png)

_Figure 7.12. Super Mario World. The camera leaves more space in the direction of movement. Source: Wikipedia, © Nintendo[^20]_

### Fixed Camera

In a 3D game the camera can stay in one place, as in a film. **Fixed camera** - a camera that the designer places at a chosen point in the scene, and that the player cannot move. When the character moves to another part of the level, the game switches to the next camera.

An example is Resident Evil from 1996. Each room is shown from a fixed angle. The room background is a picture drawn in advance, and characters and objects are placed on top of it. Director Shinji Mikami at first did not want such a camera, but agreed because the pre-drawn backgrounds allowed far more detail than the 3D graphics of the time[^21]. The 2002 remake kept the fixed camera (figure 7.13).

![Resident Evil: a room with a fixed camera](../../_images/07/07_resident_evil.jpg)

_Figure 7.13. Resident Evil (2002 remake, HD version). The camera hangs under the ceiling, and the heroine is small in the corner of the frame. Source: the game's Steam page, © Capcom[^22]_

A fixed camera has strengths:

- the designer controls exactly what the player sees, like a film director,
- threats can be hidden outside the frame to build tension,
- parts of the scene that never get into the frame do not have to be detailed.

Its weaknesses are also clear: the player cannot look around, and when cameras switch, the "forward" direction on screen changes and the player gets confused by the controls. A variant of the fixed camera is a camera that the player can rotate a little within set limits. It is used in adventure and puzzle games. Such a camera must be limited so that the player cannot look through walls or see unfinished parts of the scene.

### First-Person Camera

**First-person camera** - a camera located in the character's eyes. The player sees the world as the hero sees it. This camera is typical of shooters: Doom, Half-Life (figure 7.14), Call of Duty.

![Half-Life: first-person view](../../_images/07/07_half_life.jpg)

_Figure 7.14. Half-Life. The player sees the world through the hero's eyes, and only the weapon of the hero is visible on screen. Source: the game's Steam page, © Valve[^23]_

Advantages of the first-person camera:

- strong immersion: the player feels as if they are in the world themselves,
- precise aiming, because the crosshair matches the view direction,
- tension in horror games: the player cannot see what is behind them.

Disadvantages:

- the player has less awareness of what is happening around and cannot see enemies to the side,
- the player cannot see their character, its animations and equipment,
- the camera can cause motion sickness.

An important setting of this camera is the **field of view (FOV)**: the angle between the left and right edges of what the camera sees. In figure 7.15 it is the angle between the orange lines. A human's field of view is about 170-180 degrees, and a screen shows much less. In console games, where the TV is far from the player, FOV is usually about 60 degrees. On PC, where the monitor is close, an FOV of 90-100 degrees is common[^24]. Too narrow an FOV on a monitor can cause disorientation, dizziness and nausea[^24]. That is why PC games often put FOV in the settings.

### Third-Person Camera

**Third-person camera** - a camera located behind or beside the character that follows it. The player sees both the hero and the world around. It is used by action and adventure games: Assassin's Creed, Uncharted, God of War.

Third-person cameras differ in their distance from the character:

- _Over-the-shoulder camera_. The camera is close, and the character is shifted to the edge of the frame. It suits shooting and melee action.
- _Medium follow camera_. The camera is further away, and the character is in the centre of the frame. It suits adventure and exploration.
- _Wide orbital camera_. The camera is far away, and the player rotates it around the hero. It suits role-playing games and platformers where a wide view is needed.

Figure 7.15 compares the first-person view with the two extreme third-person options: the over-the-shoulder camera and the wide orbital camera.

![First-person, over-the-shoulder and orbital cameras: top view](../../_images/07/07_cameras_3d_en.png)

_Figure 7.15. Camera position relative to the character, top view: first person, over the shoulder and wide orbital. The orange lines are the edges of the field of view_

In Super Mario 64 the camera is "held" by the character Lakitu, who flies after Mario on a cloud with a video camera. The camera turned and accelerated according to the character's actions, and the player could control it separately from the hero[^25]. This kind of camera became the standard for 3D platformers[^25].

God of War from 2018 shows a different choice. Instead of the fixed cinematic camera of the earlier games, the developers placed the camera close over the hero's shoulder[^26]. This decision affected the gameplay: some jumping and swimming was cut from the game because it was awkward with a close camera, and the hero's son Atreus started pointing out where enemies outside the frame were[^26]. The over-the-shoulder camera is visible in figure 7.16.

![God of War: over-the-shoulder camera](../../_images/07/07_god_of_war.jpg)

_Figure 7.16. God of War. The over-the-shoulder camera brings the player closer to the hero but narrows the view. Source: the game's Steam page, © Sony Interactive Entertainment[^27]_

Advantages of the third-person camera:

- the player understands the space around the hero better,
- the character's animations and equipment are visible,
- the player gets more attached to the hero because they can see it.

Disadvantages:

- the character takes up part of the screen,
- the camera can get stuck in walls and other objects.

To keep the camera from passing through walls, engines check whether there is an obstacle between the camera and the character. Unreal Engine has the Spring Arm component for this: if a wall blocks the hero, it pulls the camera closer, and when the way is clear, it returns the camera to its original distance[^28]. The same component can add a slight lag to the camera so that it follows the hero smoothly.

### Free, Combined and Cinematic Cameras

Besides the main camera types, three more are common in games:

- _Free camera_. The player fully controls the camera's position and direction, independently of the character. It is typical of strategy games, sandboxes and level editors.
- _Combined camera_. The game switches camera types depending on the situation. For example, exploration uses a third-person camera, aiming uses an over-the-shoulder or first-person view, and planning uses a top-down view.
- _Cinematic camera_. The game temporarily takes control of the camera to show an important event or set a mood. It is used in story scenes and when a boss appears.

A cinematic camera must hand control back carefully. If the camera suddenly jumps to a new position, the player loses orientation. Camera turns that are too fast and strong screen shake cause motion sickness, so the shake strength is often put in the settings[^29].

### Camera Height and Sense of Scale

The camera also affects how big the world feels. The lower the camera, the taller the walls and characters seem. The higher the camera, the smaller and more "toy-like" the world looks. The camera height should be chosen as early as possible: the level metrics we discussed at the start of the chapter depend on it.

Speed is relative too. We judge whether a character moves fast or slow by its size and by how fast it crosses the screen. Let us look at an example. A person walking at 1.4 m/s covers less than one body height per second. An ant 5 mm long at that speed would run 280 of its own lengths per second. That is why a small character seems fast even at a low absolute speed, and a huge one seems slow. A camera placed close to a small character strengthens the feeling of speed.

## Conclusion

Character metrics are the team's shared language. Height and collision width set the sizes of doors and corridors. Walking and running speed set the length of the level. Jump height and distance set the width of gaps and the height of ledges. If one of these numbers changes, the whole level changes.

The feel of the controls is made of details the player does not notice: fast acceleration, variable jump height, coyote time and the jump buffer. Slow mechanics, idle animations, the shadow, the hero's state on its model and companions make movement clear and alive. The camera ties all of this together: it decides what the player sees, which is why the camera type is chosen together with the mechanics, not after them.

[^1]: Level Design Book (n.d.). _Metrics_. The Level Design Book. Available at: https://book.leveldesignbook.com/process/blockout/metrics
[^2]: Wikipedia (n.d.). _Preferred walking speed_. Wikipedia. Available at: https://en.wikipedia.org/wiki/Preferred_walking_speed
[^3]: Wikipedia (n.d.). _Game feel_. Wikipedia. Available at: https://en.wikipedia.org/wiki/Game_feel
[^4]: Thorson, M. and Berry, N. (2018). _Celeste: Source/Player/Player.cs_. GitHub. Available at: https://github.com/NoelFB/Celeste/blob/master/Source/Player/Player.cs
[^5]: Wikipedia (n.d.). _Coyote time_. Wikipedia. Available at: https://en.wikipedia.org/wiki/Coyote_time
[^6]: GIGAZINE (2020). _Developer of Celeste explains points about action_. GIGAZINE. Available at: https://gigazine.net/gsc_news/en/20200317-celeste-action-feel-things
[^7]: Valve (n.d.). _Celeste_. Steam Store. Available at: https://store.steampowered.com/app/504230/
[^8]: Alexander, L. (2012). _Reinventing stealth in 2D with Mark of the Ninja_. Game Developer. Available at: https://www.gamedeveloper.com/design/reinventing-stealth-in-2d-with-i-mark-of-the-ninja-i-
[^9]: Valve (n.d.). _Mark of the Ninja_. Steam Store. Available at: https://store.steampowered.com/app/214560/
[^10]: Epic Games (n.d.). _State Machines in Unreal Engine_. Epic Developer Community Documentation. Available at: https://dev.epicgames.com/documentation/unreal-engine/state-machines-in-unreal-engine
[^11]: Subnautica Wiki (n.d.). _File:New hud.jpg_. Fandom. Available at: https://subnautica.fandom.com/wiki/File:New_hud.jpg
[^12]: Valve (n.d.). _UNCHARTED: Legacy of Thieves Collection_. Steam Store. Available at: https://store.steampowered.com/app/1659420/
[^13]: Boyer, B. and Alexander, L. (2007). _MIGS 2007: Nintendo's Koizumi On The Path From Garden To Galaxy_. Game Developer. Available at: https://www.gamedeveloper.com/game-platforms/migs-2007-nintendo-s-koizumi-on-the-path-from-garden-to-i-galaxy-i-
[^14]: Super Mario Wiki (n.d.). _File:Bomb-omb on air.png_. MarioWiki. Available at: https://www.mariowiki.com/File:Bomb-omb_on_air.png
[^15]: Game Developer (2013). _Video: Designing Dead Space's immersive user interface_. Game Developer. Available at: https://www.gamedeveloper.com/design/video-designing-i-dead-space-i-s-immersive-user-interface
[^16]: Valve (n.d.). _Dead Space_. Steam Store. Available at: https://store.steampowered.com/app/1693980/
[^17]: Wallace, K. (2014). _By Your Side: Irrational discusses how it kept players connected with Elizabeth_. Game Informer. Available at: https://gameinformer.com/b/news/archive/2014/03/18/by-your-side-irrational-discusses-how-it-kept-players-connected-with-elizabeth
[^18]: BioShock Wiki (n.d.). _File:BioShockInfiniteLizThumbAIIGNVid.jpg_. Fandom. Available at: https://bioshock.fandom.com/wiki/File:BioShockInfiniteLizThumbAIIGNVid.jpg
[^19]: Keren, I. (2015). _Scroll Back: The Theory and Practice of Cameras in Side-Scrollers_. Game Developer. Available at: https://www.gamedeveloper.com/design/scroll-back-the-theory-and-practice-of-cameras-in-side-scrollers
[^20]: Wikipedia (n.d.). _File:Super Mario World.png_. Wikipedia. Available at: https://en.wikipedia.org/wiki/File:Super_Mario_World.png
[^21]: Wikipedia (n.d.). _Resident Evil (1996 video game)_. Wikipedia. Available at: https://en.wikipedia.org/wiki/Resident_Evil_(1996_video_game)
[^22]: Valve (n.d.). _Resident Evil_. Steam Store. Available at: https://store.steampowered.com/app/304240/
[^23]: Valve (n.d.). _Half-Life_. Steam Store. Available at: https://store.steampowered.com/app/70/
[^24]: Wikipedia (n.d.). _Field of view in video games_. Wikipedia. Available at: https://en.wikipedia.org/wiki/Field_of_view_in_video_games
[^25]: Wikipedia (n.d.). _Super Mario 64_. Wikipedia. Available at: https://en.wikipedia.org/wiki/Super_Mario_64
[^26]: Wikipedia (n.d.). _God of War (2018 video game)_. Wikipedia. Available at: https://en.wikipedia.org/wiki/God_of_War_(2018_video_game)
[^27]: Valve (n.d.). _God of War_. Steam Store. Available at: https://store.steampowered.com/app/1593500/
[^28]: Epic Games (n.d.). _Using Spring Arm Components in Unreal Engine_. Epic Developer Community Documentation. Available at: https://dev.epicgames.com/documentation/en-us/unreal-engine/using-spring-arm-components-in-unreal-engine
[^29]: Skillbox Media (n.d.). _50 principles for creating a good game camera_ (in Russian; a summary of J. Nesky's talk "50 Camera Mistakes", GDC 2014). Skillbox. Available at: https://skillbox.ru/media/gamedev/50-principov-vazhnyh-dlya-sozdaniya-horoshey-igrovoy-kamery/
