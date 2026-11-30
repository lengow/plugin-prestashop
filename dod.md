# Definition Of Done #

## Liste des critères  ##
	
* Recetter sa feature sur les versions 8.x et 9.x :
* Coder en respectant la version de PHP 8.1 :
* Pas de modification de comportement de fonction :
* Principe SOLID (au moins le S) :
* Coding Style (PHP-CS-Fixer) :
* Vérification du PrestaShop validator :
* Documentation Phpdoc au niveau du code :
* Mise en place de log :
* Mise en place de traductions :
* Message de commit au format Conventional Commits :
* Mettre à jour Confluence :
* Documentation fonctionnelle sur confluence si feature :
* Listing du bug sur confluence si hotfix :
* Démo préparée si nécessaire :
 	
## Explication des critères ##

### Recetter sa feature sur les versions 8.x et 9.x ###
Tester son développement sur toutes les versions compatibles avec le module

### Coder en respectant la version de PHP 8.1 ###
Coder en respectant tous les standards de la version de PHP requise

### Pas de modification de comportement de fonction ###
Attention à ne pas modifier le comportement des fonctions déjà présentes

### Principe S.O.L.I.D ###
* http://afsy.fr/avent/2013/02-principes-stupid-solid-poo
* https://fr.wikipedia.org/wiki/SOLID_(informatique)

### Coding Style (PHP-CS-Fixer) ###
Respecter la configuration `.php-cs-fixer.dist.php` (règles `@Symfony`)

### Vérification du PrestaShop validator ###
* https://validator.prestashop.com/
Voir https://lengow.atlassian.net/wiki/pages/viewpage.action?pageId=81887234 pour identifiants

### Documentation Phpdoc au niveau du code ###
* https://www.phpdoc.org/docs/latest/index.html

### Mise en place de log ###
Indiquer si un log de maintenance a été mit en place dans le module

### Mise en place de traductions ###
Indiquer si une traduction a été mit en place dans le module pour la transférer sur Transifex

### Message de commit au format Conventional Commits ###
Le changelog est généré par release-please à partir des messages de commit : utiliser `type(scope): [TICKET-123] message`, avec le type `feat`, `fix`, `refactor` ou `misc` (voir `.github/release-please-config.json`)

### Mettre à jour Confluence ###
Renseigner le changelog dans Confluence :
* https://lengow.atlassian.net/wiki/display/MV/Versions+Prestashop

### Documentation sur Confluence si feature ###
* https://lengow.atlassian.net/wiki/pages/viewpage.action?pageId=90898507

### Listing du bug sur Confluence si hotfix ###
* https://lengow.atlassian.net/wiki/display/MV/Bugs+et+corrections+Prestashop

### Démo préparée si nécessaire ###
Indiquer si le développement effectué nécessite une démonstration 
