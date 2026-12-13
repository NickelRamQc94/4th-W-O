# ImmerSound — audit mathématique et technique v0.1

> **Périmètre.** Relecture du noyau ImmerSound/NIPURA/RATCE à partir des deux dossiers présents dans le dépôt. Les calculs ci-dessous sont des vérifications de modèles idéalisés, pas des mesures du fauteuil ni des limites d’exposition. Aucun résultat ne valide une stimulation humaine.

## Résultat en bref

Le noyau réalisable du projet est une **régie d’événements audio synchronisée avec une sortie haptique instrumentée**. La partie la plus solide mathématiquement est l’identification d’un système linéaire par sa matrice de transfert mesurée, puis une inversion régularisée. Les idées de diffusion radio, contrôle adaptatif, voies sensorielles additionnelles et effets physiologiques demandent encore des contraintes et des données absentes du dépôt.

Trois catégories doivent rester distinctes dans tous les futurs documents :

- **Calcul vérifié** : découle des équations et paramètres écrits ici.
- **Modèle idéal** : résultat juste sous hypothèses explicites, pas nécessairement prédictif d’un matériel réel.
- **Hypothèse perceptive ou de sécurité** : non tranchable sans sources adaptées, mesures ou étude encadrée.

## 1. Modèle de base du RATCE

À une fréquence `f`, on peut commencer par le modèle entrée-sortie :

\[
\mathbf y(f)=\mathbf H(f)\mathbf u(f)+\mathbf n(f)
\]

où `u` est la commande des actionneurs, `y` la réponse instrumentée, `H` la matrice de transfert du montage précis et `n` le bruit/les perturbations. `H` n’est pas une constante du fauteuil : elle dépend notamment du montage, de la charge, de la précharge, de la posture, du capteur et de la température. Elle doit être mesurée pour chaque configuration pertinente.

Une formulation correcte du problème inverse régularisé est :

\[
\min_{\mathbf u}\;\|\mathbf W(\mathbf H\mathbf u-\mathbf r)\|_2^2
+\lambda^2\|\mathbf L\mathbf u\|_2^2.
\]

Les équations normales sont :

\[
(\mathbf H^*\mathbf W^*\mathbf W\mathbf H+\lambda^2\mathbf L^*\mathbf L)\mathbf u
=\mathbf H^*\mathbf W^*\mathbf W\mathbf r.
\]

Pour `λ > 0`, la solution est unique si et seulement si

\[
\ker(\mathbf W\mathbf H)\cap\ker(\mathbf L)=\{0\}.
\]

Avec `L = I`, la pénalité rend le problème unique. Avec un opérateur de différence ou une pénalité singulière, il faut vérifier le noyau commun. En pratique, résoudre le système ou employer une factorisation stable; ne pas calculer explicitement l’inverse de la matrice normale, qui peut aggraver le conditionnement.

**Important :** la régularisation limite certaines commandes, mais ne garantit ni une limite mécanique, ni une température, ni une exposition sûre. Les contraintes matérielles doivent être représentées séparément et rester protégées par des limites indépendantes du contrôleur artistique.

### Cas SVD utile comme référence

Si `L = I` et que `H` est décomposée en valeurs singulières `σᵢ`, le gain de reconstruction par mode est

\[
g_i=\frac{\sigma_i}{\sigma_i^2+\lambda^2}.
\]

Il vérifie `gᵢ ≤ 1/(2λ)` pour `λ > 0`. Cette borne s’applique à ce cas normalisé précis. Elle ne constitue pas une garantie de sécurité : son unité dépend de l’échelle de `H`, du choix de `W`, de `L` et de la normalisation de `r`.

Le dépôt emploie parfois `λ‖u‖²` et parfois `λ²‖Lu‖²`. À échelle identique et avec `L = I`, les coefficients correspondants sont liés par `λ_nouveau = √λ_ancien`. Les valeurs de `λ` ne sont donc pas comparables avant d’avoir fixé la convention et les unités.

### Correction de l’argument GSVD dans les notes

Une note de la Ronde 4 affirme que la borne obtenue mode par mode avec la GSVD est directement une borne d’amplification euclidienne, indépendante du système. Cette conclusion est trop forte. Dans une écriture normalisée `A = U C X⁻¹`, `L = V S X⁻¹`, les coefficients filtrés dans les coordonnées généralisées sont `gᵢ = αᵢ/(αᵢ² + λ²βᵢ²)`. Mais la commande physique contient le facteur de changement de base `X` : l’opérateur complet est de la forme `X diag(gᵢ) U*`. Sa norme dépend donc aussi de `X`, et le choix d’échelle de `A`, `L` et `λ` compte.

