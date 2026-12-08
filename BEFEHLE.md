# NeptunCore – alle Befehle und Infos

Ein Plugin (`NeptunCore.jar`), viele Module. Jedes Modul schaltest du in `plugins/NeptunCore/config.yml` unter `modules:` an/aus (Neustart nötig).
Daten pro Modul: `plugins/NeptunCore/<modul>/`. Einzelne Plugins/Module pro Welt an/aus: `/nworld`.

## Verwaltung
| Befehl | Was es tut | Recht |
|---|---|---|
| `/neptun [reload]` | Module anzeigen, Config neu laden | neptun.admin |
| `/nworld [welt]` | Menü: pro Welt jedes Modul und jedes fremde Plugin (z.B. Essentials) an/aus, „Alle AN/AUS“, Reset | neptun.admin |
| `/ncw` | Command-Whitelist pro LuckPerms-Rang (gui, list, info, allow, deny, perm) | ncw.admin |
| `/naccess [reload]` (`/access`) | Befehle pro Welt-Kategorie erlauben | neptunaccess.admin |
| `/nm [Text]` | Farbige Server-Nachrichten (Op-Menü) | neptunemessages.use |
| `/nchat [reload]` | Chat-Schutz: Spam-Limit, Wortfilter (gilt auch für OPs; Ausnahme nur `neptunchat.bypass` für Nicht-OPs) | neptunchat.admin |
| `/book <add\|edit\|delete\|list> [name]` | Buch schreiben und als Befehl speichern | neptunbook.admin |
| `/minisk reload`, `/discord` (`/dc`), `/store` | Skripte neu laden, Discord-/Store-Link | minisk.admin |

## Welten (SimpleVerse) – `/mv` (Alias `/sv`, `/simpleverse`)
Jede Welt = Ordner `plugins/NeptunCore/simpleverse/worlds/<name>/`, danach `/mv scan`. Nether/End: `<welt>_nether`, `<welt>_the_end`, gehören automatisch zur Weltgruppe (gleicher Chat, Inventar, OP, Gamemode, Spawn).
| Befehl | Was es tut |
|---|---|
| `/mv <welt>` / `/sv <welt>` / `/svtp <welt>` | In eine Welt gehen (jeder) |
| `/mv scan` | Welten aus dem Ordner importieren |
| `/mv create <name> <normal\|void> [seed]` | Neue Welt |
| `/mv import <name> [normal\|nether\|end]` | Vorhandenen Ordner importieren |
| `/mv delete <welt>` (+ `confirm`) | Welt löschen |
| `/mv load\|unload <welt>`, `/mv list`, `/mv info\|state [welt]` | Verwalten / anzeigen |
| `/mv meta <welt> [key] [wert]` | alias, mode, gamemode, pvp, difficulty, nether, end, autoload |
| `/mv set spawn`, `/mv setspawn [welt]`, `/mv spawn [welt]` | Spawn der Welt setzen / hingehen (Spawn gilt für die ganze Weltgruppe) |
| `/mv enter <welt>` | Zum echten Spawn in der Welt (nicht Portal-Ziel) |
| `/mv respawnpoint [welt] [setspawn]` | Wo man nach dem Tod respawnt |
| `/mv set lobby` / `/setlobby` | Lobby setzen |
| `/mv joinlobby on\|off` | Alle joinen immer in der Lobby |
| `/mv tp <welt> [spieler]` / `/tp <welt>` / `/mvtp` | Teleport (Nether/End nur mit Admin-Variante) |
| `/mv admin tp <welt> [spieler]` | Teleport auch in Nether/End |
| `/mv op\|deop <spieler> [welt]` | OP nur für eine Welt |
| `/mv nether\|end enable\|disable [welt]` | Nether/End einer Welt an/aus |
| `/mv connect\|disconnect <w1> <w2>` | Welten zu einer Gruppe verbinden/trennen |
| `/mv chat enable\|disable` | Chat aller Welten sehen, in denen du OP bist |
| `/mv portal pos1\|pos2\|create <name> <zielwelt>\|delete <name>\|list` | Portale |
| `/mv portal <name> setspawn\|reset` | Wo das Portal dich ausspuckt (deine Position / Weltspawn) |
| `/mv reload` | Neu laden |
| `/lobby`, `/smp`, `/pvp`, `/spawn` | Schnell zur Lobby / SMP / PvP-Welt / Weltspawn |
| `/setspawn` | Spawn dieser Welt setzen (neptun.setspawn) |

