```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker">
```

```ts
import {IAngularMyDpOptions} from '@npeersab/angular-mydatepicker';

export class MyApp {

    /*
    Change color of the navigate buttons to red.
    */
    myDatePickerOptions: IAngularMyDpOptions = {
        stylesData: {
            styles: `
                .myDpIconLeftArrow,
                .myDpIconRightArrow {
                    color: red;
                }  
            `
        }
        // other options here
    }

    constructor() {}
}
```