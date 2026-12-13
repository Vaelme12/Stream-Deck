<div align="center">

# DeckHost & DeckSystem

**PC-Spiele und Desktop mit geringer Latenz direkt in den Browser streamen – ohne Port-Forwarding.**

[![GitHub Release](https://img.shields.io/github/v/release/Vaelme12/DeckHost?include_prereleases&style=for-the-badge&logo=github&label=Release&color=1f6feb)](../../releases)
[![GitHub Downloads](https://img.shields.io/github/downloads/Vaelme12/DeckHost/total?style=for-the-badge&logo=github&label=Downloads&color=238636)](../../releases)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/Vaelme12/DeckHost?style=for-the-badge&logo=github&label=Letztes%20Update&color=30363d)](../../commits)
[![GitHub Issues](https://img.shields.io/github/issues/Vaelme12/DeckHost?style=for-the-badge&logo=github&label=Issues&color=d29922)](../../issues)

[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--Bit)-0078D6?style=flat-square&logo=windows&logoColor=white)](#systemvoraussetzungen)
[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](#systemvoraussetzungen)
[![NVIDIA NVENC](https://img.shields.io/badge/Encoder-NVIDIA%20NVENC%20H.264-76B900?style=flat-square&logo=nvidia&logoColor=white)](#funktionen)
[![Cloudflare Tunnel](https://img.shields.io/badge/Tunnel-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)](#funktionen)
[![Web-Interface](https://img.shields.io/badge/Web--UI-steam--deck.xo.je-0969da?style=flat-square&logo=googlechrome&logoColor=white)](http://steam-deck.xo.je)

</div>

---

> [!WARNING]
> **Beta-Hinweis**
> Dieses Projekt befindet sich aktuell in einer **frühen Beta-Phase**:
> - Einzelne Funktionen laufen noch nicht komplett stabil oder befinden sich noch im Aufbau.
> - Die zugehörige Webseite ([http://steam-deck.xo.je](http://steam-deck.xo.je)) wird derzeit noch aktiv überarbeitet und ist noch nicht vollständig fertiggestellt.

---

## Funktionen

- **Hardware-Video-Encoding:** Nutzt `ffmpeg` mit **NVIDIA NVENC (H.264)** auf dem Host-PC und **WebCodecs** im Browser für flüssige Übertragung.
- **Kein Port-Forwarding erforderlich:** Baut über `cloudflared` automatisch einen gesicherten Tunnel auf und meldet den Online-Status an das Web-Interface.
- **Einmalige PIN-Kopplung:** Verknüpft den Windows-PC über eine 6-stellige Einmal-PIN mit dem eigenen Benutzerkonto; Stream-Sitzungen werden über zeitlich begrenzte Tickets abgesichert.
- **Maus- und Tastatursteuerung:** Überträgt Mausbewegungen per **Pointer Lock** und Tastatureingaben über Windows-Scancodes direkt an den PC.
- **Spiele- und Desktop-Modus:** Überträgt wahlweise einzelne Spiele oder den gesamten Hauptbildschirm.

---

## Einblick in die Benutzeroberfläche (`DeckHost.exe`)

> Lege deine Screenshots unter den angegebenen Dateinamen im Ordner `docs/images/` ab, damit sie hier automatisch angezeigt werden.

| Hauptfenster (`DeckHost.exe`) | Web-Verknüpfung & Tunnel | Web-Dashboard (`http://steam-deck.xo.je`) |
| :---: | :---: | :---: |
| ![DeckHost Hauptfenster](docs/images/ui-main.png) | ![DeckHost Web-Verknüpfung](docs/images/ui-link.png) | ![Web-Dashboard](docs/images/ui-web.png) |
| *Statusanzeige, lokale IPs & Geräte* | *Web-Adresse, PIN & Tunnel-Status* | *Spielebibliothek & Stream-Ansicht* |

---

## Systemvoraussetzungen

- **Host-PC:** Windows 10 oder Windows 11 (64-Bit)
- **Grafikkarte:** NVIDIA GPU mit NVENC-Unterstützung (GTX 10-Serie oder neuer / RTX-Serie)
- **Browser (Client):** Aktueller Chromium-Browser (**Google Chrome**, **Microsoft Edge** oder **Brave**) auf PC, Laptop oder Tablet
- **Netzwerk:** Stabile Internetverbindung (einige Schul- oder Firmennetzwerke blockieren WebSockets oder `trycloudflare.com`)

---

## Anleitung: Installation & Einrichtung

### Schritt 1: `DeckHost` herunterladen und entpacken
1. Lade das aktuelle Release-Archiv unter **[Releases](../../releases)** herunter.
2. Entpacke den gesamten Ordner an einen festen Speicherort auf deinem PC (z. B. `C:\DeckHost`).
3. Stelle sicher, dass **`DeckHost.exe`**, **`ffmpeg.exe`** und **`cloudflared.exe`** gemeinsam im selben Ordner liegen.

![Schritt 1 – Programmordner](docs/images/step1-folder.png)

---

### Schritt 2: Benutzerkonto im Browser erstellen
1. Öffne im Browser die Webseite **[http://steam-deck.xo.je](http://steam-deck.xo.je)**.
2. Registriere ein neues Benutzerkonto mit einem langen, einmaligen Passwort und melde dich an.

![Schritt 2 – Registrierung und Login im Browser](docs/images/step2-web-register.png)

---

### Schritt 3: Web-Adresse in `DeckHost.exe` eintragen
1. Starte **`DeckHost.exe`** auf deinem Windows-PC (falls Windows SmartScreen erscheint, klicke auf *Weitere Informationen* und *Trotzdem ausführen*).
2. Klicke im `DeckHost`-Fenster auf **`Web-Adresse`**.
3. Trage exakt folgende URL ein und bestätige mit **`OK`**:
   ```text
   [http://steam-deck.xo.je/api.php](http://steam-deck.xo.je/api.php)
   ```

![Schritt 3 – Web-Adresse in DeckHost eingeben](docs/images/step3-app-url.png)

---

### Schritt 4: Kopplungs-PIN in der App erzeugen
1. Klicke im `DeckHost`-Hauptfenster auf **`Web verknüpfen`**.
2. In der App wird nun eine **6-stellige PIN** angezeigt (diese ist 10 Minuten gültig).

![Schritt 4 – 6-stellige PIN in DeckHost](docs/images/step4-app-pin.png)

---

### Schritt 5: PIN im Browser eingeben und PC verknüpfen
1. Wechsle zurück in deinen Browser auf **[http://steam-deck.xo.je](http://steam-deck.xo.je)**.
2. Gib die **6-stellige PIN** aus Schritt 4 in das Feld **`KOPPLUNGS-PIN`** ein und bestätige die Eingabe.
3. Nach wenigen Sekunden startet der Tunnel automatisch und oben rechts auf der Webseite erscheint der Status **`PC ONLINE`**.

![Schritt 5 – PIN im Browser eingeben](docs/images/step5-web-pin.png)

---

### Schritt 6: Spiel oder Desktop im Browser streamen
1. Wähle auf **[http://steam-deck.xo.je](http://steam-deck.xo.je)** ein Spiel aus deiner Bibliothek aus oder starte die **Desktop-Übertragung**.
2. Nutze im Stream-Fenster die Schaltflächen **`VOLLBILD`** und **`MAUS FANGEN`**, um deinen PC direkt über den Browser zu steuern.

![Schritt 6 – Laufender Stream im Browser](docs/images/step6-stream.png)

---

## Bekannte Beta-Einschränkungen

- **Webseite in Überarbeitung:** Oberfläche, Spiele-Launcher und Kontofunktionen auf [http://steam-deck.xo.je](http://steam-deck.xo.je) werden aktuell überarbeitet und sind noch nicht komplett fertig.
- **Kein Audio im Browser:** Die Tonübertragung vom Host-PC zum Browser ist in dieser Beta-Version noch nicht enthalten.
- **HTTP-Verbindung:** Da die Seite aktuell über `http://` läuft, schränken manche Browser Funktionen wie *Pointer Lock* oder *WebCodecs* ein, bis SSL eingerichtet ist.
- **Eingeschränkte Netzwerke:** Schul- oder Firmen-WLANs blockieren teilweise ausgehende Cloudflare-Tunnel (`trycloudflare.com`) oder WebSocket-Verbindungen.

---

<div align="center">
<sub>Entwickelt von <a href="https://github.com/Vaelme12">Vaelme12</a> · Beta-Version</sub>
</div>
