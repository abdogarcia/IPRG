# Funcions en Python

## 1. Què és una funció?

Una **funció** és un conjunt d'instruccions que agrupem i li posem un nom per poder executar-les quan les necessitem.

Ja hem utilitzat moltes funcions de Python:

```python
print("Hola")
nom = input("Com et dius? ")
longitud = len(nom)
```

`print()`, `input()` i `len()` són funcions que ja venen incorporades en Python.

Però nosaltres també podem **crear les nostres pròpies funcions**.

Les funcions ens permeten:

- evitar repetir el mateix codi diverses vegades;
- dividir un programa gran en parts més menudes;
- fer que el programa siga més fàcil d'entendre;
- corregir o modificar el codi més fàcilment.

---

## 2. Crear una funció

Per crear una funció utilitzem la paraula `def`, seguida del nom de la funció, parèntesis i els dos punts:

```python
def saluda():
    print("Hola!")
    print("Benvingut al programa")
```

Aquest codi **defineix** la funció, però encara no l'executa.

Per executar-la, hem de **cridar-la** (també es diu **invocar-la**) des de fora de la funció:

```python
saluda()
```

El programa complet seria:

```python
# --- DEFINICIÓ DE FUNCIONS -------------
def saluda():
    print("Hola!")
    print("Benvingut al programa")


# --- PROGRAMA PRINCIPAL ----------------

# Altres instruccions...

saluda()

# Altres instruccions...
```

Quan executem el programa, Python NO comença executant les funcions sinó que comença pel programa principal. Quan es troba una crida a la funció:

```python
saluda()
```

executa totes les instruccions que hi ha dins de la funció. Després continua executant les altres instruccions del programa principal que estan "per baix" de "saluda()"

!!! note "Important"
    Les instruccions que formen part de la definició de la funció han d'estar **sagnades**.

!!! question "Exercici 1"
    Crea la funció que hem vist, anomenada `saluda()`, que mostre el text que vullgues. Per exemple:

    ```text
    Bon dia!
    Estem aprenent Python.
    ```

    En el programa principal crida la funció dues vegades.

---

## 3. Per què utilitzar funcions?

Suposem que en distintes parts del programa volem mostrar aquest menú:

```python
print("1. Jugar")
print("2. Configuració")
print("3. Eixir")
```

Podríem repetir aquestes instruccions cada vegada que necessitem mostrar-lo.

Però és millor crear una funció i executar-la cada vegada que la necessitem:

```python
# --- DEFINICIÓ DE FUNCIONS --------------

def mostra_menu():
    print("1. Jugar")
    print("2. Configuració")
    print("3. Eixir")


# --- PROGRAMA PRINCIPAL ----------------

# Altres instruccions ...
mostra_menu()
# Altres instruccions...
mostra_menu()
# Altres instruccions ...
mostra_menu()
# Altres instruccions ...

```

Així evitem repetir codi.

!!! question "Exercici 2"
    Crea una funció anomenada `mostra_linia()` que mostre una línia de guions per pantalla:

    ```text
    ------------------------------
    ```

    En el programa principal mostra el text següent però invocant la funció `mostra_linia()` on calga:

    ```text
    ------------------------------
    Introducció a la programació
    ------------------------------
    Python
    3 hores setmanals
    ------------------------------
    ```

---

## 4. Funcions amb paràmetres

Les funcions anteriors sempre feien exactament el mateix.

Però cada vegada que cridem a una funció li podem passar informació perquè treballe amb eixos valors.

Per exemple:

```python
# --- DEFINICIÓ DE FUNCIONS -------------
def (nom):
    print("Hola", nom)


# --- PROGRAMA PRINCIPAL ----------------
saluda("Anna")
saluda("Pau")
saluda("Maria")
```

El resultat serà:

```text
Hola Anna
Hola Pau
Hola Maria
```

En la definició de la funció, `nom` és un **paràmetre** de la funció. Quan en el programa principal fem:

```python
saluda("Anna")
```

el valor `"Anna"` es guarda temporalment en el paràmetre `nom` de la funció.

També podríem passar una variable com a paràmetre:
```python
# --- PROGRAMA PRINCIPAL ----------------
nomTeu = input("Com et diuen?")
saluda( nomTeu )
```

