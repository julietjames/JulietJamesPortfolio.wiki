```javascript
'use strict'; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

// Set up a new stage
var floor = Math.floor;
var stage = new Stage();
var MASTER = true;

// manager variables
var manager;

// We need to declare each scene
var MenuScene,ControlPanelMotionMachine, ControlPanelPneumaticArm, AdminSketch, BCSketch, AdminButton;
var attrs;
var CosoleOpeningScene;
var ConsoleInstructionScene;

var logo; // Image to be used as slider knob

// This function would preload any images used by p5
// You can see an example of this in the Console 4 or 10 code
function preload() {
	logo = loadImage("/libs/images/sphere.png");
}

// This is one of the first functions that gets called when you load the interface
// It is the function that should initialize any variables you want to access from any scene
// and it should construct the scenes in the next heirarchy level down (Such as menu scenes and custom control scenes)
function setup() {
  // MASTER = true; // for two player mode, not necessary
  resizeCanvas(windowWidth, windowHeight);
  initMenuVariables();
  attrs = {fill:255, size:100, align:CENTER, style:BOLD, leading:50, strokeWeight:10, strokeColor:0}; //This is our text attributes variable
  
  BCSketch = new BCSketch();
  stage.addScene("BCSketch", BCSketch);
  
  this.gameButtonNames = ["Motion Machine", "Pneumatic Arm"];
  this.gameButtonActions = [this.MotionPlayOrDemoScene.bind(this), this.RobotPlayOrDemoScene.bind(this)];
  AdminSketch = new AdminSketch(manager, stage, BCSketch, this.gameButtonNames, this.gameButtonActions);
  
  //Here we create the menu scene. It a simple ButtonScene with one button with the following names and button action
  var menuButtonNames = ["Motion Machine", "Pneumatic Arm"];
  var menuButtonActions = [startMotionMachineButtonAction, startPneumaticArmButtonAction];
  // Buttonscene is part of a custom library
  // function ButtonsScene(title, subtitle, buttonNames, buttonActions, homeButtonAction, nextButtonAction, buttonType, textAttrs){}
  
  /*
  var mmButtonActions = [this.startMotionMachineButtonAction.bind(this),this.MotionPlayOrDemoScene.bind(this) ];
  this.MotionPlayOrDemoScene = new ButtonsScene("Motion Machine!", null, mmButtonNames, mmButtonActions, null, null, null, {size:100, leading:50});
  stage.addScene("MotionPlayOrDemoScene", this.MotionPlayOrDemoScene);
  
 var raButtonNames = ["Play","Demo"];
 var raButtonActions = [this.startPneumaticArmButtonAction.bind(this),this.startPneumaticArmButtonAction.bind(this) ];
 this.RobotPlayOrDemoScene = new ButtonsScene("Robot Arm!", null, raButtonNames, raButtonActions, null, null, null, {size:100, leading:50});
 stage.addScene("RobotPlayOrDemoScene", this.RobotPlayOrDemoScene);
 */
  
  MenuScene = new ButtonsScene("Choose Game", "LET'S START!", menuButtonNames, menuButtonActions, null, null, null, {size:50, leading:50});
  stage.addScene("MenuScene", MenuScene);
  
  ConsoleOpeningScene = new ConsoleOpeningScene(openingAction);
  stage.addScene("ConsoleOpeningScene", ConsoleOpeningScene);
  
  ConsoleInstructionScene = new ConsoleInstructionScene(instructionAction);
  stage.addScene("ConsoleInstructionScene", ConsoleInstructionScene);
  
  //Here we add an additional scene named "Motion Machine"
  ControlPanelMotionMachine = new ControlPanelMotionMachine();
  stage.addScene("ControlPanelMotionMachine", ControlPanelMotionMachine);
  
  //Here we add an additional scene named "Pneumatic Arm"
  ControlPanelPneumaticArm = new ControlPanelPneumaticArm();
  stage.addScene("ControlPanelPneumaticArm", ControlPanelPneumaticArm);
  
  //Finally we transition to our menu scene once everything has been created
  stage.transitionTo('ConsoleOpeningScene');  
  
  MenuScene.addActor(new AdminButton(adminAction));
  stage.addScene("MenuScene", MenuScene);
}

//Required draw function. Dont change
function draw() {
  stage.draw();
}

function adminAction() {
  manager.changeState(STATE_IDLE);
  stage.transitionTo('AdminKeyPadScene');
  console.log("admin button");
}

  function openingAction() {
  stage.transitionTo('ConsoleInstructionScene');
  }
  
  function instructionAction() {
  stage.transitionTo('MenuScene');
}

function MotionPlayOrDemoScene(){
	stage.transitionTo('MotionPlayOrDemoScene');
}

/*
function RobotPlayOrDemoScene(){
	stage.transitionTo('RobotPlayOrDemoScene');
}
*/

////////////////////////////////////////////////// BUTTONS ////////////////////////////////////

// This starting scene has one buttons: A start button
function startMotionMachineButtonAction() {
	stage.transitionTo('ControlPanelMotionMachine'); // Switch to next scene --> "ControlPanel"
	manager.changeState(STATE_MOTIONMACHINE); // change state to MotionMachine
}

function startPneumaticArmButtonAction() {
	stage.transitionTo('ControlPanelPneumaticArm'); // Switch to next scene --> "ControlPanel"
	manager.changeState(STATE_PNEUMATICARM); // change state to PneumaticArm
}

// Defines the home button for all other scenes
function homeAction() {
  try { 
    stage.getScene(stage.activeSceneName).resetScene(); 
  } catch(e) {
    console.log("no reset function");
  }
  stage.transitionTo('ConsoleOpeningScene');
}

//All these are needed to handle touch/mouse events properly
window.touchStarted = stage.touchStarted.bind(stage);
window.touchMoved = stage.touchMoved.bind(stage);
window.touchEnded = stage.touchEnded.bind(stage);
window.mousePressed = stage.mousePressed.bind(stage);
window.mouseDragged = stage.mouseDragged.bind(stage);
window.mouseReleased = stage.mouseReleased.bind(stage);
```
