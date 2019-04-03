## Custom metadata gatherer

Grid can use any *custom Metadata Gatherer* as long as you create it right. 

You have to:
 - your *Metadata gatherer* have to implement `MetadataGatherer`
 - your *Metadata gatherer* have to provide itself as `METADATA_GATHERER` using `ExistingProvider`

You should have to:
 - create interfaces for *Metadata Gatherer*
 - create interfaces for gathered *Metadata*


``` ts
import {Component, ChangeDetectionStrategy, ExistingProvider, forwardRef, EventEmitter} from '@angular/core';
import {METADATA_GATHERER, MetadataGatherer} from '@ng/grid';

@Component(
{
    selector: 'your-metadata',
    template: '',
    changeDetection: ChangeDetectionStrategy.OnPush,
    providers:
    [
        <ExistingProvider>
        {
            provide: METADATA_GATHERER,
            useExisting: forwardRef(() => YourMetadataGathererComponent)
        }
    ]
})
export class YourMetadataGathererComponent implements MetadataGatherer<YourMetadataType>
{
    public metadataChange: EventEmitter<void> = new EventEmitter<void>();

    getMetadata(): YourMetadataType
    {
        return null;//TODO - implement obtaining metadata
    }

    //TODO - do what you need to obtain metadata
}
```