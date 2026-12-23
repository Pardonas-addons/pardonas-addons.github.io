---
title: "FAQ – Buff Reminder"
description: "Antworten zum Buff Reminder: fehlende Beta-Funktionen, Erinnerungen nach Ladebildschirmen, Klicks im Kampf, die Taste, Essen, Auffüllen und Neuanfang."
---

# FAQ

## Eine Funktion aus der Beschreibung fehlt in meinen Einstellungen
Sie ist vermutlich mit **(beta)** markiert: experimentell, in Beta-Versionen an, in Releases standardmäßig aus. Hak sie in den Einstellungen an, um sie auszuprobieren.

## Ein Buff erscheint direkt nach dem Einloggen oder einem Ladebildschirm als fehlend
Das Addon wartet etwa eine Sekunde, bevor es einen fehlenden Buff zeigt, damit kurze Lücken nach einem Ladebildschirm keine Warnung auslösen. Bleibt eine Erinnerung stehen, obwohl der Buff aktiv ist, melde es bitte mit `/br auras` (siehe unten).

## Im Kampf passiert beim Klicken nichts
WoW erlaubt Addons nicht, anklickbare Knöpfe im Kampf zu ändern. Schon angezeigte Erinnerungen funktionieren weiter; neue oder geänderte erscheinen nach dem Kampf. Verschieben und Einstellungen ändern geht im Kampf nicht.

## Die Taste tut nichts
Sie reagiert nur auf fehlende oder ablaufende Buffs, nicht auf Vorratswarnungen und nicht, während du isst. Direkt nach einer Benutzung überspringt sie diese Erinnerung 1,5 Sekunden. Prüfe die Belegung unter **Optionen › Tastaturbelegung › Pardona's Addons › Buff Reminder**. Mit **Anzeigen, wenn ein Zauber gerade nicht wirkbar ist** (beta) überspringt sie außerdem Zeilen, deren Zauber gerade nicht wirkbar ist.

## Eine Vorratswarnung ist verschwunden
Du hast sie vermutlich außerhalb einer Stadt angeklickt: Sie kommt im nächsten Gasthaus, in der nächsten Stadt, beim Händler oder an der Bank wieder. Unter ihrer **Kritisch**-Menge kommt sie immer zurück.

## Das Fenster „Auffüllen“ geht nicht auf
Es öffnet sich nur mit **Beim Händler auffüllen**, wenn ein Vorrat unter **Min.** liegt (mit **Auch oberhalb der Mindestmenge auffüllen**: unter **Auffüllen**) und der Händler genau dieses Item für Gold verkauft. Hast du es geschlossen, bleibt es bis zum nächsten Besuch zu – ein Linksklick auf die Vorratswarnung öffnet es wieder.

## Mein Essen wird nicht angeboten
Angeboten wird nur Essen, das „Satt“ gibt (normales Essen und Wasser nicht). Fehlt ein Buff-Essen, melde es mit `/br debug` und dem Namen des Items.

## Segen werden in meiner Gruppe nicht geprüft
Mit geladenem Pally Power überlässt das Addon die Segen Pally Power (**Aus, solange Pally Power geladen ist**).

## Ich bekomme in Gasthäusern und Städten keine Erinnerungen
**Ruhe in Rastgebieten (Gasthäuser, Städte)** (beta) ist an: Solange du rastest, bleiben Erinnerungen, Chatwarnungen und Töne aus. Nimm den Haken im Tab **Anzeige** heraus. Prüfe auch, ob alle Erinnerungen stummgeschaltet sind – der Pardona-Tooltip zeigt dann **Stumm**; `/br unmute` beendet das.

## Ich nutze bewusst einen niedrigeren Rang
Rechtsklick auf die Zeile und **Rang N von &lt;Zauber&gt; akzeptieren** oder **Alle Ränge von &lt;Zauber&gt; akzeptieren** wählen. Akzeptierte Ränge stehen im Tab **Ränge**; das **X** entfernt sie wieder. Ganz abschalten: dort **Warnung bei niedrigen Zauberrängen** abhaken.

## Ich kann keine Items aus den Taschen in die Einstellungen ziehen
Das Optionsfenster des Spiels schließt deine Taschen, solange es offen ist. Gib den Namen (oder die ID) des Items ins Feld ein und drück Enter – gesucht wird in Taschen und Ausrüstung. Oder nutze `/br buff add` bzw. `/br item add` und setz das Item per Shift-Klick in die Chatzeile.

## Warum keine Erinnerungen an Essen oder Verfolgung auf Schlachtfeldern?
Sie sind dort standardmäßig aus: Essen, Elixiere und Rollen gehen bei jedem Tod verloren, und zu sammeln gibt es nichts. Wieder einschalten kannst du sie unter **Anzeige › Schlachtfelder & Arenen**.

## Ich bekomme keine Reagenzien-Warnungen mehr
Du hast vermutlich das WoW-Forever-Talent **Reagenzwirtschaft** gelernt: Klassenfähigkeiten brauchen dann keine Reagenzien vom Händler, deshalb entfallen diese Warnungen. Der Tab Vorräte sagt das in einer grauen Zeile.

## Wie nutze ich andere Einstellungen auf meinen Twinks?
Mit Profilen (beta, 1.9.0-beta1): Leg im Tab **Profile** eines an, z. B. „Twinks“, und wähle es auf jedem Twink. Klassenbuffs, Vorräte und deine eigenen Buffs und Items bleiben ohnehin bei jedem Charakter.

## Neu anfangen
`/br reset` setzt das aktuelle Profil und die Einstellungen dieses Charakters zurück (andere Profile bleiben).

## Fehlerbehebung

Wenn etwas nicht wie erwartet funktioniert, gib `/br debug` und `/pardona` im Chat ein und füge die Ausgabe deiner Meldung bei. Siehe [Problem melden](/de/suite/report-a-problem).

Bei einem falschen oder fehlenden Buff listet `/br auras` deine aktiven Buffs mit Namen und Spell-ID – bitte diese Ausgabe und einen Screenshot mitschicken.
