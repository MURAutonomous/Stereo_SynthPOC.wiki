# Introduction

**The contents of this page may be out-dated. Please refer to the official [tkDNN repositroy](https://github.com/ceccocats/tkDNN) for the most up-to-date information.**

`tkDNN` is a library used for accelerating inference performance using cuDNN and TensorRT.

This wiki page is part of #45 and it will attempt to go over the details required to get pre-trained/custom YOLO object detector models to inference on developer devices and also Nvidia Jetson embedded systems.

It seems like the default `cmake` that comes with Ubuntu 18.04 LTS is outdated, so we need to update it before we can run the `cmake` process for `tkDNN`.

## Upgrading `cmake` to latest version

As per instructions posted [here](https://askubuntu.com/questions/829310/how-to-upgrade-cmake-in-ubuntu), follow the main steps. Assuming that you also have ROS installed on your current developer machine, do NOT run the remove `cmake` command as that will remove ROS related components.

* Visit https://cmake.org/download/
* Get the binary distributions Linux x86_64
* For example `cmake-3.18.0-rc4-Linux-x86_64.sh`
* Then move the file to `/opt/`
* Run installation

## Upgrading `cmake` to latest version on ARM device

This applies to Nvidia Jetson devices. See [this post](https://askubuntu.com/questions/1125808/how-to-upgrade-cmake-in-arm-based-ubuntu) for more information.

## Using Nvidia SDK Manager to Install Dependencies

Nvidia SDK manger can be used to install some dependencies on the host machine. This includes CUDA, OpenCV and so on.

After that you can follow the [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html#installing-debian) installation guide to install TensorRT (the Debian approach is fine).

Note: all dependencies for the Jetson Xavier can be installed using Nvidia SDK Manager and choosing the desired JetPack version. See the Xavier setup wiki page for more info.

---

# Workflow

1. Train object detection network and have model (.cfg) and weights (.weights) ready.
2. Export weights using this [fork](https://git.hipert.unimore.it/fgatti/darknet.git) of darknet
```
git clone https://git.hipert.unimore.it/fgatti/darknet.git
cd darknet
make
mkdir layers debug
./darknet export <path-to-cfg-file> <path-to-weights> layers
```
3. Then copy the generated `layers` and `debug` directories to `tkDNN`.
```
/work/mur/tkDNN/build/yolo4_cones/debug
/work/mur/tkDNN/build/yolo4_cones/layers
```
4. Run the relevant test program to generate the tensorRT (.rt) file
```
rm yolo3_fp32.rt        # be sure to delete (or move) old tensorRT files
./test_yolo3            # run the yolo test (is slow)
./demo yolo3_fp32.rt ../demo/yolo_test.mp4 y
```

## `INT8` Inference

(Modified from original `tkDNN` repository README)

To run the an object detection demo with INT8 inference three environment variables need to be set:
  * ```export TKDNN_MODE=INT8```: set the 8-bit integer optimization
  * ```export TKDNN_CALIB_IMG_PATH=/path/to/calibration/image_list.txt``` : image_list.txt has in each line the absolute path to a calibration image
  * ```export TKDNN_CALIB_LABEL_PATH=/path/to/calibration/label_list.txt```: label_list.txt has in each line the absolute path to a calibration label

An example using YOLOv4 and our labelled dataset would be:

```
export TKDNN_MODE=INT8
export TKDNN_CALIB_LABEL_PATH=/work/darknet/data_cones/label_list.txt
export TKDNN_CALIB_IMG_PATH=/work/darknet/data_cones/image_list.txt
rm yolo4_cones_int8.rt # be sure to delete or move old tensorRT file
./test_yolo4_cones # run the yolo test (can be slow)
./demo yolo4_cones_int8.rt ../demo/fsg-short.mp4 y
```

Note: 

* the above assumes that you have the darknet library at `/work/darknet` and the dataset was setup using `/work/darknet/scripts_cones/setup_dataset.sh`.
* by default 100 images are used to create the `INT8` calibration table




