## Exercitiul 2

### a)
Numarul de masini pe minut este modelat ca Poisson, cu 5 regimuri de intensitate (lambda_1 ... lambda_5) separate de 4 momente de schimbare necunoscute (tau_1 ... tau_4). Momentele de schimbare au prior uniform discret in ferestre de cate 50 de minute in jurul orelor 7, 8, 16 si 19, deci raman in ordine. Ratele au prior Exponential cu media egala cu media datelor (aproximativ 12.7 masini/minut): sunt pozitive, iar priorul este larg, dar pe scara corecta. Grafic al datelor: `grafice/ex2_a.png`.

### b)
Momentele de schimbare cele mai probabile sunt 07:06, 08:13, 16:02 si 18:53, foarte aproape de orele anticipate (7, 8, 16 si 19). Cel mai incert este tau_3 (16:02, cu o abatere de aproximativ 7 minute), deoarece cresterea lambda_3 -> lambda_4 este mica; celelalte trei momente sunt localizate la cateva minute.

Intensitatile medii a posteriori (HDI 95%), in masini/minut:
lambda_1 = 12.2 [11.7, 12.7], lambda_2 = 18.0 [16.9, 19.0], lambda_3 = 13.0 [12.7, 13.3], lambda_4 = 14.8 [14.2, 15.3], lambda_5 = 10.2 [9.8, 10.5].

Intervalele sunt inguste, pentru ca avem 1200 de observatii. Traficul creste puternic intre 07:06 si 08:13 (de la 12 la 18 masini/minut), creste putin dupa 16:02 si scade la nivelul minim (10 masini/minut) dupa 18:53.

### c)
P(lambda_2 > lambda_1, lambda_3 < lambda_2, lambda_4 > lambda_3, lambda_5 < lambda_4 | date) este aproximativ 1: in toate extragerile din posterior cele patru schimbari au sensul anticipat. Sensurile nu au fost impuse in model, ci rezulta din date. Cea mai mica schimbare, lambda_3 -> lambda_4, este totusi clara, deoarece intervalele HDI ale celor doua rate nu se suprapun.

### d)
Media a posteriori a lui lambda(t) este o functie in trepte, iar banda HDI 95% este ingusta in interiorul regimurilor. Banda se largeste doar in jurul momentelor de schimbare, cel mai vizibil in jurul orei 16, unde momentul schimbarii este cel mai incert. Grafic: `grafice/ex2_d.png`.

### e)
Aproximativ 97% dintre observatii se afla in intervalul predictiv de 95%, iar varianta observata (16.9) este apropiata de cea a datelor simulate (16.6). Modelul Poisson cu cinci regimuri reproduce satisfacator variabilitatea traficului: nu apare supradispersie, deci ipoteza varianta egala cu media este potrivita. Limita modelului este ca schimbarile dintre regimuri sunt modelate ca salturi bruste, desi in realitate traficul poate varia treptat. Grafic: `grafice/ex2_e.png`.
