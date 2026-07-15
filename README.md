# Wprowadzenie do języka SQL w systemie zarządzania bazami danych Firebird

➡️ Powiązany kurs: **[Wprowadzenie do języka SQL w systemie zarządzania bazami danych Firebird](https://stahe.github.io/pl-sql-firebird-janv-2006/)**

## Przegląd

Niniejszy dokument stanowi wprowadzenie do języka **SQL (Structured Query Language)** w kontekście **systemu zarządzania bazami danych Firebird**.
Jest to przeróbka starszego dokumentu edukacyjnego, który został napisany w **1991 roku dla Oracle** i który z kolei był w dużej mierze inspirowany oficjalną dokumentacją Oracle oraz książką:

* *SQL – wprowadzenie, programowanie i opanowanie*
  autorstwa **Christiana Marée** i **Guya Ledanta**, wydanej przez Eyrolles. 

SQL to **standardowy język służący do tworzenia, utrzymywania i przeszukiwania relacyjnych baz danych**.
Język ten jest w dużej mierze niezależny od używanego systemu zarządzania bazami danych (DBMS), chociaż niektóre systemy DBMS wprowadzają własne rozszerzenia. 

## Dlaczego Firebird?

Przykłady zawarte w niniejszym dokumencie wykorzystują **system DBMS Firebird**.
Wybór ten wynika z cechy, która jest szczególnie praktyczna w kontekście edukacyjnym: baza danych Firebird może być **zapisana w jednym pliku**.

Umożliwia to na przykład:

* łatwe skopiowanie bazy danych na **pendrive**;
* korzystanie z niej na **różnych komputerach** (w domu, na uczelni, w laboratorium);
* pracę bez skomplikowanej infrastruktury;

## Zgodność z SQL

Chociaż przykłady zostały napisane dla Firebirda, większość z nich można odtworzyć w innych relacyjnych systemach zarządzania bazami danych, na przykład:

* MySQL
* PostgreSQL
* Firebird
* SQL Server Express
* Microsoft Access
* Oracle

Wszystkie te systemy wykorzystują język SQL, czasami z **wariantami lub rozszerzeniami specyficznymi dla danego produktu**. 

## Grupa docelowa

Niniejszy dokument jest przeznaczony dla:

* **początkujących, którzy chcą zapoznać się z językiem SQL**
* osób, które **chcą odświeżyć podstawy tego języka**

Skupia się on na nauce **podstaw języka SQL**.

## Zagadnienia wykraczające poza zakres niniejszego dokumentu

Niektóre aspekty zostały celowo pominięte:

* procedury przechowywane
* zaawansowane programowanie w języku SQL
* interfejsy API języka SQL
* zarządzanie systemem DBMS

Celem jest przedstawienie **jasnego i stopniowego wprowadzenia do języka SQL**. 
