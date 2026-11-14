# game_weather

## Contents

- [zone](#zone)
- [spring_rain_chance](#spring_rain_chance)
- [spring_snow_chance](#spring_snow_chance)
- [spring_storm_chance](#spring_storm_chance)
- [summer_rain_chance](#summer_rain_chance)
- [summer_snow_chance](#summer_snow_chance)
- [summer_storm_chance](#summer_storm_chance)
- [fall_rain_chance](#fall_rain_chance)
- [fall_snow_chance](#fall_snow_chance)
- [fall_storm_chance](#fall_storm_chance)
- [winter_rain_chance](#winter_rain_chance)
- [winter_snow_chance](#winter_snow_chance)
- [winter_storm_chance](#winter_storm_chance)

[← Back to World database](Category_World_database "Category:World database")

This table holds the percentages for weather changes in various zones. Not all zones can have their weather changed. For any given zone the percentage of all weather types for each season should total, and not exceed 100%.

| Field                                       | Type                  | Null | Key | Default | Extra |
|---------------------------------------------|-----------------------|------|-----|---------|-------|
| [zone](#zone)                               | mediumint(8) unsigned | PRI  | NO  | 0       |       |
| [spring_rain_chance](#spring_rain_chance)   | tinyint(3) unsigned   |      | NO  | 25      |       |
| [spring_snow_chance](#spring_snow_chance)   | tinyint(3) unsigned   |      | NO  | 25      |       |
| [spring_storm_chance](#spring_storm_chance) | tinyint(3) unsigned   |      | NO  | 25      |       |
| [summer_rain_chance](#summer_rain_chance)   | tinyint(3) unsigned   |      | NO  | 25      |       |
| [summer_snow_chance](#summer_snow_chance)   | tinyint(3) unsigned   |      | NO  | 25      |       |
| [summer_storm_chance](#summer_storm_chance) | tinyint(3) unsigned   |      | NO  | 25      |       |
| [fall_rain_chance](#fall_rain_chance)       | tinyint(3) unsigned   |      | NO  | 25      |       |
| [fall_snow_chance](#fall_snow_chance)       | tinyint(3) unsigned   |      | NO  | 25      |       |
| [fall_storm_chance](#fall_storm_chance)     | tinyint(3) unsigned   |      | NO  | 25      |       |
| [winter_rain_chance](#winter_rain_chance)   | tinyint(3) unsigned   |      | NO  | 25      |       |
| [winter_snow_chance](#winter_snow_chance)   | tinyint(3) unsigned   |      | NO  | 25      |       |
| [winter_storm_chance](#winter_storm_chance) | tinyint(3) unsigned   |      | NO  | 25      |       |

\`game_weather\` table rev. 7933

#### <span id="zone">zone</span>

This field contains the zone id from [AreaTable.dbc](AreaTable "AreaTable.dbc") that you wish to change the weather for.

#### <span id="spring_rain_chance">spring_rain_chance</span>

Percentage chance for rain in the Spring

#### <span id="spring_snow_chance">spring_snow_chance</span>

Percentage chance for snow in the Spring

#### <span id="spring_storm_chance">spring_storm_chance</span>

Percentage chance for a sand storm in the Spring

#### <span id="summer_rain_chance">summer_rain_chance</span>

Percentage chance for rain in the Summer

#### <span id="summer_snow_chance">summer_snow_chance</span>

Percentage chance for snow in the Summer

#### <span id="summer_storm_chance">summer_storm_chance</span>

Percentage chance for a sand storm in the Summer

#### <span id="fall_rain_chance">fall_rain_chance</span>

Percentage chance for rain in the Fall

#### <span id="fall_snow_chance">fall_snow_chance</span>

Percentage chance for snow in the Fall

#### <span id="fall_storm_chance">fall_storm_chance</span>

Percentage chance for a sand storm in the Fall

#### <span id="winter_rain_chance">winter_rain_chance</span>

Percentage chance for rain in the Winter

#### <span id="winter_snow_chance">winter_snow_chance</span>

Percentage chance for snow in the Winter

#### <span id="winter_storm_chance">winter_storm_chance</span>

Percentage chance for a sand storm in the Winter
