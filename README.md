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
11. **Zaključak** – najvažniji rezultati, izbor konačnog modela i ograničenja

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

## Potrebne biblioteke

Projekat je pokretan sa *Python 3.12* i sledećim bibliotekama:

| Biblioteka | Verzija | Namena |
|---|---|---|
| numpy | 2.5.5 | numerički proračuni |
| pandas | 3.1.1 | učitavanje i obrada podataka |
| matplotlib | 3.11.2 | grafici |
| scikit-learn | 1.9.1 | priprema podataka, modeli i evaluacija |
| shap | 0.54.1 | lokalna interpretacija modela |
| jupyter | 1.1.1 | pokretanje notebook-a |

## Pokretanje

1. U glavnom folderu projekta napraviti virtuelno okruženje:

   ```bash
   python -m venv .venv
   ```

2. Aktivirati ga:

   ```bash
   # Linux / macOS
   source .venv/bin/activate

   # Windows
   .venv\Scripts\activate
   ```

3. Instalirati biblioteke:

   ```bash
   python -m pip install numpy pandas matplotlib scikit-learn shap jupyter
   ```

4. Otvoriti notebooks/egypt_real_estate_price_prediction.ipynb i za kernel izabrati .venv.
5. Pokrenuti sve ćelije redom (*Run All*).

Podaci se učitavaju iz foldera data/, pa strukturu foldera ne treba menjati. RANDOM_STATE = 42 obezbeđuje istu podelu podataka pri svakom pokretanju. Na drugom računaru vremena treniranja i pojedini rezultati mogu neznatno da se razlikuju.