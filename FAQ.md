> Q: Ou je peux voir le fichier PRIME_CACAO_2016/[...]/.gitignore ? Je ne le vois pas!

R: Dans Eclipse ouvrez la perspective Git, ouvrez le repository CACAO2016, et le dossier Working Tree. Ouvrez le parcours [...] et vous y trouverez le fichier .gitignore

> Q: Je reçois un message d’erreur DIRTY WORKTREE, merge fail.

R: Dirty worktree veut dire que vous n'avez pas tout committé. Faites un nouveau commit et aprés reessayez votre pull ou merge.

> Q: Des mises a jours ont été effectuées mais lorsque j’essaye de pusher un message d’erreur apparaît : master->master[rejected-non fast forward]

R: Faites pull.

> Q: Comme gerer les changements d'interface?

R: Pour le changement d'interface je suggere:
1- d'ajouter la nouvelle version de la methode (en choisissant un nouveau nom si necessaire);
2- d'ajouter l'annotation @deprecated à l'ancienne version.
L'ancienne methode continue à fonctionner, en laissant le temps à tout le monde d'adapter le code à la nouvelle interface. 
Toutes les methodes @deprecated seront supprimé le jour de la release suivante.
