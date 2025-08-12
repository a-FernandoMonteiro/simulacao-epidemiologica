
# Simulação Epidemiológica com Autômatos Celulares

## Descrição

Este repositório contém a implementação de um modelo epidemiológico baseado em autômatos celulares para simular a propagação de doenças infecciosas. O modelo modificado SIR (Suscetíveis, Infectados, Recuperados) incorpora uma dinâmica espacial e interações locais, permitindo uma representação mais realista da disseminação da infecção em uma população.

## Funcionalidades

- Implementação do modelo SIR com autômatos celulares.
- Simulação da propagação da epidemia em uma grade bidimensional.
- Parâmetros configuráveis para taxa de infecção, taxa de recuperação, taxa de exposição e tamanho da população.
- Animação da evolução da epidemia ao longo do tempo.
- Código disponível para futuras modificações e experimentos.

## Instalação

1. Clone este repositório em seu ambiente local:
   ```bash
   git clone https://github.com/seuusuario/simulacao-epidemiologica.git
   ```

2. Navegue até o diretório do projeto:
   ```bash
   cd simulacao-epidemiologica
   ```

3. Instale as dependências necessárias:
   ```bash
   pip install -r requirements.txt
   ```

## Como Usar

1. Execute o script `epidemic_simulation.py` para iniciar a simulação.
   ```bash
   python epidemic_simulation.py
   ```

2. A simulação será exibida em uma janela de animação, onde você poderá visualizar a propagação da epidemia ao longo do tempo.

## Requisitos

- Python 3.x
- As bibliotecas listadas no arquivo `requirements.txt`.

## Licença

Este repositório está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para mais detalhes.
