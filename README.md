# Testnetzwerk mit DHCP und DNS

In diesem Projekt habe ich in VirtualBox ein kleines Testnetzwerk aufgebaut. Ein Linux-Server vergibt die IP-Adressen (DHCP) und löst Namen in IP-Adressen auf (DNS). Danach habe ich absichtlich Fehler eingebaut und sie Schritt für Schritt gesucht.

## Netzwerkplan

![Netzwerkplan](bilder/netzwerkplan.png)

| | Wert |
|---|---|
| Netz | 172.16.1.0/24 (Maske 255.255.255.0) |
| Server | srv01, statische IP 172.16.1.1 |
| DHCP-Bereich | 172.16.1.100 bis 172.16.1.200, Lease 12 Stunden |
| Gateway und DNS für die Clients | 172.16.1.1 |
| Domäne | testnetz.lan |
| Client | client01, IP per DHCP |

Das Testnetz ist vom Heimnetz getrennt. Sonst gäbe es zwei DHCP-Server in einem Netz, und die Geräte zu Hause könnten falsche Adressen bekommen.

## Aufbau

| | srv01 | client01 |
|---|---|---|
| System | Ubuntu Server 26.04 LTS | Ubuntu Server 26.04 LTS |
| RAM / CPU / Festplatte | 2 GB / 2 / 25 GB | 2 GB / 1 / 10 GB |
| Adapter 1 | NAT (Internet für Updates) | internes Netzwerk „intnet“ |
| Adapter 2 | internes Netzwerk „intnet“ | – |
| Aufgabe | DHCP- und DNS-Server (dnsmasq) | Client ohne Internet |

Das interne Netzwerk funktioniert wie ein Switch: Beide VMs sind daran angeschlossen.

## Was ich gemacht habe

1. Netzwerkplan erstellt und mit draw.io gezeichnet
2. Zwei VMs in VirtualBox erstellt und Ubuntu Server installiert
3. Dem Server eine statische IP-Adresse gegeben
4. DHCP und DNS mit dnsmasq eingerichtet
5. Fehler eingebaut und gesucht

Für die Arbeit am Server habe ich eine Portweiterleitung in VirtualBox eingerichtet (Host-Port 2222 auf Port 22). So kann ich mich von Windows aus per SSH verbinden: `ssh -p 2222 arsientii@127.0.0.1`

## Statische IP-Adresse (Netplan)

Datei `/etc/netplan/00-installer-config.yaml`, Teil für Adapter 2:

```yaml
    enp0s8:
      accept-ra: true
      dhcp4: false
      addresses:
        - 172.16.1.1/24
```

Danach `sudo netplan apply`.

## DHCP und DNS (dnsmasq)

Datei `/etc/dnsmasq.d/testnetz.conf`:

```
# Nur im Testnetz arbeiten (Adapter 2)
interface=enp0s8
bind-interfaces
# DHCP: Adressbereich, Maske, Lease-Dauer
dhcp-range=172.16.1.100,172.16.1.200,255.255.255.0,12h
# Gateway fuer die Clients
dhcp-option=option:router,172.16.1.1
# DNS-Server fuer die Clients
dhcp-option=option:dns-server,172.16.1.1

# DNS: lokale Domaene
domain=testnetz.lan
local=/testnetz.lan/
expand-hosts
no-resolv
# DNS-Eintrag (A-Record) fuer den Server
host-record=srv01.testnetz.lan,srv01,172.16.1.1
# /etc/hosts des Servers nicht verwenden (127.0.1.1)
no-hosts
```

Für client01 musste ich keinen DNS-Eintrag schreiben. dnsmasq nimmt den Namen und die IP-Adresse aus der DHCP-Lease.

![DHCP-Ablauf](bilder/dhcp-ablauf.png)

## Ergebnis

Auf client01:

| Befehl | Ergebnis |
|---|---|
| `ip a` | 172.16.1.100/24, dynamic (per DHCP) |
| `ip route` | default via 172.16.1.1 (Gateway) |
| `resolvectl dns` | 172.16.1.1 (DNS-Server) |
| `ping -c 4 172.16.1.1` | 4 von 4 Antworten |
| `nslookup srv01.testnetz.lan` | 172.16.1.1 |
| `nslookup client01.testnetz.lan` | 172.16.1.100 |

