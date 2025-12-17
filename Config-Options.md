## Disabling Items
Format: `item_id`

* Create: Food items can be hidden in game by adding entries to the `disable_items` list. Recipes are also disabled.

```
disable_items = ["strider_meatball"]
```

## Tooltips

### Tooltip Behavior
- **require_shift**: Set to `true` to require holding Shift to view ingredient tooltips (default: `false`)

### Adding Custom Tooltips
Format: `item_key,ingredients`

* Add ingredient or mod compatibility info tooltips to any item using the `custom_tooltips` list.

```
"farmersdelight:hamburger,onion,lettuce,tomato"
```
> **Note: Changes to custom tooltips require a game restart.**
