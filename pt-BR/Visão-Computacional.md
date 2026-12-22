<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computer-Vision">English</a></p>

*Formação de imagens, representações espaciais e tarefas visuais*

## De cenas físicas a pixels

Uma imagem é uma medida amostrada da luz após interação com uma cena, óptica, sensor e processamento. Uma matriz de pixels não determina unicamente a cena física. Iluminação, ponto de vista, exposição, movimento e ruído do sensor podem alterar aparência sem mudar identidade do objeto. Espaços de cor codificam canais para finalidades distintas; converter para tons de cinza descarta informação cromática. Amostragem e reamostragem podem introduzir aliasing quando frequências espaciais elevadas não são suficientemente filtradas.

A filtragem de imagens pode substituir cada pixel interno pela média dos vizinhos. Compare uma região uniforme com uma borda nítida. Onde a suavização apaga detalhes?

O processamento clássico de imagens usa filtros locais, gradientes, morfologia, transformações geométricas e descritores. A filtragem por convolução combina medidas vizinhas com um kernel. Condições de contorno mudam resultados próximos às bordas. Um filtro linear de suavização pode reduzir ruído, mas desfocar bordas; filtros de gradiente enfatizam mudanças locais e podem amplificar ruído. Uma representação visual deve ser escolhida segundo a tarefa e as transformações esperadas, não por hipótese de invariância universal.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/edge-detection.pt-BR.svg" alt="Moedas, gradiente de Sobel, bordas de Canny e máscara morfológica" width="720">
</p>

*Figura 1 — Sobel realça mudanças de intensidade e Canny traça bordas finas. A máscara final resulta da limiarização seguida de abertura e fechamento.* [Fonte](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/08_image_analysis_classification/05_bordas_gradientes_morfologia.ipynb) · [Brooklyn Museum / scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.coins).

## Definições de tarefas e validação

A classificação atribui categoria no nível da imagem. A detecção localiza e rotula instâncias individuais, tipicamente com caixas delimitadoras. A segmentação semântica rotula pixels por classe; a segmentação de instâncias distingue objetos separados da mesma classe. A saída determina quais erros importam. Um classificador não pode ser avaliado como detector apenas por prever a categoria correta da imagem.

A interseção sobre união (IoU) mede a sobreposição entre região prevista A e região de referência B para união não vazia. Métricas de detecção também exigem correspondência entre previsões e referências sob regras de classe e sobreposição definidas; a precisão média depende do protocolo. Na segmentação, a acurácia por pixel pode ser dominada pelo fundo; relate métricas de sobreposição adequadas por classe e defina o comportamento para máscaras vazias. Separe por indivíduo, dispositivo, vídeo ou cena quando quadros ou imagens vizinhas compartilham identidade. O aumento de dados deve preservar os rótulos da tarefa e ocorrer no treinamento.

$$
IoU(A,B)=\frac{|A\cap B|}{|A\cup B|}
$$

**Onde:**

- $IoU(A,B)$: interseção sobre união.
- $A$: região prevista.
- $B$: região de referência.
- $A\cap B$: sobreposição das regiões.
- $A\cup B$: união das regiões, contando a sobreposição uma vez.
- $|\cdot|$: área ou contagem de pixels.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/segmentation-mask.pt-BR.svg" alt="Fotografia das moedas ao lado da máscara binária" width="720">
</p>

*Figura 2 — Alguns pixels de fundo permanecem após a limiarização e a remoção de objetos pequenos. Avaliar essa máscara exige uma referência independente.* [Fonte](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/08_image_analysis_classification/06_limiarizacao_segmentacao_contornos.ipynb) · [Brooklyn Museum / scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.coins).

## Exemplo resolvido: sobreposição

Suponha que uma máscara de referência sintética contenha 80 pixels, uma previsão contenha 100 pixels e a interseção contenha 60 pixels. A união contém 120 pixels, então IoU=0,5. O coeficiente Dice é 2×60/(80+100)≈0,667. Ambos descrevem sobreposição, não utilidade clínica ou operacional; dois erros com a mesma sobreposição podem diferir em localização e consequências. O protocolo de anotação e a variabilidade entre anotadores importam tanto quanto a fórmula de pontuação. Se ambas as máscaras estiverem vazias, a IoU é indefinida pela razão, pois seu denominador é zero. Uma convenção explícita é contar esses casos separadamente e excluí-los da média de sobreposição, informando seu denominador. Se apenas uma máscara estiver vazia, a IoU é zero.

## Mantenha imagens relacionadas juntas

Um vídeo fornece 600 quadros consecutivos do mesmo objeto. Uma divisão aleatória de quadros pode colocar imagens quase idênticas no treino e na avaliação. Separe vídeos ou objetos antes dos recortes e do aumento de dados. Informe quantos objetos independentes foram avaliados junto com a contagem de quadros.

Continue em [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos).

## Artigos relacionados

- [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Ética, Privacidade e Reprodutibilidade](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/%C3%89tica%2C-Privacidade-e-Reprodutibilidade)

## Materiais de estudo

- **Guia técnico** · [16_avaliacao_etica_reproducibilidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/08_image_analysis_classification/reference_materials/16_avaliacao_etica_reproducibilidade.pdf)
- **Notebook prático** · [16_avaliacao_etica_reproducibilidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/08_image_analysis_classification/16_avaliacao_etica_reproducibilidade.ipynb)

## Referências

- Szeliski, R. (2022). *Computer Vision: Algorithms and Applications*. 2nd ed. Springer. [DOI](https://doi.org/10.1007/978-3-030-34372-9)
- Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. [mitpress.mit.edu](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/)

[↑ Voltar ao topo](#wiki-top)
