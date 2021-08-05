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

create a new class based on the gameengine and use init-methode and update-methode to create your objects.
everything is based on gameobject. add them to the engine with this.addGameObject(). the gameengine now looks for displaying or updating.

the following examples add a gameobject and overwrites locally. of course you could use a correct derived class .-)

```
// INIT ENGINE AND EMBED IT ... 
var gameEngine = new GameEngineCustom();
gameEngine.init(); 

function TIC()
{
  gameEngine.updateTic(); 
}

// --------------
// CustomClasses
// --------------
function GameEngineCustom() {
  GameEngineZ.call(this);			

this.player = null;

 this.init = function() { 
		// overwriting local gameobjects
		var obj = new GameObject();
		obj.name = "enemy";
		obj.x=40;obj.y=40;
		obj.addAnimValues( "idle",1,1,288,-1,1000);
                this.addGameObject(obj);
		this.player = obj;
	}
		
  this.update = function() {
		if(btn(2)) this.player.x--; 					
	}
}	
```				

### More complex work with Classes

Enemy Class

```
function Enemy() {
  GameObject.call(this);

		this.vx = -0.5;
		this.vy = 0.0;
		
  this.start = function() {
					this.category = "enemy";
					this.addAnimValues( "idle",1,1,320,322,1);								 
		}		
  this.update = function() {
				this.x = this.x+this.vx;
				this.y = this.y+this.vy;
		}
		this.onCollision = function( obj ){
				this.delete();
		}		
}
```

add this class in the GameEngineCustom

```
			var em = new Enemy();
						em.x = 200; 
						em.y=40;
						this.addGameObject(em);
```

**How the engine works, all functions and more examples coming soon.**
