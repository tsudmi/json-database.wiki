# JSON Database projekt

Projekti eesmärgiks oli luua andmebaasi mootor, mis hoiab andmeid JSON kujul ning kasutab MySQL käsud andmete manipuleerimiseks.

***
Toon mõned näited kasutamisest:

1) Muudame praegune töö keskkond käsuga:
```
$ cd json-database
$ source venv/bin/activate
```
2) Loome uus tabel:
```
$ json-database --c 'CREATE TABLE Isik'
Table with name Isik has been created.
```
3) Failis json-database/json_database/database.json tekkis
```json
{
    "Isik": []
}
```
4) Kontrollimiseks võib kasutada ka järgmine käsk:
```
$ json-database --c 'SELECT * FROM Isik'
{
    "Isik": []
}
```
5) Kui proovime uuesti luua sama tabelit:
```
$ json-database --c 'CREATE TABLE Isik'
Table with name Isik already exists.
```
6) Lisame andmed tabelisse **Isik**:
```
$ json-database --c 'INSERT INTO Isik SET eesnimi="Karl", perenimi="Adamson", vanus=45, abielus=false'
Created row 1 in table Isik.
```
7) Saab ka mitu käsu korraga sisestada:
```
$ json-database --c 'INSERT INTO Isik SET eesnimi="Taavi", perenimi="Adamson", vanus=21; INSERT INTO Isik SET eesnimi="Peeter", perenimi="Peterson"'
Created row 2 in table Isik.
Created row 3 in table Isik.
```
8) Kui tabeli ei ole, siis seda luuakse:
```
$ json-database --c 'INSERT INTO Autod SET mark="Audi", hind=5000.90'
Table with name Autod does not exist. Creating...
Table with name Autod has been created.
Created row 1 in table Autod.
```
9) Andmebaasi sisu:
```json
{
    "Autod": [
        {
            "hind": 5000.9,
            "mark": "Audi"
        }
    ],
    "Isik": [
        {
            "abielus": false,
            "eesnimi": "Karl",
            "perenimi": "Adamson",
            "vanus": 45
        },
        {
            "eesnimi": "Taavi",
            "perenimi": "Adamson",
            "vanus": 21
        },
        {
            "eesnimi": "Peeter",
            "perenimi": "Peterson"
        }
    ]
}
```
10) Väljade muutmine:
```
$ json-database --c 'UPDATE Isik SET abielus=true WHERE eesnimi="Karl"'
Column abielus in row 0 in table Isik has been updated.
```
11) Väljade lisamine:
```
$ json-database --c 'UPDATE Isik SET vanus=30 WHERE eesnimi="Peeter"'
Column vanus in row 2 in table Isik has been created.
```
12) Väljade lisamine/muutmine vales tabelis:
```
$ json-database --c 'UPDATE Asik SET vanus=30 WHERE eesnimi="Peeter"'
Table with name Asik does not exist. Nothing to update.
```
13) "Select" päringud:
```
$ json-database --c 'SELECT * FROM Isik'
{
    "Isik": [
        {
            "abielus": true, 
            "eesnimi": "Karl", 
            "perenimi": "Adamson", 
            "vanus": 45
        }, 
        {
            "eesnimi": "Taavi", 
            "perenimi": "Adamson", 
            "vanus": 21
        }, 
        {
            "eesnimi": "Peeter", 
            "perenimi": "Peterson", 
            "vanus": 30
        }
    ]
}
```
```
$ json-database --c 'SELECT eesnimi, perenimi FROM Isik WHERE vanus > 25'
{
    "Isik": [
        {
            "eesnimi": "Karl", 
            "perenimi": "Adamson"
        }, 
        {
            "eesnimi": "Peeter", 
            "perenimi": "Peterson"
        }
    ]
}
```
```
$ json-database --c 'SELECT eesnimi, perenimi, vanus FROM Isik WHERE vanus >= 25 AND perenimi="Adamson" OR eesnimi="Peeter"'
{
    "Isik": [
        {
            "eesnimi": "Karl", 
            "perenimi": "Adamson", 
            "vanus": 45
        }, 
        {
            "eesnimi": "Peeter", 
            "perenimi": "Peterson", 
            "vanus": 30
        }
    ]
}
```
```
$ json-database --c 'SELECT eesnimi, perenimi FROM Isik WHERE vanus > 40 OR eesnimi="Peeter"'
{
    "Isik": [
        {
            "eesnimi": "Karl", 
            "perenimi": "Adamson"
        }, 
        {
            "eesnimi": "Peeter", 
            "perenimi": "Peterson"
        }
    ]
}
```
```
$ json-database --c 'SELECT eesnimi, perenimi, vanus FROM Asik'
Table with name Asik does not exist.
```
14) Väljade kustutamine:
```
$ json-database --c 'DELETE FROM Isik WHERE perenimi != "Adamson"'
Table Isik row 2 has been deleted.
```
15) Tabelite kustutamine:
```
$ json-database --c 'DROP TABLE Autod'
Table Autod has been dropped.
```
```
$ json-database --c 'DROP TABLE Asik'
Table with name Asik does not exist.
```
16) Võib luua fail järgmise sisuga ning käivitada seda käsuga ```json-database --f /path/to/the/file```:
```
-- Loome Person tabeli
CREATE TABLE Person;

## Lisame andmeid tabelisse
INSERT INTO Person SET Name="John", age=25, married=true;
UPDATE Person SET age=28 WHERE Name="John";

SELECT * FROM Person;

/*
Kustutame tabeli andmeid.
Kustutame tabelit.
*/
DELETE FROM Person WHERE Name="Carl";
DELETE FROM Person;
DROP TABLE Person
```
Tulemus:
```
Table with name Person has been created.
Created row 1 in table Person.
Column age in row 0 in table Person has been updated.
{
    "Person": [
        {
            "Name": "John", 
            "age": 28, 
            "married": true
        }
    ]
}
Table Person row 0 has been deleted.
Table Person has been dropped.
```