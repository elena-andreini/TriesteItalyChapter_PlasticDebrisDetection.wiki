## FloatingObjects Dataset Card

### Dataset Name:  
FloatingObjects Dataset
 
### Description:  
The FloatingObjects dataset is a specialized collection of Sentinel-2 satellite images focused on detecting and categorizing floating objects in marine environments, including plastic debris, seaweed, and organic matter. The dataset supports machine learning applications aimed at distinguishing floating plastics from other materials and improving the accuracy of marine pollution monitoring.

**Paper:** https://doi.org/10.5194/isprs-annals-V-3-2021-285-2021

### Key Characteristics:  
**Satellite Mission:** Sentinel-2                                                          
**Data Type:** Multispectral imagery from Sentinel-2 satellites

**Imagery Level:** Level-1C and Level-2A

**Atmospheric Correction:**  
* **Applied:** No 
* **Algorithm:** NA
  
**Bands :** L1C data has 13 bands while L2A data has 12 bands

**Spatial Resolution:** 60m (B1, B9, B10), 10m (B2, B3, B4, B8), 20m (B5, B6, B7, B8A, B11, B12)

**Temporal Coverage:** 
1. Data availability: Since October 2016 globally
1. Revisit time: 5 days for the entire Sentinel-2 constellation (Sentinel-2A and Sentinel-2B combined)
1. Temporal resolution: 10 days at the equator with one satellite, 5 days with both satellites under cloud-free conditions and 2-3 days at mid-latitudes

**Geographic Coverage:** Covers Geographically diverse regions from North America, South America, East Africa, Europe, Egypt, also including Mediterranean Sea.

**Labels/Annotations:** 
* **Type:** LineString geometries in shapefiles
* **Classes:** Floating Object (1 class), which can include 
  1. Plastic debris
  1. Natural floating objects (wood, algae, seaweed, foam, organic materials)
  1. Boats & vessels
  1. Clean water (debris-free scenes)

**Debris-Free Scenes:** Yes

**Relevance to Project:**   
1. Directly supports plastic debris detection in the Mediterranean & Italian seas
1. Rich annotations for distinguishing plastic debris from natural materials
1. High-resolution Sentinel-2 spectral data for machine learning model training
1. Multi-seasonal coverage allows for analysis of seasonal plastic accumulation

**Access:**  https://github.com/ESA-PhiLab/floatingobjects  
                                 
**Additional Notes:**   
1. Includes various marine environments (coastal, offshore, open sea).
1. The dataset is suitable for training deep learning models (CNNs, U-Nets, transformers) for segmentation.
1. Can be used to develop custom spectral indices (NDPI, IndexMP, FDI) for plastic detection.
1. Provides labeled masks, making it useful for supervised classification tasks.

**Next Steps:**  
1. Download & Preprocess Sentinel-2 images for your specific regions of interest.
1. Filter and select plastic debris samples for model training.
1. Apply spectral band combinations & indices (NDPI, FDI, IndexMP) for classification.

