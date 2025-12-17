# Gerador Comp Image (Pro Edition)

Bem-vindo ao **Gerador Comp Image**, uma ferramenta poderosa de linha de comando (CLI) desenvolvida para criar ilustrações técnicas e esquemáticas de componentes eletrônicos de forma automatizada.

Esta aplicação foi desenvolvida primariamente como uma ferramenta complementar ao **CompStock** (Gerenciador de Banco de Dados de Componentes), permitindo a padronização visual do seu inventário.

# Funcionalidades Principais

O sistema opera através de um menu interativo robusto que permite:

* **Geração de Imagens por Categoria:** Criação de representações visuais para:
    * Circuitos Integrados (DIP, SOIC, SSOP, QFP, TQFP, LQFP, QFN, etc.)
    * Transistores (TO-92, TO-220, TO-218, TO-03, etc.)
    * Capacitores, Resistores, Indutores, Diodos e outros.
* **Gerenciador de Ícones (Logos):** Banco de dados interno de fabricantes (Microchip, ST, Texas Instruments, etc.) para aplicar logos reais nos componentes gerados. Permite criar, listar, visualizar e deletar ícones de fabricantes.
* **Processamento em Lote:** Capacidade de gerar múltiplas imagens de uma vez para popular o banco de dados rapidamente.
* **Gerenciamento de Banco de Dados:**
    * Suporte para arquivos **JSON** (substituição completa)
    * Suporte para arquivos **TXT/RTD** (mesclagem inteligente)
    * Sistema de mesclagem que adiciona apenas componentes novos, preservando os existentes
    * Backup automático antes de atualizações
    * Validação de tipos e estrutura de dados
* **Listagem de Componentes:** Visualização de todos os componentes cadastrados no banco de dados.
* **Informações do Sistema:** Menu "Sobre" com versão, releases e informações de contato.

## 📂 Estrutura de Pastas

Ao descompactar o arquivo, você encontrará a seguinte estrutura. **É crucial manter todos os arquivos na mesma pasta para o funcionamento correto:**

* **`GeradorChipDraw` (ou `.exe`):** O executável da aplicação.
* **`Data/`:** Contém os arquivos JSON do banco de dados de componentes:
    * `CircuitosIntegrados.json` - Catálogo de circuitos integrados
    * `TransistorBJT.json` - Catálogo de transistores BJT
    * Arquivos `.backup` são criados automaticamente antes de atualizações
* **`assets/`:** Contém recursos gráficos, fontes e bibliotecas necessárias para o desenho:
    * `icons/` - Ícones/logos de fabricantes (PNG, JPG, WEBP)
    * `images/` - Imagens de referência para componentes
* **`Out/`:** **Pasta de Saída.** Todas as imagens geradas pelo software serão salvas automaticamente aqui.

---

## 💻 Instalação e Execução

Este é um software portátil (não requer instalação). Siga as instruções para o seu sistema operacional:

### 🪟 Windows
1.  Baixe e descompacte o arquivo `.zip`.
2.  Abra a pasta descompactada.
3.  Execute o arquivo `GeradorChipDraw.exe`.
4.  *Dica:* Se o Windows Defender exibir um aviso, clique em "Mais informações" e depois em "Executar mesmo assim".

### 🍎 macOS
1.  Baixe e descompacte o arquivo.
2.  **Importante (Primeira Execução):** Devido às configurações de segurança da Apple para apps fora da App Store, não clique duas vezes imediatamente.
3.  Clique com o **botão direito** (ou Control+Clique) no arquivo `GeradorChipDraw` e selecione **Abrir**.
4.  Na janela de aviso que aparecer, clique em **Abrir** novamente.
5.  O terminal será iniciado automaticamente com o programa.

### 🐧 Linux
1.  Baixe e descompacte o arquivo.
2.  Abra o terminal na pasta do arquivo.
3.  Garanta que o arquivo tenha permissão de execução com o comando:
    ```bash
    chmod +x GeradorChipDraw
    ```
4.  Execute a aplicação:
    ```bash
    ./GeradorChipDraw
    ```

---

## 🛠️ Guia Rápido de Uso

