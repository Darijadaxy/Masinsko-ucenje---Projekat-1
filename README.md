# Predviđanje cena nekretnina u Egiptu primenom mašinskog učenja

## Opis projekta

Ovaj repozitorijum sadrži **jedan Jupyter Notebook** koji dokumentuje celokupan proces razvoja **nadgledanog modela mašinskog učenja (Supervised Machine Learning)** na osnovu **Kaggle skupa podataka o nekretninama u Egiptu**.

Cilj projekta je treniranje i evaluacija **regresionih modela** koji **predviđaju cenu** nekretnina na osnovu dostupnih karakteristika, kao što su tip nekretnine, površina, broj spavaćih soba i kupatila, opremljenost, način plaćanja i lokacija.

Projekat obuhvata sledeće faze:

1. **Definisanje problema i pregled podataka**
2. **Čišćenje podataka** – ujednačavanje zapisa, pretvaranje tipova, uklanjanje duplikata
3. **Podela na trening i test skup** (80 : 20)
4. **Eksplorativna analiza podataka (EDA)** na trening skupu
5. **Priprema podataka** – uklanjanje grešaka u ceni, popunjavanje nedostajućih vrednosti, kodiranje i skaliranje kroz `Pipeline`
6. **Poređenje modela** unakrsnom validacijom i podešavanje hiperparametara
7. **Stacking ansambl**
8. **Redukcija dimenzionalnosti** – selekcija atributa, PCA i LASSO
9. **Završna evaluacija** na test skupu i statistička značajnost (paired bootstrap)
10. **Interpretacija modela** (permutaciona važnost, SHAP), analiza grešaka i diskusija


## Tip problema

Regresija (predviđanje numeričke vrednosti – cene nekretnine).

## Skup podataka

[ Egypt Houses Price – Kaggle](https://www.kaggle.com/datasets/mohammedaltet/egypt-houses-price/data)

## Modeli
 
- **Referentni model:** medijana cene iz trening skupa
- **Linearni model:** Ridge
- **Bagging:** Random Forest, Extra Trees
- **Boosting:** Gradient Boosting, HistGradientBoosting, AdaBoost
- **Stacking:** Random Forest i HistGradientBoosting kao osnovni modeli, Ridge kao metamodel

## Struktura repozitorijuma

- `notebooks/` — glavni Jupyter Notebook (`.ipynb`) sa celokupnom analizom i modelovanjem
- `data/Egypt_Houses_Price.csv` — skup podataka preuzet sa Kaggle-a