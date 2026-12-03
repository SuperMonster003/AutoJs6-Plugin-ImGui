******

### Historique des versions

******

# v1.18.3

###### 2026/12/03

* `Amélioration` Réécriture des instructions affichées dans le Centre des plugins en cinq parties: prise en main, fonctionnalités principales, utilisation dans les scripts, prérequis et questions fréquentes
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

# v1.18.2

###### 2026/11/18

* `Amélioration` Icône du plugin redessinée en un motif monochrome sur fond transparent, bien lisible avec les thèmes clair et sombre

# v1.18.1

###### 2026/11/02

* `Correctif` session.on: un écouteur ready ajouté après le retour de createWindow n'était jamais appelé, car la fenêtre est en général prête avant. Il reçoit maintenant l'événement une fois
* `Correctif` session.once: l'écouteur ne recevait pas la session comme deuxième argument. Il reçoit maintenant (event, session), comme avec session.on

# v1.18.0

###### 2026/11/01

* `Fonctionnalité` setNextWindowFocus() et setNextWindowCollapsed(collapsed, condition) permettent à un script de donner le focus à une fenêtre de la session ou de la replier, pour le prochain begin ou withWindow. L'exemple multi-window a un bouton pour chacune
* `Correctif` dataTable: la fonction render d'une colonne était documentée mais jamais appelée. Elle dessine maintenant les cellules de cette colonne
* `Correctif` launchPrivileged: à partir d'Android 12, les touchers sur la zone de texte temporaire et le clavier n'arrivaient pas, et un toucher à l'extérieur ne fermait pas la zone. La couche est maintenant masquée tant que la zone est ouverte
* `Amélioration` imgui.d.ts décrit l'API avec précision: chaque membre a un commentaire avec ses unités et son thread, alert / confirm / singleChoice / multiChoice ont de vraies signatures, chaque événement de session a ses propres champs, et un nom d'option mal orthographié est une erreur en TypeScript. Les options title et background de toast, qui n'ont jamais rien fait, ont été retirées. Tous les exemples fournis passent tsc --strict

# v1.17.0

###### 2026/11/01

* `Fonctionnalité` Listes à sélection multiple: beginMultiSelect / endMultiSelect / setNextItemSelectionUserData / isItemToggledSelection sélectionnent plusieurs lignes avec un appui, Ctrl+appui, Shift+appui, Ctrl+A et Échap (MultiSelectFlags règle les options). imgui.selectionStorage() conserve les lignes sélectionnées pour vous. Cela fonctionne avec listClipper: une plage avec Shift peut couvrir 100000 lignes, même des lignes jamais dessinées. Un téléphone n'a pas de touches Ctrl ni Shift, c'est pourquoi l'exemple large-list affiche deux cases qui les maintiennent; docs/LIMITS.md explique le reste.
* `Fonctionnalité` Nouvel exemple multi-window et nouveau guide docs/MULTI-WINDOW.md: plusieurs panneaux dans une session, chacun avec sa position, sa flèche de repli et son bouton de fermeture, et la fenêtre touchée passe au premier plan. Une seule session (une Surface) peut exister à la fois, donc "plusieurs fenêtres" désigne toujours des fenêtres dans une session, pas plusieurs fenêtres flottantes.
* `Correctif` Fenêtres flottantes en mode TouchMode.Auto par défaut: un appui arrivait une hauteur de barre d'état plus bas que le doigt, si bien que les commandes proches du haut d'une fenêtre pouvaient ne pas réagir et que les barres de titre ne se déplaçaient pas

# v1.16.0

###### 2026/10/31

* `Fonctionnalité` session.capture(options) prend une image de la fenêtre et renvoie une image pour le module images, par exemple images.save(session.capture(), path). options.region choisit une partie de la fenêtre, en dp. Une fenêtre en mode privilégié ne peut être capturée qu'entre deux images, par exemple depuis setTimeout(fn, 0)
* `Fonctionnalité` createWindow({systemCjkFont: true}) affiche tous les caractères CJK de l'appareil, y compris les caractères rares comme 龘 absents de la police intégrée. Android dessine chaque caractère à sa première utilisation, ce qui ne demande presque pas de mémoire en plus; docs/LIMITS.md indique ce que couvre la police intégrée
* `Fonctionnalité` createWindow({pinchZoom: true}) permet de changer la taille du texte de 0.5 à 3 fois avec deux doigts; déplacer les deux doigts ensemble fait toujours défiler. Lisez l'échelle dans session.fontScale, réglez-la avec session.setFontScale(scale) et écoutez le nouvel événement fontScaleChanged. L'exemple widget-overview montre tout cela
* `Fonctionnalité` Saisie de texte en mode privilégié: toucher un inputText ouvre maintenant une petite zone de saisie d'AutoJs6 avec le clavier (cela demande l'autorisation de superposition pour AutoJs6). Le bouton OK, la touche de validation ou un toucher ailleurs insère le texte au curseur du champ; le texte déjà présent ne peut pas être modifié dans cette zone
* `Amélioration` Les fenêtres suivent maintenant les changements de taille d'affichage (densité) et de taille de police du système pendant l'exécution: le texte et les contrôles prennent la nouvelle taille, et la fenêtre garde sa taille en dp. configurationChanged a les nouveaux champs density, oldDensity, fontScale et oldFontScale. Une fenêtre plein écran de imgui.launch se ferme à la place (session.closeReason vaut "configuration-changed"), car Android recrée son Activity

