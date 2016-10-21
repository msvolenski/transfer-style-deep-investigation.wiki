## Planning

* Confirm if VGG and VGG-Faces are the same neural network
* Run Lua/Torch tutorial
* Download [CelebrityFaces](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) for training
* Choose 2 "style" photos to start training
* Clone Johnson's repo: [fast-neural-style](https://github.com/jcjohnson/fast-neural-style)
    * Run with a standard trained style [painting]
     * fast_neural_style.lua
        * cpu OK ( ;
        * gpu (GTX 460 1GB GDDR5) deu falta de memoria :( e não consegui rodar o cudnn (dá Error in CuDNN: CUDNN_STATUS_ARCH_MISMATCH)
        * gpu 1080 OK  :)   inclusive o cudnn
    * Train with one face style [many times]
    * Change weights from VGG to VGG-Faces
    * Train with the same face style [many times]
    * Validate/compare results [feeling]
    * Modify loss function
    * Change weights from VGG-Faces to VGG
    * Train with one face style [many times]
    * Change weights from VGG to VGG-Faces
    * Train with the same face style [many times]
    * Validate/compare results [feeling]