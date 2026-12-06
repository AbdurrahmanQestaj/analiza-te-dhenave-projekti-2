# Projekti 2: Klasifikimi dhe grupimi i shteteve

Ky projekt shqyrton nëse grupi i të ardhurave të një shteti mund të parashikohet nga treguesit e shëndetit dhe zhvillimit, duke përdorur të dhënat e vitit 2023 nga World Bank World Development Indicators.

## Pyetja kërkimore

A mund t'i parashikojmë grupet e të ardhurave të shteteve nga treguesit e shëndetit dhe zhvillimit?

## Të dhënat dhe variablat

Variabla target është `income_level`, me grupet Low, Lower middle, Upper middle dhe High income. Modelimi përdor:

- `life_exp` – jetëgjatësia
- `health_exp_gdp` – shpenzimet shëndetësore si përqindje e BBP-së
- `urban_pct` – përqindja e popullsisë urbane
- `fertility` – norma e fertilitetit

Dataset-i është `analysis_2023.csv` dhe duhet të jetë pranë notebook-ut.

## Metodat

- Krahasimi i regresionit logjistik, KNN dhe Random Forest me train/test dhe 5-fold cross-validation.
- Përzgjedhja dhe tuning i modelit sipas F1 macro.
- Vlerësimi me accuracy, precision, recall, F1 macro dhe ROC-AUC.
- Grupimi eksplorues me K-means dhe krahasimi me klasat reale.

Në ekzekutimin e dokumentuar, KNN pati F1 macro rreth 0,605 në cross-validation dhe regresioni logjistik rreth 0,661 në test. Pas tuning, KNN arriti rreth 0,623 në test. ARI i K-means ishte rreth 0,305. Rezultatet tregojnë lidhje parashikuese, jo shkakësi.

## Ekzekutimi

Instalo paketat e nevojshme:

```powershell
py -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Hape notebook-un në Jupyter ose VS Code dhe ekzekuto qelizat nga lart-poshtë. Notebook-u ngarkon `analysis_2023.csv` nga i njëjti folder.

## Burimi

World Bank, [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).
