# Methods
- CreateFitting (fitting)
- GetAllFittings ()
- GetFitting (fittingName)
- UpdateFitting (fittingName)
- DeleteFitting (fittingName)
- CreateCombatLogEntry (combatLogEntry, fitting)
- GetCombatLogEntries (fitting)
- GetCombatLogEntry (combatLogEntryname)
- UpdateCombatLogEntry (combatLogEntryName)
- DeleteCombatLogEntry (combatLogEntryName)
## API/Fitting
* Post - Create new fitting
* Get - Get all fittings
* ?Put - Update all fittings
* ?Delete - Delete all fittings
## API/Fitting/{FittingName}
* -Post - Error
* Get - Get fitting
* Put - Update fitting if exists
* Delete - Delete fitting
## API/Fitting/{FittingName}/CombatLogEntry
* Post - Create new combat log entry
* Get - Get all combat log entries for fitting
* ?Put - Update all combat log entries for fitting
* ?Delete - Delete all combat log entries
## ?API/CombatLogEntry
* ?Post - Create new combat log entry
* ?Get - Get all combat log entries
* ?Put - Update all combat log entries
* ?Delete - Delete all combat log entries 
## API/CombatLogEntry/{CombatLogEntryName}
* ?Post - Create new combat log entry
* Get - Get combat log entry
* Put - Update combat log entry
* Delete - Delete combat log entry