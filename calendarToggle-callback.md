```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" (calendarToggle)="onCalendarToggle($event)">
```

```ts
import {IAngularMyDpOptions} from '@npeersab/angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    constructor() {}

    onCalendarToggle(event: number): void {
        console.log('onCalendarToggle(): Reason: ', event);
    }
}
```