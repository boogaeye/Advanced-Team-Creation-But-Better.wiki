# ALA Team
## ALA Team Config
```
name: ALA
spawn_room: Hcz106
chance: 35
spawn_order:
- Commander:1
- FirstOfficer:1
- Officer:1
- Cadet:5
# Does the CASSIE Announcement play before spawning
play_before_spawning: false
cassie_announcement: pitch_0.6 .g3 .g3 .g3 pitch_1 the Authorized Lethal Access {Unit} {UnitNum} hasentered allremaining awaitingrecontainment {SCPLeft} scpsubjects
cassie_announcement_subtitles: the <color=green>Authorised Lethal Access</color> {Unit}-{UnitNum} has entered the facility. all remaining personal are advised to proceed with standard evacuation protocols until an MTF squad reaches your destination. awaiting recontainment of {SCPLeft} scp subjects.
color: green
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

### Download ALA
[Download](https://www.dropbox.com/s/8u7oi1n9bxtrvej/ALA.tar.gz?dl=1)

# TTA Team

## TTA Team Config
```
name: TTA
spawn_room: Surface
chance: 50
spawn_order:
- Officer:5
# Does the CASSIE Announcement play before spawning
play_before_spawning: true
cassie_announcement: pitch_0.1 .g1 .g1 .g1 pitch_1 the Tactical Target Agent C designated {Unit} hasentered allremaining awaitingrecontainment {SCPLeft} scpsubjects
cassie_announcement_subtitles: the <color=red>Tactical Target Agency</color> designated {Unit} has entered the facility. all remaining personal are advised to proceed with standard evacuation protocols until an MTF squad reaches your destination. awaiting recontainment of {SCPLeft} scp subjects.
color: red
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
hint: You are {Team}, Good Luck {Role}
color: yellow
```

### Download TTA
[Download](https://www.dropbox.com/s/2drg1qr9digmpji/TTA.tar.gz?dl=1)