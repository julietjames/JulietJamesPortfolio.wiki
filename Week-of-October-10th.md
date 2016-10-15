##10/10/16
Today I worked on moving the demo scene sketches out of the combined UI file, and into the pneumatic arm and motion machine control panels. I realized that it had been way too long since I lasted tested to make sure that my UI code works properly with the hardware so I tried testing it, and ran into all sorts of problems. There are a whole bunch of errors that I'm going to need to fix with my code now and it's really confusing because I have added so many things to my code. In future I am definitely going to frequently check that my UI code works properly with the hardware, and not start working on a new piece of code until I'm sure that the one I wrote before it is functional. 

##10/11/16
Today I worked on testing all of the hardware code for the pneumatic arm through the UI, and finally got everything including the dial to work. Then I worked on making the demo loading scene functional, which took quite a long time as there were a number of different errors that needed to be fixed. I used the demo loading scene as an example for how to add loading scenes to the raise and lower arm, and the move to high/low tower commands, and was able to get it to work properly at first but then got an error that I ran out of time to fix. 

##10/13/16
Today I fixed the problems I was having with the loading scenes for the pneumatic arm actions, and then added loading scenes to the motion machine actions as well. I tested the slider for the motion machine, and found that the cart would only move half way up the ramp when the slider was all the way to the right. Mr. Tran helped me fix this problem, which was caused by the fact that I had called the function for the slider's action in half of two different ways. I needed to look in the functions library and find the type of function that I wanted to use and stick with one rather than combining pieces if both. The two options are to either have the code set a target position when the slider is moved, and not check the position of the slider until it reaches its target position, or have it set its target position and then continually check to see if the slider position has moved, and update its target position accordingly.
 
##10/14/16
Today I finally finished my custom UI and got everything to work for the hardware code and the UI code! I'm really happy because I feel like I understand so much more of what I am doing now, which makes it more fun and interesting. The last thing I had to do today to finish was add the CAD model drawing of the motion machine and pneumatic arm to the UI, which I eventually figured out with help from other people. Here is a bunch of my hardware and UI code: 
 
##Combined UI Sketch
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

