ArgParser : 
* tableau d'arguments contenant toutes les possibilités possibles → OK
* tableau d'arguments vide → OK
* tableau d'arguments contenant une (des) option(s) non valide(s) → (ex : -q)  SyntaxException
* tableau d'arguments contenant une option avec un argument non valide (ex : -p sans fichier ou -p suivi d'une option) → SyntaxException
* tableau d'arguments contenant un argument inconnu (ex : ./bfck miaou) → SyntaxException
