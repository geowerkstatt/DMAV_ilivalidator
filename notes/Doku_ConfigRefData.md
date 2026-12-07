# Dokumentation: Konfigurationsdateien DMAV-Validator

## Überblick Konfigurationskette

Der ilivalidator wird mit einer MetaConfig-Datei gestartet. Diese orchestriert alle weiteren Einstellungen und verweist auf die eigentliche Config-Datei:

```
Kommandozeile
  --metaConfig  -->  MetaConfig_with_additional_rules.ini
                         |-- models        --> DMAVTYM_Alles_V1_2
                         |                     Gefunden via ilimodels.xml
                         |-- config        --> ilidata:config_dmav_v1_2_with_additional_rules
                         |                     Lookup in ilidata.xml
                         |                     --> Config_with_additional_rules.ini (diese Datei)
                         |-- allObjectsAccessible=true
                         |-- refmapping    --> <direkter Dateipfad zu refdata_mapping.xtf>
                         |                     ⚠ kein ilidata:-Präfix möglich (wird nicht aufgelöst)
                         `-- bannedBaskets --> <Modell.Topic>
```

---

## Rollen der Dateien im Repository (`repositories/`)

### `ilimodels.xml`

Verzeichnis aller INTERLIS-Modelle (`.ili`-Dateien) im lokalen Repository. Der Validator sucht hier nach Modellnamen (z.B. `DMAVTYM_Alles_V1_2`, `DMAV_V1_1_Bodenbedeckung_Validierung`) und erhält den zugehörigen Dateipfad. Diese Datei wird **nicht manuell bearbeitet** – sie wird mit `ilimanager` generiert.

### `ilidata.xml`

Verzeichnis aller Datensätze im Repository: Konfigurationen, Referenzdaten, Mappings. Jeder Eintrag hat eine eindeutige `<id>`, einen Typ (`<categories>`) und einen Dateipfad (`<path>`). Die `<id>` wird mit dem Präfix `ilidata:` referenziert — der Validator löst `ilidata:<id>` auf, indem er diese Datei nach dem passenden Eintrag durchsucht und dessen `<path>` zurückgibt.

#### Vollständige Einträge im DMAV-Repository

| `id` (TID) | Typ | Dateipfad |
|-----------|-----|-----------|
| `dmav_v1_2_plain` (1) | `metaconfig` | `dmav_V1_2/DMAV_V1_2_Validierung_Config_plain.ini` |
| `dmav_v1_2_with_additional_rules` (2) | `metaconfig` | `dmav_V1_2/DMAV_V1_2_Validierung_MetaConfig_with_additional_rules.ini` |
| `config_dmav_v1_2_plain` (11) | `ilivalidatorconfig` | `dmav_V1_2/DMAV_V1_2_Validierung_Config_plain.ini` |
| `config_dmav_v1_2_with_additional_rules` (21) | `ilivalidatorconfig` | `dmav_V1_2/DMAV_V1_2_Validierung_Config_with_additional_rules.ini` |
| `dmav_refdata_mapping` (99) | `refDataMapping` | `refdata_mapping.xtf` |
| `dmav_Gemeinden95_V1_0` (92) | `referenceData` | `dmav_V1_2/refdata/Gemeinden95_2_4.xtf` |
| `dmav_LFP1_V2_0` (93) | `referenceData` | `dmav_V1_2/refdata/FixpunkteLV_V2_0_LFP1.xtf` |
| `dmav_HFP1_V2_0` (94) | `referenceData` | `dmav_V1_2/refdata/FixpunkteLV_V2_0_HFP1.xtf` |
| `dmav_OfficialIndesOfLocalities` (95) | `referenceData` | `dmav_V1_2/refdata/OfficialIndexOfLocalities_V1_0.xtf` |
| `dmav_LFP2_BE` (96) | `referenceData` | `dmav_V1_2/refdata/fpds2_BE.xtf` |
| `dmav_LFP3_449` (97) | `referenceData` | `dmav_V1_2/refdata/449_FixpunkteKategorie3.xtf` |
| `dmav_v1_10_hoheitsgrenzen_lv` (91) | *(kein Typ)* | `dmav_V1_2/refdata/hoheitsgrenze-landesvermessung_2056.xtf` |

#### Wie MetaConfig und Config-INI gegenseitig aufeinander verweisen

Der Schlüssel zum Verständnis: **beide INI-Dateien sind je zweimal in `ilidata.xml` registriert** — einmal als `metaconfig` (für den Einstieg über `--metaConfig`) und einmal als `ilivalidatorconfig` (für die interne Referenz via `config=ilidata:...`).

**Einstieg über `--metaConfig ilidata:dmav_v1_2_with_additional_rules`:**

```
--metaConfig ilidata:dmav_v1_2_with_additional_rules
         |
         | ilidata.xml lookup: id=dmav_v1_2_with_additional_rules
         |   Typ: metaconfig
         |   Pfad: dmav_V1_2/DMAV_V1_2_Validierung_MetaConfig_with_additional_rules.ini
         v
