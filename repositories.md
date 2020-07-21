Convention for naming repositories:

### Models
~~~
Convention:
model_task_(animal)_region_(contrast)_(architecture)

- task = {seg, label, find}, default=seg
- animal = {human, dog, cat, rat, mouse, ...}, default=human
- region = {sc, gm, csf, brainstem, ...}, default=sc
- contrast = {t1, t2, t2star, dwi, ...}, default=None
- architecture = {unet2d, unet3d, filmCharley, hemisAndreanne}, default=unet2d

Examples: 

model_seg_monkey_sc_t1_unet3d

# multi-channel, multi-class
model_seg_sc-gm_t1-t2_unet3d
~~~

### Data
