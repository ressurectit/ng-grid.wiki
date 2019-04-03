## Filter form

Usage of *Grid* with filter. Filter is not part of grid, but you can easily use it with grid.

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

export interface AddressFilter extends Address
{
}
```

**components/sample.component.ts**
``` ts
import {Component} from '@angular/core';
import {FormGroup, FormBuilder} from "@angular/forms";
import {GridOptions, AsyncDataLoaderOptions, SimpleOrdering, BasicPagingOptions, DataResponse} from "@ng/grid";

import {DataService, Address} from '../services/api/sample';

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
     * Form group representing filter
     */
    public filter: FormGroup;

    //######################### private properties #########################

    /**
     * Gets default value for address filter
     */
    private get defaultFilterValue(): AddressFilter
    {
        return {
            country: null,
            city: null,
            zip: null,
            street: null,
            houseNumber: null
        };
    }

    //######################### constructor #########################
    constructor(private _dataSvc: DataService,
                formBuilder: FormBuilder)
    {
        this.filter = formBuilder.group(this.defaultFilterValue);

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
        let filterValue: AddressFilter = this.filter.value;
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
                    reqOrdering,
                    //its better to copy value to avoid changing filter when some transformations are done to filter before sending to server
                    filterValue)
            .toPromise();

        return {
            data: result.content,
            totalCount: result.totalElements
        };
    }
}
```

HTML is not part of sample, but you can bind your *FormGroup* to any *html*. Read [reactive forms](https://angular.io/guide/reactive-forms) for more information.