##Control Panel Motion Machine
```javascript
"use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function ControlPanelMotionMachine() {
	
  /////////////////////////////// BASIC SETUP ///////////////////////////////
	
  Scene.call(this); //Necessary for all custom scenes calls the default Scene constructor
  
  attrs = {size:25, leading:25}; //Redefining the size of text for smaller text fields
  
  //Setting maximum variables
  this.maxDistance = 200;
  
  //Creating the colorful "Mondrian" border and adding it to the scene
  this.bgBorder = new BackgroundBorder();
  this.addActor(this.bgBorder);
  
  //Creating and adding the HomeButton and giving it the homeAction defined in sketch.js
  this.homeButton = new HomeButton(homeAction);
  this.addActor(this.homeButton);
  
  //Creating and adding the InfoButton and giving it the infoButtonAction 
  this.infoButton = new InfoButton(this.infoButtonAction.bind(this));
  this.addActor(this.infoButton);
  
  //Creating and adding the title text
  this.title = new Label(windowWidth/2, windowHeight*0.16, "Motion Machine", {size:70, leading:50});
  this.addActor(this.title);
  
  
  /////////////////////////////// BUTTONS /////////////////////////////////
  
  // Create custom buttons to add to scene using "Textbutton" constructor
  // function TextButton(x pos, y pos, width, height, bgColor, text, textattrs, action, shape, nudge) {
  
  this.moveRailUp = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"purple", // color of button
									"Move Cart Up", // text on button
									attrs, // text attributes
									this.moveRailUpAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveRailUp); // Adds button "actor" to the scene
  
  this.moveRailDown = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Move Cart Down", // text on button
									attrs, // text attributes
									this.moveRailDownAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveRailDown); // Adds button "actor" to the scene
  
  this.moveSteps = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Turn On Stairs", // text on button
									attrs, // text attributes
									this.moveStepsAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveSteps); // Adds button "actor" to the scene
 
 this.stepsOff = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"purple", // color of button
									"Turn Off Stairs", // text on button
									attrs, // text attributes
									this.stepsOffAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.stepsOff); // Adds button "actor" to the scene
  
  this.openGate = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"purple", // color of button
									"Open Gate", // text on button
									attrs, // text attributes
									this.openGateAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.openGate); // Adds button "actor" to the scene
  
  this.closeGate = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Close Gate", // text on button
									attrs, // text attributes
									this.closeGateAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.closeGate); // Adds button "actor" to the scene
  
  
  
  //////////////////////// SLIDER FIXED IMPLEMENTATION ////////////////////////
  
  // Creates custom slider buttons
  // function Slider(x pos, y pos, width, min value of slider, max value of slider, default value where the button starts, action) {
  var fixedSliderSize = windowWidth*0.5; 
  this.fixedPositionSlider =  new Slider(
                           windowWidth*0.15, // x position
                           windowHeight*0.73, // y position
                           fixedSliderSize, // size of slider
                           0, // min value of slider
                           229, // max value of slider
                           0, // default value of slider
                            this.fixedChangePosition.bind(this)); // action to call on slider change
  this.fixedPositionSlider.sliderImage(logo); // "sliderImage" sets the image of the knob of the slider object
  this.addActor(this.fixedPositionSlider); // adds slider to scene

  
  // Label adds text to a scene
  // function Label(x pos, y pos, text, textattrs, width, height) 
  this.fixedSlideLabel = new Label(
                       windowWidth*0.4, // x position
                       windowHeight*0.69, // y position
                       "Position\n\n\n0mm                                         230mm", // text
                       {size: windowWidth*0.03, leading: windowHeight*0.075}); // text attributes
  this.addActor(this.fixedSlideLabel); // adds text to scene
  

  var startSceneButtons = ["Play Game","Demo"]; //Adding text to the menu scenes of the motion machine and pneumatic arm UIs
  var startSceneButtonActions = [this.startMotionMachineButtonAction.bind(this),this.motionMachineDemo.bind(this) ]; //Adds the button action for the motion machine start scene
  this.MotionMenuScene = new ButtonsScene("Play the Game or Demo!", null, startSceneButtons, startSceneButtonActions, homeToMenuSceneAction, null, null, {size:100, leading:50}); //adds the buttons and the text to the motion machine menu scene
  stage.addScene("MotionMenuScene", this.MotionMenuScene); //Adds the motion machine menu scene
  
 manager.setEventHandler(MOTIONMACHINE.tablet.events.finishAction, this.finishAction.bind(this)); //Not gonna lie, I don't really get what this line does
}

_inherits(ControlPanelMotionMachine, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR

///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////

//Transitions to the Motion Machine control panel
ControlPanelMotionMachine.prototype.startMotionMachineButtonAction = function() {
	stage.transitionTo('ControlPanelMotionMachine');
  manager.changeState(STATE_MOTIONMACHINE); //Changes state to motion machine
}

//Makes the motion machine run its demo when this function is called through pressing a button
ControlPanelMotionMachine.prototype.motionMachineDemo = function() {
	console.log("callMotionMachineStartSceneDemoAction");
  MOTIONMACHINE.master.events.motionMachineDemo(); //
  stage.pause("Demoing Motion Machine");
}

////Allows the HW code to call finishAction when it is done performing an action, and then resumes the UI
ControlPanelMotionMachine.prototype.finishAction = function() {
	console.log("callMotionMachineFinishAction");
  stage.resume();
  stage.transitionTo('motionMachineSelect');
}

// Moves The Cart Up
ControlPanelMotionMachine.prototype.moveRailUpAction = function() {
	console.log("moveRailUpButtonPress");
  MOTIONMACHINE.master.events.moveRailUp(); 
  stage.pause("Moving Cart Up");
}

// Move The Cart Down
ControlPanelMotionMachine.prototype.moveRailDownAction = function() {
	console.log("moveRailDownButtonPress");
  MOTIONMACHINE.master.events.moveRailDown();
  stage.pause("Moving Cart Down");
}

// Turn On Steps
ControlPanelMotionMachine.prototype.moveStepsAction = function() {
	console.log("moveStepsButtonPress");
  MOTIONMACHINE.master.events.moveSteps();
}

// Turn Off Stairs
ControlPanelMotionMachine.prototype.stepsOffAction = function() {
	console.log("stepsOffButtonPress");
  MOTIONMACHINE.master.events.stepsOff();
}

// Open The Gate
ControlPanelMotionMachine.prototype.openGateAction = function() {
	console.log("openGateButtonPress");
  MOTIONMACHINE.master.events.openGate();
  stage.pause("Opening Gate");
}

// Close The Gate
ControlPanelMotionMachine.prototype.closeGateAction = function() {
	console.log("closeGateButtonPress");
  MOTIONMACHINE.master.events.closeGate(); 
}
  
  // This is what the slider does when it is called
ControlPanelMotionMachine.prototype.fixedChangePosition = function(sliderValue) {
	console.log("Current value of slider" + sliderValue);
	manager.change(MOTIONMACHINE.master.values.stepperPosition, sliderValue);
}

//info about the game is displayed
ControlPanelMotionMachine.prototype.infoButtonAction = function(){
  console.log("info button clicked");
  this.infoButton.disable();
  var infoText ="The objective of this game is to move the \n \n \n ball up the ramp, allow it to roll to \n \n \n the steps before turning on the steps, \n \n \n and lastly open the gate to allow \n \n \n the ball to return to the starting position.";
  this.infoPopup = new InfoButtonAction(infoText, this.infoAction.bind(this));
  this.infoPopup.z = 10;
  this.infoButtonSym = this.addActor(this.infoPopup);
 }

 //Tells the info button to disappear when the info scene is pressed
  ControlPanelMotionMachine.prototype.infoAction = function() {
    this.removeActor(this.infoButtonSym);
    this.infoButtonSym = null;
    console.log("info button disappear");
    this.infoButton.enable();
 }

//This happens when the tablet event finishedAction() is called by the Arduino
//It simply resumes the scene
ControlPanelMotionMachine.prototype.finishedAction = function() {
  stage.resume();
}
```  

