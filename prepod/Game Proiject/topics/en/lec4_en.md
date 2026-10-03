# Some Elements of Game Mechanics

> [!NOTE]
> Game mechanics (from the Greek μηχανική, “the art of invention”) are the set of rules and methods that define how the player interacts with a game and its world. Mechanics shape gameplay and determine how the game functions. They include game systems, goals, tasks, constraints, and methods of achieving success. They form the foundation of a game.

## Space

> [!TIP]
> Space is the game field in which the player's actions take place.

Game space is the so-called “magic circle” of gameplay. In simple terms, it is the set of places (locations) in which the game exists and the connections between them. In the context of mechanics, space is an abstract mathematical construct in which we temporarily set aside aesthetic details and focus on the structural properties of the game world.[1]

**Main properties of game space:** several key characteristics are usually distinguished. First, space can be `discrete` or `continuous` (often also called infinite in the literature). Second, it has a specific number of `dimensions` (one-, two-, three-dimensional, and so on). Third, game space consists of separate locations that may be connected to one another—or isolated—through different paths and transitions. We will examine these properties in detail.

---

> [!TIP]
> **Continuous space** is a space in which the hero’s movement within a particular field matters.
> **Discrete space** is a space in which movement within a particular field is not important; what matters is the player's presence in that field.

### Discrete and Continuous Space

Game space is divided into `discrete` and `continuous` (infinite) space. In discrete space, what matters is an object’s position in a particular cell or node; movement within the cell is insignificant. A classic example is a tic-tac-toe board: although players can place an X anywhere inside a cell, only the choice of the cell itself matters—there are 9 possible choices—not the exact position within it. Thus, tic-tac-toe is a discrete two-dimensional space consisting of a 3×3 grid. A chessboard works in a similar way. By contrast, in continuous space (often perceived as infinite in the context of a game), the movement across the field and the object's exact coordinates matter. A billiards table is an example: the ball can roll freely anywhere across the surface, and its position at any moment can be represented with arbitrarily precise coordinates. In other words, there are infinitely many intermediate positions between any two points, which is characteristic of continuous space.

The board game Monopoly provides discrete space in the form of a closed sequence of cells, while the classic platformer Super Mario Bros. uses discrete space (each screen block has significance). On the other hand, virtual worlds such as Minecraft and the open world of The Witcher 3 provide a practically continuous space for character movement. Although their maps are physically finite, players perceive them as very large worlds without artificial cells. Real-world games can also serve as examples: a chessboard is discrete, while billiards uses continuous space.

![Monopoly: discrete space](../../_images/04/04_Monopoly.jpg)

**Example of discrete space:** a section of a Monopoly board where movement is limited to cells. Players can move only from one cell to another, and the token’s exact position within a cell does not affect gameplay.

![Minecraft: open world](../../_images/04/04_minecraft.jpg)

**Example of continuous space:** a scene from Minecraft demonstrating an open world without visible cell boundaries. The player is free to move in any direction, and the position is calculated using continuous coordinates.

### Dimensions of Game Space

Game space may have different numbers of dimensions, which significantly affects gameplay and the perception of the world:

* `One-dimensional space (1D)` – movement is possible in only one direction or along one dimension, usually forward and backward. A typical example is a runner game. In Temple Run, for example, the character runs forward through a narrow corridor, while dodging is limited to switching lanes—movement is effectively along one axis. Another example is the falling pieces in Tetris, where only the vertical coordinate of the falling block matters. In essence, the player works with one dimension—the falling time and the sequence of pieces. Music rhythm games such as Guitar Hero can also be included here: notes move downward along a single line and require the player to press a button at the correct moment.

![Tetris: one-dimensional space](../../_images/04/04_tetris.png)

* `Two-dimensional space (2D)` – movement takes place along two axes, the X and Y plane. Most classic games use 2D space. Types of 2D games include platformers, where the hero runs and jumps across a plane, as in Super Mario Bros. or Hollow Knight; top-down games, such as Pac-Man or the early The Legend of Zelda games, where the character moves across a two-dimensional map; and side-scrolling games, such as Sonic the Hedgehog and Metroid, where the world unfolds horizontally and vertically on the screen.

![Super Mario Bros.: platformer](../../_images/04/04_SuperMarioBros.jpg)

* `Three-dimensional space (3D)` – movement occurs along three coordinates: width, height, and depth (X, Y, and Z). Examples include modern action games and shooters: the Grand Theft Auto series, with its large open 3D world; Counter-Strike, where characters move freely through three-dimensional arenas; and Assassin’s Creed, where the hero can run, jump, and climb through a three-dimensional city. In 3D space, camera and viewpoint mechanics are especially important because the world exists in every direction.

