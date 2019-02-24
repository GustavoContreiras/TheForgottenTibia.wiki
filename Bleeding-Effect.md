## Adding bleeding effect to weapon:
- Go to _TheForgottenTibiaServer/data/weapons/_ and open _weapons.xml_ with notepad
- Set the bleeding_effect.lua script to the weapon you want:  
`<melee id="2413" script="bleeding_effect.lua" /> <!-- Broadsword -->`

## Changing bleeding effect damage:
- Go to _TheForgottenTibiaServer/data/weapons/scripts/_ and open _bleeding_effect.lua_ with notepad
- Change _damage formula_

## Changing bleeding effect chance:
- Go to _TheForgottenTibiaServer/data/weapons/scripts/_ and open _bleeding_effect.lua_ with notepad
- To make it easier to make bleeding, increase the '25' value in this line:  
`if math.random(1, 100) <= 25 then`