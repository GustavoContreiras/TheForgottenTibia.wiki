## Adding critical hit to weapon:

- Go to _TheForgottenTibiaServer/data/items/_ and open _items.xml_ with notepad
- Add _critical hit chance_ and _critical hit amount_ to the weapon:

`<item id="7425" article="a" name="taurus mace">`  
`  <attribute key="weight" value="5100" />`  
`  <attribute key="defense" value="18" />`  
`  <attribute key="attack" value="30" />`  
`  <attribute key="weaponType" value="club" />`  
`  <attribute key="slotType" value="two-handed" />`    
`  <attribute key="criticalhitamount" value="100" />`  
`  <attribute key="criticalhitchance" value="25" />`  
`</item>`

- Go to _TheForgottenTibiaServer/data/movements/_ and open _movements.xml_ with notepad
- Make the weapon sync player stats when equipping/deequipping:

`<movevent event="Equip" itemid="7425" slot="hand" function="onEquipItem" /> //taurus mace`  
`<movevent event="DeEquip" itemid="7425" slot="hand" function="onDeEquipItem" /> //taurus mace`