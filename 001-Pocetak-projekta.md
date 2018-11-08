# Izrada scene i kontrola

Pocetak izrade grube scene sa grubim kontrolama, sve podlozno izmeni.<br>
Obezbedjene funkcije za generisanje stepenica, potrebno je jos dorada na funkciji.<br>
Kretanje podeseno po 2 ose nakon kolizije potrebna implementacija i trece ose.<br>Rotacija kamere pomocu misa
u veoma primitivnoj fazi.<br>Podesen GL_CULL_FACE koji ce morati da ostane ukljucen zbog portala.<br>Implementacija
portala ce biti odlozena do kasnije faze projekta radi boljeg izucavanja same mehanike portala.

### Trenutni problemi:
* Kamera ima dosta problema
  * Kamera prati mis koji je <br>
    problematican jer napusta prozor
  * Vertikalna rotacija ne radi kako <br>
    treba zbog tangensa, potrebno <br>
    ograniciti vertialni pogled
* Portali:
  * Komplikovaniji za implementaciju <br>
    nego na prvi pogled
  * Zahtevaju vise znanja iz renderovanja <br>
    same scene kao i znanje rada sa stencil buffer-om
 