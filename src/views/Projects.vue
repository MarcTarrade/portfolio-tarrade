<script>
import CalendarIcon from '@/components/icons/CalendarIcon.vue';
import LinkIcon from '@/components/icons/LinkIcon.vue';
import Modal from '@/components/Modal.vue';
import { onMounted, watch } from 'vue';
import { useRoute } from 'vue-router';

export default {
    components: {
        CalendarIcon,
        Modal,
        LinkIcon
    },
    watch: {
        openModalIndex(newVal) {
            if (newVal == null) {
                this.$router.push({ query: {}});
                return;
            }
            let project = this.projects[newVal]
            this.$router.push({ query: { project: project.slug } });
        }
    },
    data() {
        return {
            openModalIndex: null,
            projects: [
            {
                slug: `cloud-active-defense`,
                title: `Cloud Active Defense`,
                image: `SunDEW_logo.png`,
                date: `2024-2026`,
                presentation: `Cloud Active Defense est un outil open source de cyber deception qui permet de déployer des leurres (de type honeytokens) directement au sein d'applications cloud afin de les protéger. 
                Plutôt que de se limiter à une défense périmétrique ou réactive, il piège l'attaquant en lui présentant de fausses ressources qui paraissent exploitables.<br><br>
                Le principe repose sur trois étapes :<br>
                - <b>Injection</b> : un leurre est inséré dans l'application cliente.<br>
                - <b>Détection</b> : toute interaction avec ce leurre est par nature suspecte, ce qui  limite fortement les faux positifs, puisqu'un utilisateur légitime n'a aucune raison d'y toucher.<br>
                - <b>Réponse</b> : une alerte est générée et l'attaquant peut être bloqué automatiquement (liste noire) pour empêcher toute récidive.<br><br>
                Chacune de ces étapes est entièrement configurable via une interface web : le leurre à injecter, la règle de détection de l'activité suspecte et la réaction à adopter en cas d'attaque. 
                L'API sous-jacente permet également à des utilisateurs plus avancés d'intégrer l'outil dans leur environnement existant.<br><br>
                Ce projet a été mené au sein de SAP Security Research, l'équipe de recherche cybersécurité du groupe, et plus précisément dans l'équipe SunDEW, spécialisée dans les solutions fondées sur la tromperie. 
                Son nom fait référence au droséra (sundew), une plante qui attire les insectes avec son nectar avant de les capturer, à l'image d'un leurre. 
                Cloud Active Defense a été développé pendant deux ans, dans le cadre de mon alternance chez SAP et de mon mastère en ingénierie logicielle à l'ISCOD.
                `,
                objectives: `Dans un contexte où la cybersécurité devient de plus en plus critique et également automatisée avec l'Intelligence Artificielle, l'équipe de SunDEW a eu l'idée de développer une solution de cybersécurité basée sur la tromperie.
                    L'idée de protéger par la tromperie est de créer des leurres qu'un utilisateur lambda ne pourrait pas détecter, mais qui sont suffisamment crédibles pour tromper un attaquant en simulant des failles très basiques mais encore très repandue aujourd'hui.
                    Ainsi, lorsqu'un attaquant tente d'exploiter un leurre, nous sommes quasiment certains qu'il s'agit d'une attaque et non d'un utilisateur légitime.
                    Cloud Active Defense permet de protéger des applications existantes sans nécessiter de modification de leur code.
                    L’objectif est donc de sécuriser ces applications grâce à des leurres qui simulent des vulnérabilités (sans n'avoir aucun réel effet) et attirent les attaquants à pirater une application en passant par ces leurres afin de:<br>
                    - Détecter leurs tentatives, <br>
                    - Les identifier, <br>
                    - Créer une alerte pour l'administrateur de l'application et d'une équipe de sécurité, <br>
                    - Et éventuellement de les bloquer instantanément (liste noire).<br><br>

                    Pour le second objectif, il s’agit aussi de fournir aux utilisateurs une solution de sécurité efficace et facile à configurer pour n'importe qui même quelqu'un qui n'a pas de connaissances techniques en cybersécurité et tout en minimisant les risques pour l’application protégée sans créer de dérives ou de réelles vulnérabilités.
                    La solution doit aussi simplifier au maximum le déploiement et la maintenance dans le cloud, sans intervention de l’utilisateur grâce à l'automatisation de nombreuses tâches.<br><br>
                    
                    Le dernier objectif est, d'au-delà de bloquer les attaquants, de pouvoir les piéger dans un clone factice de la réelle application et d'étudier leurs comportements afin de mieux comprendre leurs méthodes et d'ensuite renforcer la sécurité des applications cloud grâce aux données collectées.`,
                challenges: `
                    L’enjeu principal du projet est de protéger des applications, principalement web, hébergées dans le cloud, des attaques possibles grâce à notre système d'injection de leurres pour empêcher les attaquants de compromettre l’application .
                    Un autre enjeu est de permettre aux utilisateurs de configurer et déployer facilement Cloud Active Defense sans modifier leur code existant pour plus de facilité.
                    Il faut également créer une interface intuitive permettant à une personne non technique de configurer les leurres, la détection de potentielles attaques, la gestion des alertes et la réponse aux attaques.<br><br>
                    
                    Le risque majeur ici, est de compromettre la sécurité ou la stabilité de l’application protégée, en effet l'injection des leurres peut potentiellement créer de nouvelles failles, ce qui pourrait permettre à un attaquant de les exploiter. 
                    Aussi le risque que le système d'injection de leurre créer une certaine latence dans l'application protégée (dépendant également du nombre de leurres à injecter) est important, cela pourrait impacter l'expérience utilisateur.`,
                steps: [
                {
                    title: "Optimisation du prototype d'injection de leurres",
                    description:`Une des premières étapes du projet fut l'optimisation du prototype (reverse-proxy) qui permet d'analyser les différentes requêtes de l'application protégée, et donc d'injecter des leurres. 
                    L'équipe avait déjà un prototype fonctionnel développé par un stagiaire présent pendant quelque mois seulement, mais il n’était pas encore suffisamment stable pour être utilisé dans un environnement de production. 
                    Mon premier objectif a donc été de le rendre plus robuste, fiable et de corrigés les nombreux bugs encore présents.`,},
  
                {
                    title: "Ajout d’un pipeline FluentD de récupération d’alerte",
                    description:`Une fois que le prototype était fonctionnel, il fallait mettre en place un pipeline de récupération des alertes générées par la partie détection.
                    Pour l'instant les alertes générées par le proxy d'injection de leurres étaient simplement affichées dans la console, ce qui n’était pas exploitable pour un usage réel.<br><br>

                    Pour cela, j'ai mis en place un pipeline grâce à l'outil open-source FluentD qui permet de récupérer des logs d'un point A et de les envoyer vers un point B.
                    Dans ce cas précis, le point A est le proxy d'injection de leurres et le point B est un service de gestion des alertes (Loki). 
                    J'ai donc également configurer l'installation de Loki en plus de la pipeline pour créer un point d'entrée ou sont envoyées les alertes.
                    Ce service nous permettra alors de centraliser toutes les alertes au même endroit.`,
                },
                {
                    title: "Conception de l'architecture du projet",
                    description:`Maintenant que le cœur du projet est en place, il nous fallait réfléchir à l'architecture globale du système.
                    Mon tuteur d'alternance étant expert en cybersécurité, a dirigé plusieurs sessions de Threat Modeling pendant une semaine pour définir les menaces et les contraintes de sécurité du projet.
                    Le Threat Modeling est une méthode de conception qui consiste à identifier les menaces potentielles et les contraintes de sécurité d'un système pour mieux anticiper les risques.<br><br>
                    Grâce à ces sessions, nous avons pu définir les différentes menaces et contraintes de sécurité du projet, ce qui nous a permis de concevoir une architecture robuste et sécurisée pour l'application et éviter tout problème en amont.
                    Nous avons donc décidé de créer notre propre application (controlpanel) pour gérer le proxy d'injection de leurre qui permettra de gérer les différents paramètres de l'application la configuration d'injection, de détection, d'alertes et de blocage et le déploiement simplifier pour son application cloud.<br><br>
                    Nous aurons donc plusieurs services: <br>
                    - Le proxy d'injection de leurres, <br>
                    - L'API de gestion du controlpanel, <br>
                    - L'interface utilisateur pour configurer le proxy d'injection de leurre et consulter les alertes, <br>
                    - La base de données pour stocker les informations de configuration et les alertes générées par le proxy d’injection de leurres. <br>
                    - Un service pour déployer automatiquement le proxy de leurres dans le cloud du client à partir de l'interface utilisateur (deployment manager). <br>
                    - Un outil d'authentification et d'autorisation pour gérer les utilisateurs du controlpanel (Keycloak). <br>
                    - FluentD pour récupérer les alertes générées par le proxy d’injection de leurres et les envoyer vers notre application. <br><br>
                    
                    Nous avons également décidé d'abandonner le service de gestion des alertes (Loki) pour le remplacer par notre propre service de gestion des alertes, car nous avons estimé que cela serait plus simple de regrouper et centraliser toutes les fonctionnalités au même endroit donc dans le controlpanel.`,
                },
                {
                    title: "Développement de l'API Node pour le controlpanel",
                    description:`Le premier pas vers le développement du controlpanel a été le développement de l'API avec NodeJS et le framework Express. 
                    Cette API sera le point d'entrée pour configurer et stocker les informations de configuration du proxy d’injection de leurres, pour récupérer les alertes générées et pour que le proxy d'injection de leurres puisse récupérer la configuration définie par l'utilisateur.<br><br>

                    Le but de l'API est non seulement d'être utilisé par notre interface utilisateur, mais aussi de permettre à des utilisateurs plus expérimentés, en développement, souhaitant intégrer l'application dans leur environnement existant.
                    En parallèle du développement de l'API, j'ai également configuré un serveur de base de données PostgreSQL auquel l'API pourra se connecter pour stocker toutes les informations nécessaires.<br><br>

                    Suite à la conception de l'API, j'ai été amené à la documenter avec Swagger afin de permettre aux utilisateurs de comprendre comment l'utiliser l'API et de faciliter son intégration dans d'autres applications.<br>
                    Pour l'instant cette API n'a pas de système d'authentification, mais il est prévu d'en ajouter un ainsi qu'un système d'autorisation pour sécuriser l'accès aux différentes routes avec plusieurs rôles et permissions en fonction des actions que l'utilisateur souhaite effectuer.
                    `,
                },
                {
                    title: "Développement de l'interface utilisateur",
                    description:`L'interface utilisateur est l'élément central du controlpanel, car c'est elle qui permettra aux utilisateurs de configurer le proxy d’injection de leurres, de consulter les alertes générées et plus tard gérer le déploiement dans le cloud.
                    Notre choix s'est orienté vers Angular car SAP conseille ce framework pour le développement d'interface.<br><br>
                    J'ai donc développé l'interface utilisateur avec Angular, pour créer une interface moderne et responsive.
                    L'objectif principal de l'interface était de permettre à n'importe quel utilisateur, même non technique, de configurer facilement le proxy d’injection de leurres, de consulter les alertes générées et de pouvoir créer des leurres et ajouter une détection performante sans connaissances techniques.<br><br>
                    De même que pour l'API il n'y avait pas de système d'authentification pour l'instant, mais il est prévu d'ajouter un système d'authentification et d'autorisation pour sécuriser l'accès à l'interface utilisateur avec plusieurs rôles et permissions en fonction des actions que l'utilisateur souhaite effectuer.
                    `,
                },
                {
                    title: "Conteneurisation de l'application",
                    description:`Pour faciliter le déploiement de l'application, j'ai conteneurisé l'ensemble des services avec Docker.
                    Cette approche permet de simplifier le déploiement de l'application, de garantir sa portabilité et de faciliter son maintien.<br><br>
                    J'ai également créé un docker-compose pour faciliter le lancement de l'application en local, ce qui permet aux utilisateurs de tester l'application sans avoir à installer et configurer chaque service individuellement.
                    Tout est donc pré-configuré pour que l'utilisateur n'ait qu'à lancer un seul fichier docker-compose pour lancer l'application complète.
                    `,
                },
                {
                    title: "Publication du projet sur GitHub en open-source",
                    description:`
                    Une fois une première version fonctionnelle du projet, nous avons décidé de publier le projet sur GitHub en open-source afin de permettre à d'autres développeurs et chercheurs en cybersécurité de contribuer au projet, de l'utiliser et de l'améliorer.
                    Étant donné que le projet fait partie de l'équipe de recherche et développement de SAP, le dépôt est public et fait également partie de l'organisation GitHub de SAP, ce qui permet pour le projet d'avoir plus de visibilité et de crédibilité.<br><br>
                    Suite à la publication du projet, nous avons également commencé à recevoir des retours d'utilisateurs, ce qui nous a permis d'améliorer le projet en appliquant certaines idées de la communauté et de corriger certains bugs.
                    `,
                },
                {
                    title: "Conception de tests unitaires",
                    description:`
                    Pour garantir la qualité du code et la stabilité du proxy d'injection de leurres, nous avons mis en place des tests unitaires.
                    Ces tests permettent de vérifier, avec des configurations prédéfinies dans les tests, que toutes les fonctionnalités du proxy d'injection de leurres fonctionnent correctement et que les modifications apportées au code n'ont pas introduit de régressions.
                    Les différentes fonctionnalités sont:<br>
                    - L'injection de leurres dans un cookie, header ou dans le corps de la requête, <br>
                    - La détection d'une attaque sur un leurre, <br>
                    - Le bon fonctionnement du blocage d'un attaquant après une attaque sur un leurre <br><br>
                    Également des tests concernant la charge et la performance du proxy d'injection de leurres ont été mis en place pour vérifier que le proxy pouvait supporter un certain nombre de requêtes simultanées sans ralentir l'application protégée.
                    `,
                },
                {
                    title: "Mise en place de pipelines d’intégration continue avec GitHub Actions",
                    description:`
                    Suite au développement des tests unitaires, j'ai mis en place des pipelines d’intégration continue avec GitHub Actions pour automatiser l’exécution des tests unitaires à chaque modification du code.
                    Cela permet de détecter rapidement les éventuelles régressions et de garantir la qualité du code.
                    `,
                },
                {
                    title: "Mise en place de pipeline de déploiement continu avec GitHub Actions",
                    description:`
                    Pour faciliter le déploiement de l'application par la suite et mettre à disposition des images Docker, j'ai mis en place un pipeline de déploiement continu avec GitHub Actions.
                    Ce pipeline permet de générer automatiquement les images Docker à chaque nouvelle version du projet et de les publier sur GitHub Registry, ce qui permet aux utilisateurs de récupérer facilement les images pour déployer l'application dans leur propre environnement cloud mais également nous permettre de configurer notre déploiement cloud sans utiliser par un service privé.<br>
                    GitHub Registry est un service de registre d'images Docker intégré à GitHub, ce qui permet de stocker et de gérer les images Docker directement dans l'organisation GitHub du projet.
                `,},
                {
                    title: "Déploiement de l'application dans le cloud",
                    description:`
                    Maintenant que tout le projet est fonctionnel et préparé pour être mis en production, nous avons décidé de déployer l'application dans le cloud pour permettre aux utilisateurs de tester l'application sans avoir à la déployer eux-mêmes.
                    Nous avons choisi de déployer l'application sur SAP BTP, une plateforme cloud de SAP qui permet de déployer des applications conteneurisées et de gérer leur cycle de vie.
                    Le choix de SAP BTP est assez logique puisqu'il s'agit d'un produit SAP, en décidant de déployer notre application sur cette plateforme permet aussi de promouvoir la plateforme.<br><br>
                    Le déploiement de l'application dans le cloud a été réalisé en utilisant Helm, un outil de gestion de packages pour Kubernetes qui permet de simplifier le déploiement et la gestion des applications conteneurisées.`
                },
                {
                    title: "Ajout de l'authentification",
                    description:`Notre application controlpanel n'avait pour l'instant pas de système d'authentification et d'autorisation, ce qui permettait à n'importe qui d'accéder à l'application et d'avoir accès à toutes les fonctionnalités sans restriction.
                    Notre choix s'est donc porté sur Keycloak, un outil open-source de gestion d'identité et d'accès qui permet de gérer les utilisateurs, les rôles et les permissions.
                    Dans le cadre du controlpanel, nous avons décidé de seulement pouvoir créer un seul compte administrateur pour l'instant, qui aura accès à toutes les fonctionnalités de l'application.
                    L'authentification est donc obligatoire pour accéder au controlpanel, que ce soit coté interface utilisateur ou coté API et les utilisateurs devront créer un compte pour y accéder (seulement localement).<br><br>
                    Nous avons aussi remarqué qu'aucune solution d'authentification n'avait encore été mise en place pour le proxy d'injection de leurres.
                    Cela représente un risque de sécurité important, car n'importe qui pourrait accéder au proxy et modifier sa configuration ou récupérer les alertes générées.
                    C'est pourquoi une clé d'API peut-être soit générée par l'utilisateur dans le controlpanel, soit définie manuellement dans le fichier de configuration du proxy d'injection de leurres.
                    `
                },
                {
                    title: "Déploiement automatique du proxy de leurres dans le cloud",
                    description:`Il nous restait encore un problème majeur à résoudre, comment permettre aux utilisateurs de déployer facilement le proxy d’injection de leurres dans le cloud sans avoir à se soucier de la configuration et du déploiement.
                    Pour cela, nous avons réfléchi à plusieurs solutions pour avoir accès au cloud du client sans avoir à lui demander de nous fournir ses identifiants ou d'avoir un accès direct à son cloud, tout en garantissant la sécurité de l'application du client.
                    J'ai donc pu trouver une solution assez simple et efficace avec le moindre risque concernant la sécurité du cloud du client, qui consiste à générer un script qui va lui-même générer un accès temporaire au cloud du client pour déployer le proxy d’injection de leurres dans son cloud.
                    Tout ceci fonctionne grâce à un nouveau service que j'ai développé, le deployment manager.<br><br>
                    Le deployment manager s'occupera donc de toute la partie installation et gestion du proxy d’injection de leurres dans le cloud du client automatiquement, en utilisant les informations de configuration définies par l'utilisateur dans le controlpanel.
                    En effet, le controlpanel communiquera directement avec le deployment manager pour lui fournir les informations nécessaires au déploiement du proxy d’injection de leurres dans le cloud du client.<br><br>
                    Le but est que l'utilisateur n'ait qu'à cliquer sur un bouton pour tout déployer dans son cloud, sans avoir à se soucier de quoi que ce soit.
                    Une interface dans le controlpanel permettra à l'utilisateur de suivre l'état du déploiement et de savoir si tout s'est bien passé, si une erreur est survenue et quelles applications sont protégées ou ont besoin d'être protégés.
                    `,
                },
                {
                    title: "Création d'un module communautaire dans SAP BTP Kyma",
                    description:`
                    Pendant le développement du projet, nous avons également été contactés par l'équipe de SAP BTP qui ont été très intéressé par notre travail et nous ont donc proposé de créer un module communautaire.<br>
                    Un module communautaire correspond à une application prête à être déployée sur SAP BTP qui a été développé par la communauté du cloud.
                    Un module peut correspondre par exemple à un système de logging, un système de monitoring ou encore un système de sécurité comme Cloud Active Defense.
                    Ce fut pour nous une excellente opportunité pour nous de promouvoir notre projet et de le rendre accessible à un plus grand nombre d'utilisateurs.
                    Avoir notre projet directement intégré dans SAP BTP Kyma permettrait de le rendre encore plus accessible aux utilisateurs et de leur permettre de le configurer directement via l’interface utilisateur de SAP BTP Kyma.
                    <br><br>
                    J'ai donc travaillé avec les équipes de SAP BTP à la mise en place de ce module communautaire.
                    Pour cela, j'ai dû créer un operateur Kubernetes qui est un composant très puissant qui permet de gérer le cycle de vie d'une application, que ce soit le déploiement, vérifier le bon fonctionnement automatiquement, etc...
                    `,
                },
                {
                    title: "Réalisation d’un prototype de clone de l’application protégée",
                    description:`Une des dernières étapes du projet a été la réalisation d’un prototype permettant de cloner une application cliente afin d’y piéger les attaquants et d'étudier leurs comportements.
                    L’objectif est de pouvoir créer un clone crédible de l’application protégée, où un attaquant sera pris au piège lorsqu'il déclenchera un des leurres présents dans l'application protégée sans qu'il ne s'en rende compte.
                    J'ai exploré plusieurs pistes pour réaliser ce prototype, notamment en créant des scripts qui permettent de copier les pages d'une application web ou encore en utilisant l'Intelligence Artificielle.<br><br>
                    Ma première approche a été de créer un script qui permet de copier les pages d'une application web et de les stocker dans un dossier, puis de les servir via un serveur web.
                    Cette approche a permis de créer un clone fonctionnel de l'application protégée, mais elle n'était pas très crédible car les données étaient statiques et ne reflétaient pas la réalité de l'application protégée.
                    Également le clone n'était pas toujours complet, certaines pages étaient manquantes et le script été aussi très difficile à adapter aux différents contextes.<br><br>
                    Ma seconde approche a été d'utiliser l'Intelligence Artificielle pour générer un clone crédible de l'application protégée.
                    De cette manière, l'Intelligence Artificielle peut plus facilement s'adapter aux différents contextes au contraire du script.
                    Aussi l'Intelligence Artificielle générait moins de page manquante ce qui nous a permis d'avoir un clone bien plus complet.<br><br>
                    Aujourd'hui cette étape de création d'un clone n'est pas encore finalisée, mais un premier prototype est fonctionnel et permet de créer un clone d'une application.`,
                
                }],
                actors: `
                Ce projet s’est déroulé en contexte réel d’entreprise, au sein de l'équipe de recherche et développement de SAP, security research.
                Notre équipe pour ce projet était composée de moi-même, en tant que développeur logiciel, et de mon tuteur d'alternance, expert en cybersécurité chez SAP.
                Pour ce projet, j'ai participé à toutes les étapes du projet, de la création de l'architecture au déploiement dans le cloud, en passant par la création de la maquette, le développement du controlpanel, la configuration du déploiement, etc...<br><br>
                La plupart des étapes du projet ont été réalisées en collaboration avec mon tuteur d'alternance, qui m'a guidé et conseillé tout au long du projet à travers des réunions hebdomadaires pour se synchroniser sur l'avancée du projet.<br><br>
                J'ai également travaillé en étroite collaboration avec l'équipe de SAP BTP pour configurer notre projet en tant que module communautaire et également pour déployer notre projet dans SAP BTP comme module communautaire accessible à tous.
                `,
                result: `
                Sur le plan personnel, ce projet m’a permis de monter significativement en compétences sur des technologies que je ne maîtrisais pas auparavant.
                Par exemple: Angular, Docker, Kubernetes ou encore Keycloak, mais également de découvrir le domaine de la cybersécurité qui ne m'était pas familier et ainsi que les bonnes pratiques de développement concernant les règles de sécurité.
                Ce projet m’a également permis de travailler sur un projet concret et de mettre en pratique mes connaissances théoriques, tout en développant des compétences transversales comme la communication, l’autonomie et la capacité d’auto-formation.<br><br>
                Pour l’entreprise, il représente une réelle plus-value en tant que produit open source de cybersécurité et sert de levier d’attractivité pour sa plateforme cloud, puisque l’application peut être déployée sur SAP BTP grâce à son module communautaire et aussi avec la configuration Helm.
                Le projet est aujourd’hui fonctionnel et permet de protéger des applications cloud existantes.
                Facile à déployer, que ce soit via la configuration Helm ou l’interface utilisateur de SAP BTP Kyma (module communautaire), il permet aux utilisateurs de configurer les leurres, de détecter des attaques et de consulter les alertes générées par les attaques.
                L’application est également open source et disponible sur un dépôt GitHub public de l’entreprise.`,
                project_link: `https://github.com/SAP/cloud-active-defense`,
                next: `La prochaine étape serait d’ajouter un clone crédible de l’application protégée à partir du prototype déjà créé.
                    Ce clone perfectionné pourrait modifier les données du site en les remplaçant par des informations fictives, mais cohérentes.
                    Cette approche permettrait de piéger les attaquants en les redirigeant vers ce clone et de mieux comprendre leurs comportements sans exposer les données réelles.<br><br>
                    Un autre axe d'amélioration serait d'ajouter une bibliothèque de leurre déjà configuré et prêt à l'emploi.
                    Également une marketplace de leurres, où les utilisateurs pourraient partager et télécharger des leurres créés par d'autres utilisateurs, ce qui permettrait d'enrichir la bibliothèque de leurres disponibles et de renforcer la sécurité des applications protégées.`,
                critique: `
                Le projet est aujourd’hui bien avancé et l’idée de base est pleinement implémentée (leurres, détection, consultation des alertes, configuration, etc...).
                Ainsi l’application est fonctionnelle et permet de protéger des applications cloud existantes, mais est aussi ouverte à des améliorations et des évolutions futures.
                Certains axes d’amélioration restent à explorer, notamment la possibilité pour les utilisateurs de générer eux-mêmes un clone de leur application grâce à la fonctionnalité de clonage encore à l'état de prototype.<br><br>
                Grâce à ce projet, j’ai pu découvrir beaucoup de nouvelles technologies que je maîtrise désormais et qui ont fortement contribué à ma montée en compétences.
                Notamment des compétences de développement web avec Angular, Node.js, en DevOps avec Docker, Kubernetes et le cloud, mais également des compétences en cybersécurité.`,
                skills: [
                    {
                        name: "Angular", 
                        link: "/skills?skill=angular",
                        image: 'Angular_logo.svg.png'
                    }, 
                    {
                        name: "Node.js", 
                        link: "/skills?skill=nodejs",
                        image: 'nodejs_logo.svg'
                    }, 
                    {
                        name: "Docker", 
                        link: "/skills?skill=docker",
                        image: 'docker_logo.png'
                    }, 
                    {
                        name: "Kubernetes", 
                        link: "/skills?skill=kubernetes",
                        image: 'k8s_logo.png'
                    },
                    {
                        name: "Autonomie", 
                        link: "/skills?skill=autonomie",
                        image: 'autonomie.png'
                    },
                    {
                        name: "Capacité d'auto-formation", 
                        link: "/skills?skill=auto-formation",
                        image: 'autoformation.png'
                    }, 
                    {
                        name: "Communication",
                        link: "/skills?skill=communication",
                        image: 'communication.png'
                    }
                ],
                
            },
            {
                slug: `portfolio`,
                title: `Portfolio`,
                image: `portfolio_screen.jpg`,
                date: `2026`,
                presentation: `
                Mon portfolio est une application web développée avec Vue.js, le but ici est d'avoir un site vitrine permettant de présenter mon profil de développeur, ainsi que mes compétences acquises pendant mes expériences, mes différentes réalisations, mes formations tout comme mon parcours professionnel.
                Ce portfolio a été conçu comme un support de présentation à la fois personnel et technique, permettant de mettre en avant mon évolution en tant que développeur pendant mon parcours, mes acquis et les projets sur lesquels j’ai travaillé.<br><br>
                Au-delà de la présentation de mon profil, le portfolio a également pour objectif de démontrer mes compétences techniques en développement web, notamment avec Vue.js, ainsi que ma capacité à concevoir une interface utilisateur cohérente et agréable à parcourir.
                `,
                objectives: `
                Dans le cadre de mon mastère en ingénierie logicielle à l’ISCOD, j’ai développé ce portfolio pour créer un espace de présentation adapté à un usage professionnel.
                Des consignes précises m’ont été données par l’ISCOD pour la réalisation de ce projet, notamment sur la structure du site, le contenu à présenter et les fonctionnalités à intégrer.<br><br>
                L’objectif est de mettre en valeur mes compétences techniques et non techniques, d’exposer mes projets de façon organisée et de présenter mon parcours.
                Chacune des sections du portfolio a été pensée pour répondre à un objectif précis, tout en respectant les consignes de l’ISCOD<br><br>
                Le second objectif est aussi de proposer une expérience de navigation fluide, responsive et cohérente, à la fois pour les recruteurs et pour les personnes qui souhaitent découvrir mon parcours.
                `,
                challenges: `
                L'enjeu de mon portfolio est de réussir à transmettre un maximum d’informations utiles et d'ajouter le plus de détail possible sans perdre en clarté ni en lisibilité.
                Contrairement à un CV classique qui se veut synthétique, le portfolio permet de présenter mes compétences et mes expériences de manière plus détaillée.
                Il fallait créer une interface agréable à parcourir, structurer les contenus de façon intelligible, présenter mes expériences et mes compétences de manière cohérente en y faisant le lien, tout en respectant les consignes de l’ISCOD et en donnant une identité propre au site. 
                Il fallait également penser l’application dans une logique de maintenance et d’évolution future, afin qu’elle puisse continuer à évoluer avec mon parcours.<br><br>
                Le risque dans ce projet était de créer un site trop peu détaillé, difficile à parcourir et à comprendre, ce qui aurait pu nuire à la lisibilité et à la clarté de l’information. 
                `,
                steps: [
                {
                    title:"Conception de la structure du site et de l’arborescence des différentes pages", 
                    description:`
                    Pour ce portfolio, j'ai eu des consignes bien précises de la part de l’ISCOD concernant la structure du site et les différentes sections à intégrer.
                    J'ai donc commencé par définir l’arborescence des pages et la structure globale du site, en réfléchissant à la manière de présenter les informations de façon claire et cohérente.<br><br>
                    Mon portfolio sera donc organisé en plusieurs sections: <br>
                    - Une page d’accueil avec une courte phrase d'accroche et 2 boutons call-to-action vers mes compétences et réalisations, <br>
                    - Une page de présentation de mon profil, <br>
                    - Une page présentant mon parcours professionnel et mes expériences, <br>
                    - Une page présentant mes compétences techniques et non techniques, <br>
                    - Une page présentant mes projets et réalisations, <br><br>
                    Également une page de contact avec un formulaire de contact et mes coordonnées sera présent, tout comme un menu en haut de la page statique et un bandeau en fin de page avec le plan du site`,
                },
                {
                    title:"Définition du design et de l’identité visuelle du portfolio", 
                    description:`
                    Pour créer un portfolio professionnel et attractif, j'ai défini un design cohérent et une identité visuelle qui reflète mon style personnel et ma manière de travailler. J'ai choisi une palette de couleurs harmonieuses, des typographies claires et des éléments graphiques qui renforcent l'identité de mon travail.
                    J'ai également réfléchi à la manière de présenter les informations de façon visuelle, en utilisant des icônes, des images et des animations pour rendre la navigation plus agréable et intuitive.<br><br>
                    Pour ce faire j'ai utilisé des outils de design comme Figma pour créer des maquettes et des prototypes, afin de visualiser l'apparence du site avant de passer au développement.
                    Cela me permet d'avoir une vision claire de l'interface et de l'expérience utilisateur, tout en facilitant les ajustements et les améliorations avant le développement final.`,
                },
                {
                    title:"Apprentissage de Vue.js ", 
                    description:`
                    Pour développer mon portfolio, j'ai choisi d'utiliser Vue.js, un framework JavaScript moderne et performant qui permet de créer des interfaces utilisateur réactives et dynamiques.
                    Mon but avec ce projet était également de me former sur ce framework pour pouvoir l'utiliser dans mes projets professionnels.<br><br>
                    Ne maîtrisant pas encore Vue.js, j'ai commencé par me former sur ce framework pour pouvoir développer mon portfolio de manière efficace et professionnelle.
                    J'ai donc suivi des tutoriels, lu la documentation officielle proposée par Vue.js ce qui m'a permis de bien comprendre les concepts et les fonctionnalités du framework.
                    `,
                },
                {
                    title:"Rédaction du contenu sur mes compétences, mes projets et mon parcours", 
                    description:`
                    Avant de commencer le développement du portfolio, j'ai voulu rédiger le contenu de chaque section, en mettant l'accent sur mes compétences techniques et non techniques, mes expériences professionnelles et mes projets réalisés.
                    J'ai donc pris le temps de réfléchir à la manière de présenter mes compétences et mes expériences de façon claire et concise, tout en mettant en avant les points forts de mon profil.<br><br>
                    Pour cela, j'ai suivi les consignes de l’ISCOD concernant le contenu à présenter et les différentes notions à intégrer pour organiser le contenu de manière cohérente et lisible.
                    J'ai aussi fait attention à relier mes projets et réalisations aux compétences que j'ai pu acquérir afin de montrer la cohérence de mes acquis.<br><br>
                    J'ai également pris le temps de relire et de corriger le contenu pour m'assurer qu'il soit clair, précis et sans fautes d'orthographe, afin de garantir une présentation professionnelle et soignée.
                    `,
                },
                {
                    title:"Déploiement du portfolio avec Vue.js", 
                    description:`
                    Une fois le contenu rédigé et le design défini, j'ai commencé le développement du portfolio avec Vue.js.
                    J'ai utilisé les fonctionnalités de Vue.js pour créer des composants réutilisables, gérer l'état de l'application et rendre la navigation fluide et agréable pour l'utilisateur grâce au routage des pages.<br><br>
                    J'ai également intégré des animations et des transitions pour rendre l'expérience utilisateur plus dynamique et interactive.
                    J'ai aussi veillé à ce que le site soit responsive et accessible sur tous les types d'appareils.
                    Cela faisait aussi partie des consignes de l’ISCOD, afin de garantir une expérience utilisateur optimale pour tous les visiteurs du site.`,
                },
                {
                    title:"Mise en place d'une pipeline de déploiement continu avec GitHub Actions et GitHub Pages", 
                    description:`
                    Pour faciliter le déploiement du portfolio et garantir que les modifications apportées au code soient automatiquement publiées en ligne, j'ai mis en place une pipeline de déploiement continu avec GitHub Actions et GitHub Pages.
                    Cette pipeline permet de déployer automatiquement le portfolio à chaque fois que je pousse une modification sur le dépôt GitHub, ce qui me permet de gagner du temps et d'assurer que le site est toujours à jour avec les dernières modifications.<br><br>
                    J'ai également décidé d'utiliser GitHub Pages pour héberger le projet en ligne, qui est un moyen gratuit est fiable d'héberger un site vitrine tel qu'un portfolio.`,
                }
                ],
                actors: `
                Ce projet a été réalisé seul, dans le cadre de mon mastère en ingénierie logicielle à l’ISCOD, avec pour objectif de créer un portfolio professionnel et attractif.
                Je me suis donc occupé de toutes les étapes du projet, de la conception à la mise en ligne, en passant par le design, le développement et le déploiement.<br><br>
                J'ai également été accompagné par mon learning coach de l'ISCOD, qui m'a guidé et conseillé tout au long du projet, notamment sur les aspects techniques et sur la manière de présenter mes compétences et mes expériences de façon professionnelle.
                `,
                result: `
                Sur le plan personnel, ce projet m’a permis d’approfondir mes compétences sur Vue.js et en développement web, mais aussi de renforcer ma capacité à concevoir une interface cohérente et agréable à parcourir, avec des outils tel que Figma.
                Ce projet me permet aussi de disposer d’un outil concret pour valoriser mon profil auprès d’un recruteur ou d’un interlocuteur professionnel. <br><br>
                Mon portfolio est aujourd’hui un support de présentation complet qui reflète à la fois mes compétences techniques, mon parcours et ma manière de travailler. 
                Il m’a également permis de mieux structurer ma présentation professionnelle et de mieux communiquer mes acquis autour de projets concrets.`,
                next: `
                La prochaine étape serait d’ajouter de nouvelles réalisations au fil de mon parcours professionnel et de nouvelles compétences acquises, afin de continuer à enrichir le contenu du portfolio et à le faire évoluer avec mon parcours.
                Je souhaite également continuer à améliorer l’expérience utilisateur grâce à des animations plus soignées, une navigation encore plus fluide et un design plus évolutif au fil de mon parcours.<br><br>
                Un axe d'amélioration serait également d'ajouter un back office pour me permettre de gérer le contenu du portfolio plus facilement, sans avoir à modifier directement le code source.`,
                critique: `
                Le portfolio est aujourd’hui terminé et répond aux objectifs attendus définit par l'ISCOD et moi-même. 
                Il offre une représentation claire de mes compétences, de mes expériences et de mes projets, tout en restant simple à parcourir et agréable à consulter. 
                C’est un projet à la fois personnel et professionnel, qui me sert de base de présentation dans le monde du travail et qui continue de constituer une vraie valeur ajoutée dans ma démarche de communication professionnelle.`,
                skills: [
                    {
                        name: "VueJS", 
                        image: 'Logo-Vuejs.png',
                        link: "/skills?skill=vuejs",
                    },
                    {
                        name: "Autonomie",
                        image: 'autonomie.png',
                        link: "/skills?skill=autonomie",
                    }
                ],
                
            },
            {
                slug: `datahub`,
                title: `DataHub`,
                image: `ciffreobona_logo.png`,
                date: `2021-2022`,
                presentation: `
                Le DataHub est une application web métier interne développée pour aider Ciffreo Bona à gérer et consulter l’ensemble de ses produits de manière organisée, cohérente et exploitable au quotidien. 
                L'application permet de référencer les produits de la marque avec toutes les informations du produit, de les classer dans des groupes et sous-groupes, et de faciliter leur consultation par les équipes internes.
                Elle permettait également d'envoyer des grosses quantités de données via des fichiers CSV à traiter par l'application, et aussi d'exporter des données produits dans des fichiers CSV pour les partager avec d'autres services de l'entreprise.<br><br>
                Ce projet a été réalisé dans pendant mon CDI en tant que développeur Fullstack chez NextSourcia, dans le cadre d’une mission pour Ciffreo Bona.
                En effet NextSourcia est une société de services spécialisée dans le développement d’applications web, qui accompagne ses clients dans la conception, le développement et la maintenance de leurs applications.
                Dans ce cas précis, j'ai été en charge de l'amélioration d'une application existante, le DataHub, qui avait été développée par eux-mêmes mais qui nécessitait des évolutions pour répondre aux besoins métier de Ciffreo Bona actuel.
                `,
                objectives: `
                Ciffreo Bona est une entreprise spécialisée dans la vente de matériaux et d'outillage pour le bâtiment, qui dispose d’un catalogue de produits très large et varié.
                Ils avaient donc besoin d’une application web, le DataHub, pour centraliser et gérer efficacement les données sur leurs produits, afin de faciliter leur consultation et leur exploitation par les équipes internes.
                Cette application était déjà en place, mais elle nécessitait des évolutions pour répondre aux besoins actuels de l'entreprise.<br><br>
                L’objectif était de répondre à des besoins métier concrets, tel que:<br>
                - Ajouter des fonctionnalités utiles au quotidien comme l'ajout de sous-catégories pour mieux classer les produits, <br>
                - Corriger des bugs importants impactant le quotidien des utilisateurs, <br>
                - Améliorer la qualité globale de l’application afin qu’elle soit plus stable et plus fluide`,
                challenges: `
                L’enjeu était à la fois fonctionnel et technique : il fallait intégrer les nouvelles demandes du client, corriger les problèmes rencontrés dans l’application, améliorer la stabilité du logiciel et réduire les difficultés d’utilisation.
                Le projet demandait aussi une bonne compréhension des attentes du client, une capacité d’adaptation rapide et une montée en compétences sur des technologies comme Angular et Node.js, que je ne maîtrisais pas encore au départ. 
                Il fallait également travailler avec une application existante, ce qui impliquait de comprendre un code déjà en place et d’intervenir sans casser les fonctionnalités déjà opérationnelles.<br><br>
                Le risque ici était de ne pas pouvoir répondre aux   besoins du client qui dépendait de l’application pour son activité quotidienne.
                Il fallait donc être réactif aux problèmes rencontrés, comprendre rapidement les besoins métier et proposer des solutions adaptées, tout en respectant les contraintes techniques et les délais impartis.
                `,
                steps: [
                {
                    title:"Familiarisation avec l’application existante et apprentissage des technologies utilisées", 
                    description:`
                    L'une des premières étapes a été de me familiariser avec l’application existante, de comprendre son fonctionnement, son architecture et les technologies utilisées.
                    L'application était développée avec Angular pour le front-end et Node.js pour le back-end, ce qui m'a permis de me former sur ces technologies et de mieux comprendre leur fonctionnement.
                    Ayant déjà des bases en JavaScript, j'ai pu rapidement m'adapter à Angular et Node.js, mais il a fallu un certain temps pour comprendre les spécificités de l'application et son architecture.
                    Grâce à l'aide de l'équipe de développement et à la documentation existante, j'ai pu rapidement comprendre le fonctionnement de l'application et identifier les points à améliorer.
                    `,
                },
                {
                    title:"Ajout de sous-catégories de produit", 
                    description:`
                    L'une des premières demandes du client était d'ajouter la possibilité de créer des sous-catégories de produits, afin de mieux organiser les produits dans l'application.
                    Jusqu'à présent, les produits étaient classés uniquement par catégorie, ce qui rendait la consultation des produits moins pratique et moins intuitive, en particulier avec la quantité de produits disponibles.
                    J'ai donc développé une fonctionnalité permettant de créer des sous-catégories de produits, de les associer à des catégories existantes et de les afficher dans l'interface utilisateur.<br><br>
                    Le DataHub disposait également d'une arborescence de catégories pour mieux visualiser les différentes catégorie et famille de produit, j'ai donc intégré les sous-catégories dans cette arborescence pour permettre une navigation plus fluide et plus intuitive.
                    Aussi, il fallait répercuter l'ajout des sous-catégories dans l'importation de produits via fichier CSV, en mettant à jour les scripts d'importation pour inclure les nouvelles sous-catégories.<br><br>
                    Enfin j'ai également ajouté la possibilité de filtrer les produits par sous-catégorie, ce qui permet aux utilisateurs de trouver plus facilement les produits qu'ils recherchent.
                    `,
                },
                {
                    title:"Correction de plusieurs bugs", 
                    description:`Le DataHub étant une application déjà existante depuis plusieurs années, il y avait plusieurs bugs qui impactaient l'utilisation quotidienne de l'application.
                    Le client (Ciffreo Bona) nous faisait donc remonter les bugs rencontrés par les utilisateurs, et il fallait les corriger rapidement pour ne pas gêner leur utilisation.
                    En parallèle, j'ai également effectué des tests pour identifier d'autres bugs potentiels.
                    Cela m'a permis d'identifier plusieurs bugs non connus et les corriger en amont avant qu'ils ne deviennent un problème pour les utilisateurs.
                    `,
                },
                {
                    title:"Récupération de données produits via une API externe", 
                    description:`
                    L'une des demandes de Ciffreo Bona était de pouvoir récupérer automatiquement les données de certains produits depuis une API externe, afin de faciliter la mise à jour des informations produits dans l'application.
                    De ce fait certaines données produits n'avaient plus besoin d'être saisies manuellement par les utilisateurs du DataHub, ce qui réduisait leur charge de travail.
                    `,
                },
                {
                    title:"Amélioration et optimisation de l’application", 
                    description:`
                    L'objectif était d'améliorer la performance et la stabilité de l'application, en optimisant le code et en améliorant l'expérience utilisateur.
                    Un exemple concret de cette amélioration a été l'optimisation de l'affichage des produits dans l'application, qui était très lent et peu pratique à utiliser.
                    Auparavant, l'affichage des produits s'exécutait en 5 secondes à cause de la requête qui était peu performante.
                    J'ai donc optimisé la requête pour réduire le temps d'affichage à moins d'une seconde, en utilisant notamment des index côté base de données.
                    Également de nombreuses autres améliorations ont été apportées à l'application pour améliorer sa performance comme l'optimisation de plusieurs requêtes lentes qui ralentissaient l'utilisation de l'application.`,
                }
                ],
                actors: `
                Ce projet s’est déroulé en contexte réel d’entreprise, au sein de l'équipe de développement de NextSourcia.
                Notre équipe pour ce projet était composée de moi-même, en tant que développeur Fullstack, d'un chef de projet en charge du projet et d'un autre développeur Freelance à mi-temps.
                Pour ce projet j'ai rejoint l'équipe en cours de projet, et j'ai donc dû rapidement me familiariser avec l'application existante et les besoins du client.<br><br>
                J'ai d'abord travaillé en étroite collaboration le second développeur Freelance pour comprendre l'application et me former sur les technologies utilisées.
                J'ai ensuite travaillé directement avec le chef de projet pour répondre aux besoins du client et apporter les améliorations nécessaires à l'application.<br><br>
                
                Une grande partie du projet a été réalisée en collaboration avec le client, Ciffreo Bona, me faisait part de ses besoins et de ses retours sur l'application.
                Toutes nos interactions avec le client se faisaient par mail ou par téléphone, et nous avons également eu quelques réunions en visio pour discuter des besoins et des évolutions de l'application.`,
                result: `
                Sur le plan personnel, ce projet m’a permis d’acquérir une vraie expérience sur un environnement de travail réel et de mieux comprendre la logique de la maintenance applicative.
                Travailler sur une application métier utilisée au quotidien par des utilisateurs m'a permis de mieux comprendre les enjeux d'une application en production par rapport à une application développée dans le cadre d'un projet académique.
                De plus, ce projet m’a permis de renforcer ma capacité à travailler avec un client et de comprendre ses besoins, une compétence essentielle dans le domaine du développement logiciel.<br><br>

                Pour le client, Ciffre Bona, l’application a été significativement améliorée et est devenue plus complète, plus fiable et plus confortable à utiliser au quotidien. 
                Le client a pu bénéficier d’un outil plus adapté à ses besoins, avec de nouvelles fonctionnalités pratiques et une meilleure stabilité générale.<br><br>

                Enfin pour NextSourcia, le projet a permis de renforcer la relation avec le client et de démontrer leur capacité à répondre aux besoins métier de manière efficace et professionnelle.
                Également ma contribution dans l'amélioration de la qualité et la maintenance de l'application leur permet de se concentrer sur d'autres sujets car le projet n'a maintenant plus autant besoin de ressources.
                `,
                next: `
                L'application aujourd'hui tourne toujours sur des technologies un peu vieillissantes, notamment Angular 1 et Node.js 12, ce qui peut poser des problèmes de compatibilité et de sécurité à long terme.
                La suite logique de ce projet serait donc de poursuivre sa modernisation, notamment en migrant certaines parties vers des technologies plus récentes.<br><br>
                L'optimisation certaines fonctionnalités est aussi un axe d'amélioration possible, ainsi que la mise en place de plus de test automatisé pour garantir la stabilité de l’application.
                Il faut aussi toujours veiller à maintenir un bon niveau de qualité dans l'application en continuant à améliorer l’expérience utilisateur.
                `,
                critique: `
                Ce projet a été très formateur dans mon parcours professionnel. 
                Il m’a permis:<br>
                - De découvrir le fonctionnement d’un projet en entreprise, <br>
                - De travailler avec un client réel avec des besoins spécifiques, <br>
                - De mieux comprendre l’importance de la qualité logicielle pour la réussite de la maintenance de l'application <br> 
                - D’acquérir une vraie expérience sur la résolution de problèmes concrets dans une application existante. <br><br>
                C’est l’un des projets qui m’a le plus aidé à mieux appréhender la relation entre développement, besoin métier et satisfaction utilisateur.
                En revanche j'aurais apprécié pouvoir plus explorer le déploiement de l'application sur un serveur de production, mais cela n'était pas dans le périmètre de ma mission.
                `,
                skills: [
                    {
                        name: "Angular", 
                        image: 'Angular_logo.svg.png',
                        link: "/skills?skill=angular",
                    }, 
                    {
                        name: "NodeJS", 
                        image: 'nodejs_logo.svg',
                        link: "/skills?skill=nodejs",
                    },
                    {
                        name: "Communication",
                        image: 'communication.png',
                        link: "/skills?skill=communication",
                    },
                    {
                        name: "Relation client",
                        image: 'relation-client.png',
                        link: "/skills?skill=relation-client"
                    },
                    {
                        name: "Capacité d'auto-formation",
                        image: 'autoformation.png',
                        link: "/skills?skill=auto-formation"
                    }
                ],

            },
            {
                slug: `auribeau-judo`,
                title: `Auribeau Judo`,
                image: `logo_aurib.jpg`,
                date: `2020`,
                presentation: `
                Auribeau Judo est un site vitrine développé pour mon ancien club de judo afin de centraliser les informations essentielles du club. 
                Le site permet notamment de consulter les actualités du club comme les événements, les compétitions, les stages, etc...<br>
                Il permet également de consulter les informations pratiques du club comme les horaires, les tarifs, les coordonnées et le plan d’accès au dojo.<br><br>

                L'une des fonctionnalités principales du site est la possibilité pour le club d’ajouter facilement ses actualités via un back office simplifié, sans avoir à modifier directement le code comme c'était le cas auparavant.
                Le site a été pensé pour être accessible, simple à consulter et suffisamment moderne pour refléter l’image du club, tout en restant facile à maintenir et à mettre à jour par ses responsables.<br><br>
                
                Pour ce projet j'ai utilisé PHP pour le développement du back office et de l’affichage dynamique des actualités, ainsi que HTML et CSS pour la partie front-end.
                L'application a été réalisée bénévolement pour le club, dans le cadre d'un projet personnel afin de mettre en pratique mes compétences récemment acquises après ma formation en BTS SIO.
                `,
                objectives: `
                Le précédent site d’Auribeau Judo était vieillissant et peu pratique à gérer pour le professeur de judo qui s’en occupait.
                En effet, le site n'était que statique et avait été conçu avec seulement HTML et CSS, ce qui rendait la mise à jour des informations fastidieuses et complexe pour le professeur, qui devait modifier directement le code source pour ajouter ou modifier des informations.
                Également le site n'était pas moderne en matière de design et d'ergonomie et avait besoin d'une refonte complète.<br><br>
                
                L’objectif était donc de refondre entièrement le site pour le moderniser le côté esthétique et renforcer l'expérience utilisateur.
                Il fallait aussi permettre au club d’ajouter facilement ses actualités via un back office simplifié grâce à un formulaire de création d'actualité sécurisé, sans avoir à modifier directement le code.`,
                challenges: `
                L’enjeu ici était de proposer un site plus moderne, plus fonctionnel et plus simple à utiliser, tout en répondant aux attentes du club. 
                Il fallait créer une solution qui soit à la fois esthétique, pratique et facile à prendre en main que ce soit:<br>
                - Pour les personnes chargées de la gestion du contenu (le club d'Auribeau Judo) afin de faciliter la mise à jour des informations et de réduire le temps passé à gérer le site, <br>
                - Pour les utilisateurs du site afin de leur permettre une navigation plus intuitive et de facilement retrouver les informations dont ils ont besoins.<br><br>

                Le risque pour ce projet était de ne pas réussir à répondre aux besoins du club, qui dépendait du site pour communiquer avec ses membres et le public.
                Également il fallait veiller à ce que le site soit sécurisé, notamment pour le back office, afin d’éviter toute modification non autorisée du contenu du site.
                `,
                steps: [
                {
                    title:"Analyse du site existant et identification des points à améliorer", 
                    description:`
                    La première étape a été d’analyser le site existant pour identifier les points à améliorer et les potentielles fonctionnalités à ajouter.
                    En analysant le site, j'ai rapidement compris qu'il manquait de modernité et de clarté dans la présentation des informations.<br><br>
                    
                    J'ai donc identifié les points à améliorer, notamment la structure du site, qui était peu intuitive et peu pratique à naviguer et le design du site, qui était vieillissant et peu attractif.`,
                },
                {
                    title:"Définition des besoins du site avec le club", 
                    description:`
                    Ensuite il fallait définir les besoins du site avec le club, en discutant avec le professeur de judo et les responsables du club pour comprendre leurs attentes et leurs besoins.
                    Il fallait identifier les informations essentielles à présenter sur le site, les fonctionnalités nécessaires pour faciliter la navigation et définir les contraintes techniques et esthétiques à respecter pour le site.<br><br>
                    
                    Également il fallait définir les besoins concernant le back office et quelles sections du site devait être modifiable depuis celui-ci.
                    Suite à cette étape nous avons pu créer un cahier des charges précis pour le développement du site, avec une liste des fonctionnalités à intégrer et des contraintes à respecter.<br><br>

                    La future structure du site a été définie avec les sections suivantes:<br>
                    - Une page d’accueil avec un bandeau d’actualité et un accès rapide aux informations pratiques via un menu, <br>
                    - Une page présentant le club, <br>
                    - Une page présentant les horaires et les tarifs, <br>
                    - Une page présentant les actualités du club, <br>
                    - Une page de contact avec les coordonnées du club, <br>
                    - Un back office sécurisé pour gérer seulement l'ajout et la modification d'actualités.
                    `,
                },
                {
                    title:"Création d’une maquette du site", 
                    description:`
                    Une fois les besoins définis, j'ai créé une maquette du site avant de passer au développement.
                    Cette étape me permettra de valider la structure et le design du site avec le club avant de commencer le développement, afin d'éviter les modifications importantes en cours de développement.<br><br>
                    La maquette a été réalisée avec Figma, un outil de design collaboratif qui permet de créer des maquettes interactives et de les partager facilement avec le club.`,
                },
                {
                    title:"Développement de l'application web et du back office", 
                    description:`
                    Pour le développement du site, j'ai choisi d'utiliser PHP pour le back office et l'affichage dynamique des actualités, ainsi que HTML et CSS pour les parties statiques du site.
                    Ayant déjà des bases en PHP suite à ma formation en BTS SIO, j'ai pu rapidement mettre en place le back office et l'affichage dynamique des actualités.<br><br>
                    Pour le back office, j'ai développé un formulaire sécurisé pour permettre au club d'ajouter et de modifier les actualités facilement.
                    Un mot de passe a été mis en place pour sécuriser l'accès au back office et éviter toute modification non autorisée du contenu du site.<br><br>

                    Pour stocker les actualités, j'ai utilisé une base de données MySQL, qui permet de gérer efficacement les informations et de les afficher dynamiquement sur le site.<br><br>
                    
                    Pour le front-end, j'ai utilisé HTML et CSS pour créer une interface moderne et agréable à parcourir, avec une navigation intuitive et des informations claires et accessibles.
                    J'ai également veillé à ce que le site soit responsive, afin qu'il soit accessible sur tous les types d'appareils, y compris les smartphones et les tablettes.
                    `,
                },
                {
                    title:"Rédaction du contenu du site et mise en forme des informations", 
                    description:`
                    Le club ayant déjà un contenu existant, il fallait le réorganiser et le mettre en forme pour qu'il soit plus clair et plus lisible sur le site.
                    Notamment les informations sur les horaires et les tarifs, qui étaient auparavant dispersées sur plusieurs pages, ont été regroupées sur une seule page pour faciliter la consultation.
                    Également les anciennes actualités du club ont été ajoutés à la base de données pour qu'elles soient consultables sur le site, et les nouvelles actualités peuvent être ajoutées facilement via le back office.
                    `,
                },
                {
                    title:"Déploiement du site sur un serveur web", 
                    description:`
                    Le club disposait déjà d’un hébergement web, une fois tout le développement terminé, j'ai pu accéder au serveur FTP de l'hébergeur pour y déposer le projet et ainsi le mettre en ligne.
                    Étant donné que j'ai aussi ajouté une base de données MySQL pour stocker les actualités, j'ai également dû créer la base de données sur le serveur et y importer les données du site grâce à un script SQL que j'avais préparé en amont.
                    `
                }
                ],
                actors: `
                Le projet a été réalisé par moi-même, en tant que développeur web.
                J'ai participé à toutes les étapes du projet, de la définition des besoins à la mise en ligne du site, en passant par la création de la maquette, le développement du back office et du front-end, ainsi que la rédaction du contenu et la mise en forme des informations.
                Aussi, j'ai travaillé en étroite collaboration avec le club pour comprendre leurs besoins et leurs attentes, et pour valider les différentes étapes du projet.<br><br>
                
                Le club a été impliqué dans le projet en tant que client, en définissant les besoins et les attentes pour le site et aussi ses contraintes, en validant la maquette et en fournissant le contenu à intégrer sur le site .`,
                result: `
                Sur le plan personnel, ce projet m’a permis de mettre en pratique pour la première fois mes compétences récemment acquises après ma formation en BTS SIO et de progresser sur la technologie PHP. 
                Il m’a également permis de gagner en confiance dans mon travail, d’acquérir une première expérience concrète sur un projet réel et de mieux comprendre les besoins d'un client et ses attentes.
                Ce projet m'a aussi permis de me rendre compte des contraintes UI et UX et l'importance de l'expérience utilisateur dans le développement d'une application web.<br><br>
                
                Pour le club, le site a permis de simplifier la mise à jour de ses actualités qu'il pouvait désormais gérer facilement via le back office.
                Également le site est maintenant plus clair et organisé avec différentes pages comme les tarifs, les horaires, etc...<br>
                Aussi le site est maintenant plus moderne et agréable à parcourir, avec un design plus neuf et des fonctionnalités comme l'affichage responsive.`,
                project_link: `http://www.auribeaujudo.fr/`,
                next: `
                Le prochain objectif serait d’améliorer encore l’esthétique du site pour le rendre plus moderne et attractif, notamment en ajoutant des animations et des transitions pour rendre l’expérience utilisateur plus dynamique et interactive.
                Le site a maintenant été développement il y a plusieurs années, il serait donc intéressant de le mettre à jour avec les dernières tendances en matière de design et de fonctionnalités.<br><br>
                
                Aussi l’intégration un système automatisé pour récupérer des publications externes est un axe d'amélioration considérable dans la modernisation de l'application.
                Par exemple intégrer un webhook permettant de récupérer les articles postés sur la page Facebook du club afin de les ajouter automatiquement en tant qu’actualités sur le site.`,
                critique: `
                Le projet est toujours fonctionnel aujourd’hui, plusieurs années après. Il m’a permis de me familiariser avec PHP, la gestion de projet et l’autonomie.
                Ce projet m'a aussi permis de mieux comprendre la gestion des attentes d'un client ainsi que développer une application avec des contraintes.<br><br>

                Grâce à ce projet, j’ai pu mettre en pratique mes compétences, gagner en confiance dans mon travail et découvrir ce qu’impliquait la réalisation d’un site à destination d’un client réel. 
                Bien que le site puisse encore être amélioré sur le plan esthétique et fonctionnel, il reste aujourd’hui un projet concret qui m’a beaucoup apporté sur les plans techniques et personnel.`,
                skills: [
                {
                    name: "PHP", 
                    image: 'php-logo.png',
                    link: "/skills?skill=php",
                },
                {
                    name: "Autonomie",
                    image: 'autonomie.png',
                    link: "/skills?skill=autonomie",
                }
                ],
            },
            {
                slug: `pmt`,
                title: `PMT`,
                image: `PMT.png`,
                date: `2025`,
                presentation: `
                PMT est une plateforme collaborative de gestion de projet destinée aux équipes de développement logiciel. 
                L’objectif est de créer une application qui permettra aux équipes de planifier leurs projets, de suivre leur avancement et de collaborer efficacement.<br><br>  
                Cette application vise à améliorer la productivité et la communication au sein des équipes de développement logiciel. 
                Elle a été développée dans le cadre de mon mastère en ingénierie logicielle à l’ISCOD pour un projet individuel, afin de mettre en pratique les compétences acquises en développement logiciel et en gestion de projet.<br><br>
                
                Le projet a été pensé comme un véritable socle produit : une application utilisable en conditions réelles, avec une séparation claire entre frontend et backend, une base de données structurée, des tests automatisés couvrant au moins 60% du code, ainsi qu’une industrialisation complète via Docker et CI/CD jusqu’au déploiement des images sur Docker Hub.`,
                objectives: `
                Dans le cadre de mon mastère en ingénierie logicielle à l’ISCOD, j’ai développé une application web full stack à partir d'un cahier des charges détaillé (user stories et guidelines techniques imposées).
                Ce s'inscrivait dans le cadre d’un projet individuel visant à mettre en pratique les compétences acquises en développement logiciel et en gestion de projet.<br><br>
                
                Le principal objectif était de répondre au cahier des charges fourni par le Product Owner (liste de user stories) et le tech lead (guidelines techniques), en construisant une application de gestion de projet fiable, maintenable et industrialisée.
                Parmi les objectifs spécifiques, il fallait par exemple (à partir des user stories): Implémenter une page d'inscription/connexion, permettre de visualiser les projets et leurs tâches, créer des projets et des tâches, assigner des utilisateurs à des projets et des tâches, gérer les statuts et les rôles des utilisateurs, etc...<br><br>
                
                Pour ce faire, certaines technologies étudiées pendant la formation m’ont été imposées : Angular pour le front-end, Spring Boot pour le back-end, une base de données au choix (PostgreSQL ou MySQL), Git, ainsi que l’un des IDE suivants : IntelliJ ou Eclipse.`,
                challenges: `
                L'enjeu était de respecter fidèlement les user stories et le tableau de permissions fourni par le Product Owner, tout en maintenant une architecture full-stack cohérente avec une API REST (Angular / Spring Boot, selon les guidelines techniques imposées).
                Il fallait également assurer une couverture de tests d’au moins 60%, avec rapports de couverture front et back.
                Aussi il me fallait mettre en place et disposer d’une exécution reproductible avec Docker, et automatiser la CI/CD avec push des images Docker sur Docker Hub, tel qu’exigé par le cahier des charges.<br><br>
                
                Le risque principal ici était la complexité des différentes entités et de leurs relations (projet, tâches, utilisateurs et rôles),
                ainsi que la gestion des permissions et des rôles des utilisateurs comme définit dans le cahier des charges`,
                steps: [
                {
                    title:"Définir les fonctionnalités à l’aide des user stories",
                    description:`
                    La première étape a été de définir les fonctionnalités de l’application à l’aide des user stories fournies par le Product Owner.
                    Il fallait comprendre les besoins du client et les traduire en fonctionnalités concrètes pour l’application, tout en respectant les contraintes techniques imposées par le tech lead.<br><br>
                    
                    Le but principal avant de commencer le développement était de bien comprendre les fonctionnalités à implémenter grâce aux user stories et leurs priorités.
                    Également avoir une vision claire des rôles grâce au tableau de permissions fourni par le Product Owner, afin de bien comprendre les interactions entre les différentes entités de l’application (projets, tâches, utilisateurs et rôles).
                    `,
                },
                {
                    title:"Conception de l’architecture de la base de données et création du schéma relationnel",
                    description:`
                    L'une des premières étapes de la phase de conception a été de concevoir l'architecture de la base de données et de créer le schéma relationnel, en respectant les contraintes imposées par le cahier des charges.
                    Cette étape est une étape clé dans le développement de l'application, car elle permet de structurer les données et de définir les relations entre les différentes entités de l'application.
                    Grâce à ce schéma relationnel, il sera plus facile de visualiser les relations et de développer la partie API de l'application<br><br>
                    Il fallait aussi créer un script SQL pour initialiser la base de données avec les tables et les relations entre elles, ainsi que les données initiales pour les tests.
                    Avec les données de tests initiales, il sera plus facile de tester les fonctionnalités de l'application et de vérifier que tout fonctionne correctement.
                    `,
                },
                {
                    title:"Développement de l'API SpringBoot",
                    description:`
                    Une fois le schéma relationnel de la base de données défini, j'ai pu commencer le développement de l'API Spring Boot.
                    J’ai donc développé les endpoints REST et la gestion centralisée des erreurs, en couvrant l’ensemble des user stories : gestion des utilisateurs, projets, tâches, invitations, assignations, notifications par e-mail lors de l’assignation d’une tâche, et historique des modifications.
                    J’ai également lors de cette étape formalisée l’architecture en couches (contrôleurs, services, repositories) pour garantir la maintenabilité.<br><br>
                    
                    J’ai aussi conçu le modèle de données (utilisateur, projet, tâche, rôle par projet) en respectant strictement le tableau de permissions fourni: un rôle est défini par projet, ce qui a demandé une modélisation plus fine qu’un système de rôles global
                    Je n'ai en revanche pas implémenté Spring Security pour la gestion des rôles et des permissions, car cela n'était pas demandé dans le cahier des charges et que je n'avais pas encore de connaissances sur ce sujet.`,
                },
                {
                    title:"Développer une interface utilisateur avec Angular", 
                    description:`
                    J’ai construit des composants réutilisables, des services d’appel API et une interface en Material Design, incluant le tableau de bord de suivi des tâches par statut prévu dans les user stories, en veillant à séparer la logique métier de l’affichage pour faciliter les tests.
                    J’ai également mis en place un système de routage pour naviguer entre les différentes pages de l’application, et j’ai utilisé des formulaires réactifs pour gérer les saisies utilisateur et la validation des données.`,
                },
                {
                    title:"Ecriture de tests unitaires et d’intégration pour le front-end et le back-end",
                    description:`
                    Pour garantir la stabilité de l’application et la qualité du code, j’ai écrit des tests unitaires et d’intégration que ce soit pour le front-end et le back-end.
                    J'ai mis en place une série de tests côté back avec JUnit et Mockito pour tester les services et les contrôleurs et le bon fonctionnement de chaque fonctionnalité.
                    J'ai également mis en place des tests côté front avec Jest pour tester chaque composant et service Angular, ainsi que des tests d’intégration pour vérifier le bon fonctionnement de l’ensemble de l’application.<br><br>
                    
                    Chaque couverture de tests demandée par le cahier des charges a été atteinte, avec un rapport de couverture généré pour le front-end et le back-end, et un seuil de couverture minimum de 60% pour chaque partie.`,
                },
                {
                    title:"Industrialisation du projet avec Docker", 
                    description:`
                    Le cahier des charges imposait l’utilisation de Docker pour l’industrialisation du projet, afin de garantir la portabilité et la reproductibilité de l’application.
                    J'ai ainsi créé des fichiers Dockerfile pour le front-end, le back-end et la base de données, ainsi qu’un fichier docker-compose pour orchestrer l’ensemble des conteneurs.<br><br>
                    
                    J'ai également rédigé une documentation pour expliquer comment utiliser Docker et docker-compose pour lancer l’application en local, ainsi que les commandes pour construire et exécuter les conteneurs.
                    La documentation se trouve dans un fichier README sur le dépôt GitHub du projet.`,
                },
                {
                    title:"Mise en place de pipelines CI/CD avec GitHub Actions", 
                    description:`
                    Pour automatiser les tests et le déploiement de l’application, j’ai mis en place des pipelines CI/CD avec GitHub Actions.<br><br>

                    J'ai d'abord crée un workflow pour mettre les images Docker sur Docker Hub à chaque push sur la branche principale, afin de garantir que les images soient toujours à jour et disponibles pour le déploiement.
                    Désormais les images Docker du front et du back sont disponibles sur Docker Hub comme demandé dans le cahier des charges.<br><br>

                    J'ai également crée un workflow pour exécuter les tests unitaires et d’intégration à chaque push sur la branche principale, afin de garantir que le code reste stable et fonctionnel.
                    Celui-ci n'était pas demandé dans le cahier des charges mais j'ai jugé important de l'implémenter pour éviter les régressions et garantir la qualité du code.
                    `
                }
                ],
                actors: `
                Ce projet a été réalisé dans le cadre de mon mastère en ingénierie logicielle à l’ISCOD, en tant que projet individuel et reproduisant un contexte réel et professionnel.
                Dans ce contexte fictif, mon rôle était celui de développeur full stack dans l'entreprise Code Solutions.
                Je faisais partie de l'équipe en charge du développement du projet PMT tout comme le Product Owner et le Tech Lead qui m'ont fourni le cahier des charges et les guidelines techniques à respecter pour le développement de l'application.<br><br>
                
                La plupart des choix techniques et des décisions de conception ont été prises par le Product Owner et le Tech Lead.
                J'ai cependant eu la liberté de choisir certains aspects du développement, comme par exemple la structure des composants Angular, l'organisation des services et la mise en place des tests unitaires et d'intégration.
                Mais aussi j'ai pu proposer des améliorations qui n'étaient pas prévues dans le cahier des charges dont une pipeline pour exécuter les tests unitaires et d’intégration ou encore la mise en place d'un docker-compose pour faciliter le lancement de l'application en local.
                `,
                result: `
                Ce projet m’a permis de mettre en pratique les compétences acquises lors de ma formation à l’ISCOD, notamment en développement logiciel avec Angular et Spring Boot, ainsi qu’en gestion de projet. 
                L’application est fonctionnelle et répond au cahier des charges, avec tous les livrables demandés: <br>
                - Un schéma de la base de données et un script SQL pour l’initialiser, <br>
                - Un repo GitHub avec le code source de l’application, comprenant l'API SpringBoot et l'interface Angular, <br>
                - Un rapport de couverture de tests pour le front-end et le back-end, <br>
                - Des images docker pour le front-end, le back-end ainsi qu'une pipeline pour déployer automatiquement les images sur Docker Hub, <br>
                - Une documentation avec la procédure de déploiement de l'application <br><br>
                Également les permissions et les rôles des utilisateurs ont été implémentés conformément au tableau de permissions fourni par le Product Owner, et toutes les fonctionnalités demandées dans les user stories ont été implémentées et testées avec succès
                Je me suis aussi permis d'apporter des améliorations à l'application comme la mise en place d'une pipeline pour exécuter les tests automatiquement.
                `,
                next: `
                Il serait toutefois possible d’améliorer certaines fonctionnalités et d’en ajouter de nouvelles pour suivre l’évolution de ses besoins.
                Par exemple, il serait intéressant d’ajouter la possibilité de créer des sous-tâches pour les tâches, afin de mieux organiser le travail et de suivre l’avancement des projets de manière plus fine.<br><br>
                
                Ou encore, ajouter Spring Security pour gérer les rôles et les permissions des utilisateurs de manière plus fine et sécurisée et garantir la sécurité des données.<br><br>

                Aussi la couverture des tests automatisés pourrait être étoffée, pour l'instant les tests ne requiert que 60% de la couverture de code.
                En augmentant la couverture des tests, on pourrait garantir la stabilité de l’application à long terme.`,
                project_link: `https://github.com/MarcTarrade/PMT`,
                critique: ` 
                Ce projet m’a permis de mettre en pratique les compétences acquises lors de ma formation d'ingénierie logiciel à l’ISCOD, notamment en développement logiciel avec Angular et Spring Boot. 
                J'ai su créer une application est performante et qui répond aux besoins du cahier des charges. <br><br>
                J'ai également pu développer mes compétences en gestion de projet, en travaillant sur un projet individuel avec des contraintes et des délais à respecter.
                Mais aussi sur l'industrialisation du projet avec Docker et la mise en place de pipelines CI/CD avec GitHub Actions, ce qui m’a permis de mieux comprendre les enjeux de la livraison continue et de l’automatisation des tests.<br><br>`,
                skills: [
                    {
                        name: "Angular", 
                        image: 'Angular_logo.svg.png',
                        link: "/skills?skill=angular",
                    }, 
                    {
                        name: "Docker", 
                        image: 'docker_logo.png',
                        link: "/skills?skill=docker",
                    },
                    {
                        name: "Autonomie",
                        image: 'autonomie.png',
                        link: "/skills?skill=autonomie",
                    }
                ]
            }]
        }
    },
    setup() {
        const route = useRoute();
        return { route };
    },
    mounted() {
        window.addEventListener('keydown', this.handleKeydown);

        // Watch for changes in the route query to handle the project slug
        watch(
            () => this.route.query.project,
            (projectSlug) => {
                if (projectSlug) {
                    const projectIndex = this.projects.findIndex(project => project.slug === projectSlug);
                    if (projectIndex !== -1) {
                        this.openModalIndex = projectIndex;
                    }
                }
            },
            { immediate: true } // Run immediately on mount
        );
    },
    beforeUnmount() {
        window.removeEventListener('keydown', this.handleKeydown);
    },
    methods: {
        handleKeydown(e) {
            if (e.key === 'Escape' && this.openModalIndex !== null) {
                this.openModalIndex = null;
            }
        }
    }
}
</script>

