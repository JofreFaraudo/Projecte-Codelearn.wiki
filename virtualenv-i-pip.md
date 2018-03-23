## Perque serveix?

`virtualenv` ens permet tenir entorns de desenvolupament aillats entre diferents projectes de python.
Basicament ens permet tenir projectes de python amb diferentes versions de llibreries sense que hi hagi conflictes.

### Exemple
A continuacio hi ha un exemple de creacio de un `virtualenv`, activacio i instalacio de una llibreria (clickeu la imatge)

[![asciicast](https://asciinema.org/a/RvF2tONTPqrkFUqKX6R5n0RbQ.png)](https://asciinema.org/a/RvF2tONTPqrkFUqKX6R5n0RbQ)

Si t'hi fixes, quan tenim el `virtualenv` activat el shell mostra `(venv)` a l'esquerra.

### Com instalar paquets?
Per instalar paquets fem servir `pip`, `pip` es una eina que ens permet instalar llibreries de python de forma molt senzilla.

Per exemple
```shell
$ pip install flask
```

**Fer aixo nomes quan estem amb el venv activat! Si no instalarem el paquet globalment**

Per aprendre mes podeu fer `pip --help`