# v1.15.0

###### 2026/10/30

* `Fonctionnalité` Requêtes clavier : isKeyDown / isKeyPressed / isKeyReleased / getKeyPressedAmount / getKeyName / isKeyChordPressed, et raccourcis clavier avec shortcut et setNextItemShortcut. Les combinaisons s'écrivent ui.Mod.Ctrl | ui.Key.S. Les constantes Key couvrent désormais tout le clavier : A à Z, Digit0 à Digit9, F1 à F24, le pavé numérique, etc.
* `Fonctionnalité` Presse-papiers : getClipboardText / setClipboardText utilisent le même presse-papiers Android que getClip / setClip de l'hôte, tout comme Ctrl+C / Ctrl+V dans les champs de texte. Depuis Android 10, le système ne laisse lire le presse-papiers qu'à l'application qui a le focus de saisie ; docs/LIMITS.md explique l'effet sur les fenêtres flottantes
* `Fonctionnalité` Glisser-déposer : faites glisser un élément sur un autre avec beginDragDropSource / setDragDropPayload / beginDragDropTarget / acceptDragDropPayload et les fonctions withDragDropSource / withDragDropTarget (DragDropFlags règle les options). La charge utile peut être une chaîne, un nombre ou tout objet sérialisable en JSON, et les couleurs peuvent être glissées depuis les contrôles de couleur ; voir la nouvelle section de l'exemple widget-overview
* `Fonctionnalité` Dessin personnalisé : fonctions de tracé (pathLineTo / pathArcTo / pathBezierCubicCurveTo / pathStroke / pathFillConvex, etc.), pushClipRect / popClipRect sur les listes de dessin et les fenêtres, et nouvelles formes : addEllipse, addNgon, addQuad et leurs versions remplies, addBezierQuadratic, addRectFilledMultiColor, addConvexPolyFilled, addConcavePolyFilled, addImageQuad, addImageRounded ; voir l'exemple widget-overview
* `Fonctionnalité` Toucher simulé : addMousePosEvent(x, y) et addMouseButtonEvent(button, down) permettent à un script d'agir comme un doigt sur la fenêtre, par exemple pour tester une interface automatiquement. Les coordonnées sont des pixels de la trame, comme getMousePos, et non les dp de createWindow ; les applications sous la fenêtre ne sont pas touchées

# v1.14.0

###### 2026/10/30

* `Note` Changement de comportement: dans une fenêtre plein écran ouverte avec imgui.launch, la touche Retour ferme maintenant la fenêtre (session.closeReason vaut "back"). Pour la garder ouverte, appelez e.preventDefault() dans session.on("back", e). Les fenêtres flottantes (launchFloaty) ne changent pas
* `Fonctionnalité` Fenêtres d'outils de débogage: showMetricsWindow / showDebugLogWindow / showIdStackToolWindow / showStyleEditor / showAboutWindow / showUserGuide (alias ShowMetricsWindow, etc.) affichent les outils intégrés de Dear ImGui; avec imgui.bool(true), le bouton de fermeture les masque. L'exemple widget-overview a un nouveau menu Debug qui les ouvre
* `Fonctionnalité` Tri des tableaux: dans un tableau avec l'indicateur Sortable, toucher l'en-tête d'une colonne change le tri; tableGetSortSpecs() renvoie les colonnes et sens de tri (imgui.SortDirection), et specsDirty vaut true seulement dans l'image où ils changent. Le quatrième argument de tableSetupColumn est l'id utilisateur de la colonne. dataTable trie ses lignes avec sortable: true, et la fonction compare d'une colonne définit un ordre propre; voir l'exemple data-table-demo
* `Fonctionnalité` Contrôles de 2 à 4 valeurs: dragFloat2 / 3 / 4, dragInt2 / 3 / 4, sliderFloat2 / 3 / 4, sliderInt2 / 3 / 4, inputFloat2 / 3 / 4, inputInt2 / 3 / 4, ainsi que dragFloatRange2 / dragIntRange2 pour une plage minimum-maximum et sliderAngle pour un angle (stocké en radians, affiché en degrés). Les valeurs se passent sous forme de {value: [x, y, z]}, imgui.floats(...) ou du nouveau imgui.ints(...); voir la nouvelle section de l'exemple widget-overview
* `Amélioration` Avec createWindow({debug: true}), un rappel de rendu qui dure plus de 250 ms affiche un console.warn avec la durée et conseille de déplacer le travail lent (sleep, réseau, fichiers) vers threads.start, au plus une fois toutes les 10 secondes; docs/THREADING.md explique comment

