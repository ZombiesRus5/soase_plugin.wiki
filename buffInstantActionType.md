[[buffInstantActionType|buffInstantActionType]]: [[Condition]]
   * AddPopulationToPlanet
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|populationAdded]]: [[GenericLevel]]
   * ApplyArbitraryTargettedBuffToSelf
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToFirstSpawnerNoFilterNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
   * ApplyBuffToIncomingHyperspacers
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToLastSpawnerNoFilterNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
   * ApplyBuffToLastSpawnerWithTravelNoFilterNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * travelSpeed: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToLocalOrbitBody
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToLocalOrbitBodyWithTravel
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * travelSpeed: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToSelf
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToSelfWithFilter
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
   * ApplyBuffToTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetNoFilterNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
   * ApplyBuffToTargetNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetOnWeaponFired
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
   * ApplyBuffToTargetWithEntryVehicles
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * entryVehicleType: [[Entity]]
     * [[GenericLevel|numEntryVehicles]]: [[GenericLevel]]
     * travelTime: [[Decimal]]
     * [[effectInfo|entryVehicleLaunchInfo]]: [[effectInfo]]
   * ApplyBuffToTargetWithTravel
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * travelSpeed: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetWithTravelNoFilterNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * travelSpeed: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsAtAdjacentOrbitBodies
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetsAtOrbitBody
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetsInColumn
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|columnRadius]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetsInDirectionalCone
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[weaponBank|weaponBank]]: [[Enumeration]]
       * FRONT
       * BACK
       * LEFT
       * RIGHT
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|coneAngle]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetsInRadius
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyBuffToTargetsInRadiusOfTargetWithTravel
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * travelSpeed: [[Decimal]]
     * effectStaggerDelay: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsInRadiusWithChainTravel
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * chainDelay: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsInRadiusWithTravel
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
     * travelSpeed: [[Decimal]]
     * effectStaggerDelay: [[Decimal]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * ApplyBuffToTargetsLinked
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[effectInfo| effectInfo]]
   * ApplyForceFromSpawner
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * force: [[Decimal]]
   * ApplyImpulseFromSpawner
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * impulse: [[Decimal]]
   * ApplyImpulseInSpawnerDirection
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * impulse: [[Decimal]]
   * ApplyOrRemoveBuffToSelf
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[effectInfo| effectInfo]]
   * ApplyRelationshipModifierToOwnerOfPlanetInCurrentGravityWell
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|relationshipIncrease]]: [[GenericLevel]]
   * ApplyTargettedBuffToSelf
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * ApplyTargettedBuffToSelfNoFilterNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[effectInfo| effectInfo]]
   * ApplyTargettedBuffToSelfNoRange
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffType: [[Entity]]
     * [[targetFilter| targetFilter]]
     * [[effectInfo| effectInfo]]
   * AttractDebris
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * travelSpeed: [[Decimal]]
   * ChangePlayerIndexToFirstSpawner
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * isPermanent: [[Boolean]]
     * failIfNotEnoughShipSlots: [[Boolean]]
     * experiencePercentageToAward: [[Decimal]]
   * ChangePlayerIndexToNeutral
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * ClearRecordedDamage
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * ColonizePlanet
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * delayUntilColonization: [[Decimal]]
     * entryVehicleType: [[Entity]]
     * [[GenericLevel|numEntryVehicles]]: [[GenericLevel]]
     * travelTime: [[Decimal]]
     * [[effectInfo|entryVehicleLaunchInfo]]: [[effectInfo]]
     * afterColonizeBuffType: [[Entity]]
   * ConvertDamageToAntiMatter
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|antiMatterFromDamagePerc]]: [[GenericLevel]]
   * ConvertFrigateToResources
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|percentageOfCost]]: [[GenericLevel]]
   * ConvertNearbyDebrisToHull
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|hullPerDebris]]: [[GenericLevel]]
     * [[debrisCleanupSounds| debrisCleanupSounds]]
       * soundCount: [[Iteration]]
         * sound: [[Sound]]
   * ConvertSquadMembersToMines
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * spaceMineType: [[Entity]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
   * CreateCannonShell
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * cannonShellType: [[Entity]]
     * [[effectInfo| effectInfo]]
   * CreateClonedFrigate
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|numFrigates]]: [[GenericLevel]]
     * impulse: [[Decimal]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
   * CreateFrigate
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * frigateType: [[Entity]]
     * [[GenericLevel|numFrigates]]: [[GenericLevel]]
     * matchOwnerDamageState: [[Boolean]]
     * impulse: [[Decimal]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
     * postSpawnBuff: [[Entity]]
   * CreateFrigateAtArbitraryTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * frigateType: [[Entity]]
     * [[GenericLevel|numFrigates]]: [[GenericLevel]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
     * [[GenericLevel|range]]: [[GenericLevel]]
   * CreateFrigateAtTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * frigateType: [[Entity]]
     * [[GenericLevel|numFrigates]]: [[GenericLevel]]
     * impulse: [[Decimal]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnFrigateSoundID: [[Sound]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
   * CreateIllusionFighters
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|numFighters]]: [[GenericLevel]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * CreatePlanetModule
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * planetModuleType: [[Entity]]
     * spawnPlanetModuleSoundID: [[Sound]]
   * CreateSpaceMine
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * spaceMineType: [[Entity]]
     * [[GenericLevel|numMines]]: [[GenericLevel]]
     * impulse: [[Decimal]]
     * angleVariance: [[Decimal]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnMineSoundID: [[Sound]]
   * CreateSquad
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * squadType: [[Entity]]
     * [[GenericLevel|numSquads]]: [[GenericLevel]]
     * [[GenericLevel|expiryTime]]: [[GenericLevel]]
     * spawnSquadSoundID: [[Sound]]
   * CreateStarBase
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * starBaseType: [[Entity]]
     * [[GenericLevel|placementRadius]]: [[GenericLevel]]
   * DoAllegianceChangeToPlanet
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|allegianceChange]]: [[GenericLevel]]
   * DoDamage
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|damage]]: [[GenericLevel]]
     * [[damageAffectType|damageAffectType]]: [[Enumeration]]
     * [[damageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamagePerEntityInRadius
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|damagePerEntity]]: [[GenericLevel]]
     * [[damageAffectType|damageAffectType]]: [[Enumeration]]
     * [[damageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
   * DoDamagePerLastSpawnerPopulation
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|damagePerPopulationPoint]]: [[GenericLevel]]
     * [[damageAffectType|damageAffectType]]: [[Enumeration]]
     * [[damageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamagePercOfCurrentHull
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|hullDamagePerc]]: [[GenericLevel]]
     * [[damageAffectType|damageAffectType]]: [[Enumeration]]
     * [[damageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamageToPlanet
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|damage]]: [[GenericLevel]]
     * [[GenericLevel|populationKilled]]: [[GenericLevel]]
   * DoInterrupt
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * DoInterruptUltimate
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * Explore
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * ForceAttackersToRepickAttackTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GainAntimatterEqualToTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GainHullEqualToTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GainShieldEqualToTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * GiveCreditsToPlayer
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|credits]]: [[GenericLevel]]
     * [[effectInfo| effectInfo]]
   * GiveExperience
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * experienceToGive: [[Decimal]]
   * IncreaseOwnerAbilityLevel
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * abilityIndex: [[Decimal]]
     * [[GenericLevel|abilityLevel]]: [[GenericLevel]]
   * InitializeMovementTowardLastSpawner
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * minLinearSpeed: [[Decimal]]
     * maxLinearSpeed: [[Decimal]]
   * InitializeRandomMotion
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * minRandomAngularSpeed: [[Decimal]]
     * maxRandomAngularSpeed: [[Decimal]]
     * minRandomLinearSpeed: [[Decimal]]
     * maxRandomLinearSpeed: [[Decimal]]
   * MakeDead
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * MatchTargetVelocity
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * PlayAttachedEffect
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[effectInfo| effectInfo]]
   * PlayDetachedEffectsInRadius
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[effectInfo| effectInfo]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * numEffects: [[Integer]]
     * delayBetweenEffects: [[Decimal]]
   * PlayPersistantAttachedEffect
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[effectInfo| effectInfo]]
   * PlayPersistantBeamEffect
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[hasWeaponEffects|hasWeaponEffects]]: [[Condition]]
   * PropagateWeaponDamageReceivedToTargetsInRadius
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxTargetCount]]: [[GenericLevel]]
   * RecordDamage
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * RemoveAntiMatter
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|antiMatter]]: [[GenericLevel]]
   * RemoveAntiMatterPerc
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|antiMatterPerc]]: [[GenericLevel]]
   * RemoveBuffOfType
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * buffTypeToRemove: [[Entity]]
   * ResetPhysicsState
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * RestoreAntiMatter
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|antiMatter]]: [[GenericLevel]]
   * RestoreHullPoints
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|hull]]: [[GenericLevel]]
   * RestoreHullPointsPerc
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|hullPerc]]: [[GenericLevel]]
   * RestoreShieldPoints
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|shields]]: [[GenericLevel]]
   * RestoreShieldPointsPerc
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|shieldPerc]]: [[GenericLevel]]
   * ResurrectCapitalShip
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * RetaliateBounty
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|bountyAmount]]: [[GenericLevel]]
   * RetaliateDamage
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|damageRetaliationPerc]]: [[GenericLevel]]
   * RuinPlanet
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * afterRuinBuffType: [[Entity]]
   * SetTauntTargetToLastSpawner
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * SpawnResourceExtractors
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|numExtractors]]: [[GenericLevel]]
   * SpawnShipsAtPlanet
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * spawnShipsLevelCount: [[Iteration]]
       * [[spawnShips| spawnShips]]
     * spawnShipsArrivalDelayTime: [[Decimal]]
     * [[spawnShipsHyperspaceSpawnType|spawnShipsHyperspaceSpawnType]]: [[Enumeration]]
   * StealAntiMatterForFirstSpawner
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[GenericLevel|antiMatter]]: [[GenericLevel]]
   * StealResources
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * [[resourceToSteal|resourceToSteal]]: [[Enumeration]]
     * [[GenericLevel|resourceAmount]]: [[GenericLevel]]
   * TeleportTowardsArbitraryTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
   * TeleportTowardsMoveTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * teleportDistance: [[Decimal]]
   * TeleportTowardsTarget
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * teleportStopOffset: [[Decimal]]
   * TiltUpVectorInTargetDirection
     * [[instantActionTriggerType|instantActionTriggerType]]: [[Condition]]
     * angleOffset: [[Decimal]]
