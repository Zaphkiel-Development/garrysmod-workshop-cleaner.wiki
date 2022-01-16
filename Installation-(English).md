Before starting the installation, add the eslint configuration to your pterodactyl

`cd /var/www/pterodactyl`
`wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore`
`wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml`

```js
import EasyPeasy, { Actions, State } from 'easy-peasy';
import { ApplicationStore } from '@/state';

declare module 'easy-peasy' {
    export function useStoreState<Result>(
        mapState: (state: State<ApplicationStore>) => Result,
    ): Result;

    export function useStoreActions<Result>(
        mapActions: (actions: Actions<ApplicationStore>) => Result,
    ): Result;
}
```