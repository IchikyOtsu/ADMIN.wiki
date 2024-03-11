## Créer un User et l'ajouter au groupe docker

adduser user userl10
usermod -aG docker userl10

## Cloner le github de la configuration

D'abord installer : `sudo apt install git`

Dans un répertoire : 

```
git clone https://github.com/IchikyOtsu/l2-10.ephec-ti.be
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

* Copiez votre clé SSH publique :
`cat ~/.ssh/id_ed25519.pub`
* Sur GitHub, allez dans Settings > SSH and GPG keys > New SSH key, donnez un titre à votre clé, collez le contenu, puis cliquez sur Add SSH key.

Si vous avez un fichier de configuration SSH (~/.ssh/config), assurez-vous qu'il est correctement configuré pour GitHub. Par exemple :
```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519 
```
Redémarrer `sudo systemctl restart sshd`

Revenez sur le repo git : 

```
git remote set-url origin git@github.com:IchikyOtsu/l2-10.ephec-ti.be.git
git config --global --add safe.directory /l2-10.ephec-ti.be
```


`ssh -T git@github.com` permet de vérifier si la connexion est bien établie

## Créer une image en utilisant la config du repo git

Allez dans `/l2-10.ephec-ti.be/dns` : 

``` 
docker build -t mon-bind-serveur .
docker run -d --name mon-serveur-dns -p 53:53/udp -p 53:53/tcp mon-bind-serveur:latest

dig @localhost www.l2-10.ephec-ti.be A

```

Vous avez maintenant une image avec la config personnalisé, le github permet de conserver la config même en cas de problème avec le VPS.






