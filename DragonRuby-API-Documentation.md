# Inputs

## Controller

## Keyboard

## Mouse

### Mouse Buttons
`args.inputs.mouse.bits`

`args.inputs.mouse.button_left`

`args.inputs.mouse.button_middle`

`args.inputs.mouse.button_right`

`args.inputs.mouse.click`

`args.inputs.mouse.click.inside_circle? [circle_center_x, circle_center_y], radius`

`args.inputs.mouse.click.inside_rect? [x, y, width, height]`

`args.inputs.mouse.down`

`args.inputs.mouse.down.inside_circle? [circle_center_x, circle_center_y], radius`

`args.inputs.mouse.down.inside_rect? [x, y, width, height]`

`args.inputs.mouse.previous_click`

`args.inputs.mouse.previous_click.inside_circle? [circle_center_x, circle_center_y], radius`

`args.inputs.mouse.previous_click.inside_rect? [x, y, width, height]`

`args.inputs.mouse.up`

`args.inputs.mouse.up.inside_circle? [circle_center_x, circle_center_y], radius`

`args.inputs.mouse.up.inside_rect? [x, y, width, height]`

`args.inputs.mouse.wheel`

`args.inputs.mouse.wheel.x`

`args.inputs.mouse.wheel.y`

### Mouse Location

`args.inputs.mouse.inside_circle? [circle_center_x, circle_center_y], radius`

`args.inputs.mouse.inside_rect? [x, y, width, height]`

`args.inputs.mouse.moved`

`args.inputs.mouse.x`

`args.inputs.mouse.y`

[Back to Top](https://github.com/DSchaedler/Ruby_for_Dragons/wiki/DragonRuby-API-Documentation)

# Outputs
## Borders
`args.outputs.borders << [x, y, width, height]`

## Labels
`args.outputs.labels << [x, y, "string"]`

## Lines
`args.outputs.lines << [x, y, x2, y2]`

## Primitives
`args.outputs.primitives <<[x, y, width, height].solid!`

## Solids
`args.outputs.solids << [x, y, width, height]`

## Sounds
`args.outputs.sounds << 'path/sound.ogg'`

## Sprites
`args.outputs.sprites << [x, y, width, height, 'path/sprite.png']`

[Back to Top](https://github.com/DSchaedler/Ruby_for_Dragons/wiki/DragonRuby-API-Documentation)