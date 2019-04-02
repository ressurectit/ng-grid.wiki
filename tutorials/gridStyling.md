## Styling of grid

Usage of *Grid* when you need to provide custom styling. Custom styling can be provided for `Grid` itself and for visual *plugins*. 

- provided css classes are merged with defaults, so you dont have to provide them all, only classes that you change
- overriding css class replaces default value

**components/sample.component.ts**
``` ts
import {Component} from '@angular/core';
import {GridOptions, BasicPagingOptions, TableContentRendererOptions, TableHeaderContentRendererOptions} from "@ng/grid";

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
                    options: <BasicPagingOptions>
                    {
                        cssClasses:
                        {
                            displayedItemsCountSpan: 'hidden'
                        }
                    }
                },
                contentRenderer:
                {
                    options: <TableContentRendererOptions>
                    {
                        cssClasses:
                        {
                            containerDiv: 'my-css-class-for-container'
                        },
                        plugins:
                        {
                            headerRenderer:
                            {
                                options: <TableHeaderContentRendererOptions>
                                {
                                    cssClasses:
                                    {
                                        spanContent: 'th-span',
                                        spanOrderingDirection:
                                        {
                                            asc: 'up-icon',
                                            desc: 'down-icon'
                                        }
                                    }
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