## Custom grid plugin

Sometimes you need to customize existing *Grid plugin*, or sometimes you need to create completely custom plugin. 

Creating completely custom plugin is almost same as customizing existing plugin, but you dont extend existing plugin and you have to implement all logic required by plugin interface. It is always good to create interfaces for your own plugins implementations. 

Here is sample where you have custom table body content renderer which adds *summary* line at first place of table data. This row is fixed and you can always see it.

**IMPORTANT**
Dont forget to register your own custom plugin. By registering it is ment to add it to `declarations`, `entryComponents`.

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

**components/spoluTableBodyContentRenderer.component.ts**
``` ts
import {Component, ChangeDetectionStrategy} from "@angular/core";
import {AdvancedTableBodyContentRendererComponent} from "@ng/grid";

/**
 * Component used for rendering tbody for 'TableContentRenderer' with "spolu" stlpec
 */
@Component(
{
    selector: 'tbody.spolu-content-renderer',
    templateUrl: 'spoluTableBodyContentRenderer.component.html',
    changeDetection: ChangeDetectionStrategy.OnPush
})
export class SpoluTableBodyContentRendererComponent<TData> extends AdvancedTableBodyContentRendererComponent<TData>
{
    //######################### public properties - inputs #########################

    /**
     * Static fixed first line of grid 'spolu'
     */
    public spolu: TData;
}
```

**components/spoluTableBodyContentRenderer.component.html**
``` html
<tr class="bold" *ngIf="!!spolu">
    <ng-template ngFor [ngForOf]="metadata?.columns" let-meta>
        <td [ngClass]="meta?.cellClass"
            [attr.data-header-title]="meta?.title">
            <ng-template [ngIf]="!meta?.bodyTemplate" [ngIfElse]="bodyTemplate">
                {{spolu[meta?.name]}}
            </ng-template>

            <ng-template #bodyTemplate [ngTemplateOutlet]="meta?.bodyTemplate" [ngTemplateOutletContext]="getColumnContext(spolu, meta, 0, startingIndex)">
            </ng-template>
        </td>
    </ng-template>
</tr>

<tr *ngFor="let datum of data; let index=index" [ngClass]="options?.rowCssClass(datum)" (click)="rowClick(datum, index)">
    <ng-template ngFor [ngForOf]="metadata?.columns" let-meta>
        <td [ngClass]="meta?.cellClass"
            [attr.data-header-title]="meta?.title">
            <ng-template [ngIf]="!meta?.bodyTemplate" [ngIfElse]="bodyTemplate">
                {{datum[meta?.name]}}
            </ng-template>

            <ng-template #bodyTemplate [ngTemplateOutlet]="meta?.bodyTemplate" [ngTemplateOutletContext]="getColumnContext(datum, meta, index, startingIndex)">
            </ng-template>
        </td>
    </ng-template>
</tr>
```

**components/sample.component.ts**
``` ts
import {Component} from '@angular/core';
import {GridOptions, AsyncDataLoaderOptions, SimpleOrdering, BasicPagingOptions, DataResponse, TableContentRendererOptions} from "@ng/grid";

import {DataService, Address} from '../services/api/sample';
import {SpoluTableBodyContentRendererComponent} from './spoluTableBodyContentRenderer.component';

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
    constructor(private _dataSvc: DataService)
    {
        this.gridOptions =
        {
            plugins:
            {
                contentRenderer:
                {
                    options: <TableContentRendererOptions>
                    {
                        plugins:
                        {
                            bodyRenderer:
                            {
                                type: SpoluTableBodyContentRendererComponent
                            }
                        }
                    }
                },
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