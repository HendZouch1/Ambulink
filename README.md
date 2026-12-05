# AmbuLink ING-04 – Conception de la montre d'alerte

Montre d'alerte autonome : un bouton SOS et une détection de chute (capteur + IA). **L'alerte est sauvegardée avant d'être envoyée**, puis effacée seulement après l'accusé de réception du serveur.

![Démonstration de la simulation Wokwi](docs/images/demo.gif)

▶️ Vidéo complète (46 s, avec le son) : [Ambulink.mp4](Ambulink.mp4)

🧭 Page interactive, 9 scénarios pas à pas : [Parcours d'une alerte](https://claude.ai/artifact/HE9s1w1oGUkNEjUAi5rLdx)

## Sommaire

- [Schéma général](#schéma-général)
- [Fonctionnement général](#fonctionnement-général)
- [Cas d'utilisation](#cas-dutilisation)
- [Composants](#composants)
- [Serveur et sécurité](#serveur-et-sécurité)
- [Parcours interactif d'une alerte](#parcours-interactif-dune-alerte)
- [Détection et envoi de l'alerte](#détection-et-envoi-de-lalerte)
- [Séquence : chute, envoi et accusé](#séquence--chute-envoi-et-accusé)
- [Autonomie de la batterie](#autonomie-de-la-batterie)
- [En l'absence de réseau](#en-labsence-de-réseau)
- [Simulation (Wokwi)](#simulation-wokwi)
- [Démonstration vidéo](#démonstration-vidéo)
- [Diagramme de classes](#diagramme-de-classes)

## Schéma général

**Schéma général** : ce qui entre dans la montre, ce qu'elle fait, et à qui elle envoie.

```mermaid
flowchart LR
    SOS["Bouton SOS"] --> M
    CAP["Capteur de mouvement"] --> M
    GPS["Position GPS"] --> M
    M["Montre<br/>décide et mémorise"] --> L["Écran, vibreur, buzzer"]
    M -- "4G (secours : SMS, BLE)" --> S["Serveur"]
    S -- "accusé de réception" --> M
    S --> R["Responsable"]
    S --> P["Proche"]
    S --> A["Ambulancier"]
```

## Fonctionnement général

```mermaid
flowchart TD
    V(["Veille"]) --> Q{"Que se passe-t-il ?"}
    Q -- "bouton SOS" --> E["Alerte : son et lumière"]
    Q -- "chute" --> C{"Annulée dans les 15 s ?"}
    C -- oui --> F(["Retour en veille"])
    C -- non --> E
    E --> G["Enregistrer le message"]
    G --> N{"Réseau disponible ?"}
    N -- non --> W["Garder et attendre"]
    W --> N
    N -- oui --> S["Envoyer"]
    S --> K{"Accusé reçu ?"}
    K -- non --> W
    K -- oui --> OK(["Alerte reçue"])
```

## Cas d'utilisation

```mermaid
flowchart LR
    PA["👤 Patient"]
    subgraph SYS["Système de la montre d'alerte"]
        U1(["Déclencher un SOS"])
        U2(["Détecter une chute"])
        U3(["Annuler une fausse chute"])
        U4(["Envoyer l'alerte"])
        U5(["Être informé de l'alerte"])
        U6(["Suivre la position"])
    end
    RE["👤 Responsable"]
    PR["👤 Proche"]
    AM["👤 Ambulancier"]
    PA --- U1
    PA --- U2
    PA --- U3
    U1 -. "«include»" .-> U4
    U3 -. "«extend»" .-> U2
    U4 -. "«extend» : sans annulation" .-> U2
    U5 --- RE
    U5 --- PR
    U5 --- AM
    U6 --- RE
    U6 --- AM
```

| Acteur | Ce qu'il fait |
|---|---|
| Patient | Porte la montre, déclenche un SOS ou annule une fausse chute |
| Responsable | Reçoit l'alerte et suit la position |
| Proche | Reçoit l'alerte |
| Ambulancier | Reçoit l'alerte et suit la position |


## Composants

La montre fonctionne en 4 blocs : des **entrées** qui captent, un **cerveau** qui décide, des **sorties** qui agissent et une **batterie** qui alimente le tout.

```mermaid
flowchart LR
    subgraph ENT["Entrées"]
        IMU["BMI270<br/>mouvement"]
        BTN["Boutons<br/>SOS et Annuler"]
        GPS["L76K<br/>position GPS"]
    end
    ESP["ESP32-S3<br/>le cerveau<br/>décide et mémorise"]
    subgraph SOR["Sorties"]
        ECR["Écran<br/>affiche l'état"]
        VIB["Vibreur et buzzer<br/>préviennent"]
        MOD["Modem 4G + SIM<br/>envoie l'alerte"]
    end
    BAT["Batterie 600 mAh<br/>chargeur, régulateur, jauge"]
    IMU -->|I2C| ESP
    BTN -->|GPIO| ESP
    GPS -->|UART| ESP
    ESP -->|I2C| ECR
    ESP -->|PWM| VIB
    ESP <-->|UART| MOD
    BAT -.->|énergie| ESP
    BAT -.->|énergie| MOD
```

Flèches pleines : informations. Pointillés : énergie. Le mot sur la flèche est le type de liaison.

| Composant | Rôle | Fonctionnement | Pourquoi ce choix |
|---|---|---|---|
| **ESP32-S3** | Cerveau de la montre | Dort, se réveille sur un mouvement ou un bouton, garde l'alerte en mémoire flash | Fait tourner l'IA (TensorFlow Lite Micro), Bluetooth intégré |
| **BMI270** | Détecter une chute | Accéléromètre : chute puis choc ; gyroscope : rotation du bras | Très économe, conçu pour les montres |
| **GPS L76K** | Donner la position | Capte plusieurs systèmes de satellites ; allumé seulement pendant une alerte | Petit et précis |
| **Modem 4G A7670E + SIM** | Envoyer l'alerte | Reçoit des ordres en texte (commandes AT) ; 2G ou SMS en secours | Montre autonome, sans téléphone |
| **Boutons SOS et Annuler** | Demander de l'aide ou annuler | Un appui réveille l'ESP32 | Simples et sûrs |
| **Écran** | Afficher l'état | Partage les fils I2C avec le capteur | Petit et lisible |
| **Vibreur et buzzer** | Prévenir le patient et l'entourage | Commandés en PWM | Utiles même sans réseau |
| **Batterie, chargeur, régulateur, jauge** | Alimenter la montre | Le régulateur donne 3,3 V ; la jauge mesure la charge | Compromis entre taille et autonomie |

| Liaison | Explication simple |
|---|---|
| I2C | 2 fils partagés par plusieurs composants |
| UART | 2 fils entre deux composants (envoi et réception) |
| GPIO | 1 fil qui vaut 0 ou 1 |
| PWM | 1 fil qui s'allume et s'éteint très vite |

LoRa n'est pas retenu : il faut une passerelle proche, alors que la 4G couvre déjà les villes. Pour le prototype, des modules séparés suffisent ; une vraie montre demandera un circuit dédié.

### Photos des composants réels

| Composant | Photo |
|---|---|
| ESP32-S3 (carte de développement ESP32-S3-DevKitC-1) | <img src="docs/images/composants/esp32-s3.png" width="180"> |
| Modem 4G A7670E (carte LilyGO) | <img src="docs/images/composants/a7670e.png" width="160"> |
| Écran OLED | <img src="docs/images/composants/oled.png" width="160"> |
| Batteries Li-Po (exemples de tailles) | <img src="docs/images/composants/lipo.png" width="260"> |


## Serveur et sécurité

Le serveur reçoit l'alerte, la garde, confirme sa réception à la montre et prévient les personnes concernées.

```mermaid
flowchart LR
    W["Montre"] -->|"1. alerte (MQTT chiffré)"| B["Broker MQTT<br/>Mosquitto"]
    B -->|2. transmet| API["Programme serveur<br/>Node.js"]
    API -->|3. enregistre| DB[("Base de données<br/>PostgreSQL")]
    API -->|4. accusé| B
    B -->|4. accusé| W
    API -->|5. notification| FCM["Firebase"]
    FCM --> APP["Applications du responsable,<br/>du proche et de l'ambulancier"]
```

| Élément | Rôle | Fonctionnement |
|---|---|---|
| **Broker MQTT (Mosquitto)** | Bureau de poste | Reçoit les messages des montres et les distribue |
| **Programme serveur (Node.js)** | Cerveau du serveur | Vérifie, enregistre et renvoie l'accusé |
| **Base de données (PostgreSQL)** | Mémoire | Garde l'historique ; l'identifiant unique évite les doublons |
| **Firebase** | Messager | Envoie les notifications aux applications |

**Liaison montre → serveur** : la montre écrit dans `ambulink/montre/<id>/alerte` et `.../position`, le serveur répond dans `.../accuse`. Sans accusé, la montre garde le message et le renvoie.

**Sécurité** (les alertes et positions sont des données de santé) :
- **Chiffrement TLS** : personne ne peut lire les messages en chemin.
- **Identifiant et mot de passe par montre** : une fausse montre est refusée.
- **Droits par sujet** : une montre n'écrit que dans ses propres sujets.
- **Comptes utilisateurs** : seules les personnes autorisées voient les alertes.
- **Respect de la loi tunisienne** sur les données personnelles, à vérifier avec AmbuLink.

## Parcours interactif d'une alerte

Cette page relie les deux parties précédentes : la **montre** et ses composants, puis le **serveur** (broker MQTT, programme Node.js, PostgreSQL, Firebase, applications). On avance étape par étape et on voit le message circuler.

[![Aperçu de la page Parcours d'une alerte](docs/images/parcours.png)](https://claude.ai/artifact/HE9s1w1oGUkNEjUAi5rLdx)

▶️ **Ouvrir la page** : [https://claude.ai/artifact/HE9s1w1oGUkNEjUAi5rLdx](https://claude.ai/artifact/HE9s1w1oGUkNEjUAi5rLdx) (copie locale : [docs/parcours/index.html](docs/parcours/index.html), à télécharger et ouvrir dans un navigateur)

| Groupe | Scénario | Ce qu'il montre |
|---|---|---|
| Cas normaux | 1. Chute détectée, réseau disponible | Le chemin complet, de la chute jusqu'aux applications |
| | 2. Fausse alerte annulée | Annuler dans les 15 s : rien n'est envoyé |
| | 3. Bouton SOS | Envoi immédiat, sans délai d'annulation |
| Sans réseau | 4. Réseau coupé puis rétabli | Le message attend en flash, puis part |
| | 5. Pas de 4G : SMS de secours | Plan B par SMS, doublon ignoré ensuite |
| Pannes | 6. Accusé de réception perdu | Renvoi avec le même identifiant |
| | 7. Batterie faible | Avertissement à 20 % au patient et au proche |
| | 8. Redémarrage pendant une alerte | La flash garde le message |
| Après l'alerte | 9. Prise en charge et fin | « Secours en route », puis retour en veille |

Les scénarios 5, 7 et 9 sont des **propositions** à confirmer avec AmbuLink. Le relais BLE par le téléphone n'y est pas montré. Les photos sont celles des composants réels ; la montre est dessinée.

## Détection et envoi de l'alerte

1. **Déclenchement** : appui de 2 s sur le bouton SOS, ou seuil de chute libre ou d'impact détecté sur l'accéléromètre.
2. **Classification** : un petit CNN 1D quantifié (int8) analyse environ 4 s de signaux à 50 Hz, avant et après l'impact.
3. **Annulation** : après une chute, la montre vibre et sonne 15 s. Un appui SOS volontaire part immédiatement.
4. **Envoi** : message MQTT (QoS 1) avec identifiant unique, heure, type, batterie et dernière position connue. La position suit ensuite toutes les 10 s.
5. **Confirmation** : la montre affiche « Alerte reçue » seulement après l'accusé du serveur.

**Validation de l'objectif « > 90 % »** : mesurer la sensibilité **et** les fausses alarmes par jour, sur des personnes absentes de l'entraînement. Les données doivent venir du poignet, avec des chutes simulées sur matelas.

## Séquence : chute, envoi et accusé

Ce diagramme se lit de haut en bas.

```mermaid
sequenceDiagram
    autonumber
    actor P as Patient
    participant M as Montre
    participant S as Serveur
    actor R as Responsable
    M->>M: détecte une chute
    M->>P: vibre et sonne (15 s)
    alt Le patient annule
        P->>M: appui sur Annuler
        M->>M: retour en veille
    else Pas d'annulation
        M->>M: enregistre l'alerte
        loop Tant que l'accusé n'est pas reçu
            M->>S: envoie l'alerte
        end
        S-->>M: accusé de réception
        S->>R: informe
        M-->>P: affiche « Alerte reçue »
    end
```

Après l'alerte, la montre envoie la position toutes les 10 s.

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

### Composants de la simulation

| Composant Wokwi | Rôle dans la simulation | Remplace | Photo |
|---|---|---|---|
| ESP32-S3 DevKitC-1 | Cerveau | ESP32-S3 | <img src="docs/images/simulation/esp32-s3.png" width="70"> |
| MPU6050 | Mouvement (curseurs pour simuler une chute) | BMI270 | <img src="docs/images/simulation/mpu6050.png" width="120"> |
| Écran OLED SSD1306 | Affiche l'état | Écran | <img src="docs/images/simulation/oled.png" width="120"> |
| Bouton rouge | SOS | Bouton SOS | <img src="docs/images/simulation/bouton-sos.png" width="120"> |
| Bouton noir | Annuler | Bouton Annuler | <img src="docs/images/simulation/bouton-annuler.png" width="120"> |
| Interrupteur à glissière | Couper ou rétablir le réseau | Absence de 4G | <img src="docs/images/simulation/interrupteur.png" width="60"> |
| LED rouge + résistance 220 Ω | Signal visuel d'alerte | Vibreur | <img src="docs/images/simulation/led.png" width="90"> |
| Buzzer | Signal sonore | Buzzer | <img src="docs/images/simulation/buzzer.png" width="120"> |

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

Chaque boîte est une partie du programme prévu, avec ses données (-) et ses actions (+).

```mermaid
classDiagram
    direction TB
    class GestionnaireAlerte {
        -int delaiAnnulation
        +declencher(type)
        +annuler()
    }
    class DetecteurChute {
        -float seuilImpact
        +analyser() bool
    }
    class Localisation {
        -String dernierePosition
        +lirePosition() String
    }
    class FileHorsLigne {
        +ajouter(alerte)
        +acquitter(id)
    }
    class Alerte {
        -String id
        -String type
        -String horodatage
        -String position
        -int batterie
        +serialiser() String
    }
    class Communication {
        -String canal
        +envoyer(alerte) bool
    }
    GestionnaireAlerte --> DetecteurChute : consulte
    GestionnaireAlerte --> Localisation : demande la position
    GestionnaireAlerte --> FileHorsLigne : enregistre dans
    FileHorsLigne "1" o-- "0..*" Alerte : contient
    Communication --> FileHorsLigne : lit et acquitte
```

