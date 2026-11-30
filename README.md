Link: https://mariaclararodrigues.github.io/Projeto_Extencao_Faculdade/

# Estoque Solidário — Sistema de Gestão de Doações para ONGs

Projeto desenvolvido como entrega prática do **Módulo 4 (Desenvolvimento Social)** do **Projeto de Extensão: Código Aberto (40 Horas)**.

## Sobre o Projeto

O **Estoque Solidário** é uma aplicação web leve, acessível e de código aberto criada para auxiliar organizações sem fins lucrativos (ONGs) no controle de doações de alimentos, roupas, itens de higiene e materiais diversos.

### Funcionalidades Principais
- Cadastro de itens doados (nome, categoria, quantidade, unidade e data de validade).
- Registro de entradas (novas doações) e saídas (distribuição para famílias/beneficiários).
- Alertas visuais de estoque baixo ou validade próxima.
- Exportação de relatório em CSV para prestação de contas.
- Persistência local automática (funciona mesmo sem internet instável) e interface responsiva.

## Estrutura do Repositório

```text
├── index.html          # Interface web completa e responsiva do sistema
├── src/
│   └── estoque_cli.py  # Versão em linha de comando (Python) para terminais/servidores simples
├── docs/
│   └── ROTEIRO_40H.md  # Diário de bordo e entregas dos 5 módulos do projeto
├── CONTRIBUTING.md     # Regras de conduta e guia de Pull Requests
├── LICENSE             # Licença aberta MIT
└── README.md           # Documentação principal
```

## Como Executar

### Versão Web (Recomendada para a ONG)
Basta abrir o arquivo `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge). Não requer instalação de servidores ou bancos de dados complexos.

### Versão Terminal (Python)
```bash
python3 src/estoque_cli.py
```

## Licença
Distribuído sob a licença **MIT**. Veja o arquivo `LICENSE` para mais informações.
