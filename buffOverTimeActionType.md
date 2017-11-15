[[buffOverTimeActionType|buffOverTimeActionType]]: [[Condition]]
   * DoDamage
     * [[GenericLevel|damageRate]]: [[GenericLevel]]
     * [[damageAffectType|damageAffectType]]: [[Enumeration]]
     * [[damageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoDamageAndGiveResourceCostPerc
     * [[GenericLevel|resourceGainPerc]]: [[GenericLevel]]
     * [[GenericLevel|damageRate]]: [[GenericLevel]]
   * DoDamageToPlanet
     * [[GenericLevel|damageRate]]: [[GenericLevel]]
     * [[GenericLevel|populationKillRate]]: [[GenericLevel]]
   * DoDamageToTarget
     * [[GenericLevel|damageRate]]: [[GenericLevel]]
     * [[damageAffectType|damageAffectType]]: [[Enumeration]]
     * [[damageType|damageType]]: [[Enumeration]]
     * isDamageShared: [[Boolean]]
   * DoModuleConstruction
     * [[GenericLevel|buildRate]]: [[GenericLevel]]
     * [[GenericLevel|moduleCostFraction]]: [[GenericLevel]]
   * DoPercOfMaxDamageToPlanet
     * [[GenericLevel|damageRate]]: [[GenericLevel]]
     * [[GenericLevel|populationKillRate]]: [[GenericLevel]]
   * DrainAntiMatter
     * [[GenericLevel|drainAntiMatterRate]]: [[GenericLevel]]
   * DrainAntiMatterAndDoDamage
     * [[GenericLevel|drainAntiMatterRate]]: [[GenericLevel]]
     * [[GenericLevel|damageRate]]: [[GenericLevel]]
     * isDamageShared: [[Boolean]]
   * EarnCredits
     * [[GenericLevel|earnRate]]: [[GenericLevel]]
   * EarnResources
     * [[GenericLevel|earnRate]]: [[GenericLevel]]
   * Magnetize
     * [[targetFilter| targetFilter]]
     * [[GenericLevel|range]]: [[GenericLevel]]
     * [[GenericLevel|maxNumTargets]]: [[GenericLevel]]
     * [[GenericLevel|damagePerImpact]]: [[GenericLevel]]
     * pullForceMagnitude: [[Decimal]]
   * RestoreAllegiance
     * [[GenericLevel|allegianceRestoreRate]]: [[GenericLevel]]
   * RestoreAntiMatter
     * [[GenericLevel|antiMatterRestoreRate]]: [[GenericLevel]]
   * RestoreHull
     * [[GenericLevel|hullRestoreRate]]: [[GenericLevel]]
   * RestorePlanetHealth
     * [[GenericLevel|planetHealthRestoreRate]]: [[GenericLevel]]
   * RestoreShields
     * [[GenericLevel|shieldRestoreRate]]: [[GenericLevel]]
   * StealPlanetProduction
     * [[GenericLevel|stolenPlanetProductionPerc]]: [[GenericLevel]]
