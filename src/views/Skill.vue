<script>
import CalendarIcon from '@/components/icons/CalendarIcon.vue';
import LinkIcon from '@/components/icons/LinkIcon.vue';
import Modal from '@/components/Modal.vue';
import { onMounted } from 'vue';
import { useRoute } from 'vue-router';

export default {
    components: {
        CalendarIcon,
        Modal,
        LinkIcon
    },
    setup() {
        const route = useRoute();
        return { route };
    },
    watch: {
        openModalIndex(newVal) {
            if (newVal == null) {
                this.$router.push({ query: {}});
                return;
            }
            let skill = this.skills[newVal]
            this.$router.push({ query: { skill: skill.slug } });
        }
    },
    data() {
        return {
            openModalIndex: null,
            skills: [
            {
                slug: 'angular',
                name: `Angular & Typescript`,
                image: `Angular_logo.svg.png`,
                level: `Avancé`,
                type: 'technical',
                percentage: 70, 
                definition: `
                Angular est un framework JavaScript open-source développé par Google, qui permet de créer des applications web dynamiques et performantes.
                Il est basé sur le langage TypeScript, qui apporte un typage statique et des fonctionnalités avancées pour améliorer la qualité du code et faciliter la maintenance des applications.<br><br>
                
                Angular et TypeScript constituent aujourd’hui une combinaison très recherchée dans le développement web professionnel, notamment pour concevoir des applications modernes, structurées et faciles à faire évoluer.
                Cette compétence me permet de construire des interfaces utilisateur riches, d’organiser efficacement une base de code grâce aux composants, aux services et au typage fort, et de garantir une meilleure maintenabilité sur le long terme.<br><br>
                
                Dans un contexte de projet réel, cette compétence est particulièrement utile pour répondre à des besoins métier complexes tout en assurant une expérience utilisateur fluide, une bonne qualité de code et une collaboration simplifiée au sein d’une équipe de développement.
                Elle correspond également à une tendance forte du marché, où la robustesse, la performance et la sécurité des applications front-end sont des enjeux majeurs.`,
                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Pour ce projet j'ai pu concevoir et développer une application complète avec Angular 18 et TypeScript dans le cadre de mon alternance chez SAP lors d'un projet de recherche en cybersécurité.
                        L'objectif était de créer une application web intuitive permettant de gérer la configuration et le déploiement d'un proxy d'injection de leurres.<br><br>
                        
                        Lors de ce projet, j’ai pu concevoir des interfaces utilisateur fluides et soignées, tout en affichant efficacement les données provenant de l’API, ce qui permet à l’utilisateur de configurer son système plus facilement.
                        Avec Angular, j'ai notamment pu créer des composants réutilisables, gérer le routage et les formulaires, et intégrer des services pour interagir avec l’API REST.<br><br>
                        
                        Dans ce projet, je me suis occupé de la conception et du développement de l’application de bout en bout, de sa conteneurisation et de la création des fichiers de configuration nécessaires à son déploiement sur BTP Kyma (plateforme cloud de SAP).
                        L’application est aujourd’hui fonctionnelle, respecte les bonnes pratiques Angular et peut être déployée avec Docker Compose ou Kubernetes (Kyma).`
                    },
                    {
                        title: `Datahub`,
                        link: `/projects?project=datahub`,
                        description: `
                        Lors de ce projet, j’ai pu développer de nouvelles fonctionnalités et corriger des bugs dans une application web permettant de gérer le catalogue de produits interne d’un client avec Angular 1.
                        Cette application permettait aux utilisateurs de visualiser et de modifier les informations relatives aux produits de la marque du client.
                        Également l'application comprenait de nombreux bugs qui empêchaient une utilisation fluide et agréable, ce qui a nécessité un travail de correction important.<br><br>

                        Pour ce projet j'ai donc d'abord été en charge d'ajouter les fonctionnalités demandées par le client en créant plusieurs nouveaux composants angular ainsi que l'interaction avec l'API.
                        Aussi j'ai corrigé les bugs connus ainsi que ceux que j’ai identifiés moi-même, et optimisé l’application pour améliorer sa performance et sa stabilité.<br><br>

                        Aujourd'hui l’application a été considérablement améliorée à la suite des demandes du client : de nouvelles fonctionnalités ont été ajoutées et de nombreux bugs qui empêchaient une utilisation fluide ont été corrigés.
                        Elle est également plus facile à maintenir et à faire évoluer, grâce aux bonnes pratiques que j’ai mises en place lors de sa refonte.`
                    },
                    {
                        title: `PMT`,
                        link: `/projects?project=pmt`,
                        description: `
                        Ce projet consistait en la création d’une application web collaborative avec Angular et TypeScript dans le cadre de mon mastère en ingénierie logicielle.
                        L'objectif était de créer une application permettant de gérer des projets et des tâches avec différents utilisateurs et leurs rôles afin de mettre en pratique les compétences acquises suite à la formation.<br><br>
                        
                        Pour le projet, le choix d'Angular m'a été imposé par le cahier des charges, j’ai pu avec concevoir une interface moderne et fonctionnelle, une architecture front-end claire, maintenable et adaptée à des besoins métier concrets.
                        Le projet m’a permis de travailler sur la structuration de l’application, l’organisation des vues et des composants, ainsi que sur la création d’une expérience utilisateur fluide et cohérente pour la gestion de projet.<br><br>

                        Je me suis occupé de la conception et du développement de l’application de bout en bout, ainsi que de sa conteneurisation pour simplifier son déploiement avec Docker.`
                    }
                ],
                autocritique: {
                    description: `
                    Je maîtrise les concepts de base d’Angular, tels que les composants standalone, les services, le routage et les requêtes API REST, ainsi que des notions plus avancées comme les intercepteurs HTTP et les guards.
                    Je sais créer des applications complexes intégrant des formulaires, des composants réactifs et des API REST.
                    J’ai un niveau confirmé en Angular.`,
                    my_profile: `Angular est une compétence majeure de mon profil de développeur full stack.
                    Sa maîtrise me permet de concevoir des interfaces fiables et complexes, et de développer des applications web avancées.
                    Cette compétence est particulièrement recherchée par les entreprises, ce qui renforce sa valeur dans mon parcours professionnel.`,
                    speed: `L’apprentissage d’Angular a été rapide grâce à mes solides bases en JavaScript et aux différents projets qui m’ont permis de développer cette compétence.
                    J’ai également beaucoup appris lors de ma formation à l’ISCOD, notamment sur les bonnes pratiques de développement, la structuration d’une application Angular et les concepts clés du framework.`,
                    step_back: `Angular est une compétence essentielle dans le domaine du développement web.
                    Pour la maîtriser, il est indispensable de bien comprendre les fondamentaux de JavaScript et de TypeScript, ainsi que les concepts clés d’Angular (composants, services, routage, etc.).
                    L’apprentissage est rapide, mais il est crucial de respecter les bonnes pratiques afin que les applications restent maintenables et évolutives sur le long terme.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite approfondir ma connaissance des bonnes pratiques de développement Angular, ainsi que de l’internationalisation des applications et du développement de tests unitaires.
                    Je souhaite également renforcer ma capacité à structurer des projets plus complexes, à améliorer la maintenabilité du code et à garantir une meilleure qualité logicielle sur l’ensemble du cycle de vie d’une application.
                    Ces compétences me permettront de progresser à la fois dans mes projets personnels et dans des projets d’entreprise, tout en me donnant une meilleure maîtrise de cette technologie dans des contextes plus exigeants.`,
                    next_steps: `Je continue de me former en ligne, en particulier grâce à la documentation officielle d’Angular, avec un focus sur le développement de tests unitaires, la qualité du code et les bonnes pratiques de conception.
                    J’ai également l’intention de poursuivre des formations pratiques pour approfondir des sujets plus avancés et renforcer ma confiance sur des projets plus ambitieux.`
                }
            },
            {
                slug: 'nodejs',
                name: `Node.js`,
                image: `nodejs_logo.svg`,
                level: `Avancé`,
                type: 'technical',
                percentage: 80,
                definition: `
                Node.js est une plateforme logicielle libre en JavaScript, orientée vers les applications réseau évènementielles hautement concurrentes qui doivent pouvoir monter en charge.
                Elle utilise le moteur JavaScript V8 et la bibliothèque libuv pour la gestion des entrées-sorties et de la boucle d'événements. Elle prend en charge les modules CommonJS et les modules ECMAScript (ESM). <br><br>


                Node.js est une compétence essentielle dans le développement backend moderne, car elle permet de créer des applications rapides, évolutives et capables de gérer un grand nombre de requêtes simultanées.
                Grâce à son modèle asynchrone, il est particulièrement adapté à la conception d’API, de services web et d’architectures orientées performance.<br><br>

                Dans un contexte professionnel, cette compétence est précieuse pour développer des solutions robustes, sécurisées et compatibles avec des environnements cloud, tout en répondant aux attentes actuelles des entreprises en matière de scalabilité, d’agilité et de qualité de service.
                Elle me permet également de travailler sur des projets full stack de bout en bout, avec une vision plus complète du cycle de vie d’une application.`,
                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Pour ce projet j'ai pu concevoir et développer une application complète avec NodeJS dans le cadre de mon alternance chez SAP lors d'un projet de recherche en cybersécurité. 
                        L'objectif était de créer plusieurs serveur API permettant de gérer la configuration et le déploiement d'un proxy d'injection de leurres.<br><br>

                        Lors de ce projet je suis occupé de la conception et développement d’une application complète avec NodeJS.
                        NodeJS m’a notamment servi à créer des API REST pour afficher des données issues de la base de données et les modifier, à gérer les requêtes HTTP avec ExpressJS, intégrer un outil d'authentification, à sécuriser les données et à intégrer plusieurs packages.<br><br>
                        
                        L’application est toujours fonctionnelle, respecte les bonnes pratiques d’ExpressJS et peut être déployée avec Docker Compose ou Kubernetes (Kyma).
                        Je me suis occupé de la conception et du développement de l’application de bout en bout, de sa conteneurisation et de la création des fichiers de configuration nécessaires à son déploiement sur BTP Kyma (plateforme cloud de SAP).`
                    },
                    {
                        title: `Datahub`,
                        link: `/projects?project=datahub`,
                        description: `
                        Lors de ce projet, j’ai pu développer de nouvelles fonctionnalités et corriger des bugs dans une API permettant de gérer le catalogue de produits interne d’un client avec NodeJS. 
                        Cette application permettait aux utilisateurs de visualiser et de modifier les informations relatives aux produits de la marque du client.
                        Également l'application comprenait de nombreux bugs qui empêchaient une utilisation fluide et agréable, ce qui a nécessité un travail de correction important.<br><br>
                        
                        Pour ce projet j'ai donc d'abord été en charge d'ajouter les fonctionnalités demandées par le client en créant de nouvelles routes et services dans l'API. 
                        Aussi j'ai corrigé les bugs connus ainsi que ceux que j’ai identifiés moi-même, et optimisé de nombreuses requêtes pour améliorer sa performance et sa stabilité.<br><br>
                        
                        Aujourd'hui l’application a été considérablement améliorée à la suite des demandes du client : de nouvelles fonctionnalités ont été ajoutées et de nombreux bugs qui empêchaient une utilisation fluide ont été corrigés. 
                        Elle est également plus facile à maintenir et à faire évoluer, grâce aux bonnes pratiques que j’ai mises en place lors de sa refonte.`
                    }
                ],
                autocritique: {
                    description: `Je maîtrise Node.js ainsi que le langage JavaScript, et des concepts clés tels que la programmation asynchrone, la gestion des événements, la création de serveurs HTTP, la manipulation de fichiers et la sécurité côté serveur.
                    Je suis capable de développer des applications web et des API REST en m’appuyant sur cette compétence, notamment à l’aide du framework ExpressJS.
                    J'ai un niveau plus que confirmé sur Node.js.`,
                    my_profile: `Node.js est une compétence majeure de mon profil de développeur full stack.
                    Sa maîtrise me permet de concevoir des applications côté serveur de qualité et sécurisées.
                    Elle valorise également mon positionnement de développeur full stack, capable de concevoir et de maintenir des architectures back-end complètes.`,
                    speed: `L’apprentissage de Node.js a été progressif, facilité dans un premier temps par mes connaissances en JavaScript.
                    J’ai ensuite approfondi mes bases à travers les différents projets sur lesquels j’ai travaillé, ce qui m’a permis de découvrir et de maîtriser des concepts plus avancés comme l’asynchrone et la gestion des événements.`,
                    step_back: `Node.js est une compétence essentielle dans le domaine du développement web.
                    Il permet de concevoir des applications flexibles et robustes avec une quantité de code maîtrisée, notamment grâce à des packages comme ExpressJS.
                    Une bonne maîtrise de JavaScript est indispensable pour comprendre pleinement les mécanismes de Node.js et exploiter efficacement son potentiel.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite approfondir mes connaissances en architecture microservices avec Node.js, tout en consolidant mes bases sur les bonnes pratiques de développement avec des frameworks comme ExpressJS.
                    Je souhaite également continuer à mieux maîtriser la gestion des modules, notamment la différence entre les approches CommonJS et ESM, afin de gagner en rigueur technique et en qualité de conception.
                    Cette progression me permettra d’aborder des projets back-end plus structurés, plus évolutifs et mieux adaptés aux enjeux actuels des applications modernes.`,
                    next_steps: `Je continue de me former en ligne, en particulier grâce à la documentation officielle de Node.js, aux mises à jour de l’écosystème et aux tutoriels vidéo disponibles sur des plateformes comme YouTube.
                    Je souhaite aussi renforcer mon apprentissage à travers des projets concrets afin de transformer ces notions théoriques en compétences réellement opérationnelles.`
                }
            },
            {
                slug: 'docker',
                name: `Docker`,
                image: `docker_logo.png`,
                level: `Avancé`,
                type: 'technical',
                percentage: 70,
                definition: `
                Docker est à la fois une bibliothèque et une plateforme logicielle permettant de faire tourner certaines applications dans des conteneurs.
                Il permet d'empaqueter une application et ses dépendances dans un conteneur isolé, qui peut être exécuté sur n'importe quel serveur. 
                Il ne s'agit pas de virtualisation, mais de conteneurisation, une forme plus légère qui s'appuie sur certaines parties de la machine hôte pour son fonctionnement.<br><br>

                Docker est aujourd’hui une compétence majeure dans le développement logiciel moderne, car elle facilite la conteneurisation des applications et garantit une meilleure reproductibilité entre les environnements.
                Elle permet d’encapsuler une application avec ses dépendances dans un conteneur léger, ce qui simplifie le déploiement, améliore la portabilité et réduit les problèmes liés aux différences entre les machines de développement et les environnements de production.<br><br>
                
                Dans un contexte professionnel, cette compétence est très valorisée, notamment dans des projets orientés cloud, DevOps ou microservices, où la fiabilité, la rapidité de livraison et la maintenance des environnements sont des priorités.
                Elle me permet aussi de travailler plus sereinement sur des architectures complexes tout en assurant une meilleure traçabilité et une meilleure gestion des déploiements.`,
                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Pour ce projet j'ai pu réaliser la conteneurisation complète de mon projet dans le cadre de mon alternance chez SAP.
                        L'objectif était de créer des images Docker pour l’ensemble des services du projet: API, base de données, proxy, etc...<br><br>

                        Pour cela j'ai regroupé tous les services du projet dans des images Docker prêtes à l’emploi, optimisées et sécurisées.
                        Le projet peut également être déployé avec Docker Compose, qui permet de gérer plusieurs conteneurs en une seule commande.<br><br>
                        J’y ai aussi configuré des volumes pour les bases de données, des réseaux pour la communication entre les conteneurs et des variables d’environnement.
                        Également j'ai publié mes images Docker sur le registre GitHub grâce à un pipeline CI/CD pour automatiser le processus de déploiement.

                        Aujourd’hui, le projet est conteneurisé et peut être déployé sur toute machine équipée de Docker.
                        Il peut aussi être déployé sur BTP Kyma (plateforme cloud de SAP), grâce aux fichiers de déploiement Kubernetes que j’ai créés et aux images disponibles sur le registre GitHub.`
                    },
                    {
                        title: `PMT`,
                        link: `/projects?project=pmt`,
                        description: `
                        Ce projet consistait en la création d’une application web collaborative dans le cadre de mon projet de mastère en ingénierie logicielle. 
                        L'objectif était d'industrialiser le projet en le conteneurisant pour simplifier son déploiement et sa maintenance.<br><br>

                        J'ai alors effectué la conteneurisation du front-end et du back-end et créé des images Docker afin de rendre l’application plus portable, plus simple à déployer et plus facile à reproduire dans différents environnements.
                        Ce travail m’a permis d’appliquer de bonnes pratiques de conteneurisation dans un contexte réel, tout en renforçant l’industrialisation du projet et sa préparation à un environnement de production.<br><br>
                        
                        J’ai également configuré des volumes pour les bases de données, des variables d’environnement dans Docker Compose et mis en place des réseaux pour la communication entre les conteneurs.
                        Enfin, j’ai publié mes images Docker sur le Docker Hub grâce à un pipeline CI/CD pour pouvoir les réutiliser plus tard dans un contexte cloud.`
                    }
                ],
                autocritique: {
                    description: `Je maîtrise les concepts fondamentaux de Docker : création d’images, orchestration avec Docker Compose, gestion des volumes et des réseaux, ainsi que configuration d’environnements multiservices.
                    Je suis capable de créer des environnements de développement reproductibles, de configurer des applications conteneurisées, d’intégrer la génération automatique d’images Docker dans des pipelines CI/CD et d’utiliser ces images en production.
                    J’ai un niveau confirmé en Docker et je suis capable de l’utiliser dans un contexte professionnel.`,
                    my_profile: `Docker est un outil indispensable dans mon domaine.
                    Il me permet de conteneuriser mes applications afin de les rendre facilement déployables.
                    Cette compétence m’a également permis de renforcer mes connaissances en DevOps et d’aborder plus sereinement des outils comme Kubernetes.
                    Très recherchée par les entreprises, elle constitue un véritable atout pour différencier mon profil et m’ouvrir à des postes orientés DevOps.`,
                    speed: `L’apprentissage de Docker a été complexe au départ, certaines notions étant difficiles à appréhender et à mettre en pratique.
                    J’ai néanmoins progressé de manière structurée, en commençant par des conteneurs simples avant d’évoluer vers des configurations plus complexes.
                    La documentation officielle de Docker, ainsi que la communauté, ont été des ressources clés dans cette montée en compétences.
                    Mes différents projets m'ont permis de mettre en pratique ces notions et de consolider mes connaissances, notamment sur la création d’images optimisées et sécurisées, ainsi que sur la configuration d’environnements multi-conteneurs avec Docker Compose.`,
                    step_back: `Docker est une compétence exigeante qui nécessite une bonne compréhension des bases (Linux, images, conteneurs, volumes) avant d’aller plus loin.
                    Cette maîtrise est essentielle pour envisager le déploiement d’applications sur des outils comme Kubernetes.
                    Docker Compose est également un outil complémentaire très utile pour gérer efficacement des environnements multi-conteneurs.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite approfondir mes connaissances sur le déploiement d’images Docker en production, l’optimisation de leur taille et la sécurisation des images afin d’améliorer encore la fiabilité et la performance des applications.
                    Je veux également renforcer ma compréhension des bonnes pratiques autour des conteneurs, notamment pour des environnements plus complexes et des déploiements plus industriels.
                    Cette progression me permettra de proposer des solutions plus robustes, plus sécurisées et plus adaptées aux exigences du monde professionnel.`,
                    next_steps: `Je poursuis ma formation en ligne, notamment à travers la documentation officielle de Docker, mais aussi via des tutoriels écrits et vidéo qui me permettent d’approfondir les bonnes pratiques de conteneurisation et de déploiement.
                    J’aimerais également continuer à expérimenter sur des cas concrets pour mieux intégrer ces notions dans des projets réels.`
                }
            },
            {
                slug: 'kubernetes',
                name: `Kubernetes`,
                image: `k8s_logo.png`,
                level: `Intermédiaire`,
                type: 'technical',
                percentage: 60,
                definition: `
                Kubernetes (k8s) est un système open source qui vise à fournir une plate-forme permettant d'automatiser le déploiement, la montée en charge et la mise en œuvre de conteneurs d'application sur des serveurs. 
                Il fonctionne avec toute une série de technologies de conteneurisation, et est souvent utilisé avec Docker.<br><br>

                Kubernetes est une compétence stratégique pour orchestrer des applications conteneurisées dans des environnements professionnels plus complexes, notamment dans un contexte de déploiement cloud.
                Elle permet de gérer automatiquement la scalabilité, la disponibilité, la résilience et la répartition des ressources, ce qui est essentiel pour garantir un service fiable et continu.<br><br>

                Dans le monde actuel, où les entreprises recherchent des infrastructures plus flexibles et plus sûres, cette compétence devient un véritable atout pour concevoir des architectures modernes, performantes et adaptées aux besoins évolutifs des projets.
                Elle me permet également d’avoir une vision plus complète du déploiement et de la production applicative, au-delà du simple développement.`,
                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Pour ce projet j'ai pu concevoir et développer une application complète dans le cadre de mon alternance chez SAP lors d'un projet de recherche en cybersécurité. 
                        L'objectif était de configurer et déployer l’ensemble des services du projet sur SAP BTP, la plateforme cloud de SAP.<br><br>

                        J'ai alors déployé l'ensemble de mon projet sur SAP BTP avec l'aide d'image Docker précédemment créée.
                        J’ai donc configuré les déploiements des conteneurs, les volumes des bases de données, les services permettant la communication entre les pods, ainsi que les ConfigMaps et les Secrets pour gérer les variables d’environnement et les données plus sensibles, comme les clés d’API.
                        J’ai également créé des configurations pour des composants spécifiques à SAP BTP, comme des API Rules, afin d’exposer les services à l’extérieur du cluster.<br><br>
                        
                        Aujourd’hui, le projet est déployable sur SAP BTP et même disponible sous la forme d’un module communautaire.
                        Un opérateur Kubernetes permet de déployer l’application à l’aide de son propre fichier de configuration et gère automatiquement certains incidents, comme le dysfonctionnement des pods et leur redémarrage.`
                    }
                ],
                autocritique: {
                    description: `Je maîtrise les concepts de base de Kubernetes : création de pods et de déploiements, gestion des volumes, des services, des ConfigMaps et des Secrets.
                    Je suis capable de créer et de configurer des environnements de déploiement pour des applications conteneurisées, ainsi que de les déployer sur des plateformes cloud telles que SAP BTP Kyma.
                    J'ai un niveau intermédiaire de maîtrise de cette technologie.`,
                    my_profile: `Kubernetes est une compétence complémentaire à Docker, qui m’a permis d’orienter mon profil vers une dimension plus DevOps.
                    Il me permet de déployer des applications conteneurisées dans des environnements cloud.
                    Cette compétence constitue un véritable atout pour les entreprises souhaitant faire évoluer ou étendre leur architecture vers le cloud.`,
                    speed: `Tout comme Docker, l’apprentissage de Kubernetes a été exigeant, mais facilité par les similitudes conceptuelles entre les deux outils.
                    J’ai d’abord acquis les bases en déployant de petites applications en local, avant de passer à des déploiements plus complexes dans des environnements cloud exigeants.
                    L’apprentissage de l’opérateur Kubernetes a toutefois été plus complexe, car il nécessite une bonne compréhension des concepts de Kubernetes et de la manière dont les ressources sont gérées dans un cluster.`,
                    step_back: `Kubernetes peut être complexe à appréhender, mais il permet d’acquérir des compétences solides en DevOps et en déploiement d’applications.
                    Une bonne maîtrise d’outils préalables comme Docker, ainsi qu’une bonne compréhension des architectures orientées cloud, sont indispensables.
                    Il s’agit néanmoins d’un outil très puissant, particulièrement pertinent dans un contexte où les architectures cloud prennent une place de plus en plus importante.`
                },
                evolution: {
                    description: `À moyen terme, mon objectif est d’approfondir mes connaissances sur la sécurisation des architectures Kubernetes, notamment à travers les mécanismes d’autorisations, les rôles et les politiques d’accès, ainsi que sur la protection des routes d’API.
                    Je souhaite également mieux comprendre la gestion de services plus avancés et les bonnes pratiques liées à la résilience, à la surveillance et à la maintenance d’un cluster.
                    Cette évolution me permettra de renforcer mes compétences en déploiement cloud et d’aborder des architectures plus solides, plus sécurisées et plus professionnelles.`,
                    next_steps: `Je poursuis ma formation en ligne, principalement via la documentation officielle de Kubernetes, complétée par des tutoriels spécialisés sur la sécurité des applications et les bonnes pratiques d’architecture.
                    Je souhaite aussi continuer à pratiquer sur des environnements de déploiement concrets afin d’asseoir ces compétences de manière plus durable.`
                }
            },
            {
                slug: 'vuejs',
                name: `Vue.js`,
                image: `Logo-Vuejs.png`,
                level: `Intermédiaire`,
                type: `technical`,
                percentage: 50,
                definition: `
                Vue.js, est un framework JavaScript open-source utilisé pour construire des interfaces utilisateur et des applications web monopages.<br><br>

                Vue.js est un framework particulièrement intéressant pour développer des interfaces utilisateur modernes, réactives et ergonomiques, tout en restant relativement simple à adopter.
                Cette compétence me permet de créer des applications web dynamiques, d’organiser mon code de manière modulaire et d’améliorer l’expérience utilisateur grâce à une structure claire et efficace.<br><br>
                
                Dans un contexte professionnel, Vue.js est très pertinent pour des projets où la rapidité de mise en œuvre, la qualité visuelle et la facilité de maintenance sont importantes.
                Il s’inscrit dans une démarche de développement web actuelle, orientée vers des interfaces plus interactives, plus accessibles et plus adaptées aux attentes des utilisateurs.`,
                projects: [
                    {
                        title: `Portfolio`,
                        link: `/projects?project=portfolio`,
                        description: `
                        Pour ce projet, j'ai pu concevoir et développer un site vitrine avec VueJS dans le cadre de mon mastère en ingénierie logicielle.
                        L'objectif était de créer un portfolio moderne et performant pour présenter mes compétences, mes projets et mon parcours professionnel.<br><br>

                        J'ai alors conçu et développé l’application entièrement en Vue.js, en utilisant des composants réutilisables, le routage pour naviguer entre les différentes sections et des animations pour améliorer l’expérience utilisateur.
                        Mon portfolio respecte l’ensemble des critères définis et intègre également des fonctionnalités comme la gestion des formulaires de contact et l’affichage dynamique à travers des modals.<br><br>
                        
                        Ce projet m’a permis de mettre en pratique mes connaissances en Vue.js et de créer une application web moderne et performante.
                        Aujourd'hui le projet est accessible en ligne et constitue un exemple concret de mes compétences en développement front-end avec Vue.js.`
                    }
                ],
                autocritique: {
                    description: `Je maîtrise les concepts de base de Vue.js, tels que les composants, les services et le routage.
                    Je suis capable de créer des applications simples, comme des sites vitrines, d’y intégrer du responsive design et des formulaires.
                    Il me reste toutefois de nombreux aspects à approfondir, notamment l’intégration d’API et la création de composants plus complexes.
                    J’ai un niveau débutant à intermédiaire en Vue.js et je souhaite continuer à progresser pour atteindre un niveau avancé.`,
                    my_profile: `Vue.js est une compétence non négligeable dans mon profil.
                    C’est toujours un plus de la maîtriser pour disposer d’un large éventail d’options et créer des interfaces utilisateur modernes.
                    Ce framework me permet de concevoir efficacement des interfaces grâce à sa simplicité d’utilisation.
                    Cette compétence étant recherchée sur le marché du travail, il est essentiel d’en maîtriser les bases et d’en approfondir progressivement les concepts avancés.`,
                    speed: `L’apprentissage de Vue.js a été relativement simple.
                    Grâce à mes connaissances en Angular et en JavaScript, j’ai su m’adapter rapidement à ce framework.
                    Sa courbe d’apprentissage rapide facilite la compréhension et la maîtrise des concepts fondamentaux.
                    Ce framework est accessible, agréable à utiliser et ressemble assez aux autres frameworks disponibles, ce qui m’a permis de progresser rapidement dans la création d’applications web dynamiques et interactives.`,
                    step_back: `Vue.js est un framework accessible et agréable à utiliser.
                    Néanmoins, de solides bases en JavaScript restent indispensables, et des connaissances dans d’autres frameworks constituent un réel avantage.
                    Comme Vue.js évolue rapidement, il est important de se référer régulièrement à la documentation et de suivre les changements entre les versions.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite développer davantage cette compétence afin de consolider mes bases et d’approfondir des concepts plus complexes, dans l’objectif de faire de Vue.js une compétence majeure de mon profil.
                    Je souhaite notamment renforcer ma maîtrise de la création de composants plus avancés, de l’intégration d’API et de l’architecture d’applications plus ambitieuses.
                    Cette progression me permettra non seulement d’ajouter un framework supplémentaire à mon parcours, mais aussi d’élargir mes opportunités professionnelles dans un marché du travail qui valorise fortement les compétences front-end modernes.`,
                    next_steps: `Je poursuis ma formation en ligne, notamment à travers la documentation officielle de Vue.js, ainsi que des tutoriels écrits et vidéo sur des plateformes comme YouTube.
                    J’aimerais aussi continuer à pratiquer sur des projets personnels plus complets afin de transformer cette compétence en véritable atout de niveau avancé.`
                }
            },
            {
                slug: 'php',
                name: `PHP`,
                image: `php-logo.png`,
                level: `Débutant`,
                type: 'technical',
                percentage: 30,
                definition: `
                PHP est un langage de script généraliste et populaire, particulièrement adapté au développement web. 
                Rapide, flexible et pragmatique, PHP est le moteur de tout, du simple blog aux sites web les plus populaires au monde.<br><br>
                
                PHP reste une compétence pertinente dans le développement web professionnel, notamment pour maintenir, faire évoluer ou moderniser des applications déjà existantes.
                Ce langage permet de créer des solutions dynamiques, d’interagir avec des bases de données et de générer du contenu web de manière efficace, tout en s’intégrant à de nombreux environnements techniques.<br><br>
                
                Même si de nouveaux outils ont émergé, PHP conserve une forte présence dans de nombreux projets, notamment dans des systèmes plus traditionnels ou des applications métier encore en production.
                Cette compétence me permet donc d’apporter une valeur ajoutée sur des projets où la continuité technique et la maintenance des applications existantes sont essentielles.`,
                projects: [
                    {
                        title: `Auribeau Judo`,
                        link: `/projects?project=auribeau-judo`,
                        description: `
                        Pour ce projet, j'ai pu refondre et développer un site complet pour mon ancien club de judo en PHP.
                        L'objectif étant de moderniser un site devenu obsolète, auparavant développé uniquement en HTML et doté de fonctionnalités vieillissantes mais aussi pouvoir appliquer mes connaissances en PHP.<br><br>
                        
                        J’ai donc conçu un site plus performant en PHP et ajouté la gestion des actualités du club via un back-office, afin que les administrateurs puissent facilement mettre à jour le contenu sans intervenir directement dans le code.
                        J’ai également utilisé des bibliothèques pour stocker différentes données (actualités, images, etc.) dans une base de données et les afficher de manière dynamique sur le site.<br><br>
                        
                        Le site est aujourd'hui toujours en production, consultable et performant.`
                    }
                ],
                autocritique: {
                    description: `Je maîtrise les concepts de base de PHP, comme la connexion à une base de données, l’affichage de pages avec HTML, la gestion des requêtes GET et POST, des sessions et des formulaires.
                    Je suis capable de créer des applications simples, mais il me reste beaucoup à apprendre, notamment sur l’utilisation de frameworks PHP, qui rendraient mes applications plus performantes et plus faciles à maintenir.
                    J’ai un niveau débutant en PHP et souhaite continuer à progresser pour atteindre un niveau intermédiaire.`,
                    my_profile: `PHP est une compétence complémentaire qui enrichit mon expérience en développement web et renforce mon profil full stack.
                    Elle me permet de maintenir et d’améliorer des applications plus anciennes ou d’en concevoir de nouvelles.
                    Cette compétence reste recherchée sur le marché du travail et m’est utile pour mieux comprendre les langages de programmation côté serveur et la maintenance d’applications existantes.`,
                    speed: `Mon apprentissage de PHP s’est fait progressivement.
                    J’ai d’abord découvert ce langage pendant mes études, puis je me suis perfectionné sur mon projet Auribeau Judo.
                    La syntaxe de PHP diffère parfois de celle de langages plus récents, mais elle reste accessible.
                    Sa maîtrise m’a toutefois demandé du temps, car ce langage a beaucoup évolué au fil des années, ce qui peut rendre certaines notions plus complexes à comprendre.`,
                    step_back: `PHP est un langage simple, mais certains concepts peuvent être difficiles à appréhender.
                    Il faut notamment avoir des bases en HTML et comprendre la gestion des requêtes HTTP.
                    L’utilisation de frameworks PHP peut grandement faciliter la prise en main du langage et améliorer l’efficacité, les performances et la maintenabilité des applications.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite renforcer mes bases en PHP, notamment parce que cette compétence a été moins utilisée récemment, et développer une meilleure compréhension des bonnes pratiques associées à ce langage.
                    Je souhaite également apprendre à utiliser des frameworks PHP plus modernes comme Laravel, afin de mieux appréhender les architectures actuelles et gagner en efficacité sur des projets web plus structurés.
                    Cette progression me permettra d’améliorer ma polyvalence et d’envisager des projets back-end plus complets avec plus de confiance.`,
                    next_steps: `Je poursuis ma formation en ligne, notamment à travers la documentation officielle de PHP, ainsi que des tutoriels dédiés à l’utilisation de frameworks comme Laravel.
                    J’aimerais également réinvestir cette compétence dans des projets concrets afin de progresser de manière plus rapide et plus concrète.`
                }
            },
            {
                slug: 'autonomie',
                name: `Autonomie`,
                image: `autonomie.png`,
                level: `Intermédiaire`,
                type: 'soft',
                percentage: 60,
                definition: `
                L’autonomie est l’une des compétences qui me permet d’avancer efficacement sur des projets concrets, même quand les consignes ne sont pas complètement détaillées.
                Je suis capable de structurer mon travail, définir mes priorités, chercher des solutions par moi-même, anticiper les obstacles et prendre des initiatives quand un blocage apparaît.
                Sur des sujets techniques comme sur des sujets plus organisationnels, cette compétence se traduit par une vraie capacité à avancer, à maintenir le rythme du projet, à garder une vue d’ensemble et à tenir une progression cohérente sans avoir besoin d’être guidé à chaque étape.
                Elle me permet aussi de travailler de manière plus sereine, d’assumer une partie de la responsabilité du projet et d’apporter une contribution utile dès que les premières bases sont posées.`,

                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Pendant mon alternance chez SAP, j’ai dû mener une partie importante du projet avec un niveau d’autonomie élevé.
                        Étant le seul développeur sur le projet, j'ai dû gérer des aspects techniques, organisationnels et fonctionnels de manière indépendante avec un minimum de supervision.<br><br>

                        J’ai organisé le travail au fil des semaines, pris des décisions techniques, réglé des problèmes de configuration, ajusté certaines solutions en fonction des besoins réels et fait évoluer la plateforme sans attendre une validation constante à chaque étape.
                        Cette expérience m’a appris à avancer de manière plus indépendante, à garder une vue d’ensemble sur l’ensemble du périmètre, à identifier rapidement les points sensibles et à résoudre des difficultés concrètes au fur et à mesure.`
                    },
                    {
                        title: `Portfolio`,
                        link: `/projects?project=portfolio`,
                        description: `
                        La réalisation de mon portfolio a demandé une autonomie importante, car j’ai dû piloter l’ensemble du projet de bout en bout.
                        J’ai choisi la structure, défini les contenus, géré les étapes de développement, ajusté les éléments au regard des retours reçus et veiller à ce que l’ensemble reste cohérent d’un point de vue technique et visuel.
                        C’est un exemple concret de la manière dont je peux prendre en charge un projet avec méthode, initiative et une bonne capacité à faire des choix pertinents sans me perdre dans les détails.`
                    },
                    {
                        title: `PMT`,
                        link: `/projects?project=pmt`,
                        description: `
                        Dans le cadre du projet PMT, réalisé lors de mon mastère en ingénierie logicielle, j’ai travaillé de manière autonome sur un projet de bout en bout, depuis la compréhension des besoins jusqu’à la mise en place d’une application fonctionnelle.<br><br>
                        
                        Seulement à partir de user stories, j'ai pris en charge la conception de l’architecture de l’application, le développement d’une interface Angular et l’implémentation du back-end avec Spring Boot.
                        J’ai aussi travaillé sur la base de données, les tests automatisés, la documentation et l’industrialisation du projet avec Docker et une chaîne d’intégration continue en autonomie à partir des consignes du cahier des charges.`
                    }
                ],
                autocritique: {
                    description: `Je pense être capable de travailler en autonomie sur un projet, de progresser à partir de consignes claires et de garder une bonne rigueur dans l’avancement des tâches.
                    J’aime pouvoir prendre la main sur un sujet, analyser un problème, faire des choix utiles, avancer sans perdre de temps et ajuster mon travail lorsque les conditions changent.
                    Cette capacité me permet de garder une progression stable, d’éviter de rester bloqué sur des détails inutiles et de continuer à produire efficacement même dans des contextes parfois incertains.`,
                    my_profile: `L’autonomie est une compétence centrale dans mon profil de développeur, car elle me permet d’être efficace, fiable et proactif.
                    Elle me donne la capacité d’assumer des responsabilités, d’agir sans attendre systématiquement une validation, de gérer une partie importante du travail de manière indépendante et d’apporter une vraie valeur dans un contexte professionnel où la réactivité et la prise d’initiative comptent beaucoup.`,
                    speed: `Cette compétence s’est construite progressivement au fil de mes expériences.
                    Au début, j’avais besoin de davantage de repères, mais la pratique m’a permis de gagner en assurance, en organisation et en capacité à gérer des sujets plus complexes de manière autonome.`,
                    step_back: `Pour moi, l’autonomie ne signifie pas travailler seul sans échange, mais savoir avancer avec méthode, prendre des initiatives, rester aligné avec les objectifs du projet et garder un bon niveau de qualité même quand les conditions ne sont pas parfaitement stabilisées.
                    C’est une compétence indispensable dans le développement, où il faut souvent prendre des décisions techniques, résoudre des problèmes, gérer plusieurs contraintes à la fois et maintenir la qualité du travail sans perdre de vue l’ensemble du contexte.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite renforcer mon autonomie en travaillant sur des projets plus ambitieux, où je devrais mieux gérer mon organisation, mes priorités et la qualité de mes livrables.
                    Je souhaite aussi gagner en confiance pour prendre davantage d’initiatives, anticiper les difficultés plus tôt et avancer avec plus de recul dans des situations professionnelles exigeantes.`,
                    next_steps: `Je compte poursuivre cette évolution en m’impliquant davantage sur des projets complets, en améliorant ma gestion du temps et en développant ma capacité à mener des missions de bout en bout avec méthode, rigueur et autonomie réelle.`
                }
            },
            {
                slug: 'auto-formation',
                name: `Capacité d'auto-formation`,
                image: `autoformation.png`,
                level: `Avancé`,
                type: 'soft',
                percentage: 70,
                definition: `
                La capacité d’autoformation est l’une des compétences les plus utiles dans un domaine où les technologies changent vite.
                Cette compétence me permet de rester à jour, d’acquérir rapidement de nouvelles connaissances et de m’adapter aux besoins changeants des projets.<br><br>

                Je suis capable d’identifier ce qu’il faut apprendre, de chercher les informations utiles, de tester des solutions concrètes, de comparer plusieurs approches et de les intégrer rapidement à mon travail.
                Sur plusieurs projets, cette aptitude m’a permis d’apprendre de nouvelles notions en peu de temps, de comprendre des outils plus complexes, d’adapter mon approche aux besoins du moment et d’avancer même lorsque je ne connaissais pas encore parfaitement le sujet.
                Elle me permet aussi de progresser de manière régulière, sans attendre que toutes les réponses soient déjà disponibles.`,
                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Au cours de mon alternance chez SAP, j’ai dû apprendre plusieurs technologies nouvelles pour moi afin mener le projet à bien.
                        J’ai commencé par lire la documentation des différentes technologies, puis j’ai reproduit des exemples concrets, testé des configurations, comparé des approches possibles et adaptés les solutions à mes besoins réels.<br><br>

                        Cette compétence m’a permis d’acquérir rapidement des bases solides sur des outils DevOps comme Kubernetes, Angular, Docker ou encore les environnements cloud (SAP BTP) dont je ne maîtrisais pas encore les concepts.
                        Mais aussi de monter en compétence sur des technologies déjà connues comme Angular ou NodeJS.<br><br>

                        Avec ce projet, j'ai sur développer une vraie capacité à apprendre vite dans un contexte technique exigeant.`
                    },
                    {
                        title: `Datahub`,
                        link: `/projects?project=datahub`,
                        description: `
                        Sur ce projet, j’ai dû appréhender des technologies inconnues pour moi, comme Angular, Node.js ou MongoDB.
                        En effet, étant encore en phase d’apprentissage, j’ai dû me former rapidement sur ces technologies pour pouvoir contribuer efficacement au projet.<br><br>

                        J’ai donc développé ma capacité à apprendre de manière autonome, à comprendre les concepts clés, à me repérer dans une nouvelle stack, à identifier rapidement les éléments essentiels et à les appliquer au plus près des besoins du projet.
                        Ce projet m’a montré qu’il est possible d’acquérir des compétences utiles très rapidement si l’on sait s’organiser, se documenter et tester concrètement.`
                    }
                ],
                autocritique: {
                    description: `Ma capacité d’autoformation repose surtout sur ma curiosité, ma motivation à comprendre et mon goût pour l’expérimentation.
                    J’ai tendance à chercher des solutions par moi-même, à me documenter sérieusement, à reproduire des exemples concrets, à tester plusieurs pistes et à progresser par la pratique plutôt que par une simple lecture passive des concepts.
                    Cette manière de travailler me permet d’apprendre plus vite et de retenir plus facilement ce qui est vraiment utile dans un contexte réel.`,
                    my_profile: `La capacité à s’autoformer est un pilier important de mon parcours.
                    Elle me permet d’adapter mon apprentissage aux besoins du moment, d’acquérir rapidement de nouvelles compétences et de rester à jour dans un domaine où les technologies évoluent sans cesse.
                    C’est aussi une compétence très précieuse pour un profil qui souhaite évoluer vers des postes techniques et innovants.`,
                    speed: `Cette compétence s’est développée naturellement au fil de mes expériences.
                    Je n’ai pas toujours eu des repères tout prêts, mais j’ai appris à me former de manière efficace, à structurer mon apprentissage et à transformer rapidement des connaissances théoriques en compétences opérationnelles.`,
                    step_back: `Pour moi, l’autoformation ne consiste pas seulement à apprendre de nouvelles choses, mais à savoir s’adapter, rester curieux et intégrer de nouveaux savoirs de façon autonome.
                    Dans un métier aussi évolutif que le développement, c’est une compétence indispensable pour ne pas se figer et continuer à évoluer à long terme.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite continuer à renforcer cette compétence en affinant mes méthodes d’apprentissage, en structurant mieux ma veille technologique et en restant attentif aux évolutions du secteur.
                    Je veux également améliorer ma capacité à intégrer rapidement de nouveaux outils et à les appliquer de manière pertinente dans des projets concrets.`,
                    next_steps: `Je poursuis mon apprentissage à travers des formations, des ressources techniques et des projets personnels afin de consolider cette compétence et de la rendre encore plus efficace dans mon parcours professionnel.`
                }
            },
            {
                slug: 'communication',
                name: `Communication`,
                image: `communication.png`,
                level: `Intermédiaire`,
                type: 'soft',
                percentage: 40,
                definition: `
                La communication est une compétence essentielle dans un environnement professionnel, car elle me permet de transmettre des idées, des besoins et des solutions de manière claire et adaptée.
                Elle joue un rôle majeur dans la réussite des projets, que ce soit pour expliquer un choix technique, présenter un travail, partager un état d’avancement, faciliter les échanges au sein d’une équipe ou éviter qu’une information importante soit mal comprise.<br><br>

                Dans les situations concrètes, cette compétence se traduit par la capacité à expliquer un sujet complexe simplement, à reformuler une information utile, à donner les bons repères au bon moment et à éviter les malentendus qui ralentissent le travail ou créent de la confusion.`,
                projects: [
                    {
                        title: `Cloud active defense`,
                        link: `/projects?project=cloud-active-defense`,
                        description: `
                        Lors de mon alternance chez SAP, j’ai eu à présenter l’avancement du projet à des profils techniques et non techniques.
                        J’ai dû expliquer des choix de conception, clarifier des enjeux, adapter mon discours selon l’interlocuteur et faire en sorte que chacun puisse comprendre rapidement ce qui était en cours.<br><br>
                        J’ai aussi rédigé de la documentation pour les futurs développeurs, ce qui m’a permis de travailler la clarté, la structure et la transmission d’informations de manière durable et compréhensible sur le long terme.`
                    },
                    {
                        title: `Datahub`,
                        link: `/projects?project=datahub`,
                        description: `
                        Sur ce projet, la communication a été centrale, aussi bien avec l’équipe interne qu'avec le client.
                        Coté client j'ai su m'adapter à un interlocuteur non technique, répondre à ses besoins changeants, transmettre des informations nécessaires à la bonne compréhension du travail réalisé et veillé à ce que les échanges restent clairs même quand les priorités évoluaient.<br><br>
                        
                        Pour ce qui est de l'équipe interne, j’ai échangé régulièrement sur l’avancement des tâches, partagé les informations pertinentes comme les demandes clients et les points de blocage que j'ai rencontré.
                        Cette expérience m’a permis de renforcer ma capacité à communiquer de manière précise, professionnelle et adaptée au contexte, ce qui est essentiel dans un environnement de travail collaboratif.`
                    }
                ],
                autocritique: {
                    description: `Je m’efforce d’adopter une communication claire, structurée et adaptée à chaque interlocuteur.
                    J’essaie de faire en sorte que mes messages soient compréhensibles, utiles et cohérents, que je parle à un collègue technique, à un client ou à un public moins familier avec les sujets techniques.`,
                    my_profile: `La communication occupe une place importante dans mon profil professionnel.
                    Elle me permet de mieux collaborer, d’échanger efficacement avec les autres et de gagner en confiance dans les situations d’échange, qu’elles soient formelles ou informelles.
                    C’est une compétence qui renforce à la fois mon efficacité personnelle et la qualité de mes relations de travail.`,
                    speed: `Cette compétence s’est développée progressivement au fil de mes expériences.
                    Au départ, je n’étais pas toujours à l’aise pour prendre la parole ou expliquer des sujets techniques, mais les retours, les échanges et la répétition m’ont permis de gagner en assurance et en clarté.`,
                    step_back: `Pour moi, communiquer efficacement ne consiste pas seulement à parler, mais aussi à écouter, à adapter son niveau de langage et à chercher à faire comprendre sans ambiguïté.
                    C’est une compétence qui se construit dans la durée et qui est essentielle dans tous les environnements de travail collaboratif.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite continuer à améliorer ma communication en devenant plus à l’aise pour exposer mes idées, présenter mes projets et adapter mon discours selon mon interlocuteur.
                    Je veux aussi renforcer ma capacité à transmettre des informations techniques de manière plus simple, fluide et impactante.`,
                    next_steps: `Je souhaite poursuivre cette évolution en prenant davantage la parole lors des présentations, en participant plus activement aux échanges collectifs et en travaillant ma clarté, ma précision et mon aisance à l’oral comme à l’écrit.`
                }
            },
            {
                slug: 'relation-client',
                name: `Relation client`,
                image: `relation-client.png`,
                level: `Intermédiaire`,
                type: 'soft',
                percentage: 50,
                definition: `
                La relation client est une compétence importante car elle me permet de mieux comprendre des besoins parfois complexes, d’écouter activement et de transformer des attentes en solutions concrètes.
                Elle repose sur une combinaison d’écoute, d’adaptabilité et de sens du service, avec pour objectif de créer une relation de confiance durable.<br><br>

                Dans un contexte professionnel, cette compétence se traduit par la capacité à poser les bonnes questions, à reformuler ce qui a été compris, à repérer ce qui est vraiment important dans une demande et à proposer des réponses adaptées à la réalité du besoin, sans perdre de vue le contexte du projet ni les enjeux de chacun.`,
                projects: [
                    {
                        title: `Datahub`,
                        link: `/projects?project=datahub`,
                        description: `
                        Durant ce projet, j’ai été en contact direct avec le client dans un cadre où les besoins évoluaient régulièrement.
                        J’ai dû écouter attentivement, reformuler les demandes, prendre en compte les retours, ajuster les priorités et faire en sorte que les échanges restent utiles même lorsque les attentes se précisaient au fil du temps.<br><br>
                        
                        Cette expérience m’a permis de mieux comprendre l’importance de l’écoute active, de la réactivité, de la clarté dans les échanges et du fait qu’une bonne relation client repose autant sur la compréhension du besoin que sur la qualité de la réponse apportée.`
                    }
                ],
                autocritique: {
                    description: `J’essaie de développer une relation client professionnelle, attentive et constructive.
                    Je considère qu’il est essentiel d’écouter avec précision, de poser des questions utiles, de reformuler ce qui a été compris et d’adapter mon discours selon le profil de la personne avec laquelle je travaille, qu’elle soit technique ou non technique.
                    Cette attitude me permet de créer un climat de confiance et de rendre les échanges plus pertinents, plus fluides et plus efficaces.`,
                    my_profile: `La relation client est une compétence clé de mon profil car elle me permet de mieux comprendre les besoins métier, de créer du lien avec les interlocuteurs et de contribuer à la réussite des projets au-delà du simple aspect technique.
                    Elle me donne aussi davantage de crédibilité dans des contextes où la qualité de l’échange est aussi importante que la qualité du produit livré.`,
                    speed: `J’ai développé cette compétence au fil de mes expériences professionnelles, notamment grâce aux échanges réguliers avec des clients et à la nécessité d’adapter mon comportement selon les situations.
                    L’écoute active et la capacité à reformuler les besoins ont été des facteurs essentiels dans cette progression.`,
                    step_back: `Maintenir une bonne relation client demande de la transparence, de la réactivité et une réelle volonté de comprendre les enjeux sous-jacents à une demande.
                    Je pense qu’une relation de confiance se construit autant par la qualité de l’échange que par la qualité des solutions proposées, et qu’un bon suivi des échanges peut faire la différence sur la réussite d’un projet à moyen et long terme.`
                },
                evolution: {
                    description: `À moyen terme, je souhaite continuer à renforcer cette compétence en approfondissant mon écoute active, en améliorant ma capacité à transformer des besoins parfois flous en solutions concrètes et en devenant encore plus à l’aise dans les échanges avec des clients variés.
                    Je souhaite aussi progresser dans la capacité à anticiper certaines attentes et à proposer des réponses plus pertinentes et plus rassurantes.`,
                    next_steps: `Je souhaite poursuivre cette progression en multipliant les situations d’échange avec des clients, en affinant ma compréhension des besoins métiers et en travaillant davantage la clarté, la précision et la qualité de mes propositions.`
                }
            }
        ]}
    },
    mounted() {
        window.addEventListener('keydown', this.handleKeydown);

        // Check for query parameter and open the corresponding modal
        const skillSlug = this.route.query.skill;
        if (skillSlug) {
            const skillIndex = this.skills.findIndex(skill => skill.slug === skillSlug);
            if (skillIndex !== -1) {
                this.openModalIndex = skillIndex;
            }
        }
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
        <h1 class="view-title">Mes compétences</h1>
        <div class="skill-list-container">
            <div class="technical">
                <h2>Compétences techniques</h2>
                <div class="skill-list">
                    <template v-for="(skill, idx) in skills.filter(s => s.type === 'technical')" :key="idx">
                        <div class="skill-item" @click="openModalIndex = idx">
                            <div class="top-container">
                                <img :src="skill.image" :alt="skill.name + '-icon'" class="skill-image"/> 
                                <h2 class="skill-name">{{ skill.name }}</h2>
                            </div>
                            <div class="bottom-container">
                                <p class="skill-level">{{ skill.level }}</p>
                                <div class="skill-percentage-container">
                                    <div :style="{width: skill.percentage + '%'}" class="my-percentage"></div>
                                    <div class="rest-percentage"></div>
                                </div>
                            </div>
                        </div>
                        <Modal :visible="openModalIndex == idx" @close="openModalIndex = null">
                            <h2 class="modal-skill-title">{{ skill.name }}</h2>
                            <img :src="skill.image" :alt="skill.name" class="modal-skill-image"/>
                            <h3 class="modal-sub-title">Ma définition :</h3>
                            <p class="modal-text" v-html="skill.definition"></p>
                            <div class="project-container">
                                <h3 class="modal-sub-title">Mes éléments de preuve :</h3>
                                <div class="project" v-for="(project, pIdx) in skill.projects" :key="pIdx">
                                    <router-link class="project-link" :to="project.link">
                                        <b>{{ project.title }}</b>
                                    </router-link>
                                    <p class="modal-text" v-html="project.description"></p>
                                    <div class="project-link-container">
                                        <router-link :to="project.link">
                                            <LinkIcon/>
                                            <span class="link-name">{{ project.title }}</span>
                                        </router-link>
                                    </div>
                                </div>
                            </div>
                            <h3 class="modal-sub-title">Mon autocritique :</h3>
                            <p class="modal-text" v-html="skill.autocritique.description"></p><br>
                            <p class="modal-text" v-html="skill.autocritique.my_profile"></p><br>
                            <p class="modal-text" v-html="skill.autocritique.speed"></p><br>
                            <p class="modal-text" v-html="skill.autocritique.step_back"></p>
                            <template v-if="skill.evolution">
                                <h3 class="modal-sub-title">Mon évolution dans cette compétence :</h3>
                                <p class="modal-text" v-html="skill.evolution.description"></p>
                                <h4 class="modal-third-title">Formation en cours / à venir</h4>
                                <p class="modal-text" v-html="skill.evolution.next_steps"></p>
                            </template>
                        </Modal>
                    </template>
                </div>
            </div>
            <div class="soft">
                <h2>Compétences non techniques</h2>
                <div class="skill-list">
                    <template v-for="(skill, idx) in skills.filter(s => s.type === 'soft')" :key="idx">
                        <div class="skill-item" @click="openModalIndex = idx+6">
                            <div class="top-container">
                                <img :src="skill.image" :alt="skill.name + '-icon'" class="skill-image"/>
                                <h2 class="skill-name">{{ skill.name }}</h2>
                            </div>
                            <div class="bottom-container">
                                <p class="skill-level">{{ skill.level }}</p>
                                <div class="skill-percentage-container">
                                    <div :style="{width: skill.percentage + '%'}" class="my-percentage"></div>
                                    <div class="rest-percentage"></div>
                                </div>
                            </div>
                        </div>
                        <Modal :visible="openModalIndex == idx+6" @close="openModalIndex = null">
                            <h2 class="modal-skill-title">{{ skill.name }}</h2>
                            <img :src="skill.image" :alt="skill.name" class="modal-skill-image"/>
                            <h3 class="modal-sub-title">Ma définition :</h3>
                            <p class="modal-text" v-html="skill.definition"></p>
                            <div class="project-container">
                                <h3 class="modal-sub-title">Mes éléments de preuve :</h3>
                                <div class="project" v-for="(project, pIdx) in skill.projects" :key="pIdx">
                                    <router-link class="project-link" :to="project.link">
                                        <b>{{ project.title }}</b>
                                    </router-link>
                                    <p class="modal-text" v-html="project.description"></p>
                                    <div class="project-link-container">
                                        <router-link :to="project.link">
                                            <LinkIcon/>
                                            <span class="link-name">{{ project.title }}</span>
                                        </router-link>
                                    </div>
                                </div>
                            </div>
                            <h3 class="modal-sub-title">Mon autocritique :</h3>
                            <p class="modal-text" v-html="skill.autocritique.description"></p><br>
                            <p class="modal-text" v-html="skill.autocritique.my_profile"></p><br>
                            <p class="modal-text" v-html="skill.autocritique.speed"></p><br>
                            <p class="modal-text" v-html="skill.autocritique.step_back"></p>
                            <template v-if="skill.evolution">
                                <h3 class="modal-sub-title">Mon évolution dans cette compétence :</h3>
                                <p class="modal-text" v-html="skill.evolution.description"></p>
                                <h4 class="modal-third-title">Formation en cours / à venir</h4>
                                <p class="modal-text" v-html="skill.evolution.next_steps"></p>
                            </template>
                        </Modal>
                    </template>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
    .skill-list-container {
        display: flex;
        justify-content: space-between;
        margin-bottom: 4rem;
    }
    .technical, .soft {
        margin-top: 1rem;
        width: 48%;
        text-align: center;
    }
    .skill-list {
        display: flex;
        flex-direction: row;
        margin: 0 4%;
        width: 92%;
        flex-wrap: wrap;
        justify-content: center;
    }

    .skill-item {
        border: 1px solid #ccc;
        padding: 0.5rem 1rem;
        border-radius: 8px;
        width: 14rem;
        margin: 1rem;
        height: 20rem;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        cursor: pointer;
        transition: all 0.3s ease;
    }
    .skill-item:hover {
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        transform: translateY(-4px);
    }

    .skill-image {
        max-width: 100%;
        height: 15vh;
        border-radius: 4px;
        display: block;
        margin: 0 auto;
        object-fit: contain;
    }

    .skill-name {
        margin: 0.5rem 0;
        color: var(--secondary-color);
        text-align: center;
    }
    .skill-level {
        text-align: center;
        margin-bottom: 1rem;
        color: var(--secondary-color);
        font-weight: bold;
    }

    .skill-percentage-container {
        display: flex;
        height: 12px;
        overflow: hidden;
        margin-bottom: 1rem;
    }
    .my-percentage {
        background-color: var(--secondary-color);
        height: 100%;
        border-radius: 99px;
    }
    .rest-percentage {
        background-color: var(--tertiary-color);
        height: 100%;
        border-radius: 99px;
        flex-grow: 1;
        margin-left: 1%;
    }
    .modal-skill-title {
        margin-bottom: 1rem;
        color: var(--secondary-color);
        text-align: center;
    }
    .modal-skill-image {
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
    .project .project-link {
        text-decoration: none;
        color: var(--tertiary-color);
    }
    .project .project-link b {
        margin-bottom: 0.4rem;
    }
    .project .project-link:hover {
        text-decoration: underline;
    }
    .modal-third-title {
        margin-top: 1.4rem;
        margin-bottom: 0.5rem;
        color: var(--tertiary-color);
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

    @media screen and (max-width: 1900px){
        .skill-item {
            height: 15rem;
        }
        .skill-name {
            font-size: 1.2rem;
        }
        .skill-image {
            height: 10vh;
        }
    }
    @media screen and (max-width: 900px) {
        .skill-list-container {
            flex-direction: column;
            align-items: center;
        }
        .technical, .soft {
            width: 100%;
        }
    }
    @media screen and (max-width: 425px) {
        .skill-item {
            width: 7rem;
            height: 11rem;
        }
        .skill-name {
            hyphens: auto;
            font-size: 1rem;
        }
        .skill-image {
            height: 8vh;
        }
        .skill-level {
            font-size: 0.8rem;
            margin-bottom: 0.6rem;
        }
        .skill-percentage-container {
            margin-bottom: 0.6rem;
        }
    }
</style>