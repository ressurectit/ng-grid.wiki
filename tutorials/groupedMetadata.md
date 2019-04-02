## Grouped metadata

Usage of *Grid* with `<grouped-table-metadata>` which represents `GroupedTableMetadataGathererComponent`. Allows to define and gather metadata for grouped header columns in table. Rest of metadata for columns is same as [All basic metadata](./basicMetadata). For now only one level of grouped header is supported.

- every column must be part of some group
- group columns metadata in groups are paired by `id` with columns metadata
- to display grouped header you must use custom header content renderer `GroupedTableHeaderContentRendererComponent`

<!-- **IMPORTANT**

To be able use grouped metadata you have to import `` -->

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
import {GridOptions, TableContentRendererOptions, GroupedTableHeaderContentRendererComponent} from "@ng/grid";

import {DataService, Address} from '../services/api/sample';

/**
 * Grouped grid sample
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
                ...
                contentRenderer:
                {
                    options: <TableContentRendererOptions>
                    {
                        plugins:
                        {
                            headerRenderer:
                            {
                                type: GroupedTableHeaderContentRendererComponent
                            }
                        }
                    }
                },
                ...
            }
        };
    }
}
```


**components/sample.component.html**
``` html
<ng-grid [gridOptions]="gridOptions">
    <grouped-table-metadata>
        <!-- group with custom template and 2 columns in it-->
        <table-group title="Country and city">
            <ng-template let-group>
                <div class="text-left">{{group?.title}}</div>
            </ng-template>

            <table-group-column id="country"></table-group-column>
            <table-group-column id="city"></table-group-column>
        </table-group>

        <!-- group with only one column and with title that is not visible -->
        <table-group title="Zip code" [titleVisible]="false">
            <table-group-column id="zip"></table-group-column>
        </table-group>

        <!-- group with custom css class applied to group and 2 columns in it -->
        <table-group title="Address street:" cssClass="text-right">
            <table-group-column id="street"></table-group-column>
            <table-group-column id="houseNumber"></table-group-column>
        </table-group>

        <!-- columns metadata definition as standard -->
        <basic-table-column id="country" name="country" title="Country"></basic-table-column>
        <basic-table-column id="city" name="city" title="City"></basic-table-column>
        <basic-table-column id="zip" name="zip" title="ZIP"></basic-table-column>
        <basic-table-column id="street" name="street" title="Street"></basic-table-column>
        <basic-table-column id="houseNumber" name="houseNumber" title="House number"></basic-table-column>
    </grouped-table-metadata>
</ng-grid>
```