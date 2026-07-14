# Störungsauskunft – Check_MK Integration

Dieses Repository enthält inoffizielle Check_MK Local Checks, die Stromausfallstatistiken von [störungsauskunft.de](https://xn--strungsauskunft-9sb.de/stromausfall/) abfragen.

---

## ⚠️ Rechtlicher Hinweis / Legal Notice

> **Die hier verwendete API ist nicht offiziell dokumentiert und nicht für externe Nutzung freigegeben.**

Die Skripte verwenden denselben API-Endpunkt, den die Website selbst im Browser nutzt (`api-public.stoerungsauskunft.de`). Die Authentifizierung erfolgt über ein öffentlich sichtbares Frontend-Credential, das aus dem Quellcode der Website extrahiert wurde.

Die abgerufenen Daten (aggregierte Ausfallzahlen, Postleitzahlen, Koordinaten) sind **keine personenbezogenen Daten** im Sinne der DSGVO, da kein Personenbezug besteht.

**Nutzung auf eigene Verantwortung.** Bei Unsicherheit direkt beim Betreiber anfragen.

---

## Wie funktioniert es?

Die Website `störungsauskunft.de` ruft intern zwei API-Endpunkte ab:

| Endpunkt | Beschreibung |
|----------|-------------|
| `/api/v1/public/outages?SectorType=1` | Von Netzbetreibern bestätigte Stromausfälle |
| `/api/v1/public/usernotification?CountryCode=DE&SectorType=1` | Von Nutzern gemeldete Störungen |

`SectorType=1` steht für **Strom**. Weitere Typen: `2` = Gas, `3` = Wasser, `4` = Fernwärme, `5` = Straßenbeleuchtung.

**Authentifizierung:** HTTP Basic Auth mit `frontend:frontend` (Base64: `ZnJvbnRlbmQ6ZnJvbnRlbmQ=`)

---

## Check_MK Local Checks

### Voraussetzungen

- `curl` installiert
- `jq` installiert (`apt install jq` / `brew install jq`)
- Check_MK Agent mit Local-Check-Unterstützung

### Verfügbare Skripte

| Skript | Beschreibung |
|--------|-------------|
| [`check_mk/stromausfaelle_gesamt`](check_mk/stromausfaelle_gesamt) | Anzahl aller Ausfälle in DE (offiziell + Nutzermeldungen) |
| [`check_mk/stromausfaelle_lokal`](check_mk/stromausfaelle_lokal) | Ausfälle gefiltert nach Postleitzahl |

### Installation

```bash
# Skript in das Local-Check-Verzeichnis kopieren
sudo cp check_mk/stromausfaelle_gesamt /usr/lib/check_mk_agent/local/
sudo chmod +x /usr/lib/check_mk_agent/local/stromausfaelle_gesamt

# Optional: PLZ-Filter-Skript
sudo cp check_mk/stromausfaelle_lokal /usr/lib/check_mk_agent/local/
sudo chmod +x /usr/lib/check_mk_agent/local/stromausfaelle_lokal
```

Danach erscheinen die Services automatisch beim nächsten Check_MK Discovery auf dem Host.

### Abfrageintervall

Damit der API-Server nicht überlastet wird, empfiehlt sich ein Intervall von **mindestens 5 Minuten**. In Check_MK kann das über `cache_interval` gesteuert werden:

```bash
# Im Skript-Header eintragen (Check_MK-spezifisch):
# <<<local:sep(0):cached(300,1)>>>
```

Oder das Skript unter `/usr/lib/check_mk_agent/local/300/` (Unterverzeichnis = Intervall in Sekunden) ablegen:

```bash
sudo mkdir -p /usr/lib/check_mk_agent/local/300
sudo cp check_mk/stromausfaelle_gesamt /usr/lib/check_mk_agent/local/300/
sudo chmod +x /usr/lib/check_mk_agent/local/300/stromausfaelle_gesamt
```

---

## Home Assistant (REST-Sensor)

Füge folgendes in die `configuration.yaml` ein:

```yaml
rest:
  - resource: "https://api-public.stoerungsauskunft.de/api/v1/public/outages?SectorType=1"
    headers:
      Authorization: "Basic ZnJvbnRlbmQ6ZnJvbnRlbmQ="
      cashetransfer: "no-cache"
    scan_interval: 300  # 5 Minuten
    sensor:
      - name: "Stromausfälle Netzbetreiber DE"
        value_template: "{{ value_json | length }}"
        unit_of_measurement: "Ausfälle"
        icon: mdi:transmission-tower-off

  - resource: "https://api-public.stoerungsauskunft.de/api/v1/public/usernotification?CountryCode=DE&SectorType=1&IncludeDisabled=false"
    headers:
      Authorization: "Basic ZnJvbnRlbmQ6ZnJvbnRlbmQ="
      cashetransfer: "no-cache"
    scan_interval: 300
    sensor:
      - name: "Stromausfälle Nutzermeldungen DE"
        value_template: "{{ value_json | length }}"
        unit_of_measurement: "Meldungen"
        icon: mdi:alert-outline
```

---

## Lizenz

Dieses Repository enthält nur Skripte zur Datenabfrage, keine Daten selbst. Die Skripte stehen unter der [MIT License](LICENSE).  
Die abgerufenen Daten gehören den jeweiligen Netzbetreibern und der Westenergie Netzservice GmbH.
