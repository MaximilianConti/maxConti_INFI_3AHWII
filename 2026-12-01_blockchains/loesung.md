# Lösung — SA-01: Blockchain als Datenbank

Abgabe zur Aufgabe `2026-12-01_blockchains` / `SA-01-blockchain-als-datenbank` (INFI, 3AHWII X).  
Ordner: `2026-12-01_blockchains/`

| Datei | Inhalt |
| --- | --- |
| `aufgabe.md` | Aufgabenstellung aus dem Lehrer-Repository (`GRG-INFI`) |
| `lesson.html` | Prepared Lesson **SA-01 · Blockchain als Datenbank** |
| `chain.ts` | SQLite-Blockchain (`block`, `tx`), Hashing, Merkle-Baum, Mining, `kettePruefen()` und Erweiterung `ketteReparieren()` |
| `demo.ts` | Demo-Ablauf (Angriff + fehlgeschlagener Einzel-Fix + Vollreparatur mit Zeitmessung bei Schwierigkeit 4) |
| `chain_test.ts` | 12 Deno-Tests (10 Originaltests + 2 Tests für `ketteReparieren()`) |
| `loesung.md` | Schriftliche Ausarbeitung aller Beispiele und Aufgaben aus `aufgabe.md` und Abschnitt 10 |

---

## Beispiel 1: Eine Kette Block für Block prüfen

Vorgelegte Tabelle:

| idx | prev_hash | merkle_root | nonce | hash |
| --- | --- | --- | --- | --- |
| 0 | `000…000` | `a41f…` | 9812 | `000945…` |
| 1 | `000945…` | `7c02…` | 856 | `0001b6…` |
| 2 | `0001b6…` | `e9d3…` | 4791 | `0006a0…` |
| 3 | `0001b6…` | `51aa…` | 2205 | `000d45…` |

### a) Defekter Block und Prüfregel

**Block 3** (`idx = 3`) ist defekt. Man erkennt das ohne jedes Vorwissen über Kryptografie durch einen einfachen Textvergleich der Spalten `prev_hash` und `hash`: Block 3 speichert als `prev_hash` den Wert `0001b6…`, also den `hash` von **Block 1**, obwohl sein unmittelbarer Vorgänger **Block 2** den `hash` `0006a0…` hat (dadurch verweisen sowohl Block 2 als auch Block 3 auf Block 1).

**Prüfregel (in einem Satz):** Bei einer gültigen Blockchain muss für jeden Block mit `idx > 0` das Feld `prev_hash` exakt mit dem Feld `hash` des unmittelbar vorhergehenden Blocks (`idx - 1`) übereinstimmen (und bei Block `0` dem Genesis-Nullhash `000…000` entsprechen).

### b) Korrektur von `prev_hash` in Block 3, neu zu berechnende Felder & Abhängigkeitskette

Wenn jemand `prev_hash` in Block 3 auf den richtigen Hash von Block 2 (`0006a0…`) korrigiert, müssen zwei weitere Felder von Block 3 neu berechnet werden:

1. **`nonce`:** Weil `prev_hash` Teil des Block-Headers ist, verliert die bisherige `nonce` (`2205`) ihre Gültigkeit; beim **Proof of Work (Mining)** muss eine neue `nonce` gesucht werden, bis der resultierende Block-Hash wieder mit der geforderten Anzahl führender Hex-Nullen beginnt.
2. **`hash`:** Durch den geänderten `prev_hash` (und die neue `nonce`) ändert die **Hashfunktion (SHA-256)** wegen des Lawineneffekts den gesamten Hash des Block-Headers, sodass auch das Feld `hash` in Block 3 (`000d45…`) neu berechnet und ersetzt werden muss (`merkle_root` bleibt hingegen unverändert, solange die Transaktionen in Block 3 gleich bleiben).

**Warum der Bezug zu Block 2 (und etwaigen Folgeblöcken) nicht zusammenpasst:**

- **Rückblick auf den Widerspruch mit Block 2:** In der vorgelegten Tabelle zeigten Block 2 (`hash = 0006a0…`) und Block 3 (`prev_hash = 0001b6…`) beide auf Block 1. Entweder war Block 2 ein **verwaister Block** eines konkurrierenden **Forks** (sodass Block 2 gar nicht in diese lineare Kette gehörte), oder Block 2 wurde nachträglich zwischen Block 1 und Block 3 eingefügt, ohne Block 3 anzupassen. Da Blöcke nur rückwärts auf den Vorgänger-Hash verweisen, bleibt Block 2 rechnerisch zwar unverändert, wenn man nur Block 3 korrigiert — aber in einer bestehenden Kette `0 → 1 → 2 → 3` bricht umgekehrt jede Änderung an Block 2 sofort den Verweis in Block 3, und jede Neuberechnung von Block 3 macht durch seinen neuen `hash` (ungleich `000d45…`) alle auf Block 3 folgenden Blöcke (`Block 4`, `Block 5`, …) ungültig.

