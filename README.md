# Introduction
The crux of this project is essentially a feasibility study to automate distance analyses from SRS datasets

# FastSurfer-assisted distance analyses
Using fastsurfer, if we find the central sulcus, and find the centroid of the segmentation lesion, can't we find a distance between the two? Sort all lesions by distance from central sulcus from a large dataset of lesions.


```
conda activate fastsurfer
./run_fastsurfer.sh --t1 /path/image_ss_n4.nii.gz --sd ~/gk_motorstrip/ --sid test --seg_only --py python --threads 4 --no_hypothal --no_cereb --device "cuda"
````
