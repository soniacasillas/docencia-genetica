# Docència de Unitat de Genètica en Paraules Clau

Aplicació web (un sol fitxer, `index.html`, sense dependències) que llegeix una taula d'assignatures amb les hores de docència, assigna cada assignatura a una o més disciplines i dibuixa un núvol de paraules ponderat per les hores totals de cada disciplina.

## Ús

1. Obre la pàgina (GitHub Pages o `index.html` en local).
2. Carrega un `.xlsx`, `.csv` o `.tsv`, o enganxa la taula copiada d'Excel (codi, nom, hores). Les columnes es detecten automàticament, amb capçalera o sense.
3. Revisa la taula «Assignatura → disciplina». Pots editar la disciplina; per repartir les hores, escriu `Genòmica; Bioinformàtica` (a parts iguals) o `Genòmica:70; Bioinformàtica:30`. Les correccions es guarden al navegador.
4. Copia les taules (TSV) o descarrega el núvol en SVG o PNG.

## Criteris

- Els noms es normalitzen: s'elimina l'asterisc final i el text final entre parèntesis, i s'agrupen sense distingir majúscules.
- Hores per disciplina = suma de les hores de totes les assignatures que hi pertanyen.
- Les activitats transversals (TFG/TFM, pràctiques externes, laboratoris integrats, Temes de ciència actual) no surten al núvol per defecte; es poden incloure amb una casella.
- Per defecte l'àrea de cada paraula és proporcional a les hores (opcionalment, l'alçada).

Les dades d'exemple incloses corresponen a `assignatures_GT.xlsx`.