MetaConfig_with_additional_rules.ini wird geladen
         |
         | Parameter: config=ilidata:config_dmav_v1_2_with_additional_rules
         |
         | ilidata.xml lookup: id=config_dmav_v1_2_with_additional_rules
         |   Typ: ilivalidatorconfig
         |   Pfad: dmav_V1_2/DMAV_V1_2_Validierung_Config_with_additional_rules.ini
         v
Config_with_additional_rules.ini wird geladen (Fehlermeldungen, bannedBaskets, ...)
```

**Warum dieselbe Datei manchmal mit zwei verschiedenen IDs registriert ist:**

Die Plain-Config (`DMAV_V1_2_Validierung_Config_plain.ini`) taucht in `ilidata.xml` gleich zweimal auf:
- Als `dmav_v1_2_plain` (Typ `metaconfig`): für den direkten Aufruf `--metaConfig ilidata:dmav_v1_2_plain` — der Validator behandelt sie dann direkt als MetaConfig und liest alle Sektionen darin.
- Als `config_dmav_v1_2_plain` (Typ `ilivalidatorconfig`): für die interne Referenz `config=ilidata:config_dmav_v1_2_plain` aus einer MetaConfig heraus.

**Zusammenfassung der Typen:**

| Typ | Wofür registriert | Wie referenziert |
|-----|------------------|-----------------|
| `metaconfig` | INI-Datei als Einstiegspunkt | `--metaConfig ilidata:<id>` auf der Kommandozeile |
| `ilivalidatorconfig` | INI-Datei als Config (Constraint-Meldungen, Parameter) | `config=ilidata:<id>` in der MetaConfig |
| `refDataMapping` | XTF mit Topic→Refdata-Mapping | `--refmapping <pfad>` (kein ilidata: möglich in MetaConfig) |
| `referenceData` | Referenz-XTF (Gemeinden, Fixpunkte, ...) | `ilidata:<id>` in `refdata_mapping.xtf` |

### `refdata_mapping.xtf`

XTF-Datei im Format `IliVRefData_V1_0`. Definiert, welche Referenzdateien (z.B. Gemeindeliste, Fixpunkte-Referenz, Hoheitsgrenzen) zu einem Basket der **zu prüfenden** Daten geladen werden. Die geladenen Referenzobjekte stehen danach in Constraints über `ObjectPool_V1_0.allObjects(>Modell.Topic.Klasse)` zur Verfügung.

Jeder `RefData`-Eintrag hat folgende Attribute:

| Attribut | Bedeutung |
|----------|-----------|
| `ignore` | `true` = Eintrag wird ignoriert |
| `topic` | Qualifizierter Name des Topics der **zu prüfenden Daten** (z.B. `DMAV_HoheitsgrenzenAV_V1_0.HoheitsgrenzenAV`), **nicht** des Topics der Referenzdaten. Trennzeichen ist ein Punkt. Fehlt `topic`, gilt der Eintrag für alle Baskets mit dem gegebenen `scope`. |
| `scope` | z.B. BFS-Nummer, Kantonskürzel oder NBIdent. Wird mit `--scope` verglichen. Fehlt `scope`, gilt der Eintrag für alle Baskets mit dem gegebenen `topic`. |
| `refdata` | Eine oder mehrere URIs der Referenzdaten, z.B. `ilidata:dmav_Gemeinden95_V1_0` (Lookup in `ilidata.xml`) |
| `comment` | Freitext |

Mindestens `topic` oder `scope` muss gesetzt sein.

**Beispiel (korrekt):** Gemeinden95 für alle Baskets der Gemeinde 449 laden:

```xml
<IliVRefData_V1_0:RefData ili:tid="449_1">
    <IliVRefData_V1_0:ignore>false</IliVRefData_V1_0:ignore>
    <IliVRefData_V1_0:scope>449</IliVRefData_V1_0:scope>
    <IliVRefData_V1_0:refdata>ilidata:dmav_Gemeinden95_V1_0</IliVRefData_V1_0:refdata>
