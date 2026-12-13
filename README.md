<div align="center">

# DeckHost & DeckSystem

**PC-Spiele und den Desktop direkt in den Browser streamen – ohne Port-Forwarding.**

![Status](https://img.shields.io/badge/Status-Beta%20v0.9-d29922?style=for-the-badge&logo=github&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![GPU](https://img.shields.io/badge/GPU-NVIDIA%20NVENC-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Tunnel](https://img.shields.io/badge/Tunnel-Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
[![Webseite](https://img.shields.io/badge/Web--UI-steam--deck.xo.je-0969da?style=for-the-badge&logo=googlechrome&logoColor=white)](http://steam-deck.xo.je)

</div>

> [!WARNING]
> **Beta-Hinweis**
> Dieses Projekt befindet sich noch in der **Beta-Phase**:
> - Einzelne Funktionen laufen noch nicht komplett rund oder fehlen noch.
> - Die Webseite ([http://steam-deck.xo.je](http://steam-deck.xo.je)) wird aktuell noch überarbeitet und ist noch nicht ganz fertig.

---

## Was kann DeckHost?

- **Flüssiger Stream:** Überträgt Bild, Maus und Tastatur mit geringer Verzögerung direkt in den Browser.
- **Kein Router-Setup:** Erstellt über `cloudflared` automatisch eine Verbindung – ohne Port-Freigaben.
- **Sichere Kopplung:** Verbindet deinen PC einmalig per 6-stelliger PIN mit deinem Account.

---

## Vorschau der App-Oberfläche (`DeckHost.exe`)

> Lege deine Screenshots unter diesen Namen in den Ordner `docs/images/`, dann erscheinen sie hier automatisch.

| Hauptfenster (`DeckHost.exe`) | PIN-Kopplung | Web-Ansicht (`http://steam-deck.xo.je`) |
| :---: | :---: | :---: |
| ![Hauptfenster](docs/images/ui-main.png) | ![PIN-Kopplung](docs/images/ui-pin.png) | ![Web-Ansicht](docs/images/ui-web.png) |

---

## Voraussetzungen

- **Host-PC:** Windows 10 oder 11 (64-Bit) mit einer **NVIDIA-Grafikkarte** (ab GTX 10-Serie / RTX-Serie)
- **Zweitgerät:** Chrome, Edge oder Brave auf PC, Laptop oder Tablet

---

## Einrichtung in 4 Schritten

### 1. Herunterladen & Entpacken
1. Lade die ZIP-Datei unter **Releases** herunter und entpacke sie (z. B. nach `C:\DeckHost`).
2. Im Ordner müssen **`DeckHost.exe`**, **`ffmpeg.exe`** und **`cloudflared.exe`** zusammen liegen.

![Schritt 1 – Programmordner](docs/images/step1-folder.png)

---

### 2. Account auf der Webseite erstellen
1. Öffne **[http://steam-deck.xo.je](http://steam-deck.xo.je)** im Browser.
2. Erstelle ein Konto und melde dich an.

![Schritt 2 – Browser Login](docs/images/step2-web-login.png)

---

### 3. Webseite in `DeckHost.exe` eintragen
1. Starte **`DeckHost.exe`** auf deinem PC.
2. Klicke auf **`Web-Adresse`**, trage genau diese Adresse ein und klicke auf **`OK`**:
   ```text
   [http://steam-deck.xo.je/api.php](http://steam-deck.xo.je/api.php)
   ```

![Schritt 3 – Web-Adresse eintragen](docs/images/step3-app-url.png)

---

### 4. PC per PIN verknüpfen & starten
1. Klicke in `DeckHost.exe` auf **`Web verknüpfen`**, um deine **6-stellige PIN** anzuzeigen.
2. Gib diese PIN im Browser auf **[http://steam-deck.xo.je](http://steam-deck.xo.je)** ein.
3. Sobald oben rechts **`PC ONLINE`** steht, kannst du ein Spiel oder den Desktop starten.

![Schritt 4 – PIN im Browser eingeben](docs/images/step4-web-pin.png)

---

## Bekannte Einschränkungen (Beta)

- **Webseite noch im Aufbau:** Design und Funktionen auf [http://steam-deck.xo.je](http://steam-deck.xo.je) werden gerade noch erweitert.
- **Noch kein Ton:** Audio wird im Browser aktuell noch nicht übertragen.
- **Läuft über HTTP:** Manche Browser blockieren ohne HTTPS Funktionen wie *Pointer Lock* (Maus einfangen).
- **Nur NVIDIA (aktuell):** AMD-Grafikkarten werden in dieser Version noch nicht unterstützt.
