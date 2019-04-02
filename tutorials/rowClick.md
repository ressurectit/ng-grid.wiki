## Row click

Usage of *Grid* when you want handle click on row.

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
import {Component} from '@angular/core';
import {GridOptions, TableContentRendererOptions, AdvancedTableBodyContentRendererComponent, AdvancedTableBodyContentRendererOptions} from "@ng/grid";

import {Address} from '../services/api/sample';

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

    //######################### constructor #########################
    constructor()
    {
        this.gridOptions =
        {
            plugins:
            {
                ...
                contentRenderer:
                {
                    options: <TableContentRendererOptions>
                    {
                        plugins:
                        {
                            bodyRenderer:
                            {
                                type: AdvancedTableBodyContentRendererComponent,
                                options: <AdvancedTableBodyContentRendererOptions<Address>>
                                {
                                    rowClick: rowData => console.log(rowData)
                                }
                            }
                        }
                    }
                }
            }
        };
    }
}
```