Même dans le calcul scalaire normalisé avec `α² + β² = 1`, le maximum écrit dans cette note n’est pas `1/(2λ)` pour tous les `λ`. Pour `0 < λ < 1/√2`, il vaut `1/(2λ√(1-λ²))`; pour `λ ≥ 1/√2`, le maximum sur `0 ≤ α ≤ 1` vaut `1`. Il faut donc retirer l’affirmation d’une borne GSVD universelle et calculer la norme du système réellement normalisé avant d’en tirer une conclusion.

## 2. Recalculs indépendants des nombres du dossier

### Cinématique d’un déplacement sinusoïdal

Pour `x(t) = x₀ sin(2πft)`, les amplitudes de vitesse et d’accélération sont `v₀ = 2π f x₀` et `a₀ = (2π f)² x₀`. Pour `x₀ = 0,1 mm` :

| Fréquence | Vitesse de crête | Accélération de crête | En unités de g |
|---:|---:|---:|---:|
| 4 Hz | 0,002513 m/s | 0,06317 m/s² | 0,00644 g |
| 8 Hz | 0,005027 m/s | 0,25266 m/s² | 0,0258 g |
| 30,002103 Hz | 0,018851 m/s | 3,55356 m/s² | 0,362 g |
| 250 Hz | 0,15708 m/s | 246,74 m/s² | 25,16 g |

Ces chiffres sont cohérents avec les notes du dépôt. Ils montrent pourquoi une même course ne peut pas être appliquée uniformément à toutes les fréquences. Ils ne permettent pas de conclure qu’un actionneur réel peut produire cette course, ni que cette accélération est acceptable sur une personne.

La course théorique nécessaire pour obtenir `0,3 m/s²` vaut environ `0,475 mm` à 4 Hz et `0,119 mm` à 8 Hz. Ce sont des valeurs cinématiques, non des consignes d’essai humain.

### Délai de propagation acoustique

Pour une vitesse du son supposée de `343,4 m/s` à proximité de 20 °C, `τ = d/c` donne environ 8,74 ms à 3 m, 17,47 ms à 6 m, 34,94 ms à 12 m et 43,68 ms à 15 m. L’ordre de grandeur des notes est correct; l’arrondi varie avec la température et la distance.

Ce délai est celui de propagation dans l’air, pas celui du DSP, de l’actionneur, du capteur ou de la perception. Il faut mesurer la chaîne complète par voie. La relation utile est `t_arrivée = t_commande + τ_chaîne + τ_propagation`, chaque terme étant défini sans double comptage.

### Exemple de couche intermédiaire — résultat conditionnel

En reprenant exactement le modèle des notes (`Z₁ = Z₃ = 4,5×10⁷`, `Z₂ = 2400`, épaisseur `d = 10 mm`, vitesse `c₂ = 80 m/s`, incidence normale, impédances réelles), la transmission d’une interface est

\[
T_{12}=\frac{4Z_1Z_2}{(Z_1+Z_2)^2}=2,1331\times10^{-4}.
\]

Le produit naïf des deux interfaces vaut `4,5501×10⁻⁸`, soit `−73,42 dB`. Avec la matrice de transfert idéale de la couche, le calcul donne :

| Fréquence | Transmission TMM idéale | Écart au produit naïf |
|---:|---:|---:|
| 4 Hz | 1,1515×10⁻³ (−29,39 dB) | +44,03 dB |
| 60 Hz | 5,1274×10⁻⁶ (−52,90 dB) | +20,52 dB |

Les résultats numériques du dossier sont donc reproduits. Ils illustrent que les réflexions dans une couche peuvent invalider le produit naïf, mais ne prédisent pas à eux seuls un siège ou un corps réel : la mousse est viscoélastique, la précharge et les pertes comptent, et le modèle d’onde plane doit être vérifié. La mesure de `H(f)` reste nécessaire.

### Bruit de capteur — vérification avec hypothèses explicites

Avec une densité de bruit supposée blanche de `25 µg/√Hz`, la conversion vaut `2,452×10⁻⁴ m/s²/√Hz`. Sur une bande idéale de 500 Hz, le bruit RMS est `5,48×10⁻³ m/s²`. Pour un signal sinusoïdal exprimé en amplitude de crête, `0,079 m/s²` correspond à `0,0559 m/s² RMS`, donnant un rapport d’environ 10,2 (20,2 dB); `0,3 m/s²` crête donne environ 38,7 (31,8 dB). Les chiffres concordent sous ces hypothèses.

Ce calcul n’établit pas la performance réelle d’un capteur installé : bande équivalente de bruit, filtrage, intégration, montage, axes, bruit environnemental et valeur de bruit réellement spécifiée doivent être pris en compte.

## 3. Ce que les calculs ne démontrent pas

