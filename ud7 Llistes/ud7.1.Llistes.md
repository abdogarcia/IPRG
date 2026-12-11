# Llistes en Python

## 1. Què és una llista?

Imaginem que volem guardar les notes de cinc alumnes. Fins ara, hauríem utilitzat cinc variables:

```python
nota1 = 7
nota2 = 4
nota3 = 8
nota4 = 6
nota5 = 9
```

Però, i si tinguérem 100 alumnes? No seria pràctic crear 100 variables.

Una **llista** ens permet guardar diversos valors en una mateixa variable:

```python
notes = [7, 4, 8, 6, 9]
print(notes)
```

Resultat:

```text
[7, 4, 8, 6, 9]
```

Cada valor de la llista s'anomena **element**. Els elements tenen un ordre i poden repetir-se. Podem modificar-los, afegir-ne de nous o eliminar-ne.

## 2. Crear una llista

Per a crear una llista, posem els elements entre claudàtors (`[]`) i separats per comes.

```python
notes = [7, 4, 8, 6, 9]
noms = ["Anna", "Pau", "Maria"]
preus = [2.50, 3.75, 1.20]
```

També podem crear una llista buida i omplir-la més avant:

```python
noms = []
```

!!! note "Nota"
    Una llista pot contindre dades de diferents tipus, però en els nostres exercicis normalment guardarem dades del mateix tipus en cada llista.

!!! question "Exercici 1"
    Crea una llista amb els noms de quatre videojocs que conegues i una altra amb cinc números enters. Mostra les dues llistes per pantalla.

---

## 3. Accedir als elements d'una llista

Cada element té una posició, que anomenem **índex**. Fixa't que la primera posició és la 0, no la 1.

```text
              Índex:    0       1       2       3       4
                     +-------+-------+-------+-------+-------+
              notes  |   7   |   4   |   8   |   6   |   9   |
                     +-------+-------+-------+-------+-------+
```

Per a accedir a un element, escrivim el nom de la llista i el seu índex entre claudàtors:

```python
notes = [7, 4, 8, 6, 9]
print(notes[0])  # Primer element
print(notes[2])  # Tercer element
```

Resultat:

```text
7
8
```

Podem utilitzar una variable com a índex:

```python
posicio = 3
print(notes[posicio])  # Mostra 6
```

### Quants elements té una llista?

La funció `len()` ens retorna la quantitat d'elements de la llista.

```python
notes = [7, 4, 8, 6, 9]
print(len(notes))  # Mostra 5
print(notes[len(notes) - 1])  # Mostra 9
```

!!! failure "Error habitual"
    Si la llista té 5 elements, els índexs vàlids no negatius van del 0 al 4. Si intentem accedir a `notes[5]`, Python mostrarà un error (`IndexError`).

!!! question "Exercici 2"
    Partint de la llista `colors = ["roig", "verd", "blau", "groc"]`, mostra:

    - El primer color.
    - El tercer color.
    - La quantitat de colors.
    - L'últim color utilitzant `len()`.

---

## 4. Modificar, afegir i eliminar elements

### Modificar un element

Per a canviar un valor, indiquem la posició que volem modificar:

```python
notes = [7, 4, 8]
notes[1] = 5
print(notes)
```

Resultat: `[7, 5, 8]`.

### Afegir un element: `append()`

Amb `append()` afegim un element al final de la llista:

```python
noms = ["Anna", "Pau"]
noms.append("Maria")
print(noms)
```

Resultat: `['Anna', 'Pau', 'Maria']`.

### Eliminar un element: `remove()` i `pop()`

Amb `remove()` eliminem un element indicant el seu valor:

```python
noms = ["Anna", "Pau", "Maria"]
noms.remove("Pau")
print(noms)
```

Resultat: `['Anna', 'Maria']`.

Amb `pop()` eliminem un element indicant el seu índex:

```python
noms = ["Anna", "Pau", "Maria"]
noms.pop(0)
print(noms)
```

Resultat: `['Pau', 'Maria']`.

!!! note "Nota"
    `append()`, `remove()` i `pop()` són mètodes de les llistes. Per això els escrivim després del nom de la llista i d'un punt.

!!! warning "Atenció"
    `remove()` elimina només la primera aparició del valor. Si el valor no està en la llista, es produïx un error. Amb `pop()` també es produïx un error si l'índex no existix.

!!! question "Exercici 3"
    Crea una llista amb tres fruites. Canvia la segona, afig una fruita al final i elimina la primera. Mostra la llista després de cada operació.

---

## 5. Recórrer una llista

Recórrer una llista significa anar passant pels seus elements, un a un. Per a fer-ho, podem utilitzar els bucles que ja hem estudiat.

