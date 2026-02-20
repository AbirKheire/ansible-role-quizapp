# ansible-role-quizapp

Déploie l’application Quiz (Node.js) sur Ubuntu.

## Fonctionnalités
- Installe git, curl et ca-certificates
- Installe Node.js via NodeSource
- Clone le dépôt
- Exécute `npm install` et `npm run build`
- Installe `serve` globalement

## Prérequis
- Ubuntu / Debian
- Accès Internet

## Variables
- `node_version` (par défaut : 23)

## Exemple d’utilisation
```yaml
- name: Déployer quizapp
  hosts: ubuntu
  become: true
  roles:
    - AbirKheire.ansible-role-quizapp