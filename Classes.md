1. [Material](#Material)
2. [Entity](#Entity)

## Material

Methods

* SetColorModulation ( r: **number**, g: **number**, b: **number** )

* GetColorModulation ( )
  * returns `number r, number g, number b`
  * example: `local r, g, b = mat:GetColorModulation()`

* SetMaterialVarFlag ( flag: **integer**, active: **bool** )

* GetMaterialVarFlag ( flag: **integer** )
  * returns `bool`

* GetTextureGroupName ( )
  * returns `string`

* GetName ( )
  * returns `string`

---

## Entity

Methods

All methods return `nil` if the entity is invalid

* IsValid ( )
  * returns `bool`

* GetName
  * returns `string`

* GetClassName
  * returns `string`

* GetAbsOrigin
  * returns `Vector3`

* GetAbsAngles
  * returns `Vector3`

* GetNetvarInt
  * returns `integer`

* GetNetvarFloat
  * returns `float`

* GetNetvarVector
  * returns `Vector3`

* GetNetvarEntity
  * returns `Entity`

* SetNetvarInt ( netvar: string, value: integer )

* SetNetvarFloat ( netvar: string, value: number )

* SetNetvarVector ( netvar: string, value: Vector3 )

* SetNetvarEntity ( netvar: string, value: Entity )

* GetHealth
  * return `integer` (Returns -1 if entity doesn't have health)

* GetMaxHealth
  * return `integer` (Returns -1 if entity doesn't have max health)

* GetMins
  * return `Vector3`

* GetMaxs
  * return `Vector3`

* GetTeamNumber
  * return `integer`

* IsWeapon
  * return `bool`

* IsDormant
  * return `bool`

* IsAlive
  * return `bool`

* IsPlayer
  * return `bool`

* GetPlayerResources
  * return `PlayerResources`