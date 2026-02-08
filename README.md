Présenté par :
NDONGO Amy COLLE
LAYE Salif
MPOUAVOULI Rayde Prosperin
0.1 Partie 0: Le modèle de Black et Scholes
[3]: import math ##pour les formules mathematiques
#####################################################
# 0) OUTILS MATHEMATIQUES
# Import des bibliothèques nécessaires
import math
from scipy.stats import norm
# Fonction de répartition de la loi normale standard N(0,1)
def N(x):
return norm.cdf(x)
# Vérification
print(N(0)) # ￿ 0.5
print(N(1)) # ￿ 0.8413
# Densité de la loi normale standard N(0,1)
def densite_normale(x):
return (1 / math.sqrt(2 * math.pi)) * math.exp(-0.5 * x**2)
0.5
0.8413447460685429
0.1.1 Exercice 1 : (Implémentation de la formule de Black et Scholes).
[4]: def formule_Black_Scholes(S0, K, T, r, sigma, call=True):
##Calcule le prix d'une option européenne (Call ou Put) selon la formule de␣
↪Black-Scholes.
# Vérification des paramètres
1
if S0 <= 0 or K <= 0:
raise ValueError("S0 et K doivent être strictement positifs")
if T < 0 or r < 0 or sigma < 0:
raise ValueError("T, r et sigma doivent être positifs ou nuls")
# eps = +1 pour un call, -1 pour un put
eps = 1 if call else-1
# Cas limite demandé: sigma = 0 ou T = 0
# Le prix est alors defini par P = max( eps * (S0 - K * exp(-rT)), 0 )
if sigma == 0 or T == 0:
return max(eps * (S0 - K * math.exp(-r * T)), 0)
##sinon on calcule d1 d2
# Calcul de sqrt(T)
sqrtT = math.sqrt(T)
# Calcul de d1 (notation du sujet)
d1 = (math.log(S0 / K) + r * T) / (sigma * sqrtT) + (( sigma * sqrtT)/2)
# Calcul de d2
d2 = (math.log(S0 / K) + r * T) / (sigma * sqrtT) - (( sigma * sqrtT)/2)
# Formule Black-Scholes finale
prix = eps * (S0 * N(eps * d1) - K * math.exp(-r * T) * N(eps * d2))
return prix
####verification de la relation deparité put call
###Pcall − Pput = S0 −Ke−rT
#On prend les exemples suivant
S0 = 100
2
K = 105
T = 1
r = 0.02
sigma = 0.1
Pcall = formule_Black_Scholes(S0, K, T, r, sigma, call=True)
Pput = formule_Black_Scholes(S0, K, T, r, sigma, call=False)
Gauche = Pcall - Pput
Droite = S0 - K * math.exp(-r * T)
print("Pcall - Pput =",Gauche)
print("S0 - K e^{-rT} =", Droite)
##on trouve les memes valeurs donc la relation est verifiée
############################################################
Pcall - Pput = -2.9208606972093207
S0 - K e^{-rT} = -2.9208606972093065
0.1.2 EXERCICE 2 : VEGA DE BLACK–SCHOLES
[6]: #1.Calcule la limite du prix P lorsque ￿ → +∞
def limite_prix_sigma_inf(S0, K, T, r, call=True):
#Résultat du modèle Black-Scholes :
#Call : limite = S0
#Put : limite = K * exp(-rT)
if call:
return S0
return K * math.exp(-r * T)
## Donne l'intervalle des prix possibles quand sigma ￿ [0, +inf[.
3
def intervalle_prix_sigma(S0, K, T, r, call=True):
#Comme P(sigma) est croissante en sigma :P(sigma) ￿ [ P(0), P(+inf) [
#P(0) est calculé avec formule_Black_Scholes(..., sigma=0)
#P(+inf) est donné par limite_prix_sigma_inf
P0 = formule_Black_Scholes(S0, K, T, r, 0.0, call=call)
Pinf = limite_prix_sigma_inf(S0, K, T, r, call=call)
return P0, Pinf
P0_call, Pinf_call = intervalle_prix_sigma(S0, K, T, r, call=True)
P0_put, Pinf_put = intervalle_prix_sigma(S0, K, T, r, call=False)
print("\nIntervalle des prix possibles :")
print("Call : [", P0_call, "
,
", Pinf_call, "[")
print("Put : [", P0_put, "
,
", Pinf_put, "[")
##2/Une fonction vega_Black_Scholes: ↪rapport à sigma.
Calcule le Vega = dérivée du prix par␣
def vega_Black_Scholes(S0, K, T, r, sigma, call=True):
#conditions
if sigma <= 0 or T == 0:
return 0.0
# Calcul de sqrt(T)
sqrtT = math.sqrt(T)
# Calcul de d1 (formule EXACTE du sujet)
d1 = (math.log(S0 / K) + r * T) / (sigma * sqrtT) + (sigma * sqrtT) / 2
# Vega = S0 * sqrt(T) * phi(d1)
return S0 * sqrtT * densite_normale(d1)
4
Intervalle des prix possibles :
Call : [ 0 , 100 [
Put : [ 2.9208606972093065 , 102.9208606972093 [
0.2 Partie I : La volatilité historique
0.2.1 Exercice 3 Estimateur de volatilité historique).
[17]: #1/Calcule la moyenne empirique et la variance sans biais d'une liste de␣
↪valeurs xlist = [X1, ..., Xn].
def moyenne_variance(xlist):
n = len(xlist)
# Il faut au moins deux observations
if n < 2:
raise ValueError("Il faut au moins deux observations")
# Calcul de la moyenne empirique
mu_hat = sum(xlist) / n
# Calcul de la somme des carrés centrés
somme = 0
for x in xlist:
somme += (x - mu_hat) ** 2
# Variance sans biais
V_hat = somme / (n - 1)
return mu_hat, V_hat
#2/ Écrire une fonction volatilite_historique qui calcule l’estimateur ˆ￿␣
↪défini ci-dessus
#2/ Écrire une fonction volatilite_historique qui calcule l’estimateur ˆ￿␣
↪défini ci-dessus
def volatilite_historique(Dt, Slist):
# Vérifications
5
if Dt <= 0:
raise ValueError("Dt doit être strictement positif")
if len(Slist) < 2:
raise ValueError("Il faut au moins deux prix")
if any(s <= 0 for s in Slist):
raise ValueError("Les prix doivent être strictement positifs")
# Calcul des log-rendements Xk = log(Sk / S(k-1))
xlist = []
for k in range(1, len(Slist)):
xlist.append(math.log(Slist[k] / Slist[k - 1]))
# Calcul de la variance des log-rendements
_, V_hat = moyenne_variance(xlist)
# Estimateur de la volatilité
sigma_hat = math.sqrt(V_hat / Dt)
return sigma_hat
0.2.2 Exercice 4 (Application numérique)
[14]: import numpy as np
def volatilite_historique(Dt, Slist):
"""
Estime la volatilité historique à partir des prix S(tk)
Dt : pas de temps Δt
Slist : liste des prix S(t0),...,S(tn)
"""
S = np.array(Slist)
X = np.log(S[1:] / S[:-1]) _, V_hat = moyenne_variance(X)
sigma_hat = np.sqrt(V_hat / Dt)
return sigma_hat
# rendements log
6
[11]: import pandas as pd
import yfinance as yf
import matplotlib.pyplot as plt
## 1) Télécharger le tableau de données depuis Yahoo Finance
apple = yf.download("AAPL", start ="2020-01-01", end ="2024-12-31")
apple.columns =apple.columns.droplevel("Ticker")
apple.head()
C:\Users\Visiteur\AppData\Local\Temp\ipykernel_40324\2013012712.py:5:
FutureWarning: YF.download() has changed argument auto_adjust default to True
apple = yf.download("AAPL", start ="2020-01-01", end ="2024-12-31")
[*********************100%***********************] 1 of 1 completed
[11]: Price Close High Low Open Volume
Date
2020-01-02 72.468262 72.528582 71.223259 71.476600 135480400
2020-01-03 71.763725 72.523754 71.539337 71.696167 146322800
2020-01-06 72.335541 72.374146 70.634524 70.885457 118387200
2020-01-07 71.995361 72.600968 71.775796 72.345212 108872000
2020-01-08 73.153496 73.455095 71.698581 71.698581 132079200
[12]: # 2) Prix de clôture
close_prices = apple["Close"].values
close_prices
[12]: array([ 72.46826172, 71.76372528, 72.33554077, …, 257.85375977,
254.4392395 , 251.0644989 ])
[15]: # Nombre de jours de cotation
N = len(close_prices)
# Pas de temps annuel
Dt = 1 / N
# Volatilité historique annuelle
sigma_hat = volatilite_historique(Dt, close_prices)
print(f"Volatilité historique estimée : {sigma_hat:.4f}")
Volatilité historique estimée : 0.7072
0.3 Partie II : La volatilité implicite
0.3.1 EXERCICE 5 : DICHOTOMIE
[18]: #résoudre l’équation P(￿) = Pobservé pour déduire la valeur de ￿.
def solution_dichotomie(F, C, a, b, err):
7
#1.l'idée est de Résoudre l'équation F(x) = C par la méthode de dichotomie.
# Vérification de la précision demandée
if err <= 0:
raise ValueError("err doit être strictement positif")
# Valeurs de F(a) - C et F(b) - C
Fa = F(a) - C
Fb = F(b) - C
# Si l'une des bornes est déjà solution
if Fa == 0:
return a
if Fb == 0:
return b
# Il faut un changement de signe
if Fa * Fb > 0:
raise ValueError("Pas de changement de signe")
# Boucle de dichotomie
while (b - a) > 2 * err:
m = (a + b) / 2
Fm = F(m) - C
if Fm == 0:
return m
# On garde l'intervalle avec changement de signe
if Fa * Fm < 0:
b = m
8
Fb = Fm
else:
a = m
Fa = Fm
# Valeur finale
return (a + b) / 2
def intervalle_initial(F, C):
#Construit un intervalle [a,b] contenant la solution
#en doublant b tant que F(b) < C.
a = 0
b = 1
# Si la solution est déjà en 0
if F(a) == C:
return a, a
# On augmente b jusqu'à dépasser C
while F(b) < C:
b = 2 * b
if b > 1e6:
raise ValueError("Impossible de trouver un intervalle")
return a, b
#crire une fonction volatilite_implicite
def volatilite_implicite(S0, K, T, r, prix, call=True, err=1e-6):
# Prix négatif impossible
9
if prix < 0:
raise ValueError("Prix non admissible")
# Borne basse : sigma = 0
P0 = formule_Black_Scholes(S0, K, T, r, 0, call)
# Borne haute : limite quand sigma -> +inf
Pinf = S0 if call else K * math.exp(-r * T)
# Vérification d'admissibilité
if not (P0 <= prix < Pinf):
raise ValueError("Prix hors intervalle admissible")
# Si le prix correspond à sigma = 0
if abs(prix - P0) < 1e-12:
return 0
# Fonction à inverser
def F(sigma):
return formule_Black_Scholes(S0, K, T, r, sigma, call)
# Construction de l'intervalle initial
a, b = intervalle_initial(F, prix)
# Application de la dichotomie
return solution_dichotomie(F, prix, a, b, err)
0.3.2 EXERCICE 6 : MÉTHODE DE NEWTON
[22]: import math
[29]: # 1) Solution Newton
def solution_Newton(F, dF, C, x0, err, max_iter=100):
"""
Résout F(x) = C par la méthode de Newton
"""
10
x = x0
for i in range(max_iter):
Fx = F(x) - C
dFx = dF(x)
# Sécurité numérique
if abs(dFx) < 1e-12:
raise ZeroDivisionError("Dérivée trop proche de zéro")
# Itération de Newton
x_new = x - Fx / dFx
# Critère d'arrêt
if abs(x_new - x) < err:
print("Newton : convergence en", i + 1,
return x_new
"itérations")
x = x_new
print("Newton : arrêt après", max_iter, "itérations")
return x
[30]: # 2) Volatilité implicite par Newton : volatilite_implicite_2
def volatilite_implicite_2(S0, K, T, r, prix, call=True, err=1e-6):
"""
Calcul de la volatilité implicite par la méthode de Newton
"""
# Bornes théoriques du prix
P0 = formule_Black_Scholes(S0, K, T, r, 0, call)
Pinf = S0 if call else K * math.exp(-r * T)
# Vérification de l'admissibilité
if not (P0 <= prix < Pinf):
raise ValueError("Prix non admissible")
if abs(prix - P0) < 1e-12:
return 0.0
# Fonction prix
def F(sigma):
sigma = max(sigma, 1e-12)
return formule_Black_Scholes(S0, K, T, r, sigma, call)
11
# Dérivée = Vega
def dF(sigma):
sigma = max(sigma, 1e-12)
return vega_Black_Scholes(S0, K, T, r, sigma, call)
# Point initial raisonnable
x0 = 0.2
return solution_Newton(F, dF, prix, x0, err)
[31]: # 3) Tests (corrigés logiquement)
if __name__ == "__main__":
S0 = 100
K = 105
T = 1
r = 0.02
print("=== TESTS DU SUJET ===")
tests = [
(0.1, True),
(0.1, False),
(0.0, True),
(0.0, False),
]
for sigma, call in tests:
prix = formule_Black_Scholes(S0, K, T, r, sigma, call)
V = vega_Black_Scholes(S0, K, T, r, sigma, call)
iv2 = volatilite_implicite_2(S0, K, T, r, prix, call)
print("\n----------------")
print("sigma vrai =", sigma, "| call =", call)
print("Prix BS ="
, round(prix, 4))
print("Vega ="
, round(V, 4))
print("IV Newton ="
, round(iv2, 4))
=== TESTS DU SUJET ===
Newton : convergence en 3 itérations
----------------
sigma vrai = 0.1 | call = True
Prix BS = 2.7519
Vega = 38.7811
IV Newton = 0.1
12
Newton : convergence en 3 itérations
----------------
sigma vrai = 0.1 | call = False
Prix BS = 5.6728
Vega = 38.7811
IV Newton = 0.1
----------------
sigma vrai = 0.0 | call = True
Prix BS = 0.0
Vega = 0.0
IV Newton = 0.0
----------------
sigma vrai = 0.0 | call = False
Prix BS = 4.901
Vega = 0.0
IV Newton = 0.0
[ ]:
