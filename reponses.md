# Réponses – TP Bootstrap « Fiche patient »

**Nom, prénom :** Badreddine Eya

## Étape 1

1. Pourquoi faut-il copier le code d'intégration depuis la documentation officielle plutôt que depuis un forum ou un ancien TP ?

   _Votre réponse :_ La documentation officielle donne un code correct et à jour, avec la bonne version de Bootstrap et la bonne empreinte de vérification. Un forum ou un ancien TP peut contenir une version périmée, une erreur de copie, ou même un lien modifié par quelqu'un de malveillant, ce qui ferait charger un fichier dangereux sur la page.

2. À quoi sert l'attribut `integrity=` ? Et `crossorigin="anonymous"` ?

   _Votre réponse :_ L'attribut `integrity` contient l'empreinte (le hash) du fichier attendu. Le navigateur compare cette empreinte avec celle du fichier téléchargé depuis le CDN et bloque le fichier s'il a été modifié. L'attribut `crossorigin="anonymous"` demande le fichier à un autre site sans envoyer de cookies ni d'identifiants, et il est nécessaire pour que la vérification `integrity` fonctionne avec un CDN.

## Étape 3

3. Que se passe-t-il quand la fenêtre devient plus étroite que 768 px ? Quelle classe provoque ce comportement ?

   _Votre réponse :_ Quand la fenêtre devient plus étroite que 768 px, les colonnes ne sont plus côte à côte : elles passent l'une sous l'autre et chacune prend toute la largeur. C'est la classe `col-md-6` qui provoque ce comportement : le préfixe `md` veut dire que les deux colonnes ne s'affichent côte à côte qu'à partir de 768 px.

## Étape 4

4. À quoi sert la classe `table-responsive` ? Comment le vérifiez-vous dans le navigateur ?

   _Votre réponse :_ La classe `table-responsive`, placée sur un `<div>` qui entoure le tableau, permet de faire défiler le tableau horizontalement quand l'écran est trop étroit, au lieu de déformer toute la page. Pour le vérifier, j'appuie sur F12, j'active le mode appareil mobile (Ctrl + Maj + M) ou je réduis la fenêtre, et je regarde si une barre de défilement horizontale apparaît sous le tableau.

## Étape 5

5. Pourquoi chaque `<label>` possède-t-il un attribut `for` qui correspond à l'`id` d'un champ ?

   _Votre réponse :_ L'attribut `for` relie le label au champ qui a le même `id`. Cela rend le formulaire plus pratique, car un clic sur le texte du label place le curseur dans le champ. C'est aussi important pour l'accessibilité : un lecteur d'écran sait quel texte correspond à quel champ.

## Bilan

6. Citez deux avantages et une limite de Bootstrap par rapport à du CSS écrit à la main.

   _Votre réponse :_ Avantage 1 : on construit une page plus vite, car les composants (navbar, cards, tableaux, formulaires) sont déjà prêts à l'emploi avec des classes. Avantage 2 : la page est responsive facilement grâce à la grille et le rendu est cohérent d'un navigateur à l'autre. Limite : les sites se ressemblent souvent et il faut charger tout le CSS de Bootstrap