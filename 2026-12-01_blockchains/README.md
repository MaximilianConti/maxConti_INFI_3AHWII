# UE 2026-12-01 — Blockchain als Datenbank (SA-01)

**Fach:** INFI · **Klasse:** 3AHWII X · **Thema:** Blockchain als Append-only-Datenbank, Merkle-Baum, Proof of Work & Konsens  
**Lesson:** `lesson.html` (Prepared Lesson SA-01 aus `unterricht/SA-01-blockchain-als-datenbank/`)

→ Vollständige Lösung in [`loesung.md`](./loesung.md).

## Aufgaben

1. **Beispiel 1 (Kette Block für Block prüfen):** Defekten Block identifizieren, Prüfregel formulieren, neu zu berechnende Felder & Abhängigkeitskette als Pfeile darstellen, Nicht-Lokalität eines `UPDATE` auf `tx.betrag` erklären.
2. **Beispiel 2 (Selbsttest im WÜ-Format):** Vier Aussagen (A–D) bewerten und mit Glossar-Begriffen begründen.
3. **Beispiel 3 (Transfer):** Sportverein vs. Logistikverband (relationale DB vs. Blockchain), Oracle-Problem & Off-Chain/Hash-Alternative, Sechs-Bestätigungen-Regel bei 30 % vs. 51 % Hashrate.
4. **Zusatz & Code-Erweiterung:** Abschnitt 10 („Jetzt du!“) + `ketteReparieren()` in `chain.ts` samt Tests und Zeitmessung bei Schwierigkeit 4.

## Dateien

| Datei | Zweck |
| --- | --- |
| `README.md` | Diese Übersicht |
| `aufgabe.md` | Aufgabenstellung aus dem Lehrer-Repository |
| `lesson.html` | Interaktive HTML-Lesson (SA-01) |
| `chain.ts` | Blockchain-Implementierung in SQLite + `ketteReparieren()` |
| `demo.ts` | Demo-Ablauf inkl. Reparatur-Benchmark (Schwierigkeit 4) |
| `chain_test.ts` | Testsuite (12 Tests: 10 Original + 2 Reparaturtests) |
| `loesung.md` | Ausführliche Ausarbeitung aller Aufgabenteile |
| `deno.json` | Aufgaben-Tasks (`demo`, `test`) |
| `deno.lock` | Lockfile für Deno-Abhängigkeiten |

## Ausführen

```bash
deno task demo    # Zeigt Kette, Angriff, Einzel-Reparaturfehler & ketteReparieren()
deno task test    # 12 passed | 0 failed
```
