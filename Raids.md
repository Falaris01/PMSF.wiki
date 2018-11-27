### Aktuelle Raidbosse
In `config/config.php`:  
`$raidBosses = [<pkm id>, ...];`

### 5er Ei automatisch zu einem Boss werden lassen
In `config/config.php`:  
```
$manualFiveStar = [
    'pokemon_id' => <id>,
    'cp' => <cp>,
    'move_1' => 133,
    'move_2' => 133
];
```

### Raid- und Ei-Zeiten ändern
In `static/js/map.js`:  
In Funktion `generateTimerLists()` die Optionen anpassen

In `submit.php`: Anpassen:
```
if ( $eggTime > 60 ) {
    $eggTime = 60;
}
if ( $monTime > 45 ) {
    $monTime = 45;
}
if ( $eggTime < 0 ) {
    $eggTime = 0;
}
if ( $monTime < 0 ) {
    $monTime = 45;
}
```
