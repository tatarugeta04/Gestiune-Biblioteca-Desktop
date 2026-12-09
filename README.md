\# Gestionarea unei biblioteci — aplicație desktop



\## 1. Descrierea proiectului



Proiectul „Gestionarea unei biblioteci” urmărește proiectarea interfeței grafice a unei aplicații desktop destinate evidenței fondului de carte și gestionării împrumuturilor și retururilor. Interfața este proiectată în Figma, iar documentația tehnică și diagramele descriu funcționalitățile și arhitectura modulară a aplicației.



\## 2. Scopul aplicației



Scopul aplicației este de a facilita organizarea cărților dintr-o bibliotecă, identificarea rapidă a titlurilor și evidența cărților împrumutate și returnate.



\## 3. Funcționalități principale



\- Vizualizarea catalogului de cărți.

\- Căutarea și filtrarea cărților după titlu, autor și disponibilitate.

\- Înregistrarea unei cărți noi.

\- Înregistrarea împrumuturilor.

\- Înregistrarea retururilor.

\- Consultarea informațiilor despre disponibilitatea cărților.



\## 4. Structura repository-ului



\- `docs/` — documentația tehnică a proiectului.

\- `diagrams/` — diagramele UML și schema arhitecturii modulare.

\- `prototype/` — exporturile interfețelor realizate în Figma.

\- `README.md` — prezentarea generală a proiectului.



\## 5. Diagrama UML — cazuri de utilizare



Diagrama UML prezintă interacțiunea bibliotecarului și a cititorului cu sistemul. Principalele cazuri de utilizare sunt vizualizarea catalogului, căutarea și filtrarea cărților, adăugarea cărților, gestionarea împrumuturilor și înregistrarea retururilor.



Fișier: \[Diagrama UML — Use Case](diagrams/uml-use-case.png)



\## 6. Arhitectura modulară



Aplicația este organizată conceptual în trei straturi:



1\. \*\*Interfața grafică (UI)\*\* — permite utilizatorului să vizualizeze catalogul și să utilizeze formularele pentru gestionarea cărților și împrumuturilor.

2\. \*\*Logica aplicației\*\* — gestionează operațiile asupra cărților, verifică disponibilitatea și procesează împrumuturile și retururile.

3\. \*\*Stratul de date\*\* — este destinat păstrării informațiilor despre cărți, cititori și împrumuturi.



Separarea acestor straturi facilitează organizarea și întreținerea aplicației.



Fișier: \[Arhitectura modulară](diagrams/arhitectura-modulara.png)



\## 7. Prototipul interactiv Figma



Prototipul este destinat unei aplicații desktop și conține următoarele ecrane:



1\. Catalogul principal al cărților, cu zonă de căutare și filtrare.

2\. Formularul pentru înregistrarea unei cărți noi.

3\. Fereastra pentru înregistrarea unui împrumut sau retur.



\*\*Link către prototipul Figma:\*\* https://www.figma.com/design/p2JkWqhpSpQIOGMpCVo5eO/Untitled?node-id=0-1\&t=KbV1oiZBBsFjPXjj-1



\## 8. Controlul versiunilor



Proiectul utilizează Git pentru controlul versiunilor și GitHub pentru găzduirea repository-ului. Ramura principală este `main`, iar ramura `adaugare-prototip-diagrame` este destinată adăugării diagramelor și documentației aferente. Integrarea modificărilor se realizează prin Pull Request.



\## 9. Instrumente utilizate



\- Figma — proiectarea interfeței și prototiparea interactivă.

\- Git — gestionarea versiunilor.

\- GitHub — găzduirea proiectului și colaborarea prin Pull Request.

\- UML — reprezentarea cazurilor de utilizare și documentarea arhitecturii.



\## 10. Autor



\- Nume și prenume: Tataru Georgeta

\- Grupa: P-2521

\- Instituția: Centrul de Excelență în Informatică și Tehnologii Informaționale

\- Anul: 2026

