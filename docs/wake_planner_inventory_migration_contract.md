# Wake Planner: vollständiges Inventar und Old→Core-State-Migrationsvertrag

**Inventar-Version:** 1.0.0
**Stand:** 2026-08-04
**Repository:** `Levtos/ha_wake_planner`
**Issue:** [Levtos/ha_wake_planner#34](https://github.com/Levtos/ha_wake_planner/issues/34)
**Issue-Agent:** `agent:codex`
**Inventarbasis:** verifizierter GitHub-Default-Branch `main`, SHA `90d17f5c3367df53a66705ca418870c3cbea2ed9`
**Geltungsbereich:** vollständiges Code-, Test- und Funktionsinventar sowie ein dokumentarischer Old→Core-State-Vertrag. Keine Runtime-, Test-, HA-, Registry-, Release- oder Cutover-Änderung.

## 1. Zweck, Quellen und Entscheidungsgrenze

Dieses Dokument hält den aktuell implementierten Wake Planner reproduzierbar fest. Der Code und der unveränderte Testbestand dieses Repository-Stands sind die technische Bestandsquelle. Der Zielrahmen wird nur aus den bereits getroffenen, verlinkten Entscheidungen abgeleitet:

- [ADR 0002 – GitHub-only Governance](https://github.com/Levtos/control/blob/main/docs/adr/0002-github-only-governance.md) und die versionierten Regeln unter [`control/docs/`](https://github.com/Levtos/control/tree/main/docs);
- [Levtos/control#30](https://github.com/Levtos/control/issues/30), insbesondere die Wake-Planner-Flotte und die Gates;
- [Levtos/benni-core-state#21](https://github.com/Levtos/benni-core-state/issues/21) und der gemergte, dokumentarische [PR #23](https://github.com/Levtos/benni-core-state/pull/23), Merge-SHA `cd1db2fd0670c2695a653db1bbdb5eb7648bb6d0`;
- [Levtos/benni-core-state#24](https://github.com/Levtos/benni-core-state/issues/24), das Wake- und Sleep-Implementierung ausdrücklich nicht vorzieht;
- [Levtos/benni-core-state#25](https://github.com/Levtos/benni-core-state/issues/25), das die kanonischen Entity-, Domain-, `unique_id`- und Mapping-Entscheidungen erst noch treffen muss;
- [Levtos/benni-core-state#26](https://github.com/Levtos/benni-core-state/issues/26), das den späteren internen Wake-Planning-Shadow beschreibt;
- [`docs/architecture/2026-08-02-core-state-decision-delta.md`](https://github.com/Levtos/benni-core-state/blob/main/docs/architecture/2026-08-02-core-state-decision-delta.md).

Dieses Inventar ist keine neue fachliche Entscheidung. Es erfindet daher insbesondere keine kanonischen Core-State-Entity-IDs, Domains, `unique_id`s, Attribute oder finalen Mapping-Schlüssel. Jede solche Abhängigkeit verweist ausdrücklich auf [#25](https://github.com/Levtos/benni-core-state/issues/25).

### Nicht Bestandteil von #34

- Das bestehende Modul bleibt erhalten; es wird weder entfernt noch archiviert und nicht in Core State integriert.
- Es gibt keinen Core-State-Runtime-Code, kein Consumer-Cutover, keine Registry-Änderung, keinen Home-Assistant-Reload und keinen Restart.
- Es gibt keine Test- oder Codekorrektur. Der Testlauf ist ausschließlich unveränderter Baseline-Nachweis.
- Es gibt kein Release, kein HACS-Update und keinen HACS-Mirror-/Tag-Schritt.
- [benni-core-state#25](https://github.com/Levtos/benni-core-state/issues/25) und [#26](https://github.com/Levtos/benni-core-state/issues/26) werden nicht vorgezogen.
- `provisional_sleep`, `inferred_sleep`, `waking` und das Core-State-Bio-Modell werden nicht aus dem bestehenden Wake Planner behauptet oder abgeleitet.

## 2. Repository- und Paketinventar

| Bereich | Datei/Pfad | Bestandsfunktion | Status der Aussage |
|---|---|---|---|
| Integrationseinstieg | `custom_components/wake_planner/__init__.py` | Config-Entry-Setup, Coordinator-Lifecycle, Plattformen, Services, WebSockets, Panel und Update-Listener | aktueller Code |
| Konfiguration | `config_flow.py`, `flow.py` | User- und Options-Flow sowie Selector-/Normalisierungshelfer | aktueller Code |
| Konstante Verträge | `const.py` | Domain, Config-Schlüssel, Defaults, Service-/WS-Namen, Zustände, Dataclasses | aktueller Code |
| Regelaufbereitung | `util.py` | Default-Regeln, Parsing und Legacy-Weekly-/Shift-Migration | aktueller Code |
| Regelentscheidung | `rule_engine.py` | Regelmatching, Priorität, Tagesentscheidung, Next-Wake und Kalenderkonflikt | aktueller Code |
| Laufzeit | `coordinator.py` | 60-Sekunden-Refresh, 30-Tage-Berechnung, Runtime-Mutationen, Events | aktueller Code |
| Kalender | `calendar_source.py`, `calendar_cache.py` | HA-Kalender-Lesezugriff, Marker/Skip-Auswertung, Cache und Status | aktueller Code |
| Feiertage | `holiday_source.py` | Kalender- und manuelle Feiertage sowie Wochenendprojektion | aktueller Code |
| Persistenz | `storage.py` | HA-`Store`-Namespace und Version 1 | aktueller Code |
| Entities | `entities.py`, `sensor.py`, `binary_sensor.py` | zwei Sensoren und zwei Binary-Sensoren pro Person | aktueller Code |
| Services | `services.py`, `services.yaml`, `services_impl.py` | sieben Runtime-Serviceoberflächen | aktueller Code |
| WebSocket | `websockets_impl.py` | zehn Panel-/API-Kommandos | aktueller Code |
| Panel | `panel.py`, `frontend/wake-planner-panel.js` | statisches Vanilla-JS-Panel mit vier Tabs und WS-Schreibpfaden | aktueller Code |
| Übersetzung | `strings.json`, `translations/de.json`, `translations/en.json` | Config-/Options-/Entity-/Service-Texte | aktueller Code |
| Distribution | `manifest.json`, `hacs.json`, `.github/workflows/hacs-release.yml` | HACS-Metadaten und zentraler Stable-Release-Workflow | aktueller Code |
| Historie | `CHANGELOG.md` | veröffentlichte Versionshistorie bis `1.1.3` | Release-Historie, kein vollständiger Contract |

`__init__.py` stellt `sensor` und `binary_sensor` als Plattformen bereit. Beim Setup wird pro Config Entry ein `WakePlannerCoordinator` erstellt, der gespeicherten Runtime-Zustand lädt und nach dem HA-Start aktualisiert. Panel, Services und WebSockets werden integrationsweit registriert. Beim Unload werden Plattformen und Coordinator entfernt; Panel-/Static-Registrierung, Services und WebSocket-Registrierung werden nicht vollständig rückabgewickelt. Ein Entry-Update löst einen Reload über den Listener aus.

## 3. Config-Flow und Options-Flow

### 3.1 User-Config-Flow

`config_flow.py` verwendet Flow-Version 1 und bricht ab, wenn bereits ein Config Entry existiert. Der User-Schritt erzeugt einen Entry mit:

- leerer Personenliste;
- optionalem regulärem Kalender (`calendar_entity`);
- optionalem Feiertagskalender (`holiday_calendar_entity`).

Die Kalenderauswahl kommt aus den aktuell verfügbaren HA-`calendar.*`-Entities. Nicht gesetzte oder leere Werte werden normalisiert. Personen, Regeln und die vollständige Wake-Planung werden nicht im User-Schritt erfasst.

### 3.2 Options-Flow

Der Options-Flow hat zwei Schritte:

1. `calendar`: regulärer Kalender und Feiertagskalender;
2. `special_rules`: `holiday_behavior` und manuelle Feiertags-/Urlaubsdatumswerte.

Der Flow arbeitet auf der Zusammenführung aus Entry-Daten und Optionen und ersetzt die von ihm verwalteten Werte. Die Helper in `flow.py` kapseln Selector-Erzeugung und Normalisierung; die dortigen Kalender-Entity-IDs werden bei Fehlern als leere Auswahl behandelt.

Nicht über den sichtbaren Options-Flow als vollständige globale Konfiguration geführt werden unter anderem Wake-Regex, Skip-Titel und ein globaler Konfliktwert. Diese Werte kommen aus Entry-/Optionsdaten und werden im Runtime-Code defensiv mit Defaults versehen. Das ist eine bestehende Implementierungsgrenze, keine neue Zielentscheidung.

### 3.3 Personen- und Regelkonfiguration

Personen werden primär über Panel-WebSockets, Services oder gespeicherte Entry-/Optionsdaten verwaltet. Eine Person enthält mindestens:

- `slug`, `name` und optional `person_entity_id`;
- `rules`;
- `wake_window_minutes` mit Default 5;
- `routine_duration_minutes` mit Default 60;
- `calendar_conflict_behavior` mit Fallback `warn_only`.

Die `person_entity_id` wird als Identitäts-/UI-Metadatum gespeichert. Der aktuelle Regel- und Coordinator-Code verwendet keinen Personen-Zustand als zusätzliche Schlaf-/Aufwachquelle.

`util.py` migriert Legacy-Daten nur beim Fehlen von `rules`:

- `shift_cycle` wird in wöchentliche Slot-Regeln mit `cycle_*`-Feldern übertragen;
- `weekly_profile` wird in eine Regel mit den aktiven Wochentagen übertragen;
- ohne Regeln werden die drei Default-Regeln erzeugt.

Legacy-Felder bleiben im Rohobjekt erhalten, sind aber nach der Migration nicht die primäre Regelquelle.

## 4. Regel-, Quellen- und Entscheidungsinventar

### 4.1 Konstante Werte und Datenmodelle

`const.py` definiert unter anderem:

- Domain `wake_planner`, Modul-ID `wake_planner`, Version `1.1.3`;
- Storage-Schlüssel `wake_planner_<suffix>` und WebSocket-Typen `wake_planner/<command>`;
- Panel-Pfad `wake_planner`;
- Config-Schlüssel für Personen, Kalender, Wake-Pattern, Skip-Titel, Wake-Fenster, Routine und Konfliktverhalten;
- `holiday_behavior` mit `skip` oder `weekend_profile`;
- `WakeState`: `scheduled`, `skipped`, `overridden`, `holiday`, `inactive`;
- `WakeDecision` mit Wake-Zeit, Zustand, Entscheidungsquelle, Begründung, Feiertagsname, Skip-/Override-Information, Next-Wake, Fenster, gematchter Regel und Kalenderkonfliktfeldern;
- `RuntimePersonState` mit `skip_next`, `override_time` und `override_until`;
- sieben Service-Aktionen und die Event-ID `wake_planner_wake_triggered`.

Die Hilfsfunktionen erzeugen bestehende Old-IDs deterministisch aus Modul, Entry-ID, Personen-Slug und Entity-Schlüssel. Diese IDs werden unten nur als aktueller Bestand dokumentiert; daraus wird kein Core-State-Mapping abgeleitet.

### 4.2 Default- und Custom-Regeln

`util.py` erzeugt bei leerer Regelkonfiguration:

| Regel | Priorität | Wochentage | `on_holiday` | Wake |
|---|---:|---|---|---|
| `profile_weekday` | 100 | Montag–Freitag (`0..4`) | `false` | 07:00 |
| `profile_weekend` | 110 | Samstag/Sonntag (`5,6`) | nicht gesetzt | 09:30 |
| `profile_holiday` | 90 | Montag–Freitag (`0..4`) | `true` | 09:30 |

Eine Regel kann folgende Bedingungen und Aktionen enthalten:

- `enabled`, `name`, `priority`, `action` (`wake` oder `skip`);
- Wochentage;
- inklusiver Datumsbereich `date_from`/`date_to`;
- einzelne `specific_dates`;
- Wochenintervall mit `week_interval` und `week_anchor`;
- Zyklus mit `cycle_anchor`, `cycle_length`, `cycle_slot` und `length`;
- `on_holiday` und optional `wake_time`.

Fehlerhafte Regelobjekte werden beim Parsing übersprungen. Fehlende Wake-Zeit bei einer Wake-Regel macht die Regel ungültig. Leere Auswahlfelder für Wochentage oder spezifische Daten werden als keine Einschränkung behandelt, nicht als „nie passend“.

### 4.3 Regelmatching und Priorität

`rule_engine.py` verlangt für alle gesetzten Bedingungen eine Übereinstimmung:

- deaktivierte Regeln matchen nicht;
- Wochentag und inklusiver Datumsbereich müssen passen;
- `specific_dates` muss den Tag enthalten, falls gesetzt;
- Wochenintervalle werden relativ zum Montag der Anchor-Woche berechnet und akzeptieren nur nichtnegative, ganzzahlige Intervalle;
- Zyklen verwenden den Tagesoffset zum Anchor modulo Zykluslänge und prüfen den Slotbereich;
- `on_holiday` muss zur Feiertagskarte passen.

Passende Regeln werden nach `(priority, name)` aufsteigend sortiert; die niedrigste Priorität gewinnt, bei Gleichstand der Name. Die Tagesentscheidung hat diese Reihenfolge:

1. aktives zeitliches Override;
2. `skip_next` für den aktuellen Tag;
3. Kalender-Skip;
4. Kalender-Wake-Marker;
5. Feiertagskarte und passende Regel;
6. Regel-Aktion `skip`;
7. Regel-Aktion `wake` mit optionaler Kalenderkonfliktbehandlung;
8. ohne Treffer `inactive` beziehungsweise Feiertagszustand.

Ein Override gewinnt vor `skip_next`. Ein Kalender-Wake wird direkt als geplante Entscheidung verwendet und läuft nicht noch einmal durch die Early-Conflict-Anpassung. Das ist aktuelles Verhalten und muss im Shadow als eigener Vergleichspfad sichtbar bleiben.

### 4.4 Wochentage, Wochenende und Feiertags-/Profilwahl

Die Feiertagskarte markiert grundsätzlich jeden Samstag und Sonntag als `Weekend`. Samstag ist damit ausdrücklich Wochenende. Kalender- und manuelle Werktagswerte werden für Werktage ergänzt; die Wochenendmarkierung überschreibt an Wochenendtagen andere Namen.

Auf Werktagsfeiertagen kann die Regel `profile_holiday` matchen. Wenn kein solcher Treffer existiert und `holiday_behavior=weekend_profile` aktiv ist, sucht der Fallback eine aktivierte Wake-Regel mit Samstag (`5`) in ihrer Wochentagsmenge. Bei `holiday_behavior=skip` wird ein Feiertag ohne passende Wake-Regel als Feiertagszustand behandelt. Die aktuelle Umsetzung enthält dadurch keine separate „Sonntag-only“-Semantik.

Die aktuellen Core-State-Entscheidungen beschreiben dieselbe fachliche Grundwahl: nur effektive Werktags-/Wochenendprofile, Feiertag oder Urlaub an einem Werktag als Wochenendfall und Samstag als Wochenende. Ein manueller Profil-Override ist dort ausdrücklich kein Zielverhalten.

### 4.5 Feiertagsquellen, manuelle Datumsbereiche und Urlaubslogik

Es gibt zwei aktive Feiertagsquellen:

1. ein konfigurierter HA-Kalender, aus dem nur All-Day-Ereignisse verwendet werden;
2. `manual_holiday_dates`, das einzelne Daten und Bereiche akzeptiert.

Manuelle Eingaben akzeptieren Komma, Semikolon und Zeilenumbruch sowie Bereiche mit `..`, `/`, `to` oder `bis`. Unterstützt werden ISO-Daten (`YYYY-MM-DD`), kompakte ISO-Daten (`YYYYMMDD`) und monatliche Daten (`MM-DD`/`MMDD`), wobei monatliche Werte für jedes betrachtete Jahr aufgelöst werden. Umgekehrte Bereiche werden getauscht; ungültige Werte werden geloggt und ignoriert.

Der aktuelle Code kennt keine separate `vacation`-Entity, kein eigenes Urlaubsschema und keinen eigenen Urlaubskalenderpfad. Urlaub wird technisch als All-Day-Feiertags-/Abwesenheitsinformation des Feiertagskalenders oder als manuelles Datumsintervall repräsentiert. Deshalb ist „Urlaub“ im Inventar vorhanden, aber die konkrete zukünftige Core-State-Quelle und die Benennung des Contracts bleiben mapping-/fachlich offen und verweisen auf [#25](https://github.com/Levtos/benni-core-state/issues/25) und [#26](https://github.com/Levtos/benni-core-state/issues/26).

### 4.6 Regulärer Kalender, Wake-Marker und Kalender-Cache

`calendar_source.py` liest einen konfigurierten HA-Kalender über `calendar.get_events`; der Zugriff ist read-only. Für jedes Ereignis:

- wird das Datum aus `start`, `start_time` oder `date` bestimmt;
- wird `summary` oder ersatzweise `title` verwendet;
- ein All-Day-Titel, der nach Trim und Lowercase exakt einem konfigurierten Skip-Titel entspricht, erzeugt `skip`;
- ein Regex-Match auf die konfigurierte Wake-Pattern erzeugt eine Wake-Zeit;
- sonst wird bei einem zeitbehafteten Ereignis die früheste Uhrzeit als `early_event_time` gemerkt.

Der Default-Wake-Regex ist `(?:wake:\s*)?(?P<time>[0-2]?\d:[0-5]\d)`. Damit ist `wake: HH:MM` ein unterstützter Marker, aber die Pattern-Suche kann auch eine beliebige passende Uhrzeit im Titel erfassen. Der aktuelle Code erzwingt nicht, dass der Text ausschließlich mit `wake:` beginnt.

Skip-Titel werden aus einer Komma-Liste normalisiert. Ein All-Day-Skip hat Vorrang vor weiteren Auswertungen dieses Ereignisses. Nicht parsebare Titel werden nicht als Wake verwendet, können aber als frühe zeitbehaftete Termine in die Konfliktprüfung eingehen.

Die `CalendarCache`-Struktur ist pro Coordinator und pro `(entity_id, start.isoformat, end.isoformat)` aufgebaut. Sie enthält Ereignisse, monotone Erfolgszeit, Wandzeitpunkt des Erfolgs, letzten Fehler und Fehlerzeitpunkt sowie einen Async-Lock. Der Default-Throttle beträgt 15 Minuten; parallele identische Abfragen werden zusammengeführt. Der Cache ist nicht persistent.

### 4.7 Frühe und kollidierende Termine

Für eine bereits aus einer Regel geplante Wake-Zeit wird ein früher Termin nur berücksichtigt, wenn `early_event_time` strikt vor `wake_time - routine_duration` liegt:

- `ignore`: geplante Wake-Zeit bleibt unverändert und Konfliktfelder bleiben leer;
- `warn_only`: Wake-Zeit bleibt unverändert, aber Begründung und Konfliktmetadaten werden ergänzt;
- `wake_earlier`: vorgeschlagene Wake-Zeit ist `early_event_time - routine_duration`; die Entscheidung wird als `calendar_conflict` markiert und erhält Konfliktzeit, Vorschlag und Zusammenfassung.

Ein Kalender-Wake-Marker und ein Kalender-Skip liegen in der früheren Prioritätsstufe. Der Skip gewinnt gegen Regel- und Wake-Auswertung; ein Kalender-Wake gibt die Kalenderentscheidung direkt zurück. Bei mehreren Kalenderereignissen werden Wake-/Skip-Entscheidungen in Iterationsreihenfolge überschrieben, während der früheste nicht parsebare zeitbehaftete Termin als Early-Event erhalten bleibt. Diese Reihenfolge und die fehlende Konfliktanwendung für einen direkten Kalender-Wake sind Migrationsdetails, keine Annahmen.

### 4.8 30-Tage-Berechnung und 14-Tage-Vorschau

Der Coordinator aktualisiert mindestens minütlich. Für die Tagesentscheidung und den Next-Wake werden ab dem aktuellen Tag bis einschließlich eines 30-Tage-Horizonts Kalender- und Feiertagsdaten geladen. `RuleEngine.next_wake(..., days=30)` sucht den ersten Wake-Kandidaten, der nicht vor `now` liegt.

Der Panel-/WebSocket-Preview-Aufruf `get_schedule` akzeptiert `days` von 1 bis 60, standardmäßig 14. Das Panel lädt 14 Tage. Die Rückgabe pro Datum enthält Datum, Feiertagsname, `is_holiday` und die serialisierten Personenentscheidungen; sie ist keine zweite Regelengine. Der aktuelle Next-Wake ist damit ein 30-Tage-Ausblick, die UI-Vorschau standardmäßig ein 14-Tage-Ausblick.

### 4.9 Runtime-Zustand und Persistenz

Der HA-Store verwendet Version 1 und den Schlüssel `wake_planner_state_<entry_id>`. Persistiert werden nur die Runtime-Felder je Person:

- `skip_next`;
- `override_time`;
- `override_until`.

Beim Laden werden Uhrzeiten und Daten geparst und fehlende Personen-Zustände ergänzt. Persistierte Fehlwerte werden nicht in einer eigenen Reparaturroutine abgefangen; ein Parse-/Strukturfehler kann daher den Coordinator-Updatepfad beeinträchtigen. Regel-, Personen- und globale Konfiguration bleibt Config-Entry-/Options-Speicher. Kalender- und Feiertagscache bleiben im Speicher und werden beim Neustart verloren.

## 5. Panel-, UI- und WebSocket-Flows

### 5.1 Panel und UI

`panel.py` registriert ein Admin-unabhängiges Panel unter `/wake_planner` mit dem statischen Vanilla-JS-Bundle `frontend/wake-planner-panel.js`. Der Cachebuster verwendet die Integrationsversion `1.1.3`. Das Panel hat vier Tabs:

- **Today:** aktueller Zustand, Grund, Next-Wake, Fenster, Routine, Early-Conflict sowie Skip/Override/Clear-Aktionen;
- **Calendar:** 14-Tage-Kalender mit Feiertags-/Wochenendmarkierung;
- **People:** Personen, Profile, Ausnahmen und Custom Rules;
- **Settings:** Kalender, Feiertagsverhalten und manuelle Daten.

Das Panel lädt Zustand nicht bei jedem HA-State-Tick neu, sondern initial und nach eigenen Aktionen beziehungsweise Tab-Aufrufen. Ein Kalender-Zellentipp für einen Tag ist im UI-Text vorhanden, aber kein eigener implementierter Datums-Edit-Flow. Cache-Status und ein Force-Refresh sind im Panel nicht sichtbar.

Der Profil-Editor erzeugt die drei bestehenden Profile und hält Custom Rules. Manuelle Ausnahmen werden als einzelne Regel mit zufälligem `exception_`-Namen und niedriger Priorität angelegt. Der UI-Schalter für das Wochenende weist Samstag und Sonntag aus. Diese UI- und Override-Funktionen werden vollständig inventarisiert; sie sind nicht automatisch Core-State-Zielverhalten.

### 5.2 WebSocket-Kommandos

Alle Kommandos verwenden den Namespace `wake_planner/`:

| Kommando | Semantik |
|---|---|
| `get_state` | globaler Zustand und Personen-Serialisierung |
| `get_schedule` | Vorschau für 1–60 Tage, Default 14 |
| `add_person` | Person anlegen |
| `remove_person` | Person dauerhaft aus der Konfiguration entfernen |
| `update_person` | Personendaten ändern |
| `set_rules` | Personenregeln ersetzen |
| `set_global` | Feiertagskalender, Regelverhalten und manuelle Daten setzen |
| `skip_next` | nächsten aktuellen Tag überspringen |
| `set_override` | Wake-Zeit bis optionalem Datum überschreiben |
| `clear_override` | Override löschen |

Globale Abfragen verwenden den ersten Coordinator; Personenoperationen suchen den Coordinator über Personen-Slug. Unbekannte Personen und nicht geladene Integrationen erzeugen WS-Fehler. Es gibt keinen WebSocket-Befehl für Kalender-Cache-Status oder Force-Refresh.

### 5.3 Services

`services.yaml` und `services_impl.py` stellen sieben Services bereit:

- `skip_next`;
- `set_override`;
- `clear_override`;
- `set_special_rules`;
- `add_person`;
- `remove_person`;
- `set_rules`.

Service-Handler validieren Person/Entry-Auswahl nur teilweise; `set_rules` akzeptiert die Regel-Liste im Wesentlichen durch den Parser. `set_special_rules` arbeitet bei mehreren Entries mit dem ersten Coordinator. Es gibt keinen Kalender-Refresh-Service. `remove_person` ist eine nicht reversible Konfigurationsoperation im aktuellen Modul; im Rahmen dieses Issues wird sie nicht ausgeführt.

## 6. Entities, Events und Attribute

Pro Person werden zwei Sensoren und zwei Binary-Sensoren erzeugt:

| Entity-Funktion | Aktuelle Domain-/ID-Semantik | Zustands-/Attributsemantik |
|---|---|---|
| `wake_state` | Sensor, aktueller Objekt-ID-Vorschlag `wake_planner_<slug>_wake_state`; `unique_id` basiert auf `wake_planner_<entry_id>_<slug>_wake_state` | Enum `scheduled`, `skipped`, `overridden`, `holiday`, `inactive`; bei vorhandener Entscheidung konkrete Zeichenkette, bei Cold Start `None`; `WakeDecision.as_dict()` plus Person und zusätzliche Konfigurationsdiagnostik |
| `next_wake` | Sensor mit Timestamp-Device-Class und analogem Old-`unique_id` | Coordinator-Next-Wake als timezone-aware `datetime`; Attribute aus `WakeDecision.as_dict()` plus Person |
| `wake_needed` | Binary Sensor mit Device-Class `running` und analogem Old-`unique_id` | `on`, wenn Zustand `scheduled` oder `overridden` und `now` innerhalb des inklusiven Wake-Fensters liegt; sonst `off`; Decision-Attribute |
| `holiday_active` | Binary Sensor ohne Device-Class und analogem Old-`unique_id` | `on`, wenn `holiday_name` gesetzt oder `matched_rule_id == profile_holiday`; bei fehlender/kalter Entscheidung `off`; ausgewählte Decision-Diagnostik |

Die tatsächliche Geräte-ID verwendet `(wake_planner, wake_planner_<entry_id>_<slug>)`; die oben genannten Entity-IDs sind Old-Objekt-ID-Vorschläge und keine Core-State-Zielnamen. Die kanonischen Core-State-IDs, Domains, `unique_id`s, Attribute und Legacy-Rebind-Schlüssel bleiben vollständig offen und müssen in [benni-core-state#25](https://github.com/Levtos/benni-core-state/issues/25) beschlossen werden.

### Wake-Event

Der Coordinator feuert `wake_planner_wake_triggered`, sobald `now` innerhalb des Wake-Fensters liegt. Das Event enthält mindestens Person-ID/-Name, Wake-Zeit, `decided_by` und `matched_rule_id`. Ein Set aus `slug:window_start.isoformat()` verhindert Wiederholungen pro Fenster; bei mehr als 200 Einträgen wird auf 100 Einträge verkleinert. Das Event ist daher ein Fenster-/Trigger-Event und keine Behauptung eines Core-State-Bio- oder `waking`-Signals.

## 7. Fehler-, Unavailable-, Stale-, Cache- und Fallback-Semantik

| Situation | Aktuelles Verhalten | Migrationsrelevanz |
|---|---|---|
| Kalender nicht konfiguriert | leere Kalenderentscheidungen; Status `not_configured` | darf nicht stillschweigend als Bio-/Schlafsignal interpretiert werden |
| Kalender-Entity `unavailable`/`unknown` | Same-Range-Cache verwenden, falls vorhanden; sonst leer; Status `unavailable` | Cache- und Qualitätsstatus muss im Shadow sichtbar bleiben |
| Kalender-Servicefehler mit Cache | letzte Events derselben Entity-/Range verwenden; Status `using_cache`/Fehlerdiagnostik | kein stiller Freshness-Beweis |
| Kalender-Servicefehler ohne Cache | leere Events und Fehlerstatus | Regelplanung kann ohne Kalenderereignis weiterlaufen |
| Throttle | 15-Minuten-Sperre pro Entity-/Range-Key; im Speicher vorhandene Daten werden zurückgegeben | kein persistenter Cache und kein Cross-Range-Fallback |
| Stale-Daten | kein Ablauf-TTL; last-known-good kann bis zum Prozessende weiterwirken; Status enthält letzte Erfolgs-/Fehlerzeiten | Shadow muss Datenalter und Fallback-Grund erfassen |
| Feiertagskalender nicht verfügbar | Cache derselben Abfrage falls vorhanden, sonst keine Kalenderfeiertage; Wochenenden bleiben markiert | Wochenendsemantik bleibt unabhängig vom Kalender |
| Manuelle ungültige Daten | ungültige Werte werden ignoriert und debug-geloggt | Verlust einzelner Daten ist im Inventar erkennbar, aber nicht repariert |
| Keine passende Regel | `inactive`, an Feiertagen abhängig vom Verhalten Feiertagszustand/Fallback | kein impliziter Wake |
| Cold Start / fehlende Entscheidung | Entities liefern `None` beziehungsweise `off`; explizite Entity-Verfügbarkeit wird vom HA-Basistyp abgeleitet | Mapping und Unavailable-Contract in #25/#26 klären |
| Persistierter Runtime-Parsefehler | keine separate Repair-/Migrationsroutine | alter Store ist vor Cutover zu erhalten; Fehlerpfad muss im Shadow geprüft werden |
| Event-Deduplizierung | ein Event pro Person/Fenster-Key; Set-Kürzung bei Übergröße | Event-Parität ist separat vom Entity-Paritätsvergleich |

Wichtig: Ein leerer oder gecachter Kalender erzeugt im aktuellen Code keine eigene `stale`-WakeState. Die Kalender-Statuswerte sind über Coordinator-Hilfsmethoden vorhanden, werden aber nicht über den aktuellen WS-State und nicht über Panel-Settings als vollständiger Qualitätsvertrag exponiert. Das ist eine zu dokumentierende Differenz, keine in #34 zu schließende Code-Lücke.

## 8. HACS- und Release-relevante Pfade

- `manifest.json`: Domain `wake_planner`, Version `1.1.3`, Config Flow aktiv, keine Runtime-Abhängigkeiten, `hacs: 1.0.0`, aktueller Documentation-URL-Eintrag zeigt auf `https://github.com/Benni-Ennos/ha_wake_planner` und ist damit nicht identisch mit dem aktiven Repository `Levtos/ha_wake_planner`.
- `hacs.json`: HACS-Name, Root-/Zip-Einstellungen, Mindest-HA-Version `2024.1.0`, Kategorie Integration.
- `.github/workflows/hacs-release.yml`: Tag `v*` oder manuelle Ausführung ruft den wiederverwendbaren Workflow `Levtos/control/.github/workflows/hacs-stable-release.yml@main` auf und übergibt Manifestpfad/Tag.
- `CHANGELOG.md`: letzte dokumentierte Version `1.1.3` vom 2026-06-01; ältere Einträge beschreiben UX-, Standalone- und Extraktionsschritte.

In #34 wurde keiner dieser Releasepfade ausgeführt. Ein späterer HACS-Release bleibt dem versionierten GitHub-Workflow nach Merge und Tag vorbehalten; ein Release ist weder ein Shadow- noch ein Live-/Cutover-Nachweis.

## 9. Vollständiger vorhandener Testbestand und Baseline

Der bestehende Bestand umfasst alle folgenden Testdateien; keine Testdatei wurde geändert:

| Datei | Abgedeckte Bestandsbereiche |
|---|---|
| `tests/conftest.py` | isolierte Pure-Python-Import-Stubs für `const`/`rule_engine` und HA-Stubs für Entity-/Coordinator-Tests |
| `tests/test_rule_engine.py` | Zeit-/Datumsparser, Regelmatching, Wochentage, Deaktivierung, Datumsbereiche, Feiertag, Einzeldaten, Wochenintervalle, Zyklen, Priorität, Skip, Override, Feiertagsfallback, Early-Conflict und Next-Wake |
| `tests/test_calendar_cache.py` | Erstabruf, Throttle, Force-Refresh, Fehler mit/ohne Cache, Unavailable, nicht konfiguriert, Parallelzugriff, Holiday-Range, Filterung, Wochenende und Cache-Fallback |
| `tests/test_coordinator_lookup.py` | Coordinator-Bucket-Suche einschließlich Standalone-Bucket ohne Modul-ID |
| `tests/test_entity_outputs.py` | Old-IDs, `wake_state`, `wake_needed`, `next_wake`, Device-Classes, Enum-Optionen, Zustände und Attribute |
| `tests/test_holiday_source.py` | All-Day-Erkennung, zeitbehaftete Nicht-Feiertage, Datumswerte, Unavailable und Wochenendverhalten |
| `tests/test_holiday_active.py` | `holiday_active`-Truth-Table, Attribute, IDs und Entity-Erzeugung |

### Reproduzierbarer Baseline-Lauf

Ausgeführt im sauberen isolierten Worktree `D:\Dokumente\GitHub\ha_wake_planner-issue34` auf `main`-Basis `90d17f5c3367df53a66705ca418870c3cbea2ed9`, vor der Dokumentationsänderung:

```text
python -m pytest tests/ -q
........................................................................ [ 84%]
.............                                                            [100%]
85 passed in 0.30s
```

Das ist der vollständige vorhandene Testbestand als unveränderter Baseline-Lauf. Es wurden keine Tests korrigiert, keine Runtime-Abhängigkeiten installiert und kein Test als fachliche Änderung angepasst.

## 10. README- und Dokumentstatus

| Dokument | Einordnung für dieses Inventar |
|---|---|
| `README.md` | aktuelle Benutzer-/Installations- und Bedienbeschreibung. Für aktuelle technische Semantik gilt der Code; das README nennt nicht jede Entity, unter anderem `holiday_active`, und ist daher kein vollständiger Contract. |
| `docs/wake_planner_schedule_model.md` | historisches beziehungsweise konzeptionelles Modell. Es beschreibt ältere Weekly-/Marker-Grundlagen und zukünftige Regelideen; für den aktuellen vollständigen Regelbestand nicht normativ. |
| `docs/codebase_review.md` | historischer Review vom 2026-05-17 auf einem älteren Branch. Mehrere Aussagen, etwa zu Umfang, CalDAV/Schlaf-Entities und fehlenden Tests, sind durch den aktuellen Stand überholt. Nicht normativ. |
| `docs/ux_briefing.md` | UX-Briefing und Produktintention, keine Runtime- oder Entity-Quelle. Beschreibend, nicht normativ für die technische Parität. |
| `docs/ux-frontend-standard.md` | ältere Bridge auf einen GitLab-/Svelte-Standard. Der aktuelle Panel-Code ist Vanilla JS; unter ADR 0002 ist der GitLab-Verweis keine aktive Workflow-Quelle. Historisch/nicht normativ für #34. |
| `CHANGELOG.md` | Release-Historie. Normativ nur für dokumentierte Release-Aussagen, nicht als vollständiger aktueller Verhaltensvertrag. |
| `AGENTS.md`, `CLAUDE.md` | kurze lokale Bridges zu den zentralen `control/docs`-Regeln; Workflow-/Governance-Quelle, nicht vollständige Runtime-Semantik. |

Insbesondere werden README- oder ältere Dokumentaussagen nicht als Beleg für `provisional_sleep`, `inferred_sleep`, `waking` oder ein Bio-Modell verwendet. Diese Funktionen sind im aktuellen Wake Planner nicht vorhanden und in den Core-State-Entscheidungen getrennt beziehungsweise später vorgesehen.

## 11. Old→Core-State-Migrationsvertrag

### 11.1 Statuswerte

- **`technisch zu migrieren`**: bestehende automatische Funktion ist als 1:1-Migrationsumfang beschlossen oder als notwendiger technischer Contract-Bestand festgehalten; konkrete Core-State-Mappings können dennoch von [#25](https://github.com/Levtos/benni-core-state/issues/25) abhängen.
- **`beschlossen ersetzt`**: bestehende Funktion ist inventarisiert, aber laut aktueller Entscheidung nicht Zielverhalten des Core-State-Wake-Planners.
- **`fachlich offen`**: aktuelle Quelle, Ziel-API, Ownership oder Semantik ist nicht entschieden; #34 bewahrt die Abhängigkeit, entscheidet sie aber nicht.

Die Spalte „Shadow“ beschreibt ausschließlich das spätere, noch nicht implementierte Parallelverhalten. „Cutover“ und „Rollback“ sind Gate-Beschreibungen und keine in #34 ausgeführten Aktionen.

### 11.2 Vertragstabelle

| aktuelle Funktion | belegte Codequelle und Datei | Eingänge und Quellen | Regel- und Prioritätsverhalten | Storage-/Cache-Verhalten | aktueller Output | Entity-, Event-, Service- oder WebSocket-Semantik | vorhandener Testbeleg | zukünftiger Owner | zukünftige Contract-Rolle beziehungsweise API | Shadow-Verhalten | späteres Cutover-Verhalten | Rollback-Verhalten | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Personen- und globale Konfiguration | `config_flow.py`, `flow.py`, `util.py`, `coordinator.py` | Config Entry, Options, Panel/WS, Services | Person Rules werden beim Update geparst; fehlerhafte Einzelregeln werden übersprungen | Config-Entry-/Options-Speicher; kein eigener Cache | `PersonConfig`, globale Kalender-/Holidaywerte | Config-/Options-Flow, `add_person`, `update_person`, `set_global`, `set_special_rules`, `set_rules` | `test_coordinator_lookup.py`, Regeltests | Core State für automatische Wake-Konfiguration; UI-/Config-Owner noch zu klären | stabiler interner Konfigurationscontract; konkrete IDs/Attribute in [#25](https://github.com/Levtos/benni-core-state/issues/25) | alte Konfiguration weiter auswerten und neue automatische Entscheidung daneben berechnen; Differenzen je Person/Datum/Rundungsgrund speichern | nach Mapping-/Paritäts-Gates Consumer und Konfigurationsleser auf Core-State-Contract umstellen; keine Änderung in #34 | alte Entry-/Optionsdaten und alter Planner bleiben erhalten; Routing auf Old zurückstellen | technisch zu migrieren |
| Personenidentität und Slug | `util.py`, `coordinator.py`, `entities.py`, `websockets_impl.py` | Name, optional `person_entity_id`, Slug | Slug wird normalisiert; Kollisionen erhalten `_2`-Suffix | nur Config-Entry; Runtime-State keyed by Slug | `PersonConfig.slug`, Entity-/Event-Personenfelder | Old-Entity-/WS-/Service-Adressierung verwendet Slug | `test_entity_outputs.py` | Core State nach #25; Legacy-Rebind-Schlüssel offen | kanonische Personenreferenz plus explizite Old-Rebind-Tabelle, ohne ID-Erfindung | Old-Slug und Core-Schlüssel parallel protokollieren; keine Registry-Mutation | Rebind erst nach #25; temporäre Old-Referenz für Rollback erhalten | auf Old-Slug/Old-Entity routen, gespeicherten Runtime-State nicht löschen | technisch zu migrieren |
| Wochentagsprofile | `const.py`, `util.py`, `rule_engine.py`, Panel-Profileditor | Wochentage, Wake-Zeit, `on_holiday`, Priorität | Default `profile_weekday` 100, Montag–Freitag, nicht Feiertag; niedrigere Priorität gewinnt | keine persistente Entscheidungs-Cache; Config in Entry/Options | `scheduled`/`inactive` und Wake-Zeit | `wake_state`, `next_wake`, `wake_needed`, Panel/WS/Services | `test_rule_engine.py`, `test_entity_outputs.py` | Core-State interner Wake Planner in [#26](https://github.com/Levtos/benni-core-state/issues/26) | 1:1 automatische Tagesentscheidung; endgültige Entity-/Attribute-API aus #25 | für gleiche Eingaben parallel rechnen; Output, Rule-ID, Reason und Timestamp vergleichen | nach Shadow-Parität und [control#30](https://github.com/Levtos/control/issues/30)-Gates Core-State-Output verwenden | Old Planner als Fallback/Reverse-Routing beibehalten, bis Live Verified | technisch zu migrieren |
| Wochenendprofil und Samstag | `const.py`, `util.py`, `holiday_source.py`, `rule_engine.py` | Wochentag, Weekend-Karte, `profile_weekend` | Samstag (`5`) und Sonntag (`6`) sind Wochenende; Default-Wochenendregel Priorität 110 | Feiertagskarte im Laufzeitfenster; kein persistenter Cache der Entscheidung | Wochenend-Wake oder Feiertags-/Inactive-State | gleiche Old-Entities, Preview und Eventpfade | `test_rule_engine.py`, `test_holiday_source.py`, `test_holiday_active.py` | Core State #26 | 1:1 Samstag-als-Wochenende-Contract | mit identischem Datum und lokaler Zeitzone vergleichen; Samstag explizit als Paritätsfall | Core-State-Ergebnis an Consumers binden, ohne Saturday-Semantik neu zu interpretieren | Old-Ergebnis wieder aktivieren | technisch zu migrieren |
| Feiertagsprofilwahl | `rule_engine.py`, `holiday_source.py`, `util.py` | Holiday-Map, `on_holiday`, `holiday_behavior` | `profile_holiday` Priorität 90; `skip` oder `weekend_profile`; Wochenende überschreibt andere Feiertagsnamen | Holiday-Cache nur im Speicher | `holiday`, `scheduled` mit Holiday-Fallback oder regulärer Wake | `holiday_active`, `wake_state`, Preview, WS-State | `test_rule_engine.py`, `test_holiday_active.py`, `test_holiday_source.py` | Core State #26 | 1:1 Feiertag/Werktag- und Wochenendprofilwahl; Mapping in #25 offen | getrennte Vergleichsfelder für Holiday-Quelle, Name, Auswahl und Regel-ID | Core-State-Contract nach Gate übernehmen; Old Holiday-Fallback für Rollback behalten | Old Holiday-Map und Verhalten wieder verwenden | technisch zu migrieren |
| Feiertagskalender | `calendar_source.py`, `holiday_source.py`, `calendar_cache.py` | HA-`calendar.*`, All-Day-Events | nur All-Day-Events erzeugen Feiertage; Events werden nach Datum zusammengeführt | per Entity/Range, 15-Minuten-Throttle, last-known-good same range, nicht persistent | Holiday-Map und Cache-Status | Config/Options, `get_state`-Globalwerte; kein eigener WS-Status-/Refresh-Befehl | `test_calendar_cache.py`, `test_holiday_source.py` | Core State #26 mit Quelle noch zu präzisieren; Mapping #25 | fachlich gleiche Holiday-Input-/Quality-Semantik, Ziel-API noch offen | Quelle, Cache-Status, Alter, Fehler und verwendete Fallbacks neben Old berechnen | erst nach festgelegtem Source-/Quality-Contract umstellen | Old CalendarSource/Cache weiter verfügbar; Core-State-Ergebnis nicht erzwingen | technisch zu migrieren |
| Manuelle Feiertags- und Urlaubsdatumsbereiche | `holiday_source.py`, `config_flow.py`, `coordinator.py` | einzelne Daten, Bereiche, ISO-/Monatsformate | manuelle Werktage werden Holiday; Wochenenden bleiben `Weekend`; ungültige Werte werden ignoriert | nicht separat persistent; Config-Wert in Entry/Options | Holiday-Map, Holiday-Name `Manual holiday` | Options-Flow, `set_global`, Panel Settings | `test_holiday_source.py` | Core State #26, genaue Urlaub-/Holiday-Contractrolle offen | 1:1 Datums-/Bereichsauflösung, solange #25/#26 keine andere Quelle beschließen | gleiche Eingabe normalisieren und Diff bei Daten/Namen dokumentieren | Core-State-Datenquelle verwenden; Old bleibt für Rollback | alte manuelle Daten unverändert weiterverwenden | technisch zu migrieren |
| Eigene Urlaubsquelle | keine eigene `vacation`-Implementierung im aktuellen Code | nur Holiday-Calendar/Manual-Date als faktische Repräsentation | keine separate Prioritäts- oder Namenssemantik | wie Holiday-Quelle | kein eigenständiger Vacation-Output | kein Vacation-Service/WS/Entity | kein spezifischer Testbeleg | fachlicher Core-State-Owner und Quelle offen; [#25](https://github.com/Levtos/benni-core-state/issues/25) | erst nach Entscheidung einen Contract benennen; keine neue Entity-ID in #34 | nur vorhandene Old-Repräsentation schatten; keine erfundene Vacation-Metrik | erst nach fachlicher Entscheidung | Old Holiday-/Manual-Pfade unverändert behalten | fachlich offen |
| Datumsbereiche und Einzeldaten | `rule_engine.py`, `util.py` | `date_from`, `date_to`, `specific_dates` | inklusiv; spezifische Daten und übrige Bedingungen werden gemeinsam geprüft | Regeldefinition in Config; kein Entscheidungs-Cache | Regel-ID, Wake/Skip oder Inactive | Entities/Preview/WS serialisieren Decision, nicht eigene Datumsentity | `test_rule_engine.py` | Core State #26 | 1:1 Regel-Contract | datumsbezogene Regelmatch-Diffs pro Tag und Person | nach Parität Core-State-Regelmatch nutzen | Old-Regelengine erneut aktivieren | technisch zu migrieren |
| Wochenintervalle | `rule_engine.py`, `util.py`, Panel-Advanced-Rule-UI | `week_interval`, `week_anchor`, lokales Datum | Wochen seit Anchor-Montag müssen nichtnegativ und durch Intervall teilbar sein | Config-Regel; kein Cache | passende Regel oder Inactive | Panel/WS `set_rules`; Decision-Attribute | `test_rule_engine.py` | Core State #26, API-Form noch offen | vorhandene Intervallsemantik 1:1 abbilden | Testfälle mit Anchor-/Intervallgrenzen parallel vergleichen | Core-State-Regel übernehmen, wenn Contract in #26 bestätigt | Old-Regelengine/Config wieder verwenden | technisch zu migrieren |
| Zyklen und Slots | `rule_engine.py`, `util.py`, Panel-Advanced-Rule-UI | `cycle_anchor`, `cycle_length`, `cycle_slot`, `length` | Tagesoffset modulo Zykluslänge; Slot muss im Bereich liegen | Config-Regel; kein Cache | passende Regel, Wake/Skip oder Inactive | Panel/WS-Regelmutationen; keine eigene Entity | `test_rule_engine.py` | Core State #26, 1:1-API und Priorität ausdrücklich gegenprüfen | als bestehende automatische Regel semantisch spiegeln; keine neue Cycle-Entity annehmen | Grenzfälle/Slot-/Anchor-Diff und Reason protokollieren | erst nach expliziter Paritätsfreigabe in Core-State-Ruleset aufnehmen | Old-Cycles weiter auswerten | technisch zu migrieren |
| Kalender-Wake-Marker | `const.py`, `calendar_source.py`, `coordinator.py` | regulärer HA-Kalender, Eventtitel, konfigurierbares Regex | Kalender-Wake kommt vor Holiday-/Rule-Match und wird direkt geplant | Regular-Calendar-Cache same range | `scheduled`, `decided_by=calendar`, Wake-Zeit, Summary | Old Entities, `wake_planner_wake_triggered`, Preview, Calendar-Quelle | `test_calendar_cache.py`, Early-Conflict-Tests in `test_rule_engine.py` | Core State #26 mit Mapping #25 | 1:1 zeitlicher Kalender-Input; finaler API-/Attribute-Name offen | Marker-Parsing, Date/Timezone, Direct-Calendar-Precedence und Output vergleichen | Core-State-Kalenderoutput erst nach Paritätsgate als Consumer-Quelle | Old CalendarSource bleibt lesbar und aktivierbar | technisch zu migrieren |
| Skip-Titel und Kalender-Skip | `calendar_source.py`, `const.py` | All-Day-Summary, Skip-Titel-Liste | exakter normalisierter Titel erzeugt Calendar-Skip; vor Regelprüfung | Regular-Calendar-Cache | `skipped`, `decided_by=calendar` | Entities/Preview; kein separater Skip-Event | `test_rule_engine.py`, `test_calendar_cache.py` | Core State #26, Ziel-API offen | 1:1 Skip-Input und Priorität | Skip-Grund und Titel als Shadow-Diff ausweisen | Consumer nach Parität auf Core-State-Skip | Old Skip-Pfad als Rollback | technisch zu migrieren |
| Früher Kalendertermin / Konflikt | `const.py`, `rule_engine.py`, `coordinator.py` | frühestes nicht parsebares zeitbehaftetes Event, Routine-Dauer, Konfliktmodus | nur vor `wake-routine`; `ignore`, `warn_only`, `wake_earlier`; Direct Calendar-Wake umgeht Apply | Calendar-Cache; Decision nicht persistent | Wake-Zeit, Reason, `calendar_conflict_*`, `suggested_wake_time` | Entities/Preview/Trigger-Event und Person-Konfiguration | `test_rule_engine.py`, `test_entity_outputs.py` | Core State #26; Trace-/Reason-Schema noch offen | 1:1 Konflikt- und Begründungscontract, ohne erfundene Trace-ID | alte und Core Entscheidung plus Grenzbedingung/Timestamp vergleichen | erst nach Trace-/Mapping-Gate als Quelle verwenden | Old-Konfliktmodus zurückschalten | technisch zu migrieren |
| Konfigurierbare 06:00-Untergrenze | keine Implementierung in aktuellem Wake-Planner-Code; nur Zielhinweis in [control#30](https://github.com/Levtos/control/issues/30)/[#26](https://github.com/Levtos/benni-core-state/issues/26) | fachlicher Zielwert, aktuelle Old-Quelle fehlt | keine Old-Regel/Const; README enthält lediglich ein 06:00-Beispieltermin | kein Old-Storage/Cache | kein aktueller Output | keine Old-Entity/Service/WS-Semantik | kein spezifischer Testbeleg | Core State #26 nach fachlicher/technischer Ausgestaltung; Mapping #25 falls öffentlich | erst beschließen, ob und wie die Floor-API den automatischen Planner begrenzt | Old liefert „nicht vorhanden“; Shadow darf keinen erfundenen Old-Vergleich behaupten | erst nach #26-Implementierung und Paritätsentscheidung | auf Old-Verhalten ohne Floor zurückfallen | fachlich offen |
| Manuelles `skip_next` | `coordinator.py`, `services_impl.py`, `websockets_impl.py`, UI | Service, WS oder Panel-Aktion, Person | hat Vorrang nach aktivem Override, nur am aktuellen Tag | HA-Store pro Entry/Person, bis verarbeitet/gespeichert | `skipped`, `skip_active=true` | `skip_next` Service und WS; Entity-/Preview-Output | `test_rule_engine.py`, `test_entity_outputs.py` | kein automatisches Core-State-Ziel; Old-UI/Control-Lifecycle offen | falls künftig benötigt, separat entschiedener User-Control-Contract; nicht als Bio-State | im Shadow als Old-only Override markieren und nicht in automatische Core-Parität einrechnen | keine automatische Übernahme; UI-/Control-Cutover erst nach eigener Entscheidung | Old-Service/Store reaktivieren | beschlossen ersetzt |
| Zeitliches manuelles Override | `coordinator.py`, `services_impl.py`, `websockets_impl.py`, UI | Override-Zeit und optionales Enddatum | aktives Override gewinnt vor Skip und Regeln | HA-Store pro Entry/Person | `overridden`, Wake-Fenster und Decision-Attribute | `set_override`/`clear_override`, Panel, Entities/Preview | `test_rule_engine.py`, `test_entity_outputs.py` | kein automatisches Core-State-Ziel laut Entscheidungen; User-Control-Owner offen | kein automatischer Wake-Profile-Contract; falls gewünscht separate fachliche Entscheidung | Old-Wert nur als Old-only-Divergenz und nicht als Core Bio-/Wake-Plan-Eingang | nicht in den automatischen Core-State-Shadow übernehmen; später separat behandeln | Old-Override und Store vollständig behalten | beschlossen ersetzt |
| Runtime-Store | `storage.py`, `coordinator.py` | Skip-/Override-Felder je Person | beeinflusst die Decision-Prioritätsstufen | Store-Version 1, nicht Cache-persistent; kein Repairpfad | Runtime-Person-State | indirekt über Entities, Services, WS | `test_rule_engine.py` | Core State #26 für automatischen Shadow-State; konkrete Persistenz-/ID-Rolle in #25 offen | Shadow muss Old-Store unverändert lesen/markieren, nicht löschen | parallele Berechnung ohne Old-Store-Mutation | Rebind nur nach Persistenz-/Rollback-Entscheidung | Store behalten und Old-State nutzen | technisch zu migrieren |
| `wake_state` | `entities.py`, `const.py` | Coordinator-Decision | direkte Abbildung des Old-State | keine Entity-Persistenz; Coordinator-Data | Enum fünf Werte oder `None` bei fehlender Decision | Sensor, Old-`unique_id`, `WakeDecision.as_dict()` | `test_entity_outputs.py` | Core State nach #25, Berechnung #26 | kanonischer State-Contract; ID/Domain/`unique_id`/Mapping offen in #25 | Old/Core State und Attribute parallel vergleichen; kein Rebind | nach #25/#26 und Paritäts-/Cutover-Gates Consumer auf kanonischen Contract | Old Entity/Consumer-Referenz und Runtime weiter aktivieren | technisch zu migrieren |
| `next_wake` | `entities.py`, `coordinator.py`, `rule_engine.py` | 30-Tage-Suche, lokales `now` | erster Kandidat >= `now`, Holiday/Skip/Inactive werden übersprungen | Coordinator-Daten; kein persistenter Next-Wake-Cache | timezone-aware Timestamp oder `None` | Timestamp-Sensor, Preview- und WS-Output | `test_rule_engine.py`, `test_entity_outputs.py` | Core State #26, kanonisches Mapping #25 | 30-Tage-Planungsoutput; API/ID offen | gleiche Zeit-/Timezone-/Horizontwerte und Reason vergleichen | Consumer nach Gate auf Core-State-Next-Wake umstellen | Old Next-Wake weiter verwenden | technisch zu migrieren |
| `wake_needed` | `entities.py` | Decision-State und aktuelles lokales `now` | nur `scheduled`/`overridden` plus inklusives Fenster | keine Persistenz | Boolean on/off | Binary Sensor, `running`, Decision-Attribute | `test_entity_outputs.py` | Core State #26 berechnet Wake-Plan; kanonisches public Mapping #25 | aus Core-State-Wake-Window ableiten, nicht als Bio-/Waking-Signal umdeuten | Boolean plus Fenstergrenzen/Reason parallel vergleichen | Consumer erst nach Paritäts-/Cutover-Gate rebind | Old Binary Sensor wieder nutzen | technisch zu migrieren |
| `holiday_active` | `entities.py`, `holiday_source.py` | `holiday_name` oder `matched_rule_id == profile_holiday` | Holiday-/Weekend-/Manual-Map plus Profilregel | keine eigene Persistenz; Holiday-Cache im Speicher | Boolean on/off, bei Cold Start off | Binary Sensor ohne Device-Class, Decision-Diagnostik | `test_holiday_active.py`, `test_entity_outputs.py` | Core State #26, Mapping #25 | Holiday-/Profile-Kontext-Contract; endgültige ID/Attribute offen | holiday source, name und profile reason separat vergleichen | Consumer erst nach Contract-Entscheidung umstellen | Old Holiday-Active weiter liefern | technisch zu migrieren |
| Wake-Trigger-Event | `coordinator.py`, `const.py` | Decision-Fenster und `now` | einmal je Person/Fenster-Key, Set-Limit 200→100 | nur Prozessspeicher, nicht persistent | Event-Payload mit Person, Wake, Quelle, Rule-ID | `wake_planner_wake_triggered` | kein eigener Event-Test im vorhandenen Bestand; indirekte Decision-/Entity-Tests | Core State/Apply-/Event-Owner und Payload noch offen; #25/#26 | kanonisches Event nur nach expliziter API-Entscheidung; kein `waking`-Claim | Old event und möglicher Core event getrennt beobachten, keine Doppel-Aktion | Event-Consumer erst nach Event-/Trace-Gate umstellen | Old Event weiter abonnierbar/reaktivierbar | fachlich offen |
| 14-Tage-Panel-/WS-Vorschau | `coordinator.py`, `websockets_impl.py`, `frontend/wake-planner-panel.js` | `days` 1–60, Default 14, dieselbe Regel-/Quellenlogik | pro Datum und Person serialisierte Decision | während Berechnung, kein eigener Cache | Schedule-Liste mit Datum/Holiday/Decisions | `get_schedule`, Calendar-Tab | `test_rule_engine.py`; kein Panel-/WS-End-to-End-Test | Core State #26 liefert Planungsdaten; UI/API-Owner und Mapping #25 offen | menschenlesbare Preview-API ohne erzwungene Entity-ID | Old/Core Schedule pro Tag diffen, UI bleibt Old | UI erst nach stabiler API-/Cutover-Entscheidung umstellen | Old WS/Panel weiter verwenden | fachlich offen |
| Cache-/Quality-Diagnostik | `calendar_cache.py`, `holiday_source.py`, `coordinator.py` | Servicezustand, Fehler, last success, Cache-Hit | beeinflusst Datenquelle, nicht direkt Rule-Priorität | same-range last-known-good; nicht persistent; kein TTL | Status `ok`, `using_cache`, `unavailable`, `error`, `not_configured`, Zeiten | Coordinator-Statusmethode; nicht vollständig über WS/UI | `test_calendar_cache.py`, `test_holiday_source.py` | Core State #26; Quality-/Trace-Contract offen | Stale-/Fallback-/Error-Metadaten als expliziter Contract | Old/Core Input-Quality und verwendete Datenbasis vergleichen | erst nach Quality-/Trace-Gate Consumer-Status rebind | Old Quality-Pfad als sichere Rückfallebene behalten | fachlich offen |

### 11.3 Was 1:1 übernommen werden soll

Nach den aktuellen Entscheidungen ist als automatische Wake-Planner-Funktion 1:1 zu bewahren beziehungsweise technisch zu migrieren:

- Datum-/Zeitplanung und `next_wake`-Suche;
- Wochentags-/Wochenendwahl einschließlich Samstag als Wochenende;
- Datumsbereiche, Einzeldaten, Wochenintervalle und vorhandene Zyklusregel-Semantik, soweit [#26](https://github.com/Levtos/benni-core-state/issues/26) die technische Abbildung bestätigt;
- Feiertags- und die aktuell als Holiday-Daten repräsentierte Urlaubslogik;
- automatische Holiday-/Weekend-Profilwahl;
- reguläre Kalender-Wake-Marker, Kalender-Skip und die Early-Conflict-Entscheidung;
- bestehende Fehler-, Cache- und Fallback-Informationen als beobachtbare Shadow-/Quality-Daten;
- die automatisch erzeugten Planungsoutputs `wake_state`, `next_wake`, `wake_needed` und `holiday_active`, deren finale Core-State-IDs und Mappings erst in [#25](https://github.com/Levtos/benni-core-state/issues/25) festgelegt werden.

„1:1“ bedeutet hier semantische Parität des bestehenden automatischen Verhaltens. Es bedeutet nicht, dass alte Entity-IDs ungeprüft zu neuen Core-State-IDs erklärt werden.

### 11.4 Ausdrücklich ersetzt oder nicht als Ziel übernommen

- Manuelle Profil-Overrides (`skip_next` und zeitliche Profil-/Wake-Overrides) werden vollständig inventarisiert, aber nicht als automatischer Core-State-Wake-Plan übernommen. Ihre spätere User-Control-/UI-Rolle ist separat zu entscheiden.
- Der Wake Planner ist keine Quelle für `provisional_sleep`, `inferred_sleep`, `waking`, Schlafphasen, Bio-State oder das Core-State-Bio-Modell.
- README-/historische Aussagen zu früherem Schlaf-Tracking, CalDAV-Writeback oder älteren Legacy-Architekturen sind kein aktueller Migrationsumfang, wenn sie im aktuellen Code nicht vorhanden sind.
- Es werden keine alten IDs, Domains, `unique_id`s oder Registry-Einträge in neue Core-State-Namen umbenannt, bevor [#25](https://github.com/Levtos/benni-core-state/issues/25) abgeschlossen ist.

### 11.5 Shadow-, Cutover- und Rollback-Gates

Der spätere Ablauf ist:

1. **Zuerst [benni-core-state#25](https://github.com/Levtos/benni-core-state/issues/25):** kanonische IDs, Domains, `unique_id`s, Attribute und Legacy-Rebind-Schlüssel beschließen.
2. **Danach [benni-core-state#26](https://github.com/Levtos/benni-core-state/issues/26):** den internen Wake-Planning-Shadow mit den hier inventarisierten Eingängen, Regeln, Fallbacks und Vergleichsfeldern implementieren.
3. **Shadow-Parität:** Old Planner bleibt aktiv und unverändert; Core State berechnet parallel. Unterschiede werden mit Person, Datum, Input-/Cache-Qualität, Regel-ID, Priorität, Reason, Wake-Zeit, State und Timestamp dokumentiert. Manuelle Old-only Overrides werden separat gekennzeichnet.
4. **Weitere Gates:** [control#30](https://github.com/Levtos/control/issues/30), der Shadow-Paritäts-Gate und der spätere Cutover-Gate müssen erreicht sein. [ha_wake_planner#35](https://github.com/Levtos/ha_wake_planner/issues/35) und die spätere Archivierung sind nachgelagert.
5. **Cutover:** erst nach den technischen und Bennis Live-Gates werden Consumers und gegebenenfalls UI-/Event-Abnehmer auf die beschlossenen Core-State-Contracts rebinded. Das ist nicht in #34 passiert.
6. **Rollback:** bis zur Live Verified-/Cutover-Freigabe bleiben Old-Integration, Konfiguration, Runtime-Store, Old-Entity-Referenzen, Services und Eventpfad als Rückfallebene erhalten. Bei Core-State-Error, Unavailable oder unklarer Parität wird auf den Old-Pfad zurückgeroutet; keine Old-Objekte werden vor dem Gate gelöscht.

## 12. Offene Mapping- und Semantikfragen

1. Welche kanonischen Core-State-Entity-IDs, Domains, `unique_id`s und Attribute ersetzen jeweils die vier Old-Entities? → [benni-core-state#25](https://github.com/Levtos/benni-core-state/issues/25).
2. Wie werden Entry-ID, Personen-Slug, Legacy-Rebind und mögliche mehrere Config Entries abgebildet? → #25.
3. Welche öffentliche API liefert `wake_state`, `next_wake`, `wake_needed` und `holiday_active`, und welche Attribute sind owned beziehungsweise projected? → #25/#26.
4. Welche Trace-/Reason-Struktur bildet Calendar-Wake, Skip, Early-Conflict, `warn_only`, `wake_earlier`, Cache-Hit und Stale-/Error-Grund ab? → #26 und Control-Gates.
5. Wird die bestehende 30-Tage-Suche der interne Core-State-Contract oder nur ein Berechnungsdetail; wie bleibt die 14-Tage-Preview für die UI erhalten? → #26.
6. Ist die aktuelle Zyklus-/Wochenintervall-Semantik vollständig Bestandteil des 1:1-Shadows oder benötigt sie eine explizite Entscheidung? → #26.
7. Ist „Urlaub“ weiterhin eine Holiday-Quelle/Datumsmenge oder erhält er einen eigenen fachlichen Contract? → #25/#26.
8. Gibt es nach der automatischen Migration einen separaten, ausdrücklich erlaubten User-Control-Contract für `skip_next` und zeitliche Overrides? → nicht in #34 entscheiden.
9. Welche Event-Owner/API und welche Maßnahmen verhindern Doppeltrigger während Shadow und Cutover? → #26 und späterer Cutover-Gate.
10. Wie werden Stale-/Unavailable-/Error-Zustände im Core-State-Output sichtbar, ohne einen leeren Kalender als validen Bio-State zu interpretieren? → #25/#26.

## 13. Ergebnis und verbleibende Gates

Dieses Dokument ist das vollständige Bestands- und Übergabeartefakt für #34. Die einzige vorgesehene Repository-Änderung ist diese Dokumentationsdatei. Der unveränderte Testbestand ist mit 85 erfolgreichen Tests als Baseline reproduziert. Es gibt keine Runtime- oder Teständerung, keinen Core-State-Code, keinen Consumer-Cutover, keine HA-Änderung, keinen Release und keine Entfernung oder Archivierung des Wake Planners.

Der nächste fachliche/technische Schritt ist ausdrücklich **zuerst [benni-core-state#25](https://github.com/Levtos/benni-core-state/issues/25), danach [benni-core-state#26](https://github.com/Levtos/benni-core-state/issues/26)**. Live, Live Verified, Cutover, Release und die spätere Entfernung des alten Planners bleiben Bennis Gate.
