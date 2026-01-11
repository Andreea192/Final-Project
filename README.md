# Final-Project
Proiectul consta intr-un animal virtual care interactioneaza cu utilizatorul prin senzori, LED-uri, buzzer si LCD. Animalul are mai multe stari, precum fericit, flamand, obosit sau trist.

Hranirea se realizeaza prin touch sensor sau buton, iar LCD-ul afiseaza starea curenta a animalului si mesaje interactive (ex.: "Yum!", "Mi-e foame"). LED-urile si buzzer-ul ofera feedback vizual si sonor, astfel incat interactiunea sa fie mai realista si distractiva.

Componente: un Arduino Uno, un LCD 16x2, un touch sensor TTP223 sau buton, LED-uri cu rezistente de 220Ω, un buzzer, un senzor de temperatura, un senzor de lumina, fire de conexiune si breadboard pentru montaj.

Nu am niciun tutorial pe care sa-l urmaresc

a.Include toate componentele care creeaza comportamentul animalului virtual: Arduino Uno, senzori (touch, temperatura, lumina), LED-uri, buzzer, LCD si interactiunile utilizatorului (buton sau touch).

b.Inteligenta se afla pe Arduino, care decide starea animalului (fericit, flamand, obosit etc.) pe baza intrarilor de la senzori si a timpului.

c.Cea mai dificila problema este coordonarea mai multor senzori si stari astfel incat animalul sa reactioneze realist si consistent. De exemplu, combinarea informatiilor de la touch, temperatura si lumina pentru a determina daca animalul este flamand, obosit sau fericit, si apoi transmiterea feedback-ului corect prin LED-uri, buzzer si LCD.

d.Demo-ul minim este:
Un senzor touch sau buton pentru a hrani animalul
LED si LCD care arata starea animalului
Buzzer 
Animalul trebuie sa reactioneze corect (de exemplu: hranire → stare fericita)

e.Proiectul nu este doar un tutorial pentru ca este un sistem complet interactiv cu logica pe stari, care combina mai multi senzori, iesiri si comportamente bazate pe timp. 

f. Nu, nu am nevoie:)