!!! question "Exercici 3"
    Practica el que hem vist: crea una funció `saluda(nom)` que mostre un missatge com:

    ```text
    Hola Marta! El teu nom té 5 lletres.
    ```

    Recorda que podem saber quantes lletres té un text amb `len()`:
    ```python
    len(nom)
    ```

    Després, en el programa principal:
    - Prova la funció amb dos noms diferents.
    - Pregunta per teclat "Com et diuen?" i invoca `saluda()` amb eixe nom que has arreplegat.

---
!!! question "Exercici 4"
    Crea una funció:

    ```python
    mostra_doble(numero)
    ```

    que reba un número i mostre el seu doble.

    Per exemple, si fem esta crida a la funció:

    ```python
    mostra_doble(7)
    ```

    ha de mostrar:

    ```text
    14
    ```
    
    Per a comprovar que funciona, invoca-la des del programa principal. Per exemple:

    ```python
    print("El doble de 50 és")
    mostra_doble(50)
    ```
---
### Més d'un paràmetre

Una funció pot tindre diversos paràmetres.

```python
# --- DEFINICIÓ DE FUNCIONS --------------
def saluda(nom, edat):
    print("Hola", nom)
    print("Tens", edat, "anys")


# --- PROGRAMA PRINCIPAL ----------------
saluda("Anna", 16)
saluda("Pau", 17)
```

Hem de passar els valors en el mateix ordre en què estan definits els paràmetres. En este cas: primer el nom i després l'edat.


!!! question "Exercici 5"
    Crea la funció

    ```python
    mostra_alumne(nom, cognoms, poble)
    ```

    que reba com a paràmetre el nom d'un alumne, els cognoms i el poble, i els mostre amb este format:
    ```text
    ------------------------------
      Nom:     Pep 
      Cognoms: Garcia Garcia
      Poble:   Sueca
    ------------------------------
    ```
    Després, en el programa principal, invoca dos vegades a la funció amb diferents dades.

    !!! note "Nota"
        Dins de la funció `mostra_alumne` pots invocar a la funció `mostra_linia` que has fet abans (si la tens en el teu programa, clar).

---

## 5. Calcular i mostrar un resultat

Podem utilitzar els paràmetres per a fer càlculs:

```python
def mostra_mitja(a, b):
    resultat = (a + b) / 2
    print("La mitja és", resultat)
```

Per exemple, si en el programa principal fem:

```python
mostra_mitja(5, 3)
mostra_mitja(10, 7)
```

Obtindrem:

```text
La mitja és 4.0
La mitja és 8.5
```

Però aquesta funció només **mostra** el resultat.

A voltes necessitarem que la funció **no mostre** el resultat sinó que ens **retorne** eixe resultat per a poder continuar treballant amb ell (fer més càlculs amb eixe resultat, mostrar-lo en altre format, etc). Anem a vore-ho.

---

## 6. Retornar un valor: `return`

Una funció pot retornar un valor utilitzant `return`.

```python
def calcula_mitja(a, b):
    resultat = (a + b) / 2
    return resultat
```
És a dir: la funció no mostra el resultat, sinó que el retorna al programa principal.
Ara en el programa principal podem guardar el resultat:

```python
mitja = calcula_mitja(5, 3)
nota = mitja + 1 # Podem fer càlculs amb el valor retornat
print(nota)
```

O utilitzar directament la funció dins d'una expressió:

```python
nota = calcula_mitja(5, 3) + 1
print(f"La nota és {nota}")

# O bé:
print(f"La nota és {calcula_mitja(5,3)+1}")
```

!!! question "Exercici 6"
    Crea una funció:

    ```python
    es_parell(numero)
    ```

    que reba un número i **retorne** `True` si és parell i `False` si és imparell.

    Prova el funcionament amb este programa principal:

    ```python
    resultat = es_parell(8)

    if (resultat==True):
        print("És un número parell")
    else:
        print("És un número imparell")
    ```

    Hauria de mostrar:

    ```text
    És un número parell
    ```

    !!! note
        També haguérem pogut fer la crida a `es_parell` així:
        ```python
        if (es_parell(8)):
            print("És un número parell")
        else:
            print("És un número imparell")
        ```

!!! question "Exercici 7"
    Crea una funció:

    ```python
    calcula_quadrat(numero)
    ```

    que retorne el quadrat del número rebut.

    Utilitza-la així:

    ```python
    resultat = calcula_quadrat(5)

    print("El quadrat és", resultat)
    ```

!!! question "Exercici 8"
    Crea una funció:

    ```python
    calcula_major(a, b)
    ```

    que reba dos números i **retorne** el major.

    Després, demana dos números a l'usuari i utilitza la funció per a mostrar el resultat.

