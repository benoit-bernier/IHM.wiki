# Introduction
Le but de ce module était d’introduire les mécanismes de fonctionnement des frameworks de développement web. La technologie choisie ici est Angular car c’est la technologie utilisant le plus de concepts, facilitant donc par la suite la prise en main d’autres frameworks comme Vue ou React.
# Application
Un champs de recherche permet de choisir un pokémon. Pour ce faire, la liste des pokémons disponibles dans l’API est téléchargée lors du lancement de l’application (uniquement les noms et URL de ceux-ci). Cette liste pourrait être concaténée avec une liste de pokémons “locale” spécifique à l’utilisateur (pokémons ajoutés ou modifiés). Un autre composant affichera cette liste de pokémons (photo, nom et identifiant) petit à petit, par groupe de 20, pour éviter de surcharger l’affichage sur des ordinateurs peu rapides. Un bouton permet alors d’afficher les 20 suivants. Les images des précédents pokémons étant déjà chargées, j’ai fait le postulat que cela ne surchargerait pas trop les machines asmathiques, c’est pourquoi la liste sera concaténée à chaque fois.
La sélection d’un pokémon dans le champs de recherche ou dans la liste complète ouvre une fenêtre en sur-impression (un dialog) affichant les données détaillées du pokémon.
# Architecture envisagée
![](https://github.com/benoit-bernier/IHM/blob/master/src/assets/CR%20IHM%20(1).png)
Je souhaitais proposer deux services : un premier permettant de récupérer les JSON depuis l’API, et un second proposant le stockage des données. Mes différents composants (les premiers envisagés étaient la barre de recherche, l’affichage global (la liste des pokémons), et l’affichage spécifique d’un pokémon, avec des données plus complètes.
# Architecture actuelle
![](https://github.com/benoit-bernier/IHM/blob/master/src/assets/CR%20IHM.png)
Mon architecture actuelle respecte presque ce que j’avais envisagé au début. J’ai cependant été coincé sur la conception de mon service de stockage des données. En effet, je ne pouvais pas utiliser la fonction d’ordre supérieur permettant de créer les objets à partir de d’un Json, le service me rendant un objet observable.
J’ai essayé la solution suivante :
```typescript
getPokemons(offset, limit): Observable<Pokemon[]> {
    return this.service.getPokemonList(offset, limit).pipe(
      map(
        res => {
          return res.results.map(
            item => {
              return this.service.getPokemon(item.name).pipe(map(data  => {
                var mPoke = new Pokemon(...paramètres…);
                return mPoke;
              }
              )
              )
            }
          );

        }
      )
    )
  }
```
Cependant, les deux appels imbriqués au service Json getter ne semblaient pas fonctionner, la fonction ne me sortant qu’un tableau d’observables : la sortie de this.servicegetPokemon, qui aurait dûe être traitée et transformée par le pipe et le map, ils ne semblaient pas être pris en compte. J’ai essayé de nombreuses solutions pour pallier à ce problème : faire un appel http.get directement à la place de l’appel au service, utiliser un subscribe pour traiter les données…
Cette dernière solution ne fonctionnait pas correctement à cause de l’asynchronicité des traitements, et je ne savais pas comment résoudre ce problème autrement qu’en utilisant des await etc.
J’ai envisagé une autre solution de service, où une variable serait stockée réellement, avec des getters et des setters, des commandes de refresh etc., mais j’ai peur de perdre le dynamisme permis par Angular.
Autre solution envisagée : continuer les recherches et la documentation à propos des Observables, de nombreuses variantes semblant exister, et étant probablement plus adaptées. Ma mauvaise compréhension de cette technologie m’empêche de faire fonctionner mon service comme je l’entends. Mes composants n’étant pas encore trop dépendants les uns des autres, le problème n’est pas trop important pour le moment, mais pour l’évolution du produit, la mise en place réelle de ce service sera nécessaire.
# Évolutions envisagées
Pour commencer, faire fonctionner le service de stockage de données est la première étape, incontournable. Par la suite, je souhaite mettre en place un formulaire pour créer ou modifier un pokémon, il sera donc stocké uniquement en local, à moins de rajouter un véritable serveur externe stockant ces données et les modifications apportées. Un système de compte et de pokédex personnalisé (favoris) pourrait y être adjoint.
La vue détaillée devait contenir un carrousel des photos, mais l’utilisation de tels composants ne semblent pas fonctionner dans le composant material dialog que j’utilise pour le moment. Peut-être faudra-t-il changer ce dernier par quelque chose de plus aisé à manipuler ou implémenter un diaporama à la main.
L’affichage global pourrait aussi évoluer en chargeant les pokémons suivants quand l’utilisateur arrive en bas de page plutôt que de lui demander de cliquer sur un bouton. Nous pourrions aussi ajouter des fonctions de tri pour l’affichage global (trier par type, par nom, ou trier grâce au champ de recherche etc.), ou encore proposer une pagination (nombre d’éléments par page, nombre de pages etc.).
# Conclusion
Ce module et ce projet m’auront permis de découvrir une technologie et une façon de développer que je ne connaissais pas encore, j’y ai découvert de nombreux concepts qui me seront utiles par la suite. Il me reste néanmoins à approfondir la compréhension des observables pour faire fonctionner le service de stockage des données et apporter de nouvelles fonctionnalités.
