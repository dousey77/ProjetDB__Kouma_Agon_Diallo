Présentation

Pour ce projet, nous avons réalisé le Modèle Conceptuel de Données (MCD) d'une plateforme de type Capture The Flag (CTF). Cette plateforme permet à des participants de former des équipes, de s'inscrire à des événements, de résoudre des épreuves et de soumettre des réponses afin de gagner des points.

Choix de conception

Nous avons créé plusieurs entités afin de représenter les principaux éléments du système :

Participants : stocke les informations des utilisateurs de la plateforme.
Équipes : regroupe les participants qui jouent ensemble.
Événements : représente les compétitions organisées.
Épreuves : contient les défis proposés aux participants.
Domaines : permet de classer les épreuves par catégorie (Web, Cryptographie, OSINT, etc.).
Indices : fournit de l'aide aux équipes moyennant un coût en points.
Soumissions : enregistre les tentatives de réponse effectuées par les participants.

Nous avons également créé plusieurs associations pour représenter les liens entre ces entités, comme l'appartenance à une équipe, l'inscription à un événement, la création d'un événement, le déblocage d'indices ou encore les soumissions réalisées sur les épreuves.

Normalisation

Le modèle a été conçu de manière à limiter les redondances et à garantir la cohérence des données. Chaque entité possède une clé primaire et les relations entre les différentes informations sont représentées à l'aide d'associations.

Conclusion
Grâce à la partie , nous avons réalisé le MCD d'une plateforme CTF. Nous avons modélisé les différents éléments du système et leurs relations. Ce modèle permettra ensuite de construire la base de données.
