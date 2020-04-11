## Update durchführen

login as user **minecraft**
`ssh minecraft@192.168.178.39`

`~/steamcmd/./steamcmd.sh +login anonymous +force_install_dir ../csgo_server/ +app_update 740 +quit`

## Server wieder neu starten
`~/csgo_server/./srcds_run -game csgo -console -usercon +game_type 0 +game_mode 0 +mapgroup mg_schiessbude +map de_cache`

## Screen Hilfe
https://wiki.ubuntuusers.de/Screen/