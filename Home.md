## Ideias propostas
* extender os limites do modelo
    * isolar o efeito das cores
    * o que é transferível e o que não é
* gerar uma imagem a partir de várias outras (extrair estilo de vários Van Goghs e aplicar isto na imagem com o conteúdo)
* ideias menos interessantes
    * reduzir tempo de execução do modelo -> objetivos: processamento em tempo real ou hardware limitado (smartphone)

## Artigos

### [Gatys et al.](http://www.cv-foundation.org/openaccess/content_cvpr_2016/papers/Gatys_Image_Style_Transfer_CVPR_2016_paper.pdf)
* Mostra o formato da rede; 16conv5pooling16layers VGGnet (Simonyan_2014) https://arxiv.org/pdf/1409.1556.pdf
* Pré-treinada na ImageNet (Russakovsky_2015) https://arxiv.org/pdf/1409.0575v3.pdf
* Combina um modelo de texturas paramétricas baseado em CNN com um método para inverter suas representações em imagem para gerar imagens que simultaneamente casem com o estilo  (cores, estruturas locais) de uma obra de arte enquanto preserva o arranjo global ( conteúdo ) de uma foto dada.
* Representação do conteúdo: camadas superiores da rede, objetos e sua disposição na imagem;
* As representações de conteúdo e estilo na imagem são bem separáveis, mas não podem ser completamente dissociados;
* Gatys explora esta separabilidade. "Passa por uma rede" uma imagem estilo e por outra rede uma imagem conteúdo. Representações de estilo são extraídas em cada camada da primeira rede e representações de conteúdo são extraídas da penúltima camada da segunda rede. Uma terceira rede recebe inicialmente um ruído branco e gera, em cada camada, representações calculadas pela matriz de Gram. As distancias entre as representações da primeira rede (rede de estilo ) e da terceira rede geram as funções de perda para o estilo, enquanto as distancias entre as representações da segunda rede e da terceira geram as funções de perda para o conteúdo. Estas duas funções combinam-se linearmente e geram um erro que é propagado do final para o inicio da terceira rede (gradiente descendente). O gradiente é atualizado até haver um match entre as características de estilo e de conteúdo, resultando uma imagem de entrada da terceira rede com o estilo da primeira rede e o conteúdo da segunda.
* Como a função de perda é uma combinação linear das funções de perda para o conteúdo e para o estilo, é possível regular suavemente a ênfase na reconstrução do estilo ou do conteúdo;
* Combinando as representações de estilo com as camadas superiores da rede preserva as estruturas locais da imagem;
* As imagens sintetizadas lembram muito as cores e a iluminação da imagem de estilo;
* O maior fator limitante é a resolução das imagens sintetizadas;
* As imagens sintetizadas às vezes estão sujeitas a um ruído de baixa frequência, especialmente quanto as imagens de conteúdo e de estilo são fotografias. O fotorrealismo é afetado;
* Pode ser possível construir técnicas eficientes de "de-noising" para pós-processamento das imagens;
* Não está claro se conteúdo e estilo podem ser **totalmente** separados;

### [Jonhson et al.](http://cs.stanford.edu/people/jcjohns/papers/eccv16/JohnsonECCV16.pdf)
* Comparado ao método acima (Gatys), a rede produz imagens com qualidade similar, 3 ordens de magnitude mais rápido;
* Jonhson et al. demora mais para treinar um estilo, (cerca de 4hs em uma GTX Titan X), mas uma vez treinado, o estilo pode ser utilizado para qualquer entrada de conteúdo. Daí vem seu ganho de 3 ordens de magnitude.
* Usa __perceptual loss functions__ (diferenças entre representações de características de alto nível extraídas das imagens de CNNs pré-treinadas) ao invés de *per-pixel losses* (diferença entre os pixels de uma imagem para a outra);
* Combina duas abordagens: treino de *feed-forward transformation networks* para tarefas de transformação e o treino de redes usando *perceptual loss functions* que dependem de características de alto nível de uma *loss network* pré-treinada;
* A transformação roda em tempo real;
* Mahendran and Vedaldi. http://www.robots.ox.ac.uk/~vedaldi/assets/pubs/mahendran15understanding.pdf
    * inversão de características de redes convolucionais para entender as informações da imagem retidas por diferentes camadas da rede;