</IliVRefData_V1_0:RefData>
```

Soll der Eintrag nur für den HoheitsgrenzenAV-Basket gelten, zusätzlich:
`<IliVRefData_V1_0:topic>DMAV_HoheitsgrenzenAV_V1_0.HoheitsgrenzenAV</IliVRefData_V1_0:topic>`

#### ⚠ Stolperfalle: `topic` mit dem Topic der Referenzdaten

Mit `<topic>Gemeinden95_V1_0:Gemeinden</topic>` (Topic der Referenzdaten und `:` statt `.`) passt der Eintrag auf keinen Basket der zu prüfenden Daten. Die Referenzdaten werden dann **gar nicht geladen**, ohne dass eine Warnung kommt. Folge: `allObjects(...)` liefert eine leere Menge, und Constraints wie CH112352 (`objectCount(filter(allObjects(>Gemeinden95_V1_0.Gemeinden.Gemeinde), ...)) == 1`) schlagen bei **jedem** Objekt fehl (*Unbekannte oder falsche Gemeinde*).

**Erkennen im Log:** Werden die Referenzdaten geladen, erscheint im ersten Validierungsdurchgang die Zeile

```
Info: search in repository <...> for BID <dmav_Gemeinden95_V1_0>
```

und mit `--trace` zusätzlich, wie viele Objekte gelesen wurden (z.B. `2139 objects in CLASS Gemeinden95_V1_0.Gemeinden.Gemeinde`). Fehlt die `search in repository`-Zeile für eine erwartete Refdata-ID, greift der Mapping-Eintrag nicht.

#### Platzhalter in `ObjectPool_V1_0.filter`

Im Filter-Ausdruck können Attribute des **gerade geprüften** Objekts mit `{Attributname}` eingesetzt werden. Attributnamen ohne Klammern beziehen sich auf die gefilterten (Referenz-)Objekte. Der Validator setzt Texte in Anführungszeichen, Aufzählungen mit `#` und Zahlen direkt ein. Undefinierte Werte werden zu `UNDEFINED`.

```
"BFSNr == {BFSNummer} AND Name == {Name}"
```

Mit `--trace` steht der aufgelöste Ausdruck im Log, z.B.:

```
Info: evaluateFilter(): Resolved filter expression: BFSNr == 449 AND Name == "Sauge"
```

So lässt sich prüfen, ob ein fehlschlagender Constraint am Filter oder an fehlenden Referenzdaten liegt.

---

## MetaConfig: `DMAV_V1_2_Validierung_MetaConfig_with_additional_rules.ini`

```ini
[CONFIGURATION]

[ch.ehi.ilivalidator]
models=DMAVTYM_Alles_V1_2
config=ilidata:config_dmav_v1_2_with_additional_rules
allObjectsAccessible=true
skipBaskets=FixpunkteLV_V2_0.FixpunkteLV_LFP1;FixpunkteLV_V2_0.FixpunkteLV_HFP1;FixpunkteLV_V2_0.FixpunkteLV_LSN
```

### Sektion `[CONFIGURATION]`

Leer – aber das Vorhandensein dieser Sektion ist wichtig: Sie erzwingt den vollständigen Verarbeitungsweg im Validator, der alle `[ch.ehi.ilivalidator]`-Parameter korrekt behandelt.

### Sektion `[ch.ehi.ilivalidator]`

