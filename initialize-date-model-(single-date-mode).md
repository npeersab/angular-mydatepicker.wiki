This example shows on how to initialize date model in single date selection mode.
```html
<div class="input-box-container">
  <input class="input-box" placeholder="Click to select a date" 
    angular-mydatepicker name="mydate" (click)="dp.toggleCalendar()" 
    [(ngModel)]="model" [options]="myDpOptions" 
    #dp="angular-mydatepicker"/>
</div>
```

```ts
import {IAngularMyDpOptions, IMyDateModel} from '@npeersab/angular-mydatepicker';
// other imports are here...

export class MyTestApp {
  myDpOptions: IAngularMyDpOptions = {
    dateRange: false,
    dateFormat: 'dd.mm.yyyy'
    // other options are here...
  };

  myDateInit: boolean = true;
  model: IMyDateModel = null;

  constructor() { }

  ngOnInit() {
    if (myDateInit) {
        // Initialize to specific date (14.05.2019) with IMyDate object
        this.model = {isRange: false, singleDate: {date: { 
                                                            year: 2019, 
                                                            month: 5, 
                                                            day: 14 
                                                          }}};
    }
    else {
        // Initialize to today with javascript date object
        this.model = {isRange: false, singleDate: {jsDate: new Date()}};
    }
  }
}
```