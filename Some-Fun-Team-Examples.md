# ALA Team
## ALA Team Config
```
name: ALA
display_name: <color=green>Authorized Lethal Access Group 18</color>
spawn_room: Hcz106
chance: 35
spawn_order:
- Commander:1
- FirstOfficer:1
- Officer:1
- Cadet:5
# Does the CASSIE Announcement play before spawning
play_before_spawning: false
cassie_announcement: pitch_0.6 .g3 .g3 .g3 pitch_1 the Authorized Lethal Access group {UnitNum} hasentered allremaining awaitingrecontainment {SCPLeft} scpsubjects
cassie_announcement_subtitles: the <color=green>Authorised Lethal Access</color> group {UnitNum} has entered the facility. all remaining personal are advised to proceed with standard evacuation protocols until an MTF squad reaches your destination. awaiting recontainment of {SCPLeft} scp subjects.
chance_for_hidden_mtf_nato: 75
round_ender_config:
# Friendly Teams are teams that are deemed friendly to this team
# if a team is neutral then don't add that team to Friendly or Enemy
# Can Contain Custom Teams
# To add a custom team, just added the team name
  friendly_teams: []
  # Required Teams are teams that need to be completely nonexistance in the game for this team to win
# Can Contain Custom Teams
  required_teams:
  - SCP
color: green
# Defines what class an escapee will become when escaping
escape_class: Cadet
# Defines what classes are able to escape if they are not then they will become whatever teams escape default is (Chaos, NTF Specialist)
escapable_classes:
- Scientist
- ClassD
```

## ALA SubTeams

### ALA Commander
```
name: Commander
role_display: ALA Commander
h_p: 120
max_h_p: 120
model: ChaosRifleman
inventory:
- GunAK
- GunCrossvec
- KeycardO5
- GrenadeHE
- GrenadeHE
- ArmorHeavy
- Medkit
- Adrenaline
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### ALA First Officer
```
name: FirstOfficer
role_display: ALA First Officer
h_p: 110
max_h_p: 110
model: ChaosRifleman
inventory:
- GunAK
- GunCrossvec
- KeycardChaosInsurgency
- GrenadeHE
- GrenadeHE
- ArmorHeavy
- Medkit
- Adrenaline
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### ALA Officer
```
name: Officer
role_display: ALA Officer
h_p: 100
max_h_p: 110
model: ChaosRifleman
inventory:
- GunAK
- GunFSP9
- KeycardChaosInsurgency
- GrenadeHE
- ArmorHeavy
- Medkit
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### ALA Cadet
```
name: Cadet
role_display: ALA Cadet
h_p: 100
max_h_p: 100
model: ChaosRifleman
inventory:
- GunAK
- GunFSP9
- KeycardNTFOfficer
- GrenadeHE
- ArmorLight
- Medkit
hint: You are {Team}, Good Luck {Role}
color: yellow
```

## Download ALA
[Download](https://www.dropbox.com/s/8u7oi1n9bxtrvej/ALA.tar.gz?dl=1)

# TTA Team

## TTA Team Config
```
name: TTA
display_name: <color=red>Tactical Target Agency</color>
spawn_room: HczNuke
chance: 50
spawn_order:
- Officer:5
# Does the CASSIE Announcement play before spawning
play_before_spawning: true
cassie_announcement: pitch_0.1 .g1 .g1 .g1 pitch_1 the Tactical Target Agent C designated {Unit} hasentered allremaining awaitingrecontainment {SCPLeft} scpsubjects
cassie_announcement_subtitles: the <color=red>Tactical Target Agency</color> designated {Unit} has entered the facility. all remaining personal are advised to proceed with standard evacuation protocols until an MTF squad reaches your destination. awaiting recontainment of {SCPLeft} scp subjects.
chance_for_hidden_mtf_nato: 80
round_ender_config:
# Friendly Teams are teams that are deemed friendly to this team
# if a team is neutral then don't add that team to Friendly or Enemy
# Can Contain Custom Teams
# To add a custom team, just added the team name
  friendly_teams: []
  # Required Teams are teams that need to be completely nonexistance in the game for this team to win
# Can Contain Custom Teams
  required_teams:
  - MTF
  - CHI
  - SCP
  - CDP
  - RSC
  - ALA
  - GOC
  - SerpentsHand
