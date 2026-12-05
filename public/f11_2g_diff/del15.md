# 2G - Forløb 11 del.15
## Emne : Monotonisætningen & Bevis
### Materiale : PlusA Systime kap 13.8

--------------------------------------------------------------------------------------------

## Monotoniforsætningen

Monotoniforholdet for en funktion kan bestemmes ved at se på differentialkvotienten $f'(x)$

- Hvis $f'(x) > 0$ for alle x i et interval, så er funktionen voksende i dette interval
- Hvis $f'(x) < 0$ for alle x i et interval, så er funktionen aftagende i dette interval
- Hvis $f'(x) = 0$ for alle x i et interval, så er funktionen konstant i dette interval
-----------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------

## Monotonisætningen formuleret med "ord"

Da $f'(x)$ er positiv i hele intervallet er det nødvndigt at alle $f(x2) > f(1)$ for alle $x2>x1$ i intervallet, da $\frac{f(x2)-f(x1)}{x2-x1}$ for x2-x1 gående mod 0 faktisk er definitionen af differntialkvotienen $f'(x)$ 

## Hvorfor ovenstående ikke godtages som bevis!

Definitionen af \(f'(x)\) er en grænseværdi, som kun beviser, at funktionen stiger, når to punkter ligger uendeligt tæt på hinanden – ikke når de ligger langt fra hinanden. Da man i de reelle tal ikke bare kan lægge uendeligt mange små skridt sammen ét ad gangen, mangler man stadig Middelværdisætningen som den matematiske bro, der forbinder det uendeligt små med store afstande i intervallet.

## Middelværdisætningen formuleret som "ord":

Man kan sige at middelværdisætningen siger at i et interval x= [a,b] vil en kontinuert funktion nødvendigvis have et sted en hældning, der svarer til den rette linje imellem punkterne. Da den skal ramme begge endepunkter

--------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------

## BEVIS

### Middelværdisætningen - del.1

Middelværdisætningen siger at hvis en funktion $f$ er differentiabel på et interval $[a,b]$, så findes der et punkt $c \in (a,b)$, hvor differentialkvotienten $f'(c)$ er lig med den gennemsnitlige ændring af funktionen over intervallet, dvs.

$ \Large f'(c) = \frac{f(b)-f(a)}{b-a} $

#### 1 : Vi betragter $ g(x) $, ret linje imellem $ (a,f(a)) $ og $ (b,f(b)) $ 

$g'(x) = \frac{f(b)-f(a)}{b-a}$

#### 2 : Vi betragter $ h(x) = f(x) - g(x) $ 

Hvis vi antager at $ h'(c) = 0 $ for c et sted i intervallet gælder:

$ h'(c) = f'(c) - \frac{f(b)-f(a)}{b-a} \Leftrightarrow f'(c) = \frac{f(b)-f(a)}{b-a} $


#### 3 : h'(c) = 0 for en værdi c i intervallet bevises $

Hvis h ikke er konstant har den maksimum og minimum et andet sted end i endpunkterne
Derfor findes et c så $ h'(c) =0 $

----------------------------------------------------------------------------------------------------------

### Monotonisætningen - første sætning - del.2

- Hvis $f'(x) > 0$ for alle x i et interval, så er funktionen voksende i dette interval

#### Middelværdisætningen siger at for to tilfældige værdier x2 > x1

$f'(c) = \frac{f(x2)-f(x1)}{x2-x1} $

- $x2 > x1$ er nævneren positiv
- $f'(x) > 0$ er tællleren positiv 
- Dvs. $f(x2) > f(x1)$ for alle x i intevallet !

-----------------------------------------------------------------------------------------------------------
