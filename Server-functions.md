## vnpcs package need to be Loaded BEFORE your package and imported in your script with
```
local VNPCS = ImportPackage("vnpcs")
```

## Functions

### SetVNPCTargetLocation(npc, x, y, z [, acceptance_radius])
* npc : npc id
* x, y, z : target location
* acceptance_radius (default : 5.0) : The npc will reach his location if he is at acceptance_radius units of his target location
#### Returns true on success, false on error

### SetVNPCFollowVehicle(npc, veh [, acceptance_radius])
* npc : npc id
* veh : target vehicle id
* acceptance_radius (default : 5.0) : The npc will reach his target if he is at acceptance_radius units of his target
#### Returns true on success, false on error

### SetVNPCFollowPlayer(npc, ply [, acceptance_radius])
* npc : npc id
* ply : target player id
* acceptance_radius (default : 5.0) : The npc will reach his target if he is at acceptance_radius units of his target
#### Returns true on success, false on error

### StopVNPC(npc)
* npc : npc id
#### Returns true on success, false on error

### IsVNPCMoving(npc)
* npc : npc id
#### Returns true if he is moving, false if he is not moving or on error

### GetVNPCMoveType(npc)
* npc : npc id
#### Returns the [move type](https://github.com/vugi99/onset-vnpcs/wiki/Move-Types), false if he is not moving or on error

### GetVNPCTargetType(npc)
* npc : npc id
#### Returns the [target type](https://github.com/vugi99/onset-vnpcs/wiki/Target-Types), false if he is not moving or on error

### GetVNPCTarget(npc)
* npc : npc id
#### Returns the target (x, y, z if the target_type is "location" and veh_id or ply_id if the target_type is "vehicle" or "player", false if he is not moving or on error

### IsVNPCRagdoll(npc)
* npc : npc id
#### Returns true if the npc is in ragdoll, false if he is not, nil on error

### SetVNPCRagdoll(npc, enable)
* npc : npc id
* enable : enables ragdoll or not
#### Returns true on success, false on error