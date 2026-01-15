1. [Material](#Material)
2. [Entity](#Entity)

# Material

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

# Entity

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

---

# PlayerResources

Not a real class

Fields

* m_iTotalScore
* m_iMaxHealth
* m_iMaxBuffedHealth
* m_iPlayerClass
* m_bArenaSpectator
* m_iActiveDominations
* m_flNextRespawnTime
* m_iChargeLevel
* m_iDamage
* m_iDamageAssist
* m_iDamageBoss
* m_iHealing
* m_iHealingAssist
* m_iDamageBlocked
* m_iCurrencyCollected
* m_iBonusPoints
* m_iPlayerLevel
* m_iStreaks
* m_iUpgradeRefundCredits
* m_iBuybackCredits
* m_iPartyLeaderRedTeamIndex
* m_iPartyLeaderBlueTeamIndex
* m_iEventTeamStatus
* m_iPlayerClassWhenKilled
* m_iConnectionState
* m_flConnectTime