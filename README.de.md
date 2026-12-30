# Fire TV Stick 2 (tank) → LineageOS

Einen **Fire TV Stick 2. Generation** (Codename `tank`) von Fire OS auf **LineageOS 12.1 (Android 5.1)** umbauen: ein werbefreies, Google-freies Android TV auf eigener Hardware.

Diese Anleitung bündelt die bestehenden Original-Guides und ergänzt sie um Praxis-Hinweise aus einem echten Durchlauf. Die eigentliche Arbeit machen die Skripte aus [`kerta1n/tank-convert`](https://github.com/kerta1n/tank-convert). **Lies die Anleitung einmal komplett durch, bevor du anfängst.**

🇬🇧 An English version is available in [README.md](README.md).

![Ablauf](flow.png)

> [!WARNING]
> Bootloader entsperren und Flashen geschieht auf eigenes Risiko und kann den Stick unbrauchbar machen. Die Amazon-Garantie erlischt. Mach das nur mit Hardware, die dir gehört.

---

## Welcher Stick?

Nur der **Fire TV Stick 2. Gen (`tank`)**, und nur solange er noch eine **Fire-OS-Version vor 7.2.7.3** läuft. Ist der Stick schon neuer, lässt er sich damit nicht entsperren. Andere Sticks (Lite, 3. Gen „sheldon" usw.) brauchen andere Anleitungen.

---

## Was du brauchst

**Hardware**
- Fire TV Stick 2. Gen
- Micro-USB-**Datenkabel** (nicht nur Ladekabel)
- etwas Leitfähiges zum Kurzschließen: Pinzette, Büroklammer oder ein Stück Draht (ein Kabelbinder-Draht reicht)
- etwas zum Öffnen des Gehäuses (Buttermesser, Plektrum)
- eine Fernbedienung **mit Power-Taste** oder ein Fernseher mit **HDMI-CEC**. Alternativ ein **USB-OTG-Hub mit Tastatur** (und optional Maus)

**Software**
- ein **Linux**-System (Live-USB reicht, z. B. Ubuntu). Der Exploit braucht direkten Hardwarezugriff und läuft nicht sauber unter Windows/macOS.
- `git`, `python3`, `python3-serial`, `adb`, `fastboot`
- **ModemManager muss deaktiviert sein**, sonst greift er auf den seriellen Port zu und der Exploit scheitert.

**Downloads**
- die LineageOS-ZIP mit `UNOFFICIAL` im Namen aus den [tank-convert-Releases](https://github.com/kerta1n/tank-convert/releases)
- optional eine passende **OpenGAPPS**-ZIP, wenn du Google-Dienste (Play Store, Assistant) willst

---

## Schritt 0: Linux vorbereiten

```bash
sudo apt update
sudo apt install -y git python3 python3-serial adb fastboot
sudo systemctl mask --now ModemManager
git clone https://github.com/kerta1n/tank-convert.git
cd tank-convert/amonet-tank-v1.2.2/amonet
chmod +x *.sh
```

Lade danach die LineageOS-ZIP (und optional OpenGAPPS) in den Ordner `tank-convert`.

> Auf manchen Distributionen heißen die Pakete `android-tools-adb` und `android-tools-fastboot` statt `adb`/`fastboot`.

---

## Schritt 1: Gehäuse öffnen und Kurzschlusspunkt finden

1. Hebel das Kunststoffgehäuse auf. Darunter sitzt ein Metallrahmen über CPU und Speicherchip.
2. Nimm die Metallabdeckung über dem Speicherchip ab. Der **Kurzschlusspunkt** liegt darunter.
3. Du musst die Punkte **`CLK`** und **`GND`** (Masse) verbinden. Die genaue Stelle zeigt das Foto im XDA-Guide: **[Foto des Shortpoints](https://xdaforums.com/attachments/fire-tv-stick-2-tank-jpg.4730951/)**.
4. Für Masse kannst du den Draht auch einfach an den gelöteten **Metallrahmen** (Kühlkörper) auf der Platine hängen, das ist ebenfalls GND.

![Mein Aufbau während des Exploits: der geöffnete Stick, die abgenommene Metallabdeckung, der Masse-Draht an der Platine, ein USB-OTG-Hub und Ubuntu bereit. Das Tablet zeigt die markierten CLK/GND-Punkte. Die Monitore sind aus Datenschutzgründen unkenntlich gemacht.](workbench.jpg)

Vollständige Bild-Anleitung zur Hardware:
**[XDA: Unlock / Root / TWRP / Unbrick Fire TV Stick 2nd gen (tank)](https://xdaforums.com/t/unlock-root-twrp-unbrick-fire-tv-stick-2nd-gen-tank.3907002/)**

> [!NOTE]
> Die Pin-Positionen zeichne ich hier bewusst **nicht** selbst nach. Ein falscher Kurzschluss kann den Stick beschädigen, nutze also immer das Original-Foto oben als Referenz.

---

## Schritt 2: Exploit ausführen (Bootrom)

Die Reihenfolge zählt: Skript **zuerst** starten, dann den Kurzschluss setzen und den Stick anstecken, damit er im Bootrom statt im normalen Preloader landet.

```bash
sudo ./bootrom-step.sh
```

Das Skript zeigt `Waiting for bootrom`. Jetzt:

1. `CLK` und `GND` kurzschließen.
2. Stick per Micro-USB an den Linux-Rechner anstecken.
3. Sobald das Skript den Port gefunden hat und loslegt, kommt irgendwann **„Remove the short and press Enter"**. Erst dann den Kurzschluss lösen und Enter drücken.

Das Skript flasht nacheinander lk-payload, TZ, LK, Microloader und Preloader und rebootet am Ende in einen **entsperrten Fastboot-Zustand**.

> [!TIP]
> **Stolperfallen aus der Praxis:**
> - Bleibt es bei `Waiting for bootrom` hängen: abbrechen, Stick trennen, Schritt 2 neu starten. Meist sitzt der Short nicht richtig oder zu kurz.
> - Fehler **„downgrade failure"**: in `amonet/modules/main.py` die `if`-Abfrage in den Zeilen 114–116 auskommentieren und erneut versuchen.
> - **ModemManager** wirklich deaktivieren (Schritt 0), sonst klemmt der serielle Port.

---

## Schritt 3: TWRP starten

Nach dem Reboot in Fastboot:

```bash
sudo ./fastboot-step.sh
```

Das flasht TWRP in die Recovery und startet den Stick in **TWRP** (Recovery-Oberfläche).

> **Kommst du nicht in Fastboot?** Nutze den mitgelieferten `gpt-fix-tank`-Ordner nach [dieser Anleitung](https://xdaforums.com/t/unlock-root-twrp-unbrick-fire-tv-stick-2nd-gen-tank.3907002/post-79056952). Wenn der `gpt`-Fix mehrfach nicht hilft und der Short sicher saß: Repo löschen, neu klonen und den Exploit ohne den Fix erneut versuchen.

---

## Schritt 4: LineageOS flashen

In TWRP (Bedienung per USB-OTG-Tastatur oder, falls aktiv, HDMI-CEC):

1. **Wipe**: Data, System und Cache löschen.
2. Die **LineageOS-ZIP** flashen (per TWRP-Dateiauswahl oder `adb sideload`).
3. Direkt danach, **ohne Neustart**, optional die **OpenGAPPS-ZIP** flashen.
4. Neu starten.

`adb sideload` von Linux aus:

```bash
adb sideload lineage-12.1-UNOFFICIAL-tank.zip
```

Original-Thread mit allen Details:
**[XDA: ROM Unlocked tank LineageOS 12.1](https://xdaforums.com/t/rom-unlocked-tank-lineageos-12-1.3961110/)**

> [!IMPORTANT]
> Kopiere **keine** APKs in den Speicher, solange du in TWRP bist. Sie gehören danach `root` und lassen sich unter LineageOS nicht mehr löschen (außer du rootest den Stick).

---

## Schritt 5: Erststart und Steuerung

Der erste Start („Optimizing apps") kann lange dauern. Danach landest du im LineageOS-Setup:

![LineageOS Erststart](lineageos-setup.png)

**Fernbedienung:** Die alte Gen-1-Fernbedienung ohne Power-Taste wird **nicht** erkannt, weil sie WiFi Direct nutzt, das LineageOS beim Setup nicht scannt. Du brauchst also:
- eine Fernbedienung **mit Power-Taste** (Bluetooth), **oder**
- einen Fernseher mit **HDMI-CEC** (mit den Pfeiltasten der TV-Fernbedienung testen), **oder**
- einen **USB-OTG-Hub mit Tastatur**.

> **Dauert „Optimizing apps" ewig oder willst du zurück in TWRP?** `sudo ./boot-recovery.sh` ausführen und den Stick **danach** an den Linux-Rechner stecken.

---

## ADB über Netzwerk

Unter LineageOS ist **ADB über Netzwerk standardmäßig an**. Du musst die Pairing-Anfrage beim ersten Mal aber auf dem Bildschirm bestätigen (darum HDMI-CEC oder USB-Tastatur beim Erststart). Danach:

```bash
adb connect <IP-des-Sticks>:5555
adb shell
```

**ADB über USB** geht am Erststart nur, wenn du vorher in TWRP deinen RSA-Key kopiert hast:

```bash
cd ~/.android
adb push adbkey.pub /data/misc/adb/adb_keys
adb shell reboot
```

(Unter Windows liegt der Ordner `.android` in `%USERPROFILE%`.)

---

## Nützliche adb-Befehle

Wenn keine Fernbedienung erreichbar ist, lässt sich der Stick komplett per adb steuern:

```bash
adb shell input keyevent 4    # Zurück
adb shell input keyevent 22   # rechts
adb shell input keyevent 23   # Enter/OK
adb shell input keyevent 3    # Home
```

---

## Apps

- **SmartTube** (YouTube ohne Werbung) liegt dem Repo bei; die aktuelle Version aus dem [offiziellen Repo](https://github.com/yuliskov/SmartTube) nachziehen.
- **Prime Video, Disney+, Netflix** sind teils nicht im Play Store für dieses Gerät; im Repo liegen unter `apks/` passende APKs plus `install.sh`/`remove.sh`.
- Mehr APKs: [esc0rtd3w/firestick-loader](https://github.com/esc0rtd3w/firestick-loader).

---

## Neuere Builds (optional)

Es gibt einen **LineageOS 14.1 (Android 7)**-Build von R0rt1z2. Noch nicht voll stabil (Netflix und Dolby zicken). Wenn du den willst, **nicht** die ZIP aus den Releases nehmen, sondern LOS und GAPPS aus [amazon-oss/releases (lineage-14.1-tank-v0.1)](https://github.com/amazon-oss/releases/releases/tag/lineage-14.1-tank-v0.1).

---

## Credits

Der Exploit und die ROMs stammen aus der XDA- und GitHub-Community:
[k4y0z](https://github.com/k4y0z), [xyzz](https://github.com/xyzz), [diegocr](https://github.com/diegocr), [R0rt1z2](https://github.com/R0rt1z2) sowie [kerta1n](https://github.com/kerta1n) für das gebündelte `tank-convert`-Repo. Diese Anleitung sammelt und verlinkt nur deren Arbeit, die Urheberschaft liegt bei ihnen.

## Lizenz

Diese Anleitung (Text und Ablaufdiagramm) steht unter der [MIT-Lizenz](LICENSE). Sie verlinkt Werkzeuge und ROMs von Dritten, die eigene Lizenzen haben.