# v1.13.0

###### 2026/10/30

* `Note` Changement de comportement: pour économiser la batterie, une fenêtre ne dessine plus que 10 images par seconde après 3 secondes sans toucher ni touche, et cesse de dessiner quand l'écran est éteint ou verrouillé; le toucher suivant rétablit aussitôt la fréquence complète. Si la fenêtre affiche une animation ou des données qui changent sans saisie (minuteur, graphique, barre de progression), passez idleFps: 0 à createWindow ou appelez session.setIdleFps(0) pour garder la fréquence complète
* `Fonctionnalité` ui.listClipper(itemCount, options, callback) (alias ListClipper) ne dessine que les lignes visibles, si bien qu'une liste de 100000 lignes défile de façon fluide; voir le nouvel exemple large-list
* `Fonctionnalité` Contrôle de la fréquence d'image: options idleFps / idleDelay de createWindow, session.setFps / setIdleFps / getFps, événements de session idle / active et champs idle / paused
* `Fonctionnalité` texture.update(source) remplace l'image d'une texture et conserve son identifiant, donc les appels à image qui l'affichent restent inchangés; texture.width / height suivent la nouvelle taille. Voir le nouvel exemple texture-refresh, qui rafraîchit un aperçu deux fois par seconde
* `Fonctionnalité` createTexture et texture.update acceptent aussi un ArrayBuffer ou un tableau typé (comme Uint8Array) contenant des données PNG ou JPEG
* `Fonctionnalité` statsOverlay affiche le temps de travail de chaque image (le temps de dessin, sans l'attente de l'écran) et snapshot() le renvoie sous le nom workTime
* `Amélioration` docs/FRAME-LOOP.md explique les fréquences d'image et l'économie d'énergie, et docs/LIMITS.md les limites de listClipper

# v1.12.0

###### 2026/10/29

* `Note` Changement incompatible: les positions et tailles de la fenêtre sont désormais partout en dp. Les x / y de createWindow, les x / y / width / height / displayWidth / displayHeight de Session, setPosition / setSize, les données des événements et les x / y des boutons flottants étaient en px; les coordonnées dans une frame restent en px. La mise à jour des scripts est décrite dans docs/MIGRATION-1.12.md
* `Note` Changement incompatible: un argument incorrect (mauvais type, NaN, nombre sous forme de chaîne ou valeur hors limites) lève désormais une TypeError ou une RangeError qui nomme la méthode et l'argument, par exemple `imgui.sliderFloat: argument "max" must be a finite number`, au lieu d'être converti ou borné en silence; les options de fenêtre comme fps, alpha et fontSize sont vérifiées de la même façon
* `Note` Changement incompatible: les champs de Session et des boutons flottants sont en lecture seule (une affectation lève une exception en mode strict); utilisez les méthodes set. FloatingButton.setPosition ne prend plus d'argument source, et un nombre donné comme couleur de bouton flottant est lu comme toute autre couleur imgui (0xAABBGGRR, comme renvoyé par colorU32) et non plus comme une couleur Android ARGB
* `Note` Changement incompatible: les événements de session, les rappels des boutons flottants et les résultats des dialogues s'exécutent sur le thread du script, celui de la fonction de rendu, et non plus sur le thread UI d'Android; voir docs/THREADING.md
* `Fonctionnalité` imgui.dp() / imgui.px() (alias Dp / Px) convertissent entre dp et px, et imgui.density donne le nombre de px par dp
* `Fonctionnalité` Les couleurs acceptent partout un nombre compacté, [r, g, b, a], {r, g, b, a} ou "#rrggbbaa", y compris dans textColored / pushStyleColor / setStyleColor / colorButton / tableSetBgColor; les arguments séparés r, g, b, a fonctionnent toujours
* `Fonctionnalité` Exemple background-task: un thread de travail effectue une tâche longue pendant que la fenêtre continue de s'afficher, avec progression et annulation
* `Fonctionnalité` docs/THREADING.md explique sur quel thread s'exécute chaque rappel et comment effectuer un travail long en arrière-plan, et docs/MIGRATION-1.12.md liste les modifications de scripts nécessaires pour cette version
* `Correctif` Les rappels d'événements et des boutons flottants pouvaient s'exécuter en même temps que la fonction de rendu, et un appel à sleep dans ces rappels provoquait une erreur
* `Correctif` Session.theme ne changeait pas après imgui.setTheme
* `Correctif` Le déplacement de la fenêtre signalait l'événement moved avec la source api au lieu de drag
* `Amélioration` Les exemples utilisent ui.dp() au lieu de multiplier par window.density
* `Amélioration` Les déclarations TypeScript indiquent l'unité et la plage autorisée de chaque taille, position et option, et marquent les champs de Session et des boutons flottants comme readonly
* `Amélioration` Chaque version GitHub inclut un fichier SHA256SUMS pour vérifier les APK téléchargés

