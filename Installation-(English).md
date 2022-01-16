### Pre-installation steps :

Before starting the installation, add the eslint configuration to your pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Once you have done this, you need to upload the contents of the **panelfolder** folder to your **pterodactyl** folder (_depending on how you have named it_)

### Installation of the code :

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