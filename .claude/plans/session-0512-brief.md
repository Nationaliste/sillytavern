# Passation du 05/12/2026 (PC maison)

## À demander au joueur

Rien. Tout ce qui a été lancé ce soir est fini.

## Ce qui a été fait

- **Kobold décompressé** (demande du joueur) : le Start de Pinokio lance `app/unpacked/koboldcpp.exe` (copie de `koboldcpp-launcher.exe`, même nom de processus pour la garde de ComfyUI), décompressé une fois. Prêt en 76 à 98 s au lieu d'environ 5 min (1.126.1 se décompressait à chaque lancement). `update.js` re-décompresse après une mise à jour. `app/koboldcpp.exe` reste pour SVIA et F95Sync. Commit `c756641` du lanceur kobold (dépôt local). Marche arrière : `git revert c756641` + supprimer `app/unpacked`.
- **File GPU** : délai d'ouverture de kobold passé à 10 min (claude-config#249) puis remis à 5 min (#250), file-gpu 0.5.4 installé. Si `app/unpacked` manque, un Start à la main dans Pinokio le recrée.
- **Banc vitesse roadmap#1535** (46 min, 30/30 tours, fenêtre réduite) : rien ne bat la référence (41,2 s par tour ; 3 cartes 192 s, MTP 45,4 s, DFlash 51,3 s, MeroMero 49,9 s). Rien d'adopté, #1535 fermée. Résultat : `E:/IA/ST-atelier/6_bancs-mesures/vitesse-1535/resultats/RESULTAT-20261205-2157.md`.
- **Ménage** (accord du joueur) : brouillons, MeroMero et dossiers `_MEI*` supprimés (23,2 Go + 1,4 Go).
- **Failles de ST** : 1.19.1 = dernière version, corrige toutes les failles de ST lui-même. 63 failles de dépendances, 49 corrigées seulement sur staging. Le joueur a choisi d'attendre la version publiée (ne pas reproposer de patch en avance). Suivi : roadmap#1564 (bloqué).

## Pour reprendre

Rien en cours. Roadmap au 05/12 : 9 ouverts : 5 à toi · 2 bloqués · 2 idées. Quand ST publie sa prochaine version : Update dans Pinokio, puis `apply.mjs` de Recursion et refaire le scan trivy (détail dans #1564).
