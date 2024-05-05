## Introdução
A segmentação de imagem no contexto de visão computacional possui como objetivo a decomposição de uma imagem para posteriormente analisá-la, podendo ser decomposta como uma classificação pixel a pixel. O ato de segmentar uma imagem usando _deep learning_ se justifica pelo fato da possibilidade do  uso  de uma grande variedade de dados, superando algoritmos superficiais de __machine learning__ na maioria dos casos referentes a dados de imagens e vídeos, (LeCun et al. 2015).
## Objetivos
O experimento tem como objetivo a segmentação de Lábios em Video de Ressonância Magnética com o uso de Deep Learning, em especifico a arquitetura _Mask R-CNN_.

### Objetivos Específicos

* Segmentação de Vídeo
* Analise de desempenho por épocas

## Resultados
Figura 01 mostra a Média de Precisão em cada um do dataset do conjunto de treinamento.

![image](https://user-images.githubusercontent.com/44778726/236699420-4baf2512-8072-4fac-94ff-cce5f33a8e6e.png)

Figura 01 - mAP por Épocas.

Figura 02 mostra as métricas de erro na etapa de treinamento.

![image](https://user-images.githubusercontent.com/44778726/236699433-0593f011-ed58-425a-b544-04cedede0113.png)

Figura 02 - Erro por Épocas

Abaixo temos uma demonstração da segmentação feita pelo modelo.

https://youtu.be/xkz00NxZYTk?si=XbpPDZuIkgKNEBO6

## Conclusão

Os resultados adquiridos nesse experimento, proporcionam parâmetros otimistas para implementações futuras, visando a continuidade do projeto, pode-se aplicar os conhecimentos teóricos e práticos adquiridos pelo experimento, na implementação de um modelo de segmentação em conjuntos de vídeo de ressonância magnética, possibilitando criar um modelo que análise arquivos em vídeo junto com a adição de novas classes, como a implementação da segmentação do trato vocal como um todo.

## Documentação Adicional
Caso necessite de conhecimentos mais profundos sobre a temática sugiro a leitura do documento anexado, se tratando do TCC do autor, que visa uma implementação de projeto semelhante a este, no entanto sendo uma aplicação em Imagens de Ressonância Magnética, além de possuir uma visão mais detalhada das metodologias adotadas para implementação do projeto, uma ampla base teórica, explicações acerca das implementações adotadas e melhores métricas de avaliação de modelo.

### Anexos

Anexo I - 
[TCC___Keley__.pdf](https://github.com/LucasKeley/Mask-rcnn-segmentation/files/11415783/TCC___Keley__.pdf)


