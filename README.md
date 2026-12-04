Projeto em C++ de esteganografia de imagens para FreeBSD. A implementação principal está em src/fatApp.cpp e usa o método LSB com detecção de bordas pelo filtro de Sobel.

## Estrutura do projeto

```text
.
├── analysis/                # Resultados da análise, como gráficos e métricas
├── bin/                     # Executável main
├── docs/                    # Documentação do TCC
├── obj/                     # Arquivos intermediários da compilação (.o)
├── resources/               # Recursos e arquivos de configuração
│   ├── image_base/          # Base de imagens DIV2K
│   ├── input_images/        # Imagens de entrada
│   ├── output_histograms/   # Histogramas gerados
│   └── output_images/       # Imagens geradas
├── src/                     # Código-fonte principal
└── Makefile                 # Regras de compilação, preparação da base e limpeza
```
## Compilação com make

Execute os comandos na raiz do projeto, onde fica o Makefile. No FreeBSD, use gmake para executar os comandos com o GNU Make. A compilação usa C++17 e OpenCV 4, com as opções do OpenCV obtidas via pkg-config. O Makefile seleciona clang++ no FreeBSD e g++ nos demais sistemas.

| Comando | O que faz |
| --- | --- |
| make | Compila os arquivos .cpp de src/ em obj/ e gera o executável bin/main. |
| make get_imagebase | Baixa com wget e extrai com unzip o conjunto de treinamento em alta resolução da base DIV2K em resources/image_base/. |
| make prepare_inputs | Copia as imagens PNG da base extraída para resources/input_images/. Execute após make get_imagebase. |
| make clean | Limpa bin/ e obj/. |
| make analysis_clean | Remove os gráficos em analysis/plots/ e o arquivo analysis/metrics.csv. |
| make super_clean | Faz as duas limpezas anteriores e apaga também as imagens de entrada e saída, os histogramas e a base DIV2K baixada. |

Ao ler o Makefile, o GNU Make cria bin/, obj/, resources/output_images/ e resources/output_histograms/ se essas pastas ainda não existirem.