# v1.11.0

###### 2026/10/29

* `Note` Les méthodes globales qui agissent sur la session de fenêtre active (setTouchable / setMoreTouch / setGlobalAlpha / setSecure / collapseWindow / expandWindow / addButtonEx / getComponent) lèvent désormais `imgui.<name>: no active session` quand aucune session n'est active; getComponent renvoyait auparavant null
* `Note` L'option de tracé offset est dépréciée; utilisez valuesOffset à la place (offset fonctionne toujours)
* `Fonctionnalité` Événement error des sessions de fenêtre: émis quand la fonction de rendu ou un rappel d'événement lève une exception, avec error, phase (render ou event) et frame; avec un écouteur error la session continue le rendu et le gestionnaire peut la fermer, sans écouteur elle se ferme avec render-error comme avant
* `Fonctionnalité` Option de fenêtre debug: active la récupération d'erreurs et le journal de débogage de Dear ImGui, signale par console.warn les erreurs d'utilisation comme un Begin / End non apparié et affiche les fenêtres Metrics et Debug Log
* `Fonctionnalité` Exemple error-handling montrant l'événement error, le mode debug et la recherche des erreurs courantes
* `Fonctionnalité` docs/ALIASES.md liste tous les alias PascalCase et leurs différences avec les signatures C++ de Dear ImGui
* `Correctif` Les options valuesOffset et stride de plotLines / plotHistogram n'avaient aucun effet
* `Amélioration` Les erreurs de la fonction de rendu ou d'un rappel d'événement sont affichées dans la console avec leur pile d'appels, et une même erreur répétée n'est affichée qu'une fois
* `Amélioration` Le README présente les alias comme "alias des API courantes", explique le modèle à session unique (une nouvelle session ferme la précédente) et l'usage des nouveaux membres, et indique le SDK cible 37

# v1.10.0

###### 2026/10/29

* `Note` Nécessite AutoJs6 6.8.0 ou version ultérieure (versionCode 5935 ou supérieur)
* `Correctif` Les paramètres du callback de rendu de createWindow / launchFloaty / launch / launchPrivileged étaient déclarés comme (session) dans les déclarations TypeScript; ils correspondent désormais à l'appel réel (ui, session) et le type RenderCallback est ajouté
* `Amélioration` Une fois activé, le plugin s'utilise directement via l'objet global imgui, enregistré par AutoJs6 qui charge le plugin au premier appel d'un membre, si bien que plugins.load n'est plus nécessaire; l'ancienne écriture plugins.load("io.github.supermonster003.autojs6.plugin.imgui") renvoie le même objet
* `Amélioration` Scripts d'exemple, instructions d'utilisation, README et déclarations TypeScript alignés sur l'usage de l'objet global; le fichier de déclarations n'étend plus plugins.load par des surcharges

# v1.9.4

###### 2026/10/05

* `Amélioration` Les icônes du centre de plugins utilisent les tailles, positions, images claires et sombres et fonds circulaires réglés dans Icon Studio, avec les sources et paramètres permettant de les reproduire
* `Amélioration` Les icônes des informations d'application Android utilisent les illustrations et les fonds clairs et sombres d'Icon Studio, en conservant les images transparentes du centre de plugins et les choix du lanceur

# v1.9.3

###### 2026/09/19

* `Correctif` Avertissements de lecture SDK XML v4 avec AGP 9.1 et contrôles d'alignement natif des APK déclenchés par erreur lors de l'assemblage des tests unitaires JVM, avec les plugins de compilation partagés 1.8.3
* `Amélioration` compileSdk et targetSdk passent à 37 (Android 17) ; le comportement du plugin ne dépend pas de la nouvelle cible

# v1.9.2

###### 2026/09/13

* `Correctif` Les informations de version et d'ABI du centre des plugins correspondent à l'APK installé
* `Correctif` Les dates de version utilisent un format anglais uniforme
* `Amélioration` Validation des versions, signatures et variantes complètes des APK avant la création des fichiers à télécharger

# v1.9.1

###### 2026/09/11

* `Amélioration` Vérification à la compilation de l'alignement des pages de 16 KB des bibliothèques natives 64 bits, avec contrôle du contrat manifest et rapports JSON