### Amb un `for` que recorre els elements

```python
noms = ["Anna", "Pau", "Maria"]

for nom in noms:
    print(nom)
```

Resultat:

```text
Anna
Pau
Maria
```

En cada volta del bucle, la variable `nom` pren el valor d'un element de la llista.

### Amb un `for` que recorre els índexs

Si necessitem saber la posició de cada element, podem utilitzar `range()` i `len()`:

```python
noms = ["Anna", "Pau", "Maria"]

for i in range(len(noms)):
    print(i, noms[i])
```

Resultat:

```text
0 Anna
1 Pau
2 Maria
```

També és útil quan volem modificar els elements:

```python
numeros = [2, 4, 6]

for i in range(len(numeros)):
    numeros[i] = numeros[i] * 2

print(numeros)
```

Resultat: `[4, 8, 12]`.

!!! question "Exercici 4"
    Crea una llista amb cinc números. Mostra cada número en una línia diferent. Després, amb un altre bucle, mostra cada número junt amb el seu índex.

!!! question "Exercici 5"
    Partint de `notes = [7, 4, 8, 3, 6]`, mostra només les notes aprovades (majors o iguals que 5). Utilitza un `for` i un `if`.

---

## 6. Omplir una llista amb dades introduïdes per teclat

No sempre coneixem els valors quan escrivim el programa. Podem començar amb una llista buida i anar afegint els valors que introduïx l'usuari.

```python
notes = []

for i in range(5):
    nota = float(input("Introduïx una nota: "))
    notes.append(nota)

print(notes)
```

En cada volta del bucle demanem una nota i l'afegim al final de la llista.

!!! question "Exercici 6"
    Demana a l'usuari quants noms vol guardar. Després, demana eixa quantitat de noms i guarda'ls en una llista. Finalment, mostra'ls un a un.

---

## 7. Altres operacions útils amb llistes

### Comprovar si un element està en la llista: `in`

```python
noms = ["Anna", "Pau", "Maria"]
nom = input("Quin nom busques? ")

if nom in noms:
    print("El nom està en la llista")
else:
    print("El nom no està en la llista")
```

### Fer càlculs i ordenar

Python ens proporciona algunes funcions i mètodes molt útils:

```python
notes = [7, 4, 8, 6, 9]

print(sum(notes))  # Suma: 34
print(max(notes))  # Major: 9
print(min(notes))  # Menor: 4
print(sum(notes) / len(notes))  # Mitjana: 6.8

notes.sort()
print(notes)  # [4, 6, 7, 8, 9]
```

!!! warning "Atenció"
    Per a calcular la mitjana, el màxim o el mínim, la llista no pot estar buida.

!!! question "Exercici 7"
    Crea una llista amb cinc temperatures. Mostra la temperatura màxima, la mínima i la mitjana. Finalment, mostra la llista ordenada de menor a major.

---

## 8. Llistes i funcions

Igual que passàvem un número o un text com a paràmetre a una funció, també podem passar-li una llista sencera.

```python
# --- DEFINICIÓ DE FUNCIONS -------------

def compta_aprovats(notes):
    aprovats = 0
    for nota in notes:
        if nota >= 5:
            aprovats = aprovats + 1
    return aprovats


# --- PROGRAMA PRINCIPAL ----------------

notes_classe = [7, 4, 8, 3, 6]
quantitat = compta_aprovats(notes_classe)
print("Quantitat d'aprovats:", quantitat)
```

Resultat:

```text
Quantitat d'aprovats: 3
```

La funció rep la llista, recorre els seus elements, compta els aprovats i retorna el resultat al programa principal.

!!! question "Exercici 8"
    Crea una funció `compta_parells(numeros)` que reba una llista de números enters i retorne quants són parells. Prova-la des del programa principal amb dues llistes diferents.

---

## 9. Exercicis de repàs

!!! question "Exercici 9. Notes de classe"
    Demana sis notes per teclat i guarda-les en una llista. Mostra totes les notes, la mitjana i la quantitat de suspesos. Utilitza una funció per a comptar els suspesos.

!!! question "Exercici 10. Llista de la compra"
    Crea una llista buida i un programa que mostre repetidament este menú:

    ```text
    1. Afegir producte
    2. Mostrar productes
    3. Eliminar producte
    4. Eixir
    ```

    - Opció 1: demana un producte i afig-lo a la llista.
    - Opció 2: mostra els productes un a un.
    - Opció 3: demana el nom d'un producte i elimina'l si està en la llista. Si no està, mostra un missatge.
    - Opció 4: finalitza el programa.

    Utilitza un bucle `while` per a repetir el menú.
