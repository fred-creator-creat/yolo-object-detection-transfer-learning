# YOLOv8 Object Detection: Transfer Learning Project
## Desafio de Projeto - DIO | BairesDev

### 📌 Sobre o Projeto
Este projeto foi desenvolvido como parte do curso de Machine Learning da **DIO** em parceria com a **BairesDev**. O objetivo principal é aplicar a técnica de **Transfer Learning** utilizando a arquitetura **YOLOv8** (You Only Look Once) para detecção de objetos.

O projeto demonstra como pegar um modelo pré-treinado e ajustá-lo para reconhecer classes específicas de forma eficiente, utilizando o poder de processamento de GPUs em nuvem.

### 🛠️ Tecnologias e Ferramentas
* **Linguagem:** Python
* **Framework:** Ultralytics YOLOv8
* **Ambiente:** Google Colab
* **Hardware:** GPU NVIDIA Tesla T4 (Ativada via Google Colab)
* **Dataset:** COCO128 (Utilizado para demonstração de Transfer Learning com mais de 100 imagens por classe)

### 🚀 Processo de Execução
1.  **Configuração do Ambiente:** Instalação da biblioteca `ultralytics` e verificação da aceleração por GPU.
2.  **Carga do Modelo:** Utilização do modelo base `yolov8n.pt` (Nano), ideal para dispositivos com recursos limitados mantendo alta performance.
3.  **Treinamento (Transfer Learning):** O modelo foi treinado por 10 épocas sobre o dataset COCO128 para refinar os pesos da rede neural.
4.  **Avaliação:** Geração de gráficos de métricas (mAP e Loss) para validar a precisão da detecção.

### 📊 Resultados
O treinamento gerou métricas de precisão que mostram a evolução do aprendizado da rede. Os resultados finais (pesos do modelo) foram salvos como `best.pt`.

---
*Projeto realizado por [Fred Cavalheiro] durante o Bootcamp BairesDev na plataforma DIO.*