| Parameter | Wert | Wirkung |
|-----------|------|---------|
| `models` | `DMAVTYM_Alles_V1_2` | Das zu validierende INTERLIS-Modell. Der Validator lädt dieses Modell und alle Abhängigkeiten via `ilimodels.xml`. |
| `config` | `ilidata:config_dmav_v1_2_with_additional_rules` | Referenz auf die Config-Datei. Wird als ilidata-Lookup aufgelöst: `ilidata.xml` → `DMAV_V1_2_Validierung_Config_with_additional_rules.ini`. |
| `allObjectsAccessible` | `true` | Alle Objekte gelten als vollständig im Transfer vorhanden. Ermöglicht Existenz-Constraints (z.B. Referenzprüfungen mit `allObjects()`). Ohne diesen Parameter werden solche Constraints übersprungen. |
| `refmapping` | Dateipfad | Pfad zur Referenzdaten-Mapping-Datei (`refdata_mapping.xtf`). **Wichtig:** Der Wert muss ein direkter Dateipfad sein – `ilidata:`-Referenzen werden für diesen Parameter nicht aufgelöst. Alternativ per Kommandozeile mit `--refmapping` übergeben. |
| `bannedBaskets` | `<Modell.Topic>` | Basket, der im XTF-Transfer **verboten** ist. Ist er vorhanden, wird ein Fehler ausgegeben. Kann alternativ auch in der Config-Datei im `["PARAMETER"]`-Abschnitt gesetzt werden (ist dann äquivalent). |
| `skipBaskets` | `<Modell.Topic>[;...]` | Baskets, die beim Lesen des Transfers **übersprungen** werden. Gesetzt für die drei FixpunkteLV_V2_0-Topics: allfällig mitgelieferte LFP1/HFP1/LSN werden ignoriert, massgebend sind die Referenzdaten. |

---

## Config: `DMAV_V1_2_Validierung_Config_with_additional_rules.ini`

### Sektion `["PARAMETER"]`

Globale Validierungsparameter, die für alle Baskets/Topics gelten:

| Parameter | Wert | Wirkung |
|-----------|------|---------|
| `validation` | `"on"` | Schaltet die Constraint-Validierung ein. |
| `additionalModels` | `"Modell1;Modell2;..."` | Semikolon-getrennte Liste zusätzlicher INTERLIS-Validierungsmodelle, die beim Validieren hinzugezogen werden. Diese definieren zusätzliche `MANDATORY CONSTRAINT`-Regeln (CH-Codes) über die im Datenmodell enthaltenen Constraints hinaus. Alle Modelle werden via `ilimodels.xml` gefunden. |
| `bannedBaskets` | `<Modell.Topic>` | Basket, der im XTF-Transfer **verboten** ist (`→ Fehler`). Mehrere Einträge semikolon-getrennt. |
| `mandatoryBaskets` | `<Modell.Topic>[;...]` | Baskets, die im XTF-Transfer **obligatorisch** vorhanden sein müssen (`→ Fehler` wenn fehlend). Mehrere Einträge semikolon-getrennt. |

**Aktuell gesetzte `additionalModels`:**

- `DMAV_V1_1_Bodenbedeckung_Validierung`
- `DMAV_V1_1_Einzelobjekte_Validierung`
- `DMAV_V1_1_FixpunkteKategorie3_Validierung`
- `DMAV_V1_1_Gebaeudeadressen_Validierung`
- `DMAV_V1_1_Grundstuecke_Validierung`
- `DMAV_V1_0_HoheitsgrenzenAV_Validierung`
- `DMAV_V1_1_Nomenklatur_Validierung`
- `DMAV_V1_1_Rohrleitungen_Validierung`
- `DMAV_V1_1_Toleranzstufen_Validierung`

**Aktuell gesetztes `bannedBaskets`:**
- `DMAV_FixpunkteAVKategorie3_V1_1.FixpunkteAVKategorie3` — Der Fixpunkte-Kategorie-3-Basket darf **nicht** im Transfer enthalten sein (wird separat geliefert/validiert).

**Aktuell gesetzte `mandatoryBaskets`:**
- `DMAV_Bodenbedeckung_V1_1.Bodenbedeckung`
- `DMAV_Einzelobjekte_V1_1.Einzelobjekte`
- `DMAV_Gebaeudeadressen_V1_1.Gebaeudeadressen`
- `DMAV_Grundstuecke_V1_1.Grundstuecke`
- `DMAV_HoheitsgrenzenAV_V1_0.HoheitsgrenzenAV`
- `DMAV_Toleranzstufen_V1_1`

