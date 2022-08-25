👏🏻 👏🏻 👏🏻 👏🏻 👏🏻 👏🏻 Welcome to the YOLOv6 wiki ! 

[Model-Zoo(模型库)](https://github.com/meituan/YOLOv6/wiki/Model-Zoo)

**FAQ**
# 
_***General Questions***_

`Question 1.` Is there an official team constantly working on the maintainance of YOLOv6?

* Yes, a team from Meituan Vision AI Department started and will continually build up the YOLOv6 product. Additionally, we welcome all developers to join us as contributors of YOLOv6.

`Question 2.` Will there be an official Paper of YOLOv6?

* There will be an official Technical Report of YOLOv6 coming soon. 

`Question 3.` Is there any YOLOv6 large models in plan?

*  Yes, we are working on YOLOv6 large models and will publish in due course.

`Question 4.` How to utilize /deployment YOLOv6?

* Official Tutorials:

* * [Train custom data](https://github.com/meituan/YOLOv6/blob/main/docs/Train_custom_data.md)

* * [Test speed](https://github.com/meituan/YOLOv6/blob/main/docs/Test_speed.md)

* * [Tutorial of RepOpt for YOLOv6](https://github.com/meituan/YOLOv6/blob/main/docs/tutorial_repopt.md)

* * [tutorial_voc.ipynb](https://github.com/meituan/YOLOv6/blob/main/docs/tutorial_voc.ipynb)

* Third Party Deployments:

* * [YOLOv6 ONNXRuntime C++ 源码](https://github.com/DefTruth/lite.ai.toolkit/blob/main/lite/ort/cv/yolov6.cpp)

* * [YOLOv6 MNN C++ 源码](https://github.com/DefTruth/lite.ai.toolkit/blob/main/lite/mnn/cv/mnn_yolov6.cpp)

* * [YOLOv6 NCNN C++ 源码](https://github.com/DefTruth/lite.ai.toolkit/blob/main/lite/ncnn/cv/ncnn_yolov6.cpp)

* * [YOLOv6 TNN C++ 源码](https://github.com/DefTruth/lite.ai.toolkit/blob/main/lite/tnn/cv/tnn_yolov6.cpp)

* * [YOLOv6 NCNN Android 源码](https://github.com/FeiGeChuanShu/ncnn-android-yolov6)

* * [YOLOv6 TensorRT Python 源码](https://github.com/Linaom1214/tensorrt-python/blob/main/yolov6/trt.py)

* * [YOLOv6 OpenCV DNN C++ 源码](https://github.com/hpc203/yolov6-opencv-onnxruntime/blob/main/opencv/main.cpp)

* * [YOLOv6 ORT/MNN/TNN/NCNN C++推理部署](https://zhuanlan.zhihu.com/p/533643238)

_***About Training***_

`Question1.` How to check if my training procedure is fine?

* Please check your training procedure by following tips:

* * Use tensorboard to check if loss is decrease;

* * Use tensorboard to check if the input train_batch is correctly annotated, and check if predictions on validation dataset is reasonable；

* * Check if mAP rises during trainging.

`Queston 2.` How to reproduce results on COCO datasets?

* Please reproduce results on COCO datasets by following the training commands from README, for example:

```shell
python -m torch.distributed.launch --nproc_per_node 8 tools/train.py --batch 256 --conf configs/yolov6s.py --data data/coco.yaml --device 0,1,2,3,4,5,6,7
```
`Question 3.` What's the training time of YOLOv6 under different configurations?

* YOLOv6n with 4 V100, batch size 128, epoch 400 takes about two days to train

* YOLOv6s with 8 V100, batch size 256, epoch 400 takes about two days to train

_***About Testing***_

`Question 1.` Is there any plan to support PyTorch Hub and integrate demos on Google Colab ?

* We are still working on the above integrations. Currently, there are third party demos that you could check. Welcome to pull requests.

_***About Deployment***_

`Question 1.` What frameworks are currently supported for inference and deployment?

* Please check on the tutorials on ONNS, TensorRT and OpenCV, you can use one of the mentioned frameworks to deploy your model. In addition, you can convert models from ONNX to the framwork you'd like to use.

`Question 2.` How to solve the problem of drop accuracy of INT8 quantization?

* Models contain RepVGG will drop much accuracy with INT8 quantization. However, train the model with RepOpt will alleviate the problem. More details are [here](https://github.com/meituan/YOLOv6/tree/main/tools/partial_quantization)
