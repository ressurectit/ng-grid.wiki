## Basic simple usage

Basic simple usage of *Grid* with data loaded asynchronously from *REST* service and simple columns.

- `GridOptions` initialized with
    - default `AsyncDataLoaderComponent` with `dataCallback` for loading data asynchronously from rest
        - callback gets page and items per page which should be obtained
        - callback gets column that will be used for ordering or null if default ordering is set
    - default `BasicPagingComponent` initialized with intial items per page and available items per page, which will be offered to user
- html `<ng-grid>` created with 5 columns
    - columns are displaying properties of each row objects
        - name of property that is displayed is provided by `name` attribute
        - `id` attribute is used for identification of column, its good to set it to unique string, not used in this sample, but can be used for column selection
        - `title` attribute contains text that is displayed in header of each column

**services/api/sample/sample.interface.ts**
``` ts
export interface Address
{
    country?: string;
    city?: string;
    zip?: string;
    street?: string;
    houseNumber?: string;
}
```

**components/sample.component.ts**
``` ts
import {Component} from '@angular/core';
import {GridOptions, AsyncDataLoaderOptions, SimpleOrdering, BasicPagingOptions, DataResponse} from "@ng/grid";

import {DataService, Address} from '../services/api/sample';

/**
 * Basic grid sample with data loaded using async data loader from REST service, basic paging configuration, displaying simple values of columns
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

    //######################### constructor #########################
    constructor(private _dataSvc: DataService)
    {
        this.gridOptions =
        {
            plugins:
            {
                dataLoader:
                {
                    options: <AsyncDataLoaderOptions<Address, SimpleOrdering>>
                    {
                        //data callback used for getting data asynchronously
                        dataCallback: this._getData.bind(this)
                    }
                },
                paging:
                {
                    options: <BasicPagingOptions>
                    {
                        //available values for items per page buttons
                        itemsPerPageValues: [15, 30, 60],
                        //initial value of items per page, should be one of above
                        initialItemsPerPage: 15
                    }
                }
            }
        };
    }

    //######################### private methods #########################

    /**
     * Callback used for obtaining data
     * @param  {number} page Index of requested page
     * @param  {number} itemsPerPage Number of items per page
     * @param  {TOrdering} ordering Order by column name
     */
    private async _getData(page: number, itemsPerPage: number, ordering: SimpleOrdering): Promise<DataResponse<Address>>
    {
        let reqOrdering: Orderable = null;

        if(ordering)
        {
            reqOrdering = 
            {
                direction: ordering.orderByDirection,
                sort: ordering.orderBy
            };
        }

        let result = await this._dataSvc
            .getAll({
                        page: page - 1,
                        size: itemsPerPage
                    },
                    reqOrdering)
            .toPromise();

        return {
            data: result.content,
            totalCount: result.totalElements
        };
    }
}
```

**components/sample.component.html**
``` html
<ng-grid [gridOptions]="gridOptions">
    <basic-table-metadata>
        <basic-table-column id="country" name="country" title="Country"></basic-table-column>
        <basic-table-column id="city" name="city" title="City"></basic-table-column>
        <basic-table-column id="zip" name="zip" title="ZIP"></basic-table-column>
        <basic-table-column id="street" name="street" title="Street"></basic-table-column>
        <basic-table-column id="houseNumber" name="houseNumber" title="House number"></basic-table-column>
    </basic-table-metadata>
</ng-grid>
```