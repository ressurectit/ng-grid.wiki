## Working with grid from code

Usage of *Grid* from code. From code you should use only interfaces to interact with grid and plugins.

- `grid` property is initialized only in and after `AfterViewInit` phase
- you can delay initilization if you require explicit initialization by using `GridOptions.autoInitialize` set to `false`
- if you need to know if was grid initialized there is `Grid.initialized` `Observable<boolean>` which will tell you if grid was at least once initialized, it is called after each initialization
- all sample grid calls assume that proper plugin was correctly set
- method `Grid.execute` allows you to perform actions on grid which does not return values
- method `Grid.executeAndReturn` allows you to perform single action which returns value

**components/sample.component.ts**
``` ts
import {Component, ViewChild} from '@angular/core';
import {Grid, GridOptions, BasicPagingOptions} from "@ng/grid";
import {refreshData, setSyncData, refreshDataToDefaults, setPage, refreshData, getPage, reinitializeOptions, resetSelection, isSelectedAny, getSelectedData} from "@ng/grid/extensions";

/**
 * Grid sample component
 */
@Component(
{
    ...
})
export class SampleComponent
{
    //######################### public properties - template bindings #########################

    /**
     * Options for grid
     */
    public gridOptions: GridOptions;

    //######################### public properties - children #########################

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
            //you can turn of autoinitialization of grid, but then you have to initialize it manualy
            autoInitialize: true
            ...
        };
    }

    //######################### public methods - template bindings #########################

    /**
     * Method with samples of calling grid
     */
    public gridCodeSample()
    {
        //sets new sync data to grid and refresh grid
        this.grid.execute(setSyncData([...]),
                          refreshData(true));

        //sets page to grid and loads data
        let page = this.grid.execute(setPage(3));

        //gets current page of grid
        this.grid.executeAndReturn(getPage());

        //sets default page and items per page and refresh data
        this.grid.execute(refreshDataToDefaults(true));

        //refresh data
        this.grid.execute(refreshData(true));

        //reinitialize options to new options values, sets new items per page available values
        this.grid.execute(reinitializeOptions(
        {
            plugins:
            {
                paging:
                {
                    options: <BasicPagingOptions>
                    {
                        //available values for items per page buttons
                        itemsPerPageValues: [15, 30, 60, 120]
                    }
                }
            }
        }));

        //gets indication whether there is anything selected in grid
        let anythingSelected = this.grid.executeAndReturn(isSelectedAny());

        //resets selection of rows to none
        this.grid.execute(resetSelection());

        //gets selected rows (data that represents rows)
        let selectedData = this.grid.executeAndReturn(getSelectedData());
    }
}
```

**components/sample.component.html**
``` html
<ng-grid #grid [gridOptions]="gridOptions">
    ...
</ng-grid>
```