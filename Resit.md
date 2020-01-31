## Changes
* New layout new showing all items per region instead of only the region.
* Refactored the components to fit the new design.
* Used binding to automatically display changes to a variable.
* Used Local storage to keep changes to the variable on page reload.
* Region list is now dynamic.

### This value is saved in the local storage
```
const text = persist('text', '')
```

### Bind value
When the value changes the DOM automatically updates.
```
{#if $text}
   <a href="{$text}" target="_blank" class="termmaster-uri">
        <label>Termmaster url</label>
        <span>{$text}</span>
   </a>
{/if}
<input type="hidden" bind:value={$text} />
```

### Change value
Event to change the value.
```
<button class="cards-container__cards-btn" on:click={(event) => ($text = event.target.querySelector('span').textContent)}>
```

### Unique region names
List is dynamic and has only unique values. I've used a Set to do this.
```
    $: regionNames = results.map( item => item.placeName.value );

    // remove duplicate regions from objects
    $: uniqueRegionNames = [...new Set(regionNames)]
```
