## Global configuration

Grid and its plugins allows global configuration. That means you can provide configuration options using *Angular DI providers*. You can provide then on `'root'` level, or for requested `NgModules`, or on `Component` level. You can also override them as any other *Angular providers*. This allows you to create *customized* grid for whole application in one place.

Each plugin has its own options. 

You can provide:
 - global `GridOptions`
 - global plugin `Type<>`
 - global plugin *options*

**services/api/sample/sample.interface.ts**
``` ts
import {NgModule, ValueProvider} from '@angular/core';
import {NO_DATA_RENDERER_OPTIONS, NoDataRendererOptions, AdvancedMetadataSelectorOptions, METADATA_SELECTOR_OPTIONS, QueryCookiePagingInitializerComponent, QueryCookiePagingInitializerOptions, PAGING_INITIALIZER_TYPE, PAGING_INITIALIZER_OPTIONS} from '@ng/grid';

/**
 * Global application module
 */
@NgModule(
{
    imports:
    [
        ...
    ],
    providers:
    [
        //provides plugin type that is used as Paging initializer plugin
        <ValueProvider>
        {
            provide: PAGING_INITIALIZER_TYPE,
            useValue: QueryCookiePagingInitializerComponent
        },
        //provides options for Paging initializer plugin
        <ValueProvider>
        {
            provide: PAGING_INITIALIZER_OPTIONS,
            useValue: <QueryCookiePagingInitializerOptions>
            {
                cookieIppName: "all-grid-ipp"
            }
        },
        //provides options (texts) for No data render plugin
        <ValueProvider>
        {
            provide: NO_DATA_RENDERER_OPTIONS,
            useValue: <NoDataRendererOptions<any>>
            {
                text: "Neboli nájdené dáta odpovedajúce zadaným parametrom"
            }
        },
        //provides options (css classes) for Metadata selector plugin
        <ValueProvider>
        {
            provide: METADATA_SELECTOR_OPTIONS,
            useValue: <AdvancedMetadataSelectorOptions>
            {
                cssClasses:
                {
                    button:
                    {
                        containerDiv: "pull-right tight"
                    }
                }
            }
        }
    ],
    ...
})
export class AppModule
{
}
```