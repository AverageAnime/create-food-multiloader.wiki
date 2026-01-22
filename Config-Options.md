## Disabling Items
Format: `item_id`

* Create: Food items can be hidden in game by adding entries to the `disable_items` list. Recipes are also disabled.
* In 2.1.0+ display blocks are also hidden.
```
disable_items = ["strider_meatball"]
```

## Tooltips

### Tooltip Behavior
- **show_compat**: View mod compatibility info in tooltips (default: `true`)
- **show_ingredients**: View ingredients in tooltips (default: `true`)
- **require_shift**: Require holding Shift to view tooltips (default: `false`)

### Adding Custom Tooltips
Format: `item_key|ingredients`

* Add ingredient or mod compatibility info tooltips to any item using the `custom_tooltips` list.

```
"farmersdelight:hamburger|onion,lettuce,tomato"
```
> **Note: Changes to custom tooltips require a game restart.**
