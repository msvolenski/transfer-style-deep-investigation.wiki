## Ideias propostas
* extender os limites do modelo
    * isolar o efeito das cores
    * o que é transferível e o que não é
* gerar uma imagem a partir de várias outras (extrair estilo de vários Van Goghs e aplicar isto na imagem com o conteúdo)
* ideias menos interessantes
    * reduzir tempo de execução do modelo -> objetivos: processamento em tempo real ou hardware limitado (smartphone)

## Artigos

### [Gatys et al.](http://www.cv-foundation.org/openaccess/content_cvpr_2016/papers/Gatys_Image_Style_Transfer_CVPR_2016_paper.pdf)
    * Mostra o formato da rede;
    * Solução: treinar uma rede *feed-forward* para rapidamente aproximar as soluções para o problema de otimização;
Combina um modelo de texturas paramétricas baseado em CNN com um método para inverter suas representações em imagem;
    * Representação do conteúdo: camadas superiores da rede, objetos e sua disposição na imagem;
    * As representações de conteúdo e estilo na imagem são bem separáveis, mas não podem ser completamente dissociados;
    * Como a função de perda é uma combinação linear das funções de perda para o conteúdo e para o estilo, é possível regular suavemente a ênfase na reconstrução do estilo ou do conteúdo;
    * Combinando as representações de estilo com as camadas superiores da rede preserva as estruturas locais da imagem;
    * As imagens sintetizadas lembram muito as cores e a iluminação da imagem de estilo;
    * O maior fator limitante é a resolução das imagens sintetizadas;
    * As imagens sintetizadas às vezes estão sujeitas a um ruído de baixa frequência, especialmente quanto as imagens de conteúdo e de estilo são fotografias. O fotorrealismo é afetado;
    * Pode ser possível construir técnicas eficientes de "de-noising" para pós-processamento das imagens;
    * Não está claro se conteúdo e estilo podem ser **totalmente** separados;

### [Jonhson et al.](http://cs.stanford.edu/people/jcjohns/papers/eccv16/JohnsonECCV16.pdf)
    * Comparado ao método acima, a rede produz imagens com qualidade similar, 3 ordens de magnitude mais rápido;
    * Usa __perceptual loss functions__ (diferenças entre representações de características de alto nível extraídas das imagens de CNNs pré-treinadas) ao invés de *per-pixel losses* (diferença entre os pixels de uma imagem para a outra);
    * Combina duas abordagens: treino de *feed-forward transformation networks* para tarefas de transformação e o treino de redes usando *perceptual loss functions* que dependem de características de alto nível de uma *loss network* pré-treinada;
    * A transformação roda em tempo real;
    * Mahendran and Vedaldi. http://www.robots.ox.ac.uk/~vedaldi/assets/pubs/mahendran15understanding.pdf
        * inversão de características de redes convolucionais para entender as informações da imagem retidas por diferentes camadas da rede;
    * Sobre o artigo acima (Gatys): método computacionalmente custoso pois requer uma passagem de ida e de volta pela rede pré-treinada;
    * Solução: treinar uma rede *feed-forward* para rapidamente aproximar as soluções para o problema de otimização;
* https://arxiv.org/pdf/1508.06576v2.pdf
* https://arxiv.org/pdf/1604.08610v1.pdf
* https://arxiv.org/pdf/1603.01768v1.pdf
* https://arxiv.org/pdf/1601.04589v1.pdf

## Implementações

* [stylist](https://github.com/hnarayanan/stylist) (implementação em Python)
* [fast-neural-style](https://github.com/jcjohnson/fast-neural-style)
* [style-transfer](https://github.com/fzliu/style-transfer)
* [neural-doodle](https://github.com/alexjc/neural-doodle)
* [fast-neural-doodle](https://github.com/DmitryUlyanov/fast-neural-doodle)
* [neural-style-transfer](https://github.com/titu1994/Neural-Style-Transfer)

## Outras fontes

* [artistic style blog](http://jamesrobertlloyd.com/blog-2015-09-01-neural-art.html)
* [informal introduction to style transfer](http://www.genekogan.com/works/style-transfer.html)
* [feed-forward-neural-doodle](http://dmitryulyanov.github.io/feed-forward-neural-doodle/)
* [artistic-style-transfer](https://harishnarayanan.org/writing/artistic-style-transfer/)

## Curiosidades

* [Super resolution](http://www.cv-foundation.org/openaccess/content_cvpr_2015/papers/Schulter_Fast_and_Accurate_2015_CVPR_paper.pdf)
