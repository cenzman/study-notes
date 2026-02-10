Tyto rozšířené zápisky propojují abstraktní teorii s praktickými výpočetními postupy. Jsou navrženy tak, aby vás provedly logickou strukturou předmětu a připravily vás na typické otázky u zkoušky (definice, věty, důkazové myšlenky).

---

### I. Základy lineárních prostorů: Od axiomů k dimensi

**1. Lineární prostor (L) a těleso ($\mathbb{F}$)**
Lineární prostor není jen "množina šipek". Je to jakákoli množina (funkce, polynomy, matice), kde funguje sčítání a škálování.
*   **Axiomy:** Musí jich platit 8. Nejdůležitější pro intuici jsou **existence nulového vektoru** ($\vec{o}$), **existence opačného vektoru** ($-\vec{x}$) a **distributivita**.
*   **Důležité:** Vektor v abstraktním smyslu **nemá** velikost ani směr, dokud v prostoru nedefinujeme skalární součin.

**2. Lineární závislost a nezávislost**
*   **Lineární kombinace:** Vektor $\vec{v} = a_1\vec{x}_1 + \dots + a_n\vec{x}_n$. Pokud jsou všechna $a_i=0$, je kombinace **triviální** (vždy dává $\vec{o}$).
*   **Nezávislost:** Seznam vektorů je nezávislý, pokud nulový vektor **nelze** vyrobit jinak než triviální kombinací. Pokud existuje jakákoli jiná (netriviální) cesta k nule, jsou vektory závislé (jeden z nich je "zbytečný").
*   **Lineární obal ($\text{span}$):** Množina všech "dosažitelných" bodů pomocí lineárních kombinací.

**3. Báze a souřadnice**
*   **Báze:** Nejmenší možná množina generátorů. Musí být nezávislá (žádný vektor nepřebývá) a generovat celý prostor (vše je dosažitelné).
*   **Dimenze ($\dim$):** Počet prvků báze. Klíčová vlastnost: v prostoru dimenze $n$ je každých $n+1$ vektorů lineárně závislých.
*   **Souřadnice ($\text{coord}_B$):** Jakmile zvolíme bázi $B$, můžeme s jakýmkoli abstraktním vektorem pracovat jako se sloupcem čísel v $\mathbb{R}^n$. Výpočet souřadnic je sám o sobě **isomorfismus** (zobrazení 1:1, které nic nepokazí).

---

### II. Lineární zobrazení a matice: Jazyk transformací

**1. Princip zobrazení**
Zobrazení $f: L_1 \to L_2$ je lineární, pokud "ctí sčítání a násobení".
*   **Princip superpozice:** $f(\sum a_i \vec{x}_i) = \sum a_i f(\vec{x}_i)$. To znamená, že lineární zobrazení je **plně určeno tím, co udělá s bázovými vektory**.

**2. Klíčové podprostory zobrazení**
*   **Jádro ($\ker f$):** Podprostor vzorů, které "umřou" (zobrazí se na nulu). Velikost jádra (**defekt**) měří ztrátu informací.
*   **Obraz ($\text{im } f$):** Podprostor všech dosažených hodnot. Jeho dimenze je **hodnost** ($\text{rank}$).
*   **Věta o dimensi:** $\dim(L_1) = \text{def}(f) + \text{rank}(f)$. (Vstupní dimenze se rozdělí na to, co se vynuluje, a na to, co přežije do obrazu).

**3. Matice zobrazení ($\mathbf{A}_f$)**
Matici zobrazení sestrojíme tak, že do sloupců zapíšeme **souřadnice obrazů bázových vektorů**.
*   **Skládání zobrazení:** Odpovídá násobení matic.
*   **Změna báze:** Pokud změníme bázi, matice zobrazení se změní na **podobnou matici** ($\mathbf{B} = \mathbf{T}^{-1}\mathbf{A}\mathbf{T}$). Podobné matice mají stejné vlastnosti (determinant, vlastní čísla).

---

### III. Algoritmy a determinanty: Řešení systémů

**1. Gaussova eliminační metoda (GEM)**
Základní nástroj lineární algebry. Pomocí ekvivalentních řádkových úprav (prohození, násobek, přičtení) převedeme matici na **horní blokový tvar**.
*   **Hodnost matice:** Počet nenulových řádků (pivotů) po ukončení GEM.
*   **Inverzní matice:** Počítáme pomocí schématu $(\mathbf{A} \mid \mathbf{E}) \sim (\mathbf{E} \mid \mathbf{A}^{-1})$.

