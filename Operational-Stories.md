# Operational Stories

## Overview

This page outlines the primary use cases for **LAG-Missionplanning**, describing the goals of the system and what requirements it must satisfy.  
The requirements are laid out in different Operational Stories, military equivalents of user stories. The goal is to depict all four of them.
![image](https://github.com/user-attachments/assets/4ad9b03d-c9e1-4d9d-ad2a-059132147367)
* Visualization via [Supreme Commander](https://en.wikipedia.org/wiki/Supreme_Commander_(video_game))
* Base Mission is the elimination of the red airbase by blue
* Stories 02 & 03 add successive complexity onto that
* Story04 is the combination of all three
* AA Refueling not relevant

## Operational Story 01: Base Air2Ground Attack 
![OpStory01](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/assets/OpStory01.gif)

**Description:**  
The Blue Bomer Squad succefully destroys the Red Airbase

**Actors:**  
- Blue Bomber Squad
- Red Airbase

**Preconditions:**  
- All Positions of Red Forces are known to Blue beforehand
- All Blue Forces are fueled, armed and fully functional
- Red Forces defend against Blue Forces
- No unknown events are happening 

**Main Flow:**  
1. Blue starts from Base with Ingress to Area
2. Blue begins Ground Attack
3. Blue Returns to Base

**Alternate Flow:**  
- None  

**Postconditions:**  
- Red Airbase is destroyed
- Atleast one Blue Fighter returns to base area 

---

## OpStory02: Air2Air Patrol  

**Description:**  
Red Airbase is guarded by Red Air2Air Fighters that has to be dealt with by Blue before destroying the Airbase
![image](https://github.com/user-attachments/assets/ace31d60-cd0a-4a99-83ae-7abaa52aa423)

**Actors:**  
- Blue Bomb Squad
- Blue A2A Squad
- Red Airbase
- Red A2A Squad

**Preconditions:**  
- All Positions of Red Forces are known to Blue beforehand
- All Blue Forces are fueled, armed and fully functional
- All Red Forces are fueled, armed and fully functional
- Red Forces defend against Blue Forces
- No unknown events are happening 

**Main Flow:**  
1. Blue A2A Fighters start from Base with Ingress to Area
2. Blue A2A Fighters eliminate Red A2A Fighter and secure Air Superiority
3. Blue Bomb Squat start from Base with Ingress to Area
4. Blue Bomb Squat begins Ground Attack
5. Blue Bomb Squat egress area after Ground Attack
6. Blue A2A Fighers egress area after sweep
7. Blue Forces return to base

**Alternate Flow:**  
- None  

**Postconditions:**  
- Red Airbase is destroyed
- Red A2A Forces are dealt with
- Atleast one Blue Fighter returns to base area 

![OpStory02](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/assets/OpStory02_compressed.gif)
---


## OpStory03: SEAD  

**Description:**  
Red Airbase is guarded by Red SAM Sites with Red Radarstation that provides intel that has to be dealt with by Blue before destroying the Airbase
![image](https://github.com/user-attachments/assets/22b599be-6025-4ff8-bafb-af4ae8b4fe8d)

**Actors:**  
- Blue Bomb Squad
- Blue SEAD Bomber
- Red Airbase
- Red SAM Site
- Red Radarstation

**Preconditions:**  
- All Positions of Red Forces are known to Blue beforehand
- All Blue Forces are fueled, armed and fully functional
- All Red Forces are fueled, armed and fully functional
- Red Forces defend against Blue Forces
- No unknown events are happening 

**Main Flow:**  
1. Blue SEAD Bomber starts from Base with Ingress to Area
2. Blue SEAD Bomber eliminate Red Radarstation and suppressing SAM Sites
3. Blue SEAD Bomber egress area after SEAD Task
4. Blue Bomb Squat start from Base with Ingress to Area
5. Blue Bomb Squat begins Ground Attack
6. Blue Bomb Squat egress area after Ground Attack
7. Blue Forces return to base

**Alternate Flow:**  
- None  

**Postconditions:**  
- Red Airbase is destroyed
- Red SAM Sites are dealt with
- Atleast one Blue Fighter returns to base area 

![OpStory03](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/assets/OpStory03_compressed.gif)

---
 
## OpStory04: Full Mission

**Description:**  
Red Airbase is guarded by Red SAM Sites with Red Radarstation that provides intel **and** Red A2A Fighter that have to be dealt with by Blue before destroying the Airbase


**Actors:**  
- Blue Bomb Squad
- Blue A2A Squad
- Blue SEAD Bomber
- Red Airbase
- Red A2A Squad
- Red SAM Site
- Red Radarstation

**Preconditions:**  
- All Positions of Red Forces are known to Blue beforehand
- All Blue Forces are fueled, armed and fully functional
- All Red Forces are fueled, armed and fully functional
- Red Forces defend against Blue Forces
- No unknown events are happening 

**Main Flow:**  
1. Blue SEAD Bomber starts from Base with Ingress to Area
2. Blue SEAD Bomber eliminate Red Radarstation and suppressing SAM Sites
3. Blue SEAD Bomber egress area after SEAD Task
4. Blue A2A Fighters start from Base with Ingress to Area
5. Blue A2A Fighters eliminate Red A2A Fighter and secure Air Superiority
6. Blue Bomb Squat start from Base with Ingress to Area
7. Blue Bomb Squat begins Ground Attack
8. Blue Bomb Squat egress area after Ground Attack
9. Blue A2A Fighers egress area after sweep
10. Blue Forces return to base

**Alternate Flow:**  
- None  

**Postconditions:**  
- Red Airbase is destroyed
- Red SAM Sites are dealt with
- Red A2A Fighters are dealt with
- Atleast one Blue Fighter returns to base area 

![OpStory04](https://github.com/bakethi/LAG-Missionplanning/blob/9062b4f72e8568d5625ce0fe45f3342e56c97832/assets/OpStory04_compressed.gif)
