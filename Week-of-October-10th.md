##10/10/16
Today I worked on moving the demo scene sketches out of the combined UI file, and into the pneumatic arm and motion machine control panels. I realized that it had been way too long since I lasted tested to make sure that my UI code works properly with the hardware so I tried testing it, and ran into all sorts of problems. There are a whole bunch of errors that I'm going to need to fix with my code now and it's really confusing because I have added so many things to my code. In future I am definitely going to frequently check that my UI code works properly with the hardware, and not start working on a new piece of code until I'm sure that the one I wrote before it is functional. 

##10/11/16
Today I worked on testing all of the hardware code for the pneumatic arm through the UI, and finally got everything including the dial to work. Then I worked on making the demo loading scene functional, which took quite a long time as there were a number of different errors that needed to be fixed. I used the demo loading scene as an example for how to add loading scenes to the raise and lower arm, and the move to high/low tower commands, and was able to get it to work properly at first but then got an error that I ran out of time to fix. 

##10/14/16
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
var infoImg; //Image to be used as info button
var motionMachineCAD; //Image of CAD drawing for the motion machine
var pneumaticArmCAD; //Image of the CAD drawing of the pneumatic arm

// This function would preload any images used by p5
// You can see an example of this in the Console 4 or 10 code
function preload() {
	logo = loadImage("/libs/images/sphere.png");
	infoImg = loadImage("/libs/images/infoButton.png");
	pneumaticArmCAD = loadImage("/libs/images/pneumaticCAD.PNG");
	motionMachineCAD = loadImage("/libs/images/motionMachineCAD.PNG");
}

// This is one of the first functions that gets called when you load the interface
// It is the function that should initialize any variables you want to access from any scene
// and it should construct the scenes in the next heirarchy level down (Such as menu scenes and custom control scenes)

function setup() {
  // MASTER = true; // for two player mode, not necessary
  resizeCanvas(windowWidth, windowHeight);
  initMenuVariables();
  attrs = {fill:255, size:100, align:CENTER, style:BOLD, leading:50, strokeWeight:10, strokeColor:0}; //This is our text attributes variable
  
  BCSketch = new BCSketch(); //Defining the ball checking sketch
  stage.addScene("BCSketch", BCSketch); //Adds ball checking as a scene
  
  this.gameButtonImages = [motionMachineCAD, pneumaticArmCAD]; //Making a variable for the two CAD drawign button images, so they can be called together
  this.gameButtonNames = ["Motion Machine", "Pneumatic Arm"]; //Making a variable for the motion machine and pneumatic arm button names
  this.gameButtonActions = [this.startMotionMachineButtonAction.bind(this), this.startPneumaticArmButtonAction.bind(this)]; //Making a variable for the motion machine and pneumatic arm button actions
  AdminSketch = new AdminSketch(manager, stage, BCSketch, this.gameButtonNames, this.gameButtonActions); //Adds the admin sketch with the game button names and actions
  
  //Here we create the menu scene. It a simple ButtonScene with one button with the following names and button action
  var menuButtonNames = ["Motion Machine", "Pneumatic Arm"];
  var menuButtonActions = [motionMachineSelect, pneumaticArmSelect];
  // Buttonscene is part of a custom library
  // function ButtonsScene(title, subtitle, buttonNames, buttonActions, homeButtonAction, nextButtonAction, buttonType, textAttrs){}
  
  //Adds the motion machine and pneumatic arm buttons, and also adds the CAD drawings to go with each button. Comment below shows what each argument does
  //function ImageButtonsScene(title, description, gameButtonNames, buttonImages, buttonActions, buttonShape, homeButtonAction, nextButtonAction, backButtonAction, infoButtonAction, textAttrs){
  MenuScene = new ImageButtonsScene("Choose Game", null, menuButtonNames, gameButtonImages, menuButtonActions, 'rect', homeAction, null, null, null, null, attrs);
  stage.addScene("MenuScene", MenuScene);
  
  //Adds the console opening scene, which is what is displayed first when you open the console
  ConsoleOpeningScene = new ConsoleOpeningScene(openingAction);
  stage.addScene("ConsoleOpeningScene", ConsoleOpeningScene);
  
  //Adds the instruction scene, which tells the user information about what each button does 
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
  
  //Adds the admin button
  MenuScene.addActor(new AdminButton(adminAction));
  stage.addScene("MenuScene", MenuScene);
}

//Required draw function. Dont change
function draw() {
  stage.draw();
}

//Adds the admin button action, which transitions to the scene where you enter the passcode
function adminAction() {
  manager.changeState(STATE_IDLE);
  stage.transitionTo('AdminKeyPadScene');
  console.log("admin button");
}

//Adds the opening scene to the UI, and tells it to transition to the intruction scene
  function openingAction() {
  stage.transitionTo('ConsoleInstructionScene');
  }
  
//Adds the instruction scene after the console opening scene, and tells it to transition to the menu scene
  function instructionAction() {
  stage.transitionTo('MenuScene');
}

//Transitions to the motion machine menu scene where you can select either play or demo
function motionMachineSelect() {
	stage.transitionTo('MotionMenuScene');
	manager.changeState(STATE_MOTIONMACHINE);
}

//Transitions to the pneumatic arm menu scene where you can select either play or demo
function pneumaticArmSelect() {
	stage.transitionTo('PneumaticMenuScene');
	manager.changeState(STATE_PNEUMATICARM);
}

//Calls the event motionMachineDemo, telling the hardware code to perform the demo
function motionMachineDemo(){
	MOTIONMACHINE.master.events.motionMachineDemo();
}

//Calls the event pneumaticArmDemo, telling the hardware code to perform the demo
function pneumaticArmDemo(){
    PNEUMATICARM.master.events.pneumaticArmDemo();
}

////////////////////////////////////////////////// BUTTONS ////////////////////////////////////

// This starting scene has one buttons: A start button
function startMotionMachineButtonAction() {
	stage.transitionTo('ControlPanelMotionMachine'); // Switch to next scene --> "ControlPanel"
	manager.changeState(STATE_MOTIONMACHINE); // change state to MotionMachine
}

//Button that transitions to the pneumatic arm control panel 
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

//This home button transitions to the menu scene instead of all the way back to the console opening scene
function homeToMenuSceneAction() {
  try { 
    stage.getScene(stage.activeSceneName).resetScene(); 
  } catch(e) {
    console.log("no reset function");
  }
  stage.transitionTo('MenuScene');
}

//All these are needed to handle touch/mouse events properly
window.touchStarted = stage.touchStarted.bind(stage);
window.touchMoved = stage.touchMoved.bind(stage);
window.touchEnded = stage.touchEnded.bind(stage);
window.mousePressed = stage.mousePressed.bind(stage);
window.mouseDragged = stage.mouseDragged.bind(stage);
window.mouseReleased = stage.mouseReleased.bind(stage);
```