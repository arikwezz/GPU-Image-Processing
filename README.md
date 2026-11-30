# GPU-Accelerated Image Processing

## Author
Kim Arina

## Project Overview
This Capstone project demonstrates GPU-accelerated
image processing using Python, PyTorch and CUDA.

The project compares CPU and GPU performance
for four image processing algorithms.

## Implemented Algorithms
- Grayscale conversion
- Gaussian Blur
- Sobel Edge Detection
- Image Sharpening

## Development Environment
- Google Colab
- Python 3.13.16
- PyTorch 2.14.1+cu130
- CUDA 13.0
- GPU: Tesla T4

## Input Image
The standard rocket image from scikit-image
was used for testing.

Image resolution: 640 x 427

## Benchmark Methodology
Each algorithm was executed 20 times
on both CPU and GPU after warm-up.

CUDA synchronization was used for accurate timing.
Initial CPU-to-GPU image transfer is excluded.

## Performance Results

              Filter  CPU Time (ms)  GPU Time (ms)  Speedup  Correctness
           Grayscale         1.0553         0.0895  11.7896         True
       Gaussian Blur         7.4750         0.3307  22.6020         True
Sobel Edge Detection         7.6073         0.8268   9.2011         True
          Sharpening         7.0868         0.3557  19.9249         True

## Installation

Install the required libraries:

    pip install -r requirements.txt

A CUDA-compatible PyTorch installation
and NVIDIA GPU are required.

## How to Run

1. Open the project notebook in Google Colab.
2. Select a GPU runtime.
3. Run all notebook cells.
4. Review processed images and benchmark results.

## Project Structure

- input/ - Original image
- output/ - Processed images
- results/ - Benchmark data and visualizations
- requirements.txt - Python dependencies

## Conclusion

The experiment demonstrates that GPU acceleration
can significantly improve image processing
performance for the tested workload.

The highest measured speedup was
22.60x.

## References

- https://pytorch.org/
- https://developer.nvidia.com/cuda-zone
- https://scikit-image.org/
- https://colab.research.google.com/
