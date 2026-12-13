# ImmerSound — cahier de conception v0.1

> **Statut :** proposition de conception, pas un appareil construit ni une validation scientifique. Ce document transforme les idées déjà présentes dans le dépôt en une première trajectoire de prototype mesurable.

## 1. L’idée centrale

ImmerSound vise à faire vivre un même événement de scène par plusieurs voies coordonnées : son dans l’espace, image/lumière et, si elle est activée et validée, vibration locale. Le produit à concevoir n’est donc pas une « fréquence magique », mais une **scène synchronisée, configurable et mesurée**.

Le système doit pouvoir répondre à quatre questions pour chaque cue : qu’est-ce qui est joué, où, quand, et comment sait-on que la sortie réelle est restée dans les limites prévues ? Une commande envoyée ne prouve ni qu’un transducteur a répondu comme prévu, ni qu’une personne a ressenti un effet particulier.

### Règles de vérité du projet

- **Mesuré ici** : résultat accompagné de l’appareil, du point de mesure, de la configuration et de l’incertitude.
- **Documenté** : affirmation avec une source vérifiable et ses conditions d’application.
- **Hypothèse** : idée à tester, jamais présentée comme une propriété universelle du corps ou d’une salle.
- **Créatif** : choix esthétique conservé pour l’identité du projet, sans prétention physiologique.

La fréquence de référence de 30,002103 Hz peut rester un identifiant ou un signal de test créatif. Elle ne doit pas être décrite comme une résonance universelle. Même prudence pour les bandes corporelles, les délais de fusion sensorielle et les gains d’immersion : ils dépendent du dispositif, de la personne, du niveau et du contexte.

## 2. Un prototype qui peut réellement commencer

### ImmerSound v0.1 : une scène, un siège, deux voies

Le premier démonstrateur devrait rester volontairement simple :

1. Un lecteur de scènes audio multicanal avec une chronologie commune.
2. Une sortie sonore mesurable dans une zone d’écoute définie.
3. Un seul siège instrumenté, avec un transducteur haptique commercial utilisé dans ses spécifications documentées.
4. Un contrôle indépendant qui peut couper la sortie et revenir à l’audio seul.
5. Un journal de lecture indiquant la commande, l’horodatage, la réponse mesurée, le profil utilisé et tout défaut.

La lumière peut être ajoutée comme troisième voie de scène, d’abord sans effet stroboscopique. Les voies thermiques, olfactives, photoacoustiques, ultrasonores, électrostatiques, les anneaux vortex et la stimulation tendineuse restent hors du prototype initial : elles exigent des études, des équipements et des évaluations de risques distincts. La biométrie n’est pas nécessaire au v0.1.

### Ce que v0.1 doit démontrer

- Une scène se lance dans le bon ordre et au bon endroit.
- Les délais audio et haptique sont mesurés de bout en bout, pas supposés.
- Une sortie manquante, tardive ou anormale déclenche un repli explicite plutôt qu’une compensation automatique non bornée.
- Le résultat est reproductible sur plusieurs lectures et les limites matérielles restent actives.

Le prototype ne prétend pas démontrer une « résonance thoracique », une réaction émotionnelle, une amélioration de l’immersion à niveau sonore réduit, ni un effet identique pour tout le public.

## 3. Architecture proposée : NIPURA comme régie d’événements

NIPURA peut être développé comme un orchestrateur logiciel à modules simples, sans imposer d’emblée une plateforme matérielle :

```text
Auteur de scène
    ↓
Event Engine → Horloge / ordonnanceur → Routeur de transduction
                                      ├─ Audio
                                      ├─ Haptique
                                      └─ Lumière (optionnelle)
    ↓                                          ↓
Journal / validation ← Mesures ← Adaptateurs matériels
                         ↑
                 Garde-fou indépendant
```

- **Auteur de scène** : décrit une séquence narrative et ses zones cibles.
- **Event Engine** : transforme cette séquence en événements datés et versionnés.
- **Horloge / ordonnanceur** : établit un temps de référence, estime la dérive des appareils et rejette les cues impossibles à exécuter à temps.
- **Routeur** : convertit un événement en commandes propres à chaque appareil. Les paramètres restent liés à un profil calibré, pas à une valeur arbitraire copiée d’une note.
- **Adaptateurs** : isolent les détails des interfaces audio, des contrôleurs haptiques et, plus tard, des systèmes d’éclairage ou de diffusion.
- **Mesure et journal** : distinguent la commande de la réponse physique et consignent les erreurs.
- **Garde-fou** : applique les limites matérielles indépendamment du moteur créatif, avec arrêt et repli audio seul.

### Format minimal d’un événement

Un événement devrait transporter au minimum :

```json
{
  "event_id": "impact-001",
  "scene_id": "demo-arena-v01",
  "start_ms": 12400,
  "duration_ms": 650,
  "targets": ["seat-01", "zone-audio-01"],
  "channels": {
    "audio": {"asset": "impact-stereo.wav", "profile": "audio-demo-v1"},
    "haptic": {"profile": "seat-calibration-v1"}
  },
  "fallback": "audio_only",
  "expires_ms": 300
}
```