### Menu Principal

Ao iniciar, você verá o **Menu Principal** com as seguintes opções:

1. **Gerenciar Ícones** - Criar, listar, visualizar e deletar ícones de fabricantes
2. **Listar Componentes** - Visualizar componentes cadastrados no banco de dados
3. **Gerar Imagem de Componente** - Criar imagens de componentes individuais ou em lote
4. **Gerenciar Banco de Dados** - Atualizar banco de dados com arquivos JSON ou TXT/RTD
5. **Sobre** - Informações sobre versão, releases e contato
0. **Sair** - Encerrar o aplicativo

### Gerando uma Imagem

1.  Selecione a opção **3. Gerar Imagem de Componente**.
2.  Escolha a família do componente (ex: **1. Circuito Integrado**).
3.  Siga as instruções na tela para definir:
    * Número de pinos
    * Nome do componente
    * Fabricante
    * Tipo de encapsulamento
    * Dimensões (se necessário)
4.  A imagem final (`.png`) estará disponível na pasta **`Out`**.

### Atualizando o Banco de Dados

1.  Selecione a opção **4. Gerenciar Banco de Dados**.
2.  Escolha **1. Atualizar Banco de Dados**.
3.  Selecione o tipo de componente (Circuitos Integrados, Transistores, etc.).
4.  Informe o caminho do arquivo:
    * **Arquivo JSON**: Substitui completamente o banco de dados
    * **Arquivo TXT/RTD**: Mescla componentes novos com os existentes (adiciona apenas o que não existe)
5.  Confirme a operação e aguarde o processamento.
6.  O sistema criará um backup automático antes de atualizar.

### Formato TXT/RTD para Banco de Dados

O sistema suporta arquivos de texto (`.txt` ou `.rtd`) para gerenciar o banco de dados de forma mais simples:

* **Vantagem**: Formato legível e fácil de editar
* **Mesclagem Inteligente**: Adiciona apenas componentes novos, preservando os existentes
* **Estrutura**: Segue modelos específicos para cada tipo de componente
* **Validação**: O sistema valida automaticamente a estrutura antes de importar

**Exemplo de uso:**
- Crie um arquivo `.txt` seguindo o modelo do tipo de componente
- Adicione apenas os componentes novos que deseja incluir
- O sistema mesclará automaticamente com o banco existente

## 🐛 Suporte e Bugs

Se encontrar problemas na geração das imagens ou erros de execução:

1.  Verifique se a pasta `assets` está junto do executável.
2.  Verifique se a pasta `Data` existe e contém os arquivos JSON necessários.
3.  Certifique-se de que a pasta `Out` existe (será criada automaticamente, mas verifique permissões).
4.  Para problemas com banco de dados:
    * Verifique se o arquivo JSON/TXT está no formato correto
    * Consulte os arquivos de backup (`.backup`) se necessário
    * Valide a estrutura do arquivo antes de importar
5.  Abra uma **Issue** na aba "Issues" deste repositório descrevendo o erro e, se possível, anexando um print do terminal.

## 📋 Requisitos do Sistema

* **Windows**: Windows 7 ou superior
* **macOS**: macOS 10.12 ou superior
* **Linux**: Distribuições modernas com suporte a executáveis ELF
* **Espaço em disco**: ~50 MB para o executável e recursos
* **Memória**: Mínimo 512 MB RAM recomendado

## 🔄 Versão

**Versão Atual**: 1.0.0

Para verificar a versão e informações detalhadas, execute o aplicativo e selecione a opção **5. Sobre** no menu principal.

## 📝 Notas Importantes

* **Backup Automático**: O sistema cria backups (`.backup`) automaticamente antes de atualizar o banco de dados
* **Mesclagem Inteligente**: Arquivos TXT/RTD adicionam apenas componentes novos, não substituem os existentes
* **Formato de Saída**: Todas as imagens são geradas em formato PNG na pasta `Out`

---
**Desenvolvido por Eng. Hewerton Trindade Bianchi**  
**Dúvidas e sugestões mande um email para: atendimentoinfinitemaker@gmail.com**  
*Parte da suíte de ferramentas CompStock.*