> Q: Ou je peux voir le fichier PRIME_CACAO_2016/[...]/.gitignore ? Je ne le vois pas!

R: Dans Eclipse ouvrez la perspective Git, ouvrez le repository CACAO2016, et le dossier Working Tree. Ouvrez le parcours PRIME_CACAO_2016/[...] et vous y trouverez le fichier .gitignore

> Q: Je reçois un message d’erreur DIRTY WORKTREE, merge fail.

R: Dirty worktree veut dire que vous n'avez pas tout committé. Faites un nouveau commit et aprés reessayez votre pull ou merge.

> Q: Des mises a jours ont été effectuées mais lorsque j’essaye de pusher un message d’erreur apparaît : master->master[rejected-non fast forward]

R: Faites pull.

> Q: Comme gerer les changements d'interface?

R: Pour le changement d'interface je suggere:

1. d'ajouter la nouvelle version de la methode (en choisissant un nouveau nom si necessaire);
2. d'ajouter l'annotation @deprecated à l'ancienne version.

L'ancienne methode continue à fonctionner, en laissant le temps à tout le monde d'adapter le code à la nouvelle interface. 
Toutes les methodes @deprecated seront supprimé le jour de la release suivante.

> Q: Cela crée une Exception in thread... Mais cela ne provient pas de notre code!

R: Je ne vais pas accepter si le probléme de l'exception n'est pas resolu. Je voix plusieurs solutions alternatives: 1) vous discutez avec l'autre groupe et trouvez une solution commun, 2) vous n'appellez plus la methode de l'autre groupe mais une alternative temporaire faite par vous, 3) vous ajoutez un try-catch pour capturer l'exception et imprimer un message en console. 

> Q: J'ai corrigé ma pull request mais vous n'avez pas accepté!

R: Quand vous avez une nouvelle version que vous pensez acceptable il faut me notifier avec un commentaire (je ne suis pas notifié de tous changements dans tous le forks).

> Q: Ma pull request est en conflit avec le repository principale.

R: Les etapes detaillées pour resynchroniser avec le repository principale:

1. "team/remote/fetch from..." verifier que c'est mon address https://github.com/CACAO2016/CACAO2016.git
2. Dans la fenetre du fetch il faut cliquer sur le bouton "Add All Branches Spec", et aprés "Finish". Si le fetch est correct vous allez voir une petite fleche à coté du nom de votre projet avec le nombre de commit entrants.
3. "team/merge" et choisir le branch que vous venez de telecharger (si vous n'avez pas specifié de nom pour le branch c'est "choose a name...")
4. si il y a des conflits modifier à la main les fichiers et add to index
5. commit 
6. push

> Q: Je n'arrive pas à pusher mon code, erreur "not authorized".

R: Dans la perspective “Git”, ouvrez votre repository CACAO2016 -> Remotes -> origin. Click droit sur les deux adresses, "Change Credentials”.