![Assassin's Creed: 3D space](../../_images/04/04_assasinsCreed2.jpg)

Pseudo-3D (2.5D) space is formally two-dimensional space in which an illusion of a third dimension is created. Such games look three-dimensional, but their mechanics remain essentially 2D. Examples include the early shooters Doom (1993) and Wolfenstein 3D: although the player sees the environment in perspective, underneath it is a two-dimensional map without a fully free vertical view. Isometric games such as Age of Empires and SimCity are another example: the world is rendered with pseudo-volume, but character coordinates are stored on a plane, while “height” is only conventional.

![Doom 1993: pseudo-3D](../../_images/04/04_doom1983.jpeg)

![SimCity: isometric projection](../../_images/04/04_simsity.jpg)

### Topology and Structure of Space

> [!TIP]
> Topology is the way in which different locations and areas are organized and connected in a game world—not only in a game world, but in the real world as well.

Game space can be organized in different ways, defining the topology of levels and routes. The main types of spatial organization and their effects are as follows:

* `Linear space.` The player moves through a level sequentially from point A to point B, without the possibility of taking a different route. This structure provides controlled storytelling and clear progression, but limits freedom. Its advantage is a concentrated story and a carefully controlled experience: developers know the order in which the player will see events. Examples include the campaigns of Call of Duty and Half-Life 2, where the player moves through level corridors, focusing on the story and action without being distracted by exploration.

![Half-Life: linear space](../../_images/04/04_halfLife.png)

* `Branching space.` Several paths or branches are available, and the player can choose a route. This type of space increases replayability—each choice creates a different experience—and allows players to personalize their playthrough. However, it is more difficult for the designer to account for every possible path combination. Examples include levels in Deus Ex and Dishonored, where objectives can be completed in different ways: through a ventilation shaft, by confronting the guards, or by finding a key. This creates a sense of freedom and meaningful choice.

![Dishonored: branching space](../../_images/04/04_dishonored_scheme.jpg)... ![Dishonored: gameplay view](../../_images/04/04_dishonored_view.jpg)

* `Open space (Open World).` A large, connected world that the player is free to explore in any direction. Quests can be completed in any order, and the space between story locations provides room for side activities. Advantages include a sense of freedom and immersion: the player plans their own route and exploration pace. Disadvantages include development complexity—the large world must be filled with interesting content—and the risk of a story that feels stretched out. Examples include The Elder Scrolls series, including Skyrim, The Witcher 3, and Breath of the Wild. The player can go almost anywhere, discover quests and secrets, and experience the story in their own order.

![The Witcher 3: open world](../../_images/04/04_witcher3.jpg)

* `Hub-and-spoke space.` This structure combines a central hub with level branches. The player returns to the central area, from which they gain access to individual levels or missions. Advantages include easier navigation—the player always returns “home” between missions—and greater variety, because each branch can offer a unique adventure. This approach creates a sense of progression while preserving some nonlinear variety. Examples include Super Mario 64, where Peach’s Castle is a hub containing level paintings; Destiny 2, where the Tower is a social hub from which missions are launched; and Crash Bandicoot, where levels are selected from a central location.

![Destiny 2: hub-and-spoke space](../../_images/04/04_destiny2.jpg)

### Properties of Space and Their Influence

Any game space can be described through a number of properties that affect gameplay:

* `Scale of space.` This is the size of the area in which the player operates and its level of detail. An intimate scale is a tiny space, such as a room or a single scene, and creates a confined, intense experience. A local scale is a limited area, such as a building or city block, providing a sense of closeness with somewhat more freedom. A regional scale covers an entire city or a large zone and allows the player to explore varied environments. A global scale encompasses countries, planets, or even galaxies, making the player feel part of a vast world. Scale affects the perceived importance of actions: in a room, every object matters, while in a global world the player focuses more on large-scale goals.

* `Connectivity of space.` This describes how geographically unified the game area is. In connected space, all locations are linked and can be reached on foot, as in Skyrim’s unified map without rigid loading screens. In disconnected space, the world is divided into separate levels with no direct path between them, such as missions selected from a menu. Conditionally connected space unlocks access to new areas as the player progresses or fulfills certain conditions, as in a metroidvania: areas are initially closed, then become accessible after the player gains a new ability. Connectivity affects freedom of movement: a connected world supports continuous travel, while a disconnected world allows large jumps in time and place but may weaken immersion.

* `Boundaries of space.` These are the methods used to limit the area the player can enter. `Hard boundaries` include invisible walls and force fields: the player physically cannot proceed because the character encounters an invisible obstacle. This is a simple method, but it can break the atmosphere when nothing in the world explains the barrier. `Soft boundaries` are dangerous zones or other mechanics that discourage the player from going farther rather than directly forbidding it. For example, in some games the character begins taking damage after leaving the map, or a message appears saying, “You are leaving the game area.” In The Witcher 3, high-level areas contain enemies that are too powerful for a new player, naturally discouraging distant travel. `Natural boundaries` are features of the world’s geography: steep mountains, an endless ocean, or cliffs surrounding a location. Such restrictions look believable—the player sees the mountains and understands that they cannot simply cross them—so they are often preferred to invisible walls. `Procedural boundaries` are a special case in which the game can generate endless empty locations or repetitions outside the “main” map to create the illusion of a continuous world. For example, in strategy games such as Civilization, the map may loop so that leaving one edge causes the player to appear at the opposite edge, creating a toroidal surface. In racing games, the track may be generated endlessly ahead of the player while they continue driving. Boundaries strongly affect the feeling of freedom: well-hidden boundaries, such as cliffs or forests, preserve immersion, while obvious boundaries, such as an invisible wall, can disappoint the player by suddenly reminding them that the world is limited.

> [!TIP]
> **A toroidal surface** is a surface shaped like a bagel or doughnut. In mathematics and topology, a toroidal surface is characterized by a hole in its center, which distinguishes it from a spherical surface. This shape makes it possible to create spaces with unique properties, such as infinite game maps where leaving one edge causes the player to appear at the opposite edge.

![Toroidal surface](../../_images/04/04_toroid.jpg)

* `Dynamism of space.` Space can be `static` or `change over time`. Static space does not change during the game—the level layout remains fixed. Dynamic space can change during gameplay. Examples include destructible environments, where Battlefield allows players to blow up walls and change the available cover and routes; procedurally generated levels, where each run in Spelunky creates a new maze; and seasonal changes or changing times of day, as in the Forza Horizon series, where weather and time affect visibility and the behavior of the track. Such changes make gameplay more varied and unpredictable.

### Psychological Effects of Space

Game space has a significant influence on the player’s emotions and psychological state:

* `Claustrophobia.` Tight, narrow spaces, such as the corridors of the spaceship in Alien: Isolation, can create anxiety and tension. Limited visibility and nearby walls produce an oppressive feeling that danger is close and there is nowhere to escape.

![Alien: Isolation: claustrophobic space](../../_images/04/04_alienIsolation.jpg)

* `Agoraphobia.` Wide, open spaces can evoke a feeling of vulnerability or loneliness. In Shadow of the Colossus, for example, the hero wanders through enormous wastelands, emphasizing both his loneliness and the grandeur of the world. In an open field, the player may feel unprotected because danger can come from any direction.

![Shadow of the Colossus: open spaces](../../_images/04/04_shadowOfCollosus.jpg)

* `Disorientation.` Complex, confusing locations—mazes and corridors that resemble one another—can cause the player to become lost. If the design intentionally confuses the player, with no landmarks and many repeating rooms, the player experiences stress because they cannot build a mental map. This effect is used in horror games and puzzles to intensify tension.

![The Shining maze: disorienting space](../../_images/04/04_ShiningMaze.jpg)

* `Sense of safety.` Conversely, well-designed space can create a feeling of comfort. A home base or a town with neutral NPCs is usually designed to help the player relax through broad visibility, which reduces the threat of a surprise attack, warm lighting, and music. The contrast between a “safe haven” and dangerous areas makes the gameplay more emotionally intense: after the stress of combat, the player returns to a safe space to recover.

![Dark Souls: bonfire as a resting point](../../_images/04/04_darkSoulsBonfire.jpg)

### Tactical Possibilities of Space

The spatial organization of a level directly determines the tactical techniques available to the player:

* `Cover.` Walls, barricades, and columns provide opportunities to hide from enemies. In shooters such as Gears of War, for example, the level design is filled with objects of appropriate height for the cover system. Without them, combat would proceed very differently, and players would remain constantly exposed.

* `Height and verticality.` A multilevel landscape—hills, buildings, and towers—provides the tactical advantage of high ground. Elevated positions allow players to fire downward while increasing their field of view and visibility range. A sniper position on a roof or hill is much more effective than shooting from level ground. Many games, including Battlefield and Halo, use towers, floors, and other elevated positions as key control points.

* `Chokepoints.` When space narrows—at doorways, bridges, or corridors—a small number of characters can hold back a superior force. This is a tactical element. For example, the legendary 300 Spartans—not from a game—held a narrow pass. In games, narrow corridors allow players to set ambushes or control a crowd of enemies one at a time.

* `Open spaces for maneuvering.` Large fields and plazas provide room for free movement: the player can flank an enemy and use speed to their advantage. In Monster Hunter or Dark Souls, bosses are easier to defeat in an arena with sufficient space, where the player can run and dodge. In a confined space, the fight would be much more difficult. Open areas are also favorable for ranged combat, because a sniper or archer is effective while there is enough distance.

### Non-Standard Spatial Mechanics

Sometimes games go beyond ordinary geometry by offering nonlinear spaces closely connected with time and special rules:

* `Temporal anomalies in space.` Some game worlds change over time or exist across several eras. For example, The Legend of Zelda: Majora’s Mask makes the player experience the same locations in a three-day time loop. When time is reset, the world rolls back and previously completed changes disappear. This is a special case: space appears nonlinear because time is cyclical. Another example is time travel. In Chrono Trigger, the same places exist in different historical eras—a prehistoric village versus the same area in a post-apocalyptic future—and actions in the past change the appearance of a location in the future. Thus, time becomes part of the spatial mechanics, making the structure of the world more complex.

* `Portals and instantaneous transitions.` The game Portal clearly demonstrated how portal mechanics can break the Euclidean geometry of a level. By shooting two linked portals onto different surfaces, the player can exit through one and immediately enter the other, effectively moving through space instantaneously. This requires a new type of thinking and puzzle-solving. Magical portals also appear in other games, such as the teleporters in Dishonored and Prey. They create nonlinearity: a level is no longer simply a network of corridors, but can “fold” through a transition that bypasses intermediate points.

* `Dynamically changing space.` We have already mentioned destructible levels: this is a case in which space itself changes during gameplay. Another option is procedural generation, where the game creates a new version of a location each time. In Spelunky, Dead Cells, and other roguelike projects, the cave or dungeon is generated again after the player dies. As a result, space is unpredictable and nonlinear from one run to the next. Seasonal changes in online games can also be included here. In Fortnite or GTA Online, updates introduce new districts and change the terrain, buildings, and climate. Players must constantly adapt to the transforming space.

### Nested Spaces

> [!IMPORTANT]
> **Nested spaces** are a hierarchical system of “spaces within spaces.” One large space contains another space of a smaller scale, and so on. Each nested location can have its own rules and connections to the outside world. In practice, most games use a nested world structure. For example, a large open-world RPG may have a global world map showing cities and dungeons. These cities are also spaces containing buildings or rooms. Rooms may contain even smaller areas, such as chests or interfaces. This multilayered approach makes it possible to combine a large scale with a high level of detail. When you travel through Skyrim, you see city icons; when you enter a city, you enter a separate space with streets and houses; when you enter a house, you move into an even smaller space—the interior. The player perceives all of this as a coherent whole, even though technically these are different levels of nesting.

#### Principles of Nested Spaces

* `Hierarchy.` Each space occupies a specific position in the hierarchy of worlds. The macro level contains meso levels, which contain micro levels, and so on. For example: “Galaxy > Planet > Location > Room.” The player usually perceives only one level directly, but connections exist between levels, such as a city icon on a map or a door into a building.

* `Scalability.` Different scales and interaction rules apply at different levels of nesting. On a global map, one step may represent kilometers, while inside a room it may represent centimeters. This makes gameplay optimization possible: at the global level, every tree does not need to be modeled, while at the micro level the environment can be developed in detail.

* `Connectivity between levels.` Logical transitions exist between nested spaces. They are usually clear to the player: a door leads into a house, which is a transition to the micro level, while leaving the house returns the player to a city street, back at the meso level. Connections may be physical, such as doors and portals, or interface-based, such as a menu command to enter a dungeon. What matters is that the player understands that they have moved while the game world retains its coherence.

* `Autonomy.` Each spatial level can have its own rules and mechanics that are partly independent of the others. For example, on Fallout’s global map, the character moves as a marker, step by step and with a chance of random encounters, while combat, a micro-space, uses a real-time system or VATS. This autonomy adds variety to gameplay: the player has different tasks and experiences in different “layers.”

#### Types of Nested Spaces

**By scale of nesting:**

- `Macro-space` – the largest level, such as the entire world, a continent, or a galaxy. Meso-space is the middle level, such as a particular location, city, or zone. Micro-space is the smallest level, such as a room, building, or specific scene. For example, in the strategy game Civilization, the macro level is the global world map, the meso level is a particular area with cities—or a tactical battle, if one existed—and the micro level is the city screen where buildings are constructed.

**By functionality:**

- `Navigation spaces` – used for quickly moving between locations, such as a world map with points of interest.

- `Interactive spaces` – where the main gameplay takes place, such as a battlefield or dungeon where the player fights and collects items.

- `Informational spaces` – screens embedded in the world that display data, such as an in-game computer terminal where the player views information or an inventory designed as an in-world object. These spaces are often implemented through the interface, but conceptually they are part of the game’s hierarchy.

*Examples of nested structures in games:*

`Civilization VI`: the macro level is the global world map with continents; the meso level consists of individual hexes—territories with terrain details and units; the micro level is the interface of a city or individual unit, where local decisions are made.

![Civilization VI: meso level](../../_images/04/04_civa6_macro.jpg)

![Civilization VI: micro level](../../_images/04/04_civa6_micro.webp)

`The Elder Scrolls V: Skyrim`: the macro level is the province of Skyrim, viewed from above, including the fast-travel system between major locations; the meso level consists of the territories through which the hero travels, such as forests, cities, and fortresses; the micro level is the interior of a building or cave, with its own details and enclosed spaces.

![Skyrim: macro level](../../_images/04/04_skyrim_macro.jpg)

`World of Warcraft`: the macro level consists of continents on the global map, between which the player travels by airship or ship; the meso level consists of zones and regions on a single continent, which the character can freely traverse; the micro level consists of dungeons and instances, separately loaded locations for groups of players.

![World of Warcraft: MMORPG world](../../_images/04/04_Wow.avif)

#### Advantages of Nested Spaces

`Content organization.` The world is divided into understandable parts, so the player is not overwhelmed by the entire universe at once. The player can move from general to specific: first view the world map, then select a region, a city, and finally a particular building. This structures the experience and teaches the player gradually.

`Complexity management.` It is easier for developers to work with separate parts: each space is developed autonomously while taking the context of its parent into account. It is also easier for players to understand the world layer by layer. For example, the player first learns how a city is organized and then moves to the world level with an understanding of the basic mechanics.

`Content scalability.` It is easier to add new content within this structure. A new location can be attached to an existing map, or a new layer of interaction can be added without disrupting the rest of the world.

`Improved UX (user experience).` Nesting enables intuitive navigation. The player understands where they are: “I am in a city in the north of the continent,” and inside the city, “I am in a tavern.” This resembles real life, where we use nested concepts such as country–city–house. Well-designed nesting strengthens immersion.

`Performance optimization.` The game can load only the details needed for the current spatial level. When the player is in a room, there is no need to keep the entire world in memory; the contents of the room and possibly nearby areas are sufficient. Streaming and LOD (levels of detail) technologies are used to create smooth transitions between spaces. As a result, large worlds become technically feasible.

#### Problems and Solutions in Nested Structures

`Navigation and orientation.` The player may become confused, especially when there are many transitions between levels. The question “Where am I, and how do I get back?” is common in a complex hierarchy. The solution is to provide clear signs and maps. A city mini-map, dungeon exit markers, and “you are here” indicators on the global map all reduce disorientation. Consistency in transitions is also important: doors should always look like doors, and city exits should be marked by gates, and so on.

![An example of clinical topographical cretinism: Roronoa Zoro](../../_images/04/04_Roronoa_Zoro_desorient.jpg)

`Loss of context between levels.` When the player goes “deep” into the hierarchy—for example, from the open world into the character’s personal inventory, which is also a space, although an interface-based one—there is a risk of losing the sense of connection with the outside world. The solution is to introduce visual connections and hints. For example, in Skyrim, when the player opens the map, an animation first shows the camera pulling away from the hero toward the sky. This allows the player to see the connection between their location and the global map. In strategy games, when entering a city, the player may see a part of the surrounding territory beyond the edge of the screen, reminding them where the city is located. “Breadcrumbs,” such as navigation labels reading “City > Tavern > Basement,” also help communicate the nesting structure.

`Interface complexity.` More levels mean more screens and panels. The player can become overwhelmed by the number of windows during transitions, such as the global map, local map, inventory, and journal, all of which represent different spaces. The solution is to introduce functionality gradually, as it becomes necessary. A responsive interface that displays only what is needed at the current level also reduces cognitive load. For example, while the player has not left the village, there is no need to display the global map; it can remain hidden until a later point.

`Technical limitations.` Transitions between spaces may involve loading times and delays that disrupt the game’s pace. Large worlds require a lot of memory. The solution is to use content streaming: the game loads parts of the world in the background as the player approaches them, hiding the loading process. Levels of detail (LOD) allow distant objects to use fewer resources while rendering only the nearby environment in detail. Modern games often use techniques such as narrow passages and elevators to load the next nested level unobtrusively without showing a loading screen.

