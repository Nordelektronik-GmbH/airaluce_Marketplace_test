# AVITANA aira luce Home-Assistant-Integration

Die AVITANA aira luce Integration bindet eine kompatible AVITANA aira® luce Leuchte (im Folgenden „AVITANA aira luce System“) über das lokale Netzwerk in Home Assistant ein. Sie stellt Lichtsteuerung, Lüfterstufen, Zonenauswahl, Geräteschalter und Statussensoren als Home-Assistant-Entitäten bereit.

Das AVITANA aira luce System kombiniert LED-Beleuchtung mit integrierter Plasma-Luftreinigung. Es kann unabhängig von Home Assistant und sogar ohne Heim-WLAN betrieben werden. Die Bedienung kann auch wahlweise über die Fernbedienung oder über das integrierte Web-Interface erfolgen. Dieses ist entweder über das Heimnetzwerk oder über den integrierten lokalen Wireless Access Point (im Folgenden auch AP) erreichbar. Die Home-Assistant-Integration und das mitgelieferte Dashboard sind optionale Erweiterungen zur Einbindung in Home Assistant.

Dieses Repository ist derzeit ein Testrepository für die benutzerdefinierte Installation der Integration über GitHub, entweder über den Home-Assistant-Marketplace (ab Home Assistant 2026.11) oder über HACS (Home Assistant 2026.9–2026.10). Die Integration ist nicht im offiziellen HACS-Katalog gelistet.

## Dokumentation

📖 Kurzanleitung:
**[AVITANA aira luce in Home Assistant einbinden](Kurz-Anleitung_AVITANA_aira_luce_in_Home_Assistant_einbinden.pdf)**

📚 Ausführliche Dokumentation:
**[Schritt-für-Schritt-Installations- und Einrichtungsanleitung](Hinzufuegen_der_AVITANA_aira_luce_Home_Assistant_Integration.pdf)**

## Inhalt

