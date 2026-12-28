# Gestiunea-stocurilor-de-electronica
<img width="678" height="1002" alt="image" src="https://github.com/user-attachments/assets/b6e98b10-4b3d-43d5-a077-814558abf684" />

Linkul la Figma: https://www.figma.com/design/p4wsbPs5ysxw4vOAk4yaMm/Untitled?node-id=1
87&t=qM1LvzHmcYCmUi1G-1

### **Descrierea arhitecturii aplicației**

Aplicația de gestionare electronică a stocurilor este organizată pe baza unei arhitecturi cu trei componente principale: **gestionarul, sistemul și baza de date**. Aceste componente colaborează pentru a asigura evidența electronică a produselor, înregistrarea recepțiilor de marfă și actualizarea stocurilor.

**1. Gestionarul**

Gestionarul este persoana care utilizează aplicația și efectuează operațiile de gestionare a stocurilor. Acesta poate:

- Filtra produsele după categorie;
- Vizualiza lista produselor;
- Adăuga produse noi;
- Înregistra recepțiile de marfă;
- Verifica stocurile actualizate.

**2. Sistemul (Logica aplicației)**

Sistemul preia comenzile gestionarului, prelucrează informațiile și asigură comunicarea cu baza de date. Acesta transmite solicitări pentru obținerea, salvarea și actualizarea informațiilor despre produse și stocuri.

**3. Baza de date**

Baza de date stochează toate informațiile necesare funcționării aplicației, precum datele despre produse și cantitățile disponibile în stoc. Aceasta permite păstrarea, consultarea și actualizarea informațiilor.

**Modul de funcționare**

Gestionarul poate solicita afișarea produselor în funcție de categorie. Sistemul transmite cererea către baza de date, primește lista produselor și o afișează sub formă de tabel.

Pentru adăugarea unui produs nou, gestionarul introduce informațiile necesare, iar sistemul le transmite către baza de date pentru salvare. După confirmare, produsul este afișat ca fiind adăugat.

De asemenea, la recepția mărfii, gestionarul înregistrează produsele primite. Sistemul transmite solicitarea de actualizare a stocului către baza de date, iar după modificarea cantităților, noul stoc este afișat în aplicație.

Registrul riscurilor
<img width="1142" height="566" alt="image" src="https://github.com/user-attachments/assets/0e66237e-b82a-43f1-97b5-ae38e938ae29" />
