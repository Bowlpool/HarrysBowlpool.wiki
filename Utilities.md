## buildDockerImage.sh
Deletes existing docker images for Web and Server and rebuilds from scratch. This is used for deployment of new versions.

## buildExcel.py
A script which is used to build a barebones spreadsheet for the bowlpool using the CFBD API.

## cfbdAPI.py
A utility to connect to the CFBD API

## initializeGameData.py
A script initialize the data for an inputed year in the SQL database. This will insert the bowl games as well as the teams. 

## loadFromExcel.py
A script which loads the picks and games from the excel sheet. This was deprecated and replaced with loadPicksFromExcel.py

## loadPicksFromExcel.py
A script which loads the players and picks from an excel sheet into the SQL database. 

## mysqlConnection.py
A utility which connects to the SQL database. 

## refreshGameData.py
A script which will refresh the game data based on the CFBD API. Any games that are played and have a different score than before will be updated. 

## refreshPlayerData.py
A script which will update the players score based on their picks and the games score in the SQL database. This is intended to be run after refreshGameData.py

## versionUtil.py
A utility which will retrieve the current version as well as update it in the SQL database. 
