# Lost on Campus
 
A 2D pixel-art game about starting university in Germany. We made it in 8 weeks as a first-year Software Engineering project at TH Aschaffenburg.
 
## About the game
 
You play May, an international student stuck in a virtual version of TH Aschaffenburg. To get home, you explore the campus and talk to people. Everyone needs help with something small. Along the way you collect pamphlets with real info about student life, like the Campus Card, the Mensa and student housing. Once you've helped everyone, the professor opens a portal home.
 
It takes 15 to 30 minutes to play.
 
## How to play
 
### Download (Windows and Mac)
 
1. Download the zip for your system from the [latest release](../../releases/latest).
2. Unzip it.
3. On Windows, run the .exe. Keep the .pck file in the same folder.
4. On Mac, open the app.
The builds aren't signed, so your computer might warn you first. On Windows, click *More info* and then *Run anyway*. On Mac, go to *System Settings → Privacy & Security* and click *Open Anyway*.
 
### Run it in Godot
 
1. Install [Godot 4](https://godotengine.org/download). Use the standard version, not .NET.
2. Download this repo as a ZIP and unzip it, or clone it.
3. In Godot, click *Import* and select `project.godot`.
4. Press F5.
### Controls
 
| Action | Key |
|---|---|
| Move | Arrow keys |
| Talk, interact, pick up | E |
| Next line of dialogue | E or Space |
| Pick a dialogue option | Up / Down |
| Inventory | I |
| Pause | Esc |
 
If you get stuck, check your pamphlets in the inventory or talk to people again.
 
## How it's built
 
- Godot 4 and GDScript
- Systems talk to each other through an EventBus with signals, so they don't depend on each other directly
- A flag system in GameState tracks quest progress and decides what each NPC says
- A dialogue engine with branching choices
- A state machine for player movement
- Hand-painted pixel scenes instead of tilemaps, to keep the scope small
- Git with feature branches and code reviews, a Kanban board and UML for planning
## Team Five Pixels
 
We built this from April to July 2026 for the Software Engineering course in Software Design International. None of us had used Godot before.
 
| Name | Role | Main work |
|---|---|---|
| Shoichi Hatano | Tech & Gameplay Lead | Core architecture, scene manager, EventBus, inventory, sound, player movement |
| Inno Paolo Burgos de Leoz | Coding, Documentation & QA | Dialogue engine, quest flag system, pamphlet window, pixel art for the campus, Mensa and dorm, project documentation |
| Siqi Zhan | Project Coordinator | Planning and Kanban, NPC dialogue, process documentation |
| Elene Bakradze | Art & UI Design | Campus map, characters, intro and outro, music, UI |
| Felipe Ramirez | Content & Level Design | Story, NPC dialogue, the game's tone |
 
Everyone helped with playtesting and bug fixing.
 
## Status
 
The game is finished and playable from start to end. We didn't get to a save system, a quest tracker or the easter eggs.

 
## Notes
 
In the making of this project, great deliberation was ever present among the fellowship. For its course was not set by the temptation of feature complexity, but by the ancient discipline of software engineering, as taught within the halls of the university.
 
