# NOTE DE CADRAGE

**1. Contexte et commanditaire**

Actuellement les informations pour trouver des sentiers adaptés et des partenaires sont trop dispersées. Cela créer une surcharge de question aux bénévoles et les inscriptions se font uniquement par téléphone. Le but est de centraliser ses informations et de faciliter les inscriptions aux sorties via une application web sur mobile.

Dans le cadre de ce projet, nous avons étudié les différentes méthodes que les sites actuels utilisent pour répondre ou pas à ces attentes, ainsi que les erreurs qu'ils ont réalisées.

- Le besoin de pouvoir trouver des groupes de randonnée. Ce point n'a pas été mis en œuvre sur les sites utilisés dans le comparatif et sera donc une priorité particulière.

- Le besoin de pouvoir connaître la difficulté d'une randonnée à l'avance. Les différents sites ont tous donné une estimation de la difficulté en plus d'une grande quantité d'informations globales, allant même jusqu'à lister chaque étape de la randonnée par écrit avec plus ou moins de détail. Cependant, cette vague d'information, couplée à une mise en forme rudimentaire, peut-être trop pour certains utilisateurs

- Le besoin d'avoir des informations claires et abordables. Bien que les informations trouvées sur chaque site soient les mêmes, il y a cependant une différence claire sur leur présentation. Sur certains, un tracé simplifié est affiché sur une carte fixe pour chaque sentier, d'autres nécessitent l'utilisation d'une carte interactive qui a parfois des soucis à s'afficher correctement sur mobile. Ici, la présentation des informations de reunion.fr est une base particulièrement appropriée.

- Le besoin de pouvoir faire une recherche selon des caractères bien précis. Chaque site aborde le sujet de manière différente malgré des paramètres similaires, randopiton.re permet à partir de ces recherches de trouver en fonction d'un nom ou de trier en fonction d'un seul et unique paramètre à la fois. Tandis que Visiorando permet de choisir ces filtres avant d'aller vérifier la zone géographique sur une carte. Et enfin, reunion.fr permet de choisir directement les communes pendant le filtrage, avec un affichage du nombre de sentiers correspondant au critère dans chaque commune.


**2. Objectifs du projet (3 au plus, mesurables)**

- Centraliser les informations des sentiers (niveau, temps, durée, ...)

- Faciliter les inscriptions aux sorties pour avoir une alternative au téléphone

- Permettre aux bénévoles de publier les actualités 

**3. Utilisateurs cibles (2 ou 3 personas : qui, besoin, frein)**

**Cible:** Sportif

- Rohann, 26 ans, sportif

Besoins: découvrir des nouveaux sentiers

Frein: Les informations sont trop dispersées

**Cible:** Touriste

- Pierre, 37 ans, père de famille

Besoins: Connaître les sentiers les plus facile avec une courte durée, veut pouvoir se retrouver sur le sentier. 

Frein: Les informations qu'il trouvent ne sont pas sûre, il a des cartes avec une mauvaise lisibilité. 

**Cible:** Senior

- Daniella, 72 ans, retraitée

Besoins: Trouver des sentiers faciles

Frein: Les informations sont trop dispersées et difficile à lire sur son téléphone

**4. Périmètre : ce qui est inclus / ce qui est exclu**

**Inclus:**

- Catalogue des randonnées

- Recherche et filtres

- Fiche détaillée

- Carte à télécharger 

- Agenda des sorties

- Formulaire d'inscription aux sorties

- Météo

- Favoris

- Contact

**Exclu:**

- But non lucratif donc pas d'abonnement payant 

**5. Contraintes : délais, technique, accessibilité, RGPD, éco-conception**

Délais: 10 semaines

-Budget: ********

**6. Risques et parades**

- Nombre limité d'inscriptions aux sorties de groupe : <br/>
    Puisque nous avons deux voies par lesquelles s'inscrire (téléphone et via le site) nous souhaitons mutualiser les deux avec un questionnaire rapide à remplir pendant les inscriptions par téléphone. ceci nous permet de mettre à jour, en temps réel le nombre de places restantes à chaque sortie

- Modification de la praticabilité des sentiers par un tiers : <br/>
    Nous allons créer une plateforme accessible uniquement par les bénévoles pour autoriser les modifications

- La difficulté subjective des sentiers : <br/>
    Ce paramètre en particulier est sujet à des évolutions, il est donc également modifiable par le biais de la plateforme précédente

**7. Organisation de l'équipe et planning des jalons**

| **Membres**   | **Rôle**          | **Tâches**                      |   
| :------------ |:-----------------:| -------------------------------:|
| EMIDI Noé     | Référent qualité  | Lot B et Favoris                |  
| DALLEAU Lucas | Référent livraison| Lot A et sorties et inscription |  
| BEGUE Mathilde| Scrum Master      | Lot C et contact                |  

*Outil :*
- Visual Studio Code
- GitHub

*Point journalier :* 
- 8h tous les matins sur les tâches réalisées la veille, les blocages possibles et le travail qui sera réalisé aujourd'hui

*Jalons :*
- J1 Cadrage: 1 semaine

- J2 Revue de design: 1 semaine

- J3 Site statique v0.1: 1,5 semaine

- J4 Mise en ligne: 1 semaine

- J5 v0.2 interactive: 2 semaines

- J6 v0.3 données: 1 semaine

- J7 v0.4 application: 1 semaine

- J8 Recette v1.0: 1,5 semaine

**8. Estimation de charge (en jours) par lot**

| **Réf** | **Type** |              **User story**                | **Priorité (MoSCow)** | **Estimation** |
|:-------:|:--------:|:-------------------------------------------|:---------------------:|:---------------|
|   B1    |  Feature |   Avoir une liste des sentier              |         MUST          |       2        |
|   B2    |  Feature |   Trier les sentiers selon des filtres     |         MUST          |       5        |
|   B3    |  Feature |   Faire une recherche d'un sentier         |         MUST          |       2        |
|   B4    |  Feature |   Avoir des informations sur un sentier    |         MUST          |       5        |
|   B8    |  Feature |   S'inscrire à une sortie                  |         MUST          |       7        |
|   B10   |  Feature |   Publier des actualités                   |         MUST          |       5        |
|   B11   |  Feature |   Contacter l'association                  |         MUST          |       2        |
|   B5    |  Feature |   Voir le trajet                           |         SHOULD        |       7        |
|   B6    |  Feature |   Voir la météo                            |         SHOULD        |       6        |
|   B7    |  Feature |   Avoir des informations sur un sentier    |         SHOULD        |       5        |
|   B9    |  Feature |   Assigner des sentiers favoris            |         COULD         |       3        |


