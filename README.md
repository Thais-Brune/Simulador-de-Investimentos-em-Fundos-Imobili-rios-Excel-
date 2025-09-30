# Simulador de Investimentos em Fundos Imobiliários (Excel)

> Ferramenta para simular aportes, rendimento periódico e distribuição de dividendos, ajudando tomadas de decisão.

---

## Visão geral
Esta planilha permite que o usuário:
- Simule aportes mensais ou aportes únicos em um fundo imobiliário (FIIs);
- Calcule o patrimônio acumulado ao longo do tempo;
- Estime dividendos mensais recebidos com base em rendimento por cota;
- Compare cenários com diferentes taxas de rendimento e frequência de aporte.

Objetivo: automatizar cálculos financeiros comuns e facilitar a visualização de cenários de investimento.

---

## Estrutura do repositório
/ (root)
├─ README.md
├─ Simulador_Investimentos_Fundos_Imobiliarios.xlsx
├─ /images
│ ├─ tela_principal.png
│ └─ exemplo_graficos.png
└─ docs.md (opcional: documentação estendida)


---

## Como usar a planilha (passo a passo)

1. **Entrada de parâmetros (guia: `Config` / `Inputs`)**
   - `Aporte Inicial` — valor inicial aplicado (ex.: `R$ 10.000`)
   - `Aporte Mensal` — valor dos aportes recorrentes (ex.: `R$ 500`)
   - `Tempo (meses)` — horizonte da simulação (ex.: `120`)
   - `Rendimento Mensal (%)` — rendimento médio mensal estimado (ex.: `0,6` para 0,6%)
   - `Dividend Yield Mensal (%)` — proporção do rendimento distribuída como dividendos (separar rendimento total vs. dividendos)
   - `Valor da Cota Inicial` — preço por cota no início (ex.: `R$ 100`)
   - `Taxa de Admin/Corretagem` — caso queira descontar custos

2. **Cálculo do patrimônio acumulado**
   - Linha por mês com:
     - `Saldo Inicial`
     - `Aporte do Mês`
     - `Rendimento do Mês`
     - `Saldo Final`

3. **Cálculo dos dividendos mensais**
   - `Dividendos = Número de Cotas * Dividendos por cota`
   - Se você tiver `Valor da Cota` e `Dividend Yield Mensal (%)`:
     - `Dividendo por cota = Valor da Cota * (Dividend_Yield_Mensal / 100)`

---

## Fórmulas Excel

- **Rendimento mensal sobre saldo (juros compostos):**
```excel
=SaldoAnterior * (1 + RendimentoMensal/100)

Atualização do saldo com aporte (ex.: célula B = saldo anterior, C = aporte, D = rendimento%):
= (B + C) * (1 + D/100)

Número de cotas (quando compra com aporte):
= (Saldo / Valor_Cota)

Dividendo mensal (em R$):
= Numero_de_Cotas * Valor_Cota * (Dividend_Yield_Mensal/100)

Valor total investido até o mês N (soma aportes):
= SOMA(Coluna_Aportes)

Taxa interna de retorno (TIR) para fluxos de caixa (em %):
= TIR(Intervalo_fluxo_caixa) * 12  // se fluxo for mensal; multiplique por 100 se quiser em porcentagem
Observação: a função TIR retorna valor decimal (ex.: 0,006 = 0,6% ao mês). Para anualizar: (1+TIR)^12 - 1.

## Gráficos recomendados
Evolução do patrimônio (linha)
Dividendos mensais (coluna)
Comparação de cenários (linha com diferentes taxas)

Dica: usar Tabela do Excel para os dados mensais e então Inserir > Gráfico usando a tabela nomeada — assim os gráficos atualizam automaticamente.

## Documentação técnica

Descrição dos parâmetros e unidades;
Explicação das fórmulas principais e decisões de modelagem (ex.: se os dividendos são reinvestidos ou sacados);
Caso de uso / exemplo: simular R$10.000 iniciais + R$500/m por 10 anos com 0,6% rendimento mensal -> mostrar resultados numéricos;
Limitações do modelo: rendimento fixo por mês (não usa volatilidade), não considera impostos sobre dividendos, custos de corretagem variáveis;
Testes e validação: comparação com resultado de calculadora financeira.



