# Orakel

> ## ⚠️ Dieses Projekt ist vibe-coded
>
> **Ich habe diesen Code nicht selbst geschrieben.** Die Anwendung ist
> vollständig mit einer KI entstanden, von der ersten Zeile bis zum
> Release-Prozess. Ich habe beschrieben, was passieren soll, getestet und
> Fehler gemeldet, kann aber für Qualität, Sicherheit oder Wartbarkeit des
> Codes nicht geradestehen.
>
> Wer das hier einsetzen will, sollte sich vorher ansehen, was er tut. Das
> gilt besonders, wenn ein eigener Server im Internet erreichbar sein soll.

> ### 🇩🇪 Nur auf Deutsch
>
> Die Anwendung gibt es **ausschließlich auf Deutsch**.
>
> *This application is German-only.*

> ### Hinweis
>
> Orakel ist ein **privates Projekt ohne Verbindung** zu Verlagen oder
> Rechteinhabern von Kartenspielen. Name, Kartenbilder und Texte sind eigene.

---

Ein Stichspiel mit Vorhersage für 3 bis 6 Spieler: Jede Runde gibt es eine
Karte mehr, jeder sagt vorher an, wie viele Stiche er macht, und nur wer genau
trifft, punktet. Gespielt wird online in Räumen mit Code (jeder auf seinem
Gerät) oder offline gegen Computergegner. Läuft nur im **Querformat**.

In diesem Repo liegen nur die **fertigen Apps** (Releases). Der Quellcode ist
nicht öffentlich.

## Fertige App herunterladen

Unter **[Releases](https://github.com/Melonemyname/orakel/releases/latest)**:

| Gerät | Datei | Aktualisierung |
|---|---|---|
| Windows | `Orakel-Setup-<version>.exe` | automatisch |
| Linux | `.AppImage` (dazu `.deb` und `.rpm`) | AppImage automatisch |
| macOS | `.dmg` (nicht signiert: beim ersten Start Rechtsklick > Öffnen) | Hinweis in der App, Download von Hand |
| Android | `Orakel-<version>.apk` (Installation außerhalb des Play Store erlauben) | in der App, ein Tippen auf „Aktualisieren“ |

Für Online-Räume brauchen die Apps einen Orakel-Server, voreingestellt ist
keiner: Die Adresse trägt man unter Einstellungen ein. Einen eigenen Server
betreibt man mit dem **Server-Paket** (`Orakel-Server-<version>.zip` im Release,
Anleitung in der `LIESMICH.txt` darin). Ohne Server geht das Spiel gegen den
Computer.

Mit einem eigenen Server läuft alles außer **Push auf Android** (Meldungen bei
geschlossener App): Der geht über Googles Firebase und nur mit dem Server, zu
dem die offizielle App gehört. Herausforderungen sieht man trotzdem, sobald
Orakel offen ist.
