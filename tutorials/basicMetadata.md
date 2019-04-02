## All basic metadata

Basic simple usage of *Grid* with all metadata options specified. For definition of grid options see [Basic simple usage](./basic).

- `<basic-table-column>` properties
    - name of property that is displayed is provided by `name` attribute, name is not required if custom template is provided, altough it is used as column *name* for ordering
    - `id` attribute is used for identification of column, its good to set it to unique string, not used in this sample, but can be used for column selection
    - `title` attribute contains text that is displayed in header of each column
    - `ordering` attribute indicates whether this column should be orderable (defaults to `false`)
    - `width` attribute specifies width of column, include units
    - `headerTooltip` attribute specifies tooltip that is displayed above column header
    - `visible` attribute indicates whether column should be visible in default display (defaults to `true`)
    - `titleVisible` attribute indicates whether to display title text in column header (defaults to `true`)
    - `headerClass` attribute contains css classes that will be added to column header element
    - `cellClass` attribute contains css classes that will be added to each column body cell element

**services/api/sample/sample.interface.ts**
``` ts
export interface Citizen
{
    name?: string;
    surname?: string;
    birthDate?: moment.Moment;
}

export interface Address
{
    country?: string;
    city?: string;
    zip?: string;
    street?: string;
    houseNumber?: string;
    citizen?: Citizen;
}
```

**components/sample.component.html**
``` html
<ng-grid [gridOptions]="gridOptions">
    <basic-table-metadata>
        <!-- Simple column definition -->
        <basic-table-column id="country" name="country" title="Country"></basic-table-column>
        <!-- Simple column definition, with ordering enabled, specific width and title tooltip in header -->
        <basic-table-column id="city" name="city" title="City" [ordering]="true" width="70px" headerTooltip="City where citizen lives"></basic-table-column>
        <!-- Simple column definition, that is hidden as default, can be displayed using metadata selector -->
        <basic-table-column id="zip" name="zip" title="ZIP" [visible]="false"></basic-table-column>
        <!-- Simple column definition, with custom css classes for header and body cell -->
        <basic-table-column id="street" name="street" title="Street" headerClass="text-center" cellClass="text-right"></basic-table-column>
        <!-- Simple column definition, without visible title -->
        <basic-table-column id="houseNumber" name="houseNumber" title="House number" [titleVisible]="false"></basic-table-column>

        <!-- Custom column definition, custom body template with all available context data -->
        <basic-table-column id="citizenName" title="Citizen name">
            <ng-template #bodyTemplate let-row let-column="column" let-index="index" let-rowIndex="rowIndex">
                <div>
                    {{row?.citizen?.name}} | column title: {{column?.title}} | index of row on current page: {{index}} | index of row: {{rowIndex}}
                </div>
            </ng-template>
        </basic-table-column>

        <!-- Custom column definition, custom body and header template -->
        <basic-table-column id="citizenSurname" title="Citizen surname">
            <ng-template #bodyTemplate let-row>
                <div>
                    {{row?.citizen?.surname}}
                </div>
            </ng-template>

            <ng-template #headerTemplate let-column="column">
                <div class="bold">
                    {{column?.title}}
                </div>
            </ng-template>
        </basic-table-column>

        <!-- Custom column definition, custom body template -->
        <basic-table-column id="citizenBirthDate" title="Citizen birth date">
            <ng-template #bodyTemplate let-row>{{row?.citizen?.birthDate?.format('L')}}</ng-template>
        </basic-table-column>
    </basic-table-metadata>
</ng-grid>
```