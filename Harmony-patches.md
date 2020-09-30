**This page is for Realistic Population Revisited version 1.4.3.  Realistic Population 2 has been updated to Harmony 2 and adds some patches not yet listed here.**

Realistic Population Revisited currently uses [Harmony 1.2.0.1](https://github.com/pardeike/Harmony) to deploy the following patches:

# BuildingAI
### BuildingAI.EnsureCitizenUnits
_ushort buildingID, ref Building data, int homeCount, int workCount, int visitCount, int studentCount_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and aligns building capacities with the mod's settings.  The biggest single difference from the base method is that this patch also provides for reducing household counts.

# CommonBuildingAI
### CommonBuildingAI.HandleCrime
_ushort buildingID, ref Building data, int crimeAccumulation, int citizenCount_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's crime accumultion settings.

# ResidentialBuildingAI
### ResidentialBuildingAI.CalculateHomeCount
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's household count settings.

### ResidentialBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's consumption settings.

### ResidentialBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's pollution settings.

# CommercialBuildingAI
### CommercialBuildingAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's workplace settings.

### CommercialBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's consumption settings.

### CommercialBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's pollution settings.

### CommercialBuildingAI.CalculateVisitplaceCount
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's visitplace settings.

### CommercialBuildingAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's production capacity settings.

# IndustrialBuildingAI
### IndustrialBuildingAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's workplace settings.



### IndustrialBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's pollution settings.

### IndustrialBuildingAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's production capacity settings.

# IndustrialExtractorAI
### IndustrialExtractorAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's workplace settings.

### IndustrialExtractorAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's consumption settings.

### IndustrialExtractorAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's pollution settings.

### IndustrialExtractorAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's production capacity settings.

# OfficeBuildingAI
### OfficeBuildingAI.CalculateWorkplaceCount
_ItemClass.Level level, Randomizer r, int width, int length, out int level0, out int level1, out int level2, out int level3_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's workplace settings.

### OfficeBuildingAI.GetConsumptionRates
_ItemClass.Level level, Randomizer r, int productionRate, out int electricityConsumption, out int waterConsumption, out int sewageAccumulation, out int garbageAccumulation, out int incomeAccumulation, out int mailAccumulation_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's consumption settings.

### OfficeBuildingAI.GetPollutionRates
_ItemClass.Level level, int productionRate, DistrictPolicies.CityPlanning cityPlanningPolicies, out int groundPollution, out int noisePollution_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's pollution settings.

### OfficeBuildingAI.CalculateProductionCapacity
_ItemClass.Level level, Randomizer r, int width, int length_

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method).

It is always applied when the mod is running and implents the mod's production capacity settings.