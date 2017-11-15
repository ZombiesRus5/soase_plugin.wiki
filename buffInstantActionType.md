[[RebellionbuffInstantActionType|buffInstantActionType]]: [[Condition]]
   * AddPopulationToPlanet
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|populationAdded]]: [[GenericLevel]]
   * ApplyArbitraryTargettedBuffToSelf
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToFirstSpawnerNoFilterNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
   * ApplyBuffToIncomingHyperspacers
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToLastSpawnerNoFilterNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
   * ApplyBuffToLastSpawnerWithTravelNoFilterNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * travelSpeed: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToLocalOrbitBody
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToLocalOrbitBodyWithTravel
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * travelSpeed: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToSelf
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToSelfWithFilter
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
   * ApplyBuffToTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetNoFilterNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
   * ApplyBuffToTargetNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetOnWeaponFired
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
   * ApplyBuffToTargetWithEntryVehicles
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * entryVehicleType: [[Entity]]
     * [[RebellionGenericLevel|numEntryVehicles]]: [[GenericLevel]]
     * travelTime: [[Decimal]]
     * [[RebellioneffectInfo|entryVehicleLaunchInfo]]: [[effectInfo]]
   * ApplyBuffToTargetWithTravel
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * travelSpeed: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetWithTravelNoFilterNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * travelSpeed: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsAtAdjacentOrbitBodies
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetsAtOrbitBody
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetsInColumn
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|columnRadius]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetsInDirectionalCone
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionweaponBank|weaponBank]]: [[Enumeration]]
       * FRONT
       * BACK
       * LEFT
       * RIGHT
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|coneAngle]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetsInRadius
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyBuffToTargetsInRadiusOfTargetWithTravel
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * travelSpeed: [[Decimal]]
     * effectStaggerDelay: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsInRadiusWithChainTravel
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * chainDelay: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsInRadiusWithTravel
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
     * travelSpeed: [[Decimal]]
     * effectStaggerDelay: [[Decimal]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsLinked
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyForceFromSpawner
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * force: [[Decimal]]
   * ApplyImpulseFromSpawner
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * impulse: [[Decimal]]
   * ApplyImpulseInSpawnerDirection
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * impulse: [[Decimal]]
   * ApplyOrRemoveBuffToSelf
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyRelationshipModifierToOwnerOfPlanetInCurrentGravityWell
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|relationshipIncrease]]: [[GenericLevel]]
   * ApplyTargettedBuffToSelf
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyTargettedBuffToSelfNoFilterNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebellioneffectInfo| effectInfo]]
   * ApplyTargettedBuffToSelfNoRange
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellioneffectInfo| effectInfo]]
   * AttractDebris
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * travelSpeed: [[Decimal]]
   * ChangePlayerIndexToFirstSpawner
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * isPermanent: [[Boolean]]
     * failIfNotEnoughShipSlots: [[Boolean]]
     * experiencePercentageToAward: [[Decimal]]
   * ChangePlayerIndexToNeutral
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * ClearRecordedDamage
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * ColonizePlanet
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * delayUntilColonization: [[Decimal]]
     * entryVehicleType: [[Entity]]
     * [[RebellionGenericLevel|numEntryVehicles]]: [[GenericLevel]]
     * travelTime: [[Decimal]]
     * [[RebellioneffectInfo|entryVehicleLaunchInfo]]: [[effectInfo]]
     * afterColonizeBuffType: [[Entity]]
   * ConvertDamageToAntiMatter
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|antiMatterFromDamagePerc]]: [[GenericLevel]]
   * ConvertFrigateToResources
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|percentageOfCost]]: [[GenericLevel]]
   * ConvertNearbyDebrisToHull
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|hullPerDebris]]: [[GenericLevel]]
     * [[RebelliondebrisCleanupSounds| debrisCleanupSounds]]
       * soundCount: [Iteration]
         * sound: [[Sound]]
   * ConvertSquadMembersToMines
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * spaceMineType: [[Entity]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
   * CreateCannonShell
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * cannonShellType: [[Entity]]
     * [[RebellioneffectInfo| effectInfo]]
   * CreateClonedFrigate
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|numFrigates]]: [[GenericLevel]]
     * impulse: [[Decimal]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
   * CreateFrigate
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * frigateType: [[Entity]]
     * [[RebellionGenericLevel|numFrigates]]: [[GenericLevel]]
     * matchOwnerDamageState: [[Boolean]]
     * impulse: [[Decimal]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
     * postSpawnBuff: [[Entity]]
   * CreateFrigateAtArbitraryTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * frigateType: [[Entity]]
     * [[RebellionGenericLevel|numFrigates]]: [[GenericLevel]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
   * CreateFrigateAtTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * frigateType: [[Entity]]
     * [[RebellionGenericLevel|numFrigates]]: [[GenericLevel]]
     * impulse: [[Decimal]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
   * CreateIllusionFighters
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|numFighters]]: [[GenericLevel]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * CreatePlanetModule
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * planetModuleType: [[Entity]]
     * spawnPlanetModuleSoundID: [[Sound]]
   * CreateSpaceMine
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * spaceMineType: [[Entity]]
     * [[RebellionGenericLevel|numMines]]: [[GenericLevel]]
     * impulse: [[Decimal]]
     * angleVariance: [[Decimal]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnMineSoundID: [[Sound]]
   * CreateSquad
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * squadType: [[Entity]]
     * [[RebellionGenericLevel|numSquads]]: [[GenericLevel]]
     * [[RebellionGenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnSquadSoundID: [[Sound]]
   * CreateStarBase
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * starBaseType: [[Entity]]
     * [[RebellionGenericLevel|placementRadius]]: [[GenericLevel]]
   * DoAllegianceChangeToPlanet
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|allegianceChange]]: [[GenericLevel]]
   * DoDamage
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|damage]]: [[GenericLevel]]
     * [[RebelliondamageAffectType|damageAffectType]]: [[Enumeration]]
     * [[RebelliondamageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamagePerEntityInRadius
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|damagePerEntity]]: [[GenericLevel]]
     * [[RebelliondamageAffectType|damageAffectType]]: [[Enumeration]]
     * [[RebelliondamageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
   * DoDamagePerLastSpawnerPopulation
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|damagePerPopulationPoint]]: [[GenericLevel]]
     * [[RebelliondamageAffectType|damageAffectType]]: [[Enumeration]]
     * [[RebelliondamageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamagePercOfCurrentHull
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|hullDamagePerc]]: [[GenericLevel]]
     * [[RebelliondamageAffectType|damageAffectType]]: [[Enumeration]]
     * [[RebelliondamageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamageToPlanet
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|damage]]: [[GenericLevel]]
     * [[RebellionGenericLevel|populationKilled]]: [[GenericLevel]]
   * DoInterrupt
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * DoInterruptUltimate
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * Explore
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * ForceAttackersToRepickAttackTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GainAntimatterEqualToTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GainHullEqualToTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GainShieldEqualToTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GiveCreditsToPlayer
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|credits]]: [[GenericLevel]]
     * [[RebellioneffectInfo| effectInfo]]
   * GiveExperience
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * experienceToGive: [[Decimal]]
   * IncreaseOwnerAbilityLevel
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * abilityIndex: [[Decimal]]
     * [[RebellionGenericLevel|abilityLevel]]: [[GenericLevel]]
   * InitializeMovementTowardLastSpawner
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * minLinearSpeed: [[Decimal]]
     * maxLinearSpeed: [[Decimal]]
   * InitializeRandomMotion
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * minRandomAngularSpeed: [[Decimal]]
     * maxRandomAngularSpeed: [[Decimal]]
     * minRandomLinearSpeed: [[Decimal]]
     * maxRandomLinearSpeed: [[Decimal]]
   * MakeDead
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * MatchTargetVelocity
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * PlayAttachedEffect
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellioneffectInfo| effectInfo]]
   * PlayDetachedEffectsInRadius
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellioneffectInfo| effectInfo]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * numEffects: [[Integer]]
     * delayBetweenEffects: [[Decimal]]
   * PlayPersistantAttachedEffect
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellioneffectInfo| effectInfo]]
   * PlayPersistantBeamEffect
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionhasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * PropagateWeaponDamageReceivedToTargetsInRadius
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * [[RebellionGenericLevel|maxTargetCount]]: [[GenericLevel]]
   * RecordDamage
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * RemoveAntiMatter
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|antiMatter]]: [[GenericLevel]]
   * RemoveAntiMatterPerc
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|antiMatterPerc]]: [[GenericLevel]]
   * RemoveBuffOfType
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffTypeToRemove: [[Entity]]
   * ResetPhysicsState
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * RestoreAntiMatter
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|antiMatter]]: [[GenericLevel]]
   * RestoreHullPoints
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|hull]]: [[GenericLevel]]
   * RestoreHullPointsPerc
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|hullPerc]]: [[GenericLevel]]
   * RestoreShieldPoints
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|shields]]: [[GenericLevel]]
   * RestoreShieldPointsPerc
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|shieldPerc]]: [[GenericLevel]]
   * ResurrectCapitalShip
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * RetaliateBounty
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|bountyAmount]]: [[GenericLevel]]
   * RetaliateDamage
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|damageRetaliationPerc]]: [[GenericLevel]]
   * RuinPlanet
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebelliontargetFilter| targetFilter]]
     * [[RebellionGenericLevel|range]]: [[GenericLevel]]
     * afterRuinBuffType: [[Entity]]
   * SetTauntTargetToLastSpawner
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * SpawnResourceExtractors
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|numExtractors]]: [[GenericLevel]]
   * SpawnShipsAtPlanet
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * spawnShipsLevelCount: [Iteration]
       * [[RebellionspawnShips| spawnShips]]
     * spawnShipsArrivalDelayTime: [[Decimal]]
     * [[RebellionspawnShipsHyperspaceSpawnType|spawnShipsHyperspaceSpawnType]]: [[Enumeration]]
   * StealAntiMatterForFirstSpawner
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionGenericLevel|antiMatter]]: [[GenericLevel]]
   * StealResources
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[RebellionresourceToSteal|resourceToSteal]]: [[Enumeration]]
     * [[RebellionGenericLevel|resourceAmount]]: [[GenericLevel]]
   * TeleportTowardsArbitraryTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * TeleportTowardsMoveTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * teleportDistance: [[Decimal]]
   * TeleportTowardsTarget
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * teleportStopOffset: [[Decimal]]
   * TiltUpVectorInTargetDirection
     * [[RebellioninstantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * angleOffset: [[Decimal]]