!!! question "Exercici 9"
    Crea una funció:

    ```python
    amb_iva(preu)
    ```

    que reba el preu d'un producte i retorne el seu preu amb un **21 % d'IVA**.

    Exemple de crida a la funció:

    ```python
    preu_final = amb_iva(100)

    print(preu_final)
    ```

    Hauria de mostrar:

    ```text
    121.0
    ```

---

## 7. `print()` no és el mateix que `return`

És important distingir entre **mostrar un valor** i **retornar-lo**. 

### Amb `print()`

```python
# Funcions #######################
def mostra_mitja(a, b):
    print((a + b) / 2)  # La funció és la que mostra el resultat (4)

# Programa principal #############
mostra_mitja(5, 3)
```

### Amb `return`

```python
# Funcions #######################
def calcula_mitja(a, b):
    return (a + b) / 2  # La funció NO mostra el resultat sinó que el retorna

# Programa principal #############
nota = calcula_mitja(5, 3)      # Guardem la mitja que ens retorna la funció
nota = nota + 1                 # La usem per a fer càlculs
print(f"Nota final: {nota}")    # Mostrem amb el format que volem
```


Per tant:

- `print()` → **mostra** informació per pantalla.
- `return` → **retorna** un valor al lloc des d'on s'ha cridat la funció.


!!! failure "Error habitual"
    Fixa't que no tindria sentit invocar la funció de la manera següent:

    ```python
    # Programa principal #################
    calcula_mitja(5, 3)
    ```

    Encara que és sintàcticament correcte, la funció calcula la mitja (no la mostra) i retorna el resultat, però el programa principal no l'arreplega ni la utilitza. Per tant, hem fet un càlcul que no aprofitem per a res.

    No hem de confondre retornar un valor (`return`) amb mostrar-lo per pantalla (`print()`). D'ací també la importància de triar noms que descriguen què fa cada funció:

    - `mostrar_mitja()`: calcula la mitja i la mostra per pantalla.
    - `calcular_mitja()`: calcula la mitja i retorna el resultat perquè el programa principal puga utilitzar-lo.
---

## 8. Variables locals

Les variables que creem dins d'una funció són **variables locals**.

Només existeixen dins d'eixa funció.

```python
def calcular_doble(numero):
    doble = numero * 2

    print(doble)
```

La variable `doble` només es pot utilitzar dins de `calcular_doble()`.

Per exemple, açò és incorrecte:

```python
def calcular_doble(numero):
    doble = numero * 2


calcular_doble(5)

print(doble)
```

Python donarà error perquè `doble` no existeix fora de la funció.

---

## 9. Exemple complet

Volem crear una funció que calcule el preu final d'un producte aplicant-li un descompte.

```python
def calcular_preu(preu, descompte):
    rebaixa = preu * descompte / 100
    preu_final = preu - rebaixa

    return preu_final


preu = float(input("Preu del producte: "))
descompte = float(input("Descompte: "))

resultat = calcular_preu(preu, descompte)

print("Preu final:", resultat)
```

La funció:

1. rep el preu i el descompte;
2. fa els càlculs;
3. retorna el preu final.

---

## 10. Organització d'un programa amb funcions

Podem dividir un programa en diverses funcions, cadascuna encarregada d'una tasca.

Per exemple:

```python
def mostrar_menu():
    print("1. Sumar")
    print("2. Restar")
    print("3. Eixir")


def sumar(a, b):
    return a + b


def restar(a, b):
    return a - b


mostrar_menu()

opcio = int(input("Tria una opció: "))

if opcio == 1:
    num1 = int(input("Primer número: "))
    num2 = int(input("Segon número: "))

    print("Resultat:", sumar(num1, num2))

elif opcio == 2:
    num1 = int(input("Primer número: "))
    num2 = int(input("Segon número: "))

    print("Resultat:", restar(num1, num2))
```

D'aquesta manera, cada funció té una tasca concreta.

!!! question "Exercici 10"
    Fes una calculadora utilitzant funcions.

    Crea aquestes quatre funcions:

    ```python
    sumar(a, b)
    restar(a, b)
    multiplicar(a, b)
    dividir(a, b)
    ```

    Cada funció ha de retornar el resultat de l'operació.

    El programa principal ha de:

    1. mostrar un menú;
    2. preguntar l'operació que vol fer l'usuari;
    3. demanar dos números;
    4. cridar la funció corresponent;
    5. mostrar el resultat.
