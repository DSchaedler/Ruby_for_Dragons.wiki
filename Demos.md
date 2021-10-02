# Bouncing Ball
```ruby
def tick(args)
  # Create Border
  args.state.border ||= { x: 100, y: 100, w: 1080, h: 520 }

  # Draw Border
  args.outputs.borders << args.state.border

  # ---

  # Create ball entity
  args.state.ball.sprite ||= { x: 300, y: 300, w: 32, h: 32,
                               path: 'sprites/circle/red.png' }
  args.state.ball.speed ||= [3, 3]

  ball = args.state.ball # Shorthand reference for ball entity

  # ---

  # Move the ball if moving won't leave the border
  future_ball_rect = [ball.sprite.x + ball.speed[0],
                      ball.sprite.y + ball.speed[1],
                      ball.sprite.w,
                      ball.sprite.h]

  if args.geometry.inside_rect?(future_ball_rect, args.state.border)
    ball.sprite.x += ball.speed[0]
    ball.sprite.y += ball.speed[1]
  end

  # Reverse x movement if moving would leave border in X directions
  if ball.sprite.x + ball.speed[0] < 100 || ball.sprite.x + ball.sprite.w + ball.speed[0] > 1180
    ball.speed[0] *= -1
  end

  # Reverse y movement if moving would leave border in Y directions
  if ball.sprite.y + ball.speed[1] < 100 || ball.sprite.y + ball.sprite.h + ball.speed[1] > 620
    ball.speed[1] *= -1
  end

  # Draw the Ball
  args.outputs.sprites << ball.sprite
end
```