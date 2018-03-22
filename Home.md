Presento la wiki del Projecte de Aplicacio Mobil + Backend de Codelearn

## Objectiu
Fer una aplicacio que sigui una **TODO List**, una llista de tasques, on puguis: 
* Crear noves tasques
* Veure quines tasques tens obertes
* Marcar tasques com a fetes.

## Arquitectura
El projecte consistira de tres parts principals:
* Backend fet en Python/Flask
* App mobil
* Frontend web

El backend sera el que mante tot el estat de l'aplicacio, quines tasques hi ha i en quin estat estan.

El Frontend web i la App mobil simplement agafen dades de la API i les mostren, 
tambe poden dir-li a la API quines tasques ja s'han completat.

## Eines que estem fent servir

A continuacio exposo les eines que fem servir, la idea es tenir pagines mes detallades per cada un dels components
i que aixo sigui una high-level overview de les eines.

### Backend
#### Flask
Fem servir [**flask**](http://flask.pocoo.org/) com a framework per fer la API.
Flask es un micro-framework de python que ens permet fer una API simple en molt poques linies de codi.

#### Entorn de Python
El entorn de Python el muntem amb [`virtualenv`](https://virtualenv.pypa.io/en/stable/), `virtualenv` ens permet aillar el entorn de desenvolupament d'un projecte de python.

#### Linux
Per el servidor fem servir Linux, un Debian. Saber una mica de Linux sera un requeriment per coses mes avancades.

#### PosgreSQL
Per la base de dades farem servir [`PostgreSQL`](https://www.postgresql.org/), una base de dades lliure molt bona que ens servira per mantenir les tasques.