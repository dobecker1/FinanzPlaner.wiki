Auf dieser Seite wird die Zugriffsschicht auf die einzelnen Tabellen beschrieben.
Bei Zugriffe, die mehr als eine Tabelle betreffen, wird die Operation in den Service eingebaut, bei dem es am sinnvollsten ist.

# Konto

Folgende Operationen sollen auf die Tabelle angewendet werden:

* Ein neues Konto zur Tabelle hinzufügen
* Ein Konto aus der Tabelle löschen
* Ein Konto in der Tabelle aktualisieren
* Ein Konto-Datensatz über die ID abrufen
* Ein Konto-Datensatz über die Kontonummer abrufen
* Alle Konten selektieren


# Person

Folgende Operationen sollen auf die Tabelle angewendet werden:

* Eine neue Person zur Tabelle hinzufügen
* Eine Person aus der Tabelle löschen
* Eine Person in der Tabelle aktualisieren
* Ein Personen-Datensatz über die ID abrufen
* Alle Personen selektieren

# Konto_Person

Folgende Operationen sollen auf die Tabelle angewendet werden:

* Einen neuen Datensatz einfügen, wenn einem Konto eine Person zugeordnet wird
* Einen Datensatz aus der Tabelle löschen, wenn keine Person dem Konto mehr zugeordnet wird
* Einen Datensatz in der Tabelle aktualisieren, wenn das Konto einer anderen Person zugeordnet wird

# Konto & Konto_Person

* Alle Konten einer Person selektieren

# Person & Konto_Person

* Person zu einem bestimmten Konto zurückgeben

# Kategorie

* Eine neue Kategorie zur Tabelle hinzufügen
* Eine Kategorie aus der Tabelle löschen
* Eine Kategorie in der Tabelle aktualisieren
* Alle Kategorien zurückgeben

# Konto_Kategorie

* Einen neuen Datensatz hinzufügen, wenn einem Konto eine Kategorie zugeordnet wird
* Einen Datensatz löschen, wenn die Kategorie eines Kontos entfernt wird.
* Einen Datensatz aktualisieren, wenn die Kategorie eines Kontos sich ändert.

# Konto & Konto_Kategorie

* Alle Konten einer Kategorie selektieren

# Kategorie & Konto_Kategorie

* Die Kategorie eines Kontos selektieren

# Konto & Konto_Kategorie & Konto_Person

* Alle Konten einer Kategorie einer bestimmten Person selektieren.

# Musterbuchung

* Eine neue Musterbuchung hinzufügen
* Eine Musterbuchung löschen
* Eine Musterbuchung aktualisieren
* Alle Musterbuchungen selektieren

# Musterbuchung_Kategorie

* Einen Datensatz hinzufügen, wenn eine Musterbuchung einer Kategorie hinzugefügt wird
* Einen Datensatz löschen, wenn keine Kategorie für die Musterbuchung mehr benötigt wird
* Einen Datensatz aktualisieren, wenn sich die Kategorie der Musterbuchung ändert

# Kategorie & Musterbuchung_Kategorie

* Die Kategorie einer Musterbuchung selektieren

# Musterbuchung & Musterbuchung_Kategorie

* Alle Musterbuchungen einer Kategorie selektieren

# Buchungssatz

* Einen Buchungssatz hinzufügen
* Einen Buchungssatz löschen
* Einen Buchungssatz aktualisieren
* Buchungssätze anhand der Kontonummer selektieren in Abhängigkeit von (Soll, Haben, NB Soll, NB Haben)