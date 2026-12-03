# AmbuLink ING-04 – Conception de la montre d'alerte

Montre d'alerte autonome : un bouton SOS et une détection de chute (capteur + IA). **L'alerte est sauvegardée avant d'être envoyée**, puis effacée seulement après l'accusé de réception du serveur.

![Démonstration de la simulation Wokwi](docs/images/demo.gif)

▶️ Vidéo complète (46 s, avec le son) : [Ambulink.mp4](Ambulink.mp4)

## Sommaire

- [Chaîne d'alerte](#chaîne-dalerte)
- [Fonctionnement général](#fonctionnement-général)
- [Cas d'utilisation](#cas-dutilisation)
- [Composants](#composants)
- [Détection et envoi de l'alerte](#détection-et-envoi-de-lalerte)
- [Séquence : chute, envoi et accusé](#séquence--chute-envoi-et-accusé)
- [Autonomie de la batterie](#autonomie-de-la-batterie)
- [En l'absence de réseau](#en-labsence-de-réseau)
- [Simulation (Wokwi)](#simulation-wokwi)
- [Démonstration vidéo](#démonstration-vidéo)
- [Diagramme de classes](#diagramme-de-classes)

## Chaîne d'alerte

```mermaid
flowchart LR
    SOS["Bouton SOS"] --> F["File en mémoire flash"]
    IA["Capteur + IA : chute<br/>annulable 15 s"] --> F
    F --> NET["4G / MQTT<br/>secours : SMS, BLE"]
    NET --> SRV["Serveur et applications"]
    SRV -. "accusé de réception" .-> F
```

## Fonctionnement général

```mermaid
flowchart TD
    V["Veille : lecture du capteur"] --> C["Chute détectée"]
    C --> A{"Annulation dans les 15 s ?"}
    A -- oui --> V
    A -- non --> E["Alerte enregistrée"]
    V -- "bouton SOS" --> E
    E --> R{"Réseau et accusé reçu ?"}
    R -- oui --> OK["Alerte reçue"]
    R -- non --> W["Garder et réessayer"]
    W --> R
```

## Cas d'utilisation

Système AmbuLink (montre) :

| Cas d'utilisation | Acteurs |
|---|---|
| Déclencher un SOS | Patient, Responsable |
| Annuler une fausse chute | Patient |
| Être surveillé (chute) | Patient |
| Suivre la position | Responsable, Ambulancier |
| Être informé de l'alerte | Proche, Ambulancier |

## Composants

| Fonction | Choix proposé | Raison |
|---|---|---|
| Calcul et BLE | ESP32-S3 | Compatible TensorFlow Lite Micro |
| Mouvement | BMI270 (accéléromètre + gyroscope) | Faible consommation, mémoire FIFO, réveil sur événement |
| Position | GNSS Quectel L76K | Allumé seulement en cas d'alerte |
| Réseau | Modem 4G LTE Cat 1 bis (A7670E) + SIM | Autonome sans téléphone, SMS à valider avec l'opérateur |
| Interface | Bouton SOS, vibreur, buzzer, petit écran | Alerter et permettre l'annulation |
| Énergie | Li-Po 600 mAh, chargeur, jauge | Compromis entre taille et autonomie |

Pour le prototype, des modules séparés suffisent ; le format réellement porté au poignet demandera un circuit dédié.

### Entrées, traitement, sorties

```mermaid
flowchart LR
    subgraph Entrées
        M["BMI270 : mouvement<br/>I2C"]
        B["Boutons SOS et annuler<br/>GPIO"]
        G["L76K : position<br/>UART"]
    end
    ESP["ESP32-S3<br/>détection et file d'attente"]
    subgraph Sorties
        S["Écran : état<br/>I2C"]
        VB["Vibreur et buzzer<br/>PWM"]
        N["A7670E 4G : envoi<br/>UART"]
    end
    P["Li-Po 600 mAh<br/>chargeur, régulateur, jauge"] --> ESP
    M --> ESP
    B --> ESP
    G --> ESP
    ESP --> S
    ESP --> VB
    ESP --> N
```

## Détection et envoi de l'alerte

1. **Déclenchement** : appui de 2 s sur le bouton SOS, ou seuil de chute libre ou d'impact détecté sur l'accéléromètre.
2. **Classification** : un petit CNN 1D quantifié (int8) analyse environ 4 s de signaux à 50 Hz, avant et après l'impact.
3. **Annulation** : après une chute, la montre vibre et sonne 15 s. Un appui SOS volontaire part immédiatement.
4. **Envoi** : message MQTT (QoS 1) avec identifiant unique, heure, type, batterie et dernière position connue. La position suit ensuite toutes les 10 s.
5. **Confirmation** : la montre affiche « Alerte reçue » seulement après l'accusé du serveur.

**Validation de l'objectif « > 90 % »** : mesurer la sensibilité **et** les fausses alarmes par jour, sur des personnes absentes de l'entraînement. Les données doivent venir du poignet, avec des chutes simulées sur matelas.

## Séquence : chute, envoi et accusé

```mermaid
sequenceDiagram
    participant P as Patient
    participant M as Montre
    participant S as Serveur MQTT
    participant R as Responsable
    P->>M: chute détectée
    M->>P: vibre, 15 s
    M->>M: sauvegarde en flash
    Note over P,M: Sans annulation
    M->>S: alerte (QoS 1)
    S->>R: alerte + proche
    S-->>M: accusé serveur
    M-->>P: Alerte reçue
    loop Pendant l'alerte
        M->>S: position / 10 s
    end
```

Sans accusé : le message reste en flash et est renvoyé.

## Autonomie de la batterie

Estimation de conception, **à vérifier par mesure**, avec 480 mAh utiles (80 % de 600 mAh) :

| Mode | Courant moyen supposé | Autonomie |
|---|---|---|
| Veille avec détection de chute | 8 mA | environ 60 h (2,5 jours) |
| Alerte active (GNSS + 4G) | 160 mA | environ 3 h |

La veille suppose le processeur endormi entre les lectures, le GNSS coupé et le modem en sommeil ou éteint. Un modem éteint retarde l'envoi de quelques secondes ou plus. Recharge conseillée chaque nuit, avertissement à 20 %.

## En l'absence de réseau

- L'alerte et les positions horodatées sont écrites en mémoire flash **avant** tout envoi.
- La montre réessaie à intervalles croissants (plafonnés à 30 s pendant une alerte) et tente en parallèle un SMS et le relais BLE par le téléphone.
- Un message n'est effacé qu'après l'accusé du serveur ; l'identifiant unique élimine les doublons.
- La sirène locale sonne et l'écran indique « Non transmise » pour que l'entourage appelle les secours.

> **Limite à annoncer** : le stockage évite la perte de données, mais ne garantit pas une alerte à temps sans aucune liaison. LoRa n'aiderait qu'avec une passerelle à portée ; il n'est pas retenu sur cette première version.

## Simulation (Wokwi)

| Montre réelle | Dans la simulation |
|---|---|
| BMI270 | MPU6050 |
| 4G | Wi-Fi Wokwi + MQTT ; interrupteur pour couper le réseau |
| GNSS | Position fixe à Sfax |
| Flash | File en mémoire vive, 30 messages |
| Accusé du serveur | Message renvoyé par le broker public |
| IA de détection | Seuils chute libre puis impact |

Le montage simulé comprend une carte ESP32-S3, un capteur MPU6050, un écran OLED, les boutons **SOS** et **Annuler**, un interrupteur réseau, une LED rouge avec sa résistance et un buzzer.

### Essais à réaliser

1. Appuyer sur **SOS**.
2. Simuler une chute : mettre les trois accélérations à 0 g, puis une à 3 g.
3. Couper le réseau, déclencher une alerte, puis rétablir le réseau.

## Démonstration vidéo

La vidéo [Ambulink.mp4](Ambulink.mp4) montre l'essai du bouton SOS, avec puis sans réseau. La simulation d'une chute n'y figure pas.

| 1. Veille | 2. Alerte reçue |
|---|---|
| ![Écran en veille, surveillance active](docs/images/01-veille.png) | ![Écran affichant Alerte reçue, LED et buzzer actifs](docs/images/02-alerte-recue.png) |
| « Veille – Surveillance active » | Après SOS : « Alerte reçue (accusé broker) », LED et buzzer actifs |

| 3. Sans réseau | 4. Retour en veille |
|---|---|
| ![Écran affichant Alerte non transmise](docs/images/03-non-transmise.png) | ![Retour à l'écran de veille](docs/images/04-retour-veille.png) |
| Réseau coupé puis SOS : « ALERTE – Non transmise » | Après **Annuler**, la surveillance reprend |

Déroulement :

1. La montre est en veille.
2. Un appui sur **SOS** déclenche l'alerte, confirmée par « Alerte reçue ».
3. **Annuler** arrête l'alerte et la montre revient en veille.
4. Le réseau est coupé avec l'interrupteur, puis **SOS** est pressé : l'écran affiche « Non transmise ».
5. Le réseau est rétabli : le message gardé en file est envoyé et l'écran affiche « Alerte reçue ».
6. **Annuler** ramène la montre en veille.

## Diagramme de classes

Classes du logiciel embarqué :

```mermaid
classDiagram
    class DetecteurChute {
        -float seuilImpact
        -TFLite modele
        +analyser() bool
    }
    class GestionnaireAlerte {
        -delaiAnnulation = 15 s
        +declencher(type)
        +annuler()
    }
    class Localisation {
        -dernierePosition
        +lirePosition()
    }
    class Alerte {
        -id
        -type
        -horodatage
        -position
        -batterie
        +serialiser()
    }
    class FileHorsLigne {
        -messages en flash
        +ajouter()
        +acquitter(id)
    }
    class Communication {
        -canal : MQTT, SMS, BLE
        +envoyer(alerte) bool
    }
    DetecteurChute "1..1" -- GestionnaireAlerte
    GestionnaireAlerte -- Localisation
    GestionnaireAlerte -- FileHorsLigne : enregistre dans
    Alerte "0..*" -- FileHorsLigne
    FileHorsLigne -- Communication
```

`GestionnaireAlerte` utilise le détecteur et la localisation ; `Communication` vide la file.
