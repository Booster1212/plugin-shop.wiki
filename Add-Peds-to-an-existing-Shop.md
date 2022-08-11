import { Vector3 } from 'alt-worker';
import { ANIMATION_FLAGS } from '../../../../../shared/flags/animationFlags';
import { IShopLocation } from '../interfaces/IShop';

```typescript
export const bahamaMamasLocations: IShopLocation[] = [
    {
        x: -1394.1494140625,
        y: -603.96923828125,
        z: 30.3077392578125,
        isBlip: true,
    }
];
```
=> 
```typescript
export const bahamaMamasLocations: IShopLocation[] = [
    {
        x: -1394.1494140625,
        y: -603.96923828125,
        z: 30.3077392578125,
        isBlip: true,
        ped: {
            model: 's_m_y_airworker',
            heading: 180,
            pos: { x: -1377.6131591796875, y: -627.3362426757812, z: 30.813232421875 } as Vector3,
            animations: [
                {
                    name: 'idle_a',
                    dict: 'mini@strip_club@idles@bouncer_base',
                    duration: -1,
                    flags: ANIMATION_FLAGS.NORMAL,
                },
            ],
        },
    },
];
```