### Sektionen `["<Qualifizierter-Constraint-Name>"]`

Jede weitere Sektion überschreibt die Fehlermeldung eines spezifischen Constraints mit einer mehrsprachigen Version. Format des Sektionsnamens:

```
"<Modell>.<Topic>.<Klasse>.<ConstraintName>"
```

Verfügbare Keys pro Sektion:

| Key | Bedeutung |
|-----|-----------|
| `message` | Fehlermeldung (Fallback, wird angezeigt wenn keine Sprache passt) |
| `message_de` | Deutsche Fehlermeldung |
| `message_fr` | Französische Fehlermeldung |
| `message_it` | Italienische Fehlermeldung |

Die CH-Codes (z.B. `CH020101`) in den Constraint-Namen entsprechen der offiziellen DMAV-Prüfregel-Nummerierung und erscheinen so im Validierungslog.

**Beispiel:**

```ini
["DMAV_FixpunkteAVKategorie3_V1_1.FixpunkteAVKategorie3.LFP3Nachfuehrung.CH020101"]
message_de="(CH020101) Benutzerschlüssel ist nicht eindeutig (Attributkombination: NBIdent, Identifikator)"
message_fr="(CH020101) La clé utilisateur n'est pas unique (Combinaison d'attributs : IdentDN, Identification)"
message_it="(CH020101) La chiave utente non è univoca (Combinazione di attributi: IdentAN, Identificatore)"
```

In der Config-Datei sind Fehlermeldungen für folgende Themenblöcke definiert:

| Themenblock | Constraint-Codes |
|-------------|-----------------|
| FixpunkteAVKategorie3 (LFP3, HFP3) | CH020101, CH020201–CH020203, CH020205–CH020206, CH020601, CH020701–CH020702 |
| HoheitsgrenzenAV | CH030101, CH030601, CH030701–CH030703, CH031101, CH031201 |
| Grundstücke | CH040101, CH040201–CH040203, CH040601, CH040701, CH041101–CH041102, CH041201, CH041301–CH041302, CH041401–CH041402, CH041501, CH041601, CH041701–CH041702, CH041801–CH041802, CH042001, CH042101–CH042102, CH042201–CH042202, CH042401–CH042402 |
| Nomenklatur | CH070101 |
| Bodenbedeckung | CH080101, CH080401–CH080402, CH080801, CH080902 |
| Einzelobjekte | CH090101, CH090701, CH091201–CH091202 |
| Rohrleitungen | CH100101, CH100201, CH100501, CH101501–CH101502 |
| Toleranzstufen | CH110101 |
| Gebäudeadressen | CH120101, CH120501–CH120502, CH121701 |

---

## Validator-Aufruf (Kommandozeile)

```
java -jar ./ilitools/ilivalidator-1.15.2-INTERNAL-GEOWERKSTATT-SNAPSHOT.jar \
  --metaConfig  c:\...\repositories\dmav_V1_2\DMAV_V1_2_Validierung_MetaConfig_with_additional_rules.ini \
  --refmapping  C:\...\repositories\refdata_mapping.xtf \
  --log         c:\...\data\dmav_V1_2\test_data\logs\DMAVTYM_Alles_V1_2.log \
  --scope       446 \
  --modeldir    c:\...\repositories \
                c:\...\data\dmav_V1_2\test_data\DMAVTYM_Alles_V1_2_withError.xtf
```

### Parameter im Detail

