# **Architecture, Développement des Micro services et Déploiement**

## **Sommaire**
* **[Architecture](#markdown-header-Architecture)**
* **[Service Config](#markdown-header-service-config)**
* **[Service Eureka](#markdown-header-service-eureka)**
* **[Service Diplôme](#markdown-header-service-diplome)**
* **[Service Enseignant](#markdown-header-service-enseignant)**
* **[Service Services](#markdown-header-service-services)**
* **[Service Proxy](#markdown-header-service-proxy)**
* **[Déploiement](#markdown-header-deploiement)**
* **[Éxecution](#markdown-header-execution)**
* **[Listes des Mapping sur Swagger de Proxy](#markdown-header-listes-des-mapping-sur-swagger-de-proxy)**


## **Architecture**
![UsineLogiciel.png](https://bitbucket.org/repo/KEqbzg/images/1186313038-UsineLogiciel.png)

## **Service Config**
Le service config présentera les configuration de nos services tout d’abord nous présenterons son fichier application.properties:

![Screenshot from 2018-03-09 00.30.33.png](https://bitbucket.org/repo/KEqbzg/images/422464829-Screenshot%20from%202018-03-09%2000.30.33.png)

Nous présenterons dans un premier temp les propriétés pour un projet local et non déployé sur docker.
server.port désigne son port qui sera 8888
spring.profiles.active=native nous permettra d’utiliser la propriété suivante (search locations) celle-ci référence un dossier de configuration dans lequel nous aurons défini un fichier application.properties qui sera global pour tous les services nous aurons aussi des fichier de configuration pour chaque service qui pour notre projet sera offline-repository.

![Screenshot from 2018-03-09 09.06.33.png](https://bitbucket.org/repo/KEqbzg/images/2115313576-Screenshot%20from%202018-03-09%2009.06.33.png)

L’utilisation ce fichier implique aux autres fichier de changer le nom de leur fichier application.properties en bootstrap.properties, nous afficherons par la suite leurs contenues en décrivant le rôle de chaque proprietes.
Pour l'exécution de notre service config nous exécutons la classe suivante:

![Screenshot from 2018-03-09 00.31.08.png](https://bitbucket.org/repo/KEqbzg/images/3414433305-Screenshot%20from%202018-03-09%2000.31.08.png)

Avec l’annotation *@enableconfigserver* pour sa definition comme service de configuration, l’annotation *@springbootApplication* nécessaires pour chaque service, *@crossOrigin* pour des soucis d'accès pour l’interface graphique(pas nécessaire pour ce service).
Les dépendance pour ce service sont décrits dans ce pom.xml

![Screenshot from 2018-03-09 00.33.18.png](https://bitbucket.org/repo/KEqbzg/images/3059069273-Screenshot%20from%202018-03-09%2000.33.18.png)

## **Service Eureka**
Le service eureka nous servira de registre, ou il affichera chaque chaque service exposé avec un lien pour y accéder directement.
l’interface Eureka est la suivante:
![Screenshot from 2018-03-08 20.28.57.jpeg](https://bitbucket.org/repo/KEqbzg/images/3385813983-Screenshot%20from%202018-03-08%2020.28.57.jpeg)

Liste des services lancés:
![Screenshot from 2018-03-08 20.29.42.jpeg](https://bitbucket.org/repo/KEqbzg/images/3427681628-Screenshot%20from%202018-03-08%2020.29.42.jpeg)

pour arriver à ce résultat :
certaines propriétés seront indispensables dans les autres services. Nous nous intéresserons d’abord au propriété du service eureka

![Screenshot from 2018-03-09 00.34.16.png](https://bitbucket.org/repo/KEqbzg/images/1749037651-Screenshot%20from%202018-03-09%2000.34.16.png)

Pour les propriétés locales nous exposerons dans le port de base 8761
“*spring.cloud.config.uri*” imposera à notre service de chercher ses configurations dans le service config (si présente).
Les propriétés:


  *  eureka.client.fetch-registry= false 
  *  eureka.client.register-with-eureka= false” (Nous permettent de ne pas afficher le service registre”eureka” dans sa liste)
  *  eureka.instance.prefer-ip-address=true” (pour l’utilisation de l’adresse public d’eureka)
Le service eureka comportera une class main pour l'exécution avec l’annotation de base d’une application spring boot et une notation propre à lui comme ci-dessous:

![Screenshot from 2018-03-08 20.40.02.png](https://bitbucket.org/repo/KEqbzg/images/2614947394-Screenshot%20from%202018-03-08%2020.40.02.png)

Les dépendances utilisées dans le pom.xml sont les suivantes:

![Screenshot from 2018-03-08 20.46.25.png](https://bitbucket.org/repo/KEqbzg/images/2724558185-Screenshot%20from%202018-03-08%2020.46.25.png)


## **Service Diplome**
Notre service diplôme disposera de certains attributs dont idiplome comme clé-primaire et des attributs semestre,label … propres au fonctionnement du service en general le champ “***ueId***“ est un champ particulier car il nous permettra de simuler une relation one to many avec le service “services” sachant que notre architecture micro-services ne peut pas offrir la notion de clé étrangère “chaque service dispose de sa propre table dans sa propre bd".
(capture de l'entité diplôme ci-dessous)

![Screenshot from 2018-03-08 20.48.30.png](https://bitbucket.org/repo/KEqbzg/images/24521330-Screenshot%20from%202018-03-08%2020.48.30.png)

Nous utiliserons une classe configuration dans notre service pour permettre l’affichage de clé-primaire qui n’est pas fait de base dans une exposition en json dans nos ports.
notre class aura la configuration *@Configuration* et implémentera l’interface **RepositoryRestConfigurer** nous redéfinirons q’une seul méthode (ci-dessous):

![Screenshot from 2018-03-08 20.51.23.png](https://bitbucket.org/repo/KEqbzg/images/2238428246-Screenshot%20from%202018-03-08%2020.51.23.png)

Notre classe **DiplomeRepository** 
utilisera *@RepositoryRestResource* et implementera JpaRepository<Diplome, String> celle ci nous permettra de créer des méthodes lié à nos POJOS sans pour autant les redéfinir nous utiliserons une instance de cette classe dans la classe *DiplomeRestController*.

![Screenshot from 2018-03-08 20.57.17.png](https://bitbucket.org/repo/KEqbzg/images/2613521147-Screenshot%20from%202018-03-08%2020.57.17.png)

Nous définirons dans la classe *DiplomeRestController*  une instance *diplomerepository* et nous utiliserons ses méthodes (si nécessaire) suivant les mapping définis dans notre classe , notre classe devra avoir l’annotation *@RestController* et chaque mapping sera présenté de la manière suivante:

![Screenshot from 2018-03-08 20.59.19.png](https://bitbucket.org/repo/KEqbzg/images/884533606-Screenshot%20from%202018-03-08%2020.59.19.png)

Les propriété dans le fichier bootstrap.properties sont les suivantes:

![Screenshot from 2018-03-08 21.00.07.png](https://bitbucket.org/repo/KEqbzg/images/163736346-Screenshot%20from%202018-03-08%2021.00.07.png)

Nous donnons un exemple de l’utilisation de diplôme depuis son port en utilisant le mapping /diplomes qui affiche la liste des diplômes.

![Screenshot from 2018-03-08 21.01.30.png](https://bitbucket.org/repo/KEqbzg/images/2322178654-Screenshot%20from%202018-03-08%2021.01.30.png)

Les dépendances de diplôme qui seront similaires au service enseignants et services est le suivant:

![pomdiplome.png](https://bitbucket.org/repo/KEqbzg/images/406013000-pomdiplome.png)

Nous rappelons que la class main aura obligatoirement les annotations suivantes:
  *  @EnableJpaRepositories
  *  @EnableEurekaClient
  *  @SpringBootApplication
  *  @EnableAutoConfiguration


## **Service Enseignant**
Notre service Enseignant a comme attribut “*idEenseignant*” qui est la clé primaire, après le nom et le prénom d’un enseignant, est l’attribut “statut” qui définit un enseignant s’il est responsable, vacataire..etc

![Screenshot from 2018-03-08 23.46.32.png](https://bitbucket.org/repo/KEqbzg/images/3658414433-Screenshot%20from%202018-03-08%2023.46.32.png)

Après, ce service est exposé sur le port 2222, et on peut l’accéder par l’url :
*http://localhost:2222*

![Screenshot from 2018-03-08 23.48.36.png](https://bitbucket.org/repo/KEqbzg/images/3638553678-Screenshot%20from%202018-03-08%2023.48.36.png)

### La liste de Mapping: ###
On trouve dans la classe “***EnseignantRepository***” l’ensemble des API utilisés par le service:

![Screenshot from 2018-03-08 23.50.39.png](https://bitbucket.org/repo/KEqbzg/images/1685824468-Screenshot%20from%202018-03-08%2023.50.39.png)


Les mapping:
  *  /enseignants/{idEnseignant} => une méthode GET pour obtenir un enseignants par son id
  *  /addEnseignant => une méthode POST pour ajouter un enseignant
  *  /deleteEnseignants/{idEnseignant} => une méthode DELETE pour supprimer un enseignant par son id 
  *  /enseignants/info => une méthode PUT pour mettre à jour un enseignant

Teste d'exécution sur Swagger:
La requête d’ajouter un enseignant *http://localhost:2222/addEnseignant*

![Screenshot from 2018-03-08 23.53.50.png](https://bitbucket.org/repo/KEqbzg/images/2517342782-Screenshot%20from%202018-03-08%2023.53.50.png)

La requête d’afficher un seignant by id:* http://localhost:2222/enseignants/10*

![Screenshot from 2018-03-08 23.54.56.png](https://bitbucket.org/repo/KEqbzg/images/2989412113-Screenshot%20from%202018-03-08%2023.54.56.png)

La requête de supprimer un enseignant: *http://localhost:2222/deleteEnseignants/10*

![Screenshot from 2018-03-08 23.56.03.png](https://bitbucket.org/repo/KEqbzg/images/557773323-Screenshot%20from%202018-03-08%2023.56.03.png)

Le fichier de propriété de ce service: bootsrap.properties:

![Screenshot from 2018-03-08 23.56.43.png](https://bitbucket.org/repo/KEqbzg/images/3621378702-Screenshot%20from%202018-03-08%2023.56.43.png)

Où on le donne un port par “server.port” et on le nomme par “*enseignant-service*”, et après on le donne les deux URL des deux services de configuration et de registre (eureka).


## **Service Services**
Pour le service ”Services” nous avons les mêmes étapes étudiées dans les précédents service nous aurons  l’entité  comme ci-dessous:

![Screenshot from 2018-03-08 23.59.02.png](https://bitbucket.org/repo/KEqbzg/images/2872861564-Screenshot%20from%202018-03-08%2023.59.02.png)

son fichier de propriétés est le suivant:

![Screenshot from 2018-03-08 23.59.33.png](https://bitbucket.org/repo/KEqbzg/images/2093813746-Screenshot%20from%202018-03-08%2023.59.33.png)


## **Service Proxy**

Afin de configurer notre serveur Zuul, nous allons utiliser Spring Boot et Spring Cloud et les annotations qui ont été créées : *@EnableZuulProxy*. 
Cet annotations est présente dans le module **spring-cloud-starter-zuul**.

Voici à quoi ressemble le main de notre serveur Proxy (Zuul) :

![Screenshot from 2018-03-09 00.02.11.png](https://bitbucket.org/repo/KEqbzg/images/134665082-Screenshot%20from%202018-03-09%2000.02.11.png)

On trouve aussi l’annotation: *@EnableFeignClients*
Spring Cloud Feign fonctionne sur un principe déclaratif. En effet il faut déclarer les interfaces de service REST au niveau du client et utiliser ces interfaces pour faire les appels de requêtes dans le programme.
Avec cette approche déclarative, les développeurs n'ont pas besoin d'entrer dans les détails des API de niveau HTTP fournies par *RestTemplate*. Selon le projet il peut être meilleur d’utiliser directement RestTemplate.

![Screenshot from 2018-03-09 00.03.30.png](https://bitbucket.org/repo/KEqbzg/images/3950097466-Screenshot%20from%202018-03-09%2000.03.30.png)

**@FeignClient**(url=URL)  indique à Spring de créer un client REST basé sur une interface fournie. La valeur de URL indique l'URL réelle ou le service tourne. Nous devons indiquer à Spring que les clients Feign existent dans l'application *SpringBoot* pour qu’ils soient scannés et découverts. Cela sera fait en ajoutant **@EnableFeignClients** au niveau de la classe de lancement du micro-service.

Exemple:

![Screenshot from 2018-03-09 00.04.37.png](https://bitbucket.org/repo/KEqbzg/images/3796308527-Screenshot%20from%202018-03-09%2000.04.37.png)

Ensuite: Maintenant que nous avons une architecture il nous faut gérer la charge sur les instances des micro-services et c’est là qu’intervient Spring-Ribbon. Il permet d’équilibrer la charge sur les différentes instances des miro-services.

Pour utiliser Spring Ribbon il nous faut ajouter la dépendance suivante dans le pom.xml :

![Screenshot from 2018-03-09 00.05.23.png](https://bitbucket.org/repo/KEqbzg/images/3098739720-Screenshot%20from%202018-03-09%2000.05.23.png)

Dans le fichier bootstrap.properties du micro service il faut ajouter *ribbon.eureka.enabled=true*. 
Ensuite il faut enregistrer la passerelle sur Eureka en ajoutant les propriétés requises des autres services équilibrer la charge sur les différentes instances 

![Screenshot from 2018-03-09 00.06.07.png](https://bitbucket.org/repo/KEqbzg/images/2817868901-Screenshot%20from%202018-03-09%2000.06.07.png)

Après on ajoute une classe IntegrationClient où on instance les feignclients (diplomeClient, serviceClient, enseignantClient)
et on implémente les fonction pour les utiliser dans les mapping

![Screenshot from 2018-03-09 00.06.58.png](https://bitbucket.org/repo/KEqbzg/images/1958830193-Screenshot%20from%202018-03-09%2000.06.58.png)

Dans cette classe on trouve ces annotation:
L'annotation *@Component* est un stéréotype et est utilisée au niveau de la classe qui fait de la classe un composant. Ces classes sont éligibles pour la détection automatique via l'analyse du chemin de classe.
Le *@HystrixCommand* est fourni par une bibliothèque contrib Netflix appelée "javanica". Spring Cloud enroule automatiquement les Beans Spring avec cette annotation dans un proxy connecté au disjoncteur Hystrix. Le disjoncteur calcule quand ouvrir et fermer le circuit et que faire en cas de panne.

### La liste des mapping de proxy: ###

![Screenshot from 2018-03-09 00.08.29.png](https://bitbucket.org/repo/KEqbzg/images/1733275877-Screenshot%20from%202018-03-09%2000.08.29.png)

![Screenshot from 2018-03-09 00.09.17.png](https://bitbucket.org/repo/KEqbzg/images/2317833442-Screenshot%20from%202018-03-09%2000.09.17.png)

Après pour réussir les mapping qui utilisent les éntités “Diplome”, “Enseignant” et “Service”
on crée des entité de la meme structure dans le proxy:

![Screenshot from 2018-03-09 00.10.02.png](https://bitbucket.org/repo/KEqbzg/images/937178891-Screenshot%20from%202018-03-09%2000.10.02.png)


## **Déploiement **

Apres le développement des micro-services, on les déploient sur docker comme des images et on utilise un port pour les exposer. 
Exemple *Dockerfile* de Proxy:

![Screenshot from 2018-03-09 00.12.52.png](https://bitbucket.org/repo/KEqbzg/images/84890092-Screenshot%20from%202018-03-09%2000.12.52.png)

On utilise une image existante dans de DockerHub “openjdk:8-jre-alpine” ,  on copie le jar du projet (généré par maven) et par la commande:
*ENTRYPOINT exec java -jar /opt/proxy…. .jar* on lance le jar dès le lancement de l’image.

Précédemment, nous avons procédé à la création de chaque image et nous avons ensuite créé les conteneurs associés. Toutes ces tâches ont été réalisées via les commandes docker pull, docker build et docker run. Comme nous avons pu le constater, cela reste utilisable quand il y a peu de conteneurs, mais lorsqu'il y a plus de deux conteneurs cela devient difficile de tout gérer. C'est pour cette raison que nous allons employer l'outil ***Docker Compose***.

![Screenshot from 2018-03-09 00.14.23.png](https://bitbucket.org/repo/KEqbzg/images/2587549366-Screenshot%20from%202018-03-09%2000.14.23.png)

La on cite tous les services qu’on a : config, diplome…
Pour chaque service, on a la commande:

  *  *build* => Qui build l’image par son Dockerfile
  *  *image* => On donne un nom à l’image
  *  *ports* => On donne un port pour que l’image soit exposé sur le conteneur, et un port de hote
  *  *hostname* => On renomme l’ipAdress du conteneur par un hostname, pour qu’il soit accessible par le proxy 
  *  *depends_on* => Exprime la Dépendance entre les services


## **Éxecution **
On a créé un scipt *mvn.sh* qui lance compile tout les services: ./mvn.sh

![Screenshot from 2018-03-09 00.19.22.png](https://bitbucket.org/repo/KEqbzg/images/2690109038-Screenshot%20from%202018-03-09%2000.19.22.png)

ensuite on lance les services par la commande *docker-compose up* :

![Screenshot from 2018-03-09 00.21.15.png](https://bitbucket.org/repo/KEqbzg/images/1312705845-Screenshot%20from%202018-03-09%2000.21.15.png)

La liste des URL des services:

  *  EUREKA-SERVICE: http://localhost:8761/
  *  DIPLOME-SERVICE	http://localhost:3333/
  *  ENSEIGNANT-SERVICE: http://localhost:2222/
  *  SERVICES-SERVICE: http://localhost:1111/
  *  PROXY-SERVICE: http://localhost:9999/	

## **Listes des Mapping sur Swagger de Proxy**

![Screenshot from 2018-03-09 00.26.03.png](https://bitbucket.org/repo/KEqbzg/images/23002682-Screenshot%20from%202018-03-09%2000.26.03.png)
