<div align="center">

# DeckHost & DeckSystem

**PC-Spiele und den Desktop direkt in den Browser streamen – ohne Port-Forwarding.**

![Status](https://img.shields.io/badge/Status-Beta%20v0.9-d29922?style=for-the-badge&logo=github&logoColor=white)
![Download](https://img.shields.io/badge/Download-Nur%201x%20DeckHost.exe-238636?style=for-the-badge&logo=windows&logoColor=white)
![System](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--Bit)-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![GPU](https://img.shields.io/badge/GPU-Nur%20NVIDIA%20NVENC-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
[![Webseite](https://img.shields.io/badge/Web--UI-steam--deck.xo.je-0969da?style=for-the-badge&logo=googlechrome&logoColor=white)](http://steam-deck.xo.je)

</div>

> [!WARNING]
> **Beta-Hinweis**
> Dieses Projekt befindet sich noch in der **Beta-Phase**:
> - Einzelne Funktionen laufen noch nicht komplett stabil oder fehlen noch.
> - **Ton (Audio)** und **AMD-Grafikkarten** werden aktuell noch nicht unterstützt.
> - Die Webseite ([http://steam-deck.xo.je](http://steam-deck.xo.je)) wird derzeit noch überarbeitet und ist noch nicht vollständig fertig.

---

## Was ist DeckHost?

- **Nur eine einzige Datei:** Du musst nur die **`DeckHost.exe`** herunterladen – keine weiteren Downloads, keine Installation und kein Entpacken. Alles Benötigte ist bereits integriert und wird beim Start automatisch eingerichtet.
- **Direkt im Browser spielen:** Überträgt Bild, Maus und Tastatur mit geringer Verzögerung auf PC, Laptop oder Tablet.
- **Kein Router-Setup:** Erstellt automatisch eine Verbindung – ohne Port-Freigaben im Router.
- **Einfache PIN-Kopplung:** Verbindet deinen PC einmalig per 6-stelliger PIN mit deinem Benutzerkonto.

---

## Vorschau der Benutzeroberfläche (`DeckHost.exe`)

| Hauptfenster (`DeckHost.exe`) | PIN-Kopplung | Web-Ansicht (`http://steam-deck.xo.je`) |
| :---: | :---: | :---: |
| ![Hauptfenster](docs/images/Screenshot%202026-12-13%20212735.png) | ![PIN-Kopplung](docs/images/Screenshot%202026-12-13%20212959.png) | ![Web-Ansicht](docs/images/screenshot-2026-12-13-213110.png) |

---

## Voraussetzungen

- **Host-PC:** Windows 10 oder 11 (64-Bit) mit einer **NVIDIA-Grafikkarte** (ab GTX 10-Serie / RTX-Serie)
- **Zweitgerät:** Aktueller Browser (**Chrome**, **Edge** oder **Brave**) auf PC, Laptop oder Tablet

---

## Einrichtung in 4 Schritten

### 1. `DeckHost.exe` herunterladen und starten
1. Lade unter **[Releases](../../releases)** nur die eine Datei **`DeckHost.exe`** herunter.
2. Starte **`DeckHost.exe`** per Doppelklick (falls Windows SmartScreen erscheint, klicke auf *Weitere Informationen* und *Trotzdem ausführen*). Alle benötigten Komponenten werden automatisch im Hintergrund eingerichtet.

![Schritt 1 – Einzelne DeckHost.exe](docs/images/Screenshot%202026-12-13%20213250.png)

---

### 2. Account auf der Webseite erstellen
1. Öffne **[http://steam-deck.xo.je](http://steam-deck.xo.je)** im Browser.
2. Erstelle ein Benutzerkonto und melde dich an.

![Schritt 2 – Browser Login](docs/images/screenshot-2026-12-13-213326.png)

---

### 3. Web-Adresse in `DeckHost.exe` eintragen & PIN erzeugen
1. Klicke in **`DeckHost.exe`** auf **`Web-Adresse`**, trage exakt diese URL ein und bestätige mit **`OK`**:
   ```text
   [http://steam-deck.xo.je/api.php](http://steam-deck.xo.je/api.php)
   ```
2. Klicke anschließend in **`DeckHost.exe`** auf **`Web verknüpfen`**, damit die **6-stellige Web-PIN** angezeigt wird.

![Schritt 3 – Web-PIN in DeckHost erzeugen](docs/images/Screenshot%202026-12-13%20213418.png)

---

### 4. PIN im Browser eingeben & PC verbinden
1. Gib die angezeigte **6-stellige PIN** im Browser auf **[http://steam-deck.xo.je](http://steam-deck.xo.je)** in das Feld **`KOPPLUNGS-PIN`** ein und klicke auf **`PC VERKNÜPFEN`**.
2. Sobald oben rechts **`PC ONLINE`** steht, kannst du ein Spiel oder den Desktop starten.

![Schritt 4 – PC einmalig verknüpfen im Browser](docs/images/screenshot-2026-12-13-214439.png)

---

## Bekannte Einschränkungen (Beta)

- **Noch kein Ton:** Die Tonübertragung vom PC in den Browser ist in dieser Version noch nicht eingebaut.
- **Nur NVIDIA-Grafikkarten:** AMD-GPUs werden aktuell noch nicht unterstützt.
- **Webseite noch im Aufbau:** Design und Funktionen auf [http://steam-deck.xo.je](http://steam-deck.xo.je) werden derzeit noch überarbeitet.
- **Läuft über HTTP:** Ohne HTTPS blockieren manche Browser Funktionen wie *Pointer Lock* (Maus einfangen).