# v1.9.0

###### 2026/08/30

* `Fonctionnalité` Ajout du backend sélectionnable `launchPrivileged` / `WindowMode.Privileged`, avec politiques explicites `auto`, `shizuku` et `root` et diagnostics directs via `Session.getBackendInfo()`
* `Fonctionnalité` Ajout d'un adaptateur hôte uniquement par réflexion qui réutilise RootMode, `RootUtils` / `ProcessShell` et le UserService `WrappedShizuku` déjà autorisé par AutoJs6
* `Fonctionnalité` Ajout du protocole Binder Surface v2 authentifié : un processus privilégié UID 0/2000 conserve le calque SurfaceControl et ne transfère que sa Surface au moteur hôte complet existant
* `Fonctionnalité` Connexion du lecteur privilégié Type A/Type B `/dev/input` à la file d'entrée ImGui bornée, avec politique d'observation non exclusive et contrôle du rappel par `Passthrough`
* `Correctif` Sélection de la surcharge `IContentProvider.call` faisant autorité sur Android 29+, afin que le rendez-vous Provider externe API 31+ conserve la véritable authority du Broker
* `Correctif` Utilisation d'un Looper quittable dans l'enfant `app_process`, supprimant la fausse erreur `Main thread not allowed to quit` pendant un nettoyage réussi
* `Correctif` Protection de la liaison Broker par la permission plugin AutoJs6 et enregistrement unique de l'endpoint, en plus des contrôles UID, propriétaire, token en temps constant et mort Binder
* `Amélioration` Passage des capacités backend et de TypeScript au schema v2 : état Root/Shizuku hôte, transport Binder, frontière token 256 bits, emplacement du rendu et stratégie direct-input
* `Amélioration` Validation de la chaîne hôte AutoJs6 réelle sur API 28 avec Magisk root et API 31 avec Shizuku 13.5 : calques UID 0/2000, rendu de l'API JS existante, entrées Type A/Type B, captures et fermeture sans processus résiduel

# v1.8.0

###### 2026/08/30

* `Fonctionnalité` Ajout des options `moreTouch` pour fenêtres/boutons flottants et de `setMoreTouch` au niveau session/global, avec contrôle cohérent de `FLAG_SPLIT_TOUCH`
* `Fonctionnalité` Ajout de `BackendStatus` et `getBackendCapabilities`, avec états typés du backend de fenêtre, du split-touch, du processus privilégié, de l'entrée directe, de Docking et de Multi-Viewport
* `Fonctionnalité` Réalisation d'une tranche verticale expérimentale dans un `app_process` indépendant: couche SurfaceControl → Surface → EGL ES 3 → Dear ImGui, pilotée par un protocole socket local authentifié par jeton 256 bits
* `Fonctionnalité` Implémentation du décodage `/dev/input` sur 16/24 octets, du suivi multitactile Type A/Type B, de la rotation des coordonnées et d'une file bornée consommée au début de l'image
* `Correctif` Les indicateurs split-touch Activity/overlay sont modifiables à l'exécution; la fermeture restaure les indicateurs d'origine de l'hôte et synchronise les boutons existants
* `Correctif` Le protocole privilégié rejette magic/version invalides, charges tronquées ou surdimensionnées et clients non authentifiés, puis nettoie entrée, EGL, SurfaceControl et processus
* `Amélioration` Validation sur appareil root API 28 des images socket UID 2000 → UID 0, de la couche ImGui indépendante et des événements down/move/up de `/dev/input/event6`; trois tests connectés passent aussi sur API 28 et 35
* `Amélioration` Ajout des dossiers d'architecture du backend privilégié et Docking/Multi-Viewport, de tests protocole/evdev et de garde-fous de build; P6 reste explicitement expérimental

# v1.7.0

###### 2026/08/30

* `Fonctionnalité` Publication d'un `types/imgui.d.ts` complet couvrant les 214 API appelables, 36 groupes de constantes, sessions, composants, DrawList et points d'entrée globaux/plugin/module, protégé par un test TypeScript strict
* `Fonctionnalité` Extension de la bibliothèque à cinq exemples directement exécutables : vue d'ensemble des widgets, panneau de paramètres, HUD de journaux, démo de table et galerie de thèmes
* `Fonctionnalité` Ajout d'un test Android instrumenté sur une vraie Surface couvrant initialisation, construction de trame, contrôles, rendu, référence sémantique PixelCopy et arrêt
* `Fonctionnalité` Ajout de la vérification PR GitHub Actions et de l'automatisation des versions `v*` signées, avec contrôle de signature et publication des APK
* `Fonctionnalité` Ajout d'un instantané Dear ImGui vérifié par sommes de contrôle et d'un outil de mise à jour sûr par tag/commit immuable, avec vérification d'archive, dry-run et extraction en liste blanche
* `Correctif` Les événements tactiles, IME, clavier et molette passent désormais par une file FIFO non bloquante et bornée consommée au début de la trame; son remplacement au cycle de vie empêche les événements retardés d'atteindre une nouvelle session native
* `Correctif` La planification des trames compense désormais des échéances absolues, réduisant la dérive cumulative du travail et des délais et se réinitialisant après une trame tardive ou réduite
* `Amélioration` Publication et application de `Limits` : 64 Kio de texte, 512 éléments de sélection et 2 048 événements en file, avec décision de configuration et justification de sécurité documentées
* `Amélioration` Extension de la vérification de build aux API, alias, constantes, déclarations TypeScript, exemples, invariants de file d'entrée et hachages de toutes les sources amont vendored