| Parameter | Wert | Bedeutung |
|-----------|------|-----------|
| `--metaConfig` | Pfad zur MetaConfig-INI | Lädt die MetaConfig als Einstiegspunkt. Alle weiteren Einstellungen (Modell, Config-Datei, `allObjectsAccessible`) werden von dort gelesen. Kann auch als `ilidata:<id>` angegeben werden wenn das Repository lokal verfügbar ist. |
| `--refmapping` | Pfad zur `refdata_mapping.xtf` | Lädt das Topic→Referenzdaten-Mapping. Dieser Parameter muss als direkter Dateipfad angegeben werden — `ilidata:` wird hier **nicht** aufgelöst (weder auf der Kommandozeile noch in der MetaConfig). |
| `--log` | Pfad zur Log-Datei | Schreibt das vollständige Validierungsprotokoll in diese Datei. Ohne diesen Parameter wird nur auf die Konsole ausgegeben. |
| `--scope` | `446` | Scope des zu validierenden Baskets — hier die BFS-Nummer der Gemeinde. Wird beim Laden der Referenzdaten aus `refdata_mapping.xtf` als Scope-Filter verwendet: Es werden nur Mapping-Einträge berücksichtigt, deren `scope` mit `446` übereinstimmt, oder die keinen Scope haben (gelten für alle). |
| `--modeldir` | Pfad zum `repositories/`-Verzeichnis | Verzeichnis, in dem der Validator nach INTERLIS-Modellen (`ilimodels.xml`) und Datensätzen (`ilidata.xml`) sucht. Entspricht dem lokalen Repository. Mehrere Verzeichnisse können semikolon-getrennt angegeben werden. |
| *(letztes Argument)* | Pfad zur XTF-Datei | Die zu validierende Transferdatei. Muss als letztes Argument ohne Flag übergeben werden. |

### Zusammenspiel der Parameter beim Aufruf

```
--metaConfig  -->  MetaConfig-INI liest: models, config, allObjectsAccessible
--refmapping  -->  refdata_mapping.xtf  \
--scope 446   -->  filtert Mapping-Einträge  >--> allObjects()-Constraints werden aufgelöst
--modeldir    -->  ilimodels.xml (Modelle) + ilidata.xml (ilidata:-Lookups)
XTF-Datei     -->  die eigentlichen Daten, die validiert werden
```

**Hinweis zu `--scope`:** Fehlt der Parameter, verwendet der Validator keinen Scope-Filter beim Mapping-Lookup — es werden dann nur Mapping-Einträge ohne `scope` berücksichtigt (Catch-all-Einträge). Einträge mit explizitem `scope` (z.B. `scope=446`) werden in diesem Fall ignoriert.

### Bezugsquellen der Referenzdaten

Folgende drei Datenquellen werden generell über Webdienste bezogen:
* FixpunkteLV_V2_0;                   !! Geobasisdaten ID 53  --> ganze Schweiz
* KGKCGC_FPDS2_V1_1;                  !! Geobasisdaten ID 54  --> Kantonal
* HoheitsgrenzenLV_V1_0;              !! Geobasisdaten ID 39  --> ganze Schweiz
* OfficialIndexOfLocalities_V1_0;     !! Geobasisdaten ID 181 --> ganze Schweiz (!) Datenmenge (!)

#### Download der Webdienstdaten

Quelle: swisstopo, *Geodatenmodell DMAV – Häufig gestellte Fragen*, Stand 01.04.2026, Kapitel 4.8.

Die Bundesdaten werden über **STAC** (data.geo.admin.ch) als Dateien angeboten. Im STAC-Browser das Item öffnen; unter *Assets* sind die Downloaddateien aufgelistet. Die zusätzlich angegebene **API** (`api3.geo.admin.ch/.../identify`) ist eine Punktabfrage (liefert GeoJSON der Objekte an einer Koordinate) und eignet sich nicht für den Download des ganzen Datensatzes.

