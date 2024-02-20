Connectez vous : `ssh debian@ipv4`

### 1. Mettre à jour le système d’exploitation

La mise à jour régulière de votre système d'exploitation est essentielle pour la sécurité. Elle permet de corriger les vulnérabilités connues et d'améliorer les performances globales.

- Sur un système basé sur Debian/Ubuntu, utilisez les commandes suivantes :
  ```bash
  sudo apt update
  sudo apt upgrade -y
  ```

### 2. Modifier le port d’écoute SSH par défaut

Changer le port par défaut (22) pour le service SSH peut réduire le nombre d'attaques automatisées.

- Éditez le fichier de configuration SSH (`/etc/ssh/sshd_config`) et modifiez la ligne `Port 22` en choisissant un nouveau port (entre 49152 et 65535 ).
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
- Ajouter les permissions : 
```sudo usermod -aG sudo username```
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
La documentation que vous avez fournie donne un aperçu complet sur comment configurer le pare-feu Iptables sur un serveur Linux. Iptables est un outil puissant pour sécuriser votre serveur en contrôlant le trafic entrant et sortant selon des règles précises. Voici un résumé des étapes clés pour configurer Iptables selon le guide :
Configurer le pare-feu sur votre serveur Linux pour sécuriser les accès est une étape cruciale. Vous avez le choix entre `iptables` et `ufw` (Uncomplicated Firewall), ce dernier étant plus simple à utiliser pour la plupart des utilisateurs. Voici comment vous pouvez configurer `ufw` pour laisser passer le trafic vers votre port SSH personnalisé et les ports DNS, tout en bloquant le reste par défaut.

### Installer UFW

Si `ufw` n'est pas déjà installé sur votre système, vous pouvez l'installer avec les commandes suivantes, selon votre distribution :

- Sur Ubuntu/Debian :
  ```bash
  sudo apt install ufw
  ```

#### Configuration de base de UFW

1. **Activer UFW**

   Avant d'activer `ufw`, assurez-vous que le port SSH est autorisé pour éviter d'être bloqué de votre serveur.

   - Attention comme on utilise un port personnalisé :
     ```bash
     sudo ufw allow portPerso
     ```

2. **Autoriser les ports DNS**

   Les ports DNS utilisent généralement le port 53 pour le trafic TCP et UDP. Pour autoriser le trafic DNS :
   ```bash
   sudo ufw allow 53/tcp
   sudo ufw allow 53/udp
   ```

3. **Activer le pare-feu**

   Après avoir configuré les règles de base, activez `ufw` :
   ```bash
   sudo ufw enable
   ```

   On vous demandera de confirmer l'opération car cela peut interrompre les connexions SSH en cours. Assurez-vous que le port SSH est correctement configuré avant de confirmer.

4. **Vérifier l'état et les règles de UFW**

   Pour vérifier que `ufw` est bien activé et voir les règles configurées :
   ```bash
   sudo ufw status verbose
   ```

Ce processus de configuration de base assure que seul le trafic sur votre port SSH et les ports DNS est autorisé, tout le reste étant bloqué par défaut. Cela crée une configuration de pare-feu minimale mais efficace pour protéger votre serveur.

#### Ajouter d'autres règles (pour plus tard)

Plus tard, si vous avez besoin d'autoriser le trafic sur d'autres ports (par exemple, pour un serveur web sur le port 80 pour HTTP ou le port 443 pour HTTPS), vous pouvez ajouter des règles spécifiques :

```bash
sudo ufw allow 80/tcp  # Pour HTTP
sudo ufw allow 443/tcp # Pour HTTPS
```
#### Notes : Comment désinstaller iptables :
```sudo apt-get remove --purge iptables```