Auf srv01 steht die Lease in `/var/lib/misc/dnsmasq.leases`: MAC-Adresse, IP-Adresse, Name und Ablaufzeit.

## Fehlertests

Ich habe absichtlich drei Fehler eingebaut. Bei der Fehlersuche habe ich zuerst das Kabel geprüft, dann die IP-Adresse, dann den Ping zum Server und am Ende den Namen.

| Test | Was ich auf dem Client gesehen habe | Ursache | Lösung |
|---|---|---|---|
| DNS-Dienst gestoppt | Ping auf die IP funktioniert, Ping auf den Namen nicht („Temporary failure in name resolution“) | dnsmasq war gestoppt | `sudo systemctl start dnsmasq` |
| Keine DHCP-Adresse | Netzwerkkarte UP und LOWER_UP, aber keine IPv4-Adresse, Ping: „Network is unreachable“ | dnsmasq war gestoppt | Dienst starten, `sudo networkctl reconfigure enp0s3` |
| Kabel getrennt | NO-CARRIER, state DOWN, keine IP-Adresse | Kabel in VirtualBox getrennt | Kabel wieder verbinden, der Client bekommt automatisch eine Adresse |

## Probleme während des Projekts

**Anmeldung funktionierte nicht.** Bei der Installation hatte ich das deutsche Tastaturlayout gewählt, meine Tastatur hat aber das englische Layout. Deshalb wurden einige Zeichen falsch eingegeben. Ich habe im Recovery Mode das Passwort zurückgesetzt und das Layout auf Englisch (US) umgestellt.

**dnsmasq startete nicht.** Im Log (`journalctl -u dnsmasq`) stand „bad option at line 4“. Mit `cat -n -A` habe ich gesehen, dass vor einem Kommentar ein „z“ stand. Vorher hatte `dnsmasq --test` „OK“ gezeigt, weil der Befehl meine Datei gar nicht geprüft hat. Richtig ist `dnsmasq --test -C /etc/dnsmasq.d/testnetz.conf`.

**Falsche DNS-Antwort.** Für srv01 kam zusätzlich die Adresse 127.0.1.1 zurück, weil dnsmasq die Datei `/etc/hosts` des Servers benutzt. Der Ping hat deshalb den Client selbst erreicht und nicht den Server. Mit `no-hosts` war das Problem gelöst.

**SSH-Verbindung abgebrochen.** Ich habe einen Befehl für den Client aus Versehen auf dem Server eingegeben und damit die Adresse des NAT-Adapters gelöscht. Über die lokale Konsole in VirtualBox habe ich die Adresse wiederhergestellt.

## Was ich gelernt habe

Ein DHCP-Server braucht selbst eine statische IP-Adresse. Deshalb habe ich zuerst die Adresse eingerichtet und erst danach DHCP und DNS.

Der DHCP-Server gibt dem Client nicht nur die IP-Adresse, sondern auch die Maske, das Gateway und den DNS-Server.

Der Client behält seine Adresse, solange die Lease gültig ist, auch wenn der DHCP-Server aus ist. Das habe ich beim zweiten Test gesehen.

Wenn der Ping auf die IP-Adresse funktioniert, aber nicht auf den Namen, liegt das Problem beim DNS.

Bei der Fehlersuche muss man die Ausgabe genau lesen. Mein Ping auf srv01 hat funktioniert, aber die Antwort kam von 127.0.1.1, also vom Client selbst. Und den Fehler in meiner Konfiguration habe ich erst im Log gefunden.

Die beiden Diagramme (Netzwerkplan und DHCP-Ablauf) habe ich selbst mit draw.io gezeichnet. Dabei habe ich gelernt, mit draw.io zu arbeiten: Symbole aus der Netzwerk-Bibliothek einfügen, Geräte mit Linien verbinden, Bereiche mit Rahmen gruppieren (Host → VirtualBox → VMs) und das Diagramm als PNG exportieren. Außerdem habe ich gelernt, dass ein Netzwerkplan zeigen muss, was worin läuft und über welchen Adapter jede Verbindung geht.
