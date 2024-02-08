**⚠️ Attention: En raison de contraintes de temps, je ne suis plus en mesure d'assurer la mise à jour régulière ni le support technique pour mes addons. Ils restent disponibles à la vente, mais sachez qu'ils sont fournis en l'état, sans garantie de compatibilité future ou d'assistance technique. Merci de votre compréhension.**

# Étapes de pré-installation

Avant de commencer l'installation, ajoutez la configuration eslint à votre pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Une fois que vous avez fait cela, vous devez mettre en ligne le contenu du dossier **Resource-Files** vers votre dossier **pterodactyl** (_selon le nom que vous lui avez donné_).

# Installation du code

1. Dans `/app/Transformers/Api/Client/ServerTransformer.php` sous `'node' => $server->node->name,` ajoutez:
```php
'egg_id' => $server->egg_id, 
```
2. Dans `resources/scripts/api/server/getServer.ts` sous `node: string;` ajoutez: 
```js
eggId: number;
```
3. Dans le même fichier, sous `node: data.node,` ajoutez:
```js
eggId: data.egg_id,
```
4. Maintenant, dans `resources/scripts/components/server/settings/SettingsContainer.tsx` sous `import CopyOnClick from '@/components/elements/CopyOnClick';` ajoutez:
```js
import WorkshopCleanerBox from '@/components/server/settings/WorkshopCleanerBox';
```
5. Dans le même fichier, sous `const sftp = ServerContext.useStoreState(state => state.server.data!.sftpDetails, isEqual);` ajoutez :
```js
const eggId = ServerContext.useStoreState((state) => state.server.data?.eggId)
```
6. Et sous :
```js
<Can action={'settings.reinstall'}>
    <div css={tw`mb-6 md:mb-10`}>
        <ReinstallServerBox />
    </div>
</Can>
```
ajoutez :
```js
{eggId === 9 && ( // Remplacez le 9 par l'ID de votre egg Garry's Mod.
    <Can action={'file.delete'}>
        <WorkshopCleanerBox />
    </Can>
)}
```
7. **(En option)** Si vous avez plus d'un egg Garry's Mod, utilisez ce code au lieu de celui ci-dessus :
```js
{eggId && [9, 10, 11].includes(eggId) && ( // Remplacez les 9, 10 et 11 par l'identifiant de votre egg Garry's Mod.
    <Can action={'file.delete'}>
        <WorkshopCleanerBox />
    </Can>
)}
```
# Étapes de la post-installation
## Installer les dépendances
Les commandes suivantes installeront les dépendances nécessaires pour construire les actifs du Panel.

1. NodeJS 14 est nécessaire avant d'installer le gestionnaire de paquets.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Installez le gestionnaire de paquets et ses paquets.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Compiler pour la production
La commande suivante compilera le Panel avec vos changements.
```bash
yarn build:production
chown -R www-data:www-data *
```