<template>
    <div class="menu-margin"></div>
    <div class="wrapper">
        <h1 class="view-title">Mes projets</h1>
        <div class="project-list">
            <template v-for="(project, idx) in projects" :key="idx">
                <div class="project-item"  @click="openModalIndex = idx">
                    <img :src="project.image" :alt="project.title + '-project'" class="project-image"/> 
                    <h2 class="project-title">{{ project.title }}</h2>
                    <div class="project-date-container">
                        <CalendarIcon/>
                        <p class="project-date">{{ project.date }}</p>
                    </div>
                    <p class="project-description" v-html="project.shortDescription"></p>
                    <div class="skills-container">
                        <div v-for="skill in project.skills" class="skill-item">
                            <img :src="skill.image" :alt="skill.name + '-icon'" class="skill-image" :title="skill.name"/>
                            <p class="skill-text">{{ skill.name }}</p>
                        </div>
                    </div>
                </div>
                <Modal :visible="openModalIndex == idx" @close="openModalIndex = null" class="modal">
                    <h2 class="modal-project-title">{{project.title}}</h2>
                    <img :src="project.image" :alt="project.title" class="modal-project-image"/>
                    <div class="project-date-container">
                        <CalendarIcon/>
                        <p class="project-date">{{ project.date }}</p>
                    </div>
                    <h3 class="modal-sub-title">Présentation et définition :</h3>
                    <p class="modal-text" v-html="project.presentation"></p>
                    <h3 class="modal-sub-title">Contexte et objectifs :</h3>
                    <p class="modal-text" v-html="project.objectives"></p>
                    <h3 class="modal-sub-title">Enjeux et risques :</h3>
                    <p class="modal-text" v-html="project.challenges"></p>
                    <div class="steps-container">
                        <h3 class="modal-sub-title">Étapes du projet :</h3>
                        <template v-for="(step, stepIdx) in project.steps" :key="stepIdx">
                            <h4 class="step-title">{{ step.title }}</h4>
                            <p v-html="step.description"></p>
                            <br>
                        </template>
                    </div>
                    <h3 class="modal-sub-title">Acteurs et interactions :</h3>
                    <p class="modal-text" v-html="project.actors"></p>
                    <h3 class="modal-sub-title">Résultats :</h3>
                    <p class="modal-text" v-html="project.result"></p>
                    <div v-if="project.project_link" class="project-link-container">
                        <a :href="project.project_link" target="_blank" rel="noopener noreferrer">
                            <LinkIcon/>
                            <span class="link-name">Lien du projet</span>
                        </a>
                    </div>
                    <h3 class="modal-sub-title">La suite du projet :</h3>
                    <p class="modal-text" v-html="project.next"></p>
                    <h3 class="modal-sub-title">Mon regard critique :</h3>
                    <p class="modal-text" v-html="project.critique"></p>
                    <div class="skill-container">
                        <h3 class="modal-sub-title">Compétences associées :</h3>
                        <div class="skills-container">
                            <router-link v-for="(skill, sIdx) in project.skills" :key="sIdx" :to="skill.link" class="skill-item skill-item-modal">
                                <img :src="'/portfolio-tarrade/' + skill.image" :alt="skill.name" class="skill-image">
                                <p class="skill-text">{{ skill.name }}</p>
                            </router-link>
                        </div>
                    </div>
                </Modal>
            </template>
        </div>
    </div>