| Datensatz | Modell | Refdata-Datei im Repo | STAC (Download) | API (Abfrage) |
|-----------|--------|-----------------------|-----------------|---------------|
| Fixpunkte LFP1 | `FixpunkteLV_V2_0` | `dmav_V1_2/refdata/FixpunkteLV_V2_0_LFP1.xtf` | [ch.swisstopo.fixpunkte-lfp1](https://data.geo.admin.ch/browser/index.html#/collections/ch.swisstopo.fixpunkte-lfp1/items/fixpunkte-lfp1?.language=en) | [identify LFP1](https://api3.geo.admin.ch/rest/services/all/MapServer/identify?geometry=2580513,1169478&sr=2056&geometryFormat=geojson&geometryType=esriGeometryPoint&imageDisplay=1391,1070,96&layers=all:ch.swisstopo.fixpunkte-lfp1&mapExtent=312250,-77500,1007750,457500&returnGeometry=true&tolerance=5) |
| Fixpunkte HFP1 | `FixpunkteLV_V2_0` | `dmav_V1_2/refdata/FixpunkteLV_V2_0_HFP1.xtf` | [ch.swisstopo.fixpunkte-hfp1](https://data.geo.admin.ch/browser/index.html#/collections/ch.swisstopo.fixpunkte-hfp1/items/fixpunkte-hfp1?.language=en) | [identify HFP1](https://api3.geo.admin.ch/rest/services/all/MapServer/identify?geometry=2617200,1169800&sr=2056&geometryFormat=geojson&geometryType=esriGeometryPoint&imageDisplay=1391,1070,96&layers=all:ch.swisstopo.fixpunkte-hfp1&mapExtent=312250,-77500,1007750,457500&returnGeometry=true&tolerance=5) |
| Hoheitsgrenzen (Landesvermessung) | `HoheitsgrenzenLV_V1_0` | `dmav_V1_2/refdata/hoheitsgrenze-landesvermessung_2056.xtf` | [ch.swisstopo.hoheitsgrenze-landesvermessung](https://data.geo.admin.ch/browser/index.html#/collections/ch.swisstopo.hoheitsgrenze-landesvermessung?.language=en) | [identify Hoheitsgrenze](https://api3.geo.admin.ch/rest/services/all/MapServer/identify?geometry=2620000,1089000&sr=2056&geometryFormat=geojson&geometryType=esriGeometryPoint&imageDisplay=1391,1070,96&layers=all:ch.swisstopo.hoheitsgrenze-landesvermessung&mapExtent=312250,-77500,1007750,457500&returnGeometry=true&tolerance=5) |
| Amtliches Ortschaftenverzeichnis mit PLZ und Perimeter | `OfficialIndexOfLocalities_V1_0` | `dmav_V1_2/refdata/OfficialIndexOfLocalities_V1_0.xtf` | [ch.swisstopo-vd.ortschaftenverzeichnis_plz](https://data.geo.admin.ch/browser/index.html#/collections/ch.swisstopo-vd.ortschaftenverzeichnis_plz/items/ortschaftenverzeichnis_plz?.language=en) | [identify Ortschaftenverzeichnis](https://api3.geo.admin.ch/rest/services/all/MapServer/identify?geometry=2617200,1169800&sr=2056&geometryFormat=geojson&geometryType=esriGeometryPoint&imageDisplay=1391,1070,96&layers=all:ch.swisstopo-vd.ortschaftenverzeichnis_plz&mapExtent=312250,-77500,1007750,457500&returnGeometry=true&tolerance=5) |
| Fixpunkte AV Kategorie 2 (LFP2, HFP2) | `KGKCGC_FPDS2_V1_1` | `dmav_V1_2/refdata/fpds2_BE.xtf` (Kanton BE) | – (kantonal, siehe unten) | – |

**FixpunkteLV_V2_0 (ab DMAV V1.2):** Gegenüber `FixpunkteLV_V1_0` liegt jede Klasse in einem eigenen Topic/Basket (`FixpunkteLV_LFP1`, `FixpunkteLV_HFP1`, `FixpunkteLV_LSN`). Constraints in den Validierungsmodellen referenzieren daher z.B. `FixpunkteLV_V2_0.FixpunkteLV_LFP1.LFP1`. Die STAC-Downloads (`fixpunkte-lfp1_2056_5728.xtf.zip`, `fixpunkte-hfp1_2056_5728.xtf.zip`) enthalten je eine Datei `FixpunkteLV_V2_0.xtf`, die im Repo als `FixpunkteLV_V2_0_LFP1.xtf` bzw. `FixpunkteLV_V2_0_HFP1.xtf` abgelegt ist.

**Fixpunkte Kategorie 2:** Diese Daten liegen in der Zuständigkeit der Kantone und werden **nicht** über data.geo.admin.ch angeboten, sondern über den Geodienst der Kantone ([geodienste.ch](https://www.geodienste.ch)) (FAQ 4.8 / 4.11).

**Aktualität:** Es gibt keine Push-Benachrichtigung bei Aktualisierungen. Das Datum der letzten Aktualisierung steht in den STAC-Metadaten (FAQ 4.7). Die lokalen Refdata-Dateien müssen daher bei Bedarf manuell neu heruntergeladen werden.
