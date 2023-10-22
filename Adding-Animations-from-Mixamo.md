# Importing an animation from MIXAMO for use in Unity

### Setup Steps
 - Sign in to mixamo
 - Select animations tab from top menu
 - Find animation that you want to import
	- _Animation ideally needs to be 'In Place' so that it doesnt affect the character position while playing the game._

### Downloading the animation
 - Select download
 - Format: FBX for Unity(.fbx)
 - FPS: 30
 - Skin: Without Skin
 - Keyframe Reduction: None

![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/c018336b-811f-476d-83c2-f5fa62e10a1f)

### Importing into Unity
 - Drag the downloaded .fbx file to the unity project files
	- _Currently character animations are in an `Characters > Fighter Data > Animations_
	- The file will consist of 2 parts; a hip object with transform information, and an animation clip. I have renamed this parent file for ease of understanding when it comes to the animation clips as they are named ambiguously (e.g Axe_SideSwing)
 	- ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/4060e486-0597-4c34-b9d7-b0330c13aa0d)
 - In the main .fbx file, there are some settings at the top (Model,Rig,Animation,Materials)
 	- Nothing needs changed in Model or Materials
	- In Rig:
		- Animation type: 'Humanoid'
		- Avatar Definition: Copy from other avatar
		- Source: **Select character avatar from the prefab used in scenes (e.g Paladin)**
		- Click Apply
		- ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/26fa9809-6b22-4f9f-bee6-84beb8c22eb0)
	- In Animation
		- OPTIONAL: Set loop time here to loop the animation (e.g idle animation). Not necessary for attack/death animations
		- See section below for ensuring correct rotation of pose

### On the character prefab
 - Select the character prefab you want to add animations to
 - With the character highlighted in the project file window, go to the top menu > window > animation > animator
 - In the animator window:
	- Go to parameters tab
	- Add a new parameter (Trigger). This will be accessed in code and start the required animation
	- ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/c41aa208-059a-4aac-8f53-f12f784f0729)
	- Give the parameter any name that makes sense for the animation (e.g Axe_Attack_01)
	- Drag the animation clip (.fbx file > mixamo animation [looks like a triangle])from the project window into the animator.
	- ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/0dd5c939-8cb1-4fe2-808b-2560dded5ece)
	- Rename to something that makes more sense
	- ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/497347a6-7fde-4d62-8612-829397094e1b)

### Swapping to animation from walk/idle
 - With the animation added to the animator, right-click the Idle Walk Run blend and choose "Make Transition", connecting the other end to the new animation
 - Click on the line created
 - Make sure 'Has Exit Time' is off as you want the animation to play until complete.
 - Under conditions, add a new condition and select the trigger you created earlier (e.g Axe_Attack_01).
 - Right-click on the new animation and select "Make Transition" again. This time connect it to Idle Walk Run Blend. The arrow will be in the opposite direction to the other. 
 - Make sure on this one to set "Has Exit Time" to true so that the animation ends and returns to the walking animations.
 - For both transitions, expand the settings menu set the following:
	- Interuption Source: Next State
 - ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/611ba769-bd92-48b9-8feb-8900a2fac7d8)
 - ![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/9b04d90b-079f-497f-99cc-6be5f41a469c)

### Ensuring correct rotation
To modify the animation so it more closely sticks to the character avatar, be sure to check all 'Bake into pose' checkboxes in the .fbx file (animation tab) as seen here: 
![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/30959ad2-fea7-4a59-ba0e-055766271794)


### Triggering the animation from code
From here it is as simple as toggling the created trigger to start the animation. An example of this can be seen here where 'Z' on the keyboard is used to start the 'Axe_Attack_01' animation when pressed:

![image](https://github.com/OtagoPolytechnic/RPG-Frontend/assets/90590089/47bf8756-7544-4df4-a6be-c0e0a8301377)
