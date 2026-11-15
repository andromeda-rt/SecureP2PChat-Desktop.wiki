DOCUMENTATIE TEHNICA: SecureP2P (Android & Desktop)
1. Arhitectura Generala si Fluxul de Retea (Tor v3 + TLS 1.3 + Relay)
Ambele aplicatii folosesc un model Zero-Knowledge Relay. Niciun mesaj sau fisier nu este stocat in clar pe serverul de releu (signaling_server.py).
•
Anonimitate (Tor v3): Toate conexiunile catre serverul .onion sunt rutate prin SOCKS5 proxy (Orbot pe Android, Tor pe Windows) printr-un circuit Tor de 3 noduri.
•
Transport Securizat (TLS 1.3): Peste circuitul Tor exista un tunel TLS 1.3.
•
Semnalizare Asinchrona (JSON Lines + Ed25519): Clientii folosesc comenzi de tip register, relay_send, relay_poll si relay_ack. Fiecare comanda este semnata digital cu cheia Ed25519 a dispozitivului pentru a preveni falsificarea.
2. Derivarea Cheilor si Stocarea Locala (Argon2id & Vault)
Atat pe Android, cat si pe Desktop, datele locale nu sunt niciodata la vedere:
•
Parola si Argon2id: La prima pornire, parola utilizatorului este procesata prin Argon2id (t=3, m=64MB, p=4) impreuna cu un salt random pentru a genera Master Key (32 bytes).
•
Criptarea Bazei de Date: Toate contactele, mesajele si starile de criptare sunt stocate intr-o baza de date SQLite criptata cu Master Key.
•
Seiful de Fisiere (.vault): Pozele, fisierele si inregistrarile audio primite sunt salvate pe disc in format criptat .vault. La vizualizare sau redare audio, aplicatia decripteaza fisierul intr-un director temporar securizat (temp/) si il sterge la inchidere.
•
Zeroizarea Memoriei (RAM Wiping): Imediat ce o cheie unica de mesaj a fost folosita pentru criptare/decriptare, RAM-ul alocat este suprascris prin fill(0) / zero-fill.
3. Protocolul de Mesagerie 1:1 (FS2 - Forward Secrecy v2)
Comunicarea directa intre doua dispozitive (Android ── Windows) foloseste un ratchet simetric numit FS2:
1.
Handshake-ul HELLO: Dispozitivele fac un schimb de chei asimetrice X25519 semnate Ed25519.
2.
Derivarea SessionKey: Prin ECDH si HKDF-SHA256, ambele capete obtin aceeasi SessionKey de 32 de octeti (fara ca aceasta sa circule vreodata pe retea).
3.
Lanturi Separate (Chain Keys): Din SessionKey, directiile A→B si B→A folosesc lanturi distincte (send_ck si recv_ck).
4.
Ratchet per Mesaj: La fiecare mesaj trimis, lantul avanseaza prin HKDF-SHA256, generand o MessageKey unica si un nou ChainKey.
5.
Plic SPC2 AEAD: Mesajul este criptat cu XChaCha20-Poly1305 (Nonce de 24 octeți + Tag 128-bit + AAD context binding care leaga antetul de ID-urile partenerilor).
6.
Anti-Replay si Skip Window: Fereastra de skip permite acceptarea mesajelor sosite in alta ordinea (pana la 1024 de mesaje in TreeMap/dict), respingand pachetele duplicate sau vechi.


4. Criptografia in Grupuri (Secret de Epoca & GSK1)
Grupurile permit comunicarea securizata intre mai multi utilizatori (de exemplu, 1 utilizator Android si 2 utilizatori Windows):
•
Secretul de Epoca (Epoch Secret): Creatorul grupului genereaza un secret aleator de 32 de octeti (epoch_secret) si il trimite individual fiecarui membru prin canalul criptat FS2 1:1.
•
Lanturi GSK1 (Group Sender Key 1): Din epoch_secret, fiecare membru isi deriva propriul lant de mesaje per expeditor. Astfel, fiecare utilizator trimite mesaje folosind chei unice derivate din secretul epocii curent.
•
Rotatia Epocii (PCS): Cand un membru nou se alatura sau cineva paraseste grupul, creatorul genereaza un nou epoch_secret si incrementeaza epoca (Epoch = Epoch + 1), asigurand ca noii membri nu pot citi mesajele trecute, iar cei plecati nu le pot citi pe cele viitoare.


5. Transferul de Fisiere, Imagini si Mesaje Vocale (Voice)
Atat in chat-ul 1:1, cat si in grupuri, transferul media este unificat:
•
Fragmentare (64 KiB Chunks): Fisierele (poze, audio WAV/M4A, documente) sunt citite de pe disc si impartite in bucati de maxim 64 KiB.
•
Secventa de Transmisie:
◦
FILE_START: Transmite ID-ul unic al transferului (16B), numele fisierului, dimensiunea totala si numarul total de bucati.
◦
FILE_CHUNK: Transmite fiecare bucata numerotata, criptata individual.
◦
FILE_END: Semnaleaza finalizarea. Destinatarul verifica dimensiunea, reasambleaza fisierul, il salveaza in seiful local .vault si afiseaza bula vizuala in interfata ( previzualizare imagine sau player audio Redă audio).




6. Sincronizarea si Buffering-ul Asincron (PendingRelayInbox)
Un aspect critic al ambelor aplicatii este rezolvarea problemelor de retea:
•
Daca un mesaj sau o cheie de grup sosește de la un contact cu care nu s-a finalizat inca handshaken-ul HELLO, aplicatia (atat pe Android, cat si pe Windows) nu pierde mesajul.
•
Il memoreaza automat in PendingRelayInbox / _pending_relay_inbox, declanseaza instantaneu un pachet HELLO catre expeditor, iar imediat ce canalul securizat este stabilit, reia automat pachetele din coada si le decripteaza cu succes.