* Sobre o artigo acima (Gatys): método computacionalmente custoso pois requer uma passagem de ida e de volta pela rede pré-treinada;
* Solução: treinar uma rede *feed-forward* para rapidamente aproximar as soluções para o problema de otimização;
* Image Transform Net -> [Deep Residual CNN](https://arxiv.org/pdf/1512.03385v1.pdf). 
* Utiliza as funções de erro propostas por Gatys na VGG16 (pré-treinada na ImageNet) para treinar os pesos da rede feed-forward a fim de efetuar uma transformação na imagem que leva a imagem de saída y^ a ser perceptualmente similar a uma imagem objetivo.

### [Li and Wand - Combining Markov Random Fields and Convolutional Neural Networks for Image Synthesis] (https://arxiv.org/pdf/1601.04589v1.pdf)
* Usa modelos de Markov Random Filter (MRF) e dCNNs (deep Convolutional Neural Networks);
* Assume-se que as dependências estatísticas mais releantes em uma imagem estão presentes em níveis locais e aprende-se a distribuição pela *likelihood* de *patches* locais da imagem;
* O modelo generativo MRF é usado em camadas superiores da rede (relu3_1 e relu4_1 da rede VGG com 19 camadas);
* A tarefa de generalização dentro de categorias de objetos e mistura plausível é feita pela inversão das camadas inferiores da rede dCNN;
* As codificações superiores dos neurons da rede são mais perceptivelmente lineares;
* A combinação dos métodos de MRF com dCNN se beneficia da facilidade da dCNN de casar porções relacionadas das imagens automaticamente, sem anotações do usuário;
* Aumenta fortemente a plausibilidade de se gerar fotografias sintetizadas, o que não era possível antes;
* Transfere-se o estilo da imagem de estilo (Xs) no *layout* da imagem de conteúdo (Xc), tornando a codificação neural de alto nível da imagem sintetizada (X) similar ao da imagem de conteúdo (Xc), usando *patches* locais similares aos da imagem de estilo (Xs);
* Penaliza a norma do gradiente ao quadrado para encorajar a suavização na imagem sintetizada;
* Resultados no casamento de *patches*:
    * Nas camadas inferiores (relu2_1) é mais sensível a variações na aparência;
    * Nas camadas intermediárias (relu3_1 e relu4_1) são obtidos os melhores resultados, pois geralmente são treinadas para reconhecer partes de objetos;
    * Nas camadas superiores (relu5_1) diminui a qualidade do casamento devido ao aumento da invariância da aparência;
* Por este motivo são usados os *patches* neurais das camadas relu3_1 e relu4_1 como MRF para restringir o processo de síntese;
* A mesclagem é melhor nas camadas intermediárias; 

### [Li and Wand - Precomputed Real-Time Texture Synthesis with Markovian Generative Adversarial Networks](https://arxiv.org/pdf/1604.04382v1.pdf)
* Usa *Markovian Generative Adversarial Networks (MGANs)* - um método para treinar redes neurais generativas para síntese eficiente de textura;
* Pré-computa uma *strided convolutional network feed-forward* que captura as estatísticas das características dos *patches Markovianos* e é capaz de gerar saídas de dimensões arbitrárias diretamente;
* Modelos Markovianos profundos capturam somente as estatísticas dos *patches* locais e as montam em imagens de alta resolução;
* A ideia central é pré-computar a inversão da rede ajustando uma *strided convolutional network* para o processo de inversão, que opera de uma maneira puramente *feed-forward*;
* Usa duas redes, uma como discriminativa e outra como generativa, para iterativamente melhorar o modelo através de um jogo *minimax*;
* Reprodução de textura mais fiel que os modelos de distribuição Gaussiana;
* Rede discriminativa contínua: aprende a distinguir patches de características atuais dos sintetizados inapropriadamente;
* Rede generativa: pega um *encoding* da camada Relu4_1 e decodifica diretamente em pixels da imagem sintetizada;
* Ambas as redes são treinadas simultaneamente para maximizar a qualidade da rede generativa;
* *MDANs (Markovian Deconvolutional Arversarial Networks)* produzem resultados que preservam melhor o conteúdo da foto de entrada e criam fundos mais naturais
* *MGANs* produzem resultados mais estilizados, mas ainda assim comparáveis, com velocidade até 25.000 vezes maior;
* Falha em transferir características faciais entre duas fotos de faces;
* Método melhor para áreas que consistem de características reconhecíveis;
* Usa VGG19, também é invariante a escala e obtém tempos muito similares aos de Ulyanov;

### [Ulyanov et al. - Texture Networks: Feed-forward Synthesis of Textures and Stylized Images](https://arxiv.org/pdf/1603.03417v1.pdf)
* Comparado aos métodos acima, a rede produz imagens com qualidade similar;
* Ulyanov et al. demora para treinar um estilo cerca de 2hs em uma Tesla K40, mas uma vez treinado, o estilo pode ser utilizado para qualquer entrada de conteúdo, reduzindo o tempo de ~10 segundos (Gatys) para ~20ms;
* Tambem (como o Jonhson ) utiliza uma feedforward convNet em uma abordagem generativa treinando os pesos por gradiente descendente através dos descritores de rede propostos por Gatys, porem em uma VGG19 no lugar da VGG16;
* No caso, a rede é uma GAN [Goodfellow et al. - Generative Adversarial Network](https://arxiv.org/pdf/1406.2661v1.pdf);
    * "The main idea behind a GAN is to have two competing neural network models. One takes noise as input and generates samples (and so is called the generator). The other model (called the discriminator) receives samples from both the generator and the training data, and has to be able to distinguish between the two sources. These two networks play a continuous game, where the generator is learning to produce more and more realistic samples, and the discriminator is learning to get better and better at distinguishing generated data from real data. These two networks are trained simultaneously, and the hope is that the competition will drive the generated samples to be indistinguishable from real data". [John Glover - An introduction to Generative Adversarial Networks (with code in TensorFlow)] (http://blog.aylien.com/introduction-generative-adversarial-networks-code-tensorflow/);
* A rede generativa recebe inicialmente um ruido e tem os pesos treinados  até que a rede discriminativa não perceba a diferença entre uma dada amostra ( oriunda da VGG19 ) e uma amostra gerada. Uma vez treinada, a rede generativa, pode receber um conteudo qualquer e gerará uma imagem com estilo treinado.
* Utiliza uma arquitetura multi-escala, capaz de gerar imagens de dimensão arbitrária.

### [Ulyanov et al. - Instance Normalization: The Missing Ingredient for Fast Stylization](https://128.84.21.199/pdf/1607.08022v1.pdf)


### [Alex J. Champandard - Semantic Style Transfer and Turning Two-Bit Doodles into Fine Artwork](https://arxiv.org/pdf/1603.01768v1.pdf)

* Concatena um canal semantico com os filtros regulares das camadas de uma dCNN;
* O canal é computado por um down-sampling de um mapa semantico posto na entrada;
* O mapa utilizado é ora manualmente confeccionado, ora é utilizada segmentação semantica já existente na literatura [Martin Thoma - A Survey of Semantic Segmentation](https://arxiv.org/pdf/1602.06541.pdf);
* A rede dCNN utilizada é a rede de [Li and Wand - Combining Markov Random Fields and Convolutional Neural Networks for Image Synthesis] (https://arxiv.org/pdf/1601.04589v1.pdf) vista acima, onde o modelo generativo MRF é usado em camadas superiores da rede (relu3_1 e relu4_1 da rede VGG com 19 camadas);
* Em tais camadas são calculadas funções de custo baseadas na distancia euclidiana entre os "patches" das imagens geradas e as correlações cruzadas normalizadas destes com os "patches" de estilo;
* O processo de otimização utiliza o algoritmo L-BFGS;
* Problemas:
    * Os valores dos mapas semanticos podem não estar com magnitude similar;
    * Um número de patches pequeno causa padrões repetitivos;
    * A adição do número de patches pode reduzir rapidamente a performance.


### Others
* https://arxiv.org/pdf/1508.06576v2.pdf
* https://arxiv.org/pdf/1604.08610v1.pdf



## Implementações

* Gatys et al. "Convolutional neural networks for artistic style transfer":
    * [stylist]  (https://github.com/hnarayanan/stylist) (implementação em Python) 
* Gatys et al. "A Neural Algorithm of Artistic Style":
    * [style-transfer](https://github.com/fzliu/style-transfer) (pyCaffe-based implementation):
    * [neural-style-transfer](https://github.com/titu1994/Neural-Style-Transfer) (implementação em Keras 1.1.0)
* Johnson et al. "Perceptual Losses for Real-Time Style Transfer and Super-Resolution ":
    * [fast-neural-style] (https://github.com/jcjohnson/fast-neural-style) (torch Lua) 
    * [testure_nets] (https://github.com/DmitryUlyanov/texture_nets) (torch Lua)
    *[fast-neural-style Keras](https://github.com/titu1994/Fast-Neural-Style)(Keras Python)
* Li and Wand "Combining Markov Random Fields and Convolutional Neural Networks for Image Synthesis" :
    *  [CNNMRF](https://github.com/chuanli11/CNNMRF) (torch Lua) 
* Li and Wand "Precomputed Real-Time Texture Synthesis with Markovian Generative Adversarial Networks". :
    *  [MGANs](https://github.com/chuanli11/MGANs) (torch Lua) 
* Ulyanov et al "Texture Networks: Feed-forward Synthesis of Textures and Stylized Images":
    *  [testure_nets](https://github.com/DmitryUlyanov/texture_nets) (torch Lua) 
* Alex J. Champandard "Semantic Style Transfer and Turning Two-Bit Doodles into Fine Artworks":
    *  [neural-doodle](https://github.com/alexjc/neural-doodle) (implementação em Python)
* [fast-neural-doodle](https://github.com/DmitryUlyanov/fast-neural-doodle) 


## Outras fontes

* [VGG_face normalizacao](http://www.wisdom.weizmann.ac.il/~/vision/courses/2016_2/FCN/matconvnet-fcn-master/matconvnet/doc/site/docs/pretrained.md)
* [artistic style blog](http://jamesrobertlloyd.com/blog-2015-09-01-neural-art.html)
* [informal introduction to style transfer](http://www.genekogan.com/works/style-transfer.html)
* [feed forward neural doodle](http://dmitryulyanov.github.io/feed-forward-neural-doodle/)
* [artistic style transfer](https://harishnarayanan.org/writing/artistic-style-transfer/)

* [Zhiqiang Xia et al. "Every Filter Extracts A Specific Texture In Convolutional Neural Networks"](https://arxiv.org/abs/1608.04170)
provide an explanation about why Gram matrix of feature maps \cite{Gatys_2016_CVPR} could represent image style.

* **[VGG16 model for Keras](https://gist.github.com/baraldilorenzo/07d7802847aaad0a35d3)**
* **[VGG16 in TensorFlow](https://www.cs.toronto.edu/~frossard/post/vgg16/)**
* **[Caffe to TensorFlow model converter](https://github.com/ethereon/caffe-tensorflow)**

## Curiosidades

* [Super resolution](http://www.cv-foundation.org/openaccess/content_cvpr_2015/papers/Schulter_Fast_and_Accurate_2015_CVPR_paper.pdf)

## Importante
* [VGG Face](http://www.robots.ox.ac.uk/~vgg/software/vgg_face/)
* [VGG Face paper](http://www.robots.ox.ac.uk/~vgg/publications/2015/Parkhi15/parkhi15.pdf)
* [FaceNet](https://github.com/davidsandberg/facenet)
* [FaceNet paper](https://arxiv.org/pdf/1503.03832v3.pdf)
* [Sugestão para melhorar performance em rostos (Li-fast)](https://arxiv.org/pdf/1511.06434v2.pdf)