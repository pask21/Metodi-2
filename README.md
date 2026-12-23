# Metodi Matematici 2

Appunti in LaTeX del corso di Metodi Matematici 2 (laurea triennale in Fisica, Università di Pisa), scritti principalmente a partire dalle note delle lezioni.

**[Apri il PDF](build/metodi-2.pdf)**

## Contenuti

1. **Analisi complessa**: derivabilità e condizioni di Cauchy-Riemann, funzioni elementari, integrale di Cauchy, serie di potenze, punti singolari, residui, funzioni armoniche.
2. **Trasformata di Fourier e di Laplace**: trasformata di Fourier in $L^1$ e in $L^2$, derivata della trasformata, trasformata di Laplace e sua inversione.
3. **Teoria delle distribuzioni**: spazi di distribuzioni, convergenza, derivata, trasformata di Fourier delle distribuzioni.
4. **Funzione di Green ed equazioni differenziali**: definizione, soluzione tramite trasformate di Fourier e di Laplace, causalità e teorema di Titchmarsh.

Per la trasformata di Fourier è usata la convenzione

$$\hat{f}(\omega) = \int_{-\infty}^{+\infty} f(t)\, e^{i\omega t}\, dt$$

quindi il fattore $1/2\pi$ compare nell'antitrasformata.

## File

- `metodi-2.tex`: testo degli appunti
- `preambolo_metodi-2.tex`: pacchetti, ambienti e macro
- `build/metodi-2.pdf`: PDF compilato

## Compilazione

Con una distribuzione TeX completa (TeX Live o MacTeX):

```bash
latexmk -pdf -outdir=build metodi-2.tex
```

## Avvertenze

Sono appunti personali, non materiale ufficiale del corso, e possono contenere errori. Segnalazioni e correzioni sono ben accette tramite mail.
