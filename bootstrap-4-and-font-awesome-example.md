This example uses __bootstrap 4__ and __font awesome__ but it is possible use component also without them. 

Example is [here](https://npeersab.github.io/angular-mydatepicker/).
```html
<!-- add the following snippet inside your template -->
<div class="input-group">
  <!-- input box -->
  <input class="form-control" name="mydate" placeholder="Select a date" 
         angular-mydatepicker #dp="angular-mydatepicker" 
         [(ngModel)]="model" [options]="myDpOptions" 
         (dateChanged)="onDateChanged($event)"/>

  <!-- clear date button -->
  <div class="input-group-append">
    <button type="button" class="btn btn-secondary" *ngIf="model" (click)="dp.clearDate()">
      <i class="fa fa-close"></i>
    </button>
  </div>

  <!-- toggle calendar button -->
  <div class="input-group-append">
    <button type="button" class="btn btn-secondary" (click)="dp.toggleCalendar()">
      <i class="fa fa-calendar-o"></i>
    </button>
  </div>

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

  model: IMyDateModel = null;

  constructor() { }

  // optional date changed callback
  onDateChanged(event: IMyDateModel): void {
    // date selected
  }
}
```