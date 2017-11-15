 * [[RebellionBuff| Buff]]
   * [[RebelliononReapplyDuplicateType|onReapplyDuplicateType]]: [[Enumeration]]
   * [[RebellionbuffStackingLimitType|buffStackingLimitType]]: [[Enumeration]]
   * stackingLimit: [[Integer]]
   * allowFirstSpawnerToStack: [[Boolean]]
   * [[RebellionbuffExclusivityForAIType|buffExclusivityForAIType]]: [[Enumeration]]
   * isInterruptable: [[Boolean]]
   * isChannelling: [[Boolean]]
   * numInstantActions: [Iteration]
     * [[RebellioninstantAction| instantAction]]
       * [[RebellionbuffInstantActionType|buffInstantActionType]]: [[Condition]]
   * numPeriodicActions: [Iteration]
     * [[RebellionperiodicAction| periodicAction]]
       * [[RebellionactionCountType|actionCountType]]: [[Condition]]
       * [[RebellionGenericLevel|actionIntervalTime]]: [[GenericLevel]]
       * [[RebellionbuffInstantActionType|buffInstantActionType]]: [[Condition]]
   * numOverTimeActions: [Iteration]
     * [[RebellionoverTimeAction| overTimeAction]]
       * [[RebellionbuffOverTimeActionType|buffOverTimeActionType]]: [[Condition]]
   * numEntityModifiers: [Iteration]
     * [[RebellionentityModifier| entityModifier]]
       * [[RebellionbuffEntityModifierType|buffEntityModifierType]]: [[Enumeration]]
       * [[RebellionGenericLevel|value]]: [[GenericLevel]]
   * numEntityBoolModifiers: [Iteration]
     * [[RebellionentityBoolModifier|entityBoolModifier]]: [[Enumeration]]
       * ActivelyBeingConstructed
       * Boarded
       * CanBeCaptured
       * CancelCannotBeDamaged
       * CancelPhaseOut
       * CannotBeColonized
       * CannotBeDamaged
       * CannotBeScuttled
       * DetectIncomingHyperspacingEntities
       * DisableAbilities
       * DisableAbilitiesUltimate
       * DisableAngularEngines
       * DisableConstruction
       * DisableFighterLaunch
       * DisableLinearEngines
       * DisableModuleFunctionality
       * DisablePhaseJump
       * DisableRegeneration
       * DisableWeapons
       * DisableWeaponsUltimate
       * ForceIsDamagedOverlayInHyperspace
       * HasDestabilizedHyperspaceEffect
       * HasShieldMeshEffect
       * HasTauntTarget
       * ImmuneToNonUltimateDisable
       * InstantBuildFighters
       * IsFlagship
       * IsIllusionShip
       * IsInNonFriendlyGravityWell
       * IsInvisible
       * IsPhaseGateEndPoint
       * IsResourceFocusActive
       * JumpBlockerImmune
       * NextAbilityAmplified
       * PhaseDodge
       * PhaseOut
       * ProxySensor
       * WeaponsDealNoDamage
   * numFinishConditions: [Iteration]
     * [[RebellionfinishCondition| finishCondition]]
       * [[RebellionfinishConditionType|finishConditionType]]: [[Condition]]

