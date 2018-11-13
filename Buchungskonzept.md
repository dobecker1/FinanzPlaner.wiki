Im Folgenden wird das Buchungskonzept als Kernfunktionalität beschrieben: 

Es sollen Transaktionen mit einem **Konto Haben** und einem **Konto Soll** durchgeführt werden können, mit der Option auf **Nebenkonto Haben** und **Nebenkonto Soll**. Dazu muss eine Konto-Datenstruktur erstellt werden.

# Konto

Ein Konto soll folgende Attribute besitzen:

* ID
* Kontonummer
* Name
* Bezeichnung
* Nebenkonto

Es können Personen angelegt werden, denen Konten zugeordnet werden sollen. Somit können z.B. über Familienmitglieder gefiltert werden und Kostenübersichten individuell gestaltet werden.

Personen repräsentieren beispielsweise Familienmitglieder und können Konten und Nebenkonten zugeordnet werden. Somit ist es möglich, personenbezogene Übersichten zu erstellen.

# Person

Folgende Attribute werden für den Personen-Datensatz benötigt:

* ID
* Vorname
* Nachname


Beim Buchen werden zwei Konten ausgewählt, eines auf der Soll- und eines auf der Habenseite. Die Personenzuordnung erfolgt automatisch anhand der Konten. In einer Kontenverwaltung können Personen den Konten hinzugefügt werden.

# Buchungssatz

Für das Erstellen eines Buchungssatzes werden folgende Attribute benötigt:

Buchungssatz:

* ID (automatisch generiert)
* Datum
* Belegnummer
* Buchungstext
* Konto Soll
* Konto Haben
* NB Konto Soll
* NB Konto Haben
* Betrag
