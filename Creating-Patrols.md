# Creating Patrols
AI system uses basic node patrol system. <br/>
"_You say them where to go and they go_"
## Creating
![Cover](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/blob/master/PatolSystemCover.png)

To create patrol system you will need:
1.  Place BPAN_PatrolNode based actor - Location of the actor matters because it's the point where character will go
2.  Place BPAN_Patrol - Location doesn't matter
3.  Add all nodes that will be used to the array
Done!
### Also
It doesn't matter what patrol node is supposed to do as long as it's child of the BPAN_PatrolNode class<br/>
For example:
* Seacrh nodes. Nodes that can be seen by character if he/she is searshing(_see [AI Condition](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/wiki/Enums#ai-condition)_)
## Making character use patrol system
**_Warning. By character i mean  BPAN_Solder and every one based on this class_** <br/>
Set _PatrolNode_ variable to the patrol system that you need.If every thing is ok(_nav mesh is here, nothing blocks the path etc._) charater will start patrolling
![bots](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/blob/master/aibotspatrol.png)