##Control Panel Pneumatic Arm
```javascript
"use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function ControlPanelPneumaticArm() {
	
  /////////////////////////////// BASIC SETUP ///////////////////////////////
	
  Scene.call(this); //Necessary for all custom scenes calls the default Scene constructor
  
  attrs = {size:25, leading:25}; //Redefining the size of text for smaller text fields
  
  //Setting maximum variables
  this.maxDistance = 200;
  
  //Creating the colorful "Mondrian" border and adding it to the scene
  this.bgBorder = new BackgroundBorder();
  this.addActor(this.bgBorder);
  
  //Creating and adding the HomeButton and giving it the homeAction defined in sketch.js
  this.homeButton = new HomeButton(homeAction);
  this.addActor(this.homeButton);
  
  this.infoButton = new InfoButton(this.infoButtonAction.bind(this));
  this.addActor(this.infoButton);
  
  //Creating and adding the title text
  this.title = new Label(windowWidth/2, windowHeight*0.16, "Pneumatic Arm", {size:70, leading:50});
  this.addActor(this.title);
  
  /////////////////////////////// BUTTONS /////////////////////////////////
  
  // Create custom buttons to add to scene using "Textbutton" constructor
  // function TextButton(x pos, y pos, width, height, bgColor, text, textattrs, action, shape, nudge) {
  
  this.raiseArm = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Raise Arm", // text on button
									attrs, // text attributes
									this.raiseArmAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.raiseArm); // Adds button "actor" to the scene

  this.lowerArm = new TextButton(
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Lower Arm", // text on button
									attrs, // text attributes
									this.lowerArmAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.lowerArm); // Adds button "actor" to the scene
  
  this.moveToHighTower = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Move to High Tower", // text on button
									attrs, // text attributes
									this.moveToHighTowerAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToHighTower); // Adds button "actor" to the scene
  
  this.moveToLowTower = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Move to Low Tower", // text on button
									attrs, // text attributes
									this.moveToLowTowerAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToLowTower); // Adds button "actor" to the scene
  
  this.turnOnElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Electromagnet On", // text on button
									attrs, // text attributes
									this.turnOnElectromagnetAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.turnOnElectromagnet); // Adds button "actor" to the scene
  
  this.turnOffElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Electromagnet Off", // text on button
									attrs, // text attributes
									this.turnOffElectromagnetAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.turnOffElectromagnet); // Adds button "actor" to the scene
  
  this.moveToHome = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.7 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Home", // text on button
									attrs, // text attributes
									this.moveToHomeAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToHome);



//Controls position of arm using the dial
  var wheelSize = 275;
  this.dial = new Speedometer(windowWidth*0.2 - wheelSize/2, windowHeight*0.77 - wheelSize/2, wheelSize, wheelSize, this.armDialAction.bind(this), 0, 1, 135, 45);
  this.speedLabel = new Label(windowWidth*0.32, windowHeight/2 + 150, "Desired Speed:\n0 RPS", attrs);
  this.addActor(this.dial);
  this.addActor(this.speedLabel);
//function Speedometer(x, y, width, height, onChange, deadZoneSize, scaler, minAngle, maxAngle) {
	
 var startSceneButtons = ["Play Game","Demo"]; //Adding text to the menu scene of the pneumatic arm UI
 var startSceneButtonActions = [this.startPneumaticArmButtonAction.bind(this),this.pneumaticArmDemo.bind(this) ]; //Adds the button action for the pneumatic arm start scene
 this.PneumaticMenuScene = new ButtonsScene("Play the Game or Demo!", null, startSceneButtons, startSceneButtonActions, homeToMenuSceneAction, null, null, {size:100, leading:50}); //adds the buttons and the text to the pneumatic arm menu scene
 stage.addScene("PneumaticMenuScene", this.PneumaticMenuScene); //Adds the pneumatic arm menu scene
 
 manager.setEventHandler(PNEUMATICARM.tablet.events.finishAction, this.finishAction.bind(this)); //Yeah no, don't really understand what this one does either
}

_inherits(ControlPanelPneumaticArm, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR



///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////

//Goes to the pneumatic arm control panel when the button is pressed
ControlPanelPneumaticArm.prototype.startPneumaticArmButtonAction = function() {
	stage.transitionTo('ControlPanelPneumaticArm');
  manager.changeState(STATE_PNEUMATICARM); //Changes state to pneumatic arm
}

//Calls the demo, making the arm run its demo
ControlPanelPneumaticArm.prototype.pneumaticArmDemo = function() {
	console.log("callPneumaticArmStartSceneDemoAction");
  PNEUMATICARM.master.events.pneumaticArmDemo(); //
  stage.pause("Demoing Pneumatic Arm");
}

//Allows the HW code to call finishAction when it is done performing an action, and then resumes the UI
ControlPanelPneumaticArm.prototype.finishAction = function() {
  console.log("callPneumaticArmFinishedAction");
  stage.resume();
  stage.transitionTo('pneumaticArmSelect');
}

// Raises arm
ControlPanelPneumaticArm.prototype.raiseArmAction = function() {
	console.log("Raise Arm");
  PNEUMATICARM.master.events.raiseArm(); //change the p
  stage.pause("Raising Arm");
}

// Lowers arm
ControlPanelPneumaticArm.prototype.lowerArmAction = function() {
	console.log("LowerArmButtonPress");
  PNEUMATICARM.master.events.lowerArm();
  stage.pause("Lowering Arm");
}

// Moves arm to high tower
ControlPanelPneumaticArm.prototype.moveToHighTowerAction = function() {
	console.log("MovetoHighTowerButtonPress");
  PNEUMATICARM.master.events.moveToHighTower();
   stage.pause("Moving To High Tower");

}

// Moves arm to low tower
ControlPanelPneumaticArm.prototype.moveToLowTowerAction = function() {
	console.log("MovetoLowTowerButtonPress");
  PNEUMATICARM.master.events.moveToLowTower();
  stage.pause("Moving To Low Tower");
}

// Turns on the electromagnet
ControlPanelPneumaticArm.prototype.turnOnElectromagnetAction = function() {
	console.log("ElectromagnetOnButtonPress");
  PNEUMATICARM.master.events.turnOnElectromagnet(); 
}

// Turns off the electromagnet
ControlPanelPneumaticArm.prototype.turnOffElectromagnetAction = function() {
	console.log("ElectromagnetOffButtonPress");
  PNEUMATICARM.master.events.turnOffElectromagnet();
}

//Moves the arm to home
ControlPanelPneumaticArm.prototype.moveToHomeAction = function() {
	console.log("MoveHomeButtonPress");
  PNEUMATICARM.master.events.moveToHome();
}

// This is what the dial does when it is called
ControlPanelPneumaticArm.prototype.armDialAction = function(armDialPosition) {
	console.log("Current value of arm dial" + armDialPosition);
	manager.change(PNEUMATICARM.master.values.stepperPosition, armDialPosition);
}

//info about the game is displayed
ControlPanelPneumaticArm.prototype.infoButtonAction = function(){
  console.log("info button clicked");
  this.infoButton.disable();
  var infoText ="The objective of this game is to move \n \n \n the ball between the towers by controlling \n \n \n the position of the pneumatic arm, \n \n \n raising and lowering the arm, and \n \n \n turning the electromagnet on and off.";
  this.infoPopup = new InfoButtonAction(infoText, this.infoAction.bind(this));
  this.infoPopup.z = 10;
  this.infoButtonSym = this.addActor(this.infoPopup);
 }

 //Tells the info button to disappear when the info scene is pressed
  ControlPanelPneumaticArm.prototype.infoAction = function() {
    this.removeActor(this.infoButtonSym);
    this.infoButtonSym = null;
    console.log("info button disappear");
    this.infoButton.enable();
 }
```  

