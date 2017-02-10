Poser une question et utiliser les réponses
-------------

Nous allons maintenant voir comment mettre en place le système de questions-réponses entre le présentateur et l'auditoire. Cela va se faire en trois temps :
- Configuration de la question
- Ajout de la question à la présentation
- Visualisation des réponses
La configuration de la question est l'étape la plus fastidieuse. Une fois faite, le reste est très simple.

#### <i class="icon-cog"></i> Configurer une nouvelle question

Pour configurer une nouvelle question, il faudra procéder à trois étapes.

**1ère étape : Création de la vue de la question**

Tout d'abord, il faut créer la vue de la question. C'est à dire, créer un fichier dans **/examples/app/views/** dont le nom sera sous la forme "QuestionXView.scala", X étant le numéro de la question.

Le contenu de ce fichier doit ressembler à ça : 
```
package views

object Question1View {

  import dsl.Dsl._
  import scalatags.Text.all._

  def apply(title: String, theme: String) = {
    presentation(title, theme,
      slide(
        survey("Question1", "Are you working ?","Yes", "No")
      )
    )
  }
}
```
**Important :**
Il faut s'assurer à la ligne 3 que le nom de l'objet correspond bien au nom du fichier (sans l'extension), dans notre exemple, le fichier s’appellerait donc "Question1View.scala".

Ensuite, la seule chose à modifier est le contenu de la méthode survey(...). 
La première chaîne de caractères correspond à l'intitulé de la question. L'idéal est de le faire correspondre au nom du fichier ou de l'objet sans le "View" à la fin, c'est pourquoi dans notre exmple, on a "Question1". 

Le reste correspond à la question et aux réponses, l'ordre est important, la seconde chaîne de caractères de la méthode survey(...) correspond à l'intitulé de la question, toutes les autres chaînes qui suivent sont les différentes réponses possibles pour cette question.

Sachez donc que la méthode survey(...) permet la création d'une diapositive contenant un questionnaire, l'auditoire accédera à celle-ci sur son périphérique après avoir scanné le QR code correspondant.

Voilà pour cette première étape de la configuration d'une nouvelle question.

**2ème étape : Importation et définition dans le contrôleur**

A cette étape, on va modifier le contrôleur. C'est le fichier **/examples/app/controllers/PresentationController.scala**  
*En premier lieu :*  
On importe la vue, pour se faire, on modifie la ligne commençant par **import views.{** qui doit se trouver au début du fichier du contrôleur. 
On va ajouter le nom du fichier de la vue créé à l'étape précédente. Par exemple, si la ligne ressemble à :
```
import views.{AnswerView, PresentationView, MainView}
```
On la modifiera pour qu'elle ressemble à :
```
import views.{AnswerView, PresentationView, MainView, Question1View}
```
Dans la cas où on ajoute Question1View.

*En second lieu :*  
On définit cette vue dans le contrôleur, il s'agit d'ajouter dans "class PresentationController ... {" :
```
def showQuestion1 = {
	ok(Question1View(presentationTitle, theme))
}
```
Encore une fois, dans cette exemple, c'est dans le cas où l'on ajoute Question1View. Idéalement, il faut que l'intitulé de la définition soit numéroté comme la vue, ici par exemple, on a "showQuestion1".

**3ème étape : Mise en place du routing**

On met en place le routing dans le fichier **/examples/conf/routes**
On associe la chemin de l'URL souhaitée à la fonction définie dans le contrôleur. C'est à dire, on ajouter la ligne suivante au fichier de routing :
```
GET	/Question1	@controllers.PresentationController.showQuestion1
```
Encore une fois, on modifie selon le numéro de la question. Pour les autres questions, on aura /Question2 et showQuestion2, /Question3 et showQuestion3, etc.

On a terminé la configuration d'une question, il ne reste plus qu'à ajouter la diapositive avec le QR code et celle pour afficher le graphique des réponses si l'on souhaite montrer les résultats.

#### <i class="icon-comment-empty"></i> Ajouter sa question à la présentation

Pour ajouter sa question à la présentation, il faut créer une diapositive avec un élément generateQuestionQRcode. On aura alors une diapositive avec un QR code qui peut être scanné par l'auditoire. Voici un exemple de code pour cela :
```
slide(
	generateQuestionQRcode("Question1")
)
```
La chaîne de caractères dans l'élément generateQuestionQRcode correspond à l'intitulé de la question à laquelle l'auditoire va répondre.

#### <i class="icon-reply"></i> Visualiser les réponses

Si vous souhaitez montrer les réponses obtenues à l'auditoire, cela est possible à travers plusieurs types de graphes. Pour cela, on créé une diapositive avec un élément displayChart. Un exemple de code :
```
slide(
	displayChart("Question1", "pie")
)
```
On a deux chaînes de caractères dans l'élément displayChart.
Le premier correspond à l'intitulé de la question dont on veut afficher les réponses.
Le second correspond au type de graphe que l'on souhaite utiliser. 
On peut avoir trois types de graphes : "pie", "bar" et "line".
> **Note :** Pour le moment, seul le type "pie" fonctionne correctement.

Voici un aperçu de chacun de ces graphes :

Un graphe de type "pie" :
![Image of pie chart](http://i.imgur.com/AtuITJ8.png)

Un graphe de type "bar" : 
A venir...

Un graphe de type "line" :
A venir...

----------