 * [[RebellionQuest| Quest]]
   * titleStringId: [[StringInfo]]
   * infoCardDescStringId: [[StringInfo]]
   * [[RebellionquestType|questType]]: [[Enumeration]]
     * BombAnyPlanet
     * GiveResources
     * KillCapitalShips
     * KillCivilianStructures
     * KillShips
     * KillTacticalStructures
     * SendEnvoy
   * duration: [[Decimal]]
   * relationshipDecayRate: [[Decimal]]
   * happinessChangeForSuccess: [[Decimal]]
   * happinessChangeForFailure: [[Decimal]]
   * [[RebellionCost|reward]]: [[Cost]]
   * [[RebellionCost|priceDemanded]]: [[Cost]]
   * valueToKill: [[Decimal]]
   * numReceiverConstraints: [Iteration]
     * [[RebellionQuestTarget|ReceiverConstraint]]: [[QuestTarget]]
   * numTargetConstraints: [Iteration]
     * [[RebellionQuestTarget|TargetConstraint]]: [[QuestTarget]]
   * weight: [[Decimal]]

