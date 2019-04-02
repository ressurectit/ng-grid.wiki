## Paging (plugin) outside of grid

Usage of *Grid* where paging plugin is moved out of grid component. Only instance of existing paging is provided into `GridOptions`.

- if you want to do it without complications you should initialize grid only in or after `AfterViewInit`.

**components/sample.component.ts**
``` ts
import {Component, ViewChild, AfterViewInit} from '@angular/core';
import {Grid, GridOptions, BasicPagingOptions, BasicPaging} from "@ng/grid";
import {reinitializeOptions} from "@ng/grid/extensions";

/**
 * Grid sample component
 */
@Component(
{
    ...
})
export class SampleComponent implements AfterViewInit
{
    //######################### public properties - template bindings #########################

    /**
     * Options for grid
     */
    public gridOptions: GridOptions;

    //######################### public properties - children #########################

    /**
     * Component used for rendering and handling paging
     */
    @ViewChild('paging')
    public paging: BasicPaging;

    /**
     * Component used for rendering grid
     */
    @ViewChild('grid')
    public grid: Grid;

    //######################### constructor #########################
    constructor(private _dataSvc: DataService)
    {
        this.gridOptions =
        {
            //turn of autoinitialization
            autoInitialize: false,
            plugins:
            {
                ...
                paging:
                {
                    //remove default paging type
                    type: null,
                    options: <BasicPagingOptions>
                    {
                        itemsPerPageValues: [15, 30, 60],
                        initialItemsPerPage: 15
                    }
                }
            }
        };
    }

    //######################### public methods - implementation of AfterViewInit #########################
    
    /**
     * Called when view was initialized
     */
    public ngAfterViewInit()
    {
        this.grid.execute(reinitializeOptions(
        {
            plugins:
            {
                paging:
                {
                    instance: this.paging
                }
            }
        };
    }
}
```

**components/sample.component.html**
``` html
<div>
    <ng-basic-paging #paging></ng-basic-paging>
</div>

<div>
some content ...
</div>

<ng-grid #grid [gridOptions]="gridOptions">
    ...
</ng-grid>
```