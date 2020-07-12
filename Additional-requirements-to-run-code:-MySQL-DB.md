# MySQL DB
You will need a MySQL database to store raid information for the bot.  
## Create DB
You will need a MySQL DB that can be accessed remotely as well as a user for use with your code
## Create Tables
### raid_info table 
This table contains the information on each raid
```sh
CREATE TABLE raid_info (
  idRaids int NOT NULL,
  abbv varchar(45) DEFAULT NULL,
  name varchar(45) DEFAULT NULL,
  dlc varchar(45) DEFAULT NULL,
  light_level varchar(45) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```
### raid_plan table
This table contains each planned raid
```sh
CREATE TABLE raid_plan (
  idRaids int NOT NULL AUTO_INCREMENT,
  time varchar(45) DEFAULT NULL,
  what varchar(45) DEFAULT NULL,
  prime_one varchar(45) DEFAULT NULL,
  prime_two varchar(45) DEFAULT NULL,
  prime_three varchar(45) DEFAULT NULL,
  prime_four varchar(45) DEFAULT NULL,
  prime_five varchar(45) DEFAULT NULL,
  prime_six varchar(45) DEFAULT NULL,
  back_one varchar(45) DEFAULT NULL,
  back_two varchar(45) DEFAULT NULL,
  message_id varchar(45) DEFAULT NULL,
  notify_message_id varchar(45) DEFAULT NULL,
  PRIMARY KEY (idRaids)
) ENGINE=InnoDB AUTO_INCREMENT=15 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```
## Populate raid_info table
The raid_info table will need to be populated with each raid
```sh
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (<{idRaids: }>, <{abbv: }>, <{name: }>, <{dlc: }>, <{light_level: }>);
```
SQL to insert current raid values (table will need to be modified on 9/22/2020 when the new raid comes out and old raids move to the DCV)
```sh
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'LV', 'Leviathan', 'New Light', 750);
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'EoW', 'Eater of Worlds', 'New Light', 750);
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'SoS', 'Spire of Stars', 'New Light', 750);
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'LW', 'Last Wish', 'Forsaken', 750);
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'SotP', 'Scourge of the Past', 'Forsaken', 750);
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'CoS', 'Crown of Sorrow', 'Forsaken', 750);
INSERT INTO sundance_db.raid_info (idRaids, abbv, name, dlc, light_level) VALUES (1, 'GoS', 'Garden of Salvation', 'Shadowkeep', 940);
```