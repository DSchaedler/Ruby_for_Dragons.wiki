# Bouncing Box
_By Dee Schaedler_  
[Live Demo](https://deeschaedler.itch.io/border-bounce)
```ruby
def tick(args)
  args.state.border ||= { x: 100, y: 100, w: 1080, h: 520 }
  args.outputs.borders << args.state.border

  args.state.box ||= { x: 300, y: 300, w: 32, h: 32 }
  box = args.state.box
  args.outputs.solids << box

  args.state.speed ||= [3, 3]
  speed = args.state.speed

  future_ball_rect = { x: box.x + speed[0], y: box.y + speed[1],
                       w: box.w, h: box.h }

  if args.geometry.inside_rect?(future_ball_rect, args.state.border)
    box.x += speed[0]
    box.y += speed[1]
  elsif future_ball_rect.x < 100 || future_ball_rect.x + future_ball_rect.w > 1180
    speed[0] *= -1
  elsif future_ball_rect.y < 100 || future_ball_rect.y + future_ball_rect.h > 620
    speed[1] *= -1
  end
end

```