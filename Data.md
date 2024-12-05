# **Receipt Detection Project**


## **Class Descriptions**
Here are the current class types in the dataset and their descriptions:

- **Title**: 2033 annotations - Identifies the name of the receipt's issuing vendor or establishment.
- **Address**: 2083 annotations - Identifies the address of the receipt's issuing vendor or establishment.
- **Date**: 2517 annotations - Detects the transaction date printed on the receipt.
- **Item Description**: 1857 annotations - Captures the list of purchased items and their corresponding prices.
- **Total**: 1900 annotations - Locates the final amount to be paid or paid."

---

## **Current Status**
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