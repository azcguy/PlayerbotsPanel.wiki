Addon callbacks

All callbacks have these arguments ( `bot` , [arg1] , [arg2] , [arg3] , [arg4] )

Only optional arguments are shown below

***

`CALLBACK_TYPE.STATUS_CHANGED` ( `status` )

```lua 
status {
   status.lastMessageTime = 0.0
   status.lastPing = 0.0
   status.online = false 
   status.party = false
}
```

***

`CALLBACK_TYPE.LEVEL_CHANGED`

***

`CALLBACK_TYPE.EXPERIENCE_CHANGED `

***

`CALLBACK_TYPE.SPEC_DATA_CHANGED`

***

`CALLBACK_TYPE.ZONE_CHANGED`

***

`CALLBACK_TYPE.EQUIP_SLOT_CHANGED ` ( `slotNum` )

***

`CALLBACK_TYPE.EQUIPMENT_CHANGED` 