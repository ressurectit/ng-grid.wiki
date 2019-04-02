## Basic simple usage sync

Basic simple usage of *Grid* with data loaded synchronously. That means all data are provided to grid at once and grid will handle paging and ordering in javascript, on browser side. Data can be provided at initialization of grid, or later using extension method (see [Working with grid from code](./codeGrid)).

- `GridOptions` initialized with
    - `SyncDataLoaderComponent` with 3 rows of data
        - custom ordering method specified, not required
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
import {GridOptions, SyncDataLoaderComponent, SyncDataLoaderOptions, SimpleOrdering, BasicPagingOptions, DataResponse} from "@ng/grid";

import {DataService, Address} from '../services/api/sample';

/**
 * Basic grid sample with data loaded using sync data loader, basic paging configuration, displaying simple values of columns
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
                    //use sync data loader as grid data loader plugin
                    type: SyncDataLoaderComponent,
                    options: <SyncDataLoaderOptions<Address, SimpleOrdering>>
                    {
                        //all data used in data loader
                        data: 
                        [
                            {
                                country: "Slovakia",
                                city: "Banská Bystrica",
                                zip: "97401",
                                street: "Janka Chalupku",
                                houseNumber: "3"
                            },
                            {
                                country: "Slovakia",
                                city: "Bratislava",
                                zip: "82109",
                                street: "Trenčianska",
                                houseNumber: "56/A"
                            },
                            {
                                country: "Slovakia",
                                city: "Košice",
                                zip: "04011",
                                street: "Werferova",
                                houseNumber: "1"
                            }
                        ],
                        //custom ordering, does not have to be specified, defaults to function that orders using string ordering
                        orderData: (data: any[], ordering: SimpleOrdering) =>
                        {
                            if(!ordering)
                            {
                                return data;
                            }

                            return data.sort((a, b) =>
                            {
                                let aValue = getValue(a, ordering.orderBy);
                                let bValue = getValue(b, ordering.orderBy);
                                let aValueNum = +aValue;
                                let bValueNum = +bValue;

                                if(!isNaN(aValueNum) && !isNaN(bValueNum))
                                {
                                    aValue = aValueNum;
                                    bValue = bValueNum;
                                }

                                if(aValue < bValue)
                                {
                                    return ordering.orderByDirection == OrderByDirection.Ascendant ? -1 : 1;
                                }
                                else if(aValue > bValue)
                                {
                                    return ordering.orderByDirection == OrderByDirection.Ascendant ? 1 : -1;
                                }
                    
                                return 0;
                            });
                        }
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