Verhalten: Join immer in der Lobby (wenn `joinlobby on`); Join-/Leave-Meldung nur beim Wechsel der Weltgruppe; man sieht keine Quit-Meldungen aus anderen Gruppen; SimpleVerse-Nachrichten sind minimal (`messages: false` in `simpleverse/config.yml`).

## Staff (Modul `staff`)
| Befehl | Was es tut | Recht |
|---|---|---|
| `/survival`, `/creative`, `/spec`, `/adventure` | Gamemode nur für dich selbst (kein Name); pro Rang einzeln erlaubbar | neptun.gm.survival / creative / spectator / adventure |
| `/tempmute <spieler> <zeit> [grund]`, `/unmute <spieler>` | Temporär stummschalten | neptun.tempmute |
| `/tp2 <spieler>` | Du gehst zu ihm – nie jemand anderes, nie er zu dir | neptun.tp2 |
| `/warn <spieler> [grund]` | Rote Warnung nur für den Spieler: „You get warned by the server team >> reason: …“ (ohne Grund nur „You got a warning from the server team.“). Niemand sonst sieht etwas | neptun.warn |
| `/lock <spieler> [tp2me\|tp2]` | Spieler sperren: er kommt zu dir (tp2me, Standard) oder du gehst zu ihm (tp2). Danach sehen nur ihr zwei euren Chat, alle anderen Nachrichten sind ausgeblendet, er kann keinen Befehl nutzen (kein /sv /mv /tp /tpa /rtp /msg), Portale/Perlen gesperrt. Bleibt nach Neustart/Rejoin bestehen | neptun.lock |
| `/unlock <spieler> [tpback]` | Entsperren; mit `tpback` zurück an die Stelle vor dem Lock | neptun.lock |
| `/nop` | Menü: wer ist OP, pro Welt OP geben/nehmen (OP nur dort, nicht überall) | neptun.staff.admin |
| `/nrank` | Menü: Welten (Betreten / Sehen pro Rang), Gamemodes pro Rang, „Shown ranks“ = nur deine echten Ränge anzeigen (z.B. 19 von 50); lange Listen mit Seiten. Ersetzt `/naccess` (Modul `access` ist jetzt aus) | neptun.staff.admin |

Ränge = LuckPerms-Gruppen (`group.<name>`). Beispiel: Rang „build“ darf in Welt „build“ betreten/sehen und dort OP haben, sonst nirgends.

## Combat (Modul `combat`)
| Befehl | Was es tut |
|---|---|
| `/ncombat` (`/combat`) | Menü: alles an/aus – Combat-Zeit, Kill beim Ausloggen, ALLE Befehle sperren, /msg, Elytra, Enderperle, Windcharge, End-Kristall, Chorusfrucht, Trident, Teleport, Fliegen, Zonen-Wegstoß + Stärke |
| `/ncombat on\|off` | Ganzes Combat an/aus (pro Welt zusätzlich per `/nworld` → NeptunCore/combat) |
| `/ncombat wand` | Combat-Wand: Linksklick = Ecke 1, Rechtsklick = Ecke 2 |
| `/ncombat zone create <name>` / `delete <name>` / `list` | Zone aus der Auswahl. Spieler im Combat werden hinausgeschoben – nur Rechnung, keine Blöcke/Entities, also keine Hitbox bei F3+B |
| `/ncombat reload` | Neu laden |

Ausnahmen für Befehle: `block.allowed-commands` in `plugins/NeptunCore/combat/config.yml`. Recht `neptun.combat.admin`; `neptun.combat.bypass` = nie im Combat.

## Guard (Modul `guard`)
| Befehl | Was es tut | Recht |
|---|---|---|
| `/nguard` | Menü: Welt-Regeln pro Welt (Hardcore, Tod-Regeln …) | neptunguard.admin |
| `/nguard revive <spieler>` | Spieler wiederbeleben | neptunguard.admin |
| `/nguard owner add\|remove\|list <name>` | Owner verwalten | neptunguard.admin |
| `/death reset <name>` | Hardcore: Spieler darf wieder in Hardcore-Welten | neptunguard.admin |
| `/nguardregion` (`/rg`) `[wand\|worlds]` | Regionen (Schutz, Flags) | neptunguard.admin |

Hardcore: Nach dem Tod Teleport in die Lobby, kein Zurück bis `/death reset <name>` (auch OPs nicht). Herzen-Optik (Hardcore-Herzen) ist NICHT eingebaut.

