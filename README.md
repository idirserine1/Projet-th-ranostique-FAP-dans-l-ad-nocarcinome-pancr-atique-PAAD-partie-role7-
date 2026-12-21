# Rôle 7 : Candidats, IC50 et docking (FAP dans l'adénocarcinome pancréatique)

**Auteure :** [ton nom], rôle 7 (candidats, IC50/pIC50, docking, vertex Tractability)
**Projet :** FAP (fibroblast activation protein α) est-elle une cible théranostique pertinente dans l'adénocarcinome pancréatique (PAAD) ?

## Contenu du dépôt
- `ligands/` : SMILES (`.smi`), structures 3D (`.pdb`) et fichiers PDBQT des 4 composés. `uamc1110.pdb` et `talabostat.pdb` de 0 octet (versions anciennes) sont conservés comme trace de l'échec de `--gen3d` sous Open Babel 3.1.1.
- `docking/` : fichiers de configuration `conf_*.txt`, logs Vina `*_log.txt`, poses `*_out.pdbqt`.
- `images/` : captures Chimera et capture de l'erreur Vina pour le talabostat.
- `tableaux/` : IC50 (ChEMBL), préparation des ligands, tableau de l'étape E (score et pIC50).

## Candidats
| Composé | ID ChEMBL | IC50 (nM) | pIC50 | Puissant (seuil 7) |
|---|---|---|---|---|
| UAMC-1110 | CHEMBL3233842 | 3,3 | 8,48 | Oui |
| Talabostat | CHEMBL67279 | 70 | 7,15 | Oui |
| Linagliptine | CHEMBL237500 | 370 | 6,43 | Non (limite : 3 valeurs sur 5 ≥ 7 selon l'essai) |
| Sitagliptine (témoin négatif) | CHEMBL1422 | > 100 000 | < 4 | Non |

Source : document ChEMBL CHEMBL3616424 (essais « FAP (unknown origin) »). pIC50 = −log10(IC50 en mol/L).

## Protocole de docking (identique au rôle 6)
- AutoDock Vina 1.2.7 ; récepteur rigide issu de PDB 6Y0F (FAP humaine + linagliptine, chaîne A)
- Boîte : centre X = 41,99, Y = −72,89, Z = 85,15 ; taille 22 × 20 × 22 Å
- exhaustiveness 8, num_modes 9, seed 12345
- Seuls `ligand` et `out` changent d'un composé à l'autre
- PDBQT produits avec Open Babel [version à préciser, demandée au rôle 6] ; amines laissées neutres
- Commande : `vina\vina.exe --config conf_<nom>.txt > <nom>_log.txt`

## Résultats (score de la pose 1, kcal/mol)
| Composé | Score | Log |
|---|---|---|
| Linagliptine cristal (référence, rôle 6) | −10,05 | `reference_log.txt` |
| Linagliptine (générée par Open Babel) | −10,17 | `linagliptine_log.txt` |
| Sitagliptine (témoin négatif) | −9,731 | `sitagliptine_log.txt` |
| UAMC-1110 | −9,341 | `uamc1110_log.txt` |
| Talabostat | non docké | `talabostat_log.txt` (en-tête seul) ; erreur Vina : *PDBQT parsing error: Atom type B is not a valid AutoDock type* |

La référence redonne −10,05, valeur du log du rôle 6 : le dossier reproduit le protocole.

**Lecture (qualitative ; 4 composés, aucune corrélation statistique) :**
- Ordre des pIC50 : UAMC-1110 > talabostat > linagliptine > sitagliptine.
- Ordre des scores (du meilleur au moins bon) : linagliptine (−10,17) > sitagliptine (−9,731) > UAMC-1110 (−9,341) ; talabostat non docké.
- Les deux ordres ne concordent pas : le composé le plus puissant (UAMC-1110) a le score le moins bon, et le témoin négatif (sitagliptine) a un meilleur score qu'UAMC-1110.
- Les écarts entre scores sont faibles (moins de 1 kcal/mol), donc Vina ne sépare pas ici les composés actifs du composé inactif.
- Interprétation : le nitrile d'UAMC-1110 agit de façon quasi covalente, ce que Vina ne modélise pas, et le score est comparé à la linagliptine, ligand du cristal de 6Y0F.
- Interactions clés (rôle 5) retrouvées dans la pose 1 : [à compléter avec Chimera].

## Limites
- Le score n'est pas une IC50 : pas d'entropie complète, pas de covalence, pas d'effets cellulaires.
- Le nitrile d'UAMC-1110 et l'acide boronique du talabostat agissent de façon covalente ou quasi covalente : non modélisé par Vina.
- Talabostat non docké : le bore n'est pas un type d'atome valide pour Vina 1.2.7. Aucun remplacement du bore n'a été fait pour contourner l'erreur.
- Récepteur rigide ; un seul seed ; redocking du rôle 6 à 1,88 Å (marge faible sous le seuil de 2 Å).
- Deux conformations de linagliptine (cristal et Open Babel) donnent des scores différents (−10,05 et −10,17).
- Le TORSDOF d'UAMC-1110 compte la liaison du nitrile, ce qui ajoute une rotation sans effet sur la pose.
- Essais ChEMBL surtout « unknown origin » ; le statut de la linagliptine dépend de l'essai.

## Outils d'IA
Claude (Anthropic) a été utilisé comme tuteur : aide à la méthode, vérification des calculs de pIC50 et des fichiers PDBQT, mise en forme des tableaux et rédaction. Les valeurs et résultats ont été vérifiés par l'auteure. [à ajuster]

## Références
- Trott O., Olson A. J., *J. Comput. Chem.* 2010, DOI 10.1002/jcc.21334
- Eberhardt J. et al., *J. Chem. Inf. Model.* 2021, DOI 10.1021/acs.jcim.1c00203
