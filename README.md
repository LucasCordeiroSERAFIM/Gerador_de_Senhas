# Gerador de Senhas

Aplicação web que gera senhas aleatórias diretamente no navegador. Você escolhe o tamanho e os tipos de caracteres, acompanha a força estimada em uma barra colorida e copia o resultado com um clique.

É uma página estática: não há servidor, e a senha gerada não é enviada nem armazenada pela aplicação.

## Imagens da aplicação

**Senha de 21 caracteres, com a barra verde**

![Gerador com senha de 21 caracteres, todas as opções marcadas e barra de segurança verde](docs/imagens/senha-forte.png)

**Senha de 8 caracteres, com a barra vermelha**

![Gerador com senha de 8 caracteres, sem símbolos e barra de segurança vermelha](docs/imagens/senha-fraca.png)

## Funcionalidades

- Gera uma senha ao abrir a página e a cada mudança nas opções.
- Tamanho ajustável de 4 a 64 caracteres (padrão: 16).
- Opções de letras maiúsculas, números e símbolos, além das minúsculas, sempre incluídas. A senha contém ao menos um caractere de cada tipo marcado.
- Sorteio com `crypto.getRandomValues()`, gerador criptográfico do navegador.
- Barra de segurança em vermelho, amarelo ou verde, calculada pela entropia estimada: vermelho abaixo de 50 bits, amarelo de 50 a 74 e verde a partir de 75.
- Botão para gerar uma nova senha com as mesmas opções.
- Cópia para a área de transferência.
- Ajustes de layout para telas de até 480 px.

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript puro, sem frameworks nem dependências para instalar
- [Google Fonts](https://fonts.google.com/) (Inter e Inconsolata), carregadas pela internet

## Como executar

1. Clone o repositório:

   ```bash
   git clone https://github.com/LucasCordeiroSERAFIM/Gerador_de_Senhas.git
   ```

2. Abra o arquivo `index.html` em um navegador atualizado.

Não é necessário instalar nada. Sem internet, a página funciona com as fontes padrão do navegador.

## Demonstração online

Ainda não disponível.

## Estrutura do projeto

```text
├── index.html      # Página e lógica de geração
├── style.css       # Estilos da aplicação
├── reset.css       # Normalização de estilos
├── copy.svg        # Ícone de copiar
├── renew.svg       # Ícone de gerar novamente
└── docs/imagens/   # Capturas de tela do README
```
