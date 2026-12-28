# Rezervare-Turism-Desktop

Prototip interactiv în Figma pentru aplicația desktop **„Rezervarea pachetelor turistice”**, conceput pentru fluxul de căutare a cazării, selectare a perioadei și confirmare a rezervării[cite: 3].

## Link Figma
- Prototip interactiv: `https://www.figma.com/design/ARCtSXHPcEwMFmVrthEnWL/Untitled?node-id=0-1&t=MYTeTkjR6LJO4MDS-1`

## Specificații funcționale
- **Ecranul `Principala` (Catalog și filtre):** căutare după destinație (`Unde?...`), dată (`Când?...`) și număr de persoane (`Câți?...`), hartă/previzualizare, filtre laterale (Hotel, Apartament, Parcare, Piscină, 4 stele, WiFi Gratis, Parcare privată, Balcon, Aer condiționat, Parc, Zonă pentru copii, Cu animale) și carduri de oferte (ex. *Brașov Retreat*, *Romaly apartament*, *Hotel decebal*) cu butonul **Select data**[cite: 3].
- **Ecranul `Bronare` (Selecție dată / Calendar):** afișarea detaliilor ofertei selectate, calendar interactiv (februarie 2027) cu marcaj pentru zilele ocupate (`- bronat`), selecția intervalului (ex. 13–14 februarie) și acțiunea **Plătește bronzează**[cite: 3].
- **Ecranul `Confirmare` (Date client și plată):** câmpuri pentru *Numar card*, *Data expirari*, *Cod de securitate*, *Nume Prenume*, *Numarul de telefon*, rezumatul perioadei și butonul **Confirmare**[cite: 3].
- **Ecranul `Frame 1` (Confirmare):** afișarea stării **Confirmat cu succes** și tranziții de navigare înapoi către flux[cite: 3].

## Structura WBS
1. **1.0 Analiză și cerințe** — chestionar operatori, definirea fluxului (căutare, calendar, rezervare, confirmare).
2. **2.0 Design UI/UX (Figma)** — frame-urile `Principala`, `Adauga`, `Imprumut return`, `Frame 1` și tranzițiile interactive (`Flow 1`)[cite: 3].
3. **3.0 Documentație și export** — specificații tehnice în `docs/`, export PNG/PDF în `figma/`.
4. **4.0 Controlul versiunilor** — structura repository-ului, commit-uri succesive și `README.md`.

## Capturi de ecran
![Flow 1 - Rezervare-Turism-Desktop](figma/flow-1.png)(Captură de ecran 2026-12-28 131903.png)

## Structura repository-ului
- `docs/` — documentația tehnică
- `figma/` — exporturile PNG/PDF din Figma
- `README.md` — prezentarea proiectului
