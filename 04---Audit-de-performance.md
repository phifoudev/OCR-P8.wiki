# Conditions de mesure

L’audit a été réaliser dans les conditions et avec les outils suivants :

* écran 1920*1080
* connexion ADSL2
* la fonction Audit intégrée à Google Chrome v73.0.3683.86
* Les outils de mesures en ligne [Dareboost](https://www.dareboost.com/fr) & [GTmetrix](https://gtmetrix.com/)

# Performances

## todoListMe
![Site1 - Copie](https://user-images.githubusercontent.com/43842243/56116804-057f2680-5f67-11e9-8e8d-f4d74a82016d.JPG)

## Todos
![todos1 - Copie](https://user-images.githubusercontent.com/43842243/56116805-057f2680-5f67-11e9-88ad-dd79536e793a.JPG)

### Légende

`First Contentful Paint` marque le temps à partir de quand le premier texte ou image est dessiné à l’écran.

`First Meaningful Paint` nous permet de savoir quand le premier contenu d’une page est visible.

`Speed Index` correspond au délai moyen nécessaire à l'affichage des pixels au-dessus de la ligne de flottaison, soit la progression de l’affichage de la page.

`First CPU Idle` indique le délai à partir duquel la thread (fil d’exécution) principale est suffisamment disponible pour gérer les entrées.

`Time to interactive` indique le délai à partir duquel la page sera pleinement interactive.

`Estimate Input Latency` correspond au temps de latence lors d’une entrée de l’utilisateur.

# Graphique en cascade

## todoListMe
![todolmwf1](https://user-images.githubusercontent.com/43842243/56216197-4491a280-6061-11e9-9860-c6170626f941.JPG)
![todolmwf2](https://user-images.githubusercontent.com/43842243/56216198-4491a280-6061-11e9-9d75-b474556e7249.JPG)

## Todos
![todoswf](https://user-images.githubusercontent.com/43842243/56271304-7dc92180-60f8-11e9-95cd-c4efa6f9bab7.JPG)

# Progression Visuelle

![progressionVisuelle](https://user-images.githubusercontent.com/43842243/56115844-aae4cb00-5f64-11e9-9168-3bd5a26b25a7.JPG)

# Poids par type de ressource

![poidpartypederessource](https://user-images.githubusercontent.com/43842243/56115858-b0421580-5f64-11e9-90c5-1d7cb301a472.JPG)

`bleu clair`: todoListMe `bleu foncé`: todos

# Nombre de requêtes par type de ressource

![requetes](https://user-images.githubusercontent.com/43842243/56115859-b0421580-5f64-11e9-87d9-08d429e72041.JPG)

`bleu clair`: todoListMe `bleu foncé`: todos

# Conclusion

A la vue des résultats, il apparait que todoListMe obtient des performances moyennes par rapport à todos. 
En effet, si les premiers affichages de contenu sont très bons, la rapidité de l'affichage pour l'utilisateur (Speed Index) est de 3.9s; un temps assez long qui peut être augmenté dans une situation dégradée. Cela influe par conséquent sur l'interactivité de la page avec un TTI de 6,2s, quand todos affiche 0.9s.

La différence de performance avec todos peut s'expliquer par plusieurs facteurs:

* L'utilisation d'images augmente le poids du site et le nombre de requêtes.
* La présence de pubs et le téléchargement de ressources augmente le nombre de requêtes et l'échec potentiel d'une résolution DNS ou de réponse du serveur.

Ces facteurs impliqueront un trafic réseau plus important par rapport à todos:

* **Côté client**: ce dernier quittera plus rapidement si todoListMe met du temps à s'afficher dans une situation dégradée. 
* **Côté serveur**: celui-ci aura plus rapidement des problèmes pour supporter la charge en cas de forte affluence, ce qui induit une haute disponibilité accrue et donc un coût plus important.

**todoListMe** pourrait être amélioré sur les points suivants:

**Techniques:**
* Mettre en place un certificat SSL/TLS.
* Utiliser du CSS au lieu d'une image pour l'image de fond; la répétition alourdi le site.
* Combiner les petites images dans une sprite CSS pour réduire le nombre de fichiers à télécharger et afin d'accélèrer le chargement.
* Optimiser le CSS.
* Optimiser les préchargements avec prefetch ou dns-prefetch de la balise `<link>`.
* Mettre en cache les ressources du site.
* Minifier les fichiers JavaScript.
* Réduire le téléchargement de ressources sur des sites tiers ou en différer le téléchargement.

**Fonctionnels:**
* Etre responsive.

Subsidiairement, **todos** pourrait être améliorer sur ces quelques points:

**Techniques:**
* Réduire le javascript et le CSS pour gagner en octets.
* Essayer de réduire l'utilisation et/ou la taille des scripts pour gagner en taille et limiter le nombre de requêtes.

**Fonctionnels:**
* Etre responsive
* Augmenter le nombre de fonctionnalités dont dispose todoListMe: créer des listes de tâches, définir des dates, synchroniser les données, etc...