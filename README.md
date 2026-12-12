# TaskFlow · Gestion de tâches en équipe

[English](#english) · [GitHub](https://github.com/Soumah1)

**React · TypeScript · Framer Motion · dnd-kit**

Quand les tâches se répartissent entre courriels et documents, l’équipe perd le fil du sprint. TaskFlow rassemble les tâches dans un tableau Kanban et permet de suivre leur évolution. Ce dépôt présente le travail sur l’interface.

[Étude de cas et rôle dans l’équipe](https://soumah-portofolio.base44.app/projets/taskflow) · [Profil GitHub](https://github.com/Soumah1)

## Parcours de lecture

| Interaction | Fichier à ouvrir | Point technique |
| --- | --- | --- |
| Répartir les tâches par statut | [KanbanColumn.tsx](TASKFLOW/frontend/src/components/KanbanColumn.tsx) | Composition avec `ReactNode` et animation des colonnes |
| Modifier une tâche | [TaskItem.tsx](TASKFLOW/frontend/src/components/TaskItem.tsx) | Gestion de l’état local et des interactions |
| Réorganiser des blocs de contenu | [EditorPage.tsx](TASKFLOW/frontend/src/components/Editor/EditorPage.tsx) | Glisser-déposer et état partagé |
| Consulter les actions administratives | [AdminLogsTab.tsx](TASKFLOW/frontend/src/components/AdminLogsTab.tsx) | Chargement du journal depuis une API |

## Ma contribution

J’ai travaillé principalement sur le frontend et assuré le rôle de Scrum Master au troisième sprint.

## Périmètre du dépôt

Le point d’entrée pour la revue de code est le [dossier des composants](TASKFLOW/frontend/src/components). Les écrans dépendent notamment d’un client API et du magasin d’état de l’éditeur. Le manifeste frontend de cette version est vide. Le dépôt seul ne permet donc pas de reproduire une installation complète.

## English

**TaskFlow · React and TypeScript**

I worked on the frontend and served as Scrum Master in sprint three. Start with the [Kanban column](TASKFLOW/frontend/src/components/KanbanColumn.tsx), [task editor](TASKFLOW/frontend/src/components/TaskItem.tsx) and [block editor](TASKFLOW/frontend/src/components/Editor/EditorPage.tsx). This snapshot is intended for code review. Its empty frontend package manifest prevents a reproducible standalone installation.
