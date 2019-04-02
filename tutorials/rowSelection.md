## Row selection

Usage of *Grid* where you want to handle row selection. Grid itself allows you to use row selection.

- you have to use `AdvancedTableBodyContentRendererComponent` to be able to handle row selection in `html`
    - then you can use values in your custom `<ng-template>` context like `rowSelector` and `isSelected`
        - `rowSelector` is instance of `RowSelector` plugin
        - `isSelected` is indication whether current row is selected

**services/api/sample/sample.interface.ts**
``` ts
export interface Address
{
    country?: string;
    city?: string;
    zip?: string;
    street?: string;
    houseNumber?: string;
    id?: number;
}
```

**components/sample.component.ts**
``` ts
import {Component, ViewChild} from '@angular/core';
import {Grid, GridOptions, DataLoader, DataResponse, RowSelector, DATA_LOADER, ROW_SELECTOR} from "@ng/grid";
import {areSelectedAllOnPage, getSelectedData} from "@ng/grid/extensions";

import {Address} from '../services/api/sample';

export interface AddressSelected
{
    city?: string;
    street?: string;
    houseNumber?: string;
}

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

    /**
     * Indication whether are all selected
     */
    public selectedAll: boolean = false;

    //######################### public properties - children #########################

    /**
     * Component used for rendering grid
     */
    @ViewChild('grid')
    public grid: Grid;

    //######################### constructor #########################
    constructor()
    {
        this.gridOptions =
        {
            plugins:
            {
                ...
                rowSelector:
                {
                    options: <RowSelectorOptions<AddressSelected, Address, number>>
                    {
                        //gets unique id of each row
                        getRowId: item => item.id,
                        //transforms row into data that are selected, not require, if not specified whole row is returned
                        getRowData: item =>
                        {
                            return {
                                city: item.city,
                                houseNumber: item.houseNumber,
                                street: item.street
                            };
                        }
                    }
                }
            }
        };
    }

    //######################### public methods - implementation of AfterViewInit #########################

    /**
     * Called when view was initialized
     */
    public async ngAfterViewInit()
    {
        let dataLoader = this.grid.getPlugin<DataLoader<DataResponse<any>>>(DATA_LOADER);
        let rowSelector = this.grid.getPlugin<RowSelector<any, any, any>>(ROW_SELECTOR);

        rowSelector.selectedChange.subscribe(() => this._setSelectedFlags());
        dataLoader.resultChange.subscribe(() => this._setSelectedFlags());
    }

    //######################### public methods - template methods #########################

    /**
     * Generates export of selected data
     */
    public async useSelected()
    {
        let selected: AddressSelected[] = this.grid.executeAndReturn(getSelectedData());

        ...
    }

    //######################### private methods #########################

    /**
     * Method used for setting flags indicating selection
     */
    private _setSelectedFlags()
    {
        this.selectedAll = this.grid.executeAndReturn(areSelectedAllOnPage());

        this._changeDetector.detectChanges();
    }
}
```

**components/sample.component.html**
``` html
<ng-grid #grid [gridOptions]="gridOptions">
    ...

    <basic-table-column id="vyberRiadku" name="vyberRiadku" title="Výber riadkov">
        <!-- allows selection of all visible rows on page-->
        <ng-template #headerTemplate>
            <input type="checkbox" (click)="toggleAllSelected($event.target.checked, $event)" [checked]="selectedAll">
        </ng-template>

        <!-- allows selection of row using checkbox -->
        <ng-template #bodyTemplate let-item let-rowSelector="rowSelector" let-isSelected="isSelected">
            <input type="checkbox" (click)="rowSelector.selectItem(item, $event.target.checked)" [checked]="isSelected">
        </ng-template>
    </basic-table-column>
</ng-grid>
```