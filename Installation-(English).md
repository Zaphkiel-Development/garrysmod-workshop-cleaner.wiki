**⚠️  Attention: Due to time constraints, I am no longer able to provide regular updates or technical support for my addons. They remain available for purchase, but please be aware that they are provided as-is, with no guarantee of future compatibility or technical assistance. Thank you for your understanding.**

# Pre-installation steps

Before starting the installation, add the eslint configuration to your pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Once you have done this, you need to upload the contents of the **Resource-Files** folder to your **pterodactyl** folder (_depending on how you have named it_)

# Installation of the code

1. In `/app/Transformers/Api/Client/ServerTransformer.php` bellow `'node' => $server->node->name,` add :
```php
'egg_id' => $server->egg_id, 
```
2. In `resources/scripts/api/server/getServer.ts` under `node: string;` add : 
```js
eggId: number;
```
3. In the same file under `node: data.node,` add :
```js
eggId: data.egg_id,
```
4. Now, in `resources/scripts/components/server/settings/SettingsContainer.tsx` under `import CopyOnClick from '@/components/elements/CopyOnClick';
` add :
```js
import WorkshopCleanerBox from '@/components/server/settings/WorkshopCleanerBox';
```
5. In the same file under `const sftp = ServerContext.useStoreState(state => state.server.data!.sftpDetails, isEqual);` add :
```js
const eggId = ServerContext.useStoreState((state) => state.server.data?.eggId)
```
6. And under :
```js
<Can action={'settings.reinstall'}>
    <div css={tw`mb-6 md:mb-10`}>
        <ReinstallServerBox />
    </div>
</Can>
```
add :
```js
{eggId === 9 && ( // Replace the 9 with the ID of your Garry's Mod egg 
    <Can action={'file.delete'}>
        <WorkshopCleanerBox />
    </Can>
)}
```
7. **(Optional)** If you have more than one Garry's Mod Eggs, use this code instead of the one above:
```js
{eggId && [9, 10, 11].includes(eggId) && ( // Replace the 9, 10, 11 with the ID of your Garry's Mod egg 
    <Can action={'file.delete'}>
        <WorkshopCleanerBox />
    </Can>
)}
```
# Post-installation steps
## Install Dependencies
The following commands will install the necessary dependencies for building the Panel assets.

1. NodeJS 14 is required before installing package manager
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Install the package manager and its packages.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Building for Production
The following command will rebuild the Panel with your changes.
```bash
yarn build:production
chown -R www-data:www-data *
```