# v1.6.0

###### 2026/08/30

* `Fonctionnalité` Ajout des références légères `imgui.ref(value)` et `{ value: ... }` à tous les contrôles avec état, tout en conservant les anciens assistants de tableaux Java
* `Fonctionnalité` Ajout de `logWindow` gérée par la session et de notifications `toast` empilées et temporisées, avec couleurs par niveau, export et nettoyage déterministe
* `Fonctionnalité` Ajout des boîtes de dialogue Promise `alert`, `confirm`, `singleChoice` et `multiChoice`, présentées dans une file modale
* `Fonctionnalité` Ajout de `statsOverlay` coloré par seuil et de `dataTable` sélectionnable avec lignes stables, opérations CRUD, barre d’outils et rendu personnalisé
* `Fonctionnalité` Ajout de l’exemple complet `widget-overview` avec `listExamples`, `getExampleSource`, `runExample` et des métadonnées de découverte pour l’hôte
* `Correctif` Les promesses de dialogue en attente produisent désormais des valeurs d’annulation déterministes et tous les composants de haut niveau sont libérés à la fermeture de leur session
* `Correctif` La lecture du code source des exemples est limitée à la liste blanche du contrat et rejette la traversée de chemins
* `Correctif` La récupération tardive du Surface est désormais sérialisée avec les callbacks du holder Android, évitant une double initialisation native sur les appareils plus lents
* `Amélioration` Ajout de `LogLevel` et `ToastPosition`, portant l’inventaire à 35 groupes de constantes, ainsi que d’alias PascalCase et d’une vérification de source étendue
* `Amélioration` Validation du rendu de haut niveau, de l’exécution de l’exemple public, de la sémantique des résultats et du nettoyage sur un appareil OpenGL ES 3.2 physique

# v1.5.0

###### 2026/08/30

* `Fonctionnalité` Ajout de `TouchMode.Touchable` / `Passthrough` / `Auto` ; le mode Auto crée des relais tactiles transparents par fenêtre ImGui afin que les zones vides atteignent l’application située dessous
* `Fonctionnalité` Ajout de `collapse` / `expand`, d’une mini-bulle à faible FPS, de `addButtonEx` déplaçables indépendants et du contrôle dynamique de l’opacité et de `FLAG_SECURE`
* `Fonctionnalité` Ajout du mode Activity plein écran `imgui.launch` et du mode superposition explicite `launchFloaty` ; un rendu prend en charge plusieurs racines `begin` / `withWindow`
* `Fonctionnalité` Ajout du suivi adaptatif de l’écran, du redimensionnement externe `AlwaysAutoResize`, de la persistance `iniPath` facultative et des événements de session
* `Correctif` La destruction du Surface le détache désormais puis le rattache sans perdre le contexte EGL/ImGui ni les identifiants de texture gérés
* `Correctif` Le passage automatique emploie uniquement les API Android publiques et limite les relais tactiles à 64 racines interactives
* `Amélioration` Extension de l’interface JNI de 186 à 190 liaisons et de la vérification des sources à la façade de session P3
* `Amélioration` Les indicateurs Activity, l’interface système, les superpositions, les relais tactiles et les boutons flottants sont restaurés ou nettoyés de façon déterministe à la fermeture
* `Amélioration` Déclaration de l’exigence matérielle OpenGL ES 3.0 dans le manifeste APK et la documentation d’installation

# v1.4.0

###### 2026/08/30

