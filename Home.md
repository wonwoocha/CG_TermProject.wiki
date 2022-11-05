Welcome to the ComputerGraphics_TermProject wiki!
### [Title]
Wake Up!
### [Team Members Information]
(이메일 작성)
* 김부경 //
* 김원종 //
* 이종은 //
* 차원우 //

### [Brief Description]
- Third person perspective **'Treasure Hunt Game'**
- **Story:** There is a dreaming girl who wants to wake up from her dream.             
         If she collect all 5 treasures, she might came out into reality.

### [Key Features]
- **3rd Person manipulation(1):** Character and Camera move at the same time (Camera follows character's movement)
- **3rd Person manipulation(2):** Character animation effect (GLTF animation)
- **3rd Person manipulation(3):** Can control keyboard values simultaneously -> Smooth character movement                   
                              (ex. 'w','a' key entered at the same time -> (left turn + move ahead))
- **Interaction 1(found treasure):** Change camera position, treasure location, light location/intensity, and background color
- **Collision detection 1(confront enemy):** Back to the start position
- **Collision detection 2:** Block character not to escape from the map
- **Shadow effect:** 'shadowMap' effect which make object shadow more smoother

### [Implementation Details]
- Implementation Video               
https://user-images.githubusercontent.com/105867034/200125085-42fada8c-b5bf-4e08-85cd-36597bc9d661.mp4

#### (Game Object Overall Structure)
![image](https://user-images.githubusercontent.com/105867034/200125267-bd6c5934-46b5-4993-a600-a62ba9fe43ab.png)
- Player Control        
`control(Clock, camera, controls, keys)`
`const axis = new THREE.Vector3(0,0,1);
		const speed = 0.4;
		const rotSpeed = 0.05;
		var Obj3d =  this.objectArray[0];

		// Update camera target & position
		controls.target = Obj3d.position;
		camera.position.x = Obj3d.position.x - PLAYER_INIT_X + CAMERA_INIT_X;
		camera.position.y = Obj3d.position.y - PLAYER_INIT_Y + CAMERA_INIT_Y;
		camera.position.z = Obj3d.position.z - PLAYER_INIT_Z + CAMERA_INIT_Z;

		// Animation
		if(keys.size != 0)
			this.mixerArray[0].update(Clock.getDelta());
	
		var key = null;
		for(key of keys){
			// Forward
			if(key == 'w'){
				Obj3d.translateY(-speed);
			}
			// Back
			if(key == 's'){
				Obj3d.translateY(speed);
			}
			// Left Rotation
			if(key == 'a'){
				Obj3d.rotateOnAxis(axis,rotSpeed);
			}
			// Right Rotation
			if(key =='d'){
				Obj3d.rotateOnAxis(axis,-rotSpeed);
			}
		}`
 
#### (Interaction when Finding Treasure)
![image](https://user-images.githubusercontent.com/105867034/200125401-608cd673-6902-49f9-9b02-449bb8c1e6e4.png)
`// Collision detection
			PlayerObj.checkCollision(TreasureObj, 15, (object, objectNum)=>{	
				
				//object animation
				if(object.position.y < 20){
					TreasureObj.changeColor(0, [1, 1, 0]);
					object.position.y += 0.1;
					camera.position.x = object.position.x + 30;
					camera.position.z = object.position.z + 30;
					camera.position.y = 70;
				}
				else if(object.position.y == 20 || object.position.y > 20){
					found += 1;

					camera.position.x = object.position.x + 30;
					camera.position.z = object.position.z + 30;
					camera.position.y = 70;
					TreasureObj.changePosition(objectNum, [500,0,500]);
					
					dirLight.position.set(120, positionArray[found], 120);
					dirLight.intensity = intensityArray[found];
					scene.background = new THREE.Color(bgColorArray[found]);
				}
			});`

#### (Collision detection)
- Go to start location when player meets enemy                   
![image](https://user-images.githubusercontent.com/105867034/200125528-4820e2bc-9e93-4b98-a29b-8b052c60e155.png)
- Block player not to get out of the map                   
![image](https://user-images.githubusercontent.com/105867034/200125573-de82a667-45a2-458d-89a7-4e59da92bb42.png)

#### (Shadow Effect)
- Smooth shadow setting => 'shadowMap'                  
![image](https://user-images.githubusercontent.com/105867034/200125816-4f6c3b58-6f96-48b8-87ae-9e71595db93b.png)
- Light source and shadow setting                    
![image](https://user-images.githubusercontent.com/105867034/200125838-f1c5889f-c667-4e18-b5df-7b8eda93de03.png)
 







