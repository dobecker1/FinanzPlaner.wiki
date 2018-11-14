Im Folgenden wird die Datenbankstruktur und die dazugehörigen Tabellen beschrieben.

Die Tabellen Konto, Kategorie und Person werden wie in [Konto](https://github.com/dobecker1/FinanzPlaner/wiki/Konto) und [Person](https://github.com/dobecker1/FinanzPlaner/wiki/Person) beschrieben angelegt. 
Darüber hinaus gibt es eine Tabelle zum Verbinden der beiden Tabellen: Konto_Zusatz. Diese enthält eine ID des Kontos und eine ID der zugehörigen Person. 
TODO: Weiterhin könnte eine Spalte Kategorie hinzugefügt werden, um die Konten in Gruppen wie Auto, Einkommen, Freizeit oder Haushalt zu unterteilen.

# Konto_Person:

* ID (primary)
* Konto ID  
* Person ID


# Konto_Kategorie:

* ID (primary)
* Konto ID
* Kategorie ID

# Buchungssatz:

* ID (primary)
* Datum
* Belegnummer (Kontoauszug)
* Buchungstext
* Konto Soll ID
* Konto Haben ID
* NB Konto Soll ID
* NB Konto Haben ID
* Betrag
* Belegverweis ? Pfad zu der PDF des Kontoauszugs

# Musterbuchung:

* ID (primary)
* Buchungstext
* Konto Soll ID
* Konto Haben ID
* NB Konto Soll ID
* NB Konto Haben ID

# Musterbuchung_Kategorie:

* ID (primary)
* Musterbuchung ID
* Kategorie ID


