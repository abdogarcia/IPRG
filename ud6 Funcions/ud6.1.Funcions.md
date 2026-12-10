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
Podem pensar que una **funció** és com una **maquineta** que la podem usar sempre que vullgam:

![Definició d'una funció](img/funcio_saluda.png)

Per a crear la funció (crear "la maquineta") ho farem així:

```python
def saluda():
    print("Hola!")
    print("Benvingut al programa")
```
És a dir: utilitzem la paraula `def`, seguida del nom de la funció, parèntesis i els dos punts. I baix, i sagnat, posarem totes les instruccions que volem que tinga la funció.

Aquest codi **defineix** la funció (crea la maquineta), però encara no l'executa (encara no utilitza la maquineta).

Per a executar-la, hem de **cridar-la** (també es diu **invocar-la** o **usar-la**) des de fora de la funció:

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

saluda()  # Ací cridem (invoquem, usem, executem) la funció

# Altres instruccions...

saluda()  # Ací tornem a cridar la funció

# Altres instruccions...

```
![Ús d'una funció](img/us_saluda.png)
Quan executem el programa, Python NO comença executant les funcions sinó que comença pel programa principal. Quan es troba una crida a la funció:

```python
saluda()
```

executa totes les instruccions que hi ha dins de la funció (dins de la maquineta). Després continua executant les altres instruccions del programa principal que estan "per baix" de la crida a `saluda()`

!!! note "Important"
    Les instruccions que formen part de la definició de la funció han d'estar **sagnades**.

!!! question "Exercici 1"
    Crea la funció que hem vist, anomenada `saluda()`, que mostre el text que vullgues. Per exemple:

    ```text
    Bon dia!
    Estem aprenent Python.
    ```

    En el programa principal crida la funció dues vegades i executa el programa per comprovar-ne el resultat.

---

## 3. Per què utilitzar funcions?

Suposem que en distintes parts del programa volem mostrar aquest menú:

```python
print("1. Jugar")
print("2. Configuració")
print("3. Eixir")
```

Podríem copiar aquestes instruccions en cada lloc del programa que necessitem mostrar el menú.

Però no és pràctic. Molt millor és crear una funció (amb eixos *print* del menú) i executar-la cada vegada que la necessitem:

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
![Funció amb paràmetre](img/saluda_nom.png)

```python
# --- DEFINICIÓ DE FUNCIONS -------------
def saluda(nom):
    print("Hola", nom)


# --- PROGRAMA PRINCIPAL ----------------
saluda("Anna")
saluda("Pau")
saluda("Maria")
```

És a dir: ara la maquineta té un forat d'entrada on li podem passar informació perquè faça alguna cosa amb ella. En este cas el resultat serà:
![Ús de funció amb paràmetre](img/us_saluda_nom.png)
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
![Passem el contingut d'una variable a una funció](img/us_saluda_nom_variable.png)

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
![Funció amb diversos paràmetres](img/saluda_nom_edat.png)

```python
# --- DEFINICIÓ DE FUNCIONS --------------
def saluda(nom, edat):
    print("Hola", nom)
    print("Tens", edat, "anys")


# --- PROGRAMA PRINCIPAL ----------------
saluda("Anna", 16)
saluda("Pau", 17)
```
![Ús d'una funció amb diversos paràmetres](img/us_saluda_nom_edat.png)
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
![Funció mostra_mitja](img/mostra_mitja.png)

Per exemple, si en el programa principal fem:

```python
mostra_mitja(5, 3)
mostra_mitja(10, 7)
```
![Ús de la funció mostra_mitja](img/us_de_mostra_mitja.png)
Obtindrem:

```text
La mitja és 4.0     # En la 1a crida a la funció
La mitja és 8.5     # En la 2a crida a la funció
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
És com si ara la maquineta no mostrara el resultat en pantalla sinó que retorna el resultat, per un tub d'eixida, cap al programa principal:
![Funció calcula_mitja](img/calcula_mitja.png)
És a dir: la funció NO MOSTRA el resultat, sinó que el retorna al programa principal.
I **el programa principal ha de guardar en una variable el valor retornat**. Així ja podrà fer amb ella el que vullga: mostrar el valor en pantalla, sumar-li alguna cosa, etc:

![Ús de calcula_mitja](img/us_de_calcula_mitja.png)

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
# --- DEFINICIÓ DE FUNCIONS --------------
def mostra_mitja(a, b):
    resultat = (a + b) / 2
    print("La mitja és", resultat) # La funció és la que mostra el resultat (La mitja és 4.0)

# --- PROGRAMA PRINCIPAL ----------------
mostra_mitja(5, 3)
```
![alt text](img/us_de_mostra_mitja.png)

### Amb `return`

```python
# --- DEFINICIÓ DE FUNCIONS --------------
def calcula_mitja(a, b):
    resultat = (a + b) / 2
    return resultat  # La funció NO mostra el resultat sinó que el retorna (4)

# --- PROGRAMA PRINCIPAL ----------------
mitja = calcula_mitja(5, 3)     # Guardem la mitja que ens retorna la funció
print(mitja)                    # Usem la variable per a mostrar-la, fer càlculs...
```
![alt text](img/us_de_calcula_mitja.png)

Per tant:

- `print()` → **mostra** informació per pantalla.
- `return` → **retorna** un valor al lloc des d'on s'ha cridat la funció.


!!! failure "Error habitual"
    Fixa't que no tindria sentit invocar la funció calcula_mitja sense arreplegar el resultat en una variable:

    ```python
    # --- PROGRAMA PRINCIPAL ----------------
    calcula_mitja(5, 3)
    ```

    Encara que és sintàcticament correcte, la funció calcula la mitja (no la mostra) i retorna el resultat, però el programa principal no l'arreplega ni la utilitza. Per tant, hem fet un càlcul que no aprofitem per a res.

    No hem de confondre retornar un valor (`return`) amb mostrar-lo per pantalla (`print()`). D'ací també la importància de triar noms que descriguen què fa cada funció:

    - `mostrar_mitja()`: calcula la mitja i la mostra per pantalla.
    - `calcular_mitja()`: calcula la mitja i retorna el resultat perquè el programa principal puga utilitzar-lo.
---

## 8. Variables locals

Les variables que creem dins d'una funció són **variables locals**. Això vol dir que només existeixen dins d'eixa funció (són locals a la funció).

```python
# --- DEFINICIÓ DE FUNCIONS --------------
def calcular_doble(numero):
    doble = numero * 2
    print(doble)
```

La variable `doble` només es pot utilitzar dins de `calcular_doble()`, no en el programa principal.

Per exemple, açò és incorrecte:

```python
# --- DEFINICIÓ DE FUNCIONS --------------
def calcular_doble(numero):
    doble = numero * 2

# --- PROGRAMA PRINCIPAL ----------------
calcular_doble(5)

print(doble)   # Donarà error perquè `doble` no existeix fora de la funció.
```

---

## 9. Exemple complet

Volem crear una funció que calcule el preu final d'un producte aplicant-li un descompte. També podem tindre altres funcions que facen altres coses.

```python
# --- DEFINICIÓ DE FUNCIONS --------------
def calcular_preu(preu, descompte):
    rebaixa = preu * descompte / 100
    preu_final = preu - rebaixa
    return preu_final

def mostra_linia():
    print("------------------------------")

# --- PROGRAMA PRINCIPAL ----------------
preu = float(input("Preu del producte: "))
descompte = float(input("Descompte: "))
resultat = calcular_preu(preu, descompte)
mostra_linia()
print("Preu final:", resultat)
```

!!! note "Observem que:"
    - Dalt del programa es posen totes les funcions
    - Baix es posa el programa principal
    - Quan executem el programa comença pel programa principal
    - Només s'executen les funcions quan són invocades

---

!!! question "Exercici 10"
    Fes una calculadora utilitzant funcions.

    Crea aquestes quatre funcions:

    ```python
    sumar(a, b)
    restar(a, b)
    multiplicar(a, b)
    dividir(a, b)
    ```

    Cada funció ha de **retornar** (no mostrar) el resultat de l'operació.

    El programa principal ha de:

    1. mostrar un menú;
    2. preguntar l'operació que vol fer l'usuari;
    3. demanar dos números;
    4. cridar la funció corresponent i arreplegar el resultat;
    5. mostrar el resultat.

!!! question "Exercici 11"
    - Millora l'exercici anterior perquè repetisca contínuament el programa principal. En el menú, a més de les 4 opcions, n'hi haurà una altra per a eixir del programa. Pots usar un bucle infinit (`while True`) i usar el `break` per a eixir quan calga.
    - Posa les instruccions de mostrar el menú en una funció que es diga `mostra_menu`. En el programa principal lleva eixes instruccions i invoca la funció `mostra_menu`.
   