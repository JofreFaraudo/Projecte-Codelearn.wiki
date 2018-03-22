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
i que aixo sigui una high-level overview de l'arquitectura.

### Backend
Fem servir *flask* com a framework per fer la API 