
# Grundeinstellungen

## Server-Basisinformationen

- **Serveradresse**: `Play.RSerene.com` (du kannst auch auf einem anderen RSerene-Server den Befehl `/server Survival` eingeben, um beizutreten).
- **Server-Core**: [Lophine](https://GitHub.com/LophineLabs/Lophine).
- **Client-Kompatibilität**: Clients der Versionen 1.8 ~ 26.3 werden unterstützt.
- **Empfohlene Client-Version**: 26.3.
- **Spielerzahl und Schwierigkeit**: Maximal 40 Spieler gleichzeitig, Schwierigkeitsgrad Schwer.
- **Sichtweite**: Sichtweite 16, Simulationsdistanz 12.
- **Schlafmechanik**: Wenn 30 % der online Spieler ins Bett gehen, beschleunigt die Nacht. Der Server verwendet das eigene Plugin [NoPhantomSleep](https://GitHub.com/Rain-Serenity/NoPhantomSleep). In der Nacht genügt ein Rechtsklick auf ein Bett, um die gesamte Nacht zu überspringen, ohne dass Phantoms spawnen.
- **Inventar beim Tod behalten**: Aktiviert; nach dem Tod verlierst du keine Gegenstände aus deinem Inventar.

## Welt- und Survival-Systeme

### 1. Teleportation und Zuhause

Der Server bietet verschiedene nützliche Teleportationsbefehle, mit denen du zwischen Orten hin- und herreisen kannst, und du kannst dir eigene Zuhause einrichten.

- **Häufige Befehle**:
    - `/back`: Zur letzten Position zurückkehren.
    - `/dback`: Zum Todesort zurückkehren.
    - `/home`: Zu deinem Zuhause teleportieren.
    - `/homes`: Deine Zuhause anzeigen.
    - `/sethome`: Ein Zuhause setzen.
    - `/removehome`: Ein Zuhause löschen.
    - `/spawn`: Zum Spawnpunkt teleportieren.
    - `/tpa`: Einem anderen Spieler eine Teleportationsanfrage senden.
    - `/tpahere`: Einen anderen Spieler bitten, zu dir zu teleportieren.
    - `/rtp`: Zufällige Teleportation.

- **Nutzungsbeschränkungen**:
    - Jeder Spieler kann bis zu 8 Zuhause setzen.
    - Eine `/tpa`-Anfrage ist 60 Sekunden lang gültig.
    - Nach `/rtp` musst du 10 Minuten warten, bevor du es erneut verwenden kannst. Der zufällige Landepunkt liegt in der Overworld im Bereich von 3.200 ~ 32.000 Blöcken vom Zentrum.

- **Teleportationsschutz**: Nach der Teleportation erhältst du 5 Sekunden Unverwundbarkeit. Wenn du jedoch in dieser Zeit Blöcke zerstörst oder mit ihnen interagierst, endet der Schutz vorzeitig.

### 2. Grundstücke

Der Server bietet ein Grundstückssystem. Spieler können Grundstücke kaufen und entsprechende Rechte festlegen, um ihre Gebäude und Gegenstände zu schützen.

**Grundlegende Grundstücksparameter:**

| Punkt                                | Wert                |
|:-------------------------------------|:--------------------|
| Maximale Anzahl Grundstücke          | 8                   |
| Maximale Größe je Grundstück         | 512 × 512 × 256     |
| Höhenbereich                         | -64 ~ 320           |
| Abstand zwischen Grundstücken        | Mindestens 8 Blöcke |
| Auswahlwerkzeug / Werkzeug für Infos | Holzhacke / Schnur  |
| Preis pro Block                      | 0,05 Spielmünzen    |

**Rechte und Nutzungsregeln:**

- **Standardrechte**: In Grundstücken ist PvP standardmäßig verboten, Explosionen sind jedoch standardmäßig erlaubt. Der Grundstückseigentümer kann die einzelnen Rechte bei Bedarf anpassen.
- **Vertrauenswürdige Spieler hinzufügen**: Mit `/res padd` kannst du anderen Spielern Rechte zum Bauen, Zerstören, für Container und zur Interaktion geben, aber nicht die Rechte für PvP und Feuerlegen.
- **Vollständiges Vertrauen**: Wenn du vollständige Verwaltungsrechte vergeben möchtest, verwende `/res pset <ID> admin true`.
- **Nicht verfügbare Rechte**: Fliegen, Sprunghöhe, Erfahrung/Gegenstände behalten, Backups, Zeit und Wetter, Heilung und Grundstücks-Chat können nicht aktiviert werden, auch nicht mit Grundstücks-Admin-Rechten.
- **Handelsregeln**: Vermietung und Verkauf von Grundstücken sind deaktiviert, und beim Löschen eines Grundstücks werden die für den Kauf ausgegebenen Münzen nicht erstattet.

### 3. Wirtschaftssystem

Der Server verfügt über ein einfaches Wirtschaftssystem. Spieler können durch Handel zwischen Spielern, den globalen Markt und System-Ankäufe Spielmünzen erhalten.

**Währung und Überweisungen:**

- **Währungssymbol**: `￥`.
- **Startguthaben**: Neue Spieler beginnen mit 100 Spielmünzen.
- **Guthabenlimit**: Kein Limit, Dezimalwerte werden unterstützt.
- **Überweisungsgebühr**: Bei Überweisungen mit `/pay` werden 3 % Gebühren erhoben, die vom Zahlenden zusätzlich getragen werden.

**Globaler Markt:**

Mit `/gmp market gui` öffnest du den globalen Markt und kannst dort mit anderen Spielern handeln. Jede Transaktion unterliegt einer Steuer von 5 %.

**System-Ankäufe:**

- Mit `/sell gui` öffnest du das Verkaufsmenü.
- Lege die verkaufbaren Gegenstände in das Menü; nach dem Schließen des Menüs werden sie automatisch verkauft.
- Für Reparaturen wird keine Gebühr erhoben.
- Bei der Verschrottung von Maschinen wird ein Teil der Materialien zurückgegeben.

**Vom System-Shop verkaufbare Gegenstände:**

| Gegenstand     | Preis | Gegenstand                | Preis    |
|:---------------|:------|:--------------------------|:---------|
| Rohkupfer      | 0,60  | Smaragderz                | 25,00    |
| Roheisen       | 1,20  | Herz des Meeres           | 50,00    |
| Rohgold        | 1,60  | Netheritbarren            | 90,00    |
| Kohleerz       | 2,80  | Diamantblock              | 108,00   |
| Rohkupferblock | 5,40  | Verzauberter Goldapfel    | 200,00   |
| Roheisenblock  | 10,80 | Tiefenschieferkohleerz    | 250,00   |
| Diamant        | 12,00 | Tiefenschiefer-Smaragderz | 680,00   |
| Rohgoldblock   | 14,40 | Schwerer Kern             | 2.500,00 |

::: tip Achtung
Die Verkaufspreise im System-Shop werden noch angepasst. Wenn du einen Preis für unangemessen hältst oder andere Vorschläge hast, melde dich gerne beim Management-Team.
:::

### 4. Chatsystem

Der Server verwendet einen einheitlichen Chat-Kanal, damit die Spieler miteinander kommunizieren können. Um übermäßiges Spammen und zu viele Chat-Nachrichten zu vermeiden, gelten folgende Beschränkungen:

- **Sprechkühlzeit**: Nach jeder Nachricht musst du 2 Sekunden warten.
- **Nachrichtenlänge**: Eine Nachricht darf höchstens 100 Zeichen enthalten.
- **Schnellanzeige**:
    - `[inv]`: Das eigene Inventar anzeigen.
    - `[ender]`: Die eigene Endertruhe anzeigen.
    - `[item]`: Den Gegenstand in der Hand anzeigen.
- **Mute-Einschränkung**: Während eines Mutes können auch chatbezogene Befehle wie `/me`, `/tell` und `/msg` nicht verwendet werden.

## Drosselungs-Einstellungen

Um zu verhindern, dass in manchen Regionen zu viele Entities existieren und die Servereffizienz beeinträchtigen, hat der Server für bestimmte Entities Beschränkungen für Anzahl und Verarbeitungsfrequenz festgelegt.

Dieser Mechanismus besteht aus zwei Teilen: **Verarbeitungen pro Tick (limit)** und **maximale Existenzzahl (removal)**. Ersteres steuert die Verarbeitungsfrequenz, Letzteres die maximale Anzahl der Entities.

### 1. Verarbeitungen pro Tick (limit)

`limit` steuert, wie viele Entities einer bestimmten Art innerhalb einer einzelnen Folia-Region pro Tick maximal verarbeitet werden können.

- **Auslöser**: Wenn die Anzahl der Entities dieser Art in der Region den Wert `limit` überschreitet, greift die Drosselung.
- **Verarbeitung**: Pro Tick werden nur die festgelegte Anzahl von Entities verarbeitet; die Verarbeitung der übrigen Entities wird in diesem Tick übersprungen.
- **Einfaches Beispiel**: Angenommen, `limit = 100` und in der Region befinden sich 300 Entities derselben Art, dann werden pro Tick höchstens 100 verarbeitet. Bei gleichmäßiger Verteilung wird jedes Entity durchschnittlich nur alle 3 Ticks verarbeitet.

### 2. Maximale Existenzzahl (removal)

`removal` begrenzt die maximale Anzahl von Entities einer bestimmten Art in einer einzelnen Folia-Region.

- **Auslöser**: Wenn die Anzahl der Entities dieser Art in der Region den Wert `removal` überschreitet, greift die Entfernung.
- **Entfernung**: Der Server entfernt zuerst die am frühesten generierten Entities, bis die Zahl unter `removal` sinkt.
- **Zweck**: Entities sollen sich nicht unbegrenzt in derselben Region ansammeln, um Speicherverbrauch und Rechenlast durch zu viele Entities zu reduzieren.

### 3. Konkrete Einstellungen

Hier sind die derzeitigen Verarbeitungsfrequenzen und Anzahlbeschränkungen für verschiedene Entities auf dem Server:

| Entity                      | Verarbeitungen pro Tick (limit) | Maximale Existenzzahl (removal) |
|-----------------------------|---------------------------------|---------------------------------|
| Zombifizierter Piglin       | 100                             | 400                             |
| Blaze                       | 80                              | 320                             |
| Magmawürfel                 | 80                              | 320                             |
| Schleim                     | 100                             | 400                             |
| Ghast                       | 20                              | 80                              |
| Hexe                        | 60                              | 240                             |
| Witherskelett               | 80                              | 320                             |
| Enderman                    | 60                              | 240                             |
| Ertrunkener                 | 80                              | 320                             |
| Guardian                    | 80                              | 320                             |
| Zombie                      | 120                             | 480                             |
| Skelett                     | 120                             | 480                             |
| Creeper                     | 100                             | 400                             |
| Spinne                      | 100                             | 400                             |
| Endermite                   | 20                              | 80                              |
| Schwein                     | 120                             | 480                             |
| Kuh                         | 120                             | 480                             |
| Schaf                       | 120                             | 480                             |
| Huhn                        | 150                             | 600                             |
| Hase                        | 80                              | 320                             |
| Pferd                       | 30                              | 120                             |
| Wolf                        | 30                              | 120                             |
| Katze                       | 30                              | 120                             |
| Ozelot                      | 10                              | 40                              |
| Papagei                     | 10                              | 40                              |
| Dorfbewohner                | 100                             | 200                             |
| Eisengolem                  | 60                              | 240                             |
| Fallengelassener Gegenstand | 300                             | 1.200                           |
| Erfahrungskugel             | 300                             | 1.200                           |
| Rüstungsständer             | 120                             | 480                             |
| Rahmen                      | 400                             | 480                             |
| Leuchtender Rahmen          | 400                             | 480                             |
| Boot                        | 60                              | 240                             |
| Lore                        | 60                              | 240                             |
| TNT                         | 60                              | 240                             |
| Pfeil                       | 120                             | 480                             |
| Schneeball                  | 120                             | 480                             |
| Feuerwerksrakete            | 60                              | 240                             |
| Enderperle                  | 20                              | 80                              |
| Fallender Block             | 60                              | 240                             |
