### Description
The table grid is an old component thats was used to make the html structure. This is used to create bordered structures or to have a better experience to create tui layouts. An example with this component is BIOS. Check it in [[Examples]] page.

<img src="https://uploaddeimagens.com.br/images/002/348/702/full/TuiCss_table_grid_example.png?1568647545" />

### Code Examples
These are some examples for component:

```html
<!-- Table grid example -->
<table class="tui-table-grid">
    <tbody>
        <tr>
            <td rowspan="2" width="60%">
                ...
            </td>
            <td width="40%" class="center">
                ...
            </td>
        </tr>
        <tr>
            <td width="25" height="200px">
                ...
            </td>
        </tr>
        <tr>
            <td colspan="2" width="25">
                ...
            </td>
        </tr>
    </tbody>
</table>
```

### Component Classes
This is the table with available classes for this component.

|Class|Description|
|---|---|
|`.tui-table-grid`|Creates a table grid. It is used in table element|