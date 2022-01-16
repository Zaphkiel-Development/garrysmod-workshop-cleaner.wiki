# Pre-installation steps

Before starting the installation, add the eslint configuration to your pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Once you have done this, you need to upload the contents of the **panelfolder** folder to your **pterodactyl** folder (_depending on how you have named it_)

# Installation of the code

1. In `/app/Transformers/Api/Client/ServerTransformer.php` bellow `'node' => $server->node->name,` add :
```php
'nest_id' => $server->nest_id, 
```
2. In `resources/scripts/api/server/getServer.ts` under `node: string;` add : 
```js
nestId: number;
```
3. In the same file under `node: data.node,` add :
```js
nestId: data.nest_id,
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