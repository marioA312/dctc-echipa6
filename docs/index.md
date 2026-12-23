---
layout: default
title: "Analiza comparativă a timpului de execuție pentru sita lui Eratostene și testul Miller-Rabin"
---

# Analiza comparativă a timpului de execuție pentru sita lui Eratostene și testul Miller-Rabin

**Echipa 6**: Mario Bogdan Aciobăniță | Costinaș Andrei| Zetea Gabriel Cătălin| Nikita Ciuban| · Matematică informatică și Informatică, anul I · UTCN CUNBM

## Întrebarea studiului

Cum se compară ca timp de execuție și precizie sita lui Eratostene și testul Miller-Rabin, respectiv cât de exact aproximează funcțiile x/ln(x) și Li(x) distribuția reală a numerelor prime π(x) pentru alegerea algoritmului optim în criptografie?

## Datele

Datele au fost generate sintetic în Python (anul 2026) pentru intervalul numerelor naturale x ∈ [10, 50000] folosind un generator pseudo-aleator reproductibil, măsurând atât numărul real de prime π(x), cât și aproximările analitice x/ln(x) și Li(x). Setul de date generat este disponibil direct în depozitul proiectului la [data/date-generate.csv]([https://github.com](https://github.com/marioA312/dctc-echipa6/blob/main/data/date-generate.csv)).

## Rezultatul principal

![Figura principală](figura-1.png)

Figura prezintă evoluția funcției de numărare a numerelor prime π(x) până la limita x = 50000 comparativ cu aproximările teoretice x/ln(x) și integrala logaritmică Li(x). Se observă că Li(x) urmărește aproape exact curba valorilor reale π(x) pe întreg intervalul, în timp ce x/ln(x) subestimează constant numărul de prime cu aproximativ 10% la limita superioară. Din aceste date nu putem concluziona direct comportamentul asimptotic sau timpii de execuție pentru numere criptografice de sute de cifre (> 10¹⁰⁰), unde generarea deterministă devine imposibilă din cauza memoriei și sunt necesari algoritmi probabilistici precum Miller-Rabin.

## Materiale

- [Raportul (PDF)]([https://github.com](https://github.com/marioA312/dctc-echipa6/blob/main/report/raport.pdf))
- [Notebook-ul reproductibil]([https://google.com](https://colab.research.google.com/github/marioA312/dctc-echipa6/blob/main/notebooks/analiza.ipynb))
- [Depozitul GitHub]([https://github.com](https://github.com/marioA312/dctc-echipa6))

## Contribuții

### Mario Bogdan Aciobăniță

Am configurat depozitul echipei pe GitHub, structura de ramuri și fluxul de lucru prin Pull Request-uri. Am redactat introducerea și bibliografia raportului științific, am implementat și rulat notebook-ul reproductibil de analiză în Python și am realizat pagina web a proiectului.
