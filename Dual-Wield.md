## Changing dual wield damage rate:
- Go to _TheForgottenTibiaServer/_ and open _config.lua_ with notepad
- Set the desired percent damage that each weapon must do (100 = 100% = default):
`allowDualWielding = true`  
`dualWieldingDamageRate = 75`

## Changing dual wield attack speed:
- Go to _TheForgottenTibiaServer/src/_ and open _player.h_ with notepad
- Set the desired value (in miliseconds) on function `getAttackSpeed()`:  
`if (isDualWielding()) {`  
`  return 1000;`  
`}`
- Save file and recompile project