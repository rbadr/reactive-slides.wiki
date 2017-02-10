Création de la présentation
-------------------

Dans cette partie, il sera expliqué comment créer une présentation avec ce framework.

#### <i class="icon-file"></i> Fichier de la présentation

L'écriture de toute la présentation se fera dans le fichier **/examples/app/views/IndexView.scala** plus particulièrement dans le bloc suivant :

```
def apply(title: String, theme: String) = {
	presentation(title, theme,
		// Contenu de la présentation
	)
}
```

#### <i class="icon-cog"></i> Paramètres
Il existe aussi deux paramètres qui se trouve dans le fichier **/examples/app/controllers/PresentationController.scala** correspondant aux lignes suivantes :
```
def presentationTitle = "reveal.js - The HTML Presentation Framework"
def theme = "black"
```
"presentationTitle" précise le titre de la présentation, c'est à dire le texte qui sera écrit sur l'onglet de la page web de la présentation et sur la fenêtre du navigateur si l'onglet est selectionné.

"theme" précise le thème de la présentation, cela permet de changer le visuel des diapositives. Il s'agit ici des thèmes proposés par Reveal.js, le framework sur lequel on s'appuie pour générer la présentation. 
Vous trouverez la liste des thèmes disponibles ici : https://github.com/hakimel/reveal.js#theming.

#### <i class="icon-pencil"></i> Ecrire sa présentation

L'écriture de la présentation se fera principalement à l'aide d'un langage dédié qui s'appuie sur ScalaTags.
> **Note :** Pour en savoir plus sur ScalaTags : http://www.lihaoyi.com/scalatags/

Voici ci-dessous un exemple qui permet d'avoir une simple diapositive avec écrit en gros au milieu "Titre".
```
slide(
	title1("Titre")
)
```
Ainsi, "slide" sera le mot-clé permettant de créer une diapositive, "title1" sera le mot-clé permettant de créer un gros titre.

L'écriture de n'importe quel élément se fera toujours suivant le même format : ```mot_clé(contenu)``` où "mot_clé" correspond à un élément de la liste des mots-clés retrouvables plus bas ou à un mot-clé d'une balise HTML (http://www.codeshttp.com/baliseh.htm) et "contenu" pourra correspondre à une chaîne de caractères (du texte entouré par des guillemets droits doubles), un élément ou une suite d’éléments comme ci-dessous.
```
unorderedList(
	listItem("premier élément de la liste"), 
	listItem("second élément de la liste")
) 
```
Deux éléments à la suite doivent être séparés par une virgule.

Vous pouvez ainsi créer votre présentation de différentes manières. Il vous est très bien possible d'utiliser les mots-clés des balises HTML ou ceux que l'on propose avec notre langage dédié.
Un exemple pour illustrer cela :
```
slide(
	title1("Titre de ma diapositive"),
	title3("Sous titre de ma diapositive"),
	textLine("Texte de ma diapositive")
)
```
Il est possible d'écrire ce même contenu de la manière suivante en s'appuyant sur le HTML :
```
section(
	h1("Titre de ma diapositive"),
	h3("Sous titre de ma diapositive"),
	p("Texte de ma diapositive")
)
```
S'il est possible de faire cela, c'est parce que ce framework utilise **Reveal.js** qui s'écrit, à la base, à l'aide du langage HTML.
> **Note :** Plus d'informations sur Reveal.js : http://lab.hakim.se/reveal-js/#/ et sa documentation très complète (dans le README) là : https://github.com/hakimel/reveal.js

#### <i class="icon-code"></i> Exemple
Pour finir, voici un bon exemple squelette fonctionnel d'une présentation avec ce framework :
```
      // Diapositive avec du simple texte
      slide(
        title2("Un titre"),
        textLine("Une ligne de texte")
      ),

      // Diapositive avec une liste à puces
      slide(
        title2("Liste"),
        unorderedList(
          listItem("Un élément de la liste"),
          listItem("Un élément de la liste"),
          listItem("Un élément de la liste"),
          listItem("Un élément de la liste")
        )
      ),

      // Diapositive avec une liste numérotée
      slide(
        title2("Liste ordonnée"),
        orderedList(
          listItem("Premier élément de la liste"),
          listItem("Second élément"),
          listItem("Troisième élément")
        )
      ),

      // Diapositive avec un tableau
      slide(
        title2("Table"),
        table(
          tableRow(
            tableHead("Nom"),
            tableHead("Valeur"),
            tableHead("Quantité")
          ),
          tableRow(
            tableBox("Pommes"),
            tableBox("1 €"),
            tableBox("7")
          ),
          tableRow(
            tableBox("Limonade"),
            tableBox("2 €"),
            tableBox("18")
          )
        )
      ),

      // Diapositive avec une image et un lien
      slide(
	      title1("Ma superbe image"),
	      img(
		      // Si l'image est introuvable, c'est ça qui sera affiché
		      altAttr("l'image a disparu"),
		      // Lien vers l'image
		      sourceAttr("http://site.com/image.png")
	      ),
	      alink(
		      // URL vers lequel le lien pointe
		      linkURL("https://www.google.fr/"),
		      "Lien vers le moteur de recherche Google"
	      )
      ),

      // Diapositive avec une citation
      slide(
        title2("Faire une citation"),
        
        blockquote("\"For years there has been a theory that millions of monkeys typing at random on millions of of typewriters would reproduce the entire works of Shakespeare. The Internet has proven this theory to be untrue.\"")
      )
```


