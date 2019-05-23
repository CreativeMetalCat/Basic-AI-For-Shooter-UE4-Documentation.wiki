# When do they hide by default? 
If bot's _[Stress Reaction](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/wiki/Enums#stress-reaction)_ is set to panic and their health drops below 20 they will try to hide
## Who they will try to hide from
Pawn use realtionship map (_class_ --  _[Realtionship Enum](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/wiki/Enums#realationship)_)<br/>
If **_character class_** is marked as enemy **_class_** bot will try to hide from hide from it behind the _object_ or run to the safe location if it has one<br/>![aisafelocationinmapeditor](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/blob/master/wiki9.png)<br/>
![Realtionship map](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/blob/master/wiki7.png)
![realationshipmapinmapeditor](https://github.com/CreativeMetalCat/Basic-AI-For-Shooter-UE4-Documentation/blob/master/wiki8.png)<br/>