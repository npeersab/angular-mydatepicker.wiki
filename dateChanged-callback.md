```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" (dateChanged)="onDateChanged($event)"/>
```

```ts
import {IAngularMyDpOptions, IMyDateModel} from '@npeersab/angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    constructor() {}

    onDateChanged(event: IMyDateModel) {
        console.log('onDateChanged(): ', event);
    }
}
```