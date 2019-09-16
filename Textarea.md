### Description
The common textarea uses `.tui-input` class to create the input, but, for panel textarea like Turbo Vision example found in [[Examples]] page, there is a specified class to make it.

<img src="https://uploaddeimagens.com.br/images/002/348/747/full/TuiCss_textarea_example.png?1568648996" />

### Code Examples
These are some examples for component:

```html
<!-- Textarea -->
<textarea class="tui-textarea">
    ...
</textarea>

<!-- Tui window textarea example -->
<div class="tui-window">
    <fieldset class="tui-fieldset">
        <legend class="center">MYAPP.CPP</legend>
        <textarea class="tui-textarea" rows="4" style="overflow: scroll;">
            ...
        </textarea>
    </fieldset>
</div>
```

### Component Classes
This is the table with available classes for this component.

|Class|Description|
|---|---|
|`.tui-textarea`|Creates a panel textarea|