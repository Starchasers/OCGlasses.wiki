# Events

![](https://i.imgur.com/8sqtAVG.png)

_Note: as of build 57 the player/blockposition is absolute when absolute rendering is enabled, otherwise it's relative to the glasses terminal/card-host_

## Glasses Events
* `EQUIPED_GLASSES`
* `UNEQUIPED_GLASSES`

`EVENT`, `ID`, `USER`

fires when user puts its glasses on/off

**Note: `PLAYER_LOOKAT`, `PLAYER_EYE_HEIGHT`, `PLAYER_ROTATION` and `PLAYER_FACING` are always 0 if [Geolyzer Upgrade](Glasses#geolyzer) isn't installed**

* `INTERACT_WORLD_RIGHT`
* `INTERACT_WORLD_LEFT`

`EVENT`, `ID`, `USER`, `PLAYER_POSITION_X`, `PLAYER_POSITION_Y`, `PLAYER_POSITION_Z`, `PLAYER_LOOKAT_X`, `PLAYER_LOOKAT_Y`, `PLAYER_LOOKAT_Z`, `PLAYER_EYE_HEIGHT`, `PLAYER_ROTATION`, `PLAYER_PITCH`, `PLAYER_FACING`

fires when user interacts in the world

* `INTERACT_WORLD_BLOCK_RIGHT`
* `INTERACT_WORLD_BLOCK_LEFT`

`EVENT`, `ID`, `USER`, `PLAYER_POSITION_X`, `PLAYER_POSITION_Y`, `PLAYER_POSITION_Z`, `PLAYER_LOOKAT_X`, `PLAYER_LOOKAT_Y`, `PLAYER_LOOKAT_Z`, `PLAYER_EYE_HEIGHT`, `BLOCK_POSITION_X`, `BLOCK_POSITION_Y`, `BLOCK_POSITION_Z`, `BLOCK_SIDE`, `PLAYER_ROTATION`, `PLAYER_PITCH`, `PLAYER_FACING`

fires when user interacts with a block in the world, requires [Geolyzer Upgrade](Glasses#geolyzer)



* `INTERACT_OVERLAY`

`EVENT`, `ID`, `USER`, `X`, `Y`, `BUTTON`, `PLAYER_LOOKAT_X`, `PLAYER_LOOKAT_Y`, `PLAYER_LOOKAT_Z`, `PLAYER_EYE_HEIGHT`, `PLAYER_ROTATION`, `PLAYER_PITCH`, `PLAYER_FACING`

fires when user interacts with overlay


* `GLASSES_SCREEN_SIZE`

`EVENT`, `ID`, `USER`, `WIDTH`, `HEIGHT`, `GUI_SCALE`

fires on screen-size change and on [request](Terminal_Commands#requestresolutioneventsuser).