color: red
# Defines what class an escapee will become when escaping
escape_class: Cadet
# Defines what classes are able to escape if they are not then they will become whatever teams escape default is (Chaos, NTF Specialist)
escapable_classes:
- Scientist
- ClassD
```

## TTA SubTeams

### TTA Officer
```
name: Officer
role_display: TTA Officer
h_p: 150
max_h_p: 150
model: Tutorial
inventory:
- GunCOM18
- KeycardChaosInsurgency
- Medkit
- Medkit
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: yellow
```

## Download TTA
[Download](https://www.dropbox.com/s/2drg1qr9digmpji/TTA.tar.gz?dl=1)

# GOC Team

## GOC Team Config
```
name: GOC
display_name: <color=yellow>Global Occult Coalition</color>
spawn_room: Surface
chance: 25
spawn_order:
- Captain:1
- Officer:1
- Cadet:10
# Does the CASSIE Announcement play before spawning
play_before_spawning: false
cassie_announcement: the G O C unit {Unit} {UnitNum} hasentered allremaining UncalculatedSCPsLeft
cassie_announcement_subtitles: the GOC unit {Unit} {UnitNum} has entered the facility. all remaining personal are advised to proceed with standard evacuation protocols until an MTF squad reaches your destination. awaiting recontainment of an uncalculated number of SCPs.
chance_for_hidden_mtf_nato: 80
round_ender_config:
# Friendly Teams are teams that are deemed friendly to this team
# if a team is neutral then don't add that team to Friendly or Enemy
# Can Contain Custom Teams
# To add a custom team, just added the team name
  friendly_teams:
  - MTF
  # Required Teams are teams that need to be completely nonexistance in the game for this team to win
# Can Contain Custom Teams
  required_teams:
  - CHI
  - SCP
  - CDP
  - RSC
  - ALA
  - SerpentsHand
  - TTA
color: yellow
# Defines what class an escapee will become when escaping
escape_class: Cadet
# Defines what classes are able to escape if they are not then they will become whatever teams escape default is (Chaos, NTF Specialist)
escapable_classes:
- Scientist
- ClassD
```

## GOC SubTeams

### Captain
```
name: Captain
role_display: GOC Captain
h_p: 100
max_h_p: 100
model: ChaosRifleman
inventory:
- GunLogicer
- GunShotgun
- GrenadeFlash
- GrenadeFlash
- Medkit
- Adrenaline
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### GOC Officer
```
name: Officer
role_display: GOC Officer
h_p: 100
max_h_p: 100
model: ChaosRifleman
inventory:
- GunLogicer
- GunRevolver
- GrenadeFlash
- GrenadeFlash
- Medkit
- Adrenaline
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### GOC Cadet
```
name: Cadet
role_display: GOC Cadet
h_p: 100
max_h_p: 100
model: ChaosRifleman
inventory:
- GunLogicer
- GrenadeFlash
- GrenadeFlash
- Medkit
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: green
```

# SerpentsHand Team

## Team Config
```
name: SerpentsHand
display_name: <color=green>Serpents Hand</color>
spawn_room: Surface
chance: 50
spawn_order:
- Captain:1
- Officer:3
- Cadet:5
# Does the CASSIE Announcement play before spawning
play_before_spawning: false
cassie_announcement: Serpents Hand has entered the facility
cassie_announcement_subtitles: Serpents Hand has entered the facility
chance_for_hidden_mtf_nato: 90
round_ender_config:
# Friendly Teams are teams that are deemed friendly to this team
# if a team is neutral then don't add that team to Friendly or Enemy
# Can Contain Custom Teams
# To add a custom team, just added the team name
  friendly_teams:
  - SCP
  # Required Teams are teams that need to be completely nonexistance in the game for this team to win
# Can Contain Custom Teams
  required_teams:
  - MTF
  - CHI
  - CDP
  - RSC
  - GOC
  - TTA
  - ALA
color: green
# Defines what class an escapee will become when escaping
escape_class: Captain
# Defines what classes are able to escape if they are not then they will become whatever teams escape default is (Chaos, NTF Specialist)
escapable_classes:
- ClassD
```

##Team Subteams

### Captain
```
name: Captain
role_display: Serpents Hand Captain
h_p: 100
max_h_p: 100
model: Tutorial
inventory:
- KeycardChaosInsurgency
- GunCrossvec
- Medkit
- Medkit
- Radio
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### Officer
```
name: Officer
role_display: Serpents Hand Officer
h_p: 100
max_h_p: 100
model: tutorial
inventory:
- GunCrossvec
- Medkit
- Radio
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: green
```

### Cadet
```
name: Cadet
role_display: Serpents Hand Cadet
h_p: 100
max_h_p: 100
model: Tutorial
inventory:
- GunCrossvec
- Medkit
- Radio
ammo_inventory:
- Nato9:90
- Nato556:90
- Nato762:90
- Ammo12Gauge:90
- Ammo44Cal:90
hint: You are {Team}, Good Luck {Role}
color: green
```