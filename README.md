Site web modern și responsive, dezvoltat pentru agenția imobiliară fictivă Casa Perfectă. Proiectul a fost realizat utilizând HTML5, CSS3, Bootstrap 5.3 și JavaScript vanilla, fără framework-uri suplimentare sau procese de build. Aplicația poate fi rulată direct în browser, fără instalarea unor dependențe externe.

1. Structura proiectului
casa-perfecta/
├── index.html             → Pagina principală
├── listings.html          → Anunțuri imobiliare (filtrare, sortare, paginare)
├── about.html             → Despre noi (echipă, istoric, statistici animate)
├── gallery.html           → Galerie proprietăți (filtrare + lightbox)
├── evaluation.html        → Evaluare proprietate + calculator credit ipotecar
├── contact.html           → Contact (formular validat + hartă)
├── favicon.ico
├── README.md
├── css/
│   └── style.css          → Stiluri personalizate
├── js/
│   ├── main.js            → Funcționalități generale ale site-ului
│   ├── validation.js      → Validarea formularelor
│   ├── listings.js        → Filtrare, sortare și paginare anunțuri
│   └── calculator.js      → Calculator credit și evaluare proprietate
└── img/
    ├── logo.png
    ├── hero/
    ├── properties/
    ├── gallery/
    └── team/

Toate cele 6 pagini sunt funcționale și pot fi accesate imediat după deschiderea proiectului. Imaginile utilizate sunt de tip placeholder și pot fi înlocuite cu fotografii reale, păstrând aceeași denumire a fișierelor pentru a evita modificările suplimentare în cod.

2. Înlocuirea imaginilor

Pentru personalizarea site-ului, este suficient să înlocuiești imaginile existente cu altele noi, păstrând numele fișierelor.

Fișier	Conținut recomandat	Dimensiune
img/logo.png	Logo agenție	240×240 px
img/hero/hero-home.jpg	Imagine principală	1600×1000 px
img/properties/property-1.jpg – property-12.jpg	Proprietăți imobiliare	800×600 px
img/gallery/gallery-*.jpg	Imagini galerie	800×800 px
img/team/team-group.jpg	Echipă agenție	1200×900 px
img/team/team-1.jpg – team-4.jpg	Membrii echipei	500×600 px
img/team/client-1.jpg – client-3.jpg	Clienți și testimoniale	200×200 px

Se recomandă optimizarea imaginilor înainte de publicare pentru a îmbunătăți viteza de încărcare a site-ului.

3. Publicarea site-ului

Deoarece proiectul este complet static și nu utilizează baze de date sau server backend, acesta poate fi publicat cu ușurință pe:

GitHub Pages
Netlify
Vercel
Hosting clasic (cPanel / FTP)

Este suficientă încărcarea tuturor fișierelor proiectului pe platforma aleasă.

4. Tehnologii utilizate
HTML5
CSS3
Bootstrap 5.3
Bootstrap Icons
Google Fonts
JavaScript (Vanilla JS)

Toate bibliotecile externe sunt încărcate prin CDN și nu necesită instalare locală.

5. Funcționalități implementate
Funcționalitate	Fișier	Pagină
Validare formulare	validation.js	contact.html, evaluation.html
Meniu responsive	main.js	toate paginile
Slider testimoniale	main.js	index.html
Smooth Scroll	main.js	toate paginile
Buton Back to Top	main.js	toate paginile
Filtrare anunțuri	listings.js	listings.html
Sortare și paginare	listings.js	listings.html
Galerie cu Lightbox	main.js	gallery.html
Calculator credit ipotecar	calculator.js	evaluation.html
Evaluare proprietate	calculator.js	evaluation.html
Counter animat	main.js	index.html, about.html
6. Personalizare

Proiectul poate fi personalizat rapid prin modificarea:

culorilor și fonturilor din fișierul style.css;
informațiilor de contact;
imaginilor și logo-ului;
ofertelor imobiliare;
coordonatelor și adresei afișate pe hartă.
7. Testare

Site-ul a fost testat pe diferite rezoluții pentru a verifica afișarea corectă pe dispozitive mobile, tablete și desktop. Au fost verificate formularele, meniul de navigare, galeria de imagini, calculatorul de credit, filtrarea anunțurilor și toate elementele interactive.

De asemenea, au fost aplicate optimizări SEO prin utilizarea de titluri și descrieri unice pentru fiecare pagină, organizarea corectă a heading-urilor, adăugarea atributelor alt pentru imagini și verificarea linkurilor interne.