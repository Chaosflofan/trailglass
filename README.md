# Trailglass 2.0.0

Client-Mod für Minecraft Java Edition **26.3**. Trailglass wurde mit Java **25.0.1**, Fabric Loader **0.20.1**, Fabric API **0.167.0+26.3**, Fabric Loom **1.17.21** und Gradle **9.6.0** gebaut. Die Mod wird im Client installiert. Die Serverinstallation entfällt.

## Installation und Build

Kopiere `Trailglass.jar` in den Mods-Ordner einer 26.3-Instanz mit Fabric Loader und Fabric API. Der Zielpfad dieser Prism-Instanz ist `D:\prism instances\26.3\minecraft\mods\Trailglass.jar`. Freecam und Projectile Preview sind in der JAR eingebettet.

Entpacke `Trailglass-Quellcode.zip` und setze `JAVA_HOME` auf ein JDK 25. Führe im Projektordner unter Windows `gradlew.bat build -x test` aus. Unter Linux oder macOS verwende `sh gradlew build -x test`. Die Ausgabe liegt in `build/libs/Trailglass.jar`. Beim ersten Build lädt der Wrapper die festgelegten Abhängigkeiten. [Fabric für Minecraft 26.3](https://fabricmc.net/2026/09/15/263.html) · [Portierungsdokumentation](https://docs.fabricmc.net/develop/porting/)

## Bedienung

**Rechte Umschalttaste** öffnet Trailglass. Kategorien, Suche nach Name oder Alias, Favoriten und der Aktivfilter führen zu den Modulen. Öffne ein Modul für Einstellungen und Tastenkürzel. **Esc** führt eine Ansicht zurück. In den Minecraft-Tasteneinstellungen stehen die registrierten Kürzel unter Trailglass.

| Taste | Standardaktion |
|---|---|
| Rechte Umschalttaste | Trailglass-Menü |
| C | Zoom halten |
| K | Wegpunkt an der eigenen Position speichern |
| G | Auto-Clicker halten, wenn das Modul aktiviert ist |
| F4 | Freecam über die eingebettete Integration |

Neue Aktionsmodule starten ausgeschaltet. Belege vor der Nutzung die jeweiligen Aktions-, Start- und Abbruchtasten im Detailmenü. Unter **Aktionsmodule freigeben** lässt sich nach Fokusverlust, Profil- oder Weltwechsel eine neue Folge starten. Für Auto Totem und Auto Armor werden die Optionen der regulären Inventaroberfläche verwendet. Chest Stealer markiert passende Stapel im geöffneten Behälter. Die konfigurierte Taste startet den Transfer. Inventory Manager sortiert auf Tastendruck im normalen Spielerinventar. Vergleich und Shulker-Vorschau erscheinen am sichtbaren Inventarslot.

**HUD-Editor** ist direkt aus dem Hauptmenü erreichbar. Ziehe sichtbare Widgets mit der Maus. Die rechte Maustaste dockt an eine Ecke an, die mittlere setzt die Position zurück und **R** setzt alle Positionen zurück. Sichtbarkeit, Größe, Farbe, Hintergrund und Deckkraft findest du unter **HUD-Studio → Widgets und Stil**. Unter **Akzent · Design** stehen drei Akzentfarben zur Wahl. Das Screenshot-Preset blendet die konfigurierten Trailglass-Widgets für die Aufnahme vorübergehend aus.

Öffne **Begleiter → Begleiterstudio** für die lokalen Begleiterprofile. Der Mini-Spieler verwendet den aktuellen Skin samt Modelltyp. Kuh, Schwein, Huhn, Wolf, Katze und Fuchs verwenden spielinterne Modelle, bei Babyvarianten mit ihrer eigenen Referenzgröße. Der eigene Babydrache hat eine Referenzhöhe von 15/16 Block bei neutralen Flügeln. Drehe die Vorschau durch Ziehen im Vorschaubereich. Der Schieberegler und das Zahlenfeld verwenden ganzzahlige **1–100 %**. Neue Begleiterprofile starten bei **35 %**. Die Vorschau verfügt über eine separate Kameravergrößerung. **Bleiben**, **Folgen** und **Herbeirufen** steuern den Begleiter vor Ort.

**Spielprofile** lassen sich im Hauptmenü erstellen, kopieren, umbenennen und wechseln. Trailglass übernimmt die bisherige `config/trailglass.json` in das Standardprofil und rechnet alte Begleiterstufen in 20, 28, 36 oder 44 Prozent um. HUD, Trailglass-Tasten und Moduloptionen liegen im Spielprofil. Weltarchive liegen in `config/trailglass-worlds.json`. Bisherige Wegpunkte bleiben nach Verbindung und Dimension zugeordnet.

## Module und Daten

| Bereich | Angebundene Module |
|---|---|
| Anzeige | HUD-Studio, Begleiter, Zoom, Velocity HUD, Elytra-HUD |
| Welt | Block ESP, Ore X-Ray, Entity ESP, Player Tracers, Entity Radar, NameTags, Storage ESP, Stash Finder, Tunnel ESP, Hole ESP, Void-Warnung, Item ESP, Logout Spots, Wegpunkte, Breadcrumbs |
| Kamera | Freecam, FreeLook, Kamerafahrten, Projectile Preview, Projectile Tracker, Fullbright, NoRender |
| Kampf | Auto-Clicker, Aim Assist, TriggerBot, KillAura, Auto Totem, Auto Armor, Auto Eat |
| Bewegung | Auto Sprint, Safe Walk, Scaffold, Auto Tool, Vein Miner, Auto-Fish, Auto Replant |
| Inventar | Chest Stealer, Inventory Manager, Better Storage Search, Shulker-Vorschau, Ausrüstungsvergleich, Inventarsuche |
| Bauen und Extras | Light Overlay, Chunk-Grenzen, Höhenebenen, Messwerkzeug, Build Planner, Break Indicators, Chat-Suche, Screenshot-Preset |

Block ESP markiert konkrete Vorkommen. Die Blocksuche bietet separate Farben je Block-ID. Ore X-Ray verändert das Terrainrendering und bietet eigene Erzlisten. Storage ESP markiert Behälter, Stash Finder gruppiert geladene Lager und Better Storage Search durchsucht beobachtete Inventarinhalte. Reichweite bestimmt den Abstand zum Spieler. Sichtfilter berücksichtigt die Sichtlinie. Die Renderdistanz bestimmt, welche Spielwelt dem Client überhaupt zur Verfügung steht.

Für Kamerafahrten lege mindestens zwei Kamerapunkte an. Punkte erfassen Position, Blickrichtung, Sichtfeld und Zeit. Wähle **Linear** oder **Weich**, starte die Wiedergabe im Modul und verwende die Abbruchtaste zum Beenden. FreeLook verwendet eine separate Halte-Taste.

Wähle für eine Messung oder einen Bauplan zwei Blockpositionen. Für den Build Planner speicherst du danach die Auswahl oder lädst eine lokale Datei aus `config/trailglass-plans`. **Hier platzieren** setzt den Ursprung an die Spielerposition. Die Vorschau kann gedreht und auf eine Schicht begrenzt werden. Im JSON-Format mit `version: 1` stehen `width`, `height`, `depth` sowie das Array `blocks`. Jede Zelle enthält relative Ganzzahlen `x`, `y`, `z`, die Block-ID `block` und ein Objekt `properties` für Blockzustandseigenschaften. Erfasst werden auch Luftzellen. Der Umfang ist auf 4096 Zellen begrenzt.

## Bekannte Einschränkungen

- **Begleiter** verwenden lokale Kollisionsabfragen. Vollständige Wegsuche um komplexe Hindernisse sowie zusätzliche Schnupper- und Ruheanimationen fehlen. Die weiche Ausblendung gilt für die lebenden Modelle und den eigenen Babydrachen. Der erwachsene Enderdrache aus dem Vorgänger verwendet weiterhin das Vanilla-Drachenrendering.
- **Freecam** übernimmt Flugmodus, Geschwindigkeit, Kollisionsregeln und F4 aus der eingebetteten Integration. Diese Freecam-Einstellungen liegen in deren globaler Konfiguration. **Kamerafahrten** bieten Punktvorschau und Löschen des letzten Punkts. Eine freie Bearbeitung und Umsortierung vorhandener Zeitmarken fehlt.
- **Breadcrumbs** sind sitzungsgebunden. Ein Teleport verwirft die bisherige Spur. Eine dauerhaft gespeicherte Spur mit mehreren Segmenten fehlt.
- **Entity ESP** und **NameTags** decken geladene lebende Entities ab. Bei fremden Spielern kann der Client einen Standardwert für die Gesundheit liefern. Verlässliche serverseitige Gesundheitswerte und explizite Markierungen für nicht lebende Entities fehlen.
- **Projectile Tracker** markiert einen bestätigten Einschlag, wenn ein Pfeil beim Beobachten als im Block steckend erkannt wird. Für verschwundene Perlen und weitere Projektile bleiben nur beobachtete Spurpunkte. **Projectile Preview** endet vor der ersten unbekannten Chunk-Grenze. Sie berechnet eine mittlere Flugbahn ohne den nicht beobachtbaren Zufallsanteil.
- **Better Storage Search** setzt einen zeitlich passenden Menüinhalt, plausible Reichweite und einen unveränderten Vanilla-Behältertitel voraus. Benutzerdefinierte Titel und modded Menüs können deshalb fehlen. **Chest Stealer** unterstützt Truhenmenüs und Shulkerkistenmenüs. **Inventory Manager**, **Auto Totem** und **Auto Armor** warten nach Inventarklicks auf bestätigte Slotänderungen. Bei serverseitig stummer Bestätigung oder abweichenden Slotdaten endet der Ablauf. Dieses Protokollverhalten wurde im Spiel nicht erprobt.
- **Auto-Fish** nutzt den beobachteten Anbiss und bricht den erneuten Wurf bei geänderter Blickrichtung oder Slotwechsel ab. Eine identische Wurfposition ist wegen der Spielphysik nicht garantiert. **Vein Miner** verfolgt verbundene Blöcke desselben Typs innerhalb der freigegebenen Liste. **Auto Replant** unterstützt Weizen, Karotten, Kartoffeln und Rote Bete.
- **NoRender** schaltet Feuer und Portalwirkung getrennt. Der Partikelschalter gilt für den allgemeinen Partikeleintrag. Einzelne Partikeltypen lassen sich noch nicht wählen.
- **Light Overlay** bewertet Blocklicht und einfache Platzbedingungen mit dem dimensionsabhängigen Blocklichtlimit. Vollständige Spawnregeln einschließlich situationsabhängiger Himmelslicht- und Mobregeln fehlen. Tunnel und Löcher werden geometrisch gesucht. **Build Planner** zeichnet farbige Geisterboxen für Abweichungen. Texturierte Geisterblöcke fehlen.
- **Ore X-Ray**, **Entity-Umrisse**, **Fullbright** und transparente Overlays hängen vom Renderpfad ab. Die Quellcode-Anbindungen für Vanilla und Sodium wurden geprüft. Darstellung mit Iris, Shaderpacks und anderen Renderern muss im Spiel geprüft werden. Der Box- oder Konturmodus der Weltmarkierungen ist separat wählbar.

## Fremdcode

- **Freecam 1.5.1**, Tag `v1.5.1`, Commit `aad378b5a30c438a9ba9de3b7856f8457b070f0e`, MIT. Trailglass bindet die unveränderte Fabric-JAR ein und ergänzt Kamerapunktsteuerung, Zoom-Koordination sowie Eingabegrenzen in eigenen Klassen. [Quellstand](https://github.com/MinecraftFreecam/Freecam/tree/aad378b5a30c438a9ba9de3b7856f8457b070f0e)
- **Projectile Preview 1.1.0+26.3**, Quellstand für das 26.3-Update `79fc1e4a5f52de9f8aa8fd779d799dbe19685c64`, MIT. Trailglass bindet die vorhandene unveränderte Fabric-JAR ein. `Prediction` übernimmt die Reihenfolge der Integrationsschritte aus `TrajectorySim` für die Prüfung geladener Chunks. Ein Mixin begrenzt die Simulation vor unbekanntem Gelände. [Quellstand](https://github.com/Ryhox/ProjectilePreview-Mod/tree/79fc1e4a5f52de9f8aa8fd779d799dbe19685c64)
- Die MIT-Texte sind zusätzlich unter `META-INF/licenses` in der verteilten JAR enthalten. Meteor, Wurst, MiniHUD, Litematica und Replay Mod waren Funktionsreferenzen. [Meteor](https://github.com/MeteorDevelopment/meteor-client) · [Wurst](https://wurst.wiki/categories) · [MiniHUD](https://modrinth.com/mod/minihud) · [Litematica](https://modrinth.com/mod/litematica) · [Replay Mod](https://www.replaymod.com/docs/)

## Prüfumfang

Der Gradle-Wrapper hat das Projekt mit `build -x test` gebaut. Geprüft wurden Client-Metadaten, Einstiegspunkt, JAR-Inhalt und die Codepfade für Modulschalter, Profilpersistenz und Begleitergröße. Ein Spielstart würde Mixin-Anwendung, Eingaben, Rendering und die tatsächlichen Inventarbestätigungen prüfen. Ein solcher Lauf und zusätzliche Tests fanden entsprechend der Vorgabe nicht statt.
