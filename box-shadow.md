# Box Shadow
The `box-shadow` property enables you to cast a drop shadow from the frame of almost any element.

```
box-shadow: 10px 20px 8px 5px #343434;

             |    |    |   |     |
        h-offset  |    |   |   color
                  |    |   |
             v-offset  |   |
                       |   |
                     blur  |
                           |
                         spread
```

- `h-offset` - horizontal offset
  - positive value: shadow on the right
  - negative value: shadow on the left
- `v-offset` - vertical offset
  - positive value: shadow below
  - negative value: shadow above
- `blur` - blur radius
  - the higher the number the more blurred the shadow
- `spread` - spread radius
  - positive value: increases shadow size
  - negative value: decreases shadow size
- `color` - shadow color
  - default is the text color
  - required in Safari