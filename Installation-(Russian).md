**⚠️ Внимание: Из-за нехватки времени я больше не могу предоставлять регулярные обновления или техническую поддержку для моих аддонов. Они остаются доступны для покупки, но имейте в виду, что они предоставляются как есть, без гарантии будущей совместимости или технической поддержки. Спасибо за понимание.**

# Действия перед установкой

Перед началом установки добавьте конфигурацию eslint в свой птеродактиль.

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

После того, как вы это сделаете, вам нужно загрузить содержимое папки **Resource-Files** в вашу папку **pterodactyl** (_в зависимости от того, как вы ее назвали_)

# Установка кода

1. В `/app/Transformers/Api/Client/ServerTransformer.php` ниже `'node' => $server->node->name,` добавить :
```php
'egg_id' => $server->egg_id, 
```
2. В `resources/scripts/api/server/getServer.ts` под `node: string;` добавить : 
```js
eggId: number;
```
3. В том же файле под `node: data.node,` добавить :
```js
eggId: data.egg_id,
```
4. Теперь в `resources/scripts/components/server/settings/SettingsContainer.tsx` ниже `import CopyOnClick from '@/components/elements/CopyOnClick';
` добавить :
```js
import WorkshopCleanerBox from '@/components/server/settings/WorkshopCleanerBox';
```
5. В том же файле под `const sftp = ServerContext.useStoreState(state => state.server.data!.sftpDetails, isEqual);` добавить :
```js
const eggId = ServerContext.useStoreState((state) => state.server.data?.eggId)
```
6. И под :
```js
<Can action={'settings.reinstall'}>
    <div css={tw`mb-6 md:mb-10`}>
        <ReinstallServerBox />
    </div>
</Can>
```
добавить :
```js
{eggId === 9 && ( // Замените 9, 10, 11 на ID вашего яйца Garry's Mod. 
    <Can action={'file.delete'}>
        <WorkshopCleanerBox />
    </Can>
)}
```
7. **(Необязательно)** Если у вас есть более одного egg Garry's Mod, используйте этот код вместо приведенного выше:
```js
{eggId && [9, 10, 11].includes(eggId) && ( // Замените 9, 10, 11 на ID вашего яйца Garry's Mod. 
    <Can action={'file.delete'}>
        <WorkshopCleanerBox />
    </Can>
)}
```
# Действия после установки
## Установить зависимости
Следующие команды установят необходимые зависимости для создания ресурсов Панели.

1. NodeJS 14 требуется перед установкой менеджера пакетов
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Установите менеджер пакетов и его пакеты.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
```

## Компиляция
Следующие команды скомпилируют панель с вашими изменениями.
```bash
yarn build:production
chown -R www-data:www-data *
```

Спасибо `_Denis_#3966` за перевод.