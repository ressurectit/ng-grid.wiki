## Custom grid actions

Sometimes it is required to perform some non standard operations on *Grid* from code. If you want to have these operations *reusable* it is good to define custom *Actions*. 

You can have 2 types of actions:
 - `GridAction` - defines action which does not return any value
 - `GridFunction<>` - defines action which returns value

**Action that returns value**
``` ts
import {GridFunction, DATA_LOADER, DataLoader} from "@ng/grid";

/**
 * Gets current data loaded
 */
export function getCurrentData<TData>(): GridFunction<TData[]>
{
    return grid =>
    {
        let dataLoader = grid.getPlugin<DataLoader<DataResponse<TData>>>(DATA_LOADER);

        return dataLoader.result.data;
    };
}
```

**Action that does not returns value**
``` ts
import {GridAction, PAGING, Paging, DATA_LOADER, DataLoader} from "@ng/grid";

/**
 * Sets items per page for grid
 * @param itemsPerPage Number of items per page that is going to be set
 */
export function setItemsPerPage(itemsPerPage: number): GridAction
{
    return grid =>
    {
        let paging = grid.getPlugin<Paging>(PAGING);
        let dataLoader = grid.getPlugin<DataLoader<any>>(DATA_LOADER);

        paging.itemsPerPage = itemsPerPage;
        paging.invalidateVisuals();
        dataLoader.loadData();
    };
}
```