* `Fonctionnalité` Ajout de `createTexture` géré par la session pour les chemins, données encodées `byte[]` / `ByteBuffer`, `Bitmap` Android, flux et objets `Image` AutoJs6
* `Fonctionnalité` Ajout de `image` / `imageButton` avec taille naturelle et conservation des proportions, plages UV, teinte et couleur d’arrière-plan
* `Fonctionnalité` Connexion directe des résultats AutoJs6 `images.read` et des captures d’écran à la création de textures, sans recycler les images appartenant à l’appelant
* `Fonctionnalité` Ajout des couches DrawList de fenêtre, premier plan et arrière-plan avec primitives de ligne, rectangle, cercle, triangle, texte, polyligne, Bézier cubique et image
* `Correctif` Le téléversement des Bitmap respecte maintenant le pas de ligne et annule l’Alpha prémultiplié d’Android, évitant les franges sombres sur les couleurs translucides
* `Correctif` La suppression d’une texture est différée jusqu’au rendu des données en attente ; les handles périmés, supprimés ou provenant d’une autre session sont rejetés en toute sécurité
* `Amélioration` Le nombre de liaisons JNI passe de 172 à 186 et la vérification des sources couvre désormais la façade des textures et de DrawList
* `Amélioration` Ajout de limites de 128 MiB pour les données encodées, 32 mégapixels et la taille maximale OpenGL, avec nettoyage automatique des textures restantes de la session

# v1.3.0

###### 2026/08/30

* `Fonctionnalité` Ajout de 11 thèmes complets via `Themes` / `setTheme(name)`, dont Pink, Blue, ModernDark, CyanDusk, OrangeDark, CrystalClear, VibrantNight et PurpleDream
* `Fonctionnalité` Ajout de `setStyleColor` persistant et de `setStyleProperties` groupé ; `createWindow` accepte désormais `theme`, `appearance`, `style` et des raccourcis pour arrondis, bordures et ombre
* `Fonctionnalité` Activation du canal de polices `AssetManager` avec un sous-ensemble CJK intégré d’environ 9 800 caractères pour les systèmes allégés sans Noto CJK
* `Fonctionnalité` Ajout de `Fonts`, `pushFont` / `popFont` / `withFont` et `createWindow.fonts` pour les polices assets/fichiers, les handles nommés et les tailles dynamiques de Dear ImGui 1.92
* `Fonctionnalité` Intégration d’un sous-ensemble de 38 glyphes Material Icons avec la table `Icons` et l’aide `icon(name, label)`
* `Correctif` Le changement de thème repart maintenant de façon déterministe du style de base mis à l’échelle selon la densité, tout en conservant la taille et l’échelle globales de police
* `Amélioration` Extension de l’interface JNI de 167 à 172 liaisons ; la vérification contrôle désormais l’inventaire thème/police et l’intégrité SHA-256 des deux polices
* `Amélioration` Les polices par défaut et supplémentaires fusionnent le secours CJK et les icônes, sans assemblage manuel d’atlas dans les scripts

# v1.2.0

###### 2026/08/30

* `Fonctionnalité` Intégration de l'IME système: le focus sur `inputText` / `inputTextMultiline` ouvre automatiquement le clavier avec texte de composition, texte validé et touches Retour arrière, Entrée et flèches
* `Fonctionnalité` Ajout de `setKeyboardFocusHere` pour qu'un script place activement le focus sur le prochain contrôle de saisie et le confie à l'IME
* `Fonctionnalité` Le défilement à deux doigts dispose désormais d'une inertie configurable via `fling` / `flingFriction` / `flingMinVelocity` / `flingMaxVelocity`
* `Fonctionnalité` Un appui long à un doigt peut émettre un clic droit; ajout de `beginPopupContextItem` / `beginPopupContextWindow` / `withContextItem` / `withContextWindow`
* `Correctif` L'annulation d'un déplacement, d'un défilement à deux doigts ou d'une transition d'appui long efface désormais le contrôle actif afin d'éviter les clics involontaires
* `Correctif` Le callback SurfaceHolder est enregistré avant la création du proxy IME afin qu'une surface déjà valide ne laisse pas la session de rendu non initialisée
* `Correctif` La demande de clavier est relancée lorsque la fenêtre flottante obtient le focus, au lieu d'être perdue avant qu'Android ne serve la vue IME
* `Correctif` La documentation de démarrage utilise désormais `plugins.load` par défaut et présente le montage automatique de l'hôte comme un réglage AutoJs6 facultatif
* `Amélioration` `verifyImGuiSource` vérifie maintenant la couverture des wrappers sur trois couches: JNI → connexion Java → façade JavaScript
* `Amélioration` La composition IME remplace la chaîne de préédition précédente, sans gestion du processus de candidats par le script

# v1.1.0

###### 2026/08/30

