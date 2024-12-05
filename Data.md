# **Receipts Detection Project**


## **Class Descriptions**
Here are the current class types in the dataset and their descriptions:

- **Title**: 2033 annotations - Identifies the name of the receipt's issuing vendor or establishment.
- **Address**: 2083 annotations - Identifies the address of the receipt's issuing vendor or establishment.
- **Date**: 2517 annotations - Detects the transaction date printed on the receipt.
- **Item Description**: 1857 annotations - Captures the list of purchased items and their corresponding prices.
- **Total**: 1900 annotations - Locates the final amount to be paid or paid."

---

## **Dataset Analytics**
- **Dataset Size**: 1,857 images currently in the dataset
  - Training: 1.3k images
  - Validation: 281 images
  - Testing: 272 images
  - Null Examples: 0
  - Average Image Size: 0.75 mp
  - Median Image Ratio: 709x1024
  - Null Examples: 0

- **Annotation Progress**: 100% of images labeled
  - Number of Annotations: 10390
  - Missing Annotations: 0
  - Average 5.6 annotations per image across 5 classes


- **Dimension Insights**:
The dashed lines represent the median width (709 px) and median height (1024 px) of images 
  - A large cluster of images is concentrated near smaller dimensions, suggesting that many images in this dataset are compact.
  - A few outliers have significantly larger dimensions, which could correspond to "jumbo" or oversized images.
  - The clustering around the origin indicates that most images have relatively similar height-to-width ratios.

![dimension1](https://github.com/user-attachments/assets/5c8f73b8-0366-4c4b-a80f-d374dcf64e42)
![dimension2](https://github.com/user-attachments/assets/e2b027ba-13e2-4488-932d-f2d92d8427d5)

1. Size Breakdown:
   - Jumbo images (49.9%):** Almost half the dataset consists of large-sized images.
   - Large images (44.7%):** A considerable portion of the dataset falls into this size.
   - Medium (5.3%) and Small (0.1%):** These are rare, indicating a dataset heavily skewed towards larger images.
   - Implication:** If these images are used for model training, the dataset size distribution could bias the model to perform better on larger images.

2. Aspect Ratios:
   - Extra Tall (62.6%):*** The majority of the dataset consists of vertically elongated images, which could influence tasks like object detection or image segmentation.
   - Square (37.4%):** A significant portion of the dataset includes square images, which are generally easier for models to process due to uniform dimensions.
   - Implication:** Aspect ratio imbalances might require preprocessing (e.g., cropping or resizing) to prevent biases in tasks like classification or detection.



- **Histogram of Object Count by Image**:
Overview of how many classes are annotated in each image

![histogram](https://github.com/user-attachments/assets/0513226e-06ea-47c5-a3dd-43f31cacccbb)

   - The majority of images (1,675 out of the total) have **5-7 annotations**. This represents the bulk of the dataset and indicates that most images have a medium level of complexity in terms of labeled objects or features.
   - **2-4 annotations:** A smaller number of images (132) fall into this range, representing simpler images with fewer elements of interest.
   - **8-10 and 11-13 annotations:** These are rare, showing that very complex images with many annotations are relatively uncommon.
   - The histogram does not show any images with 0 or 1 annotation, which suggests that the dataset is curated to include a minimum annotation complexity, potentially focusing on scenarios with multiple objects or features per image.
   - Since most images have 5-7 annotations, the model may be biased toward handling medium-complexity scenarios. If images with fewer or more annotations are critical, additional balancing or data augmentation might be needed.

---

## **External Resources**
Here are some helpful resources to guide contributors:

- [[Roboflow Annotation Tool](https://roboflow.com/)](https://roboflow.com)
- [[COCO Dataset Format Documentation](https://cocodataset.org/#format-data)](https://cocodataset.org/#format-data)
- [[YOLOv5 Object Detection Guide](https://github.com/ultralytics/yolov5)](https://github.com/ultralytics/yolov5)
- [[Receipt Detection Paper (Research)](https://arxiv.org/abs/receipt-detection-paper)](https://arxiv.org/abs/receipt-detection-paper)
- [[Tutorials on Object Detection](https://www.tensorflow.org/tutorials/images/object_detection)](https://www.tensorflow.org/tutorials/images/object_detection)

---

## **Contribution Guidelines**
We encourage contributors to help enhance the dataset and improve model training. Here’s how you can participate:

1. **Data Collection**: Upload images of receipts in various formats, lighting conditions, and angles.
2. **Annotation**: Use the Roboflow annotation tool to label images as per the class descriptions above.
3. **Validation**: Review annotations to ensure accuracy.
4. **Documentation**: Document any changes made to the dataset, tools used, or methods employed.
5. **Feedback**: Share insights on improving the dataset or detection model.

### **Labeling Guidelines**
- Use consistent bounding box annotations for each class type.
- Ensure accurate alignment and tagging for small fields like dates or prices.
- Avoid overlapping annotations unless required (e.g., for hierarchical classes).

---

Feel free to reach out with questions, suggestions, or contributions through the project's discussion board or GitHub repository.

--- 

Google Drive location: https://drive.google.com/drive/folders/1iSy3RHSC8vLNuwAC-t7cN2pUjXqbPuKJ?usp=sharing


Roboflow: https://universe.roboflow.com/jo-space/receipt_detecttion-fasym