<div align="center">

# Purpurox

**Application LuaU monofichier pour Roblox — architecture modulaire, thèmes centralisés, documentation intégrée.**

<img src="https://img.shields.io/badge/LANGAGE-LuaU-8B5CF6?style=flat-square&logo=lua&logoColor=white" alt="LuaU">
<img src="https://img.shields.io/badge/VERSION-3.22.0-5141A8?style=flat-square" alt="Version 3.22.0">
<img src="https://img.shields.io/badge/BUILD-PURPUROX__3__22__0__SURVEILLANCE__V41-5141A8?style=flat-square" alt="Build PURPUROX_3_22_0_SURVEILLANCE_V41">
<img src="https://img.shields.io/badge/MODULES-26-6D4AE0?style=flat-square" alt="26 modules">

[Français](#fr) · [English](#en)

</div>

<p align="center">
  <img src="Interface%20PURPUROX%20en%20mode%20sombre.png" alt="PURPUROX interface in dark mode" width="100%">
</p>

---

<table>
<tr><th align="left">Sommaire — Français</th><th align="left">Contents — English</th></tr>
<tr><td>

1. [Présentation](#fr-presentation)
2. [Objectif](#fr-objectif)
3. [Fonctionnalités principales](#fr-fonctionnalites)
4. [Organisation des modules](#fr-modules)
5. [Architecture](#fr-architecture)
6. [Particularités techniques](#fr-technique)
7. [Compatibilité et prérequis](#fr-compatibilite)
8. [Installation et utilisation](#fr-installation)
9. [Configuration et personnalisation](#fr-configuration)
10. [Sécurité et limitations](#fr-limites)
11. [Versions](#fr-versions)
12. [Historique des modifications](#fr-historique)
13. [Informations complémentaires](#fr-infos)

</td><td>

1. [Overview](#en-overview)
2. [Purpose](#en-purpose)
3. [Key features](#en-features)
4. [Module organisation](#en-modules)
5. [Architecture](#en-architecture)
6. [Technical details](#en-technical)
7. [Compatibility and requirements](#en-compatibility)
8. [Installation and usage](#en-installation)
9. [Configuration and customization](#en-configuration)
10. [Security and limitations](#en-limitations)
11. [Versions](#en-versions)
12. [Changelog](#en-changelog)
13. [Further information](#en-more)

</td></tr>
</table>

---

<a id="fr"></a>

## Français

<a id="fr-presentation"></a>

### Présentation

Purpurox est une application LuaU monofichier pour Roblox : un panneau de contrôle unique (1080 × 720) qui réunit 26 modules autonomes, un centre de documentation bilingue intégré et deux thèmes complets. La modularité est portée par des services et des registres internes, de sorte que l'ensemble se charge en un seul fichier, [`src/Purpurox.lua`](src/Purpurox.lua), sans aucune dépendance externe.

| Métadonnée | Valeur |
| --- | --- |
| Nom | Purpurox |
| Source principale | [`src/Purpurox.lua`](src/Purpurox.lua) (~40 000 lignes) |
| Version | `3.22.0` |
| Signature de build | `PURPUROX_3_22_0_SURVEILLANCE_V41` |
| Date de build | 2026-12-21 |
| Langage | LuaU (Roblox) |
| Modules enregistrés | 26 |
| Sections du menu | 8 + séparateur visuel (Paramètres épinglé en bas) |
| Documentation intégrée | 36 fiches FR/EN, 8 catégories |

<a id="fr-objectif"></a>

### Objectif

Purpurox rassemble des outils client dans un ensemble cohérent, prévisible et lisible, au format le plus simple à charger et à maintenir : un fichier unique, exécuté dans un executor.

- **Autonomie** — aucun `require`, aucune bibliothèque externe. La structure modulaire repose sur des namespaces, des registres et des services internes plutôt que sur des fichiers séparés.
- **État maîtrisé** — configuration centralisée, cycle de vie explicite des modules, nettoyage systématique des ressources à l'arrêt ou au rechargement, reprise propre d'une instance précédente.
- **Cohérence** — deux thèmes complets et une interface bilingue FR/EN appliqués à chaud, sans reconstruire le menu ni recharger le script.
- **Transparence** — chaque module déclare ses services requis, ses dépendances et ses limites. Ce qui n'est pas garanti est écrit tel quel, dans ce README comme dans la documentation intégrée.

Purpurox ne suppose aucun protocole serveur : les actions restent locales ou strictement déclarées.

<a id="fr-fonctionnalites"></a>

### Fonctionnalités principales

| Domaine | Ce que propose Purpurox |
| --- | --- |
| Modules | 26 modules enregistrés, 8 sections de navigation ; activation indépendante, dépendances déclarées, récupération possible d'un module en échec. |
| Documentation | Centre de documentation intégré : 36 fiches en 8 catégories, recherche FR/EN, champs détaillés (utilité, emplacement, conditions, paramètres clés, limites), reconstruction à chaud au changement de langue ou de thème ; double-clic droit sur un élément documenté (deux clics droits sur le même élément dans 0,40 s ; carte, bouton, champ, y compris MM2 et School RP) → fiche correspondante affichée seule avec retour vers la section d'origine. |
| Thèmes | Palettes sombre (défaut) et claire définies dans `Core.Config.UI.Palettes` (49 rôles chacune), copiées dans la table partagée `UI.Colors` ; bascule à chaud et préférence persistée. |
| ESP | Palette dédiée et fixe — blanc pour le contour et le texte, rose-rouge pour le remplissage — hors des palettes de thème : une bascule sombre ↔ clair ne la retinte jamais. |
| Langues | Interface FR/EN complète (954 entrées et des règles de substitution pour les textes formatés) ; changement immédiat, sans rechargement. |
| Tout désactiver | Verrou global : instantané de l'état actif, arrêt de tous les modules, blocage de tous les contrôles — y compris dans Paramètres (langue, thème, sons) — et des raccourcis `F1`–`F7` et maintiens souris, restauration exacte à la réactivation (`F8` et `F9` restent disponibles). |
| Préférences | Langue et thème enregistrés dans `purpurox_preferences.txt` lorsque l'executor autorise l'écriture de fichiers ; sinon conservés pour la session. |
| Diagnostics | Journaux bornés, `App.GetDiagnostics()`, handle global `PURPUROXApp`, isolation des modules en échec. |
| Vérification | Compilation Luau du source et harnais comportementaux hors ligne de la passe 3.22.0 (contrôleur de curseur 147/147, caméra à la souris 111/111, contrôle du saut School RP 135/135, mini-POV 40/40, Radar 44/44, Stalk 24/24, ESP 14/14, contrôles statiques d'intégration 156/156, contrôles statiques Radar + Stalk 86/86 et contrôles statiques ESP 40/40), exécutés hors du dépôt ; aucun runtime Roblox. |

<a id="fr-modules"></a>

### Organisation des modules

Les 26 modules sont enregistrés auprès de `Core.ModuleManager` avec leurs services requis, leurs dépendances et leur état initial. Chaque fiche du centre de documentation intégré (section Documentation) précise l'utilité, l'emplacement, l'activation, les conditions et les limites ; les éléments ci-dessous en donnent l'essentiel.

**Caméra & visée**

- **`CameraFOV`** — règle le champ de vision entre 40° et 120° (défaut 70°) et le maintient à chaque image, en dernier dans l'ordre de rendu (`RenderPriority.Last`).
- **`MouseCamera`** — « Caméra à la souris » (section Général) : fait suivre la caméra aux mouvements de la souris sans clic droit en imposant l'état natif de Roblox (`MouseBehavior = LockCenter`, icône masquée) uniquement hors menu F8 ; n'écrit jamais `Camera.CFrame` ni `CameraType` et ne touche à aucun joueur ni remote. Son verrou est déclaré comme externe auprès du contrôleur de curseur F8 : le menu reste seul propriétaire de la souris tant qu'il est ouvert, puis le module reprend la main à la fermeture s'il est toujours actif. OFF, `Tout désactiver`, destruction ou rechargement retirent boucle, gardes et verrou et restaurent la base native capturée avant activation — jamais un `LockCenter` transitoire de clic droit, et un verrou natif préexistant (Shift Lock) est préservé. Limite : l'effet réel du `LockCenter` sur la caméra native, le Shift Lock et les scripts tiers reste à confirmer en jeu.
- **`Aimbot`** — suit la tête ou le torse supérieur de la cible la plus proche du curseur tant que le clic droit est maintenu. Ignoré lorsque Tout désactiver est actif ; verrouillé en MM2 sans Gun.
- **`HeadTracking`** — oriente uniquement le `Motor6D` Neck vers la caméra (R6 et R15), avec limites anatomiques et transitions douces ; synchronisation serveur optionnelle.

**Déplacement**

- **`WalkSpeed`** — vitesse de marche de 0 à 1000 (défaut 16) par curseur, saisie directe ou préréglages ; la valeur du menu est la référence permanente (état `walkSpeed`, jamais relue depuis `getgenv`), maintenue au sol et après chaque réapparition. Le vol ne la modifie jamais : elle est réaffirmée immédiatement à sa sortie. « Tout désactiver » suspend son application puis la restaure sans l'effacer.
- **`Flight`** — vol R15 orienté caméra (`LinearVelocity`, `AlignOrientation`), vitesse 10 à 1000 (défaut 50), animations Hover/Movement et roulis latéral proportionnel au strafe. Ne touche jamais à `WalkSpeed` : à l'arrêt du vol (sortie de `PlatformStand`/`GettingUp`), il demande seulement à `WalkSpeed` de réaffirmer sa valeur de référence.
- **`Noclip`** — désactive les collisions du personnage à chaque pas physique (`Stepped`), avec un contour phasé discret.
- **`JumpForce`** — module toujours actif (même principe que `WalkSpeed`, sans bouton d'activation ni « Appliquer ») : applique `Humanoid.JumpPower` entre 50 et 500 dès qu'une valeur change (curseur, champ, préréglage) et la maintient après chaque réapparition. Préréglages 100 % numériques : la valeur normale détectée sur le `Humanoid` local (`JumpPower` au chargement, repli 50) puis 75, 100, 150, 250. `Tout désactiver` le suspend et restaure la valeur d'origine, puis le relance automatiquement. Limite : les jeux qui imposent `JumpHeight` ou réécrivent la propriété côté serveur.
- **`ClickTeleport`** — clic gauche maintenu 0,5 s : anneau de charge, trajectoire, téléportation au point visé. Désactivé au chargement.
- **`Stalk`** — trace un chemin pointillé 3D vers la cible et guide le personnage avec `MoveTo` (ou la caméra si le personnage est invisible). En déplacement au sol, un itinéraire `PathfindingService` contourne murs, meubles et angles (waypoints consommés un à un, tracé suivant la polyligne) ; le chemin n'est recalculé que si la cible bouge assez, qu'il est consommé ou que le personnage est bloqué (saut + dégagement latéral respectant les collisions), avec repli direct sans `PathfindingService`.

**Perception**

- **`ESP`** — à l'activation, chaque joueur reçoit immédiatement un `Highlight` AlwaysOnTop **et** un `BillboardGui` (pseudonyme, distance en studs, points de vie actuels / maximum), sans réglage manuel (aucune préférence n'est enregistrée sur disque) ; le bouton **Infos** placé juste à droite d'ESP retire ou rétablit ensuite les étiquettes sans jamais toucher au Highlight pendant la session, et chaque nouvelle activation réapplique le défaut « toutes les informations ». La désactivation détruit contours et étiquettes, remet Infos à OFF et arrête la boucle ; respawns, arrivées et départs de joueurs sont actualisés automatiquement. Palette fixe blanc + rose-rouge ; les rôles MM2, Admin/Mod, les amis et la cible verrouillée ont leurs propres couleurs.
- **`Radar`** — mini-carte circulaire 348 × 348 librement déplaçable (clic gauche maintenu sur la carte ou poignée de la barre d'infos, position mémorisée et bornée au viewport), portée 30 à 350 studs (défaut 130), un marqueur par joueur relu à chaque image sur sa position réelle, seuls les PNJ proches regroupés au barycentre avec badge « +N », tout le rendu interne enfermé dans un unique masque circulaire `RadarClip` (`CanvasGroup` + `UICorner` 50 % + `ClipsDescendants`, unique `CanvasGroup` du radar avec `ZIndexBehavior.Sibling`), aucun cercle concentrique intérieur (les trois `RangeRing` ont été supprimés ; seul le contour extérieur délimite le radar), la géométrie restant dans un `EnvironmentLayer` `Frame` simple non clipant coupé par ce masque (aucun clip carré concurrent : `TacticalDisk.ClipsDescendants = false`), donc aucun pixel hors cercle et aucune coupure carrée, éléments partiels coupés à la bordure sans compression (repli sans `CanvasGroup` : containment géométrique à taille réelle), alerte de proximité, zoom molette avec échelle en studs qui ne comprime ni ne déforme marqueurs ou géométrie ; infobulle au survol uniquement, jamais pour les joueurs invisibles ; plus de flèche d'orientation ni de pseudo permanent ; les couleurs suivent le thème actif.

**Joueurs**

- **`PlayerList`** — recherche instantanée, aperçus POV en direct pilotés par le mode de caméra Spy (1re personne à hauteur de tête ou 3e personne cadrant le personnage entier, orientation propre à chaque aperçu par clic gauche maintenu + glisser), priorité aux rôles vérifiés et aux amis ; une seule sélection active à la fois ; simple clic sur un aperçu sans effet, seul le double-clic ouvre le Spy. Les scènes POV sont incrémentales (budget temps par frame, relevé statique partagé par cellule, terrain 3×3 continu) et réellement libérées hors écran, section masquée ou menu fermé.
- **`Spectate`** — active le véritable mode Spy sur le joueur ciblé (double-clic sur un aperçu POV), indépendamment des autres modules ; ses boutons `1RE PERS.` / `3E PERS.` pilotent aussi tous les aperçus de la liste des joueurs.
- **`Follow`** — maintient le personnage local derrière le joueur sélectionné à chaque image (`RenderStepped`).
- **`Invisibility`** — applique la transparence des pièces et décals avec une impulsion initiale non bloquante et un décalage vertical contrôlé.

**MM2**

- **`MM2`** — détecte le jeu (GameId, PlaceId, structure), colore Murderer, Sheriff et GunDrop dans l'ESP et verrouille la section hors MM2. Auto Gun Récup suspend l'invisibilité, récupère l'arme puis restaure la position.
- **`Fling`** — corps local non ancré téléporté au contact de la cible (toute distance) avec rotation extrême du `HumanoidRootPart` local (contrainte `AngularVelocity`) pour envoyer la cible dans le vide, puis retour à l'origine maintenu **sans ancrage** (le HRP local reste non ancré ; il est ré-épinglé à l'origine, vitesses annulées, toutes les 20 ms pendant 0,4 à 1,25 s après la séquence).

**School RP #FR**

- **`SchoolRP`** — section indépendante de MM2, désactivée par défaut, active dans School RP #FR (PlaceId 91529690383503) : ESP rouge (contour + remplissage) pour les rôles d'encadrement confirmés et visibles (Surveillant, Proviseur, CPE, Secrétaire, Directeur), point rouge discret pour les rôles confirmés non visibles (invisibles ou état incomplet), aucun marqueur pour les correspondances incertaines. Détection uniquement par données répliquées côté client (Team, attributs joueur/équipe/personnage, StringValue, leaderstats), jamais par le pseudo ni le DisplayName ; visibilité évaluée par `Core.PlayerProbe` (quatre états : Visible, Invisible, Incomplet, Indisponible) et cache de rôles de 2,5 s invalidé par événements. Le toggle « Pouvoir sauter » (état `schoolRpCanJump`, désactivé par défaut) bloque le saut à l'arrivée sur School RP #FR via l'état natif `Humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)` du seul Humanoid local, sans écrire `JumpPower`, `JumpHeight` ni `UseJumpPower` ; réactivable à tout moment, conservé après Respawn, sans effet hors School RP, et une restriction de saut déjà imposée par le jeu ou le serveur est respectée (jamais réactivée par PURPUROX).

**Diagnostic & session**

- **`PhysicsDiagnostics`** — observe les services, contraintes et comportements du moteur physique utiles aux autres modules.
- **`CheatDetector`** — surveille en temps réel des anomalies observables et calcule un score de confiance avec historique.
- **`ServerScan`** — tableau de bord (capacités FilteringEnabled, sécurité, télémétrie) fondé uniquement sur ce qui est observable côté client.
- **`Respawn`** — surveille les réapparitions du personnage, réinitialise les touches maintenues, réémet `Character:Added` et réapplique la vitesse de marche.

**Interaction**

- **`Hotkeys`** — raccourcis F1–F9 et maintien souris ; F3 passe par `ContextActionService` ; F9 bascule Tout désactiver (via `ContextActionService`, prioritaire, menu fermé ou ouvert) ; F8 et F9 restent actifs sous Tout désactiver ; la touche G est dissociée de l'invisibilité.
- **`ChatSender`** — message libre, envoi unique ou en boucle, messages rapides ; 200 caractères maximum ; s'appuie sur le chat officiel de l'expérience.
- **`EmotesSystem`** — moteur silencieux pilotant la roue Roblox (`EmotesWheel`) : catalogue paginé, favoris, recherche, thèmes de roue, éditeur de HUD ; exposé par une API publique (`PlayEmoteById`, `ToggleFavoriteItem`, `GetCurrentPageItems`, `GetThemeNames`, `GetState`, …).

<a id="fr-architecture"></a>

### Architecture

Le code est organisé en trois couches — `Core` (services), `UI` (interface) et `Modules` (fonctionnalités) — reliées par des registres et par un contexte unique remis à chaque module à son initialisation.

#### Services Core

| Composant | Responsabilité |
| --- | --- |
| `App` | identité de build (`Version`, `BuildSignature`, `BuildDate`, `RuntimeKey`), `Bootstrap`, `Destroy` |
| `Core.Runtime` | sessions et générations, démontage de l'instance précédente, nettoyage des orphelins |
| `Core.Environment` | accès aux services Roblox et vérification des capacités |
| `Core.Config` | source unique de configuration, de validation et des états initiaux |
| `Core.Diagnostics` | journaux bornés, `SafeCall`/`SafeConnect`, instantanés |
| `Core.ResourceManager` | `Maid` par propriétaire (module, interface, application) |
| `Core.EventBus` | événements, anti-doublon, désabonnement par module |
| `Core.StateStore` | état réactif partagé |
| `Core.RoleInspector` | inspection des rôles MM2 |
| `Core.PlayerProbe` | sondage de visibilité côté client (racine fiable, transparence des pièces, effets) |
| `Core.ModuleManager` | enregistrement, ordre des dépendances, cycle de vie, récupération |
| `Core.Preferences` | préférences persistées (`purpurox_preferences.txt`) |
| `Core.Theme` | palettes centralisées, application à chaud, événement `Theme:Changed` |
| `Core.Localization` | dictionnaire FR→EN, `T`/`Translate`/`TranslateTo`/`SetLanguage`/`RefreshGui`, événement `Locale:Changed` |
| `Core.AllOff` | verrou global Tout désactiver : instantané, activation, verrouillage de tous les contrôles, restauration |
| `Core.Documentation` | registre des 36 fiches bilingues |
| `UI.Feedback` / `UI.MainMenu` | sons, notifications, construction du menu, rafraîchissement thème/langue, contrôleur de curseur du menu |

`App.Bootstrap()` enchaîne : Runtime → Environnement → validation de la configuration → services → interface → enregistrement des 26 modules → `InitAll`.

#### Contrat d'un module

```lua
local MonModule = (function()
    local Mod = {}
    local ctx = nil                  -- contexte fourni par Init

    function Mod.Init(context)        -- reçoit les services Core
        ctx = context
        return true
    end
    function Mod.Start() return true end
    function Mod.Stop() end
    function Mod.Destroy() end
    function Mod.GetStatus() return {} end
    function Mod.GetDiagnostics() return {} end

    return Mod
end)()
Modules.MonModule = MonModule
```

`Stop()` et `Destroy()` sont idempotents. Toute connexion ou instance créée est confiée au `Maid` du module ; un module n'accède jamais aux internes d'un autre et passe par `ctx.GetModule`, `ctx.Bus` ou `ctx.State`. `docs/architecture.md` détaille le guide d'extension.

<a id="fr-technique"></a>

### Particularités techniques

#### Thèmes centralisés

`Core.Config.UI.Palettes` est la seule source des couleurs d'interface : elle contient la palette `dark` (défaut) et la palette `light`. `Core.Theme` en clone le contenu à l'initialisation — via `Color3.new`, les composantes `Color3` étant normalisées entre 0 et 1 — puis recopie la palette active dans `Core.Config.UI.Colors`. Les composants continuent de lire `C.<ROLE>` sans changement.

- Un rôle absent d'une palette est repris de la palette sombre de référence ; une palette ou une valeur invalide fait retomber le thème sur le sombre.
- La table de correspondance utilisée pour retinter l'existant est construite depuis les rôles présents dans les palettes : un rôle ajouté est pris en compte sans modifier les composants.
- API : `Theme.Get`, `Theme.GetPalette`, `Theme.GetAvailable`, `Theme.IsValidName`, `Theme.Apply`, `Theme.Toggle`, `Theme.Init`.

#### ESP à palette fixe

Les couleurs des ESP ne dépendent pas du thème. Elles sont déclarées dans `Core.Config.ESP.Colors` et lues directement par le module `ESP` ; la fonction de retint des thèmes ignore explicitement `LocalESPContainer`, `LocalESPHighlight`, `LocalESPNameTag`, `LocalGunDropESP` ainsi que tout porteur de l'attribut `PC_ThemeExempt`. Une bascule sombre ↔ clair ne modifie donc jamais un ESP, y compris lors de la restauration par Tout désactiver.

#### Localisation

Le dictionnaire de `Core.Localization` associe à chaque texte source français sa traduction anglaise ; les textes dynamiques passent par des gabarits ou des motifs. Au changement de langue, `RefreshGui` réapplique les traductions au menu et au radar sans recréer les instances. Les journaux internes de diagnostic restent en français : ils ne sont pas affichés dans l'interface.

#### Tout désactiver

`Core.AllOff` capture un instantané exact des modules et options actifs, arrête les modules, grise et verrouille tous les contrôles — y compris dans la section Paramètres (langue, thème, sons), dont les handlers sont gardés par `Core.AllOff.IsActive()` — et bloque les raccourcis. `F8` et `F9` sont traités avant le verrouillage et restent donc toujours disponibles (`F9` bascule le verrou via `ContextActionService`, menu fermé ou ouvert) ; `F1`–`F7` et les maintiens souris sont ignorés. Restent possibles la navigation entre sections, la Documentation, le bouton de réactivation, le déplacement et la fermeture du menu, et le défilement. À la réactivation, l'instantané est restauré ; vitesse et langue sont conservées.

#### Contrôleur de curseur (menu F8)

`UI.MainMenu` pilote `UserInputService.MouseBehavior` et `MouseIconEnabled` uniquement lorsqu'il est strictement nécessaire, à l'ouverture et à la fermeture du menu, et strictement en local (aucun accès aux contrôles, à la caméra ou aux outils des autres joueurs). Une **référence de repos** est suivie hors menu, uniquement clic droit (`MouseButton2`) relâché : un `LockCenter` produit par un clic droit maintenu pour orienter la caméra n'y entre jamais, et un verrou durable (Shift Lock, lock jeu) n'est retenu qu'après confirmation à `+50 ms`. À l'ouverture (`Menu.Open`), cette référence est copiée **une seule fois**, avant toute écriture, et conservée telle quelle tant que le menu reste ouvert (jamais écrasée) ; sans référence (initialisation pendant un clic droit), un état verrouillé est ramené à libre par prudence. La souris n'est libérée que si l'état réel n'est pas déjà `Default` ; l'icône n'est rendue visible que si `MouseBehavior` a dû être changé et qu'elle était masquée — si la souris est déjà libre, aucune propriété n'est écrite. Pendant l'ouverture, l'état libre est maintenu après la caméra par `RunService:BindToRenderStep("PC_MenuCursorHold", Enum.RenderPriority.Last.Value, …)` (repli `RenderStepped`) et par les signaux `GetPropertyChangedSignal` des deux propriétés (plus `InputBegan`/`InputEnded` pour suivre `MouseButton2`), sans réécriture lorsque la valeur est déjà correcte ; si un clic droit re-verrouille pendant l'ouverture, la garde remet `Default` et rend l'icône visible. À la fermeture (`Menu.Close`) ou à la destruction/réinitialisation, seules les propriétés réellement modifiées sont restaurées, et uniquement si elles portent encore la valeur imposée : un vrai verrou de repos est restauré, mais un `LockCenter` transitoire de clic droit ne l'est **jamais**, et une valeur modifiée entre-temps par le jeu ou un autre script est respectée. Les gardes, le binding et le repli sont démontés, les tâches différées invalidées, la référence de repos effacée et `cursorLock` remis à zéro ; un `state restorer` `UI.MainMenuCursor` restaure la souris si le runtime est nettoyé sans passer par `Menu.Destroy`. Un verrou volontaire déclaré par un module externe (`Menu.SetExternalCursorLock`, utilisé par `Modules.MouseCamera`) n'entre jamais dans la référence de repos et gèle les observations pendant sa durée ; la capture d'ouverture s'appuie sur la base native d'avant le module, et `Menu.GetRestingCursorState()` / `Menu.IsCursorManaged()` permettent au module de suspendre sa boucle menu ouvert puis de reprendre proprement à la fermeture. `Menu.GetCursorState()` expose l'état pour le diagnostic, y compris `externalLock`.

#### Mini-POV (aperçus de la liste des joueurs)

`Modules.PlayerList` met à jour les `ViewportFrame` des aperçus avec un planificateur à budget temps : `1,8 ms` de travail Lua par frame (`0,8 ms` lorsque l'hôte passe sous ~29 FPS), échéances adaptatives par aperçu (30 ms à 1–2 cartes, jusqu'à 125 ms au-delà de 14, allongées sous charge), carte sélectionnée et créations en attente prioritaires, échéance maximale `1,9 ×` l'intervalle pour éviter l'affamement.

- **Scènes incrémentales** : le décor statique et la liste des personnages ne sont rescannés qu'aux échéances (déplacement ≥ 8 studs, changement de cible ou de perspective, rafraîchissement périodique) ; entre-temps, seuls les `CFrame` des proxys dynamiques sont comparés puis écrits.
- **Cache statique partagé** : un relevé `GetPartBoundsInRadius` par cellule de 24 studs (marge 36 studs, TTL 2,5 s, 24 entrées) est réutilisé par tous les aperçus proches ; les personnages en sont exclus.
- **Terrain** : grille continue 3×3 de tuiles de 16 studs, même nombre de raycasts qu'auparavant, sans trou entre les tuiles.
- **Cycle de vie** : proxys, tuiles et files sont libérés à la fermeture du menu, quand la section Joueurs est masquée, après 3 s hors écran ou filtre, ou dès que le personnage cible est absent ; la scène se reconstruit au retour.
- **Diagnostics** : `Mod.GetDiagnostics()` expose `spyPoolSize`, `releasedPreviews`, `pendingProxies`, `staticScanCacheEntries` et `povScheduler`. Les « FPS » affichés par aperçu mesurent la cadence de rafraîchissement Lua de la scène, pas le rendu GPU.

#### Cycle de vie et diagnostics

`Core.Runtime` identifie la session courante, démonte proprement toute instance précédente et nettoie les instances orphelines. Un module en échec passe en `FAULTED`, libère ses ressources via son `Maid` et peut être relancé par `App.RecoverModule(nom)`. `App.GetDiagnostics()` agrège l'état des modules, l'`EventBus`, les ressources, l'état, les raccourcis, les instances et la session.

Tous les identifiants écrits portent le nom Purpurox : clé runtime `__PURPUROX_RUNTIME_V4`, handle global `PURPUROXApp`, attribut `PC_ScriptTag="PURPUROX"`, noms d'instances et de remotes, noms de RenderStep, journaux `[PURPUROX]`. Les marqueurs des versions antérieures sont acceptés en lecture seule le temps du nettoyage, puis remplacés par les nouveaux.

#### Vérification

Le dépôt ne contient pas de bancs ni de journaux de test (`tools/` et `test-results/` ne font pas partie de cette archive). La passe 3.22.0 a été vérifiée hors ligne, sans runtime Roblox :

| Vérification | Objet | Résultat |
| --- | --- | --- |
| Compilation | `luau-compile --binary src/Purpurox.lua` | OK |
| Harnais contrôleur de curseur | capture minimale, référence de repos hors clic droit, ouverture/fermeture avec `MouseButton2` maintenu, vrai Shift Lock préservé, cycles F8 et cycle de vie sur API simulées (hors dépôt, non distribué) | 147 / 147 |
| Harnais caméra à la souris | activation/désactivation, verrou natif préexistant préservé, clic droit transitoire jamais retenu, menu ouvert/fermé pendant l'activation, rechargement, conflits F8/Tout désactiver, restauration native, erreurs et repli, absence de fuite/latence, sur API simulées et vrai contrôleur F8 coopératif (hors dépôt, non distribué) | 111 / 111 |
| Harnais contrôle du saut School RP | désactivation automatique à l'arrivée, toggle ON/OFF, Respawn, sortie/entrée de School RP, restriction jeu/serveur respectée, garde `StateEnabledChanged`, Tout désactiver, Stop/Destroy, erreurs, aucune écriture `JumpPower`/`JumpHeight`/`UseJumpPower`, sur module et API simulées (hors dépôt, non distribué) | 135 / 135 |
| Harnais mini-POV | planificateur, synchro incrémentale, cache partagé, terrain et libération des scènes sur moteur simulé (hors dépôt, non distribué) | 40 / 40 |
| Harnais Radar | module `Modules.Radar` réel et API Roblox simulées (hors dépôt, non distribué) : positions relues image par image (100 et 200 studs/s), cap caméra lissé, confinement circulaire, zoom sans déformation des marqueurs et de la géométrie, glisser clic gauche/tactile sans dérive ni conflit, 20 joueurs, PNJ regroupés au barycentre, respawn/disparition, survol, cycle de vie et absence de connexions dupliquées, masque circulaire `RadarClip` unique et disque de portée 296, un seul `CanvasGroup` global sans imbrication, `ZIndexBehavior.Sibling`, `EnvironmentLayer` Frame simple, quatre extrémités, éléments partiels coupés sans déformation, zooms 30/350, glisser solidaire du masque, 12 marqueurs simultanés au bord, exhaustivité de la hiérarchie sous le masque, diagnostics de masque, suppression intégrale des trois cercles concentriques `RangeRing`, clipping circulaire natif sans clip carré concurrent (`TacticalDisk.ClipsDescendants = false`), marqueur au centre, marqueurs aux bords et géométrie partiellement hors cercle vérifiés aux zooms 130/30/350 et après déplacement | 45 / 45 |
| Harnais Stalk | module `Modules.Stalk` réel, API Roblox simulées, `PathfindingService` simulé (grille/BFS + simplification ligne de vue) et Humanoid avec collisions (hors dépôt, non distribué) : chemin dégagé, obstacle frontal, obstacles successifs, passage étroit de 4 studs, cible déplacée ou mobile, zone de maintien, blocage/angle (saut, dégagement latéral, recalcul), cible enfermée (chemin partiel), absence ou erreur de `PathfindingService` (repli direct), tracé pointillé suivant le détour, mode caméra, `Stop`/`Destroy`/changement de cible/déconnexion sans fuite ni connexion dupliquée, nombre de `MoveTo` et de calculs borné | 24 / 24 |
| Harnais ESP | module `Modules.ESP` réel, API Roblox simulées et ordonnanceur virtuel (hors dépôt, non distribué) : activation initiale avec contours + étiquettes complets (pseudo, distance, PV) et bouton Infos actif sans réglage, absence de doublon, désactivation complète (dossier, objets, état, bouton) et boucle arrêtée, `StopESP` idempotent, retrait/rétablissement manuel des étiquettes sans toucher au Highlight, réapplication du défaut aux activations successives et à `Toggle`, cycles ON/OFF sans fuite ni erreur interne, actualisation distance/PV sans recréation, cible morte (PV 0, couleur dédiée) et joueur invisible retiré puis recréé, respawn de cible et du joueur local, arrivée/départ de joueurs, tags et couleurs MM2/Admin, cible verrouillée, `Destroy` | 14 / 14 |
| Contrôles statiques | version, assignations UIS limitées au contrôleur F8 et au module caméra, localité (aucun joueur/caméra/remote dans le module), ordre d'ouverture/fermeture, nettoyage, contrôle du saut (état natif `Jumping` seul, aucune écriture `JumpPower`, propriété conditionnelle), documentation, cohérence des compteurs | 156 / 156 |
| Contrôles statiques Radar & Stalk | version et signature inchangées, suppression des anciens mécanismes (lissage, regroupement des joueurs, rétrécissement, `MouseEnter` par marqueur), présence de `RadarMoveSurface`, des positions live, du cap lissé et du nettoyage `Stop`, masque `RadarClip` unique sans `CanvasGroup` imbriqué, `EnvironmentLayer` Frame simple, suppression des `RangeRing`, `TacticalDisk` non clipant et absence de clip carré sous `RadarClip`, contour extérieur conservé, diagnostics `clipShape`/`concentricRings`/`squareClippedDescendants`, configuration et code de navigation Stalk (`PathfindingService` paresseux, `CreatePath`/`ComputeAsync`, waypoints, repli, anti-calculs concurrents, `navGeneration`, une seule connexion Heartbeat), diagnostics, fiches FR/EN, README/docs/CHANGELOG, compteurs, propreté du workspace, `uploads/` intacts | 86 / 86 |

Ces harnais ne remplacent pas une vérification en jeu.

<a id="fr-compatibilite"></a>

### Compatibilité et prérequis

- **Environnement** — Roblox ; un executor capable d'exécuter du LuaU et de fournir `loadstring`, `game:HttpGet`, `Players`, `PlayerGui` et `RunService`. Chaque module déclare les services dont il a besoin.
- **Démarrage conditionnel** — `App.Bootstrap()` renvoie `false` si le joueur local ou `PlayerGui` est indisponible, ou si l'initialisation de l'interface échoue.
- **Dépendances de modules** — l'absence d'un service requis ou un échec d'initialisation empêche le module de démarrer ; il est isolé sans bloquer les autres.
- **Synchronisation distante** — trouver un `RemoteEvent` portant un nom attendu ne prouve pas qu'un gestionnaire serveur compatible existe.
- **Aucune compatibilité universelle n'est revendiquée** — le comportement dépend de l'expérience, de ses protections et des capacités de l'executor.

<a id="fr-installation"></a>

### Installation et utilisation

La source principale est [`src/Purpurox.lua`](src/Purpurox.lua) ; c'est le seul fichier à charger. La récupérer depuis la branche `main` suppose `game:HttpGet` et `loadstring` :

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sagishit/Purpurox/refs/heads/main/src/Purpurox.lua"))()
```

N'utilisez Purpurox que dans une expérience que vous possédez ou pour laquelle vous disposez d'une autorisation explicite.

#### Interface

Le menu enregistre huit sections de navigation plus un séparateur visuel ; **Paramètres est épinglé en bas**. Seule la section Paramètres conserve une icône (⚙) ; les autres onglets affichent uniquement leur libellé.

| ID interne | Libellé (FR / EN) | Rôle |
| --- | --- | --- |
| `general` | Général / General | Modules généraux, caméra et FOV, déplacement, force de saut, chat |
| `players` | Joueur / Player | Liste, aperçus POV en direct, mode Spy, action KILL |
| `chat` | Tchat / Chat | Message libre, envoi unique ou en boucle, messages rapides |
| `server_scan` | Scan serveur / Server scan | Diagnostics observables côté client et détection défensive |
| `commands` | Documentation / Documentation | Centre de documentation bilingue (36 fiches, recherche) |
| `mm2` | MM2 / MM2 | ESP des rôles MM2, Gun Drop, Auto Gun Récup |
| `schoolrp` | School RP #FR / School RP #FR | ESP des rôles d'encadrement (surveillants, direction) et contrôle du saut (« Pouvoir sauter », bloqué par défaut), indépendants de MM2 |
| `settings` | Paramètres / Settings *(épinglé)* | Langue, thème, Tout désactiver, sons de l'interface, préférences enregistrées |

La section `commands` héberge le centre de documentation : 36 fiches dans 8 catégories (general 4, movement 5, players 7, radar_esp 5, mm2 5, schoolrp 2, hotkeys 1, settings 7), recherche bilingue FR/EN et reconstruction à chaud au changement de langue ou de thème. Un double-clic droit sur un élément documenté ouvre directement la fiche correspondante.

#### Raccourcis clavier

| Entrée | Action |
| --- | --- |
| `F1` | Basculer l'ESP |
| `F2` | Basculer l'Aimbot (ignoré si verrouillé, par exemple en MM2 sans Gun) |
| `F3` | Basculer le Noclip (via `ContextActionService`) |
| `F4` | Basculer l'Invisibilité |
| `F5` | Basculer le Vol |
| `F6` | Basculer le Radar |
| `F7` | Basculer le Clic-TP |
| `F8` | Ouvrir ou fermer le menu (toujours disponible, même sous Tout désactiver) ; libère immédiatement le curseur et restaure l'état Mouse Lock à la fermeture |
| `F9` | Basculer Tout désactiver (menu fermé ou ouvert, via `ContextActionService`, reste actif sous verrou) |
| Glisser la poignée du radar | Déplacer le radar (position mémorisée) |
| Molette sur le radar | Zoomer / dézoomer |
| Clic droit maintenu | Maintien de l'Aimbot |
| Clic gauche maintenu | Maintien du Clic-TP |

<a id="fr-configuration"></a>

### Configuration et personnalisation

#### Préférences

`Core.Preferences` lit et écrit `purpurox_preferences.txt` dans le dossier de travail de l'executor lorsqu'il est disponible ; en cas de refus, les préférences restent valables pour la session. Trois clés sont persistées : `language` (`fr` ou `en`), `theme` (identifiant de palette, validé par `Core.Theme` ; toute valeur inconnue retombe sur `dark`) et `sounds` (`true` ou `false`, activé par défaut).

#### Thèmes et palettes

Chaque palette compte 49 rôles. Les principales valeurs :

| Rôle | Sombre | Clair |
| --- | --- | --- |
| `DARK` — fond | 5, 6, 10 | 232, 230, 243 |
| `PANEL` — panneau | 10, 11, 17 | 247, 246, 252 |
| `SURFACE` — carte | 18, 20, 31 | 253, 252, 255 |
| `SURFACE_ALT` — carte secondaire | 25, 28, 43 | 243, 241, 251 |
| `BORDER` — bordure | 62, 68, 98 | 188, 184, 214 |
| `WHITE` — texte principal | 240, 242, 250 | 28, 24, 44 |
| `MUTED` — texte secondaire | 198, 202, 220 | 74, 70, 100 |
| `ELECTRIC_VIOLET` — accent | 140, 112, 255 | 106, 72, 214 |
| `DEEP_VIOLET` — état actif | 64, 48, 132 | 222, 214, 250 |
| `TOGGLE_OFF` — interrupteur inactif | 88, 94, 124 | 168, 164, 192 |

Le thème sombre est le thème par défaut. Le thème clair est une palette propre — fonds lavande cassés, surfaces blanches douces, accents violets profonds, textes foncés — et non une inversion du sombre. Les deux partagent exactement les mêmes dimensions, espacements, formes et animations.

Pour ajouter un thème, il suffit de déclarer une palette avant l'initialisation de `Core.Theme` ; les rôles omis sont repris de la référence sombre :

```lua
Core.Config.UI.Palettes.midnight = {
    DARK = Color3.fromRGB(8, 10, 20),
    ELECTRIC_VIOLET = Color3.fromRGB(120, 140, 255),
    -- les autres rôles sont complétés depuis la palette sombre
}
```

La palette apparaît alors dans `Core.Theme.GetAvailable()` et s'applique avec `Core.Theme.Apply("midnight")`, sans modifier les composants.

#### Couleurs ESP

| Usage | Couleur (RGB) |
| --- | --- |
| Contour et texte d'un joueur standard | 244, 245, 250 — blanc |
| Remplissage d'un joueur standard | 214, 92, 117 — rose-rouge |
| Remplissage d'un joueur mort | 100, 45, 65 |
| Cible verrouillée (remplissage / contour / texte) | 255, 0, 0 / 255, 40, 40 / 255, 60, 60 |
| Étiquette du GunDrop | 242, 190, 100 |

Ces valeurs vivent dans `Core.Config.ESP.Colors` et restent fixes quel que soit le thème. Les couleurs MM2 (Murderer, Sheriff), Admin/Mod et Amis sont définies séparément dans la configuration et n'ont pas changé.

#### Réglages clés

| Réglage | Plage et défaut |
| --- | --- |
| Vitesse de marche | 0–1000, défaut 16 ; préréglages 16, 18, 20, 22, 24 |
| Vol | 10–1000, défaut 50 |
| Force de saut | 50–500, repli 50 ; module toujours actif, préréglages numériques : valeur normale détectée sur le Humanoid (`JumpPower` au chargement) puis 75, 100, 150, 250 |
| Champ de vision | 40–120, défaut 70 |
| Radar | portée 30–350, défaut 130 ; diamètre 348 ; 24 cibles suivies au maximum ; un marqueur par joueur (positions relues à chaque image) ; PNJ proches regroupés ; librement déplaçable au clic gauche/glisser, position mémorisée ; zoom molette par pas de 15 sans déformation |
| Tchat | 200 caractères par message |
| MM2 | Murderer, Sheriff et GunDrop ESP activés ; Auto Gun Récup et Clic-TP désactivés au chargement ; Auto Gun Récup verrouillé pour le Murderer local, Aimbot verrouillé sans Gun |
| School RP #FR | ESP des rôles d'encadrement désactivé au chargement ; saut bloqué par défaut sur School RP #FR (toggle « Pouvoir sauter » OFF au chargement, PlaceId 91529690383503) |

<a id="fr-limites"></a>

### Sécurité et limitations

- **Usage autorisé uniquement** — Purpurox est un projet indépendant, sans lien avec Roblox Corporation. Utilisez-le exclusivement dans une expérience que vous possédez ou pour laquelle vous êtes autorisé, et à vos propres risques.
- **Vérification hors jeu** — cette version est vérifiée par compilation Luau et harnais hors ligne ; le rendu réel des thèmes, les entrées clavier/souris (dont F9 face à la console Roblox), le Mouse Lock et le contrôle de caméra par `MouseBehavior = LockCenter` (caméra native, Shift Lock, scripts tiers), la fluidité GPU des aperçus POV, le rendu réel du Radar (coupure circulaire par l'unique `CanvasGroup` + `UICorner`, marqueurs, fluidité, réplication réseau, tactile/manette), la qualité et le coût réel des chemins `PathfindingService` du Stalk (terrains variés, obstacles dynamiques, latence de `ComputeAsync`), le rendu réel des `Highlight`/`BillboardGui` de l'ESP (lisibilité des étiquettes, superposition), la réplication serveur des respawns et l'état réel du `StateStore`/`AllOff`, la persistance des fichiers et le comportement serveur restent à confirmer dans Roblox.
- **Scan serveur** — le scan n'affiche que ce qui est observable côté client ; il ne peut pas établir l'implémentation privée d'un serveur.
- **Synchronisation distante** — un `RemoteEvent` au nom attendu peut ne correspondre à aucun gestionnaire serveur compatible.
- **Préférences** — la persistance fichier dépend des capacités de l'executor ; à défaut, les choix restent propres à la session.
- **Force de saut** — dépend de `Humanoid.JumpPower` face à `JumpHeight` et aux réécritures éventuelles côté serveur ; si `UseJumpPower` vaut `false` ou si `JumpPower` n'est pas numérique, la valeur normale affichée retombe sur 50.
- **Monofichier** — aucun chargement paresseux possible ; l'autonomie a pour prix la taille du fichier (~40 000 lignes).
- **Aperçus POV** — le budget de 1,8 ms borne le temps CPU Lua par frame, pas le coût GPU du rendu des `ViewportFrame` (proportionnel au nombre d'aperçus visibles et de proxys par scène) ; les FPS affichés par aperçu mesurent la cadence de rafraîchissement Lua de la scène.
- **School RP #FR** — la détection dépend uniquement des données répliquées côté client ; le mécanisme exact des rôles de School RP #FR n'est pas vérifiable hors du jeu et une correspondance partielle n'affiche aucun marqueur. Le contrôle du saut repose sur `Humanoid:SetStateEnabled(Jumping)` local : son effet réel face aux scripts du jeu, aux boutons mobiles/manette et à la physique serveur reste à confirmer en jeu ; une restriction serveur préexistante est respectée et jamais réactivée.
- **Journaux internes** — certains messages de diagnostic restent en français ; ils ne sont pas affichés dans l'interface.

<a id="fr-versions"></a>

### Versions

La version suit SemVer (`MAJOR.MINOR.PATCH`) et un canal de build. `Version`, `BuildSignature` et `BuildDate` sont incrémentés ensemble : la signature distingue deux fichiers portant le même numéro et sert à classer l'instance précédente lors du nettoyage.

| Champ | Valeur actuelle |
| --- | --- |
| Version | `3.22.0` |
| Canal | `surveillance` |
| Signature | `PURPUROX_3_22_0_SURVEILLANCE_V41` |
| Date de build | 2026-12-21 |
| Clé runtime | `__PURPUROX_RUNTIME_V4` |

Tous les identifiants écrits par le script portent le nom Purpurox. Les marqueurs laissés par les versions antérieures (clé runtime, handle global, tag d'instance, noms de RenderStep, de notification et de remotes) sont reconnus en lecture seule, puis nettoyés au démarrage ou remplacés par les noms actuels.

<a id="fr-historique"></a>

### Historique des modifications

Le détail version par version est consigné dans [`CHANGELOG.md`](CHANGELOG.md). Repères récents :

| Version | Apport principal |
| --- | --- |
| `3.22.0` | Mini-POV : planificateur à budget temps par frame, scènes incrémentales, cache statique partagé, terrain 3×3, libération des scènes hors écran ou menu fermé ; caméra à la souris sans clic droit (Général) coordonnée avec le contrôleur de curseur F8 ; contrôle du saut School RP (bloqué par défaut, toggle « Pouvoir sauter ») |
| `3.21.0` | Menu F8 : libération immédiate du curseur même sous Mouse Lock et restauration fidèle à la fermeture |
| `3.19.0` | Verrou global réel (tous contrôles, y compris Paramètres), F9, radar simplifié déplaçable, documentation par double-clic droit, module School RP #FR |
| `3.18.0` | Palettes centralisées sombre + claire, ESP à palette fixe, identité Purpurox sur tous les identifiants écrits, bouton Infos dans l'ESP, aperçus POV 1re/3e personne |
| `3.17.0` | Refonte des thèmes (palettes centralisées sombre + claire), ESP à palette fixe |
| `3.16.0` | Documentation intégrée bilingue, localisation complète, thèmes, Tout désactiver, Force de saut bêta |

<a id="fr-infos"></a>

### Informations complémentaires

| Chemin | Contenu |
| --- | --- |
| [`src/Purpurox.lua`](src/Purpurox.lua) | application complète : Core, interface, 26 modules, documentation intégrée (36 fiches) |
| [`docs/architecture.md`](docs/architecture.md) | cartographie des services, contrat de module, guide d'extension, contrôleur de curseur F8, caméra à la souris, contrôle du saut School RP, mini-POV |
| [`CHANGELOG.md`](CHANGELOG.md) | historique versionné |

- **Étendre le projet** — l'ajout d'un module, d'une fiche de documentation ou d'un texte traduit suit une procédure décrite dans `docs/architecture.md`.
- **Licence** — aucune licence explicite n'est fournie dans ce dépôt.
- **Documentation** — ce README sert de porte d'entrée ; le fonctionnement détaillé de chaque fonctionnalité est dans le centre de documentation intégré et dans `docs/architecture.md`.

---

<a id="en"></a>

## English

<a id="en-overview"></a>

### Overview

Purpurox is a single-file LuaU application for Roblox: one control panel (1080 × 720) that brings together 26 self-contained modules, an integrated bilingual documentation centre and two complete themes. Modularity is carried by internal services and registries, so the whole project loads from a single file, [`src/Purpurox.lua`](src/Purpurox.lua), with no external dependency.

| Metadata | Value |
| --- | --- |
| Name | Purpurox |
| Main source | [`src/Purpurox.lua`](src/Purpurox.lua) (~40,000 lines) |
| Version | `3.22.0` |
| Build signature | `PURPUROX_3_22_0_SURVEILLANCE_V41` |
| Build date | 2026-12-21 |
| Language | LuaU (Roblox) |
| Registered modules | 26 |
| Menu sections | 8 + visual separator (Settings pinned at the bottom) |
| Built-in documentation | 36 sheets FR/EN, 8 categories |

<a id="en-purpose"></a>

### Purpose

Purpurox brings client-side tools together into a coherent, predictable and readable set, in the simplest format to load and maintain: a single file executed in an executor.

- **Self-contained** — no `require`, no external library. Modular structure lives in namespaces, registries and internal services rather than in separate files.
- **Controlled state** — centralised configuration, explicit module lifecycle, systematic resource cleanup on stop or reload, clean takeover of a previous instance.
- **Consistency** — two complete themes and a FR/EN interface applied live, without rebuilding the menu or reloading the script.
- **Transparency** — every module declares the services it needs, its dependencies and its limits. What is not guaranteed is stated plainly, here and in the built-in documentation.

Purpurox assumes no server protocol: actions stay local or strictly declared.

<a id="en-features"></a>

### Key features

| Area | What Purpurox provides |
| --- | --- |
| Modules | 26 registered modules across 8 navigation sections; independent activation, declared dependencies, recovery of a failed module. |
| Documentation | Built-in documentation centre: 36 sheets in 8 categories, FR/EN search, detailed fields (utility, location, conditions, key parameters, limits), rebuilt live on language or theme change; double right-click on a documented element (two right-clicks on the same element within 0.40 s; card, button, field, including MM2 and School RP) → that single sheet with a back button to the original section. |
| Themes | Dark (default) and light palettes defined in `Core.Config.UI.Palettes` (49 roles each) and copied into the shared `UI.Colors` table; live switch and persisted preference. |
| ESP | Dedicated fixed palette — white for outline and text, rose-red for fill — kept outside theme palettes: switching dark ↔ light never retints it. |
| Languages | Complete FR/EN interface (954 entries plus substitution rules for formatted texts); immediate switch, no reload. |
| Disable all | Global lock: snapshot of the active state, all modules stopped, every control blocked — including in Settings (language, theme, sounds) — along with `F1`–`F7` and mouse holds, exact restore on release (`F8` and `F9` stay available). |
| Preferences | Language and theme saved to `purpurox_preferences.txt` when the executor allows file writes; otherwise kept for the session. |
| Diagnostics | Bounded logs, `App.GetDiagnostics()`, global `PURPUROXApp` handle, isolation of failed modules. |
| Verification | Luau compilation of the source and the 3.22.0 offline behaviour harnesses (cursor controller 147/147, mouse camera 111/111, School RP jump control 135/135, mini-POV 40/40, Radar 44/44, Stalk 24/24, ESP 14/14, integration static checks 156/156, Radar + Stalk static checks 86/86 and ESP static checks 40/40), run outside the repository; no Roblox runtime. |

<a id="en-modules"></a>

### Module organisation

All 26 modules are registered with `Core.ModuleManager` along with their required services, dependencies and initial state. Each sheet in the built-in documentation centre (Documentation section) details utility, location, activation, conditions and limits; the summary below covers the essentials.

**Camera & aiming**

- **`CameraFOV`** — sets the field of view between 40° and 120° (default 70°) and keeps it applied every frame, last in the render order (`RenderPriority.Last`).
- **`MouseCamera`** — "Mouse camera" (General section): makes the camera follow mouse movement without right-click by enforcing Roblox's native state (`MouseBehavior = LockCenter`, hidden icon) only outside the F8 menu; never writes `Camera.CFrame` or `CameraType` and never touches any player or remote. Its lock is declared as external to the F8 cursor controller: the menu alone owns the mouse while open, then the module takes over again on close if still active. OFF, `Disable all`, destruction or reload remove the loop, guards and lock and restore the native baseline captured before activation — never a transient right-click `LockCenter`, and a pre-existing native lock (Shift Lock) is preserved. Limit: the actual effect of `LockCenter` on the native camera, Shift Lock and third-party scripts still has to be confirmed in game.
- **`Aimbot`** — tracks the head or upper torso of the target closest to the cursor while the right mouse button is held. Ignored while Disable all is active; locked in MM2 without the Gun.
- **`HeadTracking`** — rotates only the `Motor6D` Neck towards the camera (R6 and R15), with anatomical limits and smooth transitions; optional server synchronisation.

**Movement**

- **`WalkSpeed`** — walk speed from 0 to 1000 (default 16) via slider, direct input or presets; the menu value is the permanent reference (`walkSpeed` state, never read back from `getgenv`), kept on the ground and after every respawn. Flight never changes it: it is immediately reasserted when flight ends. `Disable all` suspends its application then restores it without erasing it.
- **`Flight`** — camera-oriented R15 flight (`LinearVelocity`, `AlignOrientation`), speed 10 to 1000 (default 50), Hover/Movement animations and lateral roll proportional to strafing. Never touches `WalkSpeed`: when flight stops (leaving `PlatformStand`/`GettingUp`), it only asks `WalkSpeed` to reassert its reference value.
- **`Noclip`** — disables character collisions on every physics step (`Stepped`), with a discreet phased outline.
- **`JumpForce`** — always-active module (same principle as `WalkSpeed`, with no enable or Apply button): applies `Humanoid.JumpPower` between 50 and 500 as soon as a value changes (slider, input, preset) and keeps it after each respawn. 100% numeric presets: the normal value detected on the local `Humanoid` (`JumpPower` on load, fallback 50), then 75, 100, 150, 250. `Disable all` suspends it and restores the original value, then restarts it automatically. Limit: games that enforce `JumpHeight` or rewrite the property server-side.
- **`ClickTeleport`** — left mouse button held for 0.5 s: charge ring, trajectory, teleport to the targeted point. Off at load.
- **`Stalk`** — draws a 3D dotted path to the target and guides the character with `MoveTo` (or the camera if the character is invisible). On the ground, a `PathfindingService` route goes around walls, furniture and corners (waypoints consumed one by one, dotted path following the polyline); the path is recomputed only when the target moves far enough, it is consumed or the character is stuck (jump + lateral sidestep that still respects collisions), with a direct fallback without `PathfindingService`.

**Perception**

- **`ESP`** — when enabled, each player immediately gets an AlwaysOnTop `Highlight` **and** a `BillboardGui` (nickname, distance in studs, current / maximum health) with no manual setting (no preference is saved to disk); the **Info** button placed right of ESP then removes or restores the labels without ever touching the Highlight during the session, and every new activation re-applies the “all information shown” default. Disabling destroys outlines and labels, resets Info to OFF and stops the loop; respawns and players joining or leaving are refreshed automatically. Fixed white + rose-red palette; MM2 roles, Admin/Mod, friends and the locked target each have their own colours.
- **`Radar`** — freely movable circular 348 × 348 mini-map (hold left click on the map or the info-bar handle, position remembered and clamped to the viewport), range 30 to 350 studs (default 130), one marker per player re-read every frame at their real position, only nearby NPCs clustered at their centroid with a “+N” badge, the entire internal rendering enclosed in a single circular mask `RadarClip` (`CanvasGroup` + 50% `UICorner` + `ClipsDescendants`, the radar's only `CanvasGroup` with `ZIndexBehavior.Sibling`), with no inner concentric circles (the three `RangeRing`s were removed; only the outer outline delimits the radar), and with geometry kept in a plain non-clipping `EnvironmentLayer` `Frame` cut by that mask (no competing square clip: `TacticalDisk.ClipsDescendants = false`), so no pixel ever spills outside the circle and no square cut appears; partially visible elements are cut at the border without squashing (fallback without `CanvasGroup`: full-size geometric containment), proximity alert, mouse-wheel zoom with a scale in studs that never squashes or distorts markers or geometry; tooltip on hover only, never for invisible players; no orientation arrow or permanent nicknames any more; colours follow the active theme.

**Players**

- **`PlayerList`** — instant search, live POV previews driven by the Spy camera mode (1st person at head height or 3rd person framing the whole character, each preview keeping its own orientation via held left-click + drag), verified roles and friends placed first; a single active selection at a time; a single click on a preview does nothing, only a double-click opens Spy. POV scenes are incremental (per-frame time budget, static scan shared per cell, continuous 3×3 terrain) and are actually released when off-screen, when the section is hidden or when the menu is closed.
- **`Spectate`** — enables the real Spy mode on the targeted player (double-click on a POV preview), independently of other modules; its `1ST PERS.` / `3RD PERS.` buttons also drive every preview in the player list.
- **`Follow`** — keeps the local character behind the selected player every frame (`RenderStepped`).
- **`Invisibility`** — applies part and decal transparency with a non-blocking initial pulse and a controlled vertical offset.

**MM2**

- **`MM2`** — detects the game (GameId, PlaceId, structure), colours Murderer, Sheriff and GunDrop in the ESP and locks the section outside MM2. Auto Gun Pickup suspends invisibility, collects the weapon and restores the position.
- **`Fling`** — unanchored local body teleported into contact with the target (any distance) with extreme rotation of the local `HumanoidRootPart` (`AngularVelocity` constraint) to send the target flying, then returns to origin, where the local `HumanoidRootPart` is kept **unanchored** and re-pinned to its origin with zeroed velocities every 20 ms for 0.4 to 1.25 s after the sequence.

**School RP #FR**

- **`SchoolRP`** — section independent from MM2, off by default, active in School RP #FR (PlaceId 91529690383503): red ESP (outline + fill) for confirmed and visible supervisory roles (Supervisor, Principal, CPE, Secretary, Director), discreet red dot for confirmed but non-visible roles (invisible or incomplete state), no marker for uncertain matches. Detection relies only on client-replicated data (Team, player/team/character attributes, StringValue, leaderstats), never on nickname or DisplayName; visibility is evaluated by `Core.PlayerProbe` (four states: Visible, Invisible, Incomplete, Unavailable) with a 2.5 s role cache invalidated by events. The Allow jumping toggle (state `schoolRpCanJump`, off by default) blocks jumping on arrival in School RP #FR through the local Humanoid's native `Humanoid:SetStateEnabled(Enum.HumanoidStateType.Jumping, false)` state only, without writing `JumpPower`, `JumpHeight` or `UseJumpPower`; it can be re-enabled at any time, is kept after Respawn, has no effect outside School RP, and a jump restriction already imposed by the game or server is respected (never re-enabled by PURPUROX).

**Diagnostics & session**

- **`PhysicsDiagnostics`** — observes the physics services, constraints and behaviours the other modules rely on.
- **`CheatDetector`** — monitors observable anomalies in real time and computes a confidence score with history.
- **`ServerScan`** — dashboard (FilteringEnabled capabilities, security, telemetry) based only on what the client can observe.
- **`Respawn`** — watches character respawns, clears held keys, re-emits `Character:Added` and reapplies walk speed.

**Interaction**

- **`Hotkeys`** — F1–F9 and mouse holds; F3 goes through `ContextActionService`; F9 toggles Disable all (through `ContextActionService`, priority binding, menu open or closed); F8 and F9 stay active under Disable all; the G key is no longer tied to invisibility.
- **`ChatSender`** — free message, single send or loop, quick messages; 200 characters maximum; uses the experience's official chat.
- **`EmotesSystem`** — silent engine driving the Roblox wheel (`EmotesWheel`): paginated catalogue, favourites, search, wheel themes, HUD editor; exposed through a public API (`PlayEmoteById`, `ToggleFavoriteItem`, `GetCurrentPageItems`, `GetThemeNames`, `GetState`, …).

<a id="en-architecture"></a>

### Architecture

The code is organised into three layers — `Core` (services), `UI` (interface) and `Modules` (features) — linked by registries and by a single context handed to each module at initialisation.

#### Core services

| Component | Responsibility |
| --- | --- |
| `App` | build identity (`Version`, `BuildSignature`, `BuildDate`, `RuntimeKey`), `Bootstrap`, `Destroy` |
| `Core.Runtime` | sessions and generations, teardown of the previous instance, orphan cleanup |
| `Core.Environment` | Roblox services access and capability checks |
| `Core.Config` | single source of configuration, validation and initial states |
| `Core.Diagnostics` | bounded logs, `SafeCall`/`SafeConnect`, snapshots |
| `Core.ResourceManager` | per-owner `Maid` (module, UI, app) |
| `Core.EventBus` | events, duplicate guard, per-module unsubscribe |
| `Core.StateStore` | shared reactive state |
| `Core.RoleInspector` | MM2 role inspection |
| `Core.PlayerProbe` | client-side visibility probing (reliable root, part transparency, effects) |
| `Core.ModuleManager` | registration, dependency order, lifecycle, recovery |
| `Core.Preferences` | persisted preferences (`purpurox_preferences.txt`) |
| `Core.Theme` | centralised palettes, live application, `Theme:Changed` event |
| `Core.Localization` | FR→EN dictionary, `T`/`Translate`/`TranslateTo`/`SetLanguage`/`RefreshGui`, `Locale:Changed` event |
| `Core.AllOff` | global Disable-all lock: snapshot, activation, locking of every control, restore |
| `Core.Documentation` | registry of the 35 bilingual sheets |
| `UI.Feedback` / `UI.MainMenu` | sounds, notifications, menu construction, theme/language refresh, menu cursor controller |

`App.Bootstrap()` runs: Runtime → Environment → config validation → services → UI → registration of the 26 modules → `InitAll`.

#### Module contract

```lua
local MyModule = (function()
    local Mod = {}
    local ctx = nil                  -- context supplied by Init

    function Mod.Init(context)        -- receives the Core services
        ctx = context
        return true
    end
    function Mod.Start() return true end
    function Mod.Stop() end
    function Mod.Destroy() end
    function Mod.GetStatus() return {} end
    function Mod.GetDiagnostics() return {} end

    return Mod
end)()
Modules.MyModule = MyModule
```

`Stop()` and `Destroy()` are idempotent. Every connection or instance created is handed to the module `Maid`; a module never reaches into another module's internals and goes through `ctx.GetModule`, `ctx.Bus` or `ctx.State`. `docs/architecture.md` covers the extension guide.

<a id="en-technical"></a>

### Technical details

#### Centralised themes

`Core.Config.UI.Palettes` is the only source of UI colours: it holds the `dark` palette (default) and the `light` palette. `Core.Theme` clones their contents at initialisation — through `Color3.new`, since `Color3` components are normalised between 0 and 1 — then copies the active palette into `Core.Config.UI.Colors`. Components keep reading `C.<ROLE>` unchanged.

- A role missing from a palette is taken from the dark reference palette; an invalid palette or value falls back to dark.
- The lookup table used to retint existing widgets is built from the roles present in the palettes, so an added role is handled without touching components.
- API: `Theme.Get`, `Theme.GetPalette`, `Theme.GetAvailable`, `Theme.IsValidName`, `Theme.Apply`, `Theme.Toggle`, `Theme.Init`.

#### Fixed ESP palette

ESP colours do not depend on the theme. They live in `Core.Config.ESP.Colors` and are read directly by the `ESP` module; the theme retint function explicitly skips `LocalESPContainer`, `LocalESPHighlight`, `LocalESPNameTag`, `LocalGunDropESP` and anything carrying the `PC_ThemeExempt` attribute. A dark ↔ light switch therefore never alters an ESP, including when Disable all restores its snapshot.

#### Localisation

The `Core.Localization` dictionary maps each French source text to its English translation; dynamic texts go through templates or patterns. On language change, `RefreshGui` reapplies translations to the menu and radar without recreating instances. Internal diagnostic logs stay in French: they are not shown in the UI.

#### Disable all

`Core.AllOff` captures an exact snapshot of active modules and options, stops the modules, greys out and locks every control — including in the Settings section (language, theme, sounds), whose handlers are guarded by `Core.AllOff.IsActive()` — and blocks shortcuts. `F8` and `F9` are processed before the lock and therefore always stay available (`F9` toggles the lock through `ContextActionService`, menu open or closed); `F1`–`F7` and mouse holds are ignored. Section navigation, Documentation, the reactivation button, moving and closing the menu, and scrolling remain possible. On release, the snapshot is restored; speed and language are preserved.

#### Cursor controller (F8 menu)

`UI.MainMenu` drives `UserInputService.MouseBehavior` and `MouseIconEnabled` only when strictly necessary, when the menu opens and closes, and strictly locally (no access to other players' controls, cameras or tools). A **resting reference** is tracked outside the menu only while the right mouse button (`MouseButton2`) is released: a `LockCenter` produced by holding right-click to rotate the camera never enters it, and a durable lock (Shift Lock, game lock) is retained only after confirmation at `+50 ms`. On open (`Menu.Open`), this reference is copied **once**, before any write, and kept unchanged while the menu stays open (never overwritten); without a reference (initialisation during right-click), a locked state is conservatively treated as free. The mouse is released only when the real state is not already `Default`; the icon is shown only when `MouseBehavior` had to be changed and the icon was hidden — when the mouse is already free, no property is written. While open, the free state is maintained after the camera through `RunService:BindToRenderStep("PC_MenuCursorHold", Enum.RenderPriority.Last.Value, …)` (with a `RenderStepped` fallback) and through the `GetPropertyChangedSignal` signals of both properties (plus `InputBegan`/`InputEnded` to track `MouseButton2`), without rewriting a value that is already correct; if a right-click re-locks during opening, the guard restores `Default` and shows the icon. On close (`Menu.Close`) or destruction/reset, only the properties actually changed are restored, and only if they still hold the value imposed by the menu: a genuine resting lock is restored, but a transient right-click `LockCenter` **never** is, and a value changed in the meantime by the game or another script is respected. Guards, binding and fallback are removed, deferred tasks invalidated, the resting reference cleared and `cursorLock` reset to zero; a `UI.MainMenuCursor` state restorer restores the mouse if the runtime is cleaned up without going through `Menu.Destroy`. A voluntary lock declared by an external module (`Menu.SetExternalCursorLock`, used by `Modules.MouseCamera`) never enters the resting reference and freezes observations while it is active; the opening capture relies on the native baseline from before the module, and `Menu.GetRestingCursorState()` / `Menu.IsCursorManaged()` let the module pause while the menu is open and resume cleanly on close. `Menu.GetCursorState()` exposes the state for diagnostics, including `externalLock`.

#### Mini-POV (player list previews)

`Modules.PlayerList` updates the preview `ViewportFrame`s with a time-budgeted scheduler: `1.8 ms` of Lua work per frame (`0.8 ms` when the host drops below ~29 FPS), adaptive deadlines per preview (30 ms for 1–2 cards, up to 125 ms beyond 14, lengthened under load), selected card and pending creations first, maximum deadline `1.9 ×` the interval to avoid starvation.

- **Incremental scenes**: static scenery and the character list are rescanned only when due (movement ≥ 8 studs, target or perspective change, periodic refresh); in between, only the `CFrame`s of dynamic proxies are compared and written.
- **Shared static cache**: one `GetPartBoundsInRadius` query per 24-stud cell (36-stud margin, 2.5 s TTL, 24 entries) is reused by all nearby previews; characters are excluded.
- **Terrain**: continuous 3×3 grid of 16-stud tiles, same number of raycasts as before, no gap between tiles.
- **Lifecycle**: proxies, tiles and queues are released when the menu closes, when the Players section is hidden, after 3 s off-screen or filtered, or as soon as the target character is missing; the scene rebuilds when it returns.
- **Diagnostics**: `Mod.GetDiagnostics()` exposes `spyPoolSize`, `releasedPreviews`, `pendingProxies`, `staticScanCacheEntries` and `povScheduler`. The "FPS" shown per preview measures the Lua refresh rate of the scene, not GPU rendering.

#### Lifecycle and diagnostics

`Core.Runtime` identifies the current session, cleanly tears down any previous instance and removes orphaned instances. A failed module moves to `FAULTED`, releases its resources through its `Maid` and can be restarted with `App.RecoverModule(name)`. `App.GetDiagnostics()` aggregates module state, `EventBus`, resources, state, keybinds, instances and session.

Every written identifier carries the Purpurox name: runtime key `__PURPUROX_RUNTIME_V4`, global handle `PURPUROXApp`, attribute `PC_ScriptTag="PURPUROX"`, instance and remote names, RenderStep names, `[PURPUROX]` logs. Markers left by earlier versions are accepted for reading only during cleanup, then replaced by the current names.

#### Verification

The repository ships no test benches or logs (`tools/` and `test-results/` are not part of this archive). The 3.22.0 pass was verified offline, without a Roblox runtime:

| Check | Scope | Result |
| --- | --- | --- |
| Compilation | `luau-compile --binary src/Purpurox.lua` | OK |
| Cursor controller harness | minimal capture, resting reference outside right-click, opening/closing with `MouseButton2` held, genuine Shift Lock preserved, F8 cycles and lifecycle against simulated APIs (outside the repository, not distributed) | 147 / 147 |
| Mouse camera harness | activation/deactivation, pre-existing native lock preserved, transient right-click never retained, menu open/closed during activation, reload, F8/Disable all conflicts, native restore, errors and fallback, no leak/latency, against simulated APIs and the real cooperative F8 controller (outside the repository, not distributed) | 111 / 111 |
| School RP jump harness | automatic blocking on arrival, ON/OFF toggle, Respawn, leaving/entering School RP, game/server restriction respected, `StateEnabledChanged` guard, Disable all, Stop/Destroy, errors, no `JumpPower`/`JumpHeight`/`UseJumpPower` write, against the module and simulated APIs (outside the repository, not distributed) | 135 / 135 |
| Mini-POV harness | scheduler, incremental sync, shared cache, terrain and scene release on a simulated engine (outside the repository, not distributed) | 40 / 40 |
| Radar harness | real `Modules.Radar` module and simulated Roblox APIs (outside the repository, not distributed): per-frame position reads (100 and 200 studs/s), smoothed camera heading, circular clamping, zoom without distorting markers or geometry, left-click/touch drag without drift or conflict, 20 players, NPCs clustered at centroid, respawn/removal, hover, lifecycle and no duplicate connections, single `RadarClip` circular mask and 296 range disc, a single global `CanvasGroup` with no nesting, `ZIndexBehavior.Sibling`, plain `EnvironmentLayer` Frame, four extremes, partially visible elements cut without distortion, 30/350 zooms, mask moving with the drag, 12 simultaneous markers at the border, exhaustive hierarchy under the mask, mask diagnostics, full removal of the three `RangeRing` concentric circles, native circular clipping with no competing square clip (`TacticalDisk.ClipsDescendants = false`), centre marker, edge markers and partially out-of-circle geometry checked at 130/30/350 zooms and after dragging | 45 / 45 |
| Stalk harness | real `Modules.Stalk` module, simulated Roblox APIs, simulated `PathfindingService` (grid/BFS + line-of-sight simplification) and Humanoid with collisions (outside the repository, not distributed): clear path, frontal obstacle, successive obstacles, 4-stud narrow passage, moved or moving target, hold zone, stall/corner (jump, lateral sidestep, replan), enclosed target (partial path), missing or failing `PathfindingService` (direct fallback), dotted path following the detour, camera mode, `Stop`/`Destroy`/target switch/disconnect without leak or duplicate connection, bounded `MoveTo` and path computation counts | 24 / 24 |
| ESP harness | real `Modules.ESP` module, simulated Roblox APIs and virtual scheduler (outside the repository, not distributed): initial activation with complete outlines + labels (nickname, distance, HP) and active Info button with no manual setting, no duplicates, full deactivation (folder, objects, state, button) with loop stopped, idempotent `StopESP`, manual label removal/restore without touching the Highlight, default re-applied on successive activations and `Toggle`, ON/OFF cycles without leak or internal error, distance/HP refresh without recreation, dead target (HP 0, dedicated colour) and invisible player removed then recreated, target and local player respawn, players joining/leaving, MM2/Admin tags and colours, locked target, `Destroy` | 14 / 14 |
| Static checks | version, UIS assignments limited to the F8 controller and the camera module, locality (no player/camera/remote in the module), open/close ordering, cleanup, jump control (native `Jumping` state only, no `JumpPower` write, conditional ownership), documentation, counter consistency | 156 / 156 |
| Radar & Stalk static checks | unchanged version and signature, removal of old mechanisms (smoothing, player clustering, shrinking, per-marker `MouseEnter`), presence of `RadarMoveSurface`, live positions, smoothed heading and `Stop` cleanup, unique `RadarClip` CanvasGroup/UICorner mask with no nested `CanvasGroup`, plain Frame `EnvironmentLayer`, transparent shell/root, geometric fallback without squashing, removal of the `RangeRing` concentric circles, non-clipping `TacticalDisk` and no square clip under `RadarClip`, outer outline preserved, `clipShape`/`concentricRings`/`squareClippedDescendants` diagnostics, Stalk navigation config and code (lazy `PathfindingService`, `CreatePath`/`ComputeAsync`, waypoints, fallback, concurrent-computation guards, `navGeneration`, single Heartbeat connection), diagnostics, `radar_tactical`/`player_stalk` FR/EN entries, README/docs/CHANGELOG, counters, workspace cleanliness, `uploads/` intact | 86 / 86 |
| ESP static checks | unchanged version, signature, build date and 36 entries, `StartESP` forcing `SetInfosEnabled(true)` then an immediate `updatePlayersESP(true)` before the loop starts, `StopESP` resetting the Info state and syncing the button, Info state subscription refreshing immediately, Info toggle kept independent from the Highlight, documented default (FR/EN entry and header), no saved ESP Info preference, README/docs/CHANGELOG updates and counters, preserved MM2/Admin roles, locked target, GunDrop and AllOff wiring, workspace cleanliness, `uploads/` intact | 40 / 40 |

These harnesses do not replace an in-game check.

<a id="en-compatibility"></a>

### Compatibility and requirements

- **Environment** — Roblox; an executor able to run LuaU and provide `loadstring`, `game:HttpGet`, `Players`, `PlayerGui` and `RunService`. Each module declares the services it needs.
- **Conditional startup** — `App.Bootstrap()` returns `false` when the local player or `PlayerGui` is unavailable, or when UI initialisation fails.
- **Module dependencies** — a missing required service or a failed initialisation prevents the module from starting; it is isolated without blocking the others.
- **Remote synchronisation** — finding a `RemoteEvent` with an expected name does not prove that a compatible server handler exists.
- **No universal compatibility is claimed** — behaviour depends on the experience, its protections and the executor's capabilities.

<a id="en-installation"></a>

### Installation and usage

The main source is [`src/Purpurox.lua`](src/Purpurox.lua); it is the only file to load. Fetching it from the `main` branch requires `game:HttpGet` and `loadstring`:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/sagishit/Purpurox/refs/heads/main/src/Purpurox.lua"))()
```

Use Purpurox only in an experience you own or have explicit permission to use it in.

#### Interface

The menu registers eight navigation sections plus a visual separator; **Settings is pinned at the bottom**. Only the Settings section keeps an icon (⚙); the other tabs show their label only.

| Internal ID | Label (FR / EN) | Role |
| --- | --- | --- |
| `general` | Général / General | General modules, camera and FOV, movement, jump power, chat |
| `players` | Joueur / Player | Player list, live POV previews, Spy mode, KILL action |
| `chat` | Tchat / Chat | Free message, single send or loop, quick messages |
| `server_scan` | Scan serveur / Server scan | Client-observable diagnostics and defensive detection |
| `commands` | Documentation / Documentation | Bilingual documentation centre (36 sheets, search) |
| `mm2` | MM2 / MM2 | MM2 role ESP, Gun Drop, Auto Gun Pickup |
| `schoolrp` | School RP #FR / School RP #FR | Supervisory role ESP (supervisors, management) and jump control (Allow jumping, blocked by default), independent from MM2 |
| `settings` | Paramètres / Settings *(pinned)* | Language, theme, Disable all, interface sounds, saved preferences |

The `commands` section hosts the documentation centre: 36 sheets across 8 categories (general 4, movement 5, players 7, radar_esp 5, mm2 5, schoolrp 2, hotkeys 1, settings 7), with FR/EN search and live rebuilding on language or theme change. A double right-click on a documented element opens the matching sheet directly.

#### Keyboard shortcuts

| Input | Action |
| --- | --- |
| `F1` | Toggle ESP |
| `F2` | Toggle Aimbot (ignored while locked, e.g. in MM2 without the Gun) |
| `F3` | Toggle Noclip (through `ContextActionService`) |
| `F4` | Toggle Invisibility |
| `F5` | Toggle Flight |
| `F6` | Toggle Radar |
| `F7` | Toggle Click-TP |
| `F8` | Open or close the menu (always available, even under Disable all); releases the cursor immediately and restores the Mouse Lock state on close |
| `F9` | Toggle Disable all (menu open or closed, through `ContextActionService`, stays active while locked) |
| Drag the radar handle | Move the radar (position remembered) |
| Mouse wheel on the radar | Zoom in / out |
| Right mouse hold | Aimbot hold state |
| Left mouse hold | Click-TP hold |

<a id="en-configuration"></a>

### Configuration and customization

#### Preferences

`Core.Preferences` reads and writes `purpurox_preferences.txt` in the executor's working directory when available; if the write is refused, preferences remain valid for the session. Three keys are persisted: `language` (`fr` or `en`), `theme` (palette identifier, validated by `Core.Theme`; any unknown value falls back to `dark`) and `sounds` (`true` or `false`, enabled by default).

#### Themes and palettes

Each palette contains 49 roles. Key values:

| Role | Dark | Light |
| --- | --- | --- |
| `DARK` — background | 5, 6, 10 | 232, 230, 243 |
| `PANEL` — panel | 10, 11, 17 | 247, 246, 252 |
| `SURFACE` — card | 18, 20, 31 | 253, 252, 255 |
| `SURFACE_ALT` — secondary card | 25, 28, 43 | 243, 241, 251 |
| `BORDER` — border | 62, 68, 98 | 188, 184, 214 |
| `WHITE` — primary text | 240, 242, 250 | 28, 24, 44 |
| `MUTED` — secondary text | 198, 202, 220 | 74, 70, 100 |
| `ELECTRIC_VIOLET` — accent | 140, 112, 255 | 106, 72, 214 |
| `DEEP_VIOLET` — active state | 64, 48, 132 | 222, 214, 250 |
| `TOGGLE_OFF` — inactive switch | 88, 94, 124 | 168, 164, 192 |

Dark is the default theme. The light theme is a palette of its own — soft lavender background, off-white surfaces, deep violet accents, dark text — not an inversion of dark. Both share the exact same dimensions, spacing, shapes and animations.

Adding a theme only takes a palette declared before `Core.Theme` initialises; omitted roles are taken from the dark reference:

```lua
Core.Config.UI.Palettes.midnight = {
    DARK = Color3.fromRGB(8, 10, 20),
    ELECTRIC_VIOLET = Color3.fromRGB(120, 140, 255),
    -- remaining roles are filled from the dark palette
}
```

The palette then appears in `Core.Theme.GetAvailable()` and applies with `Core.Theme.Apply("midnight")`, without touching components.

#### ESP colours

| Usage | Colour (RGB) |
| --- | --- |
| Outline and text of a standard player | 244, 245, 250 — white |
| Fill of a standard player | 214, 92, 117 — rose-red |
| Fill of a dead player | 100, 45, 65 |
| Locked target (fill / outline / text) | 255, 0, 0 / 255, 40, 40 / 255, 60, 60 |
| GunDrop label | 242, 190, 100 |

These values live in `Core.Config.ESP.Colors` and stay fixed regardless of the theme. MM2 (Murderer, Sheriff), Admin/Mod and friend colours are defined separately in the configuration and are unchanged.

#### Key settings

| Setting | Range and default |
| --- | --- |
| Walk speed | 0–1000, default 16; presets 16, 18, 20, 22, 24 |
| Flight | 10–1000, default 50 |
| Jump power | 50–500, fallback 50; always-active module, numeric presets: normal value detected on the Humanoid (`JumpPower` on load) then 75, 100, 150, 250 |
| Field of view | 40–120, default 70 |
| Radar | range 30–350, default 130; diameter 348; up to 24 tracked targets; one marker per player (positions re-read every frame); nearby NPCs clustered; freely movable with left-click drag, position remembered; mouse-wheel zoom in steps of 15 without distortion |
| Chat | 200 characters per message |
| MM2 | Murderer, Sheriff and GunDrop ESP enabled; Auto Gun Pickup and Click-TP off at load; Auto Gun Pickup locked for the local Murderer, Aimbot locked without the Gun |
| School RP #FR | Supervisory role ESP off at load; jumping blocked by default on School RP #FR (Allow jumping toggle off at load, PlaceId 91529690383503) |

<a id="en-limitations"></a>

### Security and limitations

- **Authorised use only** — Purpurox is an independent project, not affiliated with Roblox Corporation. Use it only in an experience you own or are authorised to use it in, and at your own risk.
- **Off-game verification** — this release is verified through Luau compilation and offline harnesses; actual theme rendering, keyboard/mouse input (including F9 versus the Roblox console), Mouse Lock and camera control through `MouseBehavior = LockCenter` (native camera, Shift Lock, third-party scripts), GPU smoothness of the POV previews, the Radar's actual rendering (circular clipping through the single `CanvasGroup` + `UICorner`, markers, smoothness, network replication, touch/gamepad), Stalk `PathfindingService` path quality and real cost (varied terrain, dynamic obstacles, `ComputeAsync` latency), actual ESP `Highlight`/`BillboardGui` rendering (label legibility, overlap), server replication of respawns and the real `StateStore`/`AllOff` state, file persistence and server behaviour remain to be confirmed in Roblox.
- **Server scan** — the scan only shows what the client can observe; it cannot establish a server's private implementation.
- **Remote synchronisation** — a `RemoteEvent` with an expected name may not match any compatible server handler.
- **Preferences** — file persistence depends on the executor's capabilities; otherwise choices stay session-only.
- **Jump power** — relies on `Humanoid.JumpPower` versus `JumpHeight` and on possible server-side rewrites; if `UseJumpPower` is `false` or `JumpPower` is not numeric, the displayed normal value falls back to 50.
- **Single file** — no lazy loading is possible; self-containment has the cost of file size (~40,000 lines).
- **POV previews** — the 1.8 ms budget bounds Lua CPU time per frame, not the GPU cost of rendering the `ViewportFrame`s (proportional to the number of visible previews and proxies per scene); the FPS shown per preview measures the Lua refresh rate of the scene.
- **School RP #FR** — detection relies only on client-replicated data; the exact role mechanism of School RP #FR cannot be verified outside the game, and partial matches show no marker. Jump control relies on the local `Humanoid:SetStateEnabled(Jumping)` state: its actual effect against in-game scripts, mobile/gamepad buttons and server physics remains to be confirmed in game; a pre-existing server restriction is respected and never re-enabled.
- **Internal logs** — some diagnostic messages remain in French; they are not shown in the UI.

<a id="en-versions"></a>

### Versions

Versioning follows SemVer (`MAJOR.MINOR.PATCH`) plus a build channel. `Version`, `BuildSignature` and `BuildDate` are bumped together: the signature tells two files with the same number apart and is used to rank the previous instance during cleanup.

| Field | Current value |
| --- | --- |
| Version | `3.22.0` |
| Channel | `surveillance` |
| Signature | `PURPUROX_3_22_0_SURVEILLANCE_V41` |
| Build date | 2026-12-21 |
| Runtime key | `__PURPUROX_RUNTIME_V4` |

Every identifier written by the script carries the Purpurox name. Markers left by earlier versions (runtime key, global handle, instance tag, RenderStep, notification and remote names) are recognised for reading only, then cleaned up at startup or replaced by the current names.

<a id="en-changelog"></a>

### Changelog

Version-by-version details are recorded in [`CHANGELOG.md`](CHANGELOG.md). Recent milestones:

| Version | Main contribution |
| --- | --- |
| `3.22.0` | Mini-POV: per-frame time-budgeted scheduler, incremental scenes, shared static cache, 3×3 terrain, release of scenes when off-screen or when the menu is closed; mouse camera without right-click (General) coordinated with the F8 cursor controller; School RP jump control (blocked by default, Allow jumping toggle) |
| `3.21.0` | F8 menu: immediate cursor release even under Mouse Lock and faithful restore on close |
| `3.19.0` | Real global lock (every control, including Settings), F9, simplified movable radar, double right-click documentation, School RP #FR module |
| `3.18.0` | Centralised dark + light palettes, fixed ESP palette, Purpurox identity on every written identifier, Info button in ESP, 1st/3rd-person POV previews |
| `3.17.0` | Theme overhaul (centralised dark + light palettes), fixed ESP palette |
| `3.16.0` | Bilingual built-in documentation, full localisation, themes, Disable all, beta Jump power |

<a id="en-more"></a>

### Further information

| Path | Content |
| --- | --- |
| [`src/Purpurox.lua`](src/Purpurox.lua) | full application: Core, UI, 26 modules, built-in documentation (36 sheets) |
| [`docs/architecture.md`](docs/architecture.md) | service map, module contract, extension guide, F8 cursor controller, mouse camera, School RP jump control, mini-POV |
| [`CHANGELOG.md`](CHANGELOG.md) | versioned history |

- **Extending the project** — adding a module, a documentation sheet or a translated string follows a procedure described in `docs/architecture.md`.
- **Licence** — no explicit licence is provided in this repository.
- **Documentation** — this README is the entry point; in-depth behaviour for each feature lives in the built-in documentation centre and in `docs/architecture.md`.

---

**Purpurox** · LuaU · 3.22.0 · `PURPUROX_3_22_0_SURVEILLANCE_V41`
