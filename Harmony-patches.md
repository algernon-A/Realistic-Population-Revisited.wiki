Realistic Population Revisited currently uses [Harmony 2.1](https://github.com/pardeike/Harmony) to deploy the following patches:

# BuildingAI
### BuildingAI.EnsureCitizenUnits
_ushort buildingID, ref Building data, int homeCount, int workCount, int visitCount, int studentCount_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and aligns building capacities with the mod's settings.  The biggest single difference from the base method is that this patch also provides for reducing household counts.

# CityServiceWorldInfoPanel
### CityServiceWorldInfoPanel.OnSetTarget
_ushort buildingID, ref Building data, int crimeAccumulation, int citizenCount_

This is a **Postfix** patch with standard priority.

It is always applied when the mod is running and toggles the Realistic Population building info panel button visibility (showing it when schools are selected and hiding it otherwise).

# CommonBuildingAI
### CommonBuildingAI.HandleCrime
_ushort buildingID, ref Building data, int crimeAccumulation, int citizenCount_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's crime accumultion settings.

# CommercialBuildingAI
### CommercialBuildingAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's production capacity settings.

### CommercialBuildingAI.CalculateVisitplaceCount
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's visitplace settings.

### CommercialBuildingAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's workplace settings.

### CommercialBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's consumption settings.

### CommercialBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's pollution settings.

### CommercialBuildingAI.ModifyMaterialBuffer
This is a **Transpiler**.

It is always applied when the mod is running and implements a fix to a base-game bug whereby incoming goods amounts can overflow and wrap-around to zero.

### CommercialBuildingAI.SimulationStepActive
This is a **Transpiler**.

It is always applied when the mod is running and implements the mod's inventory re-order maximum.

# IndustrialBuildingAI
### IndustrialBuildingAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's workplace settings.

### IndustrialBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's consumption settings.

### IndustrialBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's pollution settings.

### IndustrialBuildingAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's production capacity settings.

# IndustrialExtractorAI
### IndustrialExtractorAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's workplace settings.

### IndustrialExtractorAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's consumption settings.

### IndustrialExtractorAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's pollution settings.

### IndustrialExtractorAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's production capacity settings.

# OfficeBuildingAI
### OfficeBuildingAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's production capacity settings.

### OfficeBuildingAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's workplace settings.

### OfficeBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's consumption settings.

### OfficeBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's pollution settings.

# PrivateBuildingAI
### PrivateBuildingAI.BuildingUpgraded

This is a **Postfix** patch with standard priority.

It is always applied when the mod is running to implement any reductions in homecounts when a building upgrades.


# ResidentialBuildingAI
### ResidentialBuildingAI.CalculateHomeCount
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's household count settings.

### ResidentialBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's consumption settings.

### ResidentialBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's pollution settings.

#SchoolAI
###SchoolAI.StudentCount getter

This is a **Prefix** patch with standard priority that **may or may not preempt** the original method (can return either **true** or **false** from the Prefix method).

It is always applied when the mod is running and implements the mod's custom school student population settings if enabled (in which case the patch returns **false**, pre-empting the original method).  If the mod's custom school settings are not applied to this school prefab, the patch will do nothing and return **true**, handling control over to the original method.

# ZonedBuildingWorldInfoPanel
### ZonedBuildingWorldInfoPanel.UpdateBindings
This is a **Postfix** patch with standard priority.

It is always applied when the mod is running and adds display of visitor count numbers and capacities to commercial building info panels.