##Motion Machine Hardware Code
```c++
//////////////////////////////////////////////////////////
//                  Motion Machine Code                 //
//                    by Juliet James                   //
//                   September 2, 2016                  //
//////////////////////////////////////////////////////////

#include "SpeedyStepper.h" //Including the type SpeedyStepper
#include "RCServo.h" //Including the Servo of the gate
#include "states.h" //Including the states file
namespace MOTIONMACHINE {
	SpeedyStepper cartStepper; //Red cart
	RCServo gateServo; //Gate

	int motorPin = 3; //Pin at which the steps are connected to board
	int gateServoPin = 28; //Pin at which the gate is connected to board
	int homeLimitSwitchPin = 29; //Pin at which the limit switch is connected to board
	int homeSensor = 25; //Pin at which the home sensor is connected to board
	int maxDistance = 305; //Setting the maximum distance the cart will move up the track
	int speedInMillimeters = 20; //Setting the speed of the cart
	int accelerationInMillimeters = 10; //Setting acceleration of the cart
	int portPin = 1; //Pin at which the stepper motor is connected to board
	void setup() {
	  // put your setup code here, to run once:
	  pinMode (homeSensor, INPUT_PULLUP);
	  cartStepper.connectToPort(portPin);
	  cartStepper.enableStepper(); //Enables the stepper motor
	  cartStepper.setStepsPerMillimeter(25*4); //25 steps per millimeter
	  cartStepper.setSpeedInMillimetersPerSecond(speedInMillimeters); //20 millimeters per second
	  cartStepper.setAccelerationInMillimetersPerSecondPerSecond(accelerationInMillimeters);
	  gateServo.connectToPin(gateServoPin, 600, 2200, -1);
	  cartStepper.moveToHomeInMillimeters(-1, speedInMillimeters, maxDistance, homeLimitSwitchPin); //Starts by moving the cart to home
	}

	void loop() {
	  // allows the position of the cart to be controlled using a slider
	  if(stepperPosition.changed){
	  cartStepper.setupMoveInMillimeters(stepperPosition.value);
	  stepperPosition.changed = false;
  }
  cartStepper.processMovement();
}

//making the events in separate voids allows them to be called individually so the user can control them
	void events::closeGate() {
	  gateServo.setMoveToServoPosition(-1, 40);
	}
	//Opens the gate
	void events::openGate() {
	  gateServo.setMoveToServoPosition(1, 40);
	  delay(2000);
	  tablet::events::finishAction();
	}
	
	//Runs the stairs
	void events::moveSteps() {
	  pinMode (motorPin, OUTPUT);
	  digitalWrite (motorPin, HIGH);
	}
	
	//Turns stairs off
	void events::stepsOff() {
	  digitalWrite (motorPin, LOW);
	}

	//Moves the cart up the track
	void events::moveRailUp() {
	  cartStepper.moveToPositionInMillimeters(229);
	  tablet::events::finishAction();
	  }

	//Moves the cart down the track
	void events::moveRailDown() {
	  cartStepper.moveToPositionInMillimeters(0);
	  tablet::events::finishAction();
	}
	
	//Demos the whole motion machine sequentially 
	void events::motionMachineDemo() {
	if (digitalRead (homeSensor) == HIGH) {
    moveSteps();
    openGate();
    delay (2500);
    closeGate();
  }
// If sensor does not detect the ball, this code will run until the sensor detects the ball
  if (digitalRead (homeSensor) == LOW)
  {
    moveRailDown();
    moveRailUp();
    moveSteps();
    delay(3500);
	stepsOff();
    moveRailDown();
    openGate();
    delay (2500);
    closeGate();
  }
  tablet::events::finishAction(); //Tells the UI to resume
}
}
```  