### Incertitude temps-fréquence et perception

La relation `σₜ σ_f ≥ 1/(4π)` est une borne mathématique sur la concentration temps-fréquence d’un signal, avec les définitions RMS usuelles. Elle ne fournit pas une « fenêtre de fusion » audio-tactile humaine. Les valeurs de fenêtre perceptive citées dans les notes doivent être reliées à une étude précise, à la tâche et au stimulus; sinon, les garder comme hypothèses à tester.

### Seuils sonores et sûreté

Les formulations du dossier qui associent un nombre en dB à « zéro risque », ou qui concluent qu’un niveau élevé est sûr parce que la source est orientée vers le plafond, ne sont pas valides. Une valeur en dB doit au minimum préciser la pondération, la durée, la position, le champ mesuré, l’instrument et l’incertitude. Une orientation ne garantit pas la dose reçue ni l’absence de réflexions. Aucune valeur isolée du dépôt ne doit servir de limite de conception ou d’autorisation d’exposition.

### Sensation corporelle et fréquences de référence

Une fréquence de sensibilité cutanée rapportée dans une expérience ne prouve pas une stimulation viscérale; une fréquence de mode mécanique n’est pas une fréquence « universelle » du corps. Les bandes 4–8 Hz, 30,002103 Hz et environ 250 Hz doivent rester respectivement des pistes biomécaniques, un repère de projet et une référence de sensibilité cutanée, chacune accompagnée de sources et de conditions avant toute conclusion.

### Marges de synchronisation

`2×RSS` ou `3×RSS` n’est pas une garantie générale de latence maximale. RSS suppose des erreurs indépendantes et un modèle probabiliste adéquat; gigue réseau, dérive d’horloge et pertes peuvent avoir des queues ou corrélations différentes. Une marge doit venir de mesures du chemin réel et d’un critère d’échec explicite, pas d’un multiplicateur présenté comme universel.

### Causalité et stabilité

Une inversion indépendante à chaque fréquence n’assure pas un filtre temps réel causal et stable. Le contrôleur final doit être synthétisé dans le domaine temporel, ou soumis à des contraintes fréquentielles/casualité explicites, puis testé avec retards, incertitude sur `H`, saturation et pertes de capteur. Un limiteur logiciel seul ne suffit pas à démontrer la sûreté d’une boucle.

## 4. Modèle système à préciser avant tout dimensionnement

La prochaine formalisation doit remplacer les noms conceptuels par des entrées mesurables :

1. **Portée du démonstrateur** : fauteuil individuel, studio ou zone de salle.
2. **Voies réellement retenues** : audio seul au début, puis haptique instrumentée; chaque voie supplémentaire a son propre risque et délai.
3. **Matériel et interfaces** : référence de transducteur, amplificateur, DSP, capteur, montage et charge d’essai.
4. **Données d’identification** : fréquences d’excitation, réponses complexes `Hᵢⱼ(f)`, cohérence, répétitions, bruit et conditions de charge.
5. **Contraintes d’ingénierie** : limites fabricant vérifiées, course/force/courant/température, surveillance indépendante et état de repli.
6. **Transport et radio** : séparer flux audio et liaison RF de contrôle/télémétrie. Impossible de choisir ou de calculer un budget radio sans bande autorisée, portée, antennes, nombre de nœuds, débit, latence et environnement RF.

Sans ces éléments, il est possible d’évaluer des équations et des exemples, mais pas de calculer honnêtement une matrice RATCE du fauteuil, un égaliseur corporel, un budget radio ou un profil d’exploitation.

## 5. Ordre de travail recommandé

- **A — Nettoyer le registre** : conserver les idées créatives, mais marquer chaque chiffre comme mesuré, sourcé, hypothétique ou abandonné. Retirer les affirmations de sécurité absolue.
- **B — Spécifier un essai logiciel** : format d’événement, chronologie, validation des paramètres, expiration de cue et repli audio seul.
- **C — Identifier une seule chaîne matérielle** : mesurer latence et réponse d’un système audio, puis d’un siège sur banc sans personne.
- **D — Ajuster le modèle** : publier `H(f)`, résidus, incertitudes, conditionnement et validité fréquentielle; choisir `W`, `L` et `λ` après normalisation.
- **E — Revue indépendante** : vérifier les sources physiologiques, les règles applicables et le protocole avant toute exposition humaine.

**Conclusion de l’audit :** les notes contiennent un vrai fil d’ingénierie — événement commun, mesure par voie, contrôle régularisé — mais plusieurs nombres ont été promus trop vite au rang de propriétés du corps ou de garanties. La prochaine avancée utile n’est pas une autre fréquence : c’est une scène reproductible, une chaîne mesurée et un registre qui rend les hypothèses falsifiables.
