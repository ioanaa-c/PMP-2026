## Exercitiul 1

### a)
Fiecare zi are propria probabilitate de conversie p_i, cu prior Beta(2, 2), iar numarul de achizitii K_i urmeaza Binomial(n_i, p_i). Rezultatul este o distributie a posteriori pentru fiecare p_i; din aceste distributii se obtin toate rezultatele de mai jos.

### b)
Ratele zilnice au medii intre 0.075 (ziua 4) si 0.149 (ziua 7). Intervalele HDI 95% sunt largi, deoarece fiecare zi are putine observatii, deci diferentele dintre zile sunt incerte. Rata medie p_mean are media 0.125 si HDI 95% [0.105, 0.147]: este estimata mult mai precis, pentru ca mediaza informatia din toate cele 7 zile. Grafic: `grafice/ex1_b.png`.

### c)
Frecvente observate k/n: 0.100, 0.125, 0.133, 0.056, 0.125, 0.109, 0.138.
Medii a posteriori: 0.115, 0.137, 0.143, 0.075, 0.132, 0.123, 0.149.

Toate mediile a posteriori sunt putin mai mari decat k/n, deoarece priorul Beta(2, 2) trage estimarile spre 0.5. Efectul este cel mai mare in ziua 4, care are cea mai mica rata observata si doar 90 de vizitatori. Probabilitatea ca ziua 4 sa aiba cea mai mica rata este aproximativ 0.73: este cea mai probabila zi cu rata minima, dar nu sigura, deoarece intervalele HDI ale zilelor se suprapun.

### d)
p_w are media 0.128 si HDI 95% [0.108, 0.149]. Diferenta dintre p_w si p_mean este ca p_mean da aceeasi pondere fiecarei zile, in timp ce p_w pondereaza fiecare zi cu numarul ei de vizitatori. Valorile sunt apropiate (0.128 fata de 0.125), dar nu identice, pentru ca numarul de vizitatori difera de la o zi la alta. Grafic: `grafice/ex1_d.png`.

### e)
Cu rata din ziua 7, se asteapta in medie aproximativ 22 de achizitii, iar probabilitatea de a obtine cel putin 20 de achizitii este aproximativ 0.66. Distributia predictiva este mai larga decat una binomiala cu p fix, pentru ca include si incertitudinea asupra lui p_7. Grafic: `grafice/ex1_e.png`.