## PvP (Modul `pvp`, ehemals PvpPlugin)
Befehle gehen nur in Welten, die du mit `/pvpadmin add` freigibst.
| Befehl | Was es tut |
|---|---|
| `/duel <spieler>` | Duell-Modus wählen und herausfordern |
| `/duel accept <spieler>` / `/duel leave` | Annehmen / Duell verlassen |
| `/party create\|delete\|invite\|accept\|kick\|leave` | Party |
| `/kitroom` | Kitroom (Items nehmen) |
| `/admin-kitman-kitroom` | Kitroom bearbeiten (pvp.admin) |
| `/kits save\|delete\|select\|equip\|list [name]` | Eigene Kits speichern, wählen, sofort anlegen |
| `/trash` | Mülleimer |
| `/stats [spieler]`, `/pvptop [kills\|deaths\|kd\|streak\|wins\|losses]` | PvP-Statistik (nur PvP-Kills/Tode, eigene Zahlen) |

Admin (`/pvpadmin`, Alias `/pvpa`, Recht `pvp.admin`):
| Befehl | Was es tut |
|---|---|
| `/pvpadmin add\|remove [welt]`, `list`, `clear` | Welten, in denen PvP-Befehle gelten |
| `/pvpadmin on\|off` | Ganzes PvP-Modul an/aus |
| `/pvpadmin toggle <duel\|party\|kits\|kitroom\|trash\|stats> [on\|off]` | Einzelne Teile an/aus |
| `/pvpadmin status` | Zustand anzeigen |
| `/pvpadmin gamemode create <name> <item>` / `delete <name>` / `edit <name>` / `admin` / `setlobby` | Duell-Modi |
| `/pvpadmin gamemode edit <name> spawn <1\|2> [slot]` | Spawns pro Slot (mehrere Duelle gleichzeitig) |
| `/pvpadmin gamemode edit <name> arena <set\|reset on/off\|snapshot\|clear> [slot]` | Arena + Reset pro Slot |
| `/pvpadmin setspawn` / `clearspawn` | PvP-Spawn der Welt |
| `/pvpadmin area wand\|pos1\|pos2\|create <name> <min>\|delete\|list\|reset [name\|all]\|time\|snapshot\|tab` | Reset-Bereiche (Wand) |
| `/pvpadmin stats reset <spieler>` | Stats zurücksetzen |

Echter Tod im Duell: Verlierer stirbt wirklich, Inventar/State wird danach wiederhergestellt; Konfig `plugins/NeptunCore/pvp/config.yml`, Texte `messages.yml`.

## Weitere Module
| Befehl | Was es tut |
|---|---|
| `/home [name]`, `/sethome <name>`, `/delhome [name]`, `/rtp` | Homes, Zufalls-Teleport (5 s, Cooldown pro Rang) |
| `/worth`, `/sell`, `/shop` `<money\|neptuns> …`, `/neptunworth <reload\|set>` | Wert, Verkauf, Shop |
| `/ah [sell <preis> <money\|neptuns>\|history]` | Auktionshaus |
| `/trade <spieler\|accept\|deny\|cancel\|money\|neptuns>` | Handeln (auch Shift+Rechtsklick) |
| `/friends`, `/friends read`, `/friends give <spieler\|see>`, `/settings` | Freunde, Geschenke, Einstellungen |
| `/ncrates [menu\|list\|keys\|key\|wand\|preview\|create\|delete\|reload]` (`/crates`) | Crates und Keys |
| `/ntab [reload\|info\|board]` | TAB-Liste/Seitenleiste pro Welt |
| `/clan` | Clans |
| `/np [Mob] [Variante]` / `name` / `remove` | Pets (nur OP) |
| `/koth` (`menu`, `create`, `world`, `coords`, `wand`, `setregion`, `schedule`) | King of the Hill |

## Wichtige Rechte
`neptun.admin`, `pvp.admin`, `neptun.staff.admin`, `neptun.tempmute`, `neptun.tp2`, `neptun.gm.*`, `neptunguard.admin`, `simpleverse.admin`, `simpleverse.tp`, `neptun.worldfeatures.bypass` (ignoriert /nworld-Sperren), `neptunchat.bypass`, `neptunaccess.bypass`.

## Hinweise
- Meldungen wie „in dieser Welt nicht möglich“ / „Rang darf nicht rein“ / „keine Berechtigung“ bekommen nur OPs, normale Spieler sehen nichts.
- Der Build ist nicht lokal getestet; Fehler aus dem GitHub-Build bitte melden.
- Das alte separate PvpPlugin-Jar vom Server entfernen.
