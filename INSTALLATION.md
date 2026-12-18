# Installation und erste Einrichtung

## Installieren und starten

1. Unter [Releases](https://github.com/juburg/saalflugtag-download/releases/latest) das Windows-Installationspaket mit der Endung **Setup.exe** herunterladen.
2. Vor einem Update Saalflugtag beenden. Bei vorhandenen Veranstaltungsdaten vorher eine Sicherung über die App erstellen.
3. Das Setup starten und dem Installationsdialog folgen.
4. Anschließend die Verknüpfung **Saalflugtag** öffnen. Die Bedienung erfolgt am Windows-Rechner mit Chrome oder Edge.

## Hallenausgang und lokale Hörprobe

- Hallenanlage und Kontrolllautsprecher anschließen. Eine zweite Audioschnittstelle kann eingebaut oder extern angeschlossen sein.
- In Windows den Kontrolllautsprecher als Standardausgabe verwenden. Den Ausgang zur Hallenanlage gezielt in der App wählen, damit Windows-Hinweistöne nicht über die Halle ausgegeben werden.
- In der Kopfzeile **Audiogerät** öffnen. Falls Chrome oder Edge nach Mikrofonzugriff fragt, **Zulassen** wählen. Die Freigabe dient der Geräteerkennung; die App speichert keine Mikrofonaufnahme.
- Unter **Ausgabe für Musik, Vorwarnung und Gong** den konkreten Hallenausgang wählen, mit **Testton** prüfen und **Übernehmen** wählen. Falls angeboten, **Audio aktivieren** drücken.
- Für die lokale Hörprobe im Hörprobenfenster **Audio einrichten** öffnen, den Kontrolllautsprecher wählen, die Prüftöne kontrollieren und **Auswahl merken** verwenden.

### Wenn Gerätenamen fehlen

Die Seite neu laden und die Geräteauswahl erneut öffnen. Die Mikrofonabfrage für die App erlauben. Die Browsereinstellungen erreicht man durch Eingabe in die Adressleiste:

- Chrome: `chrome://settings/content/microphone`
- Edge: `edge://settings/content/microphone`

Eine Blockierung für die App aufheben. Berechtigungen gelten getrennt je Browser und Browserprofil; nach einem Wechsel die Audioeinrichtung erneut prüfen.

## Smartphones und Monitor

Die gewünschten Ansichten über die Kopfzeile der App öffnen beziehungsweise die dort bereitgestellten QR-Codes verwenden. Der Verwaltungsrechner muss laufen und aus demselben lokalen Netz erreichbar sein. Eine Auswahl der Pilotenkennung genügt für die Startprognosen; ein persönlicher QR-Zugang wird erst für eigene Modellwechsel benötigt.

## Kamera und Monitor-Livebild

- Kamera beziehungsweise Video-Capture-Gerät am Verwaltungsrechner anschließen. Autofokus, Belichtung und Weißabgleich bei Bedarf vorab mit den Geräteeinstellungen der Kamera anpassen.
- Die App am Verwaltungsrechner über `localhost` in Chrome oder Edge öffnen. Unter **Einstellungen → Monitor · Livebild** die Kamera wählen und starten; den Kamerazugriff im Browser erlauben. Kameraton wird nicht übertragen.
- Den lokalen Monitor über **Monitor öffnen** starten. Auf einem separaten Rechner denselben Monitor-Link aus der App verwenden; der Verwaltungsrechner muss im selben lokalen Netz erreichbar sein. Den vorhandenen Zugangscode für weitere Bediengeräte eingeben. Dieser Monitorzugang erlaubt ausschließlich die Anzeige.
- Bildart und Videoanteil für **Lokaler Monitor** und **Externer Monitor** getrennt einstellen. Kameraquelle und Digitalzoom gelten gemeinsam. Insgesamt werden zwei gleichzeitige Livebild-Empfänger unterstützt.
- Verbindung, Starterinfo und Bildqualität vor der Veranstaltung mit den tatsächlich verwendeten Geräten prüfen. Ohne verfügbares Livebild zeigt der Monitor das Programm.

## Vor dem Veranstaltungstag

- Teilnehmer, Anwesenheit, Zeitrahmen und Startlisten kontrollieren.
- Hallenausgang und getrennte Hörprobe testen.
- **Veranstaltungscheck** durchführen und eine Sicherung erstellen.
- Die integrierte **Hilfe** enthält weitere Anleitungen für Regie, Moderator und Check-in.
