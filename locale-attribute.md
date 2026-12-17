```html
<input angular-mydatepicker [(ngModel)]="model" [options]="myDatePickerOptions" 
    #dp="angular-mydatepicker" [locale]="locale">
```

```ts
import {IAngularMyDpOptions} from '@npeersab/angular-mydatepicker';

export class MyApp {
    myDatePickerOptions: IAngularMyDpOptions = {
        // options here...
    }

    // set default locale 'ja' (Japanese)
    locale: string = 'ja';

    constructor() {}
    
    // calling this method change locale (Russian)
    changeLocaleDynamically(): void {
        this.locale = 'ru';
    }
}
```