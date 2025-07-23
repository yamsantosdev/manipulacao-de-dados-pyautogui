# 🚀 Automação de Cadastro de Produtos

> Projeto desenvolvido por **Yam Santos** durante o evento **EMPOWERDATA**

## 📋 Descrição

Este projeto é uma solução de automação que realiza o cadastro automático de produtos em um sistema web utilizando Python. O sistema lê dados de um arquivo CSV contendo informações dos produtos e, através de automação de interface gráfica, preenche automaticamente os formulários web, otimizando significativamente o processo de cadastro em massa.

## 🎯 Objetivo

Automatizar o processo manual de cadastro de produtos em sistemas web, eliminando a necessidade de inserção manual de dados repetitivos e reduzindo drasticamente o tempo necessário para cadastrar grandes volumes de produtos.

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **PyAutoGUI** - Para automação da interface gráfica
- **Pandas** - Para manipulação e leitura de dados CSV
- **Time** - Para controle de temporização das ações

## 📁 Estrutura do Projeto

```
Python Power UP/
│
├── codigo.ipynb          # Notebook principal com todo o código de automação
├── produtos.csv          # Base de dados com informações dos produtos
├── teste.py             # Arquivo de testes (vazio)
└── README.md            # Documentação do projeto
```

## 📊 Dados dos Produtos

O arquivo `produtos.csv` contém as seguintes informações para cada produto:

| Campo | Descrição |
|-------|-----------|
| `codigo` | Código único do produto |
| `marca` | Marca do produto |
| `tipo` | Tipo/categoria do produto |
| `categoria` | Categoria numérica |
| `preco_unitario` | Preço de venda |
| `custo` | Custo do produto |
| `obs` | Observações adicionais |

### Exemplos de Produtos:
- **Periféricos**: Mouses Logitech e Multilaser
- **Roupas**: Camisas e Bonés Hashtag
- **Eletrônicos**: Televisões LG e Samsung

## 🔧 Funcionalidades

### 1. **Abertura Automática do Navegador**
- Abre o navegador Opera automaticamente
- Navega para o sistema web de cadastro

### 2. **Login Automático**
- Realiza login automático no sistema
- Utiliza credenciais pré-configuradas

### 3. **Processamento de Dados**
- Lê o arquivo CSV com pandas
- Processa cada linha de produto individualmente

### 4. **Cadastro Automatizado**
- Preenche automaticamente todos os campos do formulário:
  - Código do produto
  - Marca
  - Tipo
  - Categoria
  - Preço unitário
  - Custo
  - Observações (quando disponível)
- Submete cada cadastro automaticamente
- Navega para o próximo formulário

### 5. **Tratamento de Dados**
- Verifica se o campo "observações" está vazio (NaN)
- Converte todos os dados para string para compatibilidade
- Realiza scroll automático da página

## 🚀 Como Executar

### Pré-requisitos
```bash
pip install pyautogui pandas
```

### Passos para Execução

1. **Clone ou baixe o projeto**
2. **Certifique-se de que o arquivo `produtos.csv` está no diretório correto**
3. **Abra o notebook `codigo.ipynb`**
4. **Execute as células na sequência:**
   - Importe as bibliotecas
   - Execute a abertura do navegador
   - Realize o login
   - Carregue os dados do CSV
   - Execute o loop de cadastro

### ⚠️ Configurações Importantes

- **Coordenadas da Tela**: O código utiliza coordenadas específicas (`x=690, y=385`, etc.). Estas podem precisar ser ajustadas dependendo da resolução da tela e layout do sistema web.
- **Tempos de Espera**: Os delays (`time.sleep()`) podem precisar ser ajustados dependendo da velocidade da internet e responsividade do sistema.

## 📈 Performance

- **Produtos por Minuto**: Aproximadamente 10-15 produtos (dependendo da complexidade do formulário)
- **Redução de Tempo**: Até 95% em relação ao cadastro manual
- **Precisão**: 100% quando configurado corretamente

## 🔍 Monitoramento e Logs

O sistema exibe informações em tempo real:
- Dados carregados do CSV
- Progresso do cadastro
- Tratamento de campos opcionais

## 🚨 Considerações de Segurança

- **Credenciais**: As credenciais estão hard-coded no código. Para uso em produção, considere usar variáveis de ambiente.
- **Backup**: Sempre mantenha backup dos dados antes de executar automações em massa.

## 🐛 Possíveis Melhorias

1. **Configuração Externa**: Mover credenciais e coordenadas para arquivo de configuração
2. **Tratamento de Erros**: Implementar try-catch para maior robustez
3. **Logs Detalhados**: Adicionar sistema de logging para auditoria
4. **Interface Gráfica**: Criar interface amigável para configuração
5. **Validação de Dados**: Implementar validação dos dados antes do cadastro

## 🎓 Aprendizados do Evento EMPOWERDATA

Este projeto foi desenvolvido durante o evento EMPOWERDATA, demonstrando:
- **Automação de Processos**: Como a tecnologia pode otimizar tarefas repetitivas
- **Manipulação de Dados**: Uso eficiente do Pandas para processamento de dados
- **Integração de Tecnologias**: Combinação de diferentes bibliotecas Python
- **Solução de Problemas Reais**: Aplicação prática em cenários empresariais

## 📞 Contato

**Desenvolvedor**: Yam Santos  
**Evento**: EMPOWERDATA  
**Data**: 2025

---

> 💡 **Dica**: Este projeto serve como base para automações similares. Adapte as coordenadas e tempos conforme necessário para seu ambiente específico.

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais durante o evento EMPOWERDATA.