##Pneumatic Arm Hardware Code
```c++
//////////////////////////////////////////////////////////
//                   Pneumatic Arm Code                 //
//                    by Juliet James                   //
//                   September 2, 2016                  //
//////////////////////////////////////////////////////////
#include "FlexyStepper.h"
#include "RCServo.h"
#include "states.h"
namespace PNEUMATICARM {
FlexyStepper armStepper; //declaring the type SpeedyStepper and naming it armStepper
RCServo electromagnetServo;

const int microstepping = 4;
const int transmission = 2; // output of arm has 2:1 transmission ratio
const float speedInRps = 0.25;//uses const float because the number has a decimal
const float speedInRpss = 0.25;
const float highTowerAngle = 86/360.0;//the angle of the high tower in relation to the home position 
const float lowTowerAngle = 146/360.0;//the angle of the low tower in relation to the position 
const int armMotionDelay = 1500;//setting the delay as an integer so it is easier to change
const int electroMagnetDelay = 2000;

const byte SHORT_SENSOR_PIN = 24;
const byte TALL_SENSOR_PIN = 23;
const byte HOME_SENSOR_PIN = 25;
const byte ELECTROMAGNET_PIN = 60;
const byte armPiston = 3;
const byte connectPortPin = 2;
float dialValue;
bool moving = false;//check to see if the arm is moving so it knows when to return to home

void setup() {
  // put your setup code here, to run once:
  pinMode(armPiston, OUTPUT);
  armStepper.connectToPort(connectPortPin);//uses connectPortPin instead of a number becasue it makes it easier to read, and to change the port
  armStepper.enableStepper();
  armStepper.setStepsPerRevolution(200 * microstepping * transmission);
  armStepper.setSpeedInRevolutionsPerSecond(speedInRps);
  armStepper.setAccelerationInRevolutionsPerSecondPerSecond(speedInRpss);

  electromagnetServo.connectToPin(ELECTROMAGNET_PIN, 1000, 2000, 0.0);//the 0.0 means that the electromagnet is off
  pinMode(SHORT_SENSOR_PIN, INPUT_PULLUP);//allowing the sensor for the short tower to turn on
  pinMode(TALL_SENSOR_PIN, INPUT_PULLUP);  
  pinMode(HOME_SENSOR_PIN, INPUT_PULLUP);

  // set our limit switches/proximity sensor pinModes
  events::moveToHome();
  


}

void loop() {
  //if the dial is moved to a certain position then the arm will move to that position
 if(stepperPosition.changed){
	  dialValue = stepperPosition.value;
	  dialValue = (dialValue - 135.0)/270.0;
	  armStepper.setTargetPositionInRevolutions(dialValue);
	  stepperPosition.changed = false;
  }
  armStepper.processMovement();

}
 

void events::moveToHome() {
  // if the arm is down by default, lift it before moving
  digitalWrite(armPiston, LOW);
  armStepper.moveToHomeInRevolutions(-1, speedInRps, 1, HOME_SENSOR_PIN);

}

//Tells arm to move to wherever the dial is set to
void moveArmInRevolutions(float revolutions)//is not an event because it's not an event you can call, but it is used in other events
{
  armStepper.moveToPositionInRevolutions(revolutions);
}

//Raises arm
void events::raiseArm() {//making it such that the event raisearm can be called through CMD
  digitalWrite(armPiston, LOW);
  tablet::events::finishAction();
}

//Lowers arm
void events::lowerArm() {
  digitalWrite(armPiston, HIGH);
  tablet::events::finishAction();
}

//Turns on the electromagnet
void events::turnOnElectromagnet() {
  electromagnetServo.setServoPosition(-1);
  
}

//Turns off the electromagnet
void events::turnOffElectromagnet() {
  electromagnetServo.setServoPosition(0);
}

//Moves the ball from low to high tower
void events::moveBallFromLowToHighTower() {
  events::moveToHome(); 
  moveArmInRevolutions(lowTowerAngle);
  delay(armMotionDelay);
  events::lowerArm();
  events::turnOnElectromagnet();
  delay(electroMagnetDelay);
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(highTowerAngle);
  events::lowerArm();
  delay(armMotionDelay);
  turnOffElectromagnet();
  events::raiseArm();
  moveArmInRevolutions(0);
  delay(armMotionDelay);
  
}

//Moves ball from high tower to low tower
void events::moveBallFromHighToLowTower() {
  events::moveToHome();
  events::raiseArm();
  moveArmInRevolutions(highTowerAngle);
  events::lowerArm();
  turnOnElectromagnet();
  delay(electroMagnetDelay);
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(lowTowerAngle);
  events::lowerArm();
  delay(armMotionDelay);
  events::turnOffElectromagnet();
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(0);
  delay(armMotionDelay);
  
}

//Moves arm to high tower
void events::moveToHighTower() {
  events::raiseArm();
  moveArmInRevolutions(highTowerAngle);
  tablet::events::finishAction();
}

//Moves arm to low tower
void events::moveToLowTower() {
  events::raiseArm();
  moveArmInRevolutions(lowTowerAngle);
  tablet::events::finishAction();
}

//Runs the pneumatic arm demo
void events::pneumaticArmDemo() {
	if(digitalRead(TALL_SENSOR_PIN) == false && moving == false) 
  {
    moveBallFromHighToLowTower();
  }
  if(digitalRead(SHORT_SENSOR_PIN) == false && moving == false)
  {
    moveBallFromLowToHighTower();
  }
    tablet::events::finishAction();//Tells the UI to resume when the demo is finished
}

}
```