Welcome to the ComputerGraphics_TermProject wiki!
### [Title]
Wake Up!
### [Team Members Information]

* 김부경 // kbg010705@naver.com
* 김원종 // kwjyyo@hanmail.net
* 이종은 // jjoki1258@naver.com
* 차원우 // wonwooch4@gmail.com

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
![image](https://user-images.githubusercontent.com/105867034/200127041-55357a33-c58d-4d88-b2fe-2c9bdd4d918f.png)

#### (Interaction when Finding Treasure)
![image](https://user-images.githubusercontent.com/105867034/200127077-0d9d3808-dc82-41d2-b763-ac032bd85d36.png)

#### (Collision detection)
- Go to start location when player meets enemy                   
![image](https://user-images.githubusercontent.com/105867034/200125528-4820e2bc-9e93-4b98-a29b-8b052c60e155.png)
- Block player not to get out of the map                   
![image](https://user-images.githubusercontent.com/105867034/200127144-06dafcac-8317-4bee-ab69-7b9c2f428822.png)

#### (Shadow Effect)
- Smooth shadow setting => 'shadowMap'                  
![image](https://user-images.githubusercontent.com/105867034/200127182-f65c83b3-09ef-4f7e-8a0e-518adf728990.png)
- Light source and shadow setting                    
![image](https://user-images.githubusercontent.com/105867034/200125838-f1c5889f-c667-4e18-b5df-7b8eda93de03.png)
 