**2. Soustavy $A\mathbf{x} = \mathbf{b}$**
*   **Frobeniova věta:** Řešení existuje $\iff \text{rank}(A) = \text{rank}(A \mid \mathbf{b})$.
*   **Struktura řešení:** Obecné řešení = jedno konkrétní (**partikulární**) řešení + jakékoli řešení homogenní soustavy (jádro matice). Geometricky jde o posunutý podprostor (přímku/rovinu, která neprochází počátkem).

**3. Determinant ($\det$)**
*   **Výpočet:** Pro $3 \times 3$ Sarrusovo pravidlo, pro větší matice **Laplaceův rozvoj** nebo pomocí **GEM** (determinant horní trojúhelníkové matice je součin prvků na diagonále).
*   **Vlastnosti:** Prohození řádků mění znaménko, vynásobení řádku skalárem vynásobí $\det$. Přičtení násobku jiného řádku $\det$ **nemění**.

---

### IV. Spektrální teorie: Vlastní čísla a rozklady

**1. Vlastní čísla ($\lambda$) a vektory ($\vec{x}$)**
Hledáme směry, které zobrazení pouze "natahuje" ($f(\vec{x}) = \lambda \vec{x}$).
*   **Charakteristický polynom:** Kořeny rovnice $\det(\mathbf{A} - \lambda \mathbf{E}) = 0$.
*   **Diagonalizovatelnost:** Matice je diagonalizovatelná, pokud má dostatek lineárně nezávislých vlastních vektorů (geometrická násobnost = algebraická násobnost).

**2. Pokročilé tvary**
*   **Jordanův kanonický tvar:** Pokud matice není diagonalizovatelná, lze ji převést na Jordanův tvar (diagonála s jedničkami nad ní).
*   **SVD rozklad:** Rozklad $\mathbf{M} = \mathbf{U}\mathbf{S}\mathbf{V}^T$. Nejmocnější nástroj moderní lineární algebry (použití: komprese obrazu, statistika, vyhledávání).

---

### V. Ortogonalita a Geometrie: Metrické výpočty

**1. Skalární součin $\langle \vec{x} \mid \vec{y} \rangle$**
Zavádí koncepty jako délka ($\|\vec{x}\| = \sqrt{\langle \vec{x} \mid \vec{x} \rangle}$) a úhel ($\cos \phi = \frac{\langle \vec{x} \mid \vec{y} \rangle}{\|\vec{x}\| \|\vec{y}\|}$).
*   **Kolmost (Ortogonalita):** $\langle \vec{x} \mid \vec{y} \rangle = 0$.
*   **Gram-Schmidtova ortogonalizace:** Algoritmus pro "narovnání" báze tak, aby vektory byly na sebe kolmé a měly délku 1.

**2. Ortogonální projekce a nejmenší čtverce**
*   **Projekce:** Najde v podprostoru $W$ vektor $\vec{x}_W$, který je nejblíže vektoru $\vec{x}$.
*   **Metoda nejmenších čtverců:** Řešení soustavy, která nemá řešení, nalezením takového $\mathbf{\hat{x}}$, které minimalizuje chybu $\|A\mathbf{\hat{x}} - \mathbf{b}\|$. Používá se pro prokládání přímek daty (lineární regrese).

**3. Afinní geometrie**
Studuje vzájemnou polohu objektů (bodů, přímek, rovin).
*   **Vzdálenost:** Počítá se jako velikost **ortogonální rejekce** (kolmice) od jednoho prostoru k druhému.
*   **Vektorový součin ($\mathbb{R}^3$):** Výsledkem je vektor kolmý k oběma zadaným, jehož délka odpovídá obsahu rovnoběžníku.

---

### Strategie pro úspěšné studium
1.  **Pochopte souvislosti:** Když slyšíte "regulární matice", hned si vybavte: $\det \neq 0$, hodnost je plná, jádro je nulové, zobrazení je isomorfismus.
2.  **Geometrická intuice:** Představujte si lineární zobrazení jako deformaci prostoru (rotace, natažení, zploštění).
3.  **Důkazy:** U zkoušky se často ptají na důkaz Věty o dimensi nebo vlastnosti ortogonální projekce. Zaměřte se na myšlenky (např. v Gram-Schmidtovi jde o postupné odčítání kolmých průmětů).
