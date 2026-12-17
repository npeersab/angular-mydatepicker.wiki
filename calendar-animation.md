Test this animation [here](https://npeersab.github.io/angular-mydatepicker/). The animation is added to the date range picker demo.

```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
   #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions, CalAnimation} from '@npeersab/angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        dateFormat: 'dd.mm.yyyy',
        calendarAnimation: {in: CalAnimation.FlipDiagonal, out: CalAnimation.Rotate}

        // other options here
    }

    constructor() {}
}
```