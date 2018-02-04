You can send me a direct message on Discord (**`Nano#1334`**) for your examples!

---

##### Example 1

```vb
on npc left click:
    send "Citizen leftclicked." to console
    send "Name of that citizen is %npc name of event-citizen%" to console
    send "ID of that citizen is %npc id of event-citizen%." to console
    
on npc right click:
    send "Citizen rightclicked." to console
    send "Name of that citizen is %npc name of event-citizen%." to console
    send "ID of that citizen is %npc id of event-citizen%." to console
    
command sendinfo:
    trigger:
        set {_x} to citizen of target entity
        send "ID %npc id of {_x}%"
        send "Name %npc name of {_x}%"
        send "Skin name %npc skin name of {_x}%"
        send "Vulnerability %npc vulnerability of {_x}%"
        
command createnpc <string>:
    trigger:
        create npc named arg-1 with type player at player's location
    
command destroynpc:
    trigger:
        destroy citizen of target entity
```