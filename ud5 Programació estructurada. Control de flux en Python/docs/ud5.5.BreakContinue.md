<h1 style="display:none;"># Inici</h1>

# 5. Alteració del flux en els bucles
![Cadena trencada](img/image24.jpg){ width="160" }

El funcionament d’un bucle és executar totes les instruccions del seu interior i repetir-les fins que finalitza. Però dins del bucle, si convé, podem **alterar aquest flux normal d’execució** amb les ordres `break` i `continue`.

- `break` **abandona el bucle**.
- `continue` **abandona la iteració actual i passa a la següent**. Les instruccions que queden per davall dins del bucle no s'executen en eixa iteració.
  
![Ús de break i continue](img/break_continue.png)

## Exemple de `break`

Suposem que volem preguntar l’edat de tot l’alumnat només per a comprovar si **hi ha algun menor d’edat**. En el moment en què trobem un menor, **no cal continuar preguntant les edats dels altres**. En eixe moment podem eixir directament del bucle utilitzant `break`.

```python
menors = False

for alu in range(24):
    edat = int(input("Edat:"))

    if edat < 18:
        menors = True
        break # Abandona el for (no recorre els alumnes que falten)

if menors:
    print("Hi ha menors")
else:
    print("Tots majors")
```

## Exemple de `continue`

Suposem que volem demanar les notes de tot l’alumnat i fer diverses operacions amb cadascuna. Però, si s’introdueix una nota que **no és significativa**, volem descartar-la i passar directament a la següent iteració.

```python
for alu in range(24):
    nota = float(input("Introdueix la nota (-1 si no s'ha presentat): "))

    if nota == -1:
        print("Alumne no presentat")
        continue # El flux torna al for, a pel següent alumne

    print("Nota:", nota)

    if nota >= 5:
        print("Aprovat")
    else:
        print("Suspés")

    print("Nota sobre 100:", nota * 10)
    print("----------------")
```

El `continue` permet **descartar casos especials al principi de la iteració** i evita haver de niuar tot el codi restant dins d’un `else`.

!!! note "*break* o *continue* dins de bucles niuats"
    Si estes instruccions apareixen dins de **bucles niuats**, només afecten el bucle en què es troben directament. Per exemple, si un `break` està dins d’un bucle interior, eixirà d’eixe bucle, però el bucle exterior continuarà executant-se.

## Exercici resolt de bucles amb `break` i `continue`


Volem fer un programa en Python que demane les notes dels alumnes (números enters i positius entre 0 i 10) i que després mostre quantes notes s'han introduït i la nota mitjana. Per a parar d'introduir notes caldrà posar la nota 11, que no es tindrà en compte per als càlculs.

!!! note "Nota"
    El programa es podria fer sense `break` ni `continue`, però ho farem així per a vore el seu funcionament.
![Exercici resolt break i continue](img/exerResoltBreakContinue.png)


!!! note "Notes"
    - Amb `while True` aconseguim fer un bucle **infinit**. Només podrem eixir si fem un `break`.
    - `isnumeric()` és `True` si tots els caràcters són numèrics.
    - Si el programa executa un `continue`, torna a l'inici del bucle.
    - Si executa un `break`, ix completament del bucle.

!!! question "Exercici sobre break"
    1.  Fes un programa que demane una contrasenya fins que siga correcta (`"1234"`) però només hi ha 5 intents. Finalment ha de dir si la contrasenya és correcta o si ha esgotat els intents, i en quants intents s’ha fet.

    **Nota:** es pot fer de múltiples formes però, com volem practicar el `break`, fes-ho amb un bucle de 5 intents i, si s’encerta la contrasenya, força l’eixida.
