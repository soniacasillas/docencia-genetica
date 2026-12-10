# Docència de Unitat de Genètica en Paraules Clau

Aplicació web (un sol fitxer, `index.html`, sense dependències) que llegeix una taula d'assignatures amb les hores de docència, assigna cada assignatura a una o més disciplines i dibuixa un núvol de paraules ponderat per les hores totals de cada disciplina.

## Ús

1. Obre la pàgina (GitHub Pages o `index.html` en local).
2. Carrega un `.xlsx`, `.csv` o `.tsv`, o enganxa la taula copiada d'Excel (codi, nom, hores). Les columnes es detecten automàticament, amb capçalera o sense.
3. Revisa la taula «Assignatura → disciplina». Pots editar la disciplina; per repartir les hores, escriu `Genòmica; Bioinformàtica` (a parts iguals) o `Genòmica:70; Bioinformàtica:30`. Les correccions es guarden al navegador.
4. Copia les taules (TSV) o descarrega el núvol en SVG o PNG.

## Criteris

- Els noms es normalitzen: s'elimina l'asterisc final i el text final entre parèntesis, i s'agrupen sense distingir majúscules.
- Cada assignatura s'identifica pel **codi**: les files repetides d'un mateix codi se sumen, i codis diferents amb el mateix nom (grups o graus diferents) compten com a assignatures diferents.
- Hores per disciplina = suma de les hores de totes les assignatures que hi pertanyen. Una assignatura amb dues disciplines reparteix les hores (50 % a cadascuna), no les compta dues vegades.
- Les activitats transversals (TFG/TFM, pràctiques externes, laboratoris integrats) no surten al núvol per defecte; es poden incloure amb una casella.
- Mida de la paraula: l'àrea és proporcional a les hores (opcionalment, l'alçada).
- To del color: l'àrea temàtica — Genètica (Genètica, Genètica molecular, Biologia molecular, Temes de ciència actual); Genòmica i evolució (Genòmica, Genètica de poblacions, Evolució, Biologia del desenvolupament); Bioinformàtica i dades (Ciència de dades, Bioestadística, Bioinformàtica, Tècniques instrumentals); Mutagènesi i salut (Genètica del càncer, Genètica mèdica, Mutagènesi, Una Sola Salut, Farmacologia); Altres àrees (la resta).
- Intensitat del color: nombre d'assignatures (codis diferents) que alimenten la disciplina; més intens, més assignatures.

Les dades d'exemple incloses corresponen a `assignatures_GT.xlsx`.
