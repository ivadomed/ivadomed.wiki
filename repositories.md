Convention for naming repositories:

### Models
~~~
Convention:
model_task_animal_region_contrast_architecture

Fields:
- task = {seg, label, find}, default=seg
- animal = {human, dog, cat, rat, mouse, ...}, default=human
- region = {sc, gm, csf, brainstem, ...}, default=sc
- contrast = {t1, t2, t2star, dwi, sem, tem, oi, ...}, default=None
- architecture = {unet2d, unet3d, filmCharley, hemisAndreanne}, default=unet2d

Examples: 

model_seg_monkey_sc_t1_unet3d

# multi-channel, multi-class
model_seg_sc-gm_t1-t2_unet3d
~~~

### Data
~~~
Convention:
data_purpose_study_animal_region_anatomy

Fields:
- purpose = {testing, example, tumor, ms}
- study = {}  Study associated with the dataset
- animal = {human, dog, cat, rat, mouse, ...}, default=human
- anatomy = {sc, brainstem, brain, foot, ...}, default=sc
- contrast = {t1, t2, t2star, dwi, sem, tem, oi, ...}, default=None

Examples:
- data_testing
- data_example_spinegeneric
- data_example_microscopy_sem

Derivatives:
This is a folder at the root of the dataset, which includes derivatives from the data, e.g.,: labels/sub-XX/anat/XX_seg-manual.nii.gz
TODO
~~~