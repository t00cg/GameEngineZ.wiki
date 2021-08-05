# GameEngineZ

Javascript OOP-Event-Based GameEngine for [TIC80](https://tic80.com).

### Features:
* Javascript
* ObjectOrientated
* Visual Debugging
* Simple StateMachine (Title|Menu, Ingame) Init and Update
* GameObject-Tree (Objects with children)
* GameObject with Position, Size, Draw-Routine
* GameObject with Animationssystem 
* GameObject with Events
* * Init-Event
* * Update-Event
* * OnCollisionEvents
* * OnMouseOver / OnMouseClick
* * OnTimerEnd
* * OnDelete
* GameObjectClasses for Sprites, Natives, UI
* Camera(Map)-System
* Map-Animation-System
* Map-Check-System
* Simple Coding GUI-System

### In Action 
Next Game: XTypes (ShootEmUp)

### How to create a new project
* Copy gameenginez.tic
* or
* Console: 
* 1. new js 
* 2. copy&paste the engine into the code
* 3. save as XYZ.tic

### Minimal project


`// INIT ENGINE AND EMBED IT ... `
`var gameEngine = new GameEngineCustom();`
`gameEngine.init(); `

`function TIC()`
`{`
  `gameEngine.updateTic(); `
`}`

`// --------------`
`// CustomClasses`
`// --------------`
`function GameEngineCustom() {`
  `GameEngineZ.call(this);			`

		`this.player = null;`
	
	 `this.init = function() { `
						`// overwriting local gameobjects`
						`var obj = new GameObject();`
						`obj.name = "enemy";`
						`obj.x=40;obj.y=40;`
						`obj.addAnimValues( "idle",1,1,288,-1,1000);`
						`this.addGameObject(obj);						`
						`this.player = obj;`
		`}`
		
  `this.update = function() {`
						`if(btn(2)) this.player.x--; 					`
		`}`
`}				`



### Add an object to the system
