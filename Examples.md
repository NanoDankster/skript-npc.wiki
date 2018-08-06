You can send me a direct message on Discord (**`NanoDankster#2721`**) for your examples!

---

##### Example 1

```vb
on rightclick with stick:
    if target entity is a citizen:
        send "%name of citizen of target entity%"

command sendinfo:
    trigger:
        set {_x} to citizen of target entity
        send "ID: %id of {_x}%"
        send "Name: %name of {_x}%"
        send "Skin name: %skin name of {_x}%"
        send "Vulnerability: %vulnerability of {_x}%"
        
command createnpc <string>:
    trigger:
        create npc named arg-1 with type player at player's location
    
command destroynpc:
    trigger:
        destroy citizen of target entity
```