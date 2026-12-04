# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Malik Mobarek
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >3 nœuds, tous en Ready. `k3d-lab-server-0` est le control-plane : c'est le master, il gère le cluster (API Server, planification des pods). `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les workers : ce sont eux qui font tourner les pods des applications.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >4 conteneurs : les 3 nœuds et le load balancer `k3d-lab-serverlb`. Dans k3d, un nœud est simplement un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment (`web`), un ReplicaSet (`web-68d995574f`) et un Pod (`web-68d995574f-xxxxx`).
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Le pod `web-68d995574f-ld72l` est passé en Terminating, et un nouveau pod `web-68d995574f-qrsjw` a été recréé tout seul. Le nom a changé. C'est le ReplicaSet qui maintient 1 pod en vie : dès qu'il en manque un, il le recrée.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, le message a disparu. Le système de fichiers d'un conteneur est éphémère : le nouveau pod repart de l'image nginx d'origine, et la modif faite à la main est perdue.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward vers un Service s'attache en réalité à un seul pod. Quand ce pod a été supprimé, le tunnel n'avait plus de cible et il a cassé.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >`kubectl create` est impératif : il crée la ressource et plante si elle existe déjà. `kubectl apply` est déclaratif : il lit le fichier YAML et crée ou met à jour la ressource pour qu'elle corresponde au fichier.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le `selector` indique vers quels pods le Service envoie le trafic, grâce aux labels. S'il ne correspond à aucun pod, le Service n'a pas d'endpoints et le site ne répond pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
> Kubernetes a réparti les 3 pods sur les 3 nœuds. Le control-plane en reçoit un aussi, parce que dans k3s le server peut faire tourner des pods.
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >`ImagePullBackOff`. C'est `kubectl describe pod <nom-du-pod>` qui donne la cause dans les Events : l'image `nginx:9.99` n'existe pas, donc impossible de la télécharger.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui. Pendant le rolling update, Kubernetes garde les anciens pods tant que le nouveau n'est pas prêt. Le nouveau pod n'a jamais démarré, donc les 3 anciens ont continué à servir le site.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://congenial-adventure-pjpvpxpg56qx3wj6-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Oui, `kubectl get deploy mario` le montre comme les autres. Le Deployment est presque identique à ceux créés en CLI, Portainer ajoute juste quelques labels/annotations à lui. Portainer et kubectl parlent au même composant : l'API Server du cluster.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >oui, le site reste accessible via l'Ingress (port 8081) même après suppression des pods, car il passe par le Service et non par un seul pod.

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
