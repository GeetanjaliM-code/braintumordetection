System Architecture
The project is built on a "Backend-First" philosophy, focusing on memory-efficient data streaming and cross-language interoperability.

Orchestration: R (via reticulate) managing Python virtual environments.

Deep Learning Engine: TensorFlow/Keras using the EfficientNet-B0 base.

Data Pipeline: Real-time image augmentation and normalization via image_data_generator.

Inference: Custom pre-processing scripts for sub-second MRI classification.

🚀 Key Features
Interoperable Backend: Uses a dedicated r-tensorflow virtual environment to execute Python calls directly within an R session.

Transfer Learning: Employs EfficientNet-B0 with frozen ImageNet weights, topped with a custom Functional API head (Dense 256 + Dropout 0.4).

Resilient Training: Automated training via EarlyStopping (8-epoch patience) and ModelCheckpoint to ensure the best weights are preserved.

High Performance: Optimized for 128x128 RGB input, achieving efficient inference without high-compute overhead.

🛠 Tech Stack
Languages: R, Python

ML Frameworks: TensorFlow 2.x, Keras

Libraries: tidyverse, imager, reticulate, abind

DevOps: Virtualenv management, Linux System Package Integration (apt)

📊 Classes Detected
Glioma Tumor

Meningioma Tumor

Pituitary Tumor

No Tumor (Healthy)

📖 How it Works
Environment Setup: The system automatically checks for python3-venv and configures the r-tensorflow environment.

Preprocessing: Images are rescaled (1/255), rotated, and flipped to increase model generalization.

Inference: The preprocess_image function handles HxWxC reordering to 1xHxWxC tensors for Keras compatibility.
