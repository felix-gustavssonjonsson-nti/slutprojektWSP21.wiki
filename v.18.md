Komplettering inför vecka 18. 

Har kompletterat mera, bland annat försökt lägga till ett before block för att säkra routes. 
Dock fick jag inte ihop det och la istället in if satser inom artikel routes där användarens session user_id kollas och jämförs med artikelns författare innan funktionen till att uppdatera eller ta bort den. 

Att if satser skulle vara bättre än before-block tror jag ej, men när before-blocken ej fungerar finns inte mycket andra val. 
Nu borde iallafall endast författaren kunna nå edit och delete på deras egna artiklar.