- [Funktionen in Home Assistant](#funktionen-in-home-assistant)
- [Voraussetzungen](#voraussetzungen)
- [Gerätebetrieb ohne Home Assistant](#gerätebetrieb-ohne-home-assistant)
- [Gerät mit dem Heimnetzwerk verbinden](#gerät-mit-dem-heimnetzwerk-verbinden)
- [Integration installieren](#integration-installieren)
- [Integration hinzufügen](#integration-hinzufügen)
- [Einrichtung prüfen](#einrichtung-prüfen)
- [Optionales Dashboard installieren](#optionales-dashboard-installieren)
- [Einschränkungen und Netzwerk](#einschränkungen-und-netzwerk)
- [Fehlerbehebung](#fehlerbehebung)
- [Support und Lizenz](#support-und-lizenz)

## Funktionen in Home Assistant

- Licht über Home Assistant ein- und ausschalten sowie Helligkeit und Farbtemperatur steuern.
- Die zu steuernde Lichtzone auswählen: oben, unten oder beide Zonen.
- Lüfter ein- und ausschalten sowie eine von vier Geschwindigkeitsstufen wählen.
- Den Geräte-Hauptschalter ein- und ausschalten.
- Statuswerte für Helligkeit und Farbe der oberen und unteren Zone auslesen.
- Die Entitäten in Home-Assistant-Dashboards, Automationen und Szenen verwenden.
- Die lokale Weboberfläche ergänzend zu Home Assistant nutzen. Sie ist entweder im Heimnetzwerk oder über den integrierten Wireless Access Point erreichbar und funktioniert auch ohne Home Assistant.

## Voraussetzungen

- Ein kompatibles AVITANA aira luce System mit passender Firmware.
- Für die Integration: Home Assistant 2026.9.0 oder neuer.
- Für die Integration: Gerät und Home Assistant müssen sich über das lokale Netzwerk gegenseitig erreichen können.
- Für die benutzerdefinierte Installation: Zugriff auf das öffentliche GitHub-Repository. Je nach Home-Assistant-Version benötigst Du entweder HACS (Home Assistant 2026.9–2026.10) oder den Marketplace (Home Assistant 2026.11+), der in Home Assistant integriert ist.
- Für das optionale Dashboard: Zugriff auf den Home-Assistant-Konfigurationsordner und die unten beschriebenen Dashboard-Dateien.

## Gerätebetrieb ohne Home Assistant

Home Assistant ist für den Betrieb des Geräts nicht erforderlich. Das System lässt sich über die Fernbedienung oder über die lokale Weboberfläche bedienen. Die Weboberfläche ist im Heimnetzwerk über die Geräte-IP oder ohne Heim-WLAN über den Wireless Access Point erreichbar.

Bei einem Gerät ohne gespeicherte WLAN-Konfiguration startet der Wireless Access Point (AP) beim Einschalten automatisch. Verbinde Smartphone, Tablet oder Computer mit dem Setup-WLAN und öffne anschließend die Geräteadresse (IP-Adresse) im Browser. Dadurch öffnet sich die Steuerungs-Hauptseite. Über seine Hauptseite lässt sich das Gerät bedienen.

Standardwerte des APs für das erste Setup:

| Einstellung | Standardwert |
| --- | --- |
| WLAN-Name (SSID) | `AiraLuce-Setup` |
| WLAN-Passwort | `AiraLuce123` |
| Geräteadresse | `http://192.168.4.1` |

Die Firmware des APs wählt bei belegtem Standard-Setup-Netz, also wenn es nicht verfügbar ist, automatisch ein alternatives Setup-Netz mit anderer AiraLuce-Setup Nummer und anderer IP-Adresse aus (also die Firmware wählt die IP-Adresse mit dem nächsten freien Subnetz aus). In diesem Fall zeigt die SSID die ausgewählte Nummer beziehungsweise IP-Adresse. Beispiel: Bei der SSID `AiraLuce-Setup2_IP192.168.5.1` verbindest Du Dich mit diesem WLAN und öffnest `http://192.168.5.1` im Browser. Die Firmware zeigt dieses auch am Ende der Hochlaufphase des AVITANA aira luce Systems in einem Blinkmuster, wo in diesem Beispiel (Fall AiraLuce-Setup2) am Ende 2-mal langsam geblinkt wird. Verwende immer die SSID und IP-Adresse, die das Gerät tatsächlich anzeigt. Bei der Standard-SSID `AiraLuce-Setup` lautet die Adresse `http://192.168.4.1`und hier wird dann nur einmal langsam am Ende der Hochlaufphase des Systems geblinkt.
In allen Fällen nach dem Verbinden mit der jeweiligen SSID mit dem gleichen WLAN-Passwort `AiraLuce123`und danach im Browser der Eingabe der tatsächlichen IP-Adresse mit Enter öffnet sich die lokale Geräteoberfläche, also die sogenannte Hauptseite des Web-Interfaces.

Ein Smartphone kann beim Verbinden melden, dass dieses WLAN keinen Internetzugang hat. Für die lokale Geräteoberfläche ist kein Internetzugang erforderlich; bleibe mit dem Setup-WLAN verbunden.

Bei einem bereits mit Heim-WLAN-Zugangsdaten konfigurierten Gerät startet der Wireless Access Point bei einem Ausfall des Heim-WLANs nicht zwangsläufig automatisch. Dazu erst einmal erklärt, die Steuerungs-Hauptseite und das WLAN-Einrichtungsformular sind zwei verschiedene Ansichten. Um das WLAN-Einrichtungsformular zu öffnen, halte die Auswahltaste der Zonen auf der Fernbedienung der Leuchte etwa sieben Sekunden gedrückt. Das öffnet den Setup-Access-Point und das Einrichtungsformular. Dabei werden gespeicherte WLAN-Zugangsdaten gelöscht. Das ist auch der Weg, um bei einem bereits mit Heim-WLAN-Zugangsdaten konfigurierten Gerät, dessen Access Point nicht automatisch startet, wieder ins WLAN-Setup zu gelangen. Für die erneute Nutzung mit Home Assistant müssen die Zugangsdaten des Heim-WLANs danach neu eingegeben werden. Weitere Informationen zum Verlassen des Formulars über **Zur Hauptseite** stehen im Abschnitt [WLAN-Einrichtungsformular verlassen](#wlan-einrichtungsformular-verlassen).

## Gerät mit dem Heimnetzwerk verbinden

Die folgenden Schritte richten das Heim-WLAN für die Home-Assistant-Anbindung ein. Die Fernbedienung funktioniert auch ohne Heim-WLAN. Für den Browserzugriff ohne Heim-WLAN muss der Wireless Access Point aktiv sein; wie Du ihn startest, steht im Abschnitt [Gerätebetrieb ohne Home Assistant](#gerätebetrieb-ohne-home-assistant).

### WLAN-Einrichtungsformular öffnen

Die Steuerungs-Hauptseite und das WLAN-Einrichtungsformular sind zwei verschiedene Ansichten. Um das WLAN-Einrichtungsformular zu öffnen, halte die Auswahltaste der Zonen auf der Fernbedienung der Leuchte etwa sieben Sekunden gedrückt. Der Access Point wird gestartet und das Formular geöffnet. Dabei werden bereits gespeicherte WLAN-Zugangsdaten gelöscht.

Verbinde dich mit dem angezeigten Setup-WLAN. Verwende das Setup-Passwort aus der Tabelle und die anderen Angaben im Abschnitt [Gerätebetrieb ohne Home Assistant](#gerätebetrieb-ohne-home-assistant). Um das WLAN-Einrichtungsformular im Browser zu öffnen, muss die tatsächliche IP-Adresse mit Enter eingegeben werden. Bei der Standard-SSID `AiraLuce-Setup` lautet die Adresse `http://192.168.4.1`. 

Das WLAN-Einrichtungsformular hat ein Inaktivitäts-Timeout von 30 Sekunden. Allerdings wird diese Zeit mit jeder Benutzerinteraktion (Eingabe, Klick) um bis zu 2 Minuten verlängert, was genügend Zeit für die Konfiguration bietet. Wird die Hauptseite trotzdem angezeigt, muss die Auswahltaste der Zonen auf der Fernbedienung der Leuchte etwa sieben Sekunden erneut gedrückt werden, um das Formular wieder zu öffnen. Sollte sich nicht automatisch das Formular durch eine automatische Umschaltung öffnen, dann öffne anschließend `http://<AP-IP>/control-mode/setup` im Browser. Ersetze `<AP-IP>` durch die tatsächlich angezeigte Adresse, zum Beispiel `192.168.5.1`.

Bei einem Gerät ohne gespeicherte WLAN-Zugangsdaten startet der Access Point beim Einschalten automatisch. Wenn Du Dich bereits auf der Steuerungs-Hauptseite befindest, öffnet der etwa siebensekündige Tastendruck der Auswahltaste der Zonen bei der Fernbedienung der Leuchte ebenfalls das WLAN-Einrichtungsformular. Startet der Access Point bei einem zuvor konfigurierten Gerät nach einem WLAN-Ausfall nicht automatisch, öffnet der etwa siebensekündige Tastendruck der Auswahltaste der Zonen bei der Fernbedienung ihn erneut. Für die spätere Home-Assistant-Nutzung müssen die Zugangsdaten des Heim-WLANs danach neu eingegeben werden.

### Heim-WLAN einrichten

1. Im WLAN-Einrichtungsformular das Heim-WLAN auswählen oder dessen SSID eingeben.
2. Das WLAN-Passwort eingeben und **Konfiguration anwenden** auswählen.
3. Die Seite prüft die WLAN-Zugangsdaten. Bei ungültigen Daten erscheint eine Fehlermeldung. Korrigiere SSID oder Passwort und versuche es erneut.
4. Bei gültigen Daten erscheint eine Meldung mit der vom Router per DHCP vergebenen Geräte-IP-Adresse. Notiere diese Adresse. Wenn ein Android-Wandschalter als Display für das Webinterface verwendet wird, trage dort diese Geräte-IP als Zieladresse ein.
5. Bestätige die Meldung. Danach wird die Konfiguration gespeichert und die WLAN-Verbindung hergestellt. Warte auf die Rückmeldung, ob die Verbindung erfolgreich war.
6. Öffne auf einem Gerät im Heimnetzwerk `http://<GERÄTE-IP>/api/info` mit der zuvor angezeigten IP-Adresse. Eine JSON-Antwort bestätigt, dass die Geräte-API erreichbar ist.

### WLAN-Einrichtungsformular verlassen

Wenn Du das WLAN-Einrichtungsformular über den Web Access Point geöffnet hast und eine alternative Setup-Nummer ab Setup 2 verwendest, erscheint beim manuellen Klick auf **Zur Hauptseite** ein Dialog, ob die aktuelle AP-IP beibehalten oder eine freie Setup-IP gesucht werden soll. **OK** behält die aktuelle Adresse bei. **Abbrechen** sucht eine freie Setup-Nummer und startet den Access Point gegebenenfalls mit einer anderen SSID und IP neu. Verbinde Dich dann erneut mit der angezeigten SSID und öffne deren IP-Adresse im Browser.

Nach 30 Sekunden ohne Eingabe kehrt das Formular automatisch zur Steuerungs-Hauptseite zurück. Dabei erscheint kein IP-Auswahldialog und die aktuelle AP-IP bleibt erhalten.

### Alternative Setup-IP speichern

Die mit **Abbrechen** neu ausgewählte AP-Setup-Nummer wird nicht schon durch die Auswahl im Dialog gespeichert. Öffne nach der Rückkehr die Steuerungs-Hauptseite über den Access Point und betätige dort erstmals einen Slider oder den Geräte-Hauptschalter. Dabei merkt sich die Firmware die gerade verwendete Setup-Nummer als bevorzugte Nummer für den nächsten AP-Start, sofern diese dann noch verfügbar ist.

Unterscheide diese AP-IP von der Heimnetz-IP: Die Meldung nach dem WLAN-Zugangstest zeigt die vom Router vergebene Heimnetz-IP. Verwende diese Adresse, wenn ein Android-Wandschalter das Webinterface über das Heim-WLAN aufrufen soll. Die AP-IP gilt nur für den direkten Zugriff über das Setup-WLAN.

### Weitere Anmerkungen 

Die IP-Adresse wird vom Router per DHCP vergeben. Sie kann sich ändern. Eine DHCP-Reservierung im Router hilft, die Adresse dauerhaft gleich zu halten. Eine feste IP-Adresse lässt sich in der Integration nicht konfigurieren.

Wenn die WLAN-Konfiguration erfolgreich übernommen wurde, wird der Setup-Access-Point normalerweise beendet. Das lokale Webinterface ist danach über die IP-Adresse im Heimnetzwerk erreichbar.

## Integration installieren

Repository-Adresse:

[https://github.com/Nordelektronik-GmbH/airaluce_Marketplace_test](https://github.com/Nordelektronik-GmbH/airaluce_Marketplace_test)

### GitHub-Konto anlegen

Für die Installation dieser Integration benötigst du ein kostenloses GitHub-Konto. Die Integration ist derzeit **nicht im offiziellen Katalog gelistet** und wird daher als benutzerdefiniertes Repository installiert. Home Assistant und HACS benötigen GitHub-Autorisierung zum Hinzufügen benutzerdefinierter Repositories.

**Wichtig:** GitHub-Autorisierung ist **nur erforderlich** für das Hinzufügen dieser benutzerdefinierten Integration. Du kannst den Marketplace durchsuchen und andere Katalog-Integrationen ohne GitHub-Konto installieren.

Erstelle ein kostenloses Konto auf [github.com](https://github.com/), falls du noch keines hast. Die Autorisierung erfolgt über GitHub Device Flow und benötigt keinen direkten Zugriff auf deine persönlichen Daten.

### Installationsweg nach Home-Assistant-Version wählen

Abhängig von Deiner Home-Assistant-Version nutzt Du einen unterschiedlichen Installationsweg:

- **Home Assistant 2026.11 oder neuer:** Marketplace (ab Home Assistant 2026.11 in Home Assistant integriert)
- **Home Assistant 2026.9 bis 2026.10:** HACS (externe Integration; muss separat installiert werden)


### Installation über den Home Assistant Marketplace (Home Assistant 2026.11+)

HACS ist ab Home Assistant 2026.11 als Marketplace in Home Assistant integriert. Die Menüführung kann sich je nach Home-Assistant-Version unterscheiden. Verwende diesen Weg, sobald der Marketplace in deiner Installation verfügbar ist.

1. **Einstellungen → Marketplace** öffnen. Du kannst den Marketplace durchsuchen, ohne dass ein GitHub-Konto erforderlich ist.
2. Im Menü die Funktion zum Hinzufügen eines benutzerdefinierten Repositorys öffnen.
3. Die Repository-Adresse eintragen und als Typ **Integration** auswählen.
4. Das Repository hinzufügen. Home Assistant wird Dich dann auffordern, Dich über GitHub zu autorisieren (GitHub Device Flow). Dazu ist ein GitHub-Konto erforderlich.
5. Nach erfolgreicher GitHub-Autorisierung: **AVITANA aira luce** installieren und Home Assistant anschließend neu starten.

> **Hinweis:** Dieses Repository ist ein Test-/Custom-Repository. Es wird nicht vom Home-Assistant-Projekt erstellt oder unterstützt; Community-Inhalte sind Community-Erweiterungen ohne offizielle Unterstützung.

### Installation über HACS (Home Assistant 2026.9–2026.10, Legacy-Weg)

Für ältere Home-Assistant-Versionen (2026.9–2026.10) kann das Repository als benutzerdefiniertes HACS-Repository hinzugefügt werden. HACS muss bereits installiert und eingerichtet sein.

Die aktuelle Installationsanleitung für HACS steht unter [hacs.xyz](https://www.hacs.xyz/).

1. In Home Assistant **HACS → Integrationen** öffnen.
2. Das Menü oben rechts öffnen und **Benutzerdefinierte Repositories** auswählen.
3. Die Repository-Adresse eintragen und als Kategorie **Integration** auswählen.
4. Das Repository hinzufügen und anschließend **AVITANA aira luce** in HACS öffnen.
5. **Herunterladen** auswählen und den Dialog abschließen.
6. Home Assistant neu starten.

## Integration hinzufügen

Nach Installation und Neustart:

1. **Einstellungen → Geräte & Dienste → Integrationen** öffnen.
2. Unter **Entdeckt** die Karte **AVITANA aira luce** suchen und **Hinzufügen** auswählen.
3. Im Dialog das erkannte Gerät auswählen und die Einrichtung bestätigen.
4. Falls keine Karte unter **Entdeckt** erscheint, **Integration hinzufügen** auswählen und nach **AVITANA aira luce** suchen.
5. In der manuellen Einrichtung Host/IP-Adresse und Port eingeben. Verwende den Standardport `80`.
6. Die Einrichtung abschließen.

> **Hinweis zur Bereichsauswahl (optionales Dashboard):** Wenn Du das mitgelieferte optionale Dashboard verwenden möchtest, ordne das Gerät beim Abschluss der Einrichtung **keinem Bereich (Zimmer)** zu, sondern wähle **Überspringen und fertigstellen**. Durch die Zuweisung eines Bereichs können sich die generierten Entity-IDs ändern, wodurch die Verweise im optionalen Dashboard nicht mehr funktionieren.

Der manuelle Einrichtungsdialog fragt nach Host/IP-Adresse und Port. Er fragt nicht nach einem Anzeigenamen, Benutzernamen, Passwort oder Token.

Die automatische Erkennung verwendet das lokale Zeroconf/mDNS. Im Heimnetz ist das Gerät außerdem üblicherweise unter `http://airaluce.local` erreichbar. Wenn der Router oder das Netzwerk mDNS nicht weiterleitet, verwende die IP-Adresse.

## Einrichtung prüfen

Der aktuelle Teststand der Integration und des Repositorys verwendet die Version `0.1.0` beziehungsweise in HACS die Release-Version `v0.1.0`.

Öffne **Einstellungen → Geräte & Dienste** und prüfe, ob AVITANA aira luce als eingerichtete Integration und Gerät erscheint. Je nach Home-Assistant-Entity-Registry können die Entity-IDs abweichen; typische Entitäten sind:

| Funktion | Typische Entity-ID | Verwendung |
| --- | --- | --- |
| Licht | `light.avitana_aira_luce` | Ein/Aus, Helligkeit und Farbtemperatur der ausgewählten Zone |
| Lüfter | `fan.avitana_aira_luce_fan` | Ein/Aus und vier Lüfterstufen |
| Zonenauswahl | `select.avitana_aira_luce_zone` | `Top`, `Bottom` oder `Top+Bottom` auswählen |
| Geräte-Hauptschalter | `switch.avitana_aira_luce_power` | Geräte-Hauptschalter ein- oder ausschalten |
| Statussensoren | `sensor.avitana_aira_luce_brightness_top`, `sensor.avitana_aira_luce_brightness_bottom`, `sensor.avitana_aira_luce_color_top`, `sensor.avitana_aira_luce_color_bottom` | Helligkeits- und Farbwerte der Zonen |
| Update-Status | `update.avitana_aira_luce` | Zeigt den von HACS bereitgestellten Installationsstatus des Repositorys; aktuell sind `installed_version` und `latest_version` beide `v0.1.0`, daher ist kein Update verfügbar |

Die tatsächlichen Entity-IDs findest Du unter **Einstellungen → Geräte & Dienste → AVITANA aira luce → Entitäten** oder in den Werkzeugen unter **Zustände** (**Einstellungen → Werkzeuge → Zustände**).

## Optionales Dashboard installieren

Die Integration funktioniert ohne das mitgelieferte Dashboard. Das Dashboard ist eine zusätzliche Lovelace-Oberfläche und setzt die passende Geräte-/Firmwarevariante sowie die von der YAML-Datei erwarteten Entitäten voraus. Wenn Deine Entity-IDs abweichen, müssen die Verweise in der Dashboard-YAML angepasst werden.

Kopiere die Dateien in die Home-Assistant-Konfiguration. Wenn Dein System Home Assistant OS nutzt, kannst Du das über die Samba-share-App machen (z. B. `\\HOMEASSISTANT\config` im Windows-Explorer). 

> **Hinweis:** Die Samba-share-App ist nur auf **Home Assistant OS** verfügbar. Bei Container-Installationen (Docker, Podman, etc.) müssen die Dateien über andere Methoden kopiert werden (z. B. direkt im Container oder über sftp/ssh).

| Quelldatei/-ordner im Repository | Ziel im Home-Assistant-Konfigurationsordner |
| --- | --- |
| `dashboard/airaluce.yaml` | `airaluce.yaml` |
| `dashboard/packages/airaluce_dashboard.yaml` | `packages/airaluce_dashboard.yaml` |
| `dashboard/www/airaluce-zone-control.js` | `www/airaluce-zone-control.js` |

Lege die Ordner `packages` und `www` an, falls sie noch nicht existieren.

### Packages-Eintrag prüfen

Home Assistant lädt das Dashboard-Package nur, wenn `configuration.yaml` Packages einbindet. Prüfe, ob bereits ein entsprechender Eintrag vorhanden ist:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Lege keinen zweiten `homeassistant:`-Block an. Wenn es bereits einen solchen Block gibt, ergänze nur die eingerückte `packages`-Zeile darin. Beispiel:

```yaml
homeassistant:
  name: Home Assistant
  packages: !include_dir_named packages
```

Die Datei `dashboard/configuration.yaml` ist eine Vorlage und soll nicht unverändert über eine bestehende Home-Assistant-Konfiguration kopiert werden.

Prüfe die Home-Assistant-Konfiguration mit der in deiner Installation verfügbaren Konfigurationsprüfung und starte Home Assistant danach neu. Das Package registriert das Dashboard unter **AVITANA aira luce** in der Seitenleiste.

## Einschränkungen und Netzwerk

- Die Home-Assistant-Integration kommuniziert lokal per HTTP mit dem Gerät; der Standard-Port ist `80`. Es ist keine Cloud-Verbindung erforderlich.
- Die Integration setzt voraus, dass Home Assistant das Gerät im Netzwerk erreichen kann. Im reinen Setup-AP-Betrieb ist das Gerät nicht automatisch Teil des Heimnetzwerks und daher normalerweise nicht von Home Assistant erreichbar.
- **Setup-AP-Verhalten:** Ein Gerät ohne gespeicherte WLAN-Zugangsdaten startet den AP beim Einschalten automatisch. Ein bereits konfiguriertes Gerät mit ausgefallenem Heim-WLAN startet den Setup-AP nicht automatisch. Der Access Point muss dann durch etwa sieben Sekunden langes Betätigen der Auswahltaste der Zonen auf der Fernbedienung der Leuchte geöffnet werden.
- Die Geräte-IP wird per DHCP vergeben. Bei einer geänderten Adresse müssen Integration und gegebenenfalls Dashboard-Verweise aktualisiert werden; eine Router-DHCP-Reservierung kann das vermeiden.
- Das Gerät verwendet HTTP ohne TLS. Verwende es nur in einem vertrauenswürdigen lokalen Netzwerk und leite den Geräteport nicht direkt aus dem Internet weiter.
- Das optionale Dashboard ist nicht Voraussetzung für die Integration und kann je nach Gerätevariante und Entity-IDs Anpassungen benötigen.

### Das Verhalten der Hardware-Ansteuerung bei der Zonenumschaltung auf „Beide" (Top+Bottom)

Bei der Umschaltung der Zonenauswahl auf **„Beide"** (Top+Bottom) springen die Schieberegler für Helligkeit und Farbe in Home Assistant und in der Steuerungs-Hauptseite des Web-Interfaces sofort auf die Werte der Zone **„Unten"**. Die Hardware wird jedoch **nicht sofort angesteuert**, um zu verhindern, dass unerwünschte Hardware-Schaltungen auftreten, wenn Du beispielsweise mit der Auswahltaste der Zonen auf der Fernbedienung über die Zonenauswahl **„Beide"** (Top+Bottom) hinwegsteppen möchtest, um die Zonenauswahl **„Oben"** zu erreichen.

**Erst wenn einer der Werte für Helligkeit oder Farbe verändert wird** – über die Regler in Home Assistant, in der Steuerungs-Hauptseite des Web-Interfaces oder auf der Fernbedienung – passiert Folgendes:
- Der veränderte Wert wird für beide Zonen in der Hardware eingestellt.
- **Gleichzeitig wird auch der andere Wert von Zone „Unten" der Zone „Oben" in der Hardware zugewiesen.**

Beispiel: Wenn Du die **Helligkeit** veränderst, wird nicht nur die neue Helligkeit, sondern auch die aktuelle **Farbe** von Zone „Unten" auf Zone „Oben" übernommen.

## Fehlerbehebung

### Gerät wird nicht automatisch gefunden

- Prüfe, ob Gerät und Home Assistant mit dem Heimnetzwerk verbunden sind und sich gegenseitig erreichen können.
- Prüfe im Router die aktuelle IP-Adresse des Geräts.
- Öffne `http://<GERÄTE-IP>/api/info` im Browser. Wenn keine Antwort kommt, zuerst WLAN, IP-Adresse und Netzwerk-/Firewall-Einstellungen prüfen.
- Wenn die API erreichbar ist, füge die Integration manuell mit IP-Adresse und Port `80` hinzu. mDNS/Zeroconf kann durch VLANs, Gastnetzwerke oder Client-Isolation blockiert sein.

### Integration ist eingerichtet, aber das Gerät wird nicht aktualisiert

- Prüfe, ob sich die Geräte-IP geändert hat.
- Prüfe, ob Home Assistant und Gerät weiterhin im selben erreichbaren lokalen Netzwerk liegen.
- Prüfe das Home-Assistant-Protokoll auf Meldungen zu `airaluce` und lade die Integration nach einer Netzwerkänderung neu.

### Web Access Point oder lokale Oberfläche ist nicht erreichbar

- Verwende für den lokalen Zugriff `http://`, nicht `https://`. Beispiele sind `http://192.168.4.1`, `http://192.168.5.1` und `http://<AP-IP>/control-mode/setup`.
- Suche nach der tatsächlich ausgestrahlten Setup-SSID. Bei belegtem Standardnetz kann die Firmware einen nummerierten Setup-Namen und eine andere IP verwenden.
- Verwende das Setup-Passwort `AiraLuce123` und die zum Setup-Netz gehörende IP-Adresse.
- Bei einem bereits eingerichteten Gerät kann der AP deaktiviert sein. Öffne ihn in diesem Fall durch etwa sieben Sekunden langes Betätigen der Auswahltaste der Zonen auf der Fernbedienung der Leuchte.
- Bleibe beim lokalen Betrieb mit dem Setup-WLAN verbunden, auch wenn das Smartphone meldet, dass kein Internet verfügbar ist.

### Dashboard fehlt oder zeigt Fehler

- Prüfe, dass `airaluce_dashboard.yaml` im eingebundenen `packages`-Ordner liegt und `configuration.yaml` den Packages-Eintrag enthält.
- Prüfe, dass `airaluce-zone-control.js` im Ordner `www` liegt und die referenzierten Entities in Home Assistant vorhanden sind.
- Wenn du `airaluce-zone-control.js` aktualisierst, erhöhe auch den Versionswert hinter `?v=` in `packages/airaluce_dashboard.yaml`. Dadurch lädt der Browser die neue JavaScript-Datei statt einer zwischengespeicherten Version.
- Prüfe die Home-Assistant-Konfiguration und starte Home Assistant nach Änderungen neu. Lade anschließend den Browser vollständig neu.

## Support und Lizenz

Fehlerberichte und Verbesserungsvorschläge bitte über [GitHub Issues](https://github.com/Nordelektronik-GmbH/airaluce_Marketplace_test/issues) melden. Füge bei Fehlerberichten nach Möglichkeit Home-Assistant-Version, Integrationsversion und relevante Protokollmeldungen bei. Veröffentliche keine WLAN-Passwörter, Tokens oder sonstigen Zugangsdaten.

Die Lizenzbedingungen stehen in [LICENSE](LICENSE).