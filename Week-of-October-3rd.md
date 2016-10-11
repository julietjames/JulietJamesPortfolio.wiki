##10/3/16
Today I fixed a problem I was having with my admin button for the combined UI, and eventually got it to work properly. Then I worked on adding the info button the motion machine UI, and the pneumatic arm UI, but got sidetracked by working on the demo scene so I never finished the info button. I did however get the demo scene to mostly work, but I think there are a few more things I need to fix before the code is fully functional.

##10/4/16
I have almost completely finished the code for the combined UI for the pneumatic arm and motion machine. I just need to test that the UI works properly with the hardware code, and add finishing touches to the code. Today I added the info buttons to the control panels for both games, which took me a really long time because I didn't realize that I was editing the wrong files, meaning that any changes I made would not show up when I refreshed the UI. Here is my code for the combined UI:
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
var infoImg;

// This function would preload any images used by p5
// You can see an example of this in the Console 4 or 10 code
function preload() {
    logo = loadImage("/libs/images/sphere.png");
    infoImg = loadImage("/libs/images/infoButton.png");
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
  this.gameButtonActions = [this.startMotionMachineButtonAction.bind(this), this.startPneumaticArmButtonAction.bind(this)];
  AdminSketch = new AdminSketch(manager, stage, BCSketch, this.gameButtonNames, this.gameButtonActions);

  //Here we create the menu scene. It a simple ButtonScene with one button with the following names and button action
  var menuButtonNames = ["Motion Machine", "Pneumatic Arm"];
  var menuButtonActions = [motioMachineSelect, pneumaticArmSelect];
  // Buttonscene is part of a custom library
  // function ButtonsScene(title, subtitle, buttonNames, buttonActions, homeButtonAction, nextButtonAction, buttonType, textAttrs){}

  var startSceneButtons = ["Play Game","Demo"];
  var startSceneButtonActions = [this.startMotionMachineButtonAction.bind(this),this.motionMachineDemo.bind(this) ];
  this.MotionMenuScene = new ButtonsScene("Play the Game or Demo!", null, startSceneButtons, startSceneButtonActions, homeToMenuSceneAction, null, null, {size:100, leading:50});
  stage.addScene("MotionMenuScene", this.MotionMenuScene);

 var startSceneButtons = ["Play Game","Demo"];
 var startSceneButtonActions = [this.startPneumaticArmButtonAction.bind(this),this.pneumaticArmDemo.bind(this) ];
 this.PneumaticMenuScene = new ButtonsScene("Play the Game or Demo!", null, startSceneButtons, startSceneButtonActions, homeToMenuSceneAction, null, null, {size:100, leading:50});
 stage.addScene("PneumaticMenuScene", this.PneumaticMenuScene);


  MenuScene = new ButtonsScene("Choose Game", "LET'S START!", menuButtonNames, menuButtonActions, homeAction, null, null, null, {size:50, leading:50});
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

function motioMachineSelect() {
    stage.transitionTo('MotionMenuScene');
    manger.changeState(STATE_MOTIONMACHINE);
}

function pneumaticArmSelect() {
    stage.transitionTo('PneumaticMenuScene');
    manger.changeState(STATE_PNEUMATICARM);
}

function motionMachineDemo(){
    MOTIONMACHINE.master.events.motionMachineDemo();
}


function pneumaticArmDemo(){
    PNEUMATICARM.master.events.pneumaticArmDemoDemo();
}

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

##10/5/16
I went on the second trip to San Fransisco, which left today after school. We stopped for dinner in Paso Robles, and didn't get to the hotel until around 10:30pm.

#10/6/16
Today we went to Autodesk Gallery, and learned about the various programs Autodesk has, and how these programs are used in different industries. Autodesk programs are used to design/create many things, including cars, buildings, and special effects in movies (like Avatar). We also got to use one of Autodesk's programs while we were there because there was a workshop where we all got to design a chair on the computers they have there. Next we went to the Exploratorium, which was really fun because there were so many interesting things to see and do there.Then we went to the Golden Gate bridge and got to walk around for a little while, before going to get dinner, and then heading back to the hotel.

##10/7/17
Today we went to the Walt Disney Family Museum, and git to learn about the progression of Disney throughout Walt Disney's life, from when animation was first invented, to the creation of Disneyland. We then got to make our own stop-motion animations in small groups, which was really fun. After that we went to Astro Studios and got to hear about how they work with other companies to come up with design ideas for different products. We also got to see the workspace they have at Astro Studios, which was interesting because of how open and modern it is. Then we went to SAP international, and got given a tour of their offices while listening to someone talk about what it is they do there. Lastly we went to the Computer History Museum, which was really interesting, however I was so tired by this point that I found it difficult to focus for long enough to read about that all the different things were in the museum. I would definitely like to go back to that museum sometime when I have more energy. 

##10/8/16
This was the last day of the trip so we packed up the bus, and then went to the SFMOMA. I saw a lot of cool pieces of art there, and I especially like one exhibit that was a room with a strobe light and a textured metal that looked like it was made of water because of how the light reflected off of it. Then we went to the Musée Mécanique, where I sat outside with some other people partly because of how crowded it was inside where all the arcade games were, partly because you had to pay to play the games, and also because I wanted to watch the planes that were flying before the Blue Angels show. Then we watched the Blue Angels perform before heading home. We didn't get back to DP until around 11:30pm because we stopped for dinner in Gilroy. The whole trip was really fun and I am so happy that I got to go on it.