</template>

<style scoped>
    .project-list {
        display: flex;
        flex-direction: row;
        margin: 0 6%;
        margin-bottom: 5rem;
        flex-wrap: wrap;
        justify-content: space-around;
    }

    .project-item {
        border: 1px solid #ccc;
        padding: 0.5rem 1rem;
        border-radius: 8px;
        width: 18rem;
        cursor: pointer;
        margin: 2rem 1rem;
        transition: all 0.3s ease;
        min-height: 24rem;
    }
    .project-item:hover {
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        transform: translateY(-4px);
    }

    .project-image {
        max-width: 100%;
        height: 20vh;
        border-radius: 4px;
        display: block;
        margin: 0 auto;
        object-fit: contain;
    }

    .project-title {
        margin: 0.5rem 0;
        color: var(--secondary-color);
        text-align: center;
    }

    .project-date-container {
        display: flex;
        align-items: center;
        background-color: #E0E1DD;
        border: 1px solid #797979;
        border-radius: 8px;
        width: fit-content;
        padding: 0 0.2rem;
    }
    .project-date {
        color: #000;
        font-size: 0.9rem;
        font-weight: 500;
    }

    .project-description {
        margin-top: 1rem;
    }

    ::v-deep(.project-link) {
        color: #3498db;
        text-decoration: none;
    }

    ::v-deep(.project-link:hover) {
        text-decoration: underline;
    }
    
    .skills-container {
        display: flex;
        flex-wrap: wrap;
        margin-top: 1rem;
    }
    .skill-item {
        display: flex;
        align-items: center;
        margin-right: 1rem;
        margin-bottom: 0.5rem;
        border: 1px solid #797979;
        border-radius: 99px;
        padding: 0.1rem 0.5rem;        
        text-decoration: none;
        color: var(--text-on-background);
        transition: 0.3s;
    }
    .skill-item-modal:hover {
        background-color: var(--tertiary-color);
        color: var(--text-on-primary);
    }
    .skill-image {
        max-width: 1.8rem;
        margin-right: 0.2rem;
    }
    .skill-text {
        font-size: 0.9rem;
        font-weight: 600;
    }
    .modal-project-title {
        margin-bottom: 1rem;
        color: var(--secondary-color);
        text-align: center;
    }
    .modal-project-image {
        display: block;
        margin: 0 auto;
        height: 20vh;
        margin-bottom: 2rem;
    }
    .modal-sub-title {
        margin-top: 1.4rem;
        margin-bottom: 1rem;
        color: var(--secondary-color);
    }
    .step-title {
        margin-top: 0.8rem;
        margin-bottom: 0.6rem;
        color: var(--tertiary-color);
    }
    .modal p {
        text-align: justify;
    }

    .steps-container, .skill-container {
        margin-top: 1.4rem;
    }
    .steps-container ul {
        padding-left: 1.2rem;
    }
    .steps-container li {
        margin-bottom: 0.3rem;
    }

    .project-link-container {
        margin-top: 0.6rem;
        margin-bottom: 0.8rem;
        border: 1px solid var(--sub-text);
        color: #000;
        border-radius: 99px;
        width: fit-content;
        padding: 0.2rem 0.8rem;
        transition: 0.3s ease;
    }
    .project-link-container a {
        text-decoration: none;
        color: currentColor;
    }
    .project-link-container:hover {
        background-color: var(--tertiary-color);
        cursor: pointer;
        color: #FFF;
    }

    @media screen and (max-width: 425px){
        .project-item {
            margin: 1rem 0;
        }
        
    }
</style>