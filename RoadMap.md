

# Machine Vision for Autonomous Vehicles
In this wiki youcan find the Roadmap i'm following to build up this project!

The final goal will be to achieve Instance Segmentation with a custom implementation of a *Mark-RCNN* network.

## Roadmap
In order to achieve a good Instance Segmentation we have to be able to be pretty good at two main tasks:

 1. **Object Detection**
That's not easy at all. We could say that there are 3 main architecture that achieve an almost *state of the art* level of accuracy: *Yolo*, *SSD*, and *Faster-RCNN*
The last one is surely the more complex one, but it's the one we're going to implement. Why? Because it's a piece of the *Mask-RCNN* architecture we'd like to implement at the end of the project.
 2. **Semantic Segmentation**
This task can be achieved mainly with 2 types of approach: *Fully Convolutional Networks (FCN)* and *Decovolution Architecture*
The one we need is the FCN one.


## References
Here you can find everything i thought might be helpful!

 - [Survey paper](https://arxiv.org/abs/2007.00047) on instance segmentation State of the Art (2020)
 - [Stanford Lecture](https://www.youtube.com/watch?v=nDPWywWRIRo) on Object Detection and Segmentation.
 - [Mask-RCNN paper](https://arxiv.org/abs/1703.06870) and eventually this explanation [video](https://www.youtube.com/watch?v=4tkgOzQ9yyo&t=13s)
 - [Faster-RCNN paper](https://arxiv.org/abs/1506.01497) and these interesting articles  ([1](https://towardsdatascience.com/faster-r-cnn-object-detection-implemented-by-keras-for-custom-data-from-googles-open-images-125f62b9141a),  [2](https://lilianweng.github.io/lil-log/2017/12/31/object-recognition-for-dummies-part-3.html)) regarding it


Main publications given in the lectures [SegNet](https://arxiv.org/pdf/1511.00561.pdf), [FCN](https://arxiv.org/pdf/1411.4038.pdf), [DilatedConv](https://arxiv.org/pdf/1511.07122.pdf)

### Main datasets available
Inside the parenthesis there are the main tasks i'm looking into.
      
1. https://bdd-data.berkeley.edu/ (road object detection or instance segmentation)
2. http://apolloscape.auto/scene.html (scene parsing or instance segmentation)
3. **https://www.cityscapes-dataset.com** (instance segmentation)

#### Berkeley Deep Drive Dataset

That's the dataset i choose. It's fairly recent (2020) and it's big enough for anything i think (almost 2TB). In the instance segmentation area, there are over 8k images with with pixel-level and rich instance-level annotations. The driving conditions, camera angle and daytime are crazy different and provides an interesting dataset to train from.

#### Cityscapes
That's the chosen one: BDD seemed promising at first but there's still work to be done (according to the authors). I'm not sure wheter or not there is a ground throuth avaible for *instance* segmentation because at the time it was still a bit unclear to me what i was gonna do and what i needed. If i had to guess i'd say it's not possibile.

Aside from that, a big thing that led me in choosing Cityscape it's the fact that it's a well established dataset with some confirmed results (as it can be seen [here](https://paperswithcode.com/sota/instance-segmentation-on-cityscapes)) so in the end i had a benchmark to compare my results.

### Repo References
Right below there's interesting stuff i found googling for a while

 - [https://github.com/lsh1994/keras-segmentation](https://github.com/lsh1994/keras-segmentation) Really simple implementation of main CNN architectures, might be useful to start from here.

### Setup

I've created a Conda Env and installed Anaconda in it to be able to use Jupyter Notebook

- [https://medium.com/@exesse/cuda-10-1-installation-on-ubuntu-18-04-lts-d04f89287130](https://medium.com/@exesse/cuda-10-1-installation-on-ubuntu-18-04-lts-d04f89287130) Tutorial to install CUDA on Ubuntu

Then you can just follow the official guide to set up Tensorflow!



