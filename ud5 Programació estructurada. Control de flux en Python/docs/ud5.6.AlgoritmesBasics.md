<h1 style="display:none;"># Inici</h1>

# 6. Algoritmes bàsics

## 6.1. Validar una dada

Un algoritme molt habitual és **demanar una dada per teclat fins que siga correcta**.
Ho hem vist ja alguna vegada. Recordem el patró:
```text
Demanar dada

Mentre la dada és incorrecta:
    Missatge d’error
    Demanar dada

Treballar amb la dada correcta
```

**Exemple:**

```python
nota = float(input("Nota (0-10): "))

while nota < 0 or nota > 10:
    print("Nota incorrecta.")
    nota = float(input("Torna a introduir-la: "))

print("Nota correcta:", nota)
```

!!! question "Exercici sobre validació de dades"
    1.  Demana quina hora és (hores i minuts) fins que les dades siguen correctes (els minuts no poden ser més de 59, etc). Quan siga una hora vàlida, mostra el total de minuts transcorreguts des de les 0 hores.

## 6.2. Menú repetitiu

Usarem esta estructura quan volem un menú d'accions que s'execute repetidament fins que l'usuari trie l'opció d'eixir del programa. Ho farem amb un  `while` que tindrà dins un `match-case`.
El patró seria:

```text
Repetir contínuament:
    Mostrar menú

    Demanar opció del menú

    Segons l'opció triada:
        Executar l'opció seleccionada
        ...
        Si és l'opció d'eixir:
            Eixir del bucle
```

En Python seria:

```python
while True:
    print("1. Opció 1")
    print("2. Opció 2")
    ...
    print("0. Eixir")

    opcio = int(input("Tria una opció: "))

    match opcio:
        case 1:
            ...  # Accions de l’opció 1

        case 2:
            ...  # Accions de l’opció 2

        ...

        case 0:
            break
```

!!! question "Exercici sobre menú repetitiu"
    2. Programa que, repetidament, mostre un menú amb 4 opcions (**Demanar temperatura / Pujar 1 grau / Baixar 1 grau / Eixir**), que demane per teclat una opció i l'execute. Cada vegada que s'augmente o disminuïsca, també es mostrarà la nova temperatura. Després del bucle es mostrarà quantes vegades s'ha canviat la temperatura.

## 6.3. Obtindre el major de molts números

Fins ara hem vist com obtindre el major de 2 o 3 números. Però com obtenim el major de 100 números? No podem tindre 100 variables i anar comparant-les.
Com ho farem?
Imaginem que, sense cap ordinador, vull anar preguntant l'edat de tot l'alumnat per a poder saber l'edat màxima. Com ho faria? No he de recordar l'edat de tots (no he de guardar 100 edats en 100 variables), sinó que només necessite saber en cada moment **l'edat de l'alumne actual** i **l'edat màxima obtinguda fins eixe moment**.

Per tant, necessite 2 variables: `edat` (per a guardar l'edat de l'alumne actual) i `maxima` (per a guardar l'edat màxima fins a eixe moment).

L'algoritme seria:

```text
Inicialitzar maxima a la primera edat introduïda

Per cadascun dels altres alumnes:
    Demanar l'edat de l'alumne
    Si eixa edat és major que maxima:
        Canviar maxima a eixa edat
```

En Python:

```python
maxima = int(input("Edat:"))

for i in range(99):
    edat = int(input("Edat:"))

    if edat > maxima:
        maxima = edat

print("Edat màxima:", maxima)
```

Per a l’edat mínima seria el mateix procediment però canviant `>` per `<` i el nom de la variable `maxima` per `minima`.

!!! question "Exercici sobre el càlcul del major i menor"
    3. Llig uns quants números fins que posem el 0. Mostra el major, el menor i la mitjana (el 0 no l’ha de tindre en compte).
