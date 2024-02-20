Connectez vous : `ssh debian@ipv4`

### 1. Mettre à jour le système d’exploitation

La mise à jour régulière de votre système d'exploitation est essentielle pour la sécurité. Elle permet de corriger les vulnérabilités connues et d'améliorer les performances globales.

- Sur un système basé sur Debian/Ubuntu, utilisez les commandes suivantes :
  ```bash
  sudo apt update
  sudo apt upgrade -y
  ```

- Pour un système CentOS/RHEL, utilisez :
  ```bash
  sudo yum update -y
  ```

### 2. Modifier le port d’écoute SSH par défaut

Changer le port par défaut (22) pour le service SSH peut réduire le nombre d'attaques automatisées.

- Éditez le fichier de configuration SSH (`/etc/ssh/sshd_config`) et modifiez la ligne `Port 22` en choisissant un nouveau port (ex : 2222).
- Redémarrez le service SSH pour appliquer les changements :
  ```bash
  sudo systemctl restart sshd
  ```

### 3. Créer un utilisateur avec des droits restreints

Le principe du moindre privilège recommande d'utiliser un compte utilisateur avec les droits nécessaires à ses tâches.

- Créez un nouvel utilisateur (ex : `monuser`) :
  ```bash
  sudo adduser monuser
  ```
- Ajoutez cet utilisateur au groupe `docker` (si vous utilisez Docker) :
  ```bash
  sudo usermod -aG docker monuser
  ```
- Testez la connexion SSH avec le nouvel utilisateur pour confirmer son bon fonctionnement avant de continuer.
`ssh user@ipv4 -p numéroDePort`

### 4. Désactiver l’accès SSH de l’utilisateur root

Pour augmenter la sécurité, il est conseillé de désactiver l'accès SSH direct pour l'utilisateur `root`.

- Dans `/etc/ssh/sshd_config`, mettez la ligne `PermitRootLogin` sur `no`.
- Redémarrez le service SSH.

### 5. Configurer le pare-feu

SOON