Le but de cette page est de mettre à disposition les notes de la procédure utilisée pour réaliser le premier aller/retour PHYEX->IAL->PHYEX

* PHYEX → IAL
  * création (avec prep_code.sh) de la branche arome_474b516
  * PR faite sur le dépôt IAL avec le répertoire phyex rempli à partir de cette branche
* IAL
  * Intégration de la PR par l’IAL integrator
  * Contributions reçues sur IAL (GMAP, partenaires…), intégrées par l’IAL integrator
  * Extraction par l’IAL integrator des fichiers phyex modifiés pour créer une PR sur le dépôt PHYEX sur la branche arome_474b516
* IAL → PHYEX
  * identification du commit IAL qui contient les mêmes sources : commit 9ebb0c667cf74eca0dd0cddbec02fcbc3f3b24a7 (quelques commits après 49T2) est très proche (commentaire différent dans turb, espace entre end et subroutine dans mode_msg).
  * créer pack à partir du commit 9ebb0c667cf74eca0dd0cddbec02fcbc3f3b24a7 de IAL :
    * sxphynh :
      * python3 -m pip install ial-build
      * pip3 install git+https://github.com/ecmwf/ecbundle
      * arch=OMPIGFORT920DBL
      * option=x
      * IALrepo=/home/riette/MERGE_PR_ALEX/IAL
    * belenos
      * module load python/3.10.12; module use ~mary/public/modulefiles; module load IAL-build
      * git config --global http.sslVerify false
      * arch=IMPIIFCI2302DP
      * option=y
      * IALrepo=${HOME}/IAL
    * création du pack, exemple sur sx : echo y | ial-git2pack -l $arch -o $option -t main -n 10 -r $IALrepo -p masterodb --homepack $HOMEPACK/TEMPO --hub_bundle_tag BDL49T2_R1.06-1
    * adaptation du .gmkfile/*
      * sxphynh :
        * ajouter ‘-DENABLE_ETRANS=ON’ à GMK_CMAKE_ectrans
        * ajouter ‘-DWITH_ODB’ à MACROS_FRT
        * ajouter -DWITHOUT_ECFLOW à MACROS_FRT
      * adaptation du code source
        * rm -rf src/local/obstat src/local/oopsifs
        * rm -rf hub/local/src/Atlas hub/local/src/OOPS hub/local/src/ecSDK/?ckit
      * compilation
        * mv de $HOMEPACK/TEMPO/XX vers le bon nom + sed dans ics_*
        * ./ics_masterodb
        * résultats :
          * belenos:/home/cnrm_other/ge/mrmh/riette/pack/PHYEX/49t2_COMMITref_main.01.IMPIIFCI2302DP.y
          * sxphynh:/home/riette/packs/PHYEX/49t2_COMMITref_main.01.OMPIGFORT920DBL.x
  * Intégration de la PR dans la branche arome_49T2+ basée sur arome_474b516
    * git checkout  arome_474b516
    * git checkout -b arome_49T2+ HEAD
    * git pull origin pull/55/head (4 commits)
  * Merge dans une branche généraliste (pas spécifique arome) pour avoir les tools associés
    * git checkout -b integ_49T2+  474b516
    * git cherry-pick XX pour chacun des commits
    * passage en array-syntax avec directives mnh_expand si nécessaire
    * revue des commits avec identification des points importants (impact sur Méso-NH, sur les testprogs) : interfaces modifiées pour turb et rain_ice_old, changement de dimension de CSV dans modd_nsv
    * changement de référence :
      * vider le répertoire ext
      * vider gmkpack_ignored_files
      * mise au point des namelist et construction d’une référence en se basant sur le pack ref_main : « check_commit_ial.sh -r ref_main --cycle 49t2 »
      * mise à jour de ial_version.json et de check_commit_ial.sh (changement de méthode de construction des packs pour utiliser ial-git2pack) ; mise à jour de la documentation associée. Test de reproduction de ref_main en utilisant l’option -f de check_commit_ial .sh(recompilation complète)
      * création du pack pré-compilé
        * mkdir $PHYEXROOTPACK
        * cd $IALrepo ; git checkout tags/CY49T2_R1.06
        * echo y | ial-git2pack -l $arch -o $option -t main -n 10 -r $IALrepo -p masterodb --homepack $PHYEXROOTPACK --hub_bundle_tag BDL49T2_R1.06-1
        * mêmes modification du .gmkfile/* que précédemment
        * modifications de check_commit_ial.sh pour l’utiliser
    * Update pour Méso-NH et testprogs (interfaces rain_ice_old et turb modifiées) 
  * Merge sur master
    * git checkout -b merge_49T2+ master
    * tous les codes de ext qui ont été modifiés depuis 474b516 apparaissent en conflit, il faut reporter les modifications introduites entre 474b516 et master dans le code de IAL
    * si des codes sources ont été ajoutés dans ext entre 474b516 et master, ils ne seront pas basés sur la bonne version de IAL, il faut rephaser sur le nouvel IAL
    * une difficulté de ce merge vient du remplacement du tableau EZDIAG par des GFL et du découpage de apl_arome en plusieurs sources
  * PR PHYEX, intégration, mise à jour du commit de référence dans ial_version.json
* Bilan
  * il a été difficile de compiler (prise en main de nouveaux outils, absence de fichiers d’architecture compatibles) le code IAL ayant servi à créer la PR vers PHYEX : **il faut demander à l’IAL integrator de baser sa PR sur un commit facile à compiler et si possible tagué (ce dernier point pour qu’en mode incrémental ial-git2pack génère un pack avec un répertoire local vide)**
  * le phasage sur master a ensuite été laborieux dû à la forte restructuration du code IAL (suppression du tableau EZDIAG, découpage de apl_arome) : **il faut intégrer dès que possible les PR en provenance d’IAL de façon à ne pas alourdir le travail de phasage (le travail total aurait toutefois été équivalent mais n’aurait pas été concentré sur ce seul phasage)**