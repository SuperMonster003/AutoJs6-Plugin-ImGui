Le plugin ImGui apporte l'interface en mode immédiat Dear ImGui aux scripts AutoJs6: via l'objet global `imgui`, les scripts dessinent des widgets dans une fenêtre flottante, dans l'écran actuel d'AutoJs6 ou dans une couche plein écran. Il convient aux interfaces légères comme les panneaux de débogage, le réglage de paramètres et l'affichage d'état.

### Prise en main

1. Vérifiez que ce plugin est activé dans le Centre des plugins d'AutoJs6.
2. Exécutez `imgui.runExample("widget-overview")` dans un script pour ouvrir un exemple intégré; à la première ouverture d'une fenêtre flottante, accordez à AutoJs6 l'autorisation de fenêtre flottante demandée.
3. Écrivez vos propres fenêtres avec `imgui.createWindow` en vous inspirant des exemples ci-dessous.

### Fonctionnalités principales

- **Trois types de fenêtres**: une fenêtre flottante (`launchFloaty`), un dessin plein écran dans l'écran actuel d'AutoJs6 (`launch`) et une couche privilégiée lancée via Shizuku ou Root (`launchPrivileged`).
- **Widgets**: plus de 60 widgets comme les boutons, curseurs, champs de saisie et tableaux, ainsi que menus, popups et infobulles; des aides comme `withWindow` et `withTable` associent les appels de début et de fin.
- **Composants prêts à l'emploi**: une fenêtre de journal (`logWindow`), des toasts (`toast`), des boîtes de dialogue qui renvoient une Promise (`alert`, `confirm`, etc.), un panneau de fréquence d'images et un tableau de données.
- **Apparence**: thèmes intégrés (`Themes`) et préréglages d'apparence (`Appearance`); des polices TTF ou OTF peuvent être chargées, et les glyphes chinois simplifiés courants ainsi que les icônes Material sont intégrés.
- **Images et dessin**: `createTexture` affiche une image ou une capture d'écran comme texture, et les listes de dessin fournissent lignes, formes, texte et images.
- **Contrôle de session**: en cours d'exécution, changez le passage des touchers, la transparence et la protection contre les captures, réduisez en mini bulle flottante, enregistrez la disposition ou capturez la fenêtre en image.
- **Exemples intégrés**: 10 exemples exécutables; listez-les avec `imgui.listExamples()` et lisez leur source avec `imgui.getExampleSource(name)`.

### Utilisation dans les scripts

Le script suivant ouvre une fenêtre flottante avec un interrupteur, un curseur et un bouton. Le callback de rendu s'exécute à chaque image, les widgets sont redessinés à chaque image et les valeurs à conserver sont créées avec `imgui.ref`:

```js
let enabled = imgui.ref(true);
let volume = imgui.ref(0.5);

imgui.createWindow(function (ui, session) {
    ui.withWindow("Panel", null, ui.WindowFlags.NoCollapse, function () {
        ui.text("Dear ImGui " + ui.version());
        ui.toggle("Enabled", enabled);
        ui.sliderFloat("Volume", volume, 0, 1, "%.2f");
        if (ui.button("Close")) {
            session.close();
        }
    });
}, { width: 320, height: 220, theme: imgui.Themes.ModernDark });
```

Listez les exemples intégrés et ouvrez-en un (il se ferme après 3 secondes):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- Les tailles et positions des options de `createWindow` sont en dp, tandis que les coordonnées et tailles dans une image sont en px; convertissez avec `ui.dp()` et `ui.px()`.
- AutoJs6 n'exécute qu'une session à la fois, et une nouvelle session ferme l'ancienne; une session peut soumettre plusieurs fenêtres racines.
- `imgui` ne fonctionne que dans les scripts Rhino. Les scripts Node.js et Bun peuvent lancer avec `engines.execScript` un script Rhino qui ouvre la fenêtre et communiquer avec lui via `events.broadcast`.

### Prérequis

- Android 7.0 ou version ultérieure, AutoJs6 6.8.0 ou version ultérieure, et un appareil prenant en charge OpenGL ES 3.0.
- Les fenêtres flottantes nécessitent l'autorisation de fenêtre flottante d'AutoJs6; la couche privilégiée nécessite Shizuku ou Root configuré dans AutoJs6, sans autorisation de fenêtre flottante.

### Questions fréquentes

**Raisons pour lesquelles certains caractères s'affichent en `?`**

La police intégrée ne couvre que le chinois simplifié courant, les kana et la ponctuation CJK; les caractères propres au chinois traditionnel, les caractères rares et le coréen s'affichent donc en `?`. Passez `systemCjkFont: true` dans les options de `createWindow` pour que le système dessine les caractères manquants, ou chargez une police TTF ou OTF avec `fontPath`.

**Raisons pour lesquelles une fenêtre existante se ferme à l'ouverture d'une nouvelle**

AutoJs6 n'exécute qu'une session ImGui à la fois, et une nouvelle session ferme l'ancienne, y compris celles d'autres scripts. Pour plusieurs panneaux, soumettez plusieurs fenêtres racines avec `withWindow` dans le callback de rendu d'une même session.

L'API complète est décrite dans [Documentation AutoJs6 > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui); les autres informations se trouvent sur la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui).
