# Texte de la fiche espèce

La fiche espèce fait appel au template `./smarty/fiche.tpl`

Le texte de cette fiche est issu de plusieurs champs de la table espèces :  
- commentaire
- habitat
- menace
> Suivant le paramètre  `invasif`(booleen), indique s'il est une menace ou est menacé
- action_conservation
> Paramêtre `invasif`(booleen) est associé (non obligatoire) et précise :  
> - Actions de lutte
> ou
> - Action de conservation
 - commentaire_statut_menace

La variable `$n_texte` permet de savoir combien de ces champs ont été chargés et s'il n'y en a aucun :  
- on affiche le nombre de citations
- si l'ordre est renseigné on l'affiche et si la famille aussi on fait de même

Les espèces sans fiche sont les plus nombreuses :  
```sql
select count(*) from especes where commentaire is null AND habitat is NULL AND menace is null AND action_conservation is null AND commentaire_statut_menace IS NULL;
```