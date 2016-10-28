## Planning

* Confirm if VGG and VGG-Faces are the same neural network
* Run Lua/Torch tutorial
* Download [CelebrityFaces](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) for training
* Choose 2 "style" photos to start training
* Clone Johnson's repo: [fast-neural-style](https://github.com/jcjohnson/fast-neural-style)
    * Run with a standard trained style [painting]
     * fast_neural_style.lua
        * cpu
            * Sérgio: OK ( ;
            * Matheus: also ran on cpu, ~9s
            * Arthur: OK, about 9 s also

        * gpu (GTX 460 1GB GDDR5) memory is not enough :( cudnn not work (Error in CuDNN: CUDNN_STATUS_ARCH_MISMATCH) -- cuDNN is not supported in older GPUs
        * gpu 1080 OK  :)   cudnn  OK
    * Train with one face style [many times]

    * read [Alex J. Champandard - Semantic Style Transfer and Turning Two-Bit Doodles into Fine Artwork]
(https://arxiv.org/pdf/1603.01768v1.pdf)

    * Change weights from VGG to VGG-Faces
    * Train with the same face style [many times]
    * Validate/compare results [feeling]
    * Modify loss function
    * Change weights from VGG-Faces to VGG
    * Train with one face style [many times]
    * Change weights from VGG to VGG-Faces
    * Train with the same face style [many times]
    * Validate/compare results [feeling]