#### <i class="icon-list"></i> Liste des éléments de notre langage dédié

| Element                 |  Contenu                        | Description              | Exemple
 :-----------------: | :----------------------------: | :------------------: | :------------------:
| slide | Un ou plusieurs autres éléments qui seront le contenu de la diapositive en question            | Création d'une **diapositive** | slide(title1("Titre de la diapositive"), textLine("Texte de la diapositive")) |
| title1           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères            | Création d'un **titre** (le plus gros) | title1("Mon gros titre")
| title2           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **titre** (plus petit que title1) | title2("Mon titre")
| title3           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **titre** (plus petit que title2) | title3("Mon titre moyen")
| title4           | Un ou plusieurs éléments, le plus souvent une chaîne de caractère | Création d'un **titre** (plus petit que title3) | title4("Mon petit titre")
| title5           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **titre** (plus petit que title4) | title5("Mon plus petit titre")
| textLine           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'une **ligne de texte** (provoque un retour à la ligne) | textLine("Une ligne de texte")
| textLineFragment           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **fragment de ligne de texte** (provoque un retour à la ligne) mais qui apparaît après, lorsqu'on avance dans la présentation | textLineFragment("Ligne de texte qui apparaît après")
| textFragment           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **fragment de texte** (sans retour à la ligne) mais qui apparaît après, lorsqu'on avance dans la présentation | textFragment("text qui apparaît plus tard")
| italic           | Chaîne de caractères | Met le texte en **italique** | italic("Texte en italique")
| bold           | Chaîne de caractères | Met le texte en **gras** | bold("Texte en gras")
| emptyLine           | Aucun | Pour **sauter une ligne** | emptyLine
| unorderedList           | Un ou plusieurs éléments, le plus souvent une suite d'éléments listItem | Création d'une **liste à puces** | unorderedList(listItem("1er élément"), listItem("2ème élément"))
| orderedList           | Un ou plusieurs éléments, le plus souvent une suite d'éléments listItem | Création d'une **liste numérotée** | orderedList(listItem("1er élément"), listItem("2ème élément"))
| listItem           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **élément d'une liste** | listItem("un élément de liste")
| alink           | Un ou plusieurs éléments, avec normalement un élément linkURL | Création d'un **lien** | alink(linkURL("https://www.google.fr/"), "Lien externe")
| tableRow           | Un ou plusieurs éléments, contient normalement un ou des éléments tableBox | Création d'une **ligne de tableau**, doit être placé dans un élément table | tableRow(tableBox("Un élement de ma ligne"), tableBox("Un second élément de ma ligne"))
| tableHead           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **élément d'entête de tableau**, doit être placé dans un élément tableRow | tableHead("Entête de tableau")
| tableBox           | Un ou plusieurs éléments, le plus souvent une chaîne de caractères | Création d'un **élément de tableau**, doit être placé dans un élément tableRow | tableBox("Le contenu d'une case de tableau")
| linkURL           | Chaîne de caractères, il s'agit de l'URL vers lequel le lien pointe | Création d'un **attribut de lien hypertexte**, principalement utilisé dans un élément alink | linkURL("https://www.google.fr/")
| sourceAttr           | Chaîne de caractères, il s'agit du chemin vers la source ciblée | Création d'un **attribut source**, doit être placé dans un élément, par exemple, un élement img | img(sourceAttr("https://s3.amazonaws.com/hakim-static/reveal-js/arrow.png"), altAttr("Up arrow"))
| altAttr           | Chaîne de caractères, il s'agit du texte à afficher pour un élément img si l'image ne peut pas être affichée | Création d'un **attribut alt**, peut être placé uniquement dans un élément img | img(sourceAttr("https://s3.amazonaws.com/hakim-static/reveal-js/arrow.png"), altAttr("Up arrow"))
| codeQuote           | Chaîne de caractères, il s'agit du code à afficher | Création d'un **bloc pour afficher du code** | codeQuote("function linkify( selector ) {\n\tif( supports3DTransforms ) {\n\t\tvar nodes = document.querySelectorAll( selector );\n\t}\n}")
| generateQuestionQRCode           | Chaîne de caractères correspondant au numéro/intitulé de la question sous la forme "Question1", "Question2"... | Génère et affiche un **QR code qui donne accès à un questionnaire** | slide(generateQuestionQRCode("Question1"))
| displayGraph           | Chaîne de caractères correspondant au numéro/intitulé de la question sous la forme "Question1", "Question2"... et une chaîne de caractère correspondant au type de graphe souhaité, il s'agit des types proposés par Chart.js (ex : "bar", "line", "pie") | Affiche un **graphe affichant les réponses d'une question donnée** | slide(generateQuestionQRCode("Question1"))



En plus de tous ces élements, il est possible d'utiliser n'importe quel autre élement HTML. Vous trouverez une liste très bien documentée de ces élements sur ces pages : 
- http://www.w3schools.com/tags/ 
- https://developer.mozilla.org/fr/docs/Web/HTML/Element
Bien évidemment, on peut les écrire en utilisant la syntaxe de notre langage dédié.
Par exemple, si on veut écrire un élément <button>, il suffira d'écrire :
```
button("Texte du bouton")
```
Au lieu de :
```
<button>Texte du bouton</button>
```
De plus, pour ajouter un attribut class à un élement, il faudra écrire :
```
attr("class"):="myClass"
```
Par exemple, si on veut ajouter cet attribut à notre élément button précédent :
```
button(attr("class"):="myClass", "Texte du bouton")
```

----------