`start_ms` est relatif au début de la scène. Les profils référencent des réglages calibrés et approuvés pour le matériel concret; le fichier de scène ne peut pas outrepasser les limites de l’appareil. Un cue expiré est abandonné ou joué selon sa politique de repli, jamais déclenché en retard sans décision explicite.

## 4. Son, diffusion et radio : séparer les deux problèmes

Dans le projet, « radio » peut désigner deux choses qu’il faut spécifier séparément :

1. **Diffusion du programme sonore** : le transport du contenu audio vers les zones ou appareils (liaison câblée, réseau audio ou autre système choisi selon le lieu).
2. **Liaison radiofréquence** : commandes, synchronisation ou télémétrie sans fil entre la régie et des appareils.

Le v0.1 devrait garder le chemin de commande et la synchronisation critiques sur une liaison filaire ou un environnement de test contrôlé. Une liaison RF peut ensuite être comparée en mesurant latence, gigue, pertes, portée et comportement en présence d’interférences. Le système doit avoir un état sûr si le lien disparaît : pas de répétition automatique d’une commande ancienne, pas d’augmentation de sortie, et retour à un comportement explicitement défini.

Le choix d’un protocole radio ou audio ne peut pas être sérieux sans connaître la portée, le nombre de sièges, le débit, la latence tolérée, les règles de fréquence applicables et le matériel disponible. Ces paramètres sont des décisions d’ingénierie à prendre après le prototype filaire, pas des suppositions à inscrire comme faits.

## 5. Sécurité et validation avant toute personne

Le dépôt contient des propositions et des chiffres de niveaux sonores, de vibration et de synchronisation qui ne doivent pas être repris comme des limites sûres sans source, méthode et contexte vérifiables. Un niveau en décibels doit préciser la pondération, la durée, le point de mesure et l’instrumentation. Une mesure sur le châssis n’est pas automatiquement la mesure à l’interface avec une personne.

Ordre de validation proposé :

1. **Simulation logicielle** : vérifier les horaires, les profils, les expirations et les replis sans activer de matériel.
2. **Banc sans personne** : caractériser le son et les vibrations avec des instruments adaptés, aux positions pertinentes, à des niveaux prudents et dans les limites fabricant.
3. **Essais de défaut** : débrancher un capteur, perdre la liaison, retarder un cue et simuler une lecture incohérente; vérifier l’arrêt ou le repli attendu.
4. **Revue de sécurité** : faire examiner les niveaux, l’exposition, le montage électrique/mécanique et les exigences locales par des personnes qualifiées.
5. **Étude avec participants, si elle est justifiée** : seulement avec consentement, protocole approprié, approbation requise et possibilité de retrait; ne pas collecter de données biométriques par défaut.

Les sorties haptiques ne doivent pas être pilotées par une boucle qui cherche à « rattraper » un ressenti. Tout réglage adaptatif éventuel est borné, journalisé et désactivable; les limites physiques et l’arrêt priment sur l’effet artistique.

## 6. Mesures de réussite

Le prototype est prêt à évoluer lorsque les critères suivants sont documentés et reproductibles :

| Axe | Mesure à rapporter | Décision associée |
|---|---|---|
| Synchronisation | Latence et gigue de chaque voie, mesurées de bout en bout | Ajuster l’ordonnanceur ou accepter un décalage intentionnel |
| Fiabilité | Cues perdus, en retard, doublés; comportement après coupure | Corriger le transport ou le repli |
| Réponse | Réponse acoustique et mécanique aux points instrumentés | Calibrer chaque profil par appareil et montage |
| Sécurité | Niveaux, durées, limites fabricant et incertitudes | Interdire une configuration non validée |
| Expérience | Préférence ou cohérence rapportée dans un protocole contrôlé | Garder les conclusions propres à l’essai, sans généralisation abusive |

Aucun KPI perceptif n’est « réussi » simplement parce qu’une fréquence ou une intensité apparaît dans un document. Les seuils doivent être définis avant l’essai et associés à une méthode de mesure.

## 7. Feuille de route

- **Étape A — cadrage** : inventorier le matériel réellement disponible, définir la scène de démonstration et écrire les profils autorisés.
- **Étape B — noyau logiciel** : créer le format de scène, le validateur et un lecteur simulé avec journal horodaté.
- **Étape C — banc filaire** : ajouter une sortie audio et un siège instrumenté; mesurer la chaîne et éprouver les replis.
- **Étape D — réseau / radio** : comparer les transports possibles sur des critères observés, puis choisir selon les contraintes du lieu.
- **Étape E — extension** : ajouter une voie ou une zone à la fois, seulement si le bénéfice est mesurable et le risque maîtrisé.

### À décider avant de choisir du matériel

- Le premier démonstrateur est-il un fauteuil individuel, une installation de studio ou une petite zone de public ?
- Par « radiophonique », vise-t-on la diffusion audio radio, les liaisons RF entre appareils, ou les deux ?
- Quel matériel audio, DSP, siège et capteurs est déjà disponible ?

**Conclusion :** le meilleur premier « miracle » est une régie de scène commune qui synchronise et mesure réellement le son et l’haptique, puis se replie proprement en cas de problème. C’est une base démontrable sur laquelle les concepts plus ambitieux pourront être testés sans confondre imagination, mesure et preuve.
