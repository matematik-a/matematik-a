# 2G - Forløb 11 del.15
## Emne : Monotonisætningen & Bevis
### Materiale : PlusA Systime kap 13.8

--------------------------------------------------------------------------------------------

## Monotoniforsætningen

Monotoniforholdet for en funktion kan bestemmes ved at se på differentialkvotienten $f'(x)$

<table>
<tr>
<td>
- Hvis $f'(x) > 0$ for alle x i et interval, så er funktionen voksende i dette interval </br>
- Hvis $f'(x) < 0$ for alle x i et interval, så er funktionen aftagende i dette interval </br>
- Hvis $f'(x) = 0$ for alle x i et interval, så er funktionen konstant i dette interval </br>
</td>
</tr>
</table>

-----------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------

## Monotonisætningen del 1, formuleret med "ord", ikke et bevis

Man kunne tænke, at hvis $f'(x)>0$ for alle $x$ i intervallet, behøver man ikke
bevise monotonisætningen. Alle steder i intervallet kan man jo opskrive en
positiv grænseværdi, hvis man lidt løst sagt kigger på to punkter, der ligger
"tilstrækkeligt tæt", og dermed tænker man let, at alle disse punkter ligger
"ordnet", da $f'(x)>0$ i hele intervallet.

Men i matematikken er det ikke muligt på denne måde at gå "direkte" fra
grænseværdierne til den globale orden. Hver grænseværdi fortæller nemlig kun
noget om en "tilstrækkelig lille" afstand på intervallet og ikke noget om
forholdet mellem vilkårlige afstande på tallinjen.

Derfor har vi i gymnasiet valgt at bevise monotonisætningen vha.
middelværdisætningen, der forbinder de små afstande, som grænseværdien
udtaler sig om, med vilkårlige afstande.

--------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------

## BEVIS

### Del 1 : Bevis af middelværdisætningen


<table>
<tr>
<td>
Middelværdisætningen siger at hvis en funktion $f$ er differentiabel på et interval $[a,b]$, så findes der et punkt $c \in (a,b)$, hvor differentialkvotienten $f'(c)$ er lig med den gennemsnitlige ændring af funktionen over intervallet, dvs.

$ \Large f'(c) = \frac{f(b)-f(a)}{b-a} $
</td>
</tr>
</table>

#### 1 : Vi betragter "en ret linje" $ g(x) $, imellem $ (a,f(a)) $ og $ (b,f(b)) $ 

$g'(x) = \frac{f(b)-f(a)}{b-a}$

#### 2 : Vi betragter "afstanden til den rette linje", $ h(x) = f(x) - g(x) $ 

Hvis vi antager at $ h'(c) = 0 $ for c et sted i intervallet gælder:

$ h'(c) = f'(c) - \frac{f(b)-f(a)}{b-a} \Leftrightarrow f'(c) = \frac{f(b)-f(a)}{b-a} $


#### 3 : Det bevises at $h'(c)=0$ , hvor c er i intervallet

Hvis h ikke er konstant har den maksimum og minimum et andet sted end i endpunkterne
Derfor findes et c så $h'(c)=0$

----------------------------------------------------------------------------------------------------------

### Monotonisætningen - første sætning - del.2

<table>
<tr>
<td>

- Hvis $f'(x) > 0$ for alle x i et interval, så er funktionen voksende i dette interval
</td>
</tr>
</table>

#### Middelværdisætningen siger at for to tilfældige værdier x2 > x1

$f'(c) = \frac{f(x2)-f(x1)}{x2-x1} $

- $x2 > x1$ er nævneren positiv
- $f'(x) > 0$ er tællleren positiv 
- Dvs. $f(x2) > f(x1)$ for alle x i intevallet !

-----------------------------------------------------------------------------------------------------------
