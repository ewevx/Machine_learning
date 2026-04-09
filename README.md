# Machine Learning - Análise de Comportamento de Usuários

Projeto de análise de dados e modelagem de aprendizado de máquina para compreender padrões de comportamento de usuários através de métricas como uso de chamadas, minutos, mensagens e dados consumidos.

## 📋 Sobre o Projeto

Este projeto utiliza técnicas de machine learning para analisar e extrair insights do comportamento de usuários. O dataset contém informações sobre:

- **Chamadas**: Número de chamadas realizadas
- **Minutos**: Tempo total de uso em minutos
- **Mensagens**: Quantidade de mensagens enviadas
- **Dados**: Volume de dados utilizado em MB
- **Plano Ultra**: Indicador se o usuário possui plano ultra

## 🗂️ Estrutura do Projeto

```
Machine_learning/
├── README.md                 # Este arquivo
├── .gitignore               # Configuração Git
└── data/
    ├── main.ipynb           # Notebook principal de análise
    └── users_behavior.csv   # Dataset com comportamento dos usuários
```

## 📊 Dataset

O arquivo `users_behavior.csv` contém dados de comportamento de usuários com as seguintes colunas:

| Coluna | Descrição | Tipo |
|--------|-----------|------|
| calls | Número de chamadas | Float |
| minutes | Minutos de uso | Float |
| messages | Quantidade de mensagens | Float |
| mb_used | Dados utilizados em MB | Float |
| is_ultra | Indica plano ultra (0/1) | Integer |

## 🔧 Tecnologias Utilizadas

- **Python** - Linguagem principal
- **Pandas** - Manipulação de dados
- **NumPy** - Computação numérica
- **Scikit-learn** - Modelos de machine learning
- **Matplotlib/Seaborn** - Visualização de dados
- **Jupyter Notebook** - Ambiente interativo

## 📝 Próximos Passos

- [ ] Exploração e análise exploratória dos dados (EDA)
- [ ] Pré-processamento e limpeza de dados
- [ ] Engenharia de features
- [ ] Treinamento de modelos
- [ ] Avaliação e validação
- [ ] Otimização de modelos
- [ ] Conclusões e insights

## 📄 Licença

Este projeto está sob licença livres. Sinta-se à vontade para usar e modificar conforme necessário.

---

**Última atualização**: 2026-04-09
