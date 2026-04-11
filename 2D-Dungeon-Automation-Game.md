# Dungeon Automation Game
## Team Members

* Jason Brooks
* Alex Burgess
* Tyler Driggs
* Matt Feist
* Preston Ford
* Chris Zaugg

## Pitch
2D top-down, tile-based game in which the player designs a dungeon to defend treasure. Different kinds of heroes will try to reach the end of the dungeon to claim the treasure. The player must place traps and obstacles in strategic positions and manage limited resources to stop waves of the invading heroes.

## Summary of features
- Heroes move in waves and pathfind to the treasure
  - Heroes may dynamically alter their pathfinding in response to placed obstacles
- Different kinds of heroes with different abilities, stats, and behavior
- Data-driven trap system with configurable costs, damage, and effects
- Several different levels with different dungeon layouts
- Simple resource production and spending mechanics

## Team Organization
<img width="651" height="391" alt="OrgChart" src="https://github.com/user-attachments/assets/e024ca01-908a-4631-a1ec-3fc2eed850ed" />

Team Members:

Preston Ford - Project Manager

Chris Zaugg - Chief Architect

Alex Burgess - Art Director

Matt Feist - UI/UX

Jason Brooks - QA/Software Testing

Tyler Driggs - Audio Director

| Roles             | Descriptions                                   |
| :---------------- | :-------------------------------------------- |
| Project Manager |Coordinates efforts between each of the team members|
| Chief Architect    |Determines the layout, design, and interfaces of the system|
| Art Director |Designs and implements the sprites and animations for heros, defenders, and buildings.|
| Quality Assurance |Ensures the the user facing elements work, and that internal systems are free of bugs| 
| Audio Director |Designs and implements the audio, SFX, and music.|
| UI/UX Design |Designs user flow, interfaces, and usability. |
| Developer |Focuses on implementing the internal code of the systems|
 

## Requirements
**Demo 1**

1. Basic level with simple walls
2. A singular enemy that paths from left to right
3. Ability to pick and place a defense onto the level

**Demo 2**

1. Enemies can pathfind dynamically based on placed defenses
2. Traps are placeable and deal damage
3. Enemies can die and gold is gained upon death
4. Defenses cost gold to place.

**Demo 3**

1. Ability to play through multiple waves of enemies
2. Ranged towers can damage enemies from a distance
3. Enemies can destroy targetable defenses
4. Art for all enemies and defenses

**What our Game is will NOT have**
1. Multiple levels, though it is a stretch goal
2. Resource generation outside of defeating enemies for gold
3. Out-of-level upgrades to defenses if there are even upgrades at all
4. Procedurally generated map layouts
5. Placeable units to aid in defense.

## PERT and Gantt Chart
* [Pert.pdf](https://github.com/user-attachments/files/25609742/Pert.pdf)
* [Gantt.pdf](https://github.com/user-attachments/files/25609714/Gantt.pdf)

## Architecture and Design
* [Architecture Document](https://docs.google.com/document/d/1vcZG26yXvEbOYy2ZwlBk7k6Jv6NmNeWebfP2TIB7vcU/edit?usp=sharing)

## Testing
* [Testing plan for 2d dungeon team.pdf](https://github.com/user-attachments/files/26146606/Testing.plan.for.2d.dungeon.team.pdf)


## Status Report
2. [2/2/2026 - 2/7/2026](https://docs.google.com/spreadsheets/d/11DkSG3wh6QL6v8Z7D99gd-gsOn4hFJi927meWsFlPBU/edit?usp=sharing)
3. [2/8/2026 - 2/14/2026](https://docs.google.com/spreadsheets/d/1psoYsl9SiEY97nd1bwYekWWXwJR4cuAq/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
4. [2/15/2026 - 2/21/2026](https://docs.google.com/spreadsheets/d/1GnnA2M-K-2naSNRifI5tomgSYo2VufkC/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
5. [2/22/2026 - 2/28/2026](https://docs.google.com/spreadsheets/d/1TeUfqRtLxptLG5y7wUCdrZecfM-GR57I/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
6. [3/1/2026 - 3/7/2026](https://docs.google.com/spreadsheets/d/1Zb0eu6Sp8Rc1mPQxRVJN-Jo7xSMmkhp_/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
7. [3/8/2026 - 3/14/2026](https://docs.google.com/spreadsheets/d/1Hp5lg5-zRlK4bWNN8rHzMHqqQhDlQxzS/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
8. [3/15/2026 - 3/21/2026](https://docs.google.com/spreadsheets/d/137FvQ_MRfQiPEAncg1F7w83jktmtVa0u/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
9. [3/22/2026 - 3/28/2026](https://docs.google.com/spreadsheets/d/1W2ow9UBPDqDi9poisEmPGuoKcid1vMB7/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)
10. [3/29/2026 - 4/14/2026](https://docs.google.com/spreadsheets/d/1q-xOiCW3zcY7cD6ViVyS2SEvmA3cTA5_/edit?usp=sharing&ouid=105395597877969598463&rtpof=true&sd=true)