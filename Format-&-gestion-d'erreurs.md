# 1. Sources d'erreurs/exceptions
Pendant que le bateau est en marche, il y a deux types d'erreurs possibles:
- Perte de connection avec un capteur ou données corrompues: `SerialStreamReader`
- Données dépassant certaines limites (ex. températures trop élevées): `DataConsumer`/checks

# 2. Réaction aux erreurs
Dépendamment de l'erreur, on pourrait vouloir:
- Envoyer des alertes au pilote
- Entamer la procédure d'arrêt (et/ou un changement d'état du bateau)

# 3. Gestion des erreurs à partir du `SerialStreamReader`
- Quand le capteur devient déconnecté, la méthode `run` du `SerialStreamReader` ajoutera `None` aux queues (avec le nom et la priorité).
- Quand le capteur reçoit des données invalides ou corrompues 3 fois d'affilée, il entrera en mode "déconnecté" et enverra aussi `None` sur les deux queues.

# 4. Gestion des erreurs à partir du `DataConsumer`

# 5. Lecture des erreurs du côté de l'interface
Par défaut, l'interface n'aura pas de valeur pour certains capteurs. On peut alors considérer qu'ils ne sont pas connectés. Si la donnée actuelle pour un capteur est `None` plus tard dans l'exécution, alors on peut considérer que le capteur est déconnecté. Ne pas oublier que les capteurs doivent envoyer `None` dans les deux queues, incluant celle qui se rend à l'interface.

De plus, l'interface devra implémenter une méthode `dispatch_message(msg: u16)` (`u16` veut dire entier non-signé sur 16 bits) qui pourra être appelée de manière non-synchronisée, c'est-à-dire qu'elle doit gérer les `lock` pour ces attributs, car elle pourrait être appelée par plusieurs threads en même temps. La classe de l'interface devra aussi contenir un dictionnaire avec le message à afficher pour chaque zone de l'interface (pas mal associée à un périphérique) ou une zone globale pour les périphériques qui ne sont pas affichés. (Note: ça serait bien d'avoir cette zone aussi, comme ça on peut connaitre le status des procédures de démarrage et d'arrêt). Si un message avec une plus haute priorité que le message en cours (ou si le message en cours est `None`) pour un périphérique donné, alors on remplace l'ancien message.

Chaque message sera aussi doté d'un minuteur, car certains messages pourraient seulement être affichés pour une certaine durée. C'est encore une foit à l'interface d'implémenter ça et de toujours mettre à jours ces valeurs. À noter que certains messages pourraient avoir une durée négative. Dans ce cas, il sont affichés indéfiniments (à moins d'être remplacés par des messages avec une plus haute priorité).

# 6. Codes et format des messages d'erreur
Tous les messages d'erreurs sont contenus dans des entiers à 16 bits. Les 8 bits les moins significatifs représentent la source, un plus petit nombre indiquant une priorité plus élevée. Les 8 bits plus significatifs contiendront le type de message et les messages moins prioritaires auront encore une fois un numéro plus petit.

Les codes pour les différents périphériques sont les suivants (la liste complète sera établie d'ici peu):
```python
FUELCELL_A = 0x00
FUELCELL_B = 0x01

PRESSURE_SENSOR_0 = 0x10
PRESSURE_SENSOR_1 = 0x11

GPS = 0x20

# ...
```
Des périphériques similaires ont des numéros différents pour les différencier, mais ça ne devrait pas trop affecter la priorité (qui ne sera de toute façon pas très utile). Noter que ces valeurs sont contenues dans les 8 bits moins significatifs des messages d'erreur.

Ensuite, les codes suivants seront dépendents des capteurs, mais numéros resteront globaux ou certains intervalles seront réservés (ex. warnings entre 0x20 et 0xA0, comme ca l'interface connait le niveau de sévérité du message et peut changer ça couleur en fonction):
```python
CRITICAL_ERROR_EXIT = 0x00 # Le bateau demarre le protocole d'arret et le pilote doit imperativement evacuer
CRITICAL_ERROR = 0x01 # Le bateau demarre le protocole d'arret, mais le pilote peut rester sur le bateau

CONNECTED  = 0x10 # le peripherique s'est connecte (permet d'effacer le message de deconnection)
DISCONNECTED = 0x11 # le peripherique est deconnecte (moins important que l'arret complet, car on ne veut jamais effacer le message d'arret)

WARNING = 0x20 # les messages entre 0x20 et 0xA0 sont des avertissement qui peuvent etre definis par peripherique

INFO = 0xA0 # les message avec un identifiant plus grand que 0xA0 sont considérés comme des informations générales au besoin
```
Encore une fois, ces codes seront à déterminer dans le futur.

Tous codes de messages seront définis dans un fichier de configuration, par exemple:
```python
FUELCELL_A_CRITICAL_ERROR_EXIT = 0x0000
FUELCELL_A_CRITICAL_ERROR = 0x0100
FUELCELL_A_DISCONNECTED = 0x1000
#...
GPS_WARNING_POOR_CONNECTION = 0x2320
```
Les numéros sont fictifs, mais sont là pour donner une idée générale. Bien sur, l'idée serait d'avoir des messages les plus précis possibles.

Finalement un dictionnaire accessible par l'interface servira à donner plus d'informations sur les messsages qui sont reçus:
```python
MESSAGES_CONFIG = {
    FUELCELL_A_CRITICAL_ERROR_EXIT: ("EXIT IMMEDIATLY: Fuel cell A critical error", -1.0),
    FUELCELL_A_CRITICAL_ERROR: ("Fuel cell A critical error", -1.0),
    FUELCELL_A_CONNECTED: ("", 0.0),
    FUELCELL_A_DISCONNECTED: ("WARNING: Fuel cell A disconnected", -1.0),
    # ...
    GPS_WARNING_POOR_CONNECTION: ("Poor GPS connection; no data is being received", CONFIG["GPS"]["read_interval"] + 1),
}
```

> Note: le mot "périphérique" réfère ici à un capteur ou un actuateur dans le sens général (ex. capteur de température, fuel cells, actuateur pour valve, etc.)