**Abhängigkeitskette als Pfeile:**

```text
Kette der Vorgänger-Verweise (rückwärts):
Block 0 (hash: 000945…) ◀── prev_hash ── Block 1 (hash: 0001b6…) ◀── prev_hash ── Block 2 (hash: 0006a0…) ◀── prev_hash ── Block 3 (neuer hash ≠ 000d45…) ◀── prev_hash ── [Block 4 …]

Abhängigkeiten bei Änderung von prev_hash in Block 3 (vorwärts):
hash(Block 2) = "0006a0…"
   └──▶ prev_hash (Block 3) geändert
           └──▶ Block-Header (Block 3) ändert sich
                   └──▶ alte nonce (2205) ungültig ──▶ Mining findet neue nonce
                           └──▶ neuer hash (Block 3) ≠ "000d45…"
                                   └──▶ prev_hash eines jeden Folgeblocks (Block 4 …) passt nicht mehr
```

### c) Warum ein `UPDATE` auf `betrag` in `tx` nie lokal bleibt

In einer klassischen relationalen Datenbank verändert ein `UPDATE` nur die jeweilige Zeile in der Tabelle `tx`, ohne dass andere Tabellenzeilen dies bemerken. In der Blockchain verändert der geänderte `betrag` jedoch sofort den Transaktions-Hash (SHA-256) und dadurch auch die **Merkle-Wurzel (`merkle_root`)** des zugehörigen Blocks, wodurch der gespeicherte Block-`hash` nicht mehr zum Block-Header passt. Selbst wenn ein Angreifer diesen Block durch erneutes **Proof-of-Work-Mining** samt neuer `nonce` und neuem `hash` „repariert", verweist der `prev_hash` des direkt folgenden Blocks weiterhin auf den alten Hash, sodass der manipulierte Block **und alle nachfolgenden Blöcke** bis zur aktuellen Spitze der Kette neu gemint werden müssen.

*(Ausführungsnachweis mit `deno task demo` siehe unten im Abschnitt „Nachweis im Beispielprojekt“.)*

---

## Beispiel 2: Selbsttest im WÜ-Format

| # | Aussage | Bewertung |
| - | --- | --- |
| A | Eine Blockchain ist eine append-only Datenbank: Zeilen werden angehängt, nicht geändert. | **Zutreffend (✔)** |
| B | Ein Block-Hash sichert die Transaktionsdaten, weil im Hash die Beträge im Klartext stehen. | **Falsch (✘)** |
| C | Die Merkle-Wurzel eines Blocks ändert sich, sobald ein einziger Betrag im Block geändert wird. | **Zutreffend (✔)** |
| D | Ein 51-%-Angreifer muss nur einen Block neu minen, danach ist die Kette wieder gültig. | **Falsch (✘)** |

**Begründung (mit Glossar-Begriffen):**

- **A ist zutreffend:** Eine Blockchain arbeitet als **Append-only Ledger**: Im normalen Betrieb gibt es weder `UPDATE` noch `DELETE`, sondern neue Transaktionen werden in neuen Blöcken angehängt (Korrekturen erfolgen als Gegenbuchungen).
- **B ist falsch:** Eine **Hashfunktion (SHA-256)** ist einwegig und erzeugt eine 256-Bit-Prüfsumme fester Länge über den Block-Header — im Hash stehen keine Klartextbeträge und er ist keine Verschlüsselung.
- **C ist zutreffend:** Die **Merkle-Wurzel** fasst alle Transaktions-Hashes eines Blocks im **Merkle-Baum** paarweise zusammen; wegen des Lawineneffekts von SHA-256 verändert bereits eine minimale Betragsänderung das Blatt und damit die gesamte Wurzel.
- **D ist falsch:** Jeder Folgeblock enthält den Hash seines Vorgängers im Feld `prev_hash`. Bei einem **51-%-Angriff** muss der Angreifer den manipulierten Block **und alle Folgeblöcke** neu minen und zusätzlich gemäß der **Konsensregel (Nakamoto)** die ehrliche Kette in der aufgewendeten Arbeit überholen.

---

## Beispiel 3: Transfer — Blockchain oder relationale Datenbank?

### a) Entscheidung für beide Fälle

#### Fall 1: Sportverein (4.000 Mitglieder, ein Büro, eine Steuerberaterin) → **Relationale Datenbank**

1. **Schreibrechte & Vertrauen (kein Misstrauens-Szenario):** Alle berechtigten Schreibenden (Vereinsbüro und Steuerberaterin) handeln im Auftrag derselben Organisation und vertrauen einem zentralen Betreiber bzw. Administrator. Eine verteilte **Konsensregel** ohne zentralen Administrator brächte keinen Mehrwert, würde aber unnötig Komplexität, Latenz und Betriebskosten erzeugen.
2. **Löschpflicht (DSGVO) & Änderungsbedarf:** Mitgliederdaten, Bankverbindungen und Anwesenheiten sind personenbezogene Daten, die bei Fehlern per `UPDATE` berichtigt und nach einem Vereinsaustritt gemäß DSGVO (Recht auf Löschung) per `DELETE` entfernt werden müssen. Ein **Append-only Ledger** kennt kein `DELETE` und widerspräche dieser gesetzlichen Löschpflicht unmittelbar.

*(Zusätzlich erlaubt eine relationale Datenbank mit 4.000 Datensätzen schnelle SQL-Auswertungen per `JOIN`/`GROUP BY` bei minimalen Kosten pro Schreibvorgang.)*

#### Fall 2: Logistikverband (Kühlkette über 40 Speditionen ohne gegenseitiges Vertrauen) → **Blockchain** (verteiltes Append-only Ledger)

1. **Konfliktparteien & Schreibrechte:** Die 40 beteiligten Speditionen sind Konkurrenten und misstrauen einander; keine einzelne Partei darf als zentraler Datenbank-Administrator allein über Schreibrechte oder nachträgliche Änderungen verfügen, weil sonst im Schadensfall Kühlketten-Protokolle heimlich verfälscht werden könnten. Eine Blockchain schafft **Integrität**, **Auditierbarkeit** und lückenlose **Provenienz**, da jeder **Knoten (Node)** ein eigenes geprüftes Replikat hält.
2. **Unveränderliche Nachweiskette (Append-only):** Für Haftungsfragen müssen Übergaben und Zustandseinträge dauerhaft und fälschungssicher protokolliert bleiben; statt rückwirkender Änderungen per `UPDATE`/`DELETE` braucht es eine lückenlose Historie (allfällige Korrekturen bleiben als Gegenbuchungen sichtbar). *(Hinweis aus der Praxis: Statt energieintensivem öffentlichen Proof of Work bietet sich hier ein Konsortiums-Verfahren mit moderatem Energiebedarf an, und vorab müssen **Governance** und Teilnehmeranreize geklärt werden, damit das Projekt nicht wie TradeLens an fehlender Branchen-Zusammenarbeit scheitert.)*

### b) Temperaturmessungen „direkt on-chain“ — Kernproblem und Alternative

- **Kernproblem (Oracle-Problem):** Eine Blockchain garantiert zwar die **Unverändertheit (Integrität)** ab dem Zeitpunkt, zu dem ein Wert in der Kette steht, nicht aber die **Richtigkeit / Echtheit** der Daten vor dem Schreiben (**Oracle-Problem**). Wenn ein manipulierter oder defekter Temperatursensor (das Oracle) falsche Messwerte liefert (z. B. konstant 4 °C trotz ausgefallener Kühlung), speichert die Kette lediglich eine unveränderliche Falschaussage („**On-Chain** heißt nicht automatisch wahr“). Zudem würde das laufende Schreiben hochfrequenter Sensordaten direkt in die Kette den monoton wachsenden Speicher unnötig aufblähen.
- **Alternative:** Die eigentlichen Temperaturmessreihen werden **off-chain** (z. B. in einer normalen Datenbank oder Zeitreihendatenbank) gespeichert, während **on-chain** nur ein kryptografischer **Hash (SHA-256)** bzw. eine **Merkle-Wurzel** der Messreihe zusammen mit einem Zeitstempel und der digitalen Signatur eines geeichten, manipulationssicheren Sensors abgelegt wird. Dadurch bleibt das Datenvolumen on-chain minimal, und trotzdem lässt sich jede nachträgliche Manipulation an den Off-Chain-Messwerten sofort über den Hashvergleich nachweisen.

### c) 30 % Rechenleistung vs. 51 % bei sechs Bestätigungen

- **Warum bei 30 % Hashrate eine Transaktion mit sechs Bestätigungen praktisch unumkehrbar ist:** Nach der **Konsensregel (Nakamoto)** gilt stets die Kette mit der meisten aufgewendeten Arbeit („längste Kette“). Um eine bereits sechs Blöcke tief bestätigte Transaktion mittels **Reorg** und **Double Spending** rückgängig zu machen, müsste der Angreifer den Block der Transaktion **und alle sechs Folgeblöcke** — sowie alle neuen Blöcke, die das restliche Netz während dieses Wettlaufs erzeugt — schneller neu minen als die ehrlichen 70 % der **Hashrate**. Da die ehrliche Mehrheit im Mittel mehr als doppelt so schnell neue Blöcke findet (70 % gegenüber 30 %), wächst der Rückstand des Angreifers erwartungsgemäß immer weiter; die Erfolgswahrscheinlichkeit fällt mit jeder weiteren **Bestätigung** exponentiell ab, sodass **Finalität** nach sechs Bestätigungen zwar wahrscheinlich (nicht absolut), aber praktisch unumkehrbar ist.
- **Welche Bedingung sich bei 51 % ändert:** Erreicht der Angreifer mehr als 50 % (z. B. 51 %) der gesamten **Hashrate**, übertrifft seine erwartete Blockrate jene aller übrigen Miner zusammen (51 % > 49 %). Damit holt er im Erwartungswert jeden beliebigen Rückstand auf, kann eine längere alternative Kette erzwingen (**51-%-Angriff**), beliebig viele Bestätigungen per Reorg verdrängen und **Double Spending** durchführen — auch wenn er für den betroffenen Block und alle Folgeblöcke weiterhin die volle Proof-of-Work-Arbeit leisten muss.

---

## Zusatz aus Lesson-Abschnitt 10 („Jetzt du!“) & Code-Erweiterung

### 1. Vorhersage (Betrag der 2. Transaktion in Block 1 von `5` auf `6` ändern)

- **Tabelle `tx`:** Nur die Spalte `betrag` in der Zeile `(block_idx = 1, position = 1)` ändert sich von `5` auf `6`; `block_idx`, `position`, `von` und `an` bleiben unverändert.
- **Tabelle `block`:** Durch ein bloßes `UPDATE` auf `tx` ändert sich in `block` zunächst **kein einziges Feld** — genau diese Abweichung zwischen neu berechneter Merkle-Wurzel aus `tx` und gespeichertem `merkle_root` in `block` deckt `kettePruefen()` auf. Beim anschließenden Neu-Minen von Block 1 ändern sich `merkle_root`, `nonce` und `hash` von Block 1 (`idx`, `zeit` und `prev_hash` von Block 1 bleiben gleich); in Block 2 muss dann `prev_hash` auf den neuen Hash von Block 1 nachgezogen werden (wodurch auch `nonce` und `hash` von Block 2 neu zu minen sind).

### 2. Erwartete Proof-of-Work-Versuche (`16^d`)

- **Schwierigkeit 5 (`d = 5`):** $16^5 = 1\,048\,576$ erwartete Versuche im Mittel.
- **Schwierigkeit 7 (`d = 7`):** $16^7 = 268\,435\,456$ erwartete Versuche im Mittel.

### 3. Zuordnung in `chain_test.ts`

Der Test `"Mining findet eine nonce, deren Hash mit Nullen beginnt"` (`chain_test.ts`, Zeilen 59–69) prüft genau das Mining-Verfahren aus Punkt 2 (dort mit Schwierigkeit `3`, also `16^3 = 4.096` erwarteten Versuchen).

### 4. Nachweis im Beispielprojekt (`deno task demo` & `deno task test`)

Zusätzlich zum Originalablauf wurde in `chain.ts` die Funktion `ketteReparieren(db, abBlockIndex, schwierigkeit)` implementiert (inklusive zweier neuer Tests in `chain_test.ts` sowie Zeitmessung bei Schwierigkeit 4 in `demo.ts`).

Beobachtete Ausgabe von `deno task demo`:

```text
1) Drei Blöcke anlegen (Schwierigkeit 3 → 3 Hex-Nullen)

  Block 0: nonce= 1156 hash=000469286157…  (1 Tx)
  Block 1: nonce= 5127 hash=000b44a48e97…  (2 Tx)
  Block 2: nonce= 2816 hash=000280d5a793…  (3 Tx)

2) Prüfung der unveränderten Kette
   ok=true · Blöcke=3 · Fehler=0

3) Angriff: Betrag in Block 1 von 30 auf 9999 ändern
   ok=false
   · Block 1: merkle_root passt nicht zu den Transaktionen

4) Reparaturversuch: Block 1 neu minen (Angreifer mit Rechenleistung)
   Block 1 neu: nonce=4 hash=000a5ff9652c…
   ok=false
   · Block 2: prev_hash verweist nicht auf Block 1

5) Fazit: Reparatur kostet Block 1 UND alle Folgeblöcke.
   Genau das ist der Preis, den ein Angreifer zahlen muss.

6) Erweiterung: ketteReparieren() ab Block 1 bei Schwierigkeit 4 (4 Hex-Nullen)
   repariert=2 Blöcke · Dauer=28 ms · ok=true

  Block 0: nonce= 1156 hash=000469286157…  (1 Tx)
  Block 1: nonce=11688 hash=00005c304434…  (2 Tx)
  Block 2: nonce= 6335 hash=000033a68362…  (3 Tx)
```

Beobachtete Ausgabe von `deno task test`:

```text
running 12 tests from ./chain_test.ts
...
ok | 12 passed | 0 failed (69ms)
```
