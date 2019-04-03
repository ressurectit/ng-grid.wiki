## Various pagings

*Grid* comes with few *Paging* plugins already created. Each paging has its own options.

Available pagings:
 - `NoPagingComponent` - represents paging component that is used when you dont want to user to select pages, there no paging and all data are displayed at once
 - `BasicPagingComponent` - basic paging which requires to know total count of all available items, allows user to select page numbers
 - `PreviousNextPagingComponent` - basic paging which does not require to know total cound of all availabel items, allows you to go to next, or previous page
 - `LoadMorePagingComponent` - paging where you have *load more* button, which loads next page and appends it to all data
 - `ContentVirtualScrollPagingComponent` - paging where content is loaded when you scroll container to at least some percentage of scroll bar position
 - `PageVirtualScrollPagingComponent` - paging where content is loaded when you scroll whole page to at least some percentage of scroll bar position

 **components/sample.component.ts**
``` ts
import {Component} from '@angular/core';
import {GridOptions, PreviousNextPagingComponent, PreviousNextPagingOptions} from "@ng/grid";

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
                paging:
                {
                    //type of paging you want to use
                    type: PreviousNextPagingComponent,
                    //paging specific options
                    options: <PreviousNextPagingOptions>
                    {
                        itemsPerPageValues: [10, 20, 50]
                    }
                }
            }
        };
    }
}
```