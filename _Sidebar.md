Since you're using GitHub, you can achieve the blue clickable links by using Markdown heading links and a Table of Contents.

1️⃣ Use Proper Headings

GitHub automatically generates clickable section links if you use # for headings. Update your Markdown file like this:

# Dataset Minicard: NASA Marine Debris Dataset

## Dataset Name
**NASA Marine Debris Dataset**  

## Description
This dataset comprises high-resolution Planetscope satellite imagery specifically curated for detecting marine debris.  
Each image is **256x256 pixels**, accompanied by **bounding box annotations** with geographical coordinates.  
The dataset is instrumental in training machine learning models aimed at identifying plastic debris in oceanic environments.  

## Key Characteristics
- **Satellite Mission:** Planetscope  
- **Data Type:** Imagery with annotations  
- **Imagery Level:** Not specified  
- **Atmospheric Correction:**  
  - **Applied:** Not specified  
  - **Algorithm:** Not specified  
- **Bands:** Red, Green, Blue, Near-Infrared  
- **Spatial Resolution:** ~3 meters  
- **Temporal Coverage:** Not specified  
- **Geographic Coverage:** Bay Islands (Honduras), Accra (Ghana), Mytilene (Greece)  

## Labels/Annotations
- **Type:** Bounding boxes with geographical coordinates  
- **Classes:** Marine debris  

## Debris-Free Scenes
Not specified  

## Relevance to Project
This dataset is valuable for training models to detect marine debris, enhancing the capability to monitor and address plastic pollution in oceans.  

## Access
The dataset is accessible through the [Source Cooperative platform](https://source.coop/nasa/marine-debris).  

## Additional Notes
- The dataset includes **256x256 pixel images** with bounding box annotations containing **geographical coordinates**.  
- Specific details regarding **imagery level, atmospheric correction, and temporal coverage** are not provided in the available documentation.  

## Next Steps
1. **Clarify Dataset Details:** Obtain information on imagery level, atmospheric correction, and temporal coverage.  
2. **Preprocessing:** Apply necessary preprocessing steps, such as atmospheric correction and band selection, to prepare the data for model training.  
3. **Model Training:** Utilize the dataset to train machine learning models for marine debris detection.


---

2️⃣ Create a Clickable Table of Contents

At the top of your Markdown file, add a Table of Contents like this:

## Table of Contents  
- [Dataset Name](#dataset-name)  
- [Description](#description)  
- [Key Characteristics](#key-characteristics)  
- [Labels/Annotations](#labelsannotations)  
- [Debris-Free Scenes](#debris-free-scenes)  
- [Relevance to Project](#relevance-to-project)  
- [Access](#access)  
- [Additional Notes](#additional-notes)  
- [Next Steps](#next-steps)

# Dataset Minicard: NASA Marine Debris Dataset

## Dataset Name:
**NASA Marine Debris Dataset**

## Description:
This dataset comprises high-resolution Planetscope satellite imagery specifically curated for detecting marine debris. Each image is **256x256 pixels**, accompanied by **bounding box annotations** with geographical coordinates. The dataset is instrumental in training machine learning models aimed at identifying plastic debris in oceanic environments.

## Key Characteristics:

- **Satellite Mission:** Planetscope  
- **Data Type:** Imagery with annotations  
- **Imagery Level:** Not specified  

### Atmospheric Correction:
- **Applied:** Not specified  
- **Algorithm:** Not specified  

### Bands:
- Red, Green, Blue, Near-Infrared  

### Spatial Resolution:
- Approximately **3 meters**  

### Temporal Coverage:
- **Dates not specified**  

### Geographic Coverage:
- Bay Islands, Honduras  
- Accra, Ghana  
- Mytilene, Greece  

## Labels/Annotations:

- **Type:** Bounding boxes with geographical coordinates  
- **Classes:** Marine debris  

## Debris-Free Scenes:
- **Not specified**  

## Relevance to Project:
This dataset is valuable for training models to **detect marine debris**, enhancing the capability to monitor and address plastic pollution in oceans.

## Access:
The dataset is accessible through the **Source Cooperative** platform:  
🔗 [NASA Marine Debris Dataset](https://source.coop/nasa/marine-debris)

## Additional Notes:
- The dataset includes images of **marine debris** sized at **256x256 pixels** with bounding box annotations containing geographical coordinates.  
- Specific details regarding **imagery level, atmospheric correction, and temporal coverage** are not provided in the available documentation.

## Next Steps:
1. **Clarify Dataset Details:** Obtain information on **imagery level, atmospheric correction, and temporal coverage**.  
2. **Preprocessing:** Apply necessary preprocessing steps, such as **atmospheric correction and band selection**, to prepare the data for model training.  
3. **Model Training:** Utilize the dataset to **train machine learning models** for marine debris detection.