* `Fonctionnalité` Famille d'API de tableaux: `withTable` / `beginTable` / `tableNextRow` / `tableNextColumn` / `tableSetupColumn` / `tableSetupScrollFreeze` / `tableHeadersRow` / `tableSetBgColor`, avec bordures, rayures de lignes, lignes/colonnes figées et couleurs d'arrière-plan
* `Fonctionnalité` Popups et menus: `openPopup` / `withPopup` / `withPopupModal` / `closeCurrentPopup` / `isPopupOpen` / `withMenuBar` / `withMenu` / `menuItem`
* `Fonctionnalité` Infobulles: `setTooltip` / `setItemTooltip` / `withTooltip` / `withItemTooltip`
* `Fonctionnalité` Contrôle interrupteur `toggle` de style mobile, avec les alias `toggleSwitch` et `ToggleSwitch`
* `Fonctionnalité` Contrôles et éléments de texte supplémentaires: `separatorText` / `bullet` / `bulletText` / `labelText` / `textDisabled` / `arrowButton` / `invisibleButton` / `inputInt` / `inputFloat` / `inputTextMultiline` / `listBox` / `withListBox` / `colorPicker3` / `colorPicker4` / `colorButton` / `plotLines` / `plotHistogram` / `treeNodeEx` / `vSliderFloat` / `vSliderInt` / `withCombo`
* `Fonctionnalité` Piles de styles et API de structure: `pushStyleColor` / `popStyleColor` / `pushStyleVar` / `popStyleVar` / `setWindowFontScale` / `pushId` / `withId` / `withGroup` / `withDisabled` / `indent` / `unindent` / `alignTextToFramePadding`
* `Fonctionnalité` Famille de défilement: `getScrollX/Y` / `getScrollMaxX/Y` / `setScrollX/Y` / `setScrollHereX/Y`
* `Fonctionnalité` Requêtes d'état: `isItemActive` / `isItemEdited` / `isItemDeactivatedAfterEdit` / `isItemFocused` / `isWindowHovered` / `isWindowFocused` / `isWindowCollapsed` / `isMouseDown` / `isMouseClicked` / `isMouseDragging` / `getMousePos` / `getMouseDragDelta` / `calcTextSize` / `getFrameHeight` / `framerate`, entre autres
* `Fonctionnalité` Primitives d'entrée: `addInputCharacters` / `addKeyEvent` / `sendKey` / `addMouseWheel` / `wantTextInput`, qui posent le canal d'événements pour la future prise en charge de l'IME
* `Fonctionnalité` Le balayage vertical à deux doigts fait défiler le contenu de la fenêtre et se distingue automatiquement du déplacement de la fenêtre à un seul doigt
* `Fonctionnalité` Tables de constantes étendues à 24 groupes avec les nouveaux `ChildFlags` / `ComboFlags` / `PopupFlags` / `HoveredFlags` / `FocusedFlags` / `ColorEditFlags` / `TableFlags` / `TableColumnFlags` / `TableRowFlags` / `TableBgTarget` / `Col` / `StyleVar` / `Dir` / `Key` / `ButtonFlags`
* `Correctif` Correction d'une situation de concurrence entre le thread tactile et le thread de rendu sur le contexte natif; les requêtes d'interaction lisent désormais un instantané capturé en fin d'image
* `Correctif` Ajout des alias PascalCase manquants pour `WantCaptureMouse` et `StyleColorsDark` / `StyleColorsLight` / `StyleColorsClassic`
* `Amélioration` La documentation et les exemples décrivent désormais le mécanisme d'objet global résident dans l'hôte et ne suggèrent plus d'appeler `plugins.load`
* `Amélioration` Le code de version requis de l'hôte et la liste des ABI proviennent désormais de la source unique `ImGuiPluginContract` et sont analysés par le script de compilation
* `Amélioration` Chaque nouvelle API est livrée avec un alias PascalCase correspondant à son équivalent Dear ImGui

# v1.0.0

###### 2026/08/29

* `Fonctionnalité` Objet global `imgui` monté automatiquement dans les moteurs de script par l'hôte
* `Fonctionnalité` Fenêtres flottantes transparentes rendues par Dear ImGui 1.92.9 avec dimensions, fréquence d'image, polices et déplacement par zone vide configurables
* `Fonctionnalité` API en mode immédiat pour les fenêtres, la mise en page, le texte, les entrées, la sélection, les couleurs, la progression, les arbres, les onglets, les thèmes et la démonstration
* `Fonctionnalité` Références modifiables booléennes, entières, décimales, textuelles et colorimétriques pour les contrôles avec état
* `Fonctionnalité` Métadonnées du plugin, instructions d'utilisation, README et CHANGELOG localisés dans dix langues
* `Dépendance` Ajout de la Common Plugin API embarquée pour les métadonnées de découverte du plugin
* `Dépendance` Ajout de la bibliothèque standard Kotlin et de l'environnement d'exécution Parcelize version 2.2.21
* `Dépendance` Ajout d'Apache Commons Compress 1.28.0 et de XZ for Java 1.10 pour les outils de compilation
* `Dépendance` Ajout de JUnit version 4.13.2 pour les tests du contrat du plugin
