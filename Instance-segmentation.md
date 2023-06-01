# What is instance segmentation?
Instance Segmentation is a computer vision task that involves identifying and separating individual objects within an image, including detecting the boundaries of each object and assigning a unique label to each object. It's not just generate a bounding box or semantic segmentation
## Concept
We have RGBD image from Intel realsense, so we need to segmente both rgbd and depth image
We face a trade-off, speed and segmentation accuracy, in our case , what we want is the final volume , so the accuracy of segmentation has higher priority. One popular approach is Mask R-CNN, which extends the object detection framework to generate pixel-level masks for each instance. Other methods like FCIS (Fully Convolutional Instance Segmentation) can also be considered. See [Link](https://chat.openai.com/share/8432f0f9-96f4-4849-8627-77ba9a49b8ac).

