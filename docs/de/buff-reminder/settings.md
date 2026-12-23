---
title: "Einstellungen – Buff Reminder"
description: "Alle Einstellungen des Buff Reminders Tab für Tab: Anzeige, Klassenbuffs, Tier, weitere Buffs, Ränge, Vorräte, Gruppe und Profile – Wirkung und Standard."
---

# Einstellungen

Die Einstellungen öffnest du mit `/br` oder über **Optionen › Addons › Pardona's Addons › Buff Reminder**. `/br` öffnet den zuletzt genutzten Tab.

Die Einstellungen haben bis zu acht Tabs: **Anzeige**, **Klassenbuffs**, **Tier** (Jäger und Hexenmeister), **Weitere Buffs**, **Ränge**, **Vorräte**, **Gruppe** (Priester, Magier, Druiden und Paladine) und **Profile** (nur Beta-Version). **Weitere Buffs** enthält alles, was als Buff aktiv bleiben soll, **Vorräte** alles, wovon du genug dabeihaben solltest.

Änderungen gelten sofort – im Kampf, sobald er vorbei ist. Buff-Auswahl, Vorräte, eigene Buffs und Items, Elixiere, Rollen, Verfolgungen und akzeptierte Ränge gelten pro Charakter; Aussehen, Ton und die Schalter der Funktionen für alle deine Charaktere – in der Beta-Version je [Profil](#profile).

Schalter mit <Badge type="warning" text="beta" /> sind experimentell: in Beta-Versionen an, in Releases standardmäßig aus. Die Einstellungen unter einem Schalter sind ausgegraut oder eingeklappt, solange er aus ist. Sobald du einen Schalter selbst an- oder abhakst, bleibt deine Wahl erhalten.

## Anzeige
<DocShot src="/shots/br/e01-settings-display.png" alt="Einstellungen, Tab Anzeige" :width="821" :height="708" />

| Einstellung | Wirkung | Standard |
|---|---|---|
| **Verschieben** / **Fixieren** | **Verschieben** entsperrt die Liste, dann kannst du sie ziehen; **Fixieren** sperrt sie wieder. Wie `/br move` und `/br lock`. Im Kampf nicht möglich. | fixiert |
| **Test** | Zeigt 5 Sekunden lang eine Test-Erinnerung – praktisch nach Änderungen an Stil, Größe oder Position. | – |
| **Stumm aufheben** | Hebt alle Stummschaltungen auf einmal auf (wie `/br unmute`). | – |
| **Addon aktiv** | Schaltet alle Erinnerungen ab, ohne das Addon zu deaktivieren. | an |
| **Linksklick zaubert Buff** | Linksklick zaubert den Buff oder benutzt das Item. Aus: Linksklick tut nichts, Rechtsklick schaltet nur stumm. | an |
| **Stil** | Aussehen von Liste und Menü: **Pardona**, **Classic** oder **Compact**. | Pardona |
| **Nur Icons** | Nur mit **Compact**: Icons nebeneinander, Namen im Tooltip. | aus |
| **Neue Warnungen erscheinen** | **unterhalb** oder **oberhalb** der ersten Erinnerung – die Richtung, in die die Liste wächst. | unterhalb |
| **Ton** | Spielt einmal, wenn ein Buff fehlt; beim Auswählen hörst du eine Vorschau. Töne aus LibSharedMedia erscheinen, wenn ein anderes Addon sie mitbringt. **Aus** für Stille. | Ping |
| **Warnungen im Chat anzeigen** | Eine kurze Chatzeile, wenn eine Erinnerung neu erscheint. Aus: Erinnerungen nur auf dem Bildschirm und per Ton; Bestätigungen (Auffüllen, Stummschalten, Befehle) erscheinen weiter. | an |
| **Größe** | 50–200 % der normalen Größe. | 100 % |
| **Deckkraft** | 30–100 %. | 100 % |
| Tastenzeile | Zeigt die Taste für **Oberste Warnung auslösen** oder **nicht belegt** und wo du sie belegst. | – |
| **Warnung vor Ablauf** | Warnt kurz bevor ein Buff ausläuft, als blasse Zeile unter den fehlenden Buffs. | an |
| **Schwelle** | Die Warnung erscheint, wenn die Restzeit – bei Giften auch die Ladungen – auf diesen Anteil fällt. 5–50 %. | 10 % |
| **Deckkraft (relativ)** | Wie blass die Ablauf-Zeile im Vergleich zur Liste ist. 20–100 %. | 50 % |
| **Alles stummschalten** | Ergänzt **+ Alle Erinnerungen stummschalten** in jedem Rechtsklick-Menü und **Alles stummschalten (Sitzung)** im Pardona-Minimap-Menü. `/br mute` funktioniert auch, wenn der Schalter aus ist. | an |
| **Ruhe in Rastgebieten (Gasthäuser, Städte)** <Badge type="warning" text="beta" /> | Keine Erinnerungen, Chatwarnungen oder Töne, solange du rastest; Rang-Warnungen erscheinen trotzdem. | aus (auch in Beta) |
| **Vorräte trotzdem anzeigen** | Nur mit **Ruhe in Rastgebieten**: Vorratswarnungen erscheinen auch beim Rasten. Ausgegraut, solange der Schalter darüber aus ist. | an |
| **Anzeigen, wenn ein Zauber gerade nicht wirkbar ist** <Badge type="warning" text="beta" /> | Zeigt, warum ein Zauber nicht wirkbar ist: Icon in der Farbe der Ressource, graues Icon bei fehlendem Reagenz, Countdown der Abklingzeit; der Grund steht in der Hinweiszeile. | an in Beta |
| **Verfolgungs-Erinnerungen** | In Schlachtfeldern und Arenen: Erinnerungen für Kräuter, Erze, Fische und Schätze – dort gibt es nichts zu sammeln. | aus |
| **Erinnerungen für Essen, Elixiere und Rollen** | In Schlachtfeldern und Arenen: Satt, Elixiere und Rollen – sie gehen dort bei jedem Tod verloren. Fläschchen und Waffen-Buffs werden immer geprüft. | aus |

Die letzten beiden Schalter stehen unter der Überschrift **Schlachtfelder & Arenen**.

<DocShot src="/shots/br/e09-dropdown-sound.png" alt="Auswahlliste Ton aufgeklappt" :width="230" :height="672" />

::: tip Tipp
Ändere **Stil**, **Größe** oder **Deckkraft** und klick dann auf **Test** – die Test-Erinnerung erscheint genau dort, wo deine Liste sitzt.
:::

## Klassenbuffs
<DocShot src="/shots/br/e02-settings-class-buffs.png" alt="Einstellungen, Tab Klassenbuffs" :width="821" :height="708" />

- Ein Häkchen je eigenem Buff deiner Klasse. Noch nicht gelernte Buffs sind ausgegraut mit **nicht erlernt**, **ab Stufe …** oder **Talent (ab Stufe …)**.
- Situative Buffs sind standardmäßig aus: Dornen, Zorn der Gerechtigkeit, Vampirumarmung, Schattengestalt, die Kriegerrufe und das Paladin-Siegel (Siegel halten nur 30 Sekunden).
- Magier und Hexenmeister finden hier auch ihre herbeigezauberten Items (mit **Klassen-Verbrauchsgüter**, siehe **Vorräte**), Schurken ihre Gifte, Schamanen Schild und Waffenverzauberungen.

| Einstellung | Wirkung | Standard |
|---|---|---|
| **Variantenmenü per Rechtsklick** | Rechtsklick auf eine Erinnerung mit Varianten – Aura, Siegel, Segen, Aspekt, Rüstung, Schild, Waffenverzauberung, Ruf – listet alle Varianten, die du kennst. Ein Klick zaubert sie und macht sie zur Variante des Linksklicks. | an |

Was jede Klasse im Einzelnen bekommt: siehe [Klassen](./classes/).

## Tier
<ClassTags :ids="['hunter', 'warlock']" />

Nur für Jäger und Hexenmeister; andere Klassen sehen diesen Tab nicht.

<!-- screenshot: E07 Einstellungen, Tab Tier (Jäger) -->
<!-- screenshot: E08 Einstellungen, Tab Tier (Hexenmeister) -->

| Einstellung | Wirkung | Standard |
|---|---|---|
| **Tier-Erinnerung** | Hauptschalter für alles darunter. | an |
| **Tier fehlt** (Jäger) | Erinnerung, wenn kein Tier draußen ist; Linksklick ruft es. | an |
| **Tier ist tot** (Jäger) | Erinnerung, wenn dein Tier tot ist; Linksklick belebt es wieder. | an |
| **Tier füttern** (Jäger) | Erinnerung, wenn dein Tier zufrieden oder unglücklich ist; Linksklick füttert es. | an |
| **Nur wenn unglücklich** | **Tier füttern** nur, wenn dein Tier unglücklich ist. | aus |
| **Warnen, wenn kein Tierfutter da ist** | Zeigt **Kein Tierfutter**, wenn nichts Passendes in den Taschen ist. | an |
| **Dämon fehlt** (Hexenmeister) | Erinnerung, wenn kein Dämon draußen ist; Linksklick beschwört einen. | an |
| **Dämon beschwören** | Welchen Dämon der Linksklick beschwört: **Zuletzt beschworen** oder einen bestimmten. | Zuletzt beschworen |

<!-- screenshot: E10 Auswahlliste Dämon beschwören aufgeklappt -->

## Weitere Buffs
<DocShot src="/shots/br/e03-settings-other-top.png" alt="Einstellungen, Tab Weitere Buffs, oben" :width="821" :height="708" />

| Einstellung | Wirkung | Standard |
|---|---|---|
| Satt, **Fläschchen**, **Ausgeruht (Schlafsack)** | Erinnerungen für Essen, Fläschchen und den Schlafsack-Buff. | aus |
| **Waffe (Haupthand): Stein/Öl**, **Waffe (Nebenhand): Stein/Öl** | Erinnerungen für Steine und Öle (brauchen **Steine, Öle, Gifte per Klick**). | an |
| **Weitere Buffs nur in Instanzen** | Essen, Fläschchen, Steine, Öle, Elixiere und Rollen nur in Dungeons und Raids. **Gilt auch für Steine, Öle, Gifte, Elixiere und Rollen; nicht für die Verfolgungs-Erinnerung.** | an |
| **Steine, Öle, Gifte per Klick** | Trägt Wetzsteine, Gewichtssteine, Öle und Schurkengifte per Klick auf. | an |
| **Elixiere** | Jedes Elixier, das du dabeihattest, erscheint in der Liste (**Elixiere aus deinen Taschen erscheinen hier.**); hak die an, die aktiv bleiben sollen. | keins angehakt |
| **Rollen** | Sechs Rollen-Arten – Beweglichkeit, Stärke, Intelligenz, Willenskraft, Ausdauer, **Schutz** – mit der Anzahl in den Taschen. Nimmt den höchsten Rang, den du lesen kannst, und überspringt eine Rolle, wenn ein Klassenbuff schon so viel gibt. | die Arten, die zu deiner Klasse passen |
| **Verfolgungs-Erinnerung** | Ein Häkchen je Verfolgung, gruppiert in **Fähigkeiten** und **Minimap**. Mehrere können gleichzeitig an sein. | Mineraliensuche, Kräutersuche, Schatzsuche (sobald gelernt) |
| **Eigene Buffs** | Buffs, die das Addon nicht kennt, z. B. von einem Räuchergefäß, einer Trommel oder einem Schmuckstück – bis zu 20 pro Charakter. Hinzufügen im Feld **Item hinzufügen** (Item shift-klicken oder hineinziehen) oder in **Item, Zauber-ID oder Name** (eine Zahl ist eine Zauber-ID; ein Name sucht zuerst ein Item mit Benutzen-Effekt in Taschen und Ausrüstung, sonst gilt er als Buffname). Jeder Eintrag hat **Fehlt** (erinnern, wenn er fehlt) und **Ablauf** (vor Ablauf warnen) und ein **X** zum Entfernen. | an |

<DocShot src="/shots/br/e04-settings-other-bottom.png" alt="Einstellungen, Tab Weitere Buffs, unten" :width="821" :height="708" />

::: tip Tipp
Lass **Weitere Buffs nur in Instanzen** beim Leveln an – Essen und Fläschchen melden sich dann nur dort, wo es zählt.
:::

## Ränge
<DocShot src="/shots/br/e12-settings-ranks.png" alt="Einstellungen, Tab Ränge" :width="821" :height="708" />

| Einstellung | Wirkung | Standard |
|---|---|---|
| **Warnung bei niedrigen Zauberrängen** | Warnt, wenn du einen niedrigeren Rang eines Zaubers gewirkt hast als den höchsten erlernten – außerhalb des Kampfes sofort, im Kampf nach dem Kampf. | an |
| **Akzeptierte Ränge** | Zauber, deren niedrigen Rang du per Rechtsklick akzeptiert hast: Icon, Name, **Rang N** oder **alle Ränge**. Das **X** entfernt einen Eintrag. Leer: **Noch keine akzeptierten Ränge.** Gilt pro Charakter. | leer |

## Vorräte
<DocShot src="/shots/br/e05-settings-supplies.png" alt="Einstellungen, Tab Vorräte" :width="821" :height="708" />

| Einstellung | Wirkung | Standard |
|---|---|---|
| **Klassen-Verbrauchsgüter** | Magier: herbeigezaubertes Wasser, Essen und Manastein. Hexenmeister: Gesundheitsstein und Seelenstein. Die Einträge selbst stehen unter **Klassenbuffs**. | an |
| **Essen/Wasser unter** | Magier: warnt, wenn herbeigezaubertes Essen oder Wasser unter diese Zahl fällt. 0–60, 0 = aus. | 20 |
| **Vorratswarnung** | Warnt, wenn Reagenzien, Munition, Seelensplitter, Tierfutter oder eigene Items knapp werden. | an |
| **Beim Händler auffüllen** | Öffnet das Fenster **Auffüllen** bei einem Händler, der einen knappen Vorrat verkauft. Ohne deinen Klick wird nichts gekauft. | an |
| **Auch oberhalb der Mindestmenge auffüllen** | Aus: nur Vorräte unter **Min.** werden angeboten. An: alles unter **Auffüllen**, bei jedem Händlerbesuch. | aus |

Unter den Schaltern: **Klicke außerhalb von Städten links auf eine Vorratswarnung, um im nächsten Erholungsgebiet erinnert zu werden.**

**Die Vorratsliste** – die Reagenzien deiner Klasse, **Munition** (Jäger), Seelensplitter (Hexenmeister) und **Tierfutter** (Jäger), jeweils mit Häkchen und drei Zahlen:

| Spalte | Bedeutung |
|---|---|
| **Min.** | Warnen, wenn du weniger dabeihast. |
| **Kritisch** | Unter dieser Menge kommt eine auf die nächste Stadt verschobene Warnung nach dem Kampf zurück; bei Munition gibt es im Kampf eine rote Warnung. Immer kleiner als **Min.**; 0 = aus. |
| **Auffüllen** | Zielmenge für das Fenster **Auffüllen** (nicht für Tierfutter). Mindestens **Min.** |

Standardwerte: Reagenzien siehe [Klassen](./classes/); **Munition** 200 / 50 / 1000; Seelensplitter 5 / 1; **Tierfutter** 20 (standardmäßig aus); eigene Items 10 / 0 / 20.

**Reagenzwirtschaft** (WoW-Forever-Talent): Solange du es gelernt hast, brauchen Klassenfähigkeiten keine Reagenzien vom Händler – Reagenzien-Warnungen, das Auffüllen von Reagenzien und das graue Reagenz-Icon von **Anzeigen, wenn ein Zauber gerade nicht wirkbar ist** entfallen, und Gruppenbuffs gelten auch ohne Kerzen oder Pulver als wirkbar. Der Tab Vorräte zeigt dann **Reagenzwirtschaft gelernt: keine Reagenzien-Warnungen und kein Auffüllen nötig.** Deine Mengen bleiben gespeichert. Seelensplitter, Munition und **Eigene Items** sind nicht betroffen.

**Eigene Items** – **Item hinzufügen:** ins Feld klicken, dann ein Item per Shift-Klick wählen (Taschen, Bank, Chat-Link) oder aufs Feld ziehen. Ohne offene Taschen – das Optionsfenster des Spiels schließt sie – gib den Namen oder die ID des Items ein und drück Enter; gesucht wird in Taschen und Ausrüstung. Oder nutze `/br item add`, siehe [Chat-Befehle](./getting-started#chat-befehle). Bis zu 20 Items pro Charakter; **Entfernen** löscht eins. **Gezählt werden nur Items in den Taschen.**

::: tip Tipp
Trag die Reagenzien deines Berufs unter **Eigene Items** ein und hak **Auch oberhalb der Mindestmenge auffüllen** an – jeder Händlerbesuch füllt dich auf. Mehr unter [Berufe](./professions).
:::

## Gruppe
<ClassTags :ids="['priest', 'mage', 'druid', 'paladin']" />

Nur für Priester, Magier, Druiden und Paladine.

<DocShot src="/shots/br/e06-settings-group.png" alt="Einstellungen, Tab Gruppe" :width="821" :height="708" />

| Einstellung | Wirkung | Standard |
|---|---|---|
| **Gruppen-Buffs** | Prüft außerhalb des Kampfes deine Gruppe oder deinen Schlachtzug auf deine Gruppenbuffs. | an |
| **Gruppen-Buffs prüfen** | Schaltet die Prüfung an oder aus, ohne den Schalter darüber anzufassen. | an |
| **Prüfen in** | **Immer**, **Nur Dungeon & Raid** oder **Nur Raid**. Schlachtfelder und Arenen zählen nur bei **Immer**. | Immer |
| **Gruppenversion ab** | Linksklick wirkt die Gruppenversion nur, wenn mindestens so viele Spieler im Wirkungsbereich den Buff nicht haben; sonst die Einzelversion auf diesen Spieler (spart Reagenzien und Mana). 1 = immer die Gruppenversion. **Strg+Linksklick** wirkt immer die Einzelversion. | 2 Spieler |
| **Segen des Paladins in Gruppenbuffs** | Paladine: dein Segen auf jedem Mitglied, gezaubert als Großer Segen oder Einzelsegen (siehe **Gruppenversion ab**). **Aus, solange Pally Power geladen ist.** | an |

<DocShot src="/shots/br/e11-dropdown-check-in.png" alt="Auswahlliste Prüfen in aufgeklappt" :width="240" :height="126" />

## Profile
<!-- screenshot: E13 Einstellungen, Tab Profile -->

Benannte Einstellungsprofile, z. B. eines für deinen Main und eines für Twinks – bisher nur in der Beta-Version. Alle Charaktere nutzen **Default**, bis du ein anderes Profil wählst; deine bisherigen Einstellungen wurden dorthin übernommen.

| Einstellung | Wirkung |
|---|---|
| **Aktuelles Profil** | Wechselt zu einem anderen Profil; die Liste schlägt auch neue Namen vor. |
| **Neues Profil** + **Anlegen** | Legt ein Profil mit den Standardwerten an und wechselt dorthin. |
| **Kopieren von** | Ersetzt die Einstellungen des aktuellen Profils durch die eines anderen. |
| **Profil löschen** | Löscht ein anderes Profil (mit Rückfrage). Das aktive Profil kann nicht gelöscht werden. |
| **Profil zurücksetzen** | Setzt das aktuelle Profil auf die Standardwerte zurück (mit Rückfrage). |

**Im Profil:** Anzeige (Position, Stil, Größe, Deckkraft, Wachstumsrichtung), Ton, Chatwarnungen, Gruppe und die übrigen allgemeinen Einstellungen sowie die Schalter der optionalen und der Beta-Funktionen.

**Bleibt bei jedem Charakter:** Klassenbuffs, Vorräte und Mengen, Favoriten, eigene Buffs und Items, Elixiere, Rollen und Verfolgungen, Tier-Optionen, akzeptierte Ränge und Stummschaltungen.

Im Kampf werden Wechseln, Kopieren und Zurücksetzen ausgeführt, sobald er vorbei ist.

## Neu anfangen
`/br reset` setzt das aktuelle Profil und die Einstellungen dieses Charakters zurück (andere Profile bleiben); die Beta-Schalter gehen auf den Standard deiner Version.

Siehe auch: [Funktionen](./features) · [Erste Schritte](./getting-started) · [Klassen](./classes/)
