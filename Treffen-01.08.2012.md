Informationen aus dem Diskussions-/Design-Präsentations-Termin am 01.08.


# Kategorien
* Ein Event hat immer **eine** Kategorie
* Wir starten mit den Kategorien, die in [Issue #113](https://github.com/nerdhub/hcking/issues/113) beschrieben werden und schauen dann, ob wir mit den Kategorien gut fahren können. Wenn sich rausstellt, dass eine Kategorie nicht passt oder wir weitere brauchen, werden wir das nachträglich ändern
* Ein Event kann beliebig viele Hashtags haben
* Nice2have: Hashtags können einer Kategorie zugeordnet werden (ruby gehört zu Programmieren, löten gehört zu Elektronik, etc) und haben dann die gleiche Farbe wie die Kategorie

# Startseite
Die Startseite unterteilt sich in folgende Regionen
* Titel und Menü
* Teaserfläche: frei belegbar: Titel in schwarzer Box, rechte Ecke in Kategoriefarbe
* **NanoCal**: 2 Wochen Vergangenheit, 3 Wochen Zukunft (und dann gucken wir, wie wir uns damit fühlen)
* 6 Boxen, frei belegbar (Werbung, Podcase, Blogpost)
* Build your Calendar, Newsletter, MiniGame
* #ThisIsCologne Fotostream
* Impressum, Team, Kontakt, Twitter, Facebook, ...

# Anmeldung
Der Ablauf der Anmeldung unterscheidet sich, ob der Benutzer einen Account auf Nerdhub erstellt oder sich per OAuth Provider einloggt.
* **Anmeldung direkt** -> Abfrage von Nickname, Passwort, Email
* **Anmeldung OAuth** -> Informationen die wir bekommen (idR: Nickname, Avatar, manchmal E-Mail). Wenn kein Nick angegeben wurde (z.B. Google) oder der Nickname schon vergeben ist, wird der Benutzer auf eine minimale Version der Anmeldeseite geleitet, die ihn **nur** nach einem Nutzernamen fragt.
* "Wie geht's weiter?"-Seite

Die "Wie geht's weiter?" Seite zeigt dem Nutzer an, welche Optionen ihm auf der Seite zur Verfügung stehen. Beispiele wären: Newsletter abonnieren, eigenen Kalender zusammen bauen, Events finden, etc

# Welche Seiten brauchen wir noch?
Das sind die Seiten, die gelayoutet werden müssen. Die Startseite ist größtenteils fertig, die weiteren Seiten sollen bis zum nächsten Treffen angegangen werden.
* Starseite
* Blog Übersicht
* Blog Artikel (Blogpost, Newsletter, Podcast)
* Kalender (Wochen, Monat, Liste)
* Event
* Eventserie
* Impressum
* Team
* Kontakt
* Registrierung
* "Wie geht's weiter?" (Nächste Schritte nach Registrierung)
* Userprofil
* Benutzer bearbeiten
* Newsletter Mail
* 404 / 500

* **Mobile Designs**

# Elemente
Diese Seitenelemente werden in die Seite an verschiedenen Stellen eingebunden und müssen gelayoutet werden, sind aber keine eigenen Seiten
* Podcast Player
* Login Box