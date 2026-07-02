# Progetto Iris - Machine Learning

Questo progetto è stato realizzato per il corso di Principi e Modelli della Percezione.

L'obiettivo è analizzare il dataset Iris e costruire un modello di classificazione capace di prevedere la specie del fiore in base alle caratteristiche di sepali e petali.

## Dataset

È stato utilizzato il dataset Iris, caricato tramite la libreria scikit-learn.

Il dataset contiene 150 osservazioni e 3 specie:
- setosa
- versicolor
- virginica

Le caratteristiche utilizzate sono:
- sepal length
- sepal width
- petal length
- petal width

## Visualizzazione dei dati

Nel notebook sono presenti grafici per analizzare:
- la distribuzione delle specie;
- la relazione tra petal length e petal width;
- la relazione tra sepal length e sepal width;
- la matrice di correlazione.

## Modello utilizzato

È stato utilizzato l'algoritmo K-Nearest Neighbors con k = 3.

Il dataset è stato diviso in:
- 80% training set
- 20% test set

## Risultati

Il modello ha ottenuto un'accuracy pari a 1.0 sul test set.

## File presenti

- progetto_iris.ipynb: notebook principale del progetto
- requirements.txt: librerie Python utilizzate
- README.md: descrizione del progetto
