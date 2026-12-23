# Stereoscopic 3D for Duke Nukem 3D on the 3DS

The GPU renderer draws in 3D when the 3D slider is up: the rooms are drawn once for each eye, and the HUD and menus stay
flat at screen depth. With the slider down, the picture is the same as before. In 3D the top screen is 400x240, because the
3DS can't combine 3D with the 800-pixel wide mode.

## Settings

Console variables, saved in the game's configuration:

| Variable | Default | Meaning |
|---|---|---|
| `n3ds_stereo` | 1 | 3D with the slider up |
| `n3ds_stereo_sep` | 16 | half the distance between the eyes, in map units, with the slider all the way up |
| `n3ds_stereo_conv` | 768 | the distance that sits level with the screen, in map units |
| `n3ds_stereo_near` | 640 | anything nearer stops coming further out of the screen; 0 turns this off |

## Not tested

- The frame rate with 3D on: the view is drawn twice.
